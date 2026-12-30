# Benchmark methodology

These are sequential before/after runs on one GPU host with one engine serving at a time. They are **not interleaved or statistically paired A/B tests**. Each comparison uses the same model variant, quantization, context and benchmark settings, except for any runtime changes explicitly listed on the model's result page. In particular, standard Mistral 5 Nano's new setup enables its MTP drafter; that result is a rollout comparison, not a kernel-only comparison.

## Upstream Scream-P100 benchmark (for issue reports)

For new update comparisons, run upstream [`bench/bench.py`](https://github.com/Megla123/Scream-P100/blob/8d4999e9860acabf9829afa1e2625f9d92425494/bench/bench.py) **once per build, after BetterBench**. Both arms use the same unmodified script revision and the same clean [Strata v0.2.9 corpus](https://github.com/Niko1221/Strata/commit/c62d5e3a15b40ea51c96aae9e8d36928965f53ab). The command for each build is:

```sh
python3 bench/bench.py --url http://HOST:PORT --model MODEL_ID \
  --strata-dir /path/to/strata-v0.2.9 --tests fresh,edit,long,medium --timeout 300 \
  --out scream-native.json
```

- `fresh`: aggregate decode over the script's fresh prompts, using server timing.
- `edit`: Python and Markdown edits; the upstream script averages the second and third runs.
- `long`: prompt read and generation speeds on a 120,000-character input slice.
- `medium`: multi-turn prompt read speeds. The step labels are added **characters**, not tokens; actual read token counts are in the JSON.

For an issue, link to the model's **Scream-P100 upstream benchmark** section and include both engine commits. These values come from the server’s `timings` fields and should not be compared directly to BetterBench’s streaming measurements. The original December 30 comparisons predate this step. Later upstream measurements on those commits are marked as a separate backfill.

## BetterBench (internal decision benchmark)

The December 30 runs used [BetterBench](https://github.com/GGZ14/BetterBench) **26.12.2.2**, pinned to [`fee1c8078f8c6ce1a90ad02a68e666a219a40a2f`](https://github.com/GGZ14/BetterBench/commit/fee1c8078f8c6ce1a90ad02a68e666a219a40a2f), with the matching bundled corpus. We verify server readiness and model ID and run two stages in order:

1. **Quick:** code-only single-stream decode (`--quick --categories code`) plus a single synthetic prefill target of 16,000 tokens. Decode uses one warmup and five measured requests. Prefill uses one warmup and three measured requests. The prefill prompt is synthetic and independent of the code category.
2. **Longer:** `--quick` runs all eight single-stream categories, one warmup and five measured requests each. The normal prefill sweep targets 2K, 8K, 16K, 32K and 64K, with two warmups and eight measured requests per depth. Mistral runs use `--no-concurrency`. Qwen4 four-chat runs add a concurrency sweep at **1, 2 and 4** in-flight requests, with 48 requests per level.

Sampling uses BetterBench's default settings for this revision, with the same configuration on both builds. The exact configuration and per-request timing samples are in the JSON artifacts. Each run uses generated prompts for prefill to avoid reusing fixed prompt prefixes; OS page-cache and thermal state may still differ between sequential runs.

## Reading the numbers

- **Combined decode** is BetterBench’s own single-stream score for the longer run: a weighted average of category medians, in tokens/s. The pinned defaults are code 30%, reasoning 20%, prose and JSON 15% each, and file edit and summarization 10% each. Chat and math are measured but not weighted in this score. Individual category results, including code, are still available.
- **Prefill and category decode** values are medians in tokens/s. The prefill label is the target length, not the tokenizer's actual token count. The HTML and JSON include actual prompt lengths.
- **Concurrency throughput** is aggregate completed tokens divided by elapsed sweep time. It is not the median speed of one response. Successful request counts are listed next to it.
- Five decode samples per category are useful for screening but don't support strong tail-latency or small-delta claims. The reported deltas are descriptive, not confidence intervals.
- Raw JSON and offline HTML reports preserve timing samples and benchmark settings; private hostnames, local endpoints, and local paths are not included.
