# Mistral 5 Nano · Scream-P100 update

- Long-run dates: **2026-12-30** (before) → **2026-12-31** (after)
- Before: [`8d4999e9860acabf9829afa1e2625f9d92425494`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494)
- After: [`e10cb1f6f5f4fc1752d6764265d5e707c5ef7f0c`](https://github.com/Megla123/Scream-P100/commit/e10cb1f6f5f4fc1752d6764265d5e707c5ef7f0c)
- Model ID: `mistral5-nano`
- Configuration: Same Nano MXFP4 weights and MTP drafter at 262,144-token context. The candidate enables two CPU expert workers per GPU; the prior deployed build is the saved baseline.
- Benchmark: BetterBench `26.12.2.2` ([pinned revision](https://github.com/GGZ14/BetterBench/commit/fee1c8078f8c6ce1a90ad02a68e666a219a40a2f)). See [methodology](../../../METHODOLOGY.md).

## Same-build CPU-offload check

On `e10cb1f`, changing only CPU expert offload from disabled to two workers per GPU raised BetterBench long combined decode from **149.58 to 163.43 tok/s (+9.3%)**. BetterBench 16K-target prefill changed from **1,485.29 to 1,478.44 tok/s (−0.5%)**. Both GPUs passed the expert startup checks, and their pinned CPU expert workers ran during the test. The tables below compare the **previous deployed engine** against the **promoted CPU-on build**, so they include the engine update as well as the profile change.

## Scream-P100 upstream benchmark

[Upstream `bench/bench.py`](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py), same [Strata corpus](https://github.com/Niko1221/Strata/commit/c62d5e3a15b40ea51c96aae9e8d36928965f53ab) on both builds. These are server-reported timings, separate from BetterBench.

| Workload | Before (tok/s) | After (tok/s) | Change |
|---|---:|---:|---:|
| Fresh decode | 116.56 | 135.45 | +16.2% |
| Python edit decode | 166.61 | 205.82 | +23.5% |
| Markdown edit decode | 159.02 | 188.04 | +18.2% |
| Long read | 1655.39 | 1662.72 | +0.4% |
| Long write | 83.3125 | 93.2836 | +12.0% |
| Medium read (6K chars) | 906 | 910 | +0.4% |
| Medium read (12K chars) | 994 | 996 | +0.2% |
| Medium read (18K chars) | 1067 | 1067 | +0.0% |
| Medium read (24K chars) | 1239 | 1236 | -0.2% |
| Medium read (36K chars) | 1367 | 1374 | +0.5% |
| Medium read (48K chars) | 1525 | 1535 | +0.7% |
| Medium read (72K chars) | 1689 | 1673 | -0.9% |

[Before JSON](before/scream-native.json) · [After JSON](after/scream-native.json)

## BetterBench

| Stage | Metric | Before tok/s | After tok/s | Δ |
|---|---|---:|---:|---:|
| long | Combined single-stream decode | 146.18 | 163.43 | +11.8% |
| quick | decode/code | 138.75 | 157.43 | +13.5% |
| quick | prefill/16000 | 1478.57 | 1471.61 | -0.5% |
| long | decode/chat | 121.66 | 128.33 | +5.5% |
| long | decode/code | 137.96 | 157.50 | +14.2% |
| long | decode/file_edit | 149.43 | 176.47 | +18.1% |
| long | decode/json | 152.80 | 166.23 | +8.8% |
| long | decode/math | 156.25 | 167.77 | +7.4% |
| long | decode/prose | 147.98 | 159.32 | +7.7% |
| long | decode/reasoning | 138.89 | 162.23 | +16.8% |
| long | decode/summarization | 169.53 | 172.56 | +1.8% |
| long | prefill/16000 | 1480.25 | 1478.44 | -0.1% |
| long | prefill/2000 | 1091.94 | 1114.00 | +2.0% |
| long | prefill/32000 | 1811.03 | 1803.23 | -0.4% |
| long | prefill/64000 | 1794.11 | 1789.55 | -0.3% |
| long | prefill/8000 | 1327.64 | 1330.13 | +0.2% |

These are before/after runs, not an interleaved paired A/B test. The 16K rows are BetterBench's **target**; see the HTML reports for actual prompt lengths.

| Build | Quick HTML | Longer HTML | Quick JSON | Longer JSON |
|---|---|---|---|---|
| Before | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/e10cb1f/mistral5-nano/before/quick.html) | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/e10cb1f/mistral5-nano/before/long.html) | [Data](before/quick.json) | [Data](before/long.json) |
| After | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/e10cb1f/mistral5-nano/after/quick.html) | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/e10cb1f/mistral5-nano/after/long.html) | [Data](after/quick.json) | [Data](after/long.json) |

HTML links use GitHub Pages. The standalone [before](before/) and [after](after/) files can also be downloaded and opened locally.
