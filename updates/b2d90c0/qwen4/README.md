# Qwen4-35B-A3B · Scream-P100 update

- Long-run dates: **2026-12-30** (before) → **2027-01-01** (after)
- Before: [`8d4999e9860acabf9829afa1e2625f9d92425494`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494)
- After: [`b2d90c00b2b01b5601c9061bd548e28d989e1902`](https://github.com/Megla123/Scream-P100/commit/b2d90c00b2b01b5601c9061bd548e28d989e1902)
- Model ID: `qwen4-35b-a3b-ud-q4_k_xl`
- Configuration: Same Unsloth UD-Q4_K_XL weights, 786,432-token limit, and four-chat memory tiers. Candidate uses the upstream P100 four-chat performance settings (lookup 7 → 4, added Q4E_ON kernels, dynamic drafting and batch controls). The Strata adapter and CPU vision backend are unchanged. The saved 8d4999e baseline uses NVIDIA 580.196.07; the candidate uses 580.196.11.
- Benchmark: BetterBench `26.12.2.2` ([pinned revision](https://github.com/GGZ14/BetterBench/commit/fee1c8078f8c6ce1a90ad02a68e666a219a40a2f)). See [methodology](../../../METHODOLOGY.md).

## Scream-P100 upstream benchmark

[Upstream `bench/bench.py`](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py), same [Strata corpus](https://github.com/Niko1221/Strata/commit/c62d5e3a15b40ea51c96aae9e8d36928965f53ab) on both builds. These are server-reported timings, separate from BetterBench.

| Workload | Before (tok/s) | After (tok/s) | Change |
|---|---:|---:|---:|
| Fresh decode | 228.7 | 254.91 | +11.5% |
| Python edit decode | 368.4 | 438.55 | +19.0% |
| Markdown edit decode | 371.65 | 444.65 | +19.6% |
| Long read | 1553.1 | 2160.6 | +39.1% |
| Long write | 195.3 | 250.6 | +28.3% |
| Medium read (6K chars) | 1294 | 2132 | +64.8% |
| Medium read (12K chars) | 1504 | 2129 | +41.6% |
| Medium read (18K chars) | 1570 | 2094 | +33.4% |
| Medium read (24K chars) | 1616 | 2112 | +30.7% |
| Medium read (36K chars) | 1697 | 2116 | +24.7% |
| Medium read (48K chars) | 1718 | 2106 | +22.6% |
| Medium read (72K chars) | 1696 | 2032 | +19.8% |

[Before JSON](before/scream-native.json) · [After JSON](after/scream-native.json)

## BetterBench

| Stage | Metric | Before tok/s | After tok/s | Δ |
|---|---|---:|---:|---:|
| long | Combined single-stream decode | 284.63 | 304.48 | +7.0% |
| long | concurrency/1 aggregate (48/48 → 48/48 successful) | 247.91 | 264.79 | +6.8% |
| long | concurrency/2 aggregate (48/48 → 48/48 successful) | 238.51 | 294.68 | +23.5% |
| long | concurrency/4 aggregate (48/48 → 48/48 successful) | 281.78 | 339.89 | +20.6% |
| long | decode/chat | 264.94 | 257.04 | -3.0% |
| long | decode/code | 290.21 | 309.72 | +6.7% |
| long | decode/file_edit | 298.08 | 333.02 | +11.7% |
| long | decode/json | 315.98 | 360.25 | +14.0% |
| long | decode/math | 315.94 | 333.69 | +5.6% |
| long | decode/prose | 224.63 | 244.83 | +9.0% |
| long | decode/reasoning | 280.49 | 288.97 | +3.0% |
| long | decode/summarization | 305.71 | 297.11 | -2.8% |
| long | prefill/16000 | 1836.62 | 2207.33 | +20.2% |
| long | prefill/2000 | 1806.70 | 2152.90 | +19.2% |
| long | prefill/32000 | 1826.24 | 2198.45 | +20.4% |
| long | prefill/64000 | 1820.96 | 2192.21 | +20.4% |
| long | prefill/8000 | 1835.50 | 2197.18 | +19.7% |

These are before/after runs, not an interleaved paired A/B test. The 16K rows are BetterBench's **target**; see the HTML reports for actual prompt lengths.

| Build | BetterBench long report | Timing JSON |
|---|---|---|
| Before | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/b2d90c0/qwen4/before/long.html) | [Data](before/long.json) |
| After | [Report](https://adude00.github.io/scream-p100-benchmarks/updates/b2d90c0/qwen4/after/long.html) | [Data](after/long.json) |

HTML links use GitHub Pages. The standalone [before](before/) and [after](after/) files can also be downloaded and opened locally.
