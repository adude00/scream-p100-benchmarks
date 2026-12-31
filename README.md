# Scream-P100 benchmark results

## Current results

Speeds in **tokens/s** on **2× Tesla P100 PCIe 16 GiB**. Select a configuration for its full report.

| Model / configuration | Engine commit | [Scream-P100 fresh decode](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py#L155-L163) | BetterBench combined decode | BetterBench 16K-target prefill | BetterBench 4-request aggregate |
|---|---|---:|---:|---:|---:|
| [Qwen4-35B-A3B](updates/8d4999e/qwen4/README.md) | `8d4999e` | 228.70 | 284.63 | 1,836.62 | 281.78 |
| [Qwen4-A](updates/8d4999e/qwen4-a/README.md) | `8d4999e` | 236.87 | 276.11 | 1,844.76 | 278.44 |
| [Mistral 5 Nano · CPU expert offload](updates/e10cb1f/mistral5-nano/README.md) | `e10cb1f` | 135.45 | 163.43 | 1,478.44 | — |
| [Mistral 5 Nano-A · MTP off](updates/8d4999e/mistral5-nano-a/README.md) | `8d4999e` | 75.13 | 82.51 | 1,457.23 | — |
| [Mistral 5 Nano-A · MTP on (experimental)](experiments/20261231-nano-a-mtp/README.md) | `8d4999e` | 76.28 | 91.84 | 1,437.78 | — |
| [Glimmer](updates/5b953d1/glimmer/README.md) | `5b953d1` | 90.57 | 134.02 | 488.26 | — |
| [Glimmer-A](updates/5b953d1/glimmer-a/README.md) | `5b953d1` | 91.72 | 134.90 | 487.50 | — |
| [QFN · ESP off · normal Engram](baselines/462854e/qfn-esp-off/README.md) | `462854e` | 57.00 | 50.91 | 990.25 | — |
| [QFN · ESP on · normal Engram](baselines/462854e/qfn/README.md) | `462854e` | 55.58 | 49.28 | 992.15 | — |
| [QFN · ESP on · Q8_0 Engram](baselines/462854e/qfn-ple-q8/README.md) | `462854e` | 54.85 | 49.92 | 987.95 | — |

— = not tested. Standard Nano uses MTP; Nano-A’s deployed profile leaves it off. The experimental row links to its own same-session MTP-off control. See the [baseline reports](baselines/462854e/README.md) and update comparisons below.

## Update `e10cb1f`

2026-12-31 · [`8d4999e`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494) → [`e10cb1f`](https://github.com/Megla123/Scream-P100/commit/e10cb1f6f5f4fc1752d6764265d5e707c5ef7f0c) · [Full update report](updates/e10cb1f/README.md)

Before → after, in **tokens/s**, with percentage change. BetterBench numbers come from the long test.

| Model | [Scream-P100 fresh decode](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py#L155-L163) | BetterBench combined decode | BetterBench 16K-target prefill | BetterBench 4-request aggregate |
|---|---:|---:|---:|---:|
| [Mistral 5 Nano · CPU expert offload](updates/e10cb1f/mistral5-nano/README.md) | 116.56 → 135.45 (+16.2%) | 146.18 → 163.43 (+11.8%) | 1,480.25 → 1,478.44 (−0.1%) | Not tested |

Standard Nano was promoted with two CPU expert workers per GPU. On `e10cb1f` alone, enabling offload improved BetterBench long combined decode by **9.3%**. Nano-A was not changed.

## Update `5b953d1`

2026-12-31 · [`462854e`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164) → [`5b953d1`](https://github.com/Megla123/Scream-P100/commit/5b953d15ad66ac1fa1f270327ddcd2a4b8ca741b) · [Full update report](updates/5b953d1/README.md)

Before → after, in **tokens/s**, with percentage change. BetterBench numbers come from the long test.

| Model | [Scream-P100 fresh decode](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py#L155-L163) | BetterBench combined decode | BetterBench 16K-target prefill | BetterBench 4-request aggregate |
|---|---:|---:|---:|---:|
| [Glimmer](updates/5b953d1/glimmer/README.md) | 73.80 → 90.57 (+22.7%) | 102.83 → 134.02 (+30.3%) | 489.42 → 488.26 (−0.2%) | Not tested |
| [Glimmer-A](updates/5b953d1/glimmer-a/README.md) | 74.56 → 91.72 (+23.0%) | 101.78 → 134.90 (+32.5%) | 488.31 → 487.50 (−0.2%) | Not tested |

Both variants were promoted after the update improved decode and passed text and vision smoke checks. Each comparison reuses the saved baseline for the same model and profile.

## Update `8d4999e`

2026-12-30 · [`462854e`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164) → [`8d4999e`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494) · [Full update report](updates/8d4999e/README.md)

Before → after, in **tokens/s**, with percentage change.

| Model | [Scream-P100 fresh decode](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py#L155-L163) | BetterBench combined decode | BetterBench 16K-target prefill | BetterBench 4-request aggregate |
|---|---:|---:|---:|---:|
| [Qwen4-35B-A3B](updates/8d4999e/qwen4/README.md) | 150.77 → 228.70 (+51.7%) | 153.41 → 284.63 (+85.5%) | 1,834.18 → 1,836.62 (+0.1%) | 211.78 → 281.78 (+33.1%) |
| [Qwen4-A](updates/8d4999e/qwen4-a/README.md) | 153.03 → 236.87 (+54.8%) | 154.89 → 276.11 (+78.3%) | 1,843.23 → 1,844.76 (+0.1%) | 207.95 → 278.44 (+33.9%) |
| [Mistral 5 Nano](updates/8d4999e/mistral5-nano/README.md) | 98.14 → 116.56 (+18.8%) | 101.97 → 146.18 (+43.3%) | 1,425.34 → 1,480.25 (+3.9%) | Not tested |
| [Mistral 5 Nano-A](updates/8d4999e/mistral5-nano-a/README.md) | 72.00 → 75.13 (+4.3%) | 73.09 → 82.51 (+12.9%) | 1,396.03 → 1,457.23 (+4.4%) | Not tested |

Standard Nano switched MTP on in this update, so its deltas describe the rollout, not just the code change.

## Test machine

- **2× Tesla P100 PCIe 16 GiB**, each on PCIe Gen3 ×8, with a 250 W configured cap per P100.
- Intel Core i5-11400F, 64 GB DDR4-3467, MSI MEG Z490 UNIFY.
- Ubuntu 24.04.5 LTS, Linux `7.0.0-56-generic`, NVIDIA `580.196.07`, CUDA 12.9 toolchain.
- Model weights on a Linux NVMe SSD. The additional GTX 1080 Ti was not used for inference.

See [methodology](METHODOLOGY.md) for both benchmark procedures. Each model page has a **Scream-P100 upstream benchmark** section for issue references; BetterBench numbers are listed separately.

Open the interactive BetterBench charts from the [GitHub Pages report index](https://adude00.github.io/scream-p100-benchmarks/). If Pages is not available, download the standalone HTML from the model's `before/` and `after/` folders and open it locally. The report renderer is from BetterBench ([Apache 2.0 license](BetterBench-LICENSE.txt)).
