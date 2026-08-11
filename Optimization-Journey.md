# Optimization Journey

> This is the inherited TurboFieldfare engineering record. Most early
> measurements use Gemma 4 on an 8 GB Mac; later NVMAI Qwen results are clearly
> identified where present. Treat the page as design history, not as a current
> Qwen performance table.

TurboFieldfare runs Gemma 4 26B-A4B on an 8 GB Apple Silicon machine. Its
text-only installation, without the vision tower, is about 14.3 GB. The model
was never going to fit politely in memory.

Instead, the runtime keeps 1.35 GB of common model weights available to Metal
and streams the 12.9 GB routed-expert pool from NVMe. Every useful optimization
had to work within that design. We could reduce I/O, schedule it better, or
shorten the work around it. Loading more of the model into RAM was not an
option.

This article covers the experiments that shaped the runtime. The
[experiment inventory](Experiment-Inventory) has the full
record, including narrow wins and negative results. The measurements below
compare each experiment with its own baseline. The experiments use different
checkpoints, hosts, and runtime states, so they should not be combined into one
historical speed curve.

## What worked and what did not

The wins came from four recurring moves: controlled reads, more GPU work,
reuse, and shorter hot paths. Every change we kept later passed its runtime and
correctness checks.

Many unsuccessful experiments were convincing right up until the full runtime
got involved. Warm pages made demand-paged `mmap` look fast. A cooperative
expert kernel looked tidy. Progressive overlap started work earlier. Read
hints, grouped reads, MTLIO, packed KV caches, and larger fusions all improved
something local.

The full runtime told a different story. Some candidates starved the GPU or
added synchronization. Others helped only when the cache was warm.
The TurboQuant packed K4/V4 KV cache failed the full quality evaluation. At
longer contexts, it also used more memory than Gemma 4's exact FP16 layout. The
FP16 runtime uses a fixed circular cache for the 25 sliding-window layers and
grows only for the five full-attention layers.

The sections below show the useful changes alongside the failures. Changes
that claim identical math must preserve exact output. Changes that reorder
floating-point operations must pass deterministic tests against reference
outputs.

A promising microbenchmark starts an experiment. End-to-end speed and quality
decide whether it ships.

## Explicit reads made expert streaming work

The first streaming design used `mmap` for the expert pool. Expert data was
read when the runtime first touched each page. The code performed no explicit
copy, which made the approach look simple and efficient.

That simplicity gave the virtual-memory system control over read timing and
concurrency. Warm mapped pages won a narrow benchmark, but the target machine
could not keep the cold expert working set warm.

A cold expert read took 9.88 ms through demand paging and 2.79 ms through
`pread`. The difference grew in the full streaming simulation: `mmap`
delivered about 0.50 tok/s, while parallel `pread` reached 3.97 tok/s.

