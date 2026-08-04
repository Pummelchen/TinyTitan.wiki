# Experiment Inventory

> This archive preserves the original TurboFieldfare optimization evidence.
> Most experiments predate NVMAI's Qwen 3.6 and higher-bit support. Production
> status describes the inherited runtime decision unless the entry explicitly
> names Qwen or NVMAI.

This is the curated experiment and decision index behind [Optimizing a 14.3 GB
model for an 8 GB machine](Optimization-Journey). It records what shipped,
what worked only under a named condition, what failed, what a stronger gate
later reversed, and what the project never attempted.

Most readers should start with the article above. Use this inventory to find
the variants, controls, measurements, and final disposition of a specific
experiment. The entries are design archaeology, not an independent reproduction
package. Raw logs, traces, working plans, and project-state documents are not
part of this curated record.

The companion [implementation reference ledger](Implementation-References)
records the external model implementations, papers, kernels, and systems that
materially shaped the work, including sources that informed rejected paths.

## How to read the inventory

Each experiment has a stable ID and a detailed summary. The summary states the
hypothesis, variants, measured evidence, later reversal when applicable, final
disposition, and reusable lesson.

| Disposition | Meaning |
| --- | --- |
| Production | Survives in the default runtime or frozen M2 reference profile. |
| Conditional | Helps only on a named host, workload, flag, or memory budget. |
| Rejected | Measured and not promoted. |
| Correctness repair | Required for valid output, independent of speed. |
| Reversed rejection | A better gate invalidated an early rejection; the later candidate shipped. |
| Scope decision | Deliberately not attempted. |
| Unexecuted hypothesis | Plausible idea without a completed runtime gate. |

## Terms used in the summaries

Common abbreviations: **cb1/cb2** are the first and second command-buffer
phases; **TG** is a threadgroup; **SIMDgroup** is Metal's lockstep execution
group; **GEMV** is matrix-vector multiplication; **QMM** is quantized matrix
multiplication; **MPP** is Apple's Metal Performance Primitives tensor path;
**GQA** is grouped-query attention; **SWA** is sliding-window attention;
**PSO** is a pipeline state object; **TTFT** is time to first token; **RSS** is
resident set size; and **NLL** is negative log-likelihood. See
[System design](System-Design) for how these pieces fit together.

## Summary package

| Area | Summary | Entries |
| --- | --- | ---: |
| Model installation and expert I/O | [Remote repack, `pread`, hints, compression, and speculative I/O](Experiment-01-Model-Installation-and-Expert-IO) | 10 |
| Decode MoE, INT4, and router | [Persistent MoE, vectorization, router, and rejected geometries](Experiment-02-Decode-MoE-INT4-and-Router) | 18 |
| Expert cache and layout | [Replacement policy, capacity, prediction, and disk layout](Experiment-03-Expert-Cache-Prediction-and-Layout) | 9 |
| RDADVISE | [The complete short-win to long-context-rejection arc](Experiment-04-RDADVISE) | 7 |
| Attention and KV cache | [Split attention, MLX geometry, K4/V4, and FP16 ring](Experiment-05-Attention-and-KV-Cache) | 14 |
| Prefill | [Chunking, MPP, routed MoE, overlap, attention, and allocation experiments](Experiment-06-Prefill) | 17 |
| Fusions and orchestration | [Targeted fusions, head variants, queues, and synchronization](Experiment-07-Fusions-Head-and-Orchestration) | 15 |
| Sampling and output | [Gumbel sampling, tokenizer caching, and detokenization](Experiment-08-Sampling-Tokenization-and-Output) | 4 |
| Validation methodology | [False rejections, holdouts, thermal state, and benchmark artifacts](Experiment-09-Validation-and-Measurement) | 9 |
| **Total** | | **103** |

## All 103 experiments

### Model installation and expert I/O

