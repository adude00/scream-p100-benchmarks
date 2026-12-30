# Mistral 5 Nano Abliterated

- Run date: **20261230**
- Before: [`462854e0f9a7c4a9f26f3bb06a3dff5788570164`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164)
- After: [`8d4999e9860acabf9829afa1e2625f9d92425494`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494)
- Model ID: `mistral5-nano-abliterated`
- Configuration: NemoChonk 95B-A7B OBLITERATED MXFP4, 262,144-token limit, one inference slot. Identical weights; MTP off in both arms. Concurrency disabled.
- Benchmark: BetterBench `26.12.2.2` ([pinned revision](https://github.com/GGZ14/BetterBench/commit/fee1c8078f8c6ce1a90ad02a68e666a219a40a2f)). See [methodology](../../../METHODOLOGY.md).

## Scream-P100 upstream benchmark

Backfill run dates: before **20261230**, after **20261230**. Engine commits: `462854e` → `8d4999e` (full hashes above). [Upstream script](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py) · [Strata corpus](https://github.com/Niko1221/Strata/commit/c62d5e3a15b40ea51c96aae9e8d36928965f53ab). Server-reported timings; measured separately from the original BetterBench runs.

| Workload | Before (tok/s) | After (tok/s) | Change |
|---|---:|---:|---:|
| Fresh decode | 72 | 75.13 | +4.3% |
| Python edit decode | 103.83 | 113.47 | +9.3% |
| Markdown edit decode | 88.26 | 97.14 | +10.1% |
| Long read | 1480.91 | 1616.05 | +9.1% |
| Long write | 59.3085 | 61.8314 | +4.3% |
| Medium read (6K chars) | 795 | 809 | +1.8% |
| Medium read (12K chars) | 915 | 930 | +1.6% |
| Medium read (18K chars) | 998 | 1011 | +1.3% |
| Medium read (24K chars) | 1140 | 1179 | +3.4% |
| Medium read (36K chars) | 1268 | 1317 | +3.9% |
| Medium read (48K chars) | 1416 | 1494 | +5.5% |
| Medium read (72K chars) | 1502 | 1678 | +11.7% |

[Before JSON](before/scream-native.json) · [After JSON](after/scream-native.json)

## BetterBench

| Stage | Metric | Before tok/s | After tok/s | Δ |
|---|---|---:|---:|---:|
| long | Combined single-stream decode | 73.09 | 82.51 | +12.9% |
| quick | decode/code | 69.93 | 79.48 | +13.7% |
| quick | prefill/16000 | 1393.45 | 1455.18 | +4.4% |
| long | decode/chat | 73.55 | 79.54 | +8.2% |
| long | decode/code | 68.71 | 79.93 | +16.3% |
| long | decode/file_edit | 75.70 | 85.59 | +13.1% |
| long | decode/json | 74.04 | 83.24 | +12.4% |
| long | decode/math | 73.44 | 81.35 | +10.8% |
| long | decode/prose | 75.57 | 84.45 | +11.7% |
| long | decode/reasoning | 74.14 | 80.64 | +8.8% |
| long | decode/summarization | 76.41 | 86.92 | +13.8% |
| long | prefill/16000 | 1396.03 | 1457.23 | +4.4% |
| long | prefill/2000 | 961.76 | 954.05 | -0.8% |
| long | prefill/32000 | 1624.32 | 1799.84 | +10.8% |
| long | prefill/64000 | 1610.77 | 1781.29 | +10.6% |
| long | prefill/8000 | 1224.70 | 1266.62 | +3.4% |

These are sequential before/after runs, not an interleaved paired A/B test. The 16K rows are BetterBench's **target**; see the HTML reports for actual prompt lengths.

| Build | Quick HTML | Longer HTML | Quick JSON | Longer JSON |
|---|---|---|---|---|
| Before | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/mistral5-nano-a/before/quick.html) | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/mistral5-nano-a/before/long.html) | [Data](before/quick.json) | [Data](before/long.json) |
| After | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/mistral5-nano-a/after/quick.html) | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/mistral5-nano-a/after/long.html) | [Data](after/quick.json) | [Data](after/long.json) |

HTML links use GitHub Pages. The standalone [before](before/) and [after](after/) files can also be downloaded and opened locally.
