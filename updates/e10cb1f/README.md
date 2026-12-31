# Scream-P100 update `e10cb1f`

2026-12-31 · [`8d4999e`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494) → [`e10cb1f`](https://github.com/Megla123/Scream-P100/commit/e10cb1f6f5f4fc1752d6764265d5e707c5ef7f0c). See the [project overview](../../README.md) for hardware and [methodology](../../METHODOLOGY.md) for test procedures.

Before/after speeds are in tokens/s. Upstream fresh decode is from the pinned Scream-P100 benchmark; BetterBench values come from the long test.

| Model | Scream-P100 fresh decode | BetterBench combined decode | BetterBench 16K-target prefill | BetterBench 4-request aggregate |
|---|---:|---:|---:|---:|
| [Mistral 5 Nano · CPU expert offload](mistral5-nano/README.md) | 116.56 → 135.45 (+16.2%) | 146.18 → 163.43 (+11.8%) | 1,480.25 → 1,478.44 (−0.1%) | Not tested |
| [Nano-A → Chonk-A](chonk-a/README.md) | 75.13 → 131.75 (+75.4%) | 82.51 → 164.99 (+100.0%) | 1,457.23 → 1,481.40 (+1.7%) | Not tested |

Standard Nano kept its MXFP4 weights, MTP drafter, and 262,144-token context profile. The promoted configuration uses two CPU expert workers per GPU (`M5N_CPU=2`). Its comparison reuses the saved baseline from the previous deployed build.

On the same `e10cb1f` build, the independent offload-off vs. offload-on comparison improved BetterBench long combined decode from 149.58 to 163.43 tok/s (+9.3%), while 16K-target prefill went from 1,485.29 to 1,478.44 tok/s (−0.5%). The retired Nano-A was replaced separately by Chonk-A. That row includes new model weights and changes to MTP and CPU offload as well as the engine update.