| Experiment | Key evidence | Disposition |
| --- | --- | --- |
| [IO-01](Experiment-01-Model-Installation-and-Expert-IO#io-01) — `mmap` versus `pread` | Cold expert: 9.88 ms versus 2.79 ms; full simulation 0.50 versus 3.97 tok/s. | Production; parallel bounded `pread`. |
| [IO-02](Experiment-01-Model-Installation-and-Expert-IO#io-02) — Parallel reads and coalescing | About 1.13 to 2.08 to 2.13 tok/s through the two stages. | Production. |
| [IO-03](Experiment-01-Model-Installation-and-Expert-IO#io-03) — Darwin file hints | `F_RDAHEAD=0` and `F_NOCACHE` neutral; RDADVISE probe promising. | Rejected; RDADVISE gated separately. |
| [IO-04](Experiment-01-Model-Installation-and-Expert-IO#io-04) — Dedicated I/O executor | Best executor 8.59 ms versus existing 8.42 ms. | Rejected. |
| [IO-05](Experiment-01-Model-Installation-and-Expert-IO#io-05) — Custom I/O worker pool | Repeated four-worker pairs were mixed. | Rejected; normal parallel miss reads retained. |
| [IO-06](Experiment-01-Model-Installation-and-Expert-IO#io-06) — `mlock` | Recovered 0 ms; skipping streaming recovered 12-14 ms. | Rejected; contention, not eviction. |
| [IO-07](Experiment-01-Model-Installation-and-Expert-IO#io-07) — Expert compression | Zstandard about 10%; LZ4 0.06%. | Rejected. |
| [IO-08](Experiment-01-Model-Installation-and-Expert-IO#io-08) — Speculative reads | Probe reached 10.63 GB/s; decode fell 4.937 to 4.742 tok/s. | Rejected. |
| [IO-09](Experiment-01-Model-Installation-and-Expert-IO#io-09) — MTLIO | Warm 13.1-13.3 GB/s; only 5.4-7.5% of misses fully warm. | Rejected for runtime. |
| [IO-10](Experiment-01-Model-Installation-and-Expert-IO#io-10) — Remote streaming repack | 14,952,958,284 bytes, 229 ranges, 524,288-byte heap bounds. | Production. |

### Decode MoE, INT4, and router

| Experiment | Key evidence | Disposition |
| --- | --- | --- |
| [DEC-01](Experiment-02-Decode-MoE-INT4-and-Router#dec-01) — One SIMDgroup per row | Bundled row-SIMD and wider-MoE-TG stage: 2.131 to 2.188 tok/s. | Production; contribution not isolated. |
| [DEC-02](Experiment-02-Decode-MoE-INT4-and-Router#dec-02) — Cooperative MoE row | cb2 about 230 to 527 ms. | Rejected. |
| [DEC-03](Experiment-02-Decode-MoE-INT4-and-Router#dec-03) — Persistent multi-TG MoE | cb2 239 to 60 ms; 2.188 to 3.313 tok/s. | Production. |
| [DEC-04](Experiment-02-Decode-MoE-INT4-and-Router#dec-04) — Initial 16-slot cache | I/O 166 to 88 ms; 3.313 to 4.261 tok/s. | Production; 16-slot capacity. |
| [DEC-05](Experiment-02-Decode-MoE-INT4-and-Router#dec-05) — Shared-MLP/I/O overlap | cb2 62 to 48 ms; 4.404 to 4.736 tok/s. | Production. |
| [DEC-06](Experiment-02-Decode-MoE-INT4-and-Router#dec-06) — MoE INT4 vectorization | Routed GPU 36.5 to 31.3 ms. | Production. |
| [DEC-07](Experiment-02-Decode-MoE-INT4-and-Router#dec-07) — Standalone INT4 vectorization | Unsafe `uint` failed live offsets; corrected head 21.5 to 16 ms. | Production; corrected live-offset path. |
| [DEC-08](Experiment-02-Decode-MoE-INT4-and-Router#dec-08) — Multi-TG router | cb1 about 50 to 44 ms. | Production. |
| [DEC-09](Experiment-02-Decode-MoE-INT4-and-Router#dec-09) — Parallel top-k selector | 36.94 versus 18.86 microseconds. | Rejected. |
| [DEC-10](Experiment-02-Decode-MoE-INT4-and-Router#dec-10) — Gate/up fusion | 5.378 versus 5.266 tok/s; eight rows won. | Production. |
| [DEC-11](Experiment-02-Decode-MoE-INT4-and-Router#dec-11) — Phase 2 plus reduce | About 19 microseconds saved; intermediate removed. | Production. |
| [DEC-12](Experiment-02-Decode-MoE-INT4-and-Router#dec-12) — Phase-1 paired rows | 207-212 versus 194-196 microseconds. | Rejected. |
| [DEC-13](Experiment-02-Decode-MoE-INT4-and-Router#dec-13) — Phase-1 `u16` loads | 5.961 to 5.973 tok/s. | Production; small win. |
| [DEC-14](Experiment-02-Decode-MoE-INT4-and-Router#dec-14) — Phase-2 d2/d2p/d4 | Mixed end to end; target only 5.70 ms/token. | Rejected; default unchanged. |
| [DEC-15](Experiment-02-Decode-MoE-INT4-and-Router#dec-15) — Group-sum reuse | An early 454.05 to 420.53 microsecond result reversed to 309.98 versus 348.83 in the wrapper. | Rejected. |
| [DEC-16](Experiment-02-Decode-MoE-INT4-and-Router#dec-16) — Adaptive geometry | One synthetic state won; real rows mixed. | Rejected. |
| [DEC-17](Experiment-02-Decode-MoE-INT4-and-Router#dec-17) — Progressive execution | Corrected 1K/256 fell 4.799 to 4.648 tok/s. | Rejected. |
| [DEC-18](Experiment-02-Decode-MoE-INT4-and-Router#dec-18) — Hit-first split | 5.169 versus 4.518 tok/s with forced identical IDs. | Production. |

### Expert cache, prediction, and layout

| Experiment | Key evidence | Disposition |
| --- | --- | --- |
| [CACHE-01](Experiment-03-Expert-Cache-Prediction-and-Layout#cache-01) — LRU to LFU | I/O 72.6 to 64.8 ms; 5.476 to 5.631 tok/s. | Production. |
| [CACHE-02](Experiment-03-Expert-Cache-Prediction-and-Layout#cache-02) — Windowed LFU | Slightly fewer misses; two real-decode prompts neutral or mixed. | Rejected. |
| [CACHE-03](Experiment-03-Expert-Cache-Prediction-and-Layout#cache-03) — 24/32 slots | Higher replay hit rate for about +769 MiB/+1.54 GiB; live 32-slot run overloaded the host. | Conditional; additional memory. |
| [CACHE-04](Experiment-03-Expert-Cache-Prediction-and-Layout#cache-04) — Heterogeneous allocation | Exact DP lost on holdout. | Rejected. |
| [CACHE-05](Experiment-03-Expert-Cache-Prediction-and-Layout#cache-05) — Cross-layer predictor | Jaccard 0.039; copy hit 7%. | Rejected; pre-runtime evidence. |
| [CACHE-06](Experiment-03-Expert-Cache-Prediction-and-Layout#cache-06) — Markov prefetch | Flat/negative; later row collapsed and was not correctness-safe. | Rejected. |
| [CACHE-07](Experiment-03-Expert-Cache-Prediction-and-Layout#cache-07) — Offset read order | First win failed to repeat. | Rejected. |
| [CACHE-08](Experiment-03-Expert-Cache-Prediction-and-Layout#cache-08) — Packed layout | Natural text +3.61%; near-4K decode -16.1% and prefill worse. | Rejected. |
| [CACHE-09](Experiment-03-Expert-Cache-Prediction-and-Layout#cache-09) — APFS preallocation | Fragmentation observed; candidate not built. | Unexecuted hypothesis. |

### RDADVISE

| Experiment | Key evidence | Disposition |
| --- | --- | --- |
| [RAD-01](Experiment-04-RDADVISE#rad-01) — Initial miss-only signal | Plausible first real-decode improvement. | Conditional; preliminary signal. |
| [RAD-02](Experiment-04-RDADVISE#rad-02) — Repeated short gate | 5.176 to 5.449 tok/s; I/O 87.4 to 72.2 ms. | Conditional; temporary promotion later removed. |
| [RAD-03](Experiment-04-RDADVISE#rad-03) — Advice cap | Fewer advice calls, more demand I/O. | Rejected. |
| [RAD-04](Experiment-04-RDADVISE#rad-04) — Advice in I/O path | 6.432 to 6.093 tok/s. | Rejected. |
| [RAD-05](Experiment-04-RDADVISE#rad-05) — Long-context policy | Unbounded 2.334; bounded 4.966 tok/s, but bounded lost at 512. | Rejected; static default policy. |
| [RAD-06](Experiment-04-RDADVISE#rad-06) — Adaptive policy | Some state wins, no stable rule. | Rejected; opt-in retained. |
| [RAD-07](Experiment-04-RDADVISE#rad-07) — Async overlap | 4.863 to 5.300 tok/s on 1K/256. | Conditional; production off. |

### Attention and KV cache

| Experiment | Key evidence | Disposition |
| --- | --- | --- |
| [KV-01](Experiment-05-Attention-and-KV-Cache#kv-01) — Split-KV attention | SWA about 3.3x; full 4K about 4.1x isolated. | Production. |
| [KV-02](Experiment-05-Attention-and-KV-Cache#kv-02) — GQA-aware SWA | Isolated SWA win. | Production. |
| [KV-03](Experiment-05-Attention-and-KV-Cache#kv-03) — Full-GQA A3 | +21.2% at 1024, -54.6% at 4096. | Rejected. |
| [KV-04](Experiment-05-Attention-and-KV-Cache#kv-04) — A4 local variants | Three 1024 wins became neutral/slower at 4096; TG widths lost. | Rejected. |
| [KV-05](Experiment-05-Attention-and-KV-Cache#kv-05) — MLX geometry v1 | 65-68% isolated win, then forced-prefix failure and removal. | Rejected; exact split remains production. |
| [KV-06](Experiment-05-Attention-and-KV-Cache#kv-06) — MLX geometry v2 | 71-74% isolated and +1.30-1.59% on the earlier path; the instruction-checkpoint quality gate failed. | Rejected for the instruction checkpoint; exact split is production. |
| [KV-07](Experiment-05-Attention-and-KV-Cache#kv-07) — Packed K4/V4 attention | Split beat packed single-pass but stayed slower than FP16. | Rejected and removed. |
| [KV-08](Experiment-05-Attention-and-KV-Cache#kv-08) — Alternative codecs | Faster writers, much slower attention. | Rejected. |
| [KV-09](Experiment-05-Attention-and-KV-Cache#kv-09) — K4/V4 quality | Mean delta-NLL +0.015197; top-1 -5.0781 points. | Rejected and removed; FP16 remains production. |
| [KV-10](Experiment-05-Attention-and-KV-Cache#kv-10) — FP16 full-attention island | Small sample looked better; 256-row top-k gates failed. | Rejected. |
| [KV-11](Experiment-05-Attention-and-KV-Cache#kv-11) — Packed chunk 32 | 5.42-6.30% isolated win; holdout quality failed. | Rejected. |
| [KV-12](Experiment-05-Attention-and-KV-Cache#kv-12) — FP16 KV ring | About 575-591 MiB saved; speed neutral/mixed; parity retained. | Production. |
| [KV-13](Experiment-05-Attention-and-KV-Cache#kv-13) — Ring kernel follow-up | Terminal 10.9% isolated median implied only about 0.34% whole-step opportunity. | Rejected; below action gate. |
| [KV-14](Experiment-05-Attention-and-KV-Cache#kv-14) — Prefill attention race | Third barrier fixed one bank but cost 5.1-14.2%; two banks recovered 2.23-6.43%. | Correctness repair. |

### Prefill

| Experiment | Key evidence | Disposition |
| --- | --- | --- |
| [PF-01](Experiment-06-Prefill#pf-01) — Mixed QMM/GEMV | QMM lost for Q, helped selected projection families. | Production; shape policy. |
| [PF-02](Experiment-06-Prefill#pf-02) — Chunk 128 | 121: 15.80 to 9.34 s; 1017: 92.89 to 52.35 s. | Production. |
| [PF-03](Experiment-06-Prefill#pf-03) — Deeper lookahead | 527: 26.61 to 33.38 s; 1017: 52.35 to 73.88 s. | Rejected. |
| [PF-04](Experiment-06-Prefill#pf-04) — Routed SIMD | 1409.666 to 4618.845 microseconds. | Rejected. |
| [PF-05](Experiment-06-Prefill#pf-05) — Shared INT8 QMM | Medium wins; 1017 regressed 45.59 to 52.01 s. | Rejected on M2. |
| [PF-06](Experiment-06-Prefill#pf-06) — Metadata reduction | Allocation counts cut by two-thirds. | Production; allocation hygiene. |
| [PF-07](Experiment-06-Prefill#pf-07) — Argument-buffer reuse v1 | Runtime/lifetime gate failed. | Rejected. |
| [PF-08](Experiment-06-Prefill#pf-08) — Argument-buffer rings | 21,217 allocations to two; long M2 about 9% slower. | Rejected. |
| [PF-09](Experiment-06-Prefill#pf-09) — Shared/fetch overlap M2 | Short/mid wins; long regression. | Rejected; M2. |
| [PF-10](Experiment-06-Prefill#pf-10) — Shared/fetch overlap M5 | Stable about 2.2-2.3% at 527/1017; M2 was order-sensitive and regressed long prefill. | Rejected and removed. |
| [PF-11](Experiment-06-Prefill#pf-11) — Trusted receipt | Avoided 6.741 s hashing in one row; changes trust/cache state. | Conditional; explicit trust policy. |
| [PF-12](Experiment-06-Prefill#pf-12) — Staged affine MPP | M128 about 73.8%; 512 prefill +11.421%; quality passed. | Reversed rejection; production. |
| [PF-13](Experiment-06-Prefill#pf-13) — Direct UInt4 | Beat retired path, lost to staged MPP by 20.40% at M128. | Rejected. |
| [PF-14](Experiment-06-Prefill#pf-14) — QMM TG reuse | Families +3.2-9.7%; current opportunity about 0.41%. | Rejected. |
| [PF-15](Experiment-06-Prefill#pf-15) — Batched routed MoE | Isolated +30.91%; balanced end to end about +2%. | Reversed rejection; production. |
| [PF-16](Experiment-06-Prefill#pf-16) — Long endpoint gate | Delta-NLL +0.002588; top-1 16/16; RSS 888.3 MiB. | Production; validation result. |
| [PF-17](Experiment-06-Prefill#pf-17) — Apple10 TensorOps full attention | Isolated 11.24x at 16K and 11.63x at 64K; 32K end to end 2.404x. | Production on Apple10; tiled fallback elsewhere. |

### Fusions, head, and orchestration

| Experiment | Key evidence | Disposition |
| --- | --- | --- |
| [ORCH-01](Experiment-07-Fusions-Head-and-Orchestration#orch-01) — QKV epilogue | Joint epilogue-plus-tail rollback gained about +0.076 tok/s/-2.9 ms. | Production; contribution not isolated. |
| [ORCH-02](Experiment-07-Fusions-Head-and-Orchestration#orch-02) — Layer tail | Parity and paired dispatch win. | Production. |
| [ORCH-03](Experiment-07-Fusions-Head-and-Orchestration#orch-03) — Monolithic middle fusion | 1.811 versus 2.756 tok/s. | Rejected. |
| [ORCH-04](Experiment-07-Fusions-Head-and-Orchestration#orch-04) — Fused QKV GEMV | Initial rejection reversed; rollback measured 6.215 versus 6.110 tok/s. | Reversed rejection; production. |
| [ORCH-05](Experiment-07-Fusions-Head-and-Orchestration#orch-05) — Fusion D head family | Row head won short/long gates; tiled GPU improved while end to end fell 5.962 to 5.926. | Production; row head only. |
| [ORCH-06](Experiment-07-Fusions-Head-and-Orchestration#orch-06) — Shader sweep | Eleven families; first-run wins disappeared. | Rejected; sweep. |
| [ORCH-07](Experiment-07-Fusions-Head-and-Orchestration#orch-07) — RoPE tables | Neutral/slower. | Rejected. |
| [ORCH-08](Experiment-07-Fusions-Head-and-Orchestration#orch-08) — LM-head width/tiles | Small local movement, no whole-step win. | Rejected. |
| [ORCH-09](Experiment-07-Fusions-Head-and-Orchestration#orch-09) — Single-wait pipeline | Rollback 6.416 to 5.545 tok/s. | Production. |
| [ORCH-10](Experiment-07-Fusions-Head-and-Orchestration#orch-10) — Second Metal queue | Slower at about 5.059 tok/s. | Rejected. |
| [ORCH-11](Experiment-07-Fusions-Head-and-Orchestration#orch-11) — O3 token chain | Short favored candidate; long favored rollback. | Rejected. |
| [ORCH-12](Experiment-07-Fusions-Head-and-Orchestration#orch-12) — CB1 encode-ahead | Smoke +; 1K/256 4.613 versus 4.801. | Rejected. |
| [ORCH-13](Experiment-07-Fusions-Head-and-Orchestration#orch-13) — Decode arg-buffer reuse | 4.754 to 3.998 tok/s plus divergence. | Rejected. |
| [ORCH-14](Experiment-07-Fusions-Head-and-Orchestration#orch-14) — All-hit fast path | Only 2.761 ms total sync across 351 states. | Rejected. |
| [ORCH-15](Experiment-07-Fusions-Head-and-Orchestration#orch-15) — Merge shared/hit CB | Fewer submissions; 4.013 to 3.707 tok/s. | Rejected. |

### Sampling, tokenization, and output

| Experiment | Key evidence | Disposition |
| --- | --- | --- |
| [OUT-01](Experiment-08-Sampling-Tokenization-and-Output#out-01) — One-pass sampling and Top-64 | 0.377 to about 5.86-5.89 tok/s; later Top-64 route 0.733 ms/sample. | Production. |
| [OUT-02](Experiment-08-Sampling-Tokenization-and-Output#out-02) — Fused Gumbel head | 5.124 versus 5.192 tok/s standalone. | Conditional; default off. |
| [OUT-03](Experiment-08-Sampling-Tokenization-and-Output#out-03) — Tokenizer process cache | Suite body 29.002 to 4.425 s; command wall 36.54 to 6.67 s; RSS 3.86 GB to 397 MB. | Production; support path. |
| [OUT-04](Experiment-08-Sampling-Tokenization-and-Output#out-04) — Bounded detokenizer tail | ASCII and byte fallback neutral; mixed Unicode 17.51% faster. | Production; allocation hygiene. |

### Validation and measurement

| ID | Lesson | Consequence |
| --- | --- | --- |
| [METH-01](Experiment-09-Validation-and-Measurement#meth-01) | Reordered floating-point work needs a distributional quality oracle. | Corrected false rejections of MLX attention, staged MPP, batched MoE, and TensorOps prefill attention. |
| [METH-02](Experiment-09-Validation-and-Measurement#meth-02) | Claimed-lossless work still needs exact identity. | Retained strict gates for cache, storage, and load-width changes. |
| [METH-03](Experiment-09-Validation-and-Measurement#meth-03) | Test production-shaped offsets. | Found the live 2-byte INT4 alignment defect. |
| [METH-04](Experiment-09-Validation-and-Measurement#meth-04) | Prove synchronization scope. | Repaired one reused scratch bank; audited other paths by ownership and queue order. |
| [METH-05](Experiment-09-Validation-and-Measurement#meth-05) | Profiler tok/s is diagnostic. | Use GPU spans for attribution and clean rows for promotion. |
| [METH-06](Experiment-09-Validation-and-Measurement#meth-06) | Interleave warm, thermally balanced rounds. | Removed false first-run shader wins. |
| [METH-07](Experiment-09-Validation-and-Measurement#meth-07) | Mechanism counts are not outcomes. | Allocation and submission reductions still lost end to end. |
| [METH-08](Experiment-09-Validation-and-Measurement#meth-08) | Trace-trained policies need holdouts. | Rejected packed layout and heterogeneous cache allocation. |
| [METH-09](Experiment-09-Validation-and-Measurement#meth-09) | Detect greedy repetition loops. | Reclassified apparent cache decay as period-44 cyclic thrash. |

## Important non-experiments

These boundaries are not failed performance work:

- ANE/Core ML offload was excluded by architecture and platform scope.
- Weights below INT4 were cancelled by the quality floor.
- Generic draft-model speculative decoding did not reach a complete runtime
  candidate in this experiment series. NVMAI's later native Qwen MTP work is a
  separate, memory-bounded follow-on.
- Production routing was never cache-conditional.
- Fresh APFS preallocation remains unexecuted.
- The iPhone port is deferred; these are Mac measurements.

## How these summaries were prepared

Later revalidation overrides stale intermediate conclusions. These summaries
keep the evidence and final disposition readable without reproducing every raw
capture.

[Optimization journey](Optimization-Journey) |
[Benchmarks](Benchmarks) |
[System design](System-Design) |
[Implementation references](Implementation-References)
