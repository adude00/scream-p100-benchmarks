# Qwen4-35B-A3B Abliterated

- Run date: **20261230**
- Before: [`462854e0f9a7c4a9f26f3bb06a3dff5788570164`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164)
- After: [`8d4999e9860acabf9829afa1e2625f9d92425494`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494)
- Model ID: `qwen4-35b-a3b-ud-q4_k_xl-abliterated`
- Configuration: SC117 UD-Q4_K_XL, 786,432-token limit, four-chat profile. Identical abliterated weights; old spec/lookup 2/15, new 7/7 and the upstream 404 Engine kernel settings. Concurrency sweep 1/2/4.
- Benchmark: BetterBench `26.12.2.2` ([pinned revision](https://github.com/GGZ14/BetterBench/commit/fee1c8078f8c6ce1a90ad02a68e666a219a40a2f)). See [methodology](../../../METHODOLOGY.md).

## Scream-P100 upstream benchmark

Backfill run dates: before **20261230**, after **20261230**. Engine commits: `462854e` → `8d4999e` (full hashes above). [Upstream script](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py) · [Strata corpus](https://github.com/Niko1221/Strata/commit/c62d5e3a15b40ea51c96aae9e8d36928965f53ab). Server-reported timings; measured separately from the original BetterBench runs.

| Workload | Before (tok/s) | After (tok/s) | Change |
|---|---:|---:|---:|
| Fresh decode | 153.03 | 236.87 | +54.8% |
| Python edit decode | 312.45 | 370.15 | +18.5% |
| Markdown edit decode | 330.8 | 369.3 | +11.6% |
| Long read | 1808.7 | 1687.3 | -6.7% |
| Long write | 131.5 | 208.1 | +58.3% |
| Medium read (6K chars) | 1792 | 1390 | -22.4% |
| Medium read (12K chars) | 1765 | 1556 | -11.8% |
| Medium read (18K chars) | 1741 | 1609 | -7.6% |
| Medium read (24K chars) | 1745 | 1647 | -5.6% |
| Medium read (36K chars) | 1745 | 1705 | -2.3% |
| Medium read (48K chars) | 1774 | 1729 | -2.5% |
| Medium read (72K chars) | 1745 | 1704 | -2.3% |

[Before JSON](before/scream-native.json) · [After JSON](after/scream-native.json)

## BetterBench

| Stage | Metric | Before tok/s | After tok/s | Δ |
|---|---|---:|---:|---:|
| long | Combined single-stream decode | 154.89 | 276.11 | +78.3% |
| quick | decode/code | 164.70 | 293.20 | +78.0% |
| quick | prefill/16000 | 1840.80 | 1840.70 | -0.0% |
| long | concurrency/1 aggregate (48/48 → 48/48 successful) | 144.98 | 249.06 | +71.8% |
| long | concurrency/2 aggregate (48/48 → 48/48 successful) | 177.12 | 236.13 | +33.3% |
| long | concurrency/4 aggregate (48/48 → 48/48 successful) | 207.95 | 278.44 | +33.9% |
| long | decode/chat | 137.49 | 251.28 | +82.8% |
| long | decode/code | 156.91 | 276.02 | +75.9% |
| long | decode/file_edit | 172.30 | 299.85 | +74.0% |
| long | decode/json | 166.86 | 315.59 | +89.1% |
| long | decode/math | 172.26 | 318.48 | +84.9% |
| long | decode/prose | 134.72 | 223.65 | +66.0% |
| long | decode/reasoning | 146.39 | 271.94 | +85.8% |
| long | decode/summarization | 160.69 | 280.51 | +74.6% |
| long | prefill/16000 | 1843.23 | 1844.76 | +0.1% |
| long | prefill/2000 | 1798.31 | 1810.89 | +0.7% |
| long | prefill/32000 | 1832.79 | 1833.62 | +0.0% |
| long | prefill/64000 | 1826.60 | 1828.48 | +0.1% |
| long | prefill/8000 | 1840.23 | 1843.34 | +0.2% |

These are sequential before/after runs, not an interleaved paired A/B test. The 16K rows are BetterBench's **target**; see the HTML reports for actual prompt lengths.

| Build | Quick HTML | Longer HTML | Quick JSON | Longer JSON |
|---|---|---|---|---|
| Before | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/qwen4-a/before/quick.html) | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/qwen4-a/before/long.html) | [Data](before/quick.json) | [Data](before/long.json) |
| After | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/qwen4-a/after/quick.html) | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/8d4999e/qwen4-a/after/long.html) | [Data](after/quick.json) | [Data](after/long.json) |

HTML links use GitHub Pages. The standalone [before](before/) and [after](after/) files can also be downloaded and opened locally.
