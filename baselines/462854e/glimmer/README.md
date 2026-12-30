# Glimmer baseline

- Run date: **2026-12-30**
- Engine commit: [`462854e0f9a7c4a9f26f3bb06a3dff5788570164`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164)
- Model ID: `muse-glimmer-1.5`
- Configuration: Muse Glimmer 1.5 30B INT4 Q4_K with DFlash, 262,144-token context profile, P2P.
- [Benchmark methodology](../../../METHODOLOGY.md)

## Scream-P100 upstream benchmark

[Upstream script](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py) · [Timing JSON](scream-native.json)

| Workload | Speed (tok/s) |
|---|---:|
| Fresh decode | 73.8 |
| Python edit decode | 157.3 |
| Markdown edit decode | 144.88 |
| Long read | 468.137 |
| Long write | 56.5083 |
| Medium read (6K chars) | 461 |
| Medium read (12K chars) | 468 |
| Medium read (18K chars) | 471 |
| Medium read (24K chars) | 457 |
| Medium read (36K chars) | 444 |
| Medium read (48K chars) | 428 |
| Medium read (72K chars) | 406 |

## BetterBench

| Stage | Workload | Speed (tok/s) | Samples |
|---|---|---:|---:|
| quick | decode/code | 92.99 median | 5 |
| quick | prefill/16000 | 488.31 median | 3 |
| long | Combined single-stream decode | 102.83 weighted | — |
| long | decode/chat | 100.93 median | 5 |
| long | decode/code | 105.68 median | 5 |
| long | decode/file_edit | 121.73 median | 5 |
| long | decode/json | 105.74 median | 5 |
| long | decode/math | 112.17 median | 5 |
| long | decode/prose | 87.16 median | 5 |
| long | decode/reasoning | 92.58 median | 5 |
| long | decode/summarization | 115.04 median | 5 |
| long | prefill/16000 | 489.42 median | 8 |
| long | prefill/2000 | 464.42 median | 8 |
| long | prefill/32000 | 477.15 median | 8 |
| long | prefill/64000 | 454.71 median | 8 |
| long | prefill/8000 | 487.29 median | 8 |

| Stage | Interactive report | Timing JSON | Standalone HTML |
|---|---|---|---|
| Quick | [Open](https://adude00.github.io/scream-p100-benchmarks/baselines/462854e/glimmer/quick.html) | [JSON](quick.json) | [File](quick.html) |
| Longer | [Open](https://adude00.github.io/scream-p100-benchmarks/baselines/462854e/glimmer/long.html) | [JSON](long.json) | [File](long.html) |