That became the production design. The runtime still maps the
common model file for Metal access. Routed-expert misses use explicit reads
into preallocated per-layer cache slots. Parallel reads later moved staged
decode in a historical benchmark from about 1.13 to 2.08 tok/s.
See [`mmap` versus
`pread`](Experiment-01-Model-Installation-and-Expert-IO#io-01).

The installer follows the same memory rule. During validation of the
current instruction-tuned checkpoint, remote repacking transferred
14,620,479,420 source bytes in 223 range requests. Payload and scratch heap
were each capped at 524,288 bytes. The completed text-only installation
occupied 14,291,921,884 bytes.

Installation follows the same memory rule as inference.

## MoE needed parallel work, reuse, and coarse overlap

Once reads were explicit, routed MoE was the largest GPU cost.

The results below come from separate paired experiments at different stages of
the runtime. They explain why we kept each change, but they do not form one
continuous performance curve.

The first redesign used a SIMD-cooperative kernel in which several lanes worked
on one expert. It looked tidier. Unfortunately, it also took away parallel work
the GPU needed. The routed-computation phase after expert I/O more than
doubled, from about 230 to 527 ms.

Persistent GPU workgroups took the opposite approach. Independent workgroups
claimed rows until the dispatch completed, giving the GPU much more work to
schedule. The same phase fell from about 239 to 60 ms, a 75% reduction. Decode
rose from 2.188 to 3.313 tok/s, or 51%.

This was the largest end-to-end gain from redesigning a core forward-pass
Metal kernel. The winning kernel gave the GPU more independent work to
schedule. [Persistent
MoE](Experiment-02-Decode-MoE-INT4-and-Router#dec-03) became the
production path.

Then reuse paid off. Expert selections repeat across tokens. A bounded cache
holding 16 routed experts per layer cut repeated expert I/O from about 166 to
88 ms/token.

A later experiment switched from LRU to LFU, reducing I/O from 72.6 to 64.8
ms/token in its paired benchmark.

A 64-token LFU window looked slightly better in simulation, but full decode
results were neutral or mixed. The simpler whole-run policy remained the
default. [The cache policy
record](Experiment-03-Expert-Cache-Prediction-and-Layout#cache-01)
keeps the throughput rows, long-run results, and other controls.

Repeated selections made experts cacheable, but not predictable. Adjacent
layers within one token shared almost no experts.

Copying one layer's choices predicted only 7% of the next layer's experts.
That [offline
analysis](Experiment-03-Expert-Cache-Prediction-and-Layout#cache-05)
stopped speculative cross-layer prefetch before it reached the runtime.

Past routing decisions identified weights worth keeping. The tested signal
could not identify the next layer's weights early enough to prefetch them.

The always-resident shared MLP offered a safer way to hide read time. The GPU
can execute it while the CPU fills routed-expert misses. In a later paired
benchmark, this coarse overlap raised throughput from 4.404 to 4.736 tok/s.

Finer-grained overlap did not help. Launching each routed-expert group as soon
as its read completed made synchronization harder. It also reduced throughput
from 4.799 to 4.648 tok/s and changed the generated output.

The coarser design ran cached expert hits first, then processed experts that
had required a read. It was faster and easier to synchronize. Overlap worked
when ownership and dependencies stayed explicit.

## Vectorization helped when it respected the storage layout

Wider loads looked like an easy win. Real tensor offsets disagreed.

The INT4 projections store affine groups of 64 with BF16 scale and bias.

In routed MoE, the successful kernel processed four groups together and loaded
activations with `half4`. This exposed more independent arithmetic and reduced
routed GPU time from 36.5 to 31.3 ms. Width helped because it shortened
dependency chains, not simply because the loads were wider.

A later resident-GEMV experiment exposed the trap. A 32-bit packed-load path
passed an offset-zero fixture, then produced garbage in real decode. Live
sub-tensors were guaranteed only 2-byte alignment.

Two `ushort` loads respected that alignment and still reduced LM-head GPU time
from about 21.5 to 16 ms.

Vector width depends on the live byte offset as well as the stored element
format. [The corrected
path](Experiment-02-Decode-MoE-INT4-and-Router#dec-07) made
realistic tensor offsets part of later kernel tests.

## Splitting the work improved attention and prefill

Attention improved when we divided the work differently.

Split-KV attention divided the cached sequence across threadgroups. A second
pass merged their online-softmax partials. In isolation, it improved
sliding-window attention by about 3.3x and full 4K attention by about 4.1x.

The end-to-end effect depended on context length. Short-context decode stayed
nearly flat because attention occupied little of the token step. At longer
contexts, where attention mattered more, GPU time in that phase fell by about
28%.

Prefill needed a similar structural change. Replaying a prompt one token at a
time left the runtime on a scalar path. Chunked prefill replaced that replay
with bounded batches.

Increasing the chunk size from 32 to 128 reduced a 1,017-token prefill from
92.89 to 52.35 seconds.

Staged affine MPP then handled the quantized matrix work without changing the
source weights. The runtime dequantized a small FP16 tile, ran the hardware
matrix primitive, and discarded the tile.

That path improved the 512-token prefill benchmark by about 11% without
increasing memory use. [Direct shader-local
UInt4](Experiment-06-Prefill#pf-13) was 20.40% slower than the
staged path at M128.

Not every strong isolated result still mattered to the whole prefill. Batched
routed MoE reduced its kernel time by about 31%. End-to-end prefill improved by
only about 2%.

Activation-tile reuse improved individual remaining quantized matrix kernels
by 3-10%. After earlier improvements, however, those kernels accounted for only
about 0.4% of the remaining prefill time.

The optimization worked, but the affected kernels were now too small to
matter.

Full attention became expensive for a different reason. Gemma 4 shares one
K/V head across eight query heads, but the tiled kernel handled each query head
separately. It launched eight threadgroups and read the same K/V data eight
times.

TensorOps processes all eight heads at once, making attention 11x faster at
64K.

The full runtime kept much of that gain. On the same 32K input, prefill fell
from 491.09 to 204.29 seconds, a 2.404x speedup without increasing memory use.

We nearly threw this result away because the new reduction order changed the
final logits slightly. Better checks showed the differences were harmless.

TensorOps is now the Apple10 path. Earlier GPUs keep tiled attention.

## Sampling removed repeated vocabulary scans

Sampling revealed an algorithmic problem rather than a slow kernel.

The old plain-temperature path repeatedly extracted candidates across the
entire vocabulary, taking about 2.651 seconds per token. Its replacement drew
one Gumbel value per vocabulary entry and selected the maximum in a single
reduction. Sampled decode returned to 5.86-5.89 tok/s, roughly matching greedy
decode.

The current default sampler combines Top-P 0.95 with Top-K 64 in a separate
staged reduction. It computes Top-P from the full distribution, caps the
surviving set at 64 tokens, and applies temperature to the final draw. The
Gumbel result describes the earlier untruncated sampling problem, not the
complete current sampling pipeline.

The baseline was unusually naive, so its speedup ratio would overstate the
overall value of the change. The useful result was simpler: the new path
removed a repeated vocabulary-wide operation.

## What local results missed

Some ideas failed outright. Others improved one measured component without
making the complete runtime faster. Both showed why a local result could
mislead.

### Read hints were unstable

`F_RDADVISE` through `fcntl` was a particularly convincing false start.

In one paired median, advice reduced I/O from 87.4 to 72.2 ms/token. Throughput
rose from 5.176 to 5.449 tok/s. Its behavior changed with runtime state. One
1,536-token probe fell from 5.687 tok/s without advice to 4.028 tok/s with it.
Later repeats did not reproduce that collapse, and some variants won again.

No tested policy could reliably identify when the hint would help. Production
therefore keeps it off. [The RDADVISE
record](Experiment-04-RDADVISE) shows both the wins and why it is
not the default.

Other read-side candidates followed the same pattern. Cache and read-ahead
flags were neutral. Speculative reads looked fast in isolation, then slowed
decode and stretched prefill from 82.50 to 123.64 seconds. Sorting reads by
file offset won once and lost on repetition. MTLIO was fast when data was
already warm, but few observed misses met that condition.

Bounded parallel `pread` remained the simplest design that worked across the
full workload. [The expert I/O
record](Experiment-01-Model-Installation-and-Expert-IO) keeps the
individual controls and measurements.

### The packed KV cache failed two gates

The TurboQuant packed K4/V4 KV cache looked like the obvious memory win. At 4K,
however, it saved only about 82 MiB compared with exact FP16.

The advantage disappeared as context grew. The packed cache expanded across
all 30 attention layers. The FP16 runtime used a fixed circular cache for 25 of
them. At longer contexts, the packed layout became larger.

It also performed worse against trusted reference outputs. The packed cache
lost its memory advantage and failed the quality evaluation, so the path was
removed.

### Fusion needed boundaries

Fusion rewarded restraint.

Some targeted fusions worked. QKV, layer-tail, and row-based head fusions
reached production after parity checks and full-token benchmarks. Each
combined operations with compatible shapes and data lifetimes.

A monolithic post-attention/pre-FFN fusion did not. It removed launches and
temporary buffers, but forced incompatible work into one wrapper. Throughput
fell from 2.756 to 1.811 tok/s.

### Local wins could disappear in the full token step

A faster kernel can still be irrelevant to the system around it.

Dividing the language-model head into smaller tiles reduced its GPU time from
14.2 to 13.1 ms/token. That 1.1 ms saving occupied less than 1% of a 167.7 ms
token step. The end-to-end result, 5.962 versus 5.926 tok/s, was inconclusive.
[The fusion
record](Experiment-07-Fusions-Head-and-Orchestration) has the
individual tests.

A [file layout derived from earlier routing
traces](Experiment-03-Expert-Cache-Prediction-and-Layout#cache-08)
showed the same danger from another direction. It improved one recorded
workload by 3.61%, then slowed decode near a 4,096-token context by 16.1%.

[Fused Gumbel
sampling](Experiment-08-Sampling-Tokenization-and-Output#out-02)
was also inconclusive because repeat variation and the different generated
token sequences exceeded its small mean difference.

[Reusing Metal argument
buffers](Experiment-06-Prefill#pf-08) cut 21,217 allocations to
two, yet slowed long prefill by about 9%.

None of these candidates produced a repeatable whole-step gain.

Fewer reads, allocations, or dispatches can explain how a candidate might
help. End-to-end time and quality show whether it belongs in production.

## The method that worked

After enough ideas failed, the process became clear.

First, profile the whole token step. Then isolate the largest measured share
and reproduce its real matrix sizes and memory constraints. After changing it,
return to a clean end-to-end comparison.

The correctness check depends on the change. Exact transformations require
identical output. Kernels that reorder floating-point work are checked against
reference outputs. When page cache, warm-up, or thermals can bias a result,
control and candidate runs must alternate.

A candidate needs a repeatable gain to become the default and a repeatable loss
to be called slower. If run-to-run variation hides the difference, the result
is inconclusive and the default stays unchanged.

The model stayed 14.3 GB. The runtime got better at choosing what to read, what
to keep, what to run in parallel, and what to leave out. Clean local designs
often lost in the full runtime. That pattern mattered more than any single win.

For the current runtime, see [System design](System-Design).
[Benchmarks](Benchmarks) has the latest result and reproduction command.


## NVMAI 2026-08: Qwen acceleration measurements

Measured on the base M3 24 GB with the 4-bit checkpoint unless noted. Treat
every number as a measurement, not a ceiling.

- **Prefill chunk size (kept):** default Qwen chunk moved from 1,024 to 4,096.
  On a 1,280-token prompt, prefill was about 3.2x faster at a single large
  chunk (13.6 s) than at 128-token chunks (43.3 s), and ~13% faster than the
  1,024 default (16.7 s). Larger chunks amortize per-chunk route readbacks and
  fetch each distinct expert once per layer instead of re-fetching across
  chunks.
- **Trusted-install load (kept):** when verified-install.json is present,
  loads skip re-hashing the 1.4 GB weights file and warm the resident range
  with F_RDADVISE instead: CLI/server startup dropped from about 9 s to about
  1 s (8-10x).
- **Expert-cache slots (kept, neutral):** default moved 16 -> 32, and 64 is
  now accepted. Interleaved measurements found no decode-rate change on a
  warm page cache.
- **Next-layer expert prefetch (rejected):** warming layer L+1's cache with
  layer L's top-8 measured -36% decode. Adjacent-layer routing overlap is too
  low; the speculative reads wasted I/O and polluted the cache.
- **Zero-copy expert mmap (rejected):** GPU access to file-backed mmap pages
  faults per page; measured about 0.03 tok/s versus the ~8 baseline (-99.6%).
  The pread-into-anonymous-slot design is the correct one on Apple Silicon.
- **Blob gate/up vs down split (shelved):** the phase-1 overlap window
  (~40-100 us of GPU) is far smaller than the down projection read (~1.5-2
  ms); expected gain <= 3% at best.
- **MTLDevice resource mapping (rejected):** the referenced
  residentDeviceLimit API does not exist in the macOS 26.5 SDK.
- **Prefill phase profile:** prefill is about 85% expert-fetch/tile bound
  (the token-union of routed experts per layer); route readback plus GPU is
  ~13-17%, and the tail is under 1%. Prefill cost per token is ~35-45 ms,
  lower than decode's ~90-140 ms because chunked kernels batch.
- **RDADVISE default (kept):** flipping the default policy from off to
  F_RDADVISE measured about 10.6% faster decode on the 4-bit M3 (10.02 vs
  9.06 tok/s over 5 interleaved 128-token rounds; `default` beat `off` in
  every round). The 18 GB expert pool does not fit the page cache, so the
  targeted read-ahead genuinely overlaps the GPU. An earlier M5/8-bit run
  found it neutral — the effect is host- and workload-dependent, and the
  production default now matches the deployment host's measurement.
- **Prefill-to-decode cache handoff (characterization):** decode after a
  1,280-token prefill measured about 28% faster than after a 2-token prefill
  on the 4-bit M3 (11.33 vs 8.87 tok/s over 3 interleaved 128-token rounds).
  The prefill fills the per-layer expert cache and warms the expert pages for
  the context's routing. The effect bundles slot cache and OS page cache, and
  the two conditions generate different continuations; treat it as a
  characterization, not a control. Server note: a prompt-cache snapshot
  restores KV/GDN state but not the expert slot cache, so cache-hit decodes
  start from the previous request's experts.
- **MTP re-test after the audit (rejected):** re-measured speculative
  decoding on the audited code with two release servers (4-bit, cache off),
  3 interleaved greedy 128-token requests each. The MTP path engages and
  reports correctly post-audit (drafted=77, accepted=50, acceptance=64.9%,
  emitted_per_pass=1.649), but decodes at 5.48-6.19 tok/s versus the
  no-MTP 8.42-9.61 tok/s on the same prompt — about 34% slower. At 64.9%
  acceptance the draft decode plus two-token target verification does not
  overcome the 40-layer MoE cost, confirming the earlier 2x2 finding. The
  no-MTP baseline matches the ~9-10 tok/s seen in every prior experiment.
  (The SSE buffering that forced footer-based measurement is fixed later in
  this section; the essay-prompt numbers above predate that fix and used the
  server's own decode footer.)
- **2x2 regeneration on the fixed harness, final 3-quant scores
  (measurement):** the corrected harness (footer decode rates, per-cell
  temperature, answer verification, cache-warm sends plus a continuation
  probe) ran on the M3 for all three quantizations, 12 prompts per cell, all
  cells 12/12 answers verified. Final scores on the current build (parallel
  pread fills + SSE fix): 4-bit 7.69/7.39/5.95, 6-bit 4.33/4.37/2.72, 8-bit
  3.81/3.78/3.09 tok/s (cache off x MTP off / cache on x MTP off / cache off
  x MTP on). Findings: the identical-prompt warm sends never hit the
  multi-prefix cache (0/12, by design — the KV prefix runs through the
  generated assistant turn), but the two-turn continuation probe hits in
  every cell (38/47/47 KV tokens restored; the cache saves prefill/TTFT, not
  per-token decode); MTP is slower at every quant (-23%/-37%/-19% at
  75-81% acceptance, with the 4-bit draft sidecar least aligned against the
  6-bit target), the strongest confirmation that speculative decoding does
  not pay for the 40-layer MoE on this host.
- **SSE streaming fix (kept):** the HTTP server was not actually streaming.
  Two bugs held every SSE frame in a burst until generation completed and
  duplicated frames: StreamingStopMatcher.utf8Boundary returned the start of
  the pending buffer when nothing needed retaining, so text accumulated in
  the matcher and only emerged in one full-text tail event; and SSEOutbox.push
  handed a frame to the awaiting drainer without removing it from the queue,
  so that frame was written twice. Both are fixed (boundary now emits the
  whole pending buffer; push delivers each frame once). Verified: a 64-token
  generation now produces 64 incremental deltas with no duplication, the
  first content byte arrives after prefill instead of at wall time (client
  TTFT/decode measurement works again), and the prompt-cache continuation
  probe hits. Every earlier client-side TTFT number in this session predates
  this fix and is not comparable; server-footered decode rates are.
- **Long-context decode at ~8.3k tokens (characterization):** 8311-token
  prompt on the 4-bit M3 (release, cache off, greedy, server-footered rates):
  - Prefill/TTFT: 210-219 s for 8311 tokens (~25 ms/token), about 2.4x the
    per-token prefill cost measured at 1.3k context — prefill cost grows with
    KV length, as expected.
  - Decode at 8.3k context: 7.34 tok/s vs 8.24 tok/s at short context
    (~11% slower) on a warm cache — real but mild KV pressure; the MoE
    expert fetch dominates decode and is context-independent.
  - Long generation: 1024 tokens sustained at 8.24 tok/s at short context;
    client-side drift measured ~9% decline from first to last half as KV
    grew from 22 to 1046 tokens.
  - KV memory: RSS grew ~556 MB for 8.3k tokens (~67 KB/token, FP16 KV plus
    Gated-DeltaNet ring state) — trivial on a 24 GB host.
  - Measurement caveat: the SSE drainer task starts ~5-8 s late after decode
    begins, bursting the first ~35-60 frames before per-token streaming, so
    client TTFT-based decode rates are inflated; server footer rates are
    authoritative (this also explains the 2x2 client-vs-footer rate gap).
  Reproduce: benchmark/nvmai_longctx.py (10k-token prompt builder + the
  three-case measurement script).
- **madvise(MADV_WILLNEED) resident warm (rejected):** A/B of the load-time
  warming mechanism on the 4-bit M3 (interleaved, server-footer decode rates,
  128-token essay prompt): replacing the whole-file async F_RDADVISE at load
  with a synchronous MADV_WILLNEED on the 1.3 GiB resident mmap region made
  decode ~4.7% slower (9.44 vs 9.88 tok/s) — the whole-file advice pre-warms
  the 18 GB expert pool, which dominates. Isolating just the resident-region
  hint (F_RDADVISE kept, WILLNEED added) showed no measurable effect (9.24 vs
  9.30 tok/s, within noise): the resident tensors stay in the page cache on a
  24 GB host, so the hint changes nothing. Ready-latency was unchanged
  (~1.3-1.8 s both ways). The resident region is only 1.3 GiB of the ~14 GiB
  file; if cache pressure ever evicts it, re-warming would matter, but it does
  not on this host.
- **Per-layer asymmetric expert-cache slots (rejected):** characterized
  routing diversity at uniform 32 slots (2x128-token greedy generations):
  overall hit rate 72.4%, with the early layers L0-L4 the high-diversity ones
  (~190-220 of 256 distinct experts routed, 34-60% hit rates vs ~31% misses
  later). A miss-weighted profile (1280 slots total, per-layer clamped
  8...64, giving L0-L2 the 64-slot max) was A/B'd against uniform 32
  (interleaved, server-footer rates): decode 9.31 vs 9.73 tok/s (~4% slower)
  and the aggregate miss rate did not move (27.8% vs 27.6%). With a fixed
  total, shifting slots only moves misses between layers; every layer's
  per-token top-k working set is large (~200/256 experts), so no layer has
  enough locality for 64 slots to pay. Consistent with the earlier
  64-slot-neutral finding — cache misses stay hidden behind the pread/GPU
  overlap on a warm cache. Uniform 32 remains the default.
- **Expert-pread IO dispatch QoS (no effect):** A/B of the pread offload's
  dispatch QoS (.userInitiated vs .utility vs .default, interleaved fresh
  servers, server-footer rates). Two runs disagreed (default +6% in a
  fixed-order run that later proved to be cache-warming bias; userInitiated
  +2% in a rotated-order run), so the differences are within run-to-run
  variance — the pread thread is mostly kernel-blocked on I/O, so CPU QoS
  scheduling barely touches decode on this host. .userInitiated stays.
- **Kernel micro-optimization (deferred deep lever):** per-token decode cost
  on this host is ~90-140 ms; the user-observed GPU share (~46%) is the
  largest single bucket, and Metal shader fusion/occupancy work there is the
  deepest remaining optimization path — a months-scale engineering effort,
  not a quick A/B. The session's fusion experiments bound what that path can
  expect: targeted fusions with aligned data lifetimes (QKV epilogue,
  layer-tail, row-based head) survived; a monolithic post-attention/pre-FFN
  fusion and pure launch-count reductions lost. Any kernel work should be
  judged per-shader against the same interleaved footer-rate methodology.
  Deferred: not scheduled.
- **Per-kernel GPU timing (kept, measurement):** NVMAI_KERNEL_STATS=1 logs
  each decode command buffer's GPU span (MTLCommandBuffer gpuStartTime/
  gpuEndTime, zero cost when off) by role in the request footer. First
  128-token greedy measurement on the 4-bit M3 (9.24 tok/s, ~108 ms/token):
  GPU total is ~29% of decode wall; attention+router is 78% of GPU
  (24.3 ms/token), the logits head 20% (6.2 ms/token), and the routed MoE
  experts are negligible combined (0.5 ms/token) — hidden behind the
  pread/IO overlap (IO itself is ~39 ms/token). This is the per-shader
  ranking that gates kernel work: attention is the kernel battleground, the
  MoE GEMMs are not GPU-bound. It also exposed that the fused greedy head
  never engages on this path (head_fused count 0 — greedy still runs the
  full vocab GEMV). Investigating that candidate with the new tool
  disproved it: the fused greedy head is GPU-slower than the logits head
  (4.58 vs 3.28 ms/token, interleaved on the same server) — its in-kernel
  argmax over the full 262k vocab rows costs more than the plain GEMV whose
  argmax runs on the CPU, and wall decode was within noise. The head bucket
  is read-dominated (the weight rows must be read either way), so kernel
  work there targets the read path, not the logits write. Reproduce:
  NVMAI_KERNEL_STATS=1 with the server; see the request footer.
- **Attention+router decomposition and QKV occupancy sweep (measured,
  no win):** the decode attention+router command buffer was split into
  measured sub-command-buffers (attn block vs softmax vs tail+router;
  measurement-only, decode unchanged). On the warm 4-bit M3 the attention
  block is ~16.0 ms/token and the router+tail ~3.2 ms/token — the router is
  not the cost. A dispatch sweep on the dominant QKV GEMV (rows_per_tg
  4/8/16, the kernel maps one SIMD group per row) confirmed 8 is optimal:
  16 and 4 are both ~8% slower. The block is bandwidth-bound: the gated QKV
  reads ~690 MB/token of 4-bit weights at ~42% of the M3's peak bandwidth,
  so the remaining headroom is inner-loop vectorization (the kernel's
  2x-ushort misalignment workaround; a 4-byte-aligned weight layout would
  allow single uint loads) and dequant ALU — the deep path, requiring a
  repack/layout change. GPU counter sampling is unavailable on this M3
  (supportsCounterSampling false at every boundary), which is why the
  decomposition uses the sub-command-buffer split instead. Net: no quick
  kernel win on this host; the tooling (NVMAI_KERNEL_STATS per-block split)
  now measures any future attempt precisely.
- **Parallel expert pread fills (kept, +28% decode):** the budget
  reconciliation showed the decode's IO wall (~39 ms/token) was
  overhead-bound, not bandwidth-bound (~3.5 GB/s effective for 137 MiB/token),
  and the server used only ~0.4 of 8 CPU cores. The expert-cache miss fills
  ran serially (K12 had serialized them after an earlier concurrentPerform
  was reverted for correctness). The decode fetch is single-flight — each
  miss preads into its own plan-reserved slot, pread on a shared fd is
  thread-safe, only the bookkeeping is shared — so the fills parallelize
  safely on the idle cores (NVMAI_PARALLEL_IO=0 disables; the prefill uses a
  separate tile fetch and is unaffected). Interleaved 512-token greedy on
  the 4-bit M3: IO wall 41.2 -> 30.9 ms/token, decode 9.98 -> 12.80 tok/s
  (+28%), every round faster; greedy output byte-identical to serial.
  Reproduce: benchmark/nvmai_parallel_io_ab.py.
- **Parallel-IO follow-ups (measured, no further win):** two idle-core
  refinements after the +28% parallel-fill win were A/B'd and rejected. (1)
  Per-worker duplicated file descriptors for the concurrent preads: no gain
  (12.89 vs 12.80 tok/s; IO 30.96 vs 30.9 ms/token) — concurrent pread on a
  shared fd does not serialize in the kernel on APFS, so the dup overhead
  was wasted. (2) Parallelizing the F_RDADVISE advice fcntl loop
  (concurrentPerform over the independent ranges): rdadvise wall dropped
  3.95 -> 3.58 ms/token (-9%) but decode was flat (12.77 vs 12.63 tok/s,
  within noise) — the advice is async (returns before the reads complete)
  and was already overlapping. Both reverted; the shared-fd parallel fills
  remain the only kept change.
- **Throughput envelope across quants (characterization):** 512-token greedy
  decode as a function of expert-cache locality, all three quantizations
  (warm cache, server footer): 4-bit 15.9/13.4/11.2/8.0, 6-bit 6.0/5.9/5.8/4.7,
  8-bit 5.4/5.2/4.4/3.8 tok/s for digit-cycles / counting / essay / coding
  prompts. The 4-bit envelope is wide (repetitive routing nearly eliminates
  the expert preads — the ~16 tok/s peak); at 6/8-bit the weight-read cost
  dominates and the envelope flattens. Reproduce:
  benchmark/nvmai_maxthroughput.py.
- **NVMAI v2 alignment/vectorization proposal (measured, no win — rejected):**
  the proposed repack-alignment + kernel-vectorization pass turned out to be
  already satisfied by the current layout and neutral on performance.
  (1) Parsing the real model's resident index shows all 392 quantized weight
  tensors are 16-byte aligned (offsets ≡ 0 mod 16), and every expert-blob
  sub-tensor (gate/up/down weights, scales, biases) is likewise 16-aligned
  with 16 KB expert strides — the kernel's two-ushort load workaround was
  defensive, not required, so no relayout/repack is needed. (2) Switching
  dequant_int4_gemv_simd_body (fused QKV + primary int4 GEMVs) to a single
  aligned uint load measured performance-neutral (A/B: essay ~9.7 tok/s on
  both, digits ~12.0 vs ~11.7 — within noise), so the ~42%-of-peak bandwidth
  gap is not caused by alignment or load width; it is a deeper
  memory-latency/access-pattern question. Non-determinism check (corrected):
  greedy output IS bit-deterministic across fresh server processes — two
  fresh processes produced 512 identical tokens token-by-token for both the
  essay and digit-cycle prompts. An earlier apparent non-determinism was a
  measurement artifact: the A/B script hashed the raw SSE bytes (including
  the per-request chatcmpl id and created timestamp) instead of the content.
  Lesson: cross-process output comparisons must compare content, not raw
  streams. Reproduce: benchmark/nvmai_determinism_ab.py (content-delta
  comparison across two fresh servers; reports first_diff_index per prompt).
- **QKV GEMV bandwidth micro-benchmark (instrument kept, no decode win):**
  added NVMAIBench, a standalone tool that measures the fused QKV GEMV's
  achieved bandwidth in isolation, plus metal variants (bandwidth probe,
  unroll2, unroll2_half). Findings: the kernel alone runs at ~70% of the M3's
  peak (67-71% across runs) — better than the 42% decode-pipeline number
  suggested; the dequant ALU costs ~17 points (the load-preserving bandwidth
  probe hits 84-87%); unrolling two independent weight loads gains ~10 points
  (65 -> 76 GB/s). But none of it survives into real decode: warm steady-state
  attention-block time is identical with and without the unroll
  (12.7 ms/token, 512-token essay) — the decode attention block is not
  QKV-GEMV-bandwidth-bound, so no kernel change was kept. The 42% figure was
  largely a cold-cache artifact (first-request attention block ~21 ms warms
  to ~12.7 ms). NVMAIBench remains the Stage-B instrument for future kernel
  work; reproduce with .build/release/NVMAIBench.
- **NVMAI_KERNEL_STATS undersampling fix (kept, measurement):** the per-role
  GPU spans for the MoE command buffers (shared_expert, moe_phase1_hit,
  moe_phase1_2_routed) were only recorded in the end-of-generation drain
  (waitIfNeeded path), so they covered the final layer of each token, not all
  40. The routed MoE reported 0.33 ms/token and the shared expert 0.075
  ms/token — 40x undercounts. The fix records them per layer at the
  per-layer drain point (the routed CBs are guaranteed complete by the next
  layer's tailCB wait, so the spans are valid). Corrected totals on the warm
  4-bit M3 (512-token essay, NVMAI_RUNNER_STATS + NVMAI_KERNEL_STATS): GPU is
  ~50.5 ms/token and 49.7% of decode wall — matching the ~46% GPU share
  measured before the MoE-under-measurement. The bucket ranking:
  attn_norm_qkv 22.2, routed MoE phase-1/2 14.4, head_logits 6.3,
  attn_tail_router 4.5, shared_expert 3.1 ms/token. The routed MoE is a
  first-class GPU cost, not negligible.
- **GPU/IO overlap analysis (verdict: exhausted, no variant worth
  measuring):** the per-layer wall closes cleanly now that the MoE spans are
  right — body = cb1-encode + tailCB-wait + readback/plan + rdadvise + pread
  + cb2-encode, and wait = routed(L-1)+attn(L)+tail(L) GPU + ~0.3 ms/layer
  pipeline gap. The pread window (~31 ms/token, 780 us/layer) overlaps only
  the shared-expert MLP plus the phase-1 hit subset (~3.1 ms/token total) —
  the only GPU work that can legally run before the routed MoE. The routed
  MoE (14.4 ms/token) cannot overlap the pread (it consumes the pread's
  data), and the next layer's attention (22.2 ms/token) cannot overlap the
  MoE (residual dependency). The chain attention -> router -> pread -> MoE
  -> attention is strictly serial per layer; within a token there is no
  independent GPU work to fill the pread window. This bounds the two prior
  overlap attempts for good: the blob gate/up-vs-down split (shelved, <=3%)
  because the phase-1 window is ~0-50 us/layer against a ~780 us/layer
  pread, and next-layer expert prefetch (rejected, -36%) because
  adjacent-layer routing overlap is too low. The theoretical ceiling if the
  IO were fully hidden is ~1.38x (101.6 -> ~74 ms/token at the measured
  stage split), not the 2x the earlier GPU 33 + IO 31 serialization estimate
  suggested — and it is structurally unreachable. New from the corrected
  accounting: the routed MoE phase-1/2 kernels run at only ~34% of the M3's
  peak bandwidth (14.4 ms/token reading ~496 MiB/token of expert weights) —
  the same memory-efficiency family as the attention block's ~42%; with the
  attention at 22.2 ms/token and the MoE at 14.4, kernel-level
  bandwidth/occupancy work now has a second, previously hidden target.
  Reproduce: benchmark/nvmai_overlap_measure.py (stage splits + per-role GPU
  spans), benchmark/nvmai_gap_bisect.py (length sweep closing the wall
  accounting), benchmark/nvmai_rdadvise_ab.py (NVMAI_RDADVISE_POLICY env
  override for the server, added to enable this A/B).
- **Expert-cache slots 32 -> 64 + resident pin (kept, +10% decode):** the
  corrected accounting showed the pread window is ~28 ms/token of GPU-idle
  (NOT hidden behind overlap, as the older slot-cache entries assumed), so
  the miss volume is on the critical path. An 8 GB RAM budget was tested as
  a bigger slot cache: (1) 64 slots/layer (~4 GB) alone: io_ms -30% but the
  decode gained only ~1.4% — the bigger cache's page-cache pressure evicts
  the file-backed resident attention weights and the GPU faults them back
  from disk (wait grows). (2) Pinning the resident mmap with mlock
  (NVMAI_NO_PIN=1 opt-out, default now on; ~+0.6 s load) is neutral at 32
  slots but removes the eviction penalty at 64: interleaved 256-token
  rounds, 64+pin 11.70/11.77 vs 32+pin 10.82/10.52 tok/s (+10% both rounds,
  memory pressure ~78% free). (3) 128 slots/layer (~8 GB, the full budget)
  even pinned is net -6% (10.07/11.65 vs 32+pin 11.26/11.73): the 8 GB
  allocation's pressure persists — wait +20 ms/token vs 32 even with the
  resident pinned, so the 24 GB host cannot absorb the full budget; 64 is
  the sweet spot. Defaults flipped: expert-cache slots 32 -> 64 (core
  runtime, CLI, Mac app) and the resident pin is default-on; the allowed
  slot list now accepts 96/128 for hosts that can absorb them. Reproduce:
  benchmark/nvmai_slots_ab.py (interleaved slot-count A/B with pin toggle).
- **Routed MoE phase-1 kernel rewrite (kept, routedCB -36%):** NVMAIBench
  gained moe_phase1/moe_phase2/moe modes (synthetic 8-expert blobs at the
  real 4-bit shapes, F=512 D=2048): the phase-1 gate/up kernel ran at 38% of
  peak bandwidth vs phase-2's 72%. The access-pattern fix: 16 rows per
  threadgroup (was 8) with the shared activation staged in threadgroup
  memory once per threadgroup instead of re-loaded from L2 by every row —
  measured ~56% of peak (moe_phase1_xsh16, the stable winner across runs vs
  the 30-50% swings of the 8-row baseline; r4 and single-uint-load variants
  were worse/neutral). The decode dispatch becomes (topK*f)/16 groups of 512
  threads (both the 4-bit u16load and affine 6/8-bit phase-1 kernels). A
  naive cooperative staging loop was wrong (decode degraded to a repetition
  loop); the redundant per-simdgroup staging is the kept form. Correctness:
  96-token greedy output byte-identical to the old kernel (sha256 5eea66b2
  both ways), and the decode routedCB span dropped 14.4 -> 9.24 ms/token on
  the warm 512-token essay. Reproduce: NVMAIBench moe_phase1[_xsh16].
- **Attention decomposition and GDN in_proj (measured, no win):** the layer
  trace splits the attn_norm_qkv span by layer type: the 30 gated-DeltaNet
  layers average 378 us/layer (11.3 ms/token) vs the 10 full-attention
  layers' 325 us (3.25 ms/token) — the GDN linear block is 77% of the
  ~14.6 ms/token attention cost. Correction (isolated measurement,
  NVMAIBench gdn_inproj): the fused in_proj GEMV itself runs at ~70% of
  peak (12.7 MB/layer at 180 us/launch) — the earlier ~40% estimate was
  derived from the decode attn span, which also contains the conv, qk-norm,
  delta-step, and gated-norm extras plus DMA contention. The access-pattern
  sweep confirms there is no kernel win: 16 rows/threadgroup is neutral
  (70%), and the threadgroup-staged x variants (which won for the MoE
  phase-1) REGRESS to ~28% — the 4 KB activation is already L2-cached, so
  the staging barrier and redundant loads only cost. The ~2x decode attn
  regression seen earlier was this same tgmem effect. The attention's
  remaining cost is the small-memory GDN extras and their per-kernel launch
  overhead, which the earlier fusion experiments already bounded as lost.
  The attention kernel battleground is closed for the known tricks.
- **GDN-extra fusion / launch structure (measured, no win):** the full
  5-kernel GDN decode chain (in_proj + conv + qk_norm + delta-step +
  gated_norm) runs at ~220 us/layer in the bench vs the in_proj alone at
  ~174 us — the extras cost ~46 us/layer (1.4 ms/token) of real GPU work,
  dominated by the delta-step's 2 MB/layer recurrent-state traffic
  (algorithmic, not launch overhead; the launches themselves are cheap).
  The decode attn span's remaining ~158 us/layer over the clean chain is
  the pread-DMA/pipeline contention, not a kernel-structure problem.
  Fusion would save only the inter-kernel gaps (~0.3 ms/token at best) for
  real complexity and risk. Reproduce: NVMAIBench gdn_inproj vs gdn_chain.
- **CPU-offloaded MTP draft (DiffusionGemma-inspired, measured, bounded):**
  the diffusion 'parallel block generation' concept (predict K tokens per
  forward, amortizing the per-token cost) was adapted to the autoregressive
  Qwen by offloading the only trained block predictor (the 1-layer MTP
  sidecar) to the idle CPU cores, hidden inside the GPU's ~50 ms busy
  window, with the GPU doing only the batched verify. The feasibility
  prototype (benchmark/cpu_draft_bench.swift) falsified the premise: the
  draft is dominated by the shared LM head (262144 x 2048 int4 = 268 MiB),
  and the M3's unified memory gives the CPU only ~38 GB/s aggregate read
  (8-core, measured) — essentially the same as the GPU's effective head
  bandwidth (~43 GB/s from the 6.3 ms head pass). A scalar fused
  dequant-GEMV runs at 2.7 GB/s (99 ms/pass); even at the read ceiling the
  head pass is 8-12 ms, so K=4 drafts take 32-48 ms (marginal vs the 50 ms
  window) and would contend with the GPU's own ~1 GB/token of reads on the
  same DRAM. The CPU draft is no faster than the GPU draft — there is no
  offload advantage on unified memory. The diffusion lesson that does
  transfer is the batched verify (NVMAI's prefill path, already 3.2x
  faster per token), which the MTP verify already uses; the MTP loss is
  the draft cost, and it cannot be made free on this hardware.
- **Shared-expert-on-CPU (bounded, no win — not implemented):** the
  candidate was moving the dense INT8 shared MLP (1.7-3.1 ms/token GPU)
  onto the idle CPU cores during the pread. The accounting kills it: the
  sharedCB is committed before the pread and its GPU time already sits
  inside the 18-20 ms/token pread window, so relocating it to the CPU
  changes nothing on the decode wall (the pread window is the bound, not
  the shared work). The CPU path would also need a custom INT8 dequant
  GEMV and would not be byte-identical. Not worth the engineering.

- **Concise mode (Nail-derived terse prompts, measured, shipped in 3.0):**
  the Nail-Qwen3.6-35B-A3B chat template (peculiar-ragdoll) force-appends a
  terseness prompt to every request; its ideas were adapted to NVMAI's
  built-in concise mode (server `NVMAI_CONCISE_MODE`, CLI `--concise`, app
  setting). Measured on NVMAI's own 4/6/8-bit builds (temp 0, deterministic,
  8 chat questions, 512-token cap): baseline 3,788+ / 3,714+ / 3,635+ tokens
  vs the tuned prompt 1,480 / 1,680 / 1,570 (-55/-61%) and, for 8-bit only,
  the strengthened prompt 759 (-79%). The plain Nail prompt measured
  1,750 / 2,249 / 2,237. The per-quant experiment showed the wordiest
  8-bit model responds to a stronger prompt while 4-bit does not (a relaxed
  prompt measured worse than the tuned one), so 3.0 ships the tuned prompt
  for 4/6-bit and the strengthened one for 8-bit. A coding-specific variant
  ("never truncate code") regressed on the coding set (1,974 vs the plain
  prompt's 1,773) and was not shipped; plain terse prompts also collapsed
  the classic overthinking trap ("17 sheep, all but 9 die") from an 80-token
  ramble to "9" (2 tokens) with no self-repetition loops reproduced at
  temp 1.0. All measurements: benchmark/ and the wiki FAQ.
