---
name: designing-benchmark-scripts
description: Use when writing a load/benchmark test script for any HTTP API endpoint (LLM inference, classify, embedding, any service) — before writing the first line of code. Triggers: 压测、压测脚本、测吞吐、测 QPS、benchmark、load test、latency p99、饱和点、并发扫描。Also use when reviewing an existing benchmark script for statistical validity.
---

# Designing Benchmark Scripts

## Overview

压测脚本的正确性是**统计口径**问题，不是并发问题。三个核心原则：

1. **负载发生器决定你测到什么**：闭环（固定并发）测延迟-并发关系；开环（固定到达率）才测吞吐上限。
2. **统计窗口要切稳态**：爬坡和排空的数据会污染分位数。
3. **客户端和服务端要互相印证**：客户端只看到往返延迟，服务端才知道瓶颈在哪。

## REQUIRED 设计要素（输出契约）

生成的压测脚本必须包含以下全部 8 个要素，缺一项即不完整：

| # | 要素 | 设计要点 |
|---|------|---------|
| 1 | **双负载模式** | 闭环 `--concurrency N`（N 线程补位循环）+ 开环 `--arrival-rate R`（到达率调度 + max-inflight 受控丢弃）。开环用 `time.sleep(next_at - now)` 按时刻发射，固定间隔或 Poisson（`random.expovariate(rate)`） |
| 2 | **受控丢弃与吞吐口径** | 开环下拿不到在途配额就记 dropped（不阻塞），结果报 offered / achieved(QPS) / dropped / drop_pct / mean_inflight。offered→achieved 差额就是服务器吃不下的量 |
| 3 | **预热 + 稳态窗口** | 按**目标并发**预热 N 秒（1 条请求不够暖 cudagraph/JIT/连接池）；统计窗口 `--settle` 秒后开始。稳态过滤按**请求调度时刻**（不是完成时刻）——慢请求拖尾不会把窗口拉长 |
| 4 | **连接复用** | 每线程一个长连接客户端（`http.client.HTTPConnection` 复用，非 urllib），空闲断连（RemoteDisconnected/BadStatusLine）自动重建并重试一次、不算业务失败 |
| 5 | **失败分离** | 失败请求的延迟**不进** p50/p95/p99，单独报 error 计数与 error_latency |
| 6 | **nearest-rank 分位数** | `sorted(vals)[ceil(q*n)-1]`，不用线性插值；样本少时分位数才不虚高 |
| 7 | **服务端指标采样** | 后台线程每 0.5s 抓服务端指标端点（vLLM `/metrics` 等任意 Prometheus 端点），窗口内取 delta：running/waiting/KV、服务端 TTFT/queue/inference 均值、prefix cache 命中率、APIServer CPU |
| 8 | **逐请求落盘** | `--raw-out` 每请求一行 JSONL（调度/开始/结束时刻、延迟、ok），聚合结果可复算、可 A/B 对比 |

chat 端点额外加：流式解析 SSE 逐 chunk 记 **TTFT**（首个含增量的 chunk）；非流式只有总延迟，TTFT 必须走流式。

## 模式选择

```
要测什么？
├─ 延迟-并发曲线、找饱和点前的拐点 → 闭环扫 --concurrency 1,4,8,16,64
└─ 真实最大吞吐 / 容量上限        → 开环 --arrival-rate 递增
    （闭环测不出：N 并发下 batch 稳定在 c/2 左右，
      客户端背压把饱和点抹平成"变慢"而不是"拒绝"）
```

两个都写；用户只提"压测"时默认给闭环，但开环必须可用。

## 统计口径速查

| 指标 | 公式 |
|------|------|
| achieved QPS | 窗口内 ok 请求 ÷ 窗口长度（`duration - settle`） |
| e2e 延迟 | 调度时刻 → 完成时刻 |
| service 延迟 | 连接发起 → 完成（= e2e − 客户端排队） |
| client_lag | 调度 → 实际发起；p99 大说明客户端线程池不够 |
| mean_inflight | Little 定律：achieved QPS × mean(e2e in s) |
| 服务端 counter | 窗口内首末样本 delta；负 delta 视为 counter 重置，标记 invalid |

## Common Mistakes

| 错误 | 后果 |
|------|------|
| 只写闭环模式 | 测出的"最大 QPS"是客户端调度能力，不是服务器容量 |
| 稳态过滤按完成时刻 | 最后一个慢请求把整个窗口拖长，QPS 分母虚大 |
| 线性插值分位数 | n=100 时 p99 严重低估 |
| 失败混进延迟分布 | 5 秒超时样本进 p99，正常请求的 p99 全被带歪 |
| 每请求新建连接 | 握手开销 + TIME_WAIT 洪泛反过来压垮 APIServer |
| 预热只发 1 条 | vLLM 图捕获/编译发生在首批，前几秒数据全是冷启动噪声 |

## 参考实现

完整参考（标准库、8 要素全齐，chat 端点 + 流式 TTFT + vLLM metrics）：
`tasks/qwen4-35b-a3b-deploy/llm-bench.py`（本机工作区）。
pooling 端点变体：`tasks/llm-gateway-routing/bench_vllm_cls6_v2.py`。
