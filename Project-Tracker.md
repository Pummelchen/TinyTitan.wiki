<img src="assets/wordmark.svg" alt="NVMAI" height="34">

# Project Tracker

One page for everything that is *not* finished: planned work, work blocked on
hardware or disk, observations that were never explained, traps that have
already cost time once, and ideas parked for later.

This page is engineering-facing. The rest of the wiki describes NVMAI as it
ships today; nothing here is a promise, a roadmap commitment, or a supported
feature. Every claim carries the measurement it came from, and anything
unmeasured says so.

---

## 1. Recently closed

| | |
| --- | --- |
| **Qwen3.8-Flash-Next from Qwen's bf16 original** | **Fixed 2026-09-01** (`1cc393a`). Answers correctly; warm decode 6.73 tok/s reproduces the published 6.82. |

The converter is now the supported path, so NVMAI no longer depends on a
third-party MLX repack for this model.

The cause was a convention, not arithmetic. `Qwen3_5RMSNorm` initialises its
parameter to zeros and computes `normalized * (1.0 + weight)`, so the
checkpoint stores the *offset from one*, not the gain. The runtime multiplies
by the stored value, so the +1 must be folded at conversion -- which MLX does
and we did not, leaving gamma wrong by one on 148 tensors: all 97
hyper-connection norms, the three PLE norms, and QSA's `q_norm`/`k_norm` and
indexer layernorms. `linear_attn.norm` is correctly excluded, being
`Qwen3NextRMSNormGated`, which uses `weight` directly.

The same commit fixed the MTP `pre_fc` norms, which were being quantised where
the working build passes them through and needed the same fold.
`3cc8a59`'s stray `NVMAI_ABLATE_HC` / `NVMAI_HC_REPEAT` diagnostics were
removed in `13bbcb1`; both Ornith goldens stayed byte-identical.

**Verified after the fix:** " Paris. The capital of Germany is Berlin. The
capital of Italy is Rome."; `"1 2 3 4 5 6 7"` -> `" 8 9 10 11"`; full-stack
position-0 parity across all 48 layers with stack-out cosine 0.99998; stateful
sequence parity 0.998-0.99998 where it had been 0.96, now predicting the
prompt's own next tokens.

**Why every check had passed** -- this is the part worth keeping. The install
matched the checkpoint at cosine 1.000000 because the checkpoint genuinely
stores that form; the weights were never wrong, the interpretation was. Names,
per-tensor bit widths, the `gate_up` split, the 95.4 GiB n-gram table and the
PLE constants all matched the known-good build because none of them is the
affected quantity. Even running `transformers`' own modules on our weights
passed, because the hyper-connection, PLE and QSA ground truths were built from
*transcribed* norm classes that carried the same assumption.

What isolated it was running the numpy reference on the known-good build's
weights over HTTP range requests -- identical code, different weights,
` Paris` -- and then comparing the two installs **directly**, which had never
been done because both had been compared against the checkpoint instead.

`tools/reconcile_snapshot.py --check` now reports the fold state (`ad5525e`),
so an unfolded snapshot is caught rather than repacked.

### Left over

- `.build/qwen38-affine` (72.9 GB of shards) predates the fix and is
  **unfolded across all 17 shards**. It carries a `STALE-README.txt`, and the
  verifier flags it. It is not needed for the 8-bit build, which re-runs the
  converter against the original.
- `models/qwen3.8-flash-next_125B_A6B_4Bit/model_weights.bin.prefold` is a
  3.2 GB backup of the broken state, kept only until someone is satisfied and
  safe to delete.

---

## 2. Planned work

Numbering follows `docs/v4.6-optimization-inventory.md`, which holds the full
detail for each.

