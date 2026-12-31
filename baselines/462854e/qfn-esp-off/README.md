# QFN · ESP off · normal Engram baseline

- Run date: **2026-12-31**
- Engine commit: [`462854e0f9a7c4a9f26f3bb06a3dff5788570164`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164)
- Model ID: `qwen3.8-flash-next-iq3_s`
- Configuration: Qwen3.8 Flash-Next 125B IQ3_S, MTP enabled, 262,144-token context profile, batch 2, host exchange (not P2P), CPU expert RAM. Normal Engram table; experimental speed projection disabled.
- [Benchmark methodology](../../../METHODOLOGY.md)

## Scream-P100 upstream benchmark

[Upstream script](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py) · [Timing JSON](scream-native.json)

| Workload | Speed (tok/s) |
|---|---:|
| Fresh decode | 57 |
| Python edit decode | 65.2 |
| Markdown edit decode | 68.8 |
| Long read | 943.1 |
| Long write | 49.1 |
| Medium read (6K chars) | 530 |
| Medium read (12K chars) | 739 |
| Medium read (18K chars) | 854 |
| Medium read (24K chars) | 736 |
| Medium read (36K chars) | 932 |
| Medium read (48K chars) | 826 |
| Medium read (72K chars) | 908 |

## BetterBench

| Stage | Workload | Speed (tok/s) | Samples |
|---|---|---:|---:|
| quick | decode/code | 50.50 median | 5 |
| quick | prefill/16000 | 962.65 median | 3 |
| long | Combined single-stream decode | 50.91 weighted | — |
| long | decode/chat | 51.00 median | 5 |
| long | decode/code | 50.15 median | 5 |
| long | decode/file_edit | 49.63 median | 5 |
| long | decode/json | 50.73 median | 5 |
| long | decode/math | 46.36 median | 5 |
| long | decode/prose | 53.56 median | 5 |
| long | decode/reasoning | 51.29 median | 5 |
| long | decode/summarization | 50.06 median | 5 |
| long | prefill/16000 | 990.25 median | 8 |
| long | prefill/2000 | 424.91 median | 8 |
| long | prefill/32000 | 1,013.38 median | 8 |
| long | prefill/64000 | 1,020.83 median | 8 |
| long | prefill/8000 | 937.28 median | 8 |

| Stage | Interactive report | Timing JSON | Standalone HTML |
|---|---|---|---|
| Quick | [Open](https://adude00.github.io/scream-p100-benchmarks/baselines/462854e/qfn-esp-off/quick.html) | [JSON](quick.json) | [File](quick.html) |
| Longer | [Open](https://adude00.github.io/scream-p100-benchmarks/baselines/462854e/qfn-esp-off/long.html) | [JSON](long.json) | [File](long.html) |
