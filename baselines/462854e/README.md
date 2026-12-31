# Baselines at `462854e`

Run date(s): **2026-12-30, 2026-12-31** · [Full engine commit](https://github.com/Megla123/Scream-P100/commit/462854e0f9a7c4a9f26f3bb06a3dff5788570164) · [Methodology](../../METHODOLOGY.md)

Single-build measurements in **tokens/s**, not before/after comparisons. BetterBench headline values are from its longer stage.

| Model | [Scream-P100 fresh decode](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py#L155-L163) | BetterBench combined decode | BetterBench 16K-target prefill |
|---|---:|---:|---:|
| [Glimmer](glimmer/README.md) | 73.80 | 102.83 | 489.42 |
| [Glimmer-A](glimmer-a/README.md) | 74.56 | 101.78 | 488.31 |
| [QFN · ESP off · normal Engram](qfn-esp-off/README.md) | 57.00 | 50.91 | 990.25 |
| [QFN · ESP on · normal Engram](qfn/README.md) | 55.58 | 49.28 | 992.15 |
| [QFN · ESP on · Q8_0 Engram](qfn-ple-q8/README.md) | 54.85 | 49.92 | 987.95 |
