# Scream-P100 benchmark results

## Current results

Speeds in **tokens/s** on **2× Tesla P100 PCIe 16 GiB**. Select a configuration for its full report.

| Model / configuration | Engine commit | [Scream-P100 fresh decode](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py#L155-L163) | BetterBench combined decode | BetterBench 16K-target prefill | BetterBench 4-request aggregate |
|---|---|---:|---:|---:|---:|
| [Qwen4-35B-A3B](updates/b2d90c0/qwen4/README.md) | `b2d90c0` | 254.91 | 304.48 | 2,207.33 | 339.89 |
| [Qwen4-A](updates/b2d90c0/qwen4-a/README.md) | `b2d90c0` | 243.59 | 276.27 | 2,207.18 | 325.69 |
| [Mistral 5 Nano · CPU expert offload](updates/e10cb1f/mistral5-nano/README.md) | `e10cb1f` | 135.45 | 163.43 | 1,478.44 | — |
| [Chonk-A · CPU expert offload + MTP](updates/e10cb1f/chonk-a/README.md) | `e10cb1f` | 131.75 | 164.99 | 1,481.40 | — |
| [Glimmer](updates/2b48195/glimmer/README.md) | `2b48195` | 89.73 | 140.06 | 492.81 | — |
| [Glimmer-A](updates/2b48195/glimmer-a/README.md) | `2b48195` | 87.69 | 130.77 | 491.39 | — |
| [QFN · ESP off · normal Engram](baselines/462854e/qfn-esp-off/README.md) | `462854e` | 57.00 | 50.91 | 990.25 | — |
| [QFN · ESP on · normal Engram](baselines/462854e/qfn/README.md) | `462854e` | 55.58 | 49.28 | 992.15 | — |
| [QFN · ESP on · Q8_0 Engram](baselines/462854e/qfn-ple-q8/README.md) | `462854e` | 54.85 | 49.92 | 987.95 | — |

— = not tested. Standard Nano and Chonk-A use the stock MTP sidecar. Chonk-A replaces the retired Nano-A; the [earlier Nano-A MTP experiment](experiments/20261231-nano-a-mtp/README.md) is archived. See the [baseline reports](baselines/462854e/README.md) and update comparisons below.

## Engine and model details

These are the profiles used in the results above. The context column is the configured token limit, not the model's advertised maximum. Engram / PLE shows the on-disk GGUF table precision, separate from the main weight quantization. Quantization links point to the model files or their source repository.

| Model / configuration | Engine | Model quantization and source | Engram / PLE table | Drafter | Context (tokens) | Profile notes |
|---|---|---|---|---|---:|---|
| Qwen4-35B-A3B | [`q4e`][engine-q4e-b2] | [`UD-Q4_K_XL` · Unsloth][weights-qwen4] | `IQ4_NL` | Built-in MTP (`nextn`) | 786,432 | Updated P100 four-chat performance settings |
| Qwen4-A | [`q4e`][engine-q4e-b2] | [`UD-Q4_K_XL` · SC117 abliterated][weights-qwen4-a] | `IQ4_NL` | Built-in MTP (`nextn`) | 786,432 | Updated P100 four-chat performance settings; manually promoted |
| Mistral 5 Nano · CPU expert offload | [`m5n`][engine-m5n] | [`MXFP4` experts, `Q8_0` dense weights · ggml-org][weights-nano] | — | Stock MTP sidecar | 262,144 | Two CPU expert workers per GPU |
| Chonk-A · CPU expert offload + MTP | [`m5n`][engine-m5n] | [`UD-Q4_K_XL` · Simplepotat (`MXFP4` experts, `Q8_0` dense weights)][weights-chonk-a] | — | [Standard Nano MTP sidecar][weights-nano] | 262,144 | Two CPU expert workers per GPU; replaces Nano-A |
| Glimmer | [`mg`][engine-mg] | [`INT4-Q4_K` · Meta][weights-glimmer] | — | [DFlash 2 · `INT4-Q4_K`][weights-glimmer] | 262,144 | GPU peer-to-peer |
| Glimmer-A | [`mg`][engine-mg] | [`UD-Q4_K_XL` · Huihui abliterated][weights-glimmer-a] | — | [Standard Glimmer DFlash 2 · `INT4-Q4_K`][weights-glimmer] | 262,144 | GPU peer-to-peer |
| QFN · ESP off · normal Engram | [`strata-split-2`][engine-qfn] | [GSQ-RCO `IQ3_S` · ISTA-DASLab][weights-qfn] | `IQ4_NL` (stock) | MTP | 262,144 | Batch 2, host exchange; ESP off |
| QFN · ESP on · normal Engram | [`strata-split-2`][engine-qfn] | [GSQ-RCO `IQ3_S` · ISTA-DASLab][weights-qfn] | `IQ4_NL` (stock) | MTP | 262,144 | Batch 2, host exchange; ESP on |
| QFN · ESP on · Q8_0 Engram | [`strata-split-2`][engine-qfn] | [GSQ-RCO `IQ3_S` · ISTA-DASLab][weights-qfn] | [`Q8_0` replacement · Unsloth][weights-qfn-q8] | MTP | 262,144 | Batch 2, host exchange; ESP on |

[engine-q4e-b2]: https://github.com/Megla123/Scream-P100/tree/b2d90c00b2b01b5601c9061bd548e28d989e1902/engine-q4e
[engine-m5n]: https://github.com/Megla123/Scream-P100/tree/e10cb1f6f5f4fc1752d6764265d5e707c5ef7f0c/engine-m5n
[engine-mg]: https://github.com/Megla123/Scream-P100/tree/2b48195e86f40ee86df9f6cf2531ba11b91c6e05/engine-mg
[engine-qfn]: https://github.com/Megla123/Scream-P100/tree/462854e0f9a7c4a9f26f3bb06a3dff5788570164/engine
[weights-qwen4]: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/400b9113d44de8dfb8541a690aebbeaf8f597d3b/UD-Q4_K_XL
[weights-qwen4-a]: https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF/tree/4506910f25535c114bb2139213518677e6c1335e/UD-Q4_K_XL
[weights-nano]: https://huggingface.co/ggml-org/NemoChonk-Nano-95B-A7B-Preview-GGUF/tree/f3fb9c7ea5b4f026692ac12c81666e7692a6ed2b
[weights-chonk-a]: https://huggingface.co/Simplepotat/NemoChonk-Nano-95B-A7B-Preview-abliterated-GGUF/tree/b040cd268d72445ea2c600bbaf8302509019ba54/UD-Q4_K_XL
[weights-glimmer]: https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF/tree/916bf4e6737f6e99751310a7d4c569f21da516aa
[weights-glimmer-a]: https://huggingface.co/huihui-ai/Huihui-Muse-Glimmer-1.5-30B-abliterated-GGUF/tree/d3685fa8d3c0b98cef23ab6851b7c796dce00d6b
[weights-qfn]: https://huggingface.co/ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF/tree/ed59f92082b1e93c0e96d60a8b11aab089b52f09
[weights-qfn-q8]: https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/blob/c44ea0139ac6abaff6900c8affd52073db893bb4/engram/Qwen3.8-Flash-Next-engram-Q8_0.gguf_file

## Update `b2d90c0`

2027-01-01 · [`8d4999e`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494) → [`b2d90c0`](https://github.com/Megla123/Scream-P100/commit/b2d90c00b2b01b5601c9061bd548e28d989e1902) · [Full update report](updates/b2d90c0/README.md)

Before → after, in **tokens/s**, with percentage change. BetterBench numbers come from the long test.

| Model | [Scream-P100 fresh decode](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py#L155-L163) | BetterBench combined decode | BetterBench 16K-target prefill | BetterBench 4-request aggregate |
|---|---:|---:|---:|---:|
| [Qwen4-35B-A3B](updates/b2d90c0/qwen4/README.md) | 228.70 → 254.91 (+11.5%) | 284.63 → 304.48 (+7.0%) | 1,836.62 → 2,207.33 (+20.2%) | 281.78 → 339.89 (+20.6%) |
| [Qwen4-A](updates/b2d90c0/qwen4-a/README.md) | 236.87 → 243.59 (+2.8%) | 276.11 → 276.27 (+0.1%) | 1,844.76 → 2,207.18 (+19.6%) | 278.44 → 325.69 (+17.0%) |

Both variants use the updated P100 performance settings. Standard Qwen4 passed the promotion gate. Qwen4-A was manually promoted after production smoke checks despite a **15.7% chat-decode regression**. The saved baselines were not rerun.

## Update `2b48195`

2027-01-01 · [`462854e`](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164) → [`2b48195`](https://github.com/Megla123/Scream-P100/commit/2b48195e86f40ee86df9f6cf2531ba11b91c6e05) · [Full update report](updates/2b48195/README.md)

Before → after, in **tokens/s**, with percentage change. BetterBench numbers come from the long test.

| Model | [Scream-P100 fresh decode](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py#L155-L163) | BetterBench combined decode | BetterBench 16K-target prefill | BetterBench 4-request aggregate |
|---|---:|---:|---:|---:|
| [Glimmer](updates/2b48195/glimmer/README.md) | 73.80 → 89.73 (+21.6%) | 102.83 → 140.06 (+36.2%) | 489.42 → 492.81 (+0.7%) | Not tested |
| [Glimmer-A](updates/2b48195/glimmer-a/README.md) | 74.56 → 87.69 (+17.6%) | 101.78 → 130.77 (+28.5%) | 488.31 → 491.39 (+0.6%) | Not tested |

`5b953d1` was skipped as the stable release because of the [Glimmer-A tool-name issue (#150)](https://github.com/Megla123/Scream-P100/issues/150). Both variants now use the fixed `2b48195` build. The `462854e` baselines were reused, not rerun.

## Update `e10cb1f`

2026-12-31 · [`8d4999e`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494) → [`e10cb1f`](https://github.com/Megla123/Scream-P100/commit/e10cb1f6f5f4fc1752d6764265d5e707c5ef7f0c) · [Full update report](updates/e10cb1f/README.md)

Before → after, in **tokens/s**, with percentage change. BetterBench numbers come from the long test.

| Model | [Scream-P100 fresh decode](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py#L155-L163) | BetterBench combined decode | BetterBench 16K-target prefill | BetterBench 4-request aggregate |
|---|---:|---:|---:|---:|
| [Mistral 5 Nano · CPU expert offload](updates/e10cb1f/mistral5-nano/README.md) | 116.56 → 135.45 (+16.2%) | 146.18 → 163.43 (+11.8%) | 1,480.25 → 1,478.44 (−0.1%) | Not tested |
| [Nano-A → Chonk-A](updates/e10cb1f/chonk-a/README.md) | 75.13 → 131.75 (+75.4%) | 82.51 → 164.99 (+100.0%) | 1,457.23 → 1,481.40 (+1.7%) | Not tested |

Standard Nano was promoted with two CPU expert workers per GPU; on `e10cb1f` alone, enabling offload improved its BetterBench long combined decode by **9.3%**. Chonk-A replaced Nano-A with new abliterated weights, two CPU expert workers per GPU, and the stock MTP sidecar. Its row compares the full deployments, not just the engine change.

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
- Ubuntu 24.04.5 LTS, Linux `7.0.0-56-generic`, CUDA 12.9 toolchain. NVIDIA `580.196.07` on earlier runs, `580.196.11` on the `2b48195` and `b2d90c0` runs.
- Model weights on a Linux NVMe SSD. The additional GTX 1080 Ti was not used for inference.

See [methodology](METHODOLOGY.md) for both benchmark procedures. Each model page has a **Scream-P100 upstream benchmark** section for issue references; BetterBench numbers are listed separately.

Open the interactive BetterBench charts from the [GitHub Pages report index](https://adude00.github.io/scream-p100-benchmarks/). If Pages is not available, download the standalone HTML from the model's `before/` and `after/` folders and open it locally. The report renderer is from BetterBench ([Apache 2.0 license](BetterBench-LICENSE.txt)).
