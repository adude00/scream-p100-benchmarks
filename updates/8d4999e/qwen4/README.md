# Qwen4-35B-A3B

- Run date: **20261230**
- Before: [`462854e0f9a7c4a9f26f3bb06a3dff5788570164`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164)
- After: [`8d4999e9860acabf9829afa1e2625f9d92425494`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494)
- Model ID: `qwen4-35b-a3b-ud-q4_k_xl`
- Configuration: Unsloth UD-Q4_K_XL, 786,432-token limit, four-chat profile. Identical weights; old spec/lookup 2/15, new 7/7 and the upstream 404 Engine kernel settings. Concurrency sweep 1/2/4.
- Benchmark: BetterBench `26.12.2.2` ([pinned revision](https://github.com/GGZ14/BetterBench/commit/fee1c8078f8c6ce1a90ad02a68e666a219a40a2f)). See [methodology](../../../METHODOLOGY.md).

## Scream-P100 upstream benchmark

Backfill run dates: before **20261230**, after **20261230**. Engine commits: `462854e` → `8d4999e` (full hashes above). [Upstream script](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py) · [Strata corpus](https://github.com/Niko1221/Strata/commit/c62d5e3a15b40ea51c96aae9e8d36928965f53ab). Server-reported timings; measured separately from the original BetterBench runs.

| Workload | Before (tok/s) | After (tok/s) | Change |
|---|---:|---:|---:|
| Fresh decode | 150.77 | 228.7 | +51.7% |
| Python edit decode | 312.4 | 368.4 | +17.9% |
| Markdown edit decode | 330.7 | 371.65 | +12.4% |
| Long read | 1804.3 | 1553.1 | -13.9% |
| Long write | 134.3 | 195.3 | +45.4% |
| Medium read (6K chars) | 1789 | 1294 | -27.7% |
| Medium read (12K chars) | 1761 | 1504 | -14.6% |
| Medium read (18K chars) | 1736 | 1570 | -9.6% |
| Medium read (24K chars) | 1742 | 1616 | -7.2% |
| Medium read (36K chars) | 1742 | 1697 | -2.6% |
| Medium read (48K chars) | 1772 | 1718 | -3.0% |
| Medium read (72K chars) | 1741 | 1696 | -2.6% |

[Before JSON](before/scream-native.json) · [After JSON](after/scream-native.json)

## BetterBench

| Stage | Metric | Before tok/s | After tok/s | Δ |
|---|---|---:|---:|---:|
| long | Combined single-stream decode | 153.41 | 284.63 | +85.5% |
| quick | decode/code | 159.12 | 288.00 | +81.0% |
| quick | prefill/16000 | 1827.68 | 1835.05 | +0.4% |
| long | concurrency/1 aggregate (48/48 → 48/48 successful) | 144.42 | 247.91 | +71.7% |
| long | concurrency/2 aggregate (48/48 → 48/48 successful) | 177.16 | 238.51 | +34.6% |
| long | concurrency/4 aggregate (48/48 → 48/48 successful) | 211.78 | 281.78 | +33.1% |
| long | decode/chat | 141.98 | 264.94 | +86.6% |
| long | decode/code | 152.30 | 290.21 | +90.6% |
| long | decode/file_edit | 163.43 | 298.08 | +82.4% |
| long | decode/json | 169.57 | 315.98 | +86.3% |
| long | decode/math | 171.23 | 315.94 | +84.5% |
| long | decode/prose | 135.80 | 224.63 | +65.4% |
| long | decode/reasoning | 150.38 | 280.49 | +86.5% |
| long | decode/summarization | 154.99 | 305.71 | +97.2% |
| long | prefill/16000 | 1834.18 | 1836.62 | +0.1% |
| long | prefill/2000 | 1803.59 | 1806.70 | +0.2% |
| long | prefill/32000 | 1782.59 | 1826.24 | +2.4% |
| long | prefill/64000 | 1803.55 | 1820.96 | +1.0% |
| long | prefill/8000 | 1832.54 | 1835.50 | +0.2% |

These are sequential before/after runs, not an interleaved paired A/B test. The 16K rows are BetterBench's **target**; see the HTML reports for actual prompt lengths.

| Build | Quick HTML | Longer HTML | Quick JSON | Longer JSON |
|---|---|---|---|---|
| Before | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/qwen4/before/quick.html) | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/qwen4/before/long.html) | [Data](before/quick.json) | [Data](before/long.json) |
| After | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/qwen4/after/quick.html) | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/qwen4/after/long.html) | [Data](after/quick.json) | [Data](after/long.json) |

HTML links use GitHub Pages. The standalone [before](before/) and [after](after/) files can also be downloaded and opened locally.