| # | Item | Gate | Risk |
| --- | --- | --- | --- |
| 3 | chunk-1024 ANE variants | ANE prefill engages below 4,096 tokens without losing to GPU | low |
| 4 | MoE prefill tiles | one GPU counter profile before any kernel work | low |
| 9 | exact block-wise attention merge | matches dense within fp16 tolerance; a today-refused prompt completes | low |
| 10 | online in-process A/B tuner | converges to the known-good config; never latches a regression | medium |
| 11 | adaptive resident/ring split | beats best-fixed at ≥2 budgets; hit rate ≥ 89.7% | higher |
| 12 | churn-stable residency priority | fewer evictions at equal-or-better hit rate | low |

**Items 9–12 come from
[`RaymondHuang210129/llama.cpp-adaptive-kv-streaming`](https://github.com/RaymondHuang210129/llama.cpp-adaptive-kv-streaming)**
(branch `feature/adaptive-kv-stream`). That is research code validated on one
GPU, one model, one quantization pair and one server slot; none of its
benchmark numbers are reproduced here or relied on.

Item 9 is the one that removes a shipped limitation: `599d454` refuses contexts
past the window where dense attention is exact, and keeping each block's
partial result as `{max_logit, normalizer, unnormalized numerator}` and merging
by max-rescaling makes attention over arbitrarily long KV exact in bounded
memory. It is arithmetic, not CUDA, so it ports to Metal. It complements QSA
rather than replacing it — the 2,048-token indexer budget is the model's own
design, not our approximation.

Item 10's minimum-gain threshold in the source is 0.5%, which is far inside our
noise floor and **must be re-derived** before the tuner decides anything.

### Also planned, from the Qwen 3.8 port

- **Move the QSA indexer selections to the GPU.** They run on both prefill and
  decode now, so neither long prompts nor long generations are refused, but
  both selections are host computations behind a barrier. The current code is
  the reference to optimize against.
- **Raise the expert slot budget.** At 512 experts and top-10 the route trace
  gives 65% hit at the default 64 slots and 78% at 128, where it saturates —
  against Qwen 3.6's 93.6% at 256 experts and top-8. 128 slots costs 15.8 GiB
  resident, so this is a memory decision, not a code one.
- **Issue the n-gram gather a token ahead.** It sits inline on the decode path.
  Recorded for completeness only: 5 KiB a token against the experts' hundreds
  of megabytes, so it is not where the time is.

### What does *not* transfer from the KV-streaming work

Recorded so it is not re-litigated: the transport design (pinned host to VRAM
over PCIe, `cudaMalloc` pools, Unified Memory interplay) and the residency cost
model. Unified memory has no VRAM/host split to manage, our bottleneck is NVMe
to RAM under `F_NOCACHE`, and their planner assumes every KV page is needed
every token. Routed experts are sparsely selected — ten of 512 — and reused, so
our problem is prediction, not bounded full scans.

---

## 3. Blocked on hardware or disk

| Blocked | Needs |
| --- | --- |
| Validation on M1, M2, M4, M5, M6 | those machines |
| ANE behaviour across chip generations | same |
| Qwen3.8-Flash-Next 8-bit build | ~39 GiB more free space, or an external SSD |
| Long-context parity beyond the exactness window | a machine that can hold the bf16 reference (~360 GB) |

**The chip-range claim is the one to watch.** The README and wiki state M1
through M6; all published measurements come from a single M3. Nothing is known
to be wrong on other chips — nothing has been tested on them. Treat the range
as a design intent, not a measured result, until someone runs the benchmark
suite on other hardware.

Long-context behaviour for Qwen 3.8 is verified only at a *lowered* budget,
where the sparse path engages after 67 tokens. The arithmetic is identical at
2,051, but nothing has been diffed against a reference at that length because
the reference cannot hold this model.

A related harness limit, not hardware: **steady-state decode past the ANE
handover transient has never been measured.** Every decode figure in the ANE
work is a ~60-token window, because the pinned benchmark prompt hits
end-of-turn early and cannot be made to generate more.

---

## 4. Unexplained observations

Open questions with real measurements behind them and no accepted cause.

### The ANE decode gap

Three hypotheses are tested and dead:

- handover wiring latency — 136 ms, cannot account for it;
- expert-cache eviction during prefill — wiring the cache across prefill
  measured identically, 3,139.9 ms of expert-I/O await against 3,128.7 ms;
- extra expert I/O — this was the documented claim and it is **false**. Decode
  reads the same bytes either way: 9.18 GiB at 70.5% hit with ANE off, 9.16 GiB
  at 70.6% with it on.

What differs is how long those identical reads take to complete: **859 ms of
await against 3,129 ms — same reads, 3.6x the wait.** The remaining candidate
is that Core ML's E5RT arenas are not actually returned at `releaseModels()`
and keep costing memory bandwidth or residency through decode. Nothing has
tested that.

### Residual −14.7% at 4-bit

After the allocation-time pin (`1b3fdfe`) the 4-bit ANE decode gap went from
−53.6% to −14.7%. The remainder is unexplained: first-token re-warm still
inside the measurement window, remaining ANE arena footprint, or drift.

### MTP width-2 verify cost

A width-2 verify measured **1.965x** a single token where the union model
predicts under 1.3x. Partly explained — `verifyGreedyPair` routes through
`executePrefillChunk`, so it runs the prefill machinery rather than the decode
scheduler — but **0.4–0.7x of the gap remains unaccounted for**.

---

## 5. Traps that have already cost time

Each of these produced a confident wrong conclusion at least once.

- **Benchmark noise is ±15% run-to-run.** Only interleaved within-run
  comparisons are load-bearing. Absolute numbers are not comparable across
  runs and must be re-taken on a verified-idle machine before publication.
- **Sequential config sweeps fake wins** through page-cache warming. Interleave
  arms, discard a warmup per arm, and always re-measure an unchanged config as
  a control.
- **GPU contention looks exactly like a regression.** A background game halved
  decode once. Check `ioreg` before believing any regression.
- **A full `swift test` starves `@MainActor` tests for 60–80 s.** Wall-clock
  waits in app tests are wrong by construction.
- **Top-k A/B is chaotic.** Compare sparse-selection paths at the first layer
  on shared input, never on downstream logits.
- **Dispatch-count arithmetic predicts cost badly here.** Folding two gates
  removed 192 encoders per token and recovered 0.59 ms, not the 3.8 ms that the
  usual ~20 µs per encoder implies — the real figure is nearer 3 µs.
- **Family constants silently carry over.** Four of five Qwen 3.8 porting bugs
  were Qwen 3.6 constants reused unchanged. Audit every baked function
  constant when adding a family.
- **The parity harness reads the same weights as the runtime.** Quantization is
  common-mode by design, which is a feature — but so is any weight-mapping or
  shared-architecture error, and those are then invisible. Ground-truth against
  `transformers`' own modules and against the source checkpoint, not only
  against the runtime.
- **Two false alarms from the Qwen 3.8 debug**, both measurement error, both
  worth not re-chasing: a "layer 0 GDN cosine 0.803" that compared a
  first-token reference against a position-1 dump, and a "PLE conv 2.6x
  magnitude" that compared a pre-silu value against a post-silu buffer.

---

## 6. Parked ideas

- **CPU co-execution** (`docs/cpu-coexecution-plan.md`). The GPU is idle over
  half of every decode token — occupancy 39.5–48.5% across six runs — and
  inter-command-buffer gaps are 18.9 ms of that, 53% of the idle. One thread
  orchestrates and seven sit idle; roughly half the memory bus is unused.
- **Per-tensor bit widths in the resident index.** Measured precision wins for
  the QSA indexer, `block_inject_weight` and `in_proj_a`/`in_proj_b` are
  currently unreachable: the runtime binds one pipeline per quantization slot
  and rejects per-tensor overrides. About 10 MB of tensors are involved.
- **Share `ngram_table.bin` between quantizations**
  (`docs/ngram-table-sharing-plan.md`). The table is 95.4 GiB and byte-identical
  across widths; sharing it saves 95 GiB of disk and about 102 GB of download
  for a second quantization.
- **MTP expert union** — closed on both models, kept here so it is not
  reopened: width-2 verify costs ~2.8x against a 2.0x ceiling, and 71%
  acceptance does not close that.
