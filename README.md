# Scream-P100 benchmark results

## Latest result

2026-12-30 · Build [`8d4999e`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494) on **2× Tesla P100 PCIe 16 GiB**. All speeds are in **tokens/s**. Select a model for the full results.

| Model | [Scream-P100 fresh decode](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py#L155-L163) | BetterBench combined decode | BetterBench 16K-target prefill | BetterBench 4-request aggregate |
|---|---:|---:|---:|---:|
| [Qwen4-35B-A3B](updates/8d4999e/qwen4/README.md) | 228.70 | 284.63 | 1,836.62 | 281.78 |
| [Qwen4-A](updates/8d4999e/qwen4-a/README.md) | 236.87 | 276.11 | 1,844.76 | 278.44 |
| [Mistral 5 Nano](updates/8d4999e/mistral5-nano/README.md) | 116.56 | 146.18 | 1,480.25 | Not tested |
| [Mistral 5 Nano-A](updates/8d4999e/mistral5-nano-a/README.md) | 75.13 | 82.51 | 1,457.23 | Not tested |

Scream-P100 and BetterBench measure different workloads. Standard Nano was tested with MTP on; Nano-A with MTP off.

### Baselines at `462854e`

[Baseline reports](baselines/462854e/README.md) · Current speeds for deployments not covered by the update below, in **tokens/s**.

| Model | [Scream-P100 fresh decode](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py#L155-L163) | BetterBench combined decode | BetterBench 16K-target prefill |
|---|---:|---:|---:|
| [Glimmer](baselines/462854e/glimmer/README.md) | 73.80 | 102.83 | 489.42 |
| [Glimmer-A](baselines/462854e/glimmer-a/README.md) | 74.56 | 101.78 | 488.31 |
| [QFN · ESP off · normal Engram](baselines/462854e/qfn-esp-off/README.md) | 57.00 | 50.91 | 990.25 |
| [QFN · ESP on · normal Engram](baselines/462854e/qfn/README.md) | 55.58 | 49.28 | 992.15 |
| [QFN · ESP on · Q8_0 Engram](baselines/462854e/qfn-ple-q8/README.md) | 54.85 | 49.92 | 987.95 |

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
