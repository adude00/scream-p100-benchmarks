# Nano-A with the stock MTP sidecar

**Historical experiment on the retired Nano-A**, which has since been replaced by [Chonk-A](../../updates/e10cb1f/chonk-a/README.md). On 2026-12-31, both runs used the same abliterated NemoChonk weights, 262,144-token context profile, and [engine commit `8d4999e`](https://github.com/Megla123/Scream-P100/commit/8d4999e9860acabf9829afa1e2625f9d92425494). The on arm used the MTP sidecar shipped for standard NemoChonk Preview. See the [benchmark methodology](../../METHODOLOGY.md).

| Metric | MTP off (tok/s) | MTP on (tok/s) | Change |
|---|---:|---:|---:|
| BetterBench combined decode | 82.90 | 91.84 | +10.8% |
| BetterBench 16K-target prefill | 1,454.14 | 1,437.78 | −1.1% |
| Scream-P100 fresh decode | 75.25 | 76.28 | +1.4% |

The stock head accepted 11,461 of 15,651 drafts (73.2%). Upstream Python edit decode fell 5.4% and long-output decode fell 4.9%, so the gain was workload-dependent. The MTP-off figures here are from the same-session control, not the earlier engine-update run.

[Full workload tables](comparison.md)

| Arm | BetterBench quick | BetterBench longer | Upstream timing JSON |
|---|---|---|---|
| MTP off | [HTML](https://adude00.github.io/scream-p100-benchmarks/experiments/20261231-nano-a-mtp/off/quick.html) · [JSON](off/quick.json) | [HTML](https://adude00.github.io/scream-p100-benchmarks/experiments/20261231-nano-a-mtp/off/long.html) · [JSON](off/long.json) | [JSON](off/scream-native.json) |
| MTP on | [HTML](https://adude00.github.io/scream-p100-benchmarks/experiments/20261231-nano-a-mtp/on/quick.html) · [JSON](on/quick.json) | [HTML](https://adude00.github.io/scream-p100-benchmarks/experiments/20261231-nano-a-mtp/on/long.html) · [JSON](on/long.json) | [JSON](on/scream-native.json) |

If GitHub Pages is unavailable, download the standalone reports from the [off](off/) and [on](on/) folders.
