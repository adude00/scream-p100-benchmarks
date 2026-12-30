# Mistral 5 Nano

- Run date: **20261230**
- Before: [`462854e0f9a7c4a9f26f3bb06a3dff5788570164`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164)
- After: [`8d4999e9860acabf9829afa1e2625f9d92425494`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494)
- Model ID: `mistral5-nano`
- Configuration: NemoChonk 95B-A7B MXFP4 experts and Q8_0 dense weights, 262,144-token limit, one inference slot. Identical weights; MTP is off before and on after. This is a rollout comparison, not a kernel-only comparison. Concurrency disabled.
- Benchmark: BetterBench `26.12.2.2` ([pinned revision](https://github.com/GGZ14/BetterBench/commit/fee1c8078f8c6ce1a90ad02a68e666a219a40a2f)). See [methodology](../../../METHODOLOGY.md).

## Scream-P100 upstream benchmark

Backfill run dates: before **20261230**, after **20261230**. Engine commits: `462854e` → `8d4999e` (full hashes above). [Upstream script](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py) · [Strata corpus](https://github.com/Niko1221/Strata/commit/c62d5e3a15b40ea51c96aae9e8d36928965f53ab). Server-reported timings; measured separately from the original BetterBench runs.

| Workload | Before (tok/s) | After (tok/s) | Change |
|---|---:|---:|---:|
| Fresh decode | 98.14 | 116.56 | +18.8% |
| Python edit decode | 148.05 | 166.61 | +12.5% |
| Markdown edit decode | 113.91 | 159.02 | +39.6% |
| Long read | 1542.55 | 1655.39 | +7.3% |
| Long write | 75.27 | 83.3125 | +10.7% |
| Medium read (6K chars) | 925 | 906 | -2.1% |
| Medium read (12K chars) | 997 | 994 | -0.3% |
| Medium read (18K chars) | 1074 | 1067 | -0.7% |
| Medium read (24K chars) | 1214 | 1239 | +2.1% |
| Medium read (36K chars) | 1305 | 1367 | +4.8% |
| Medium read (48K chars) | 1423 | 1525 | +7.2% |
| Medium read (72K chars) | 1518 | 1689 | +11.3% |

[Before JSON](before/scream-native.json) · [After JSON](after/scream-native.json)

## BetterBench

| Stage | Metric | Before tok/s | After tok/s | Δ |
|---|---|---:|---:|---:|
| long | Combined single-stream decode | 101.97 | 146.18 | +43.3% |
| quick | decode/code | 98.92 | 138.75 | +40.3% |
| quick | prefill/16000 | 1424.71 | 1478.57 | +3.8% |
| long | decode/chat | 94.44 | 121.66 | +28.8% |
| long | decode/code | 97.94 | 137.96 | +40.9% |
| long | decode/file_edit | 107.34 | 149.43 | +39.2% |
| long | decode/json | 98.49 | 152.80 | +55.1% |
| long | decode/math | 100.91 | 156.25 | +54.8% |
| long | decode/prose | 103.99 | 147.98 | +42.3% |
| long | decode/reasoning | 102.55 | 138.89 | +35.4% |
| long | decode/summarization | 109.73 | 169.53 | +54.5% |
| long | prefill/16000 | 1425.34 | 1480.25 | +3.9% |
| long | prefill/2000 | 1178.42 | 1091.94 | -7.3% |
| long | prefill/32000 | 1643.97 | 1811.03 | +10.2% |
| long | prefill/64000 | 1623.33 | 1794.11 | +10.5% |
| long | prefill/8000 | 1318.12 | 1327.64 | +0.7% |

These are sequential before/after runs, not an interleaved paired A/B test. The 16K rows are BetterBench's **target**; see the HTML reports for actual prompt lengths.

| Build | Quick HTML | Longer HTML | Quick JSON | Longer JSON |
|---|---|---|---|---|
| Before | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/mistral5-nano/before/quick.html) | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/mistral5-nano/before/long.html) | [Data](before/quick.json) | [Data](before/long.json) |
| After | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/mistral5-nano/after/quick.html) | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/mistral5-nano/after/long.html) | [Data](after/quick.json) | [Data](after/long.json) |

HTML links use GitHub Pages. The standalone [before](before/) and [after](after/) files can also be downloaded and opened locally.
