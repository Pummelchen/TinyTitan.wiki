<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Tracker Archive

Closed tracker items, kept as the record the active [Project Tracker](Project-Tracker)
no longer carries. IDs are stable and never reused.

## TT-057 closed Won't Do (2026-11-12): the as-is GGUF decode stays at engine speed

The target (6, later 10 tok/s at `--ram-budget 10G`) is not reachable on a
24 GB M3 under the quality rule (identical greedy text, llama.cpp top-5). The
path itself ships as an experimental feature. Final measurements, alternating
runs, 200 tokens: **4.58 / 4.61 tok/s at 10 GB, 4.82 / 4.81 tok/s at 12 GB**;
the converted model's 12 GB record is 4.29-4.81. A token is ~107 ms waiting on
the GPU's attention half and ~90 ms waiting on expert reads, serialised by the
layer dependency. Rejected levers with numbers: two-token MTP (expert union
1.585x vs 1.574 tokens a pass), wider read-ahead (saturates the drive), one
encoder per command buffer (no measurable boundary cost, 4.5 us a dispatch
either way), Q6_K two-row GEMV (within noise). Evidence:
`docs/plan-gguf-decode-10toks.md` in the source repository.

## TT-049 and the closed campaign notes

One row is open. What closed most recently is **TT-049**, the stale
Qwen3.8-Flash-Next decode row on the [Benchmarks](Benchmarks) page: its
`6.82 tok/s` (v4.7, 2026-08-30) is withdrawn and the page now carries the current
build's measured levels — median **5.40 tok/s** over 15 identical control runs at
the shipped 96-slot default, greedy 384-token CLI, byte-identical output — as its
own labelled protocol, decided by the operator on 2026-10-17. The table's own
gate0 instrument still cannot certify a row on this Mac (its 15% GPU preflight has
never read below 43% here); the evidence is
`docs/qwen38-decode-12gb-measurements.md` §5r, §5s, §5t, §5bd and §5bn in the
source repository.
What closed before that: the **continuous weight feeder** — the idea
that the SSD should read steadily through a session instead of bursting per
request. The operator's description of the machine turned out to be right and the
first attempt to price it was wrong. §5v read 112 one-second drive samples, found
zero idle samples, and called that "no burst/idle alternation" — but a 1 Hz series
averages a 1.7 ms burst into the second around it. It then bounded the prize at
0.075% of a token on `io_hidden_pct=99.77`, a counter that compares a read against
the completion timestamps of the command buffers beside it, so it answers "did the
*host* block"; the routed command buffer is event-gated, so the *GPU* is the one
that waits. Rebuilt on the device side (§5w), one decode token of 217.3 ms is
113.0 ms of GPU busy and 102.0 ms of idle, and **52.8 ms of it — a quarter of every
token — is the GPU idle between the hit-phase kernels and the miss-fixup kernels,
waiting for bytes.** The lever still closes, for a better reason: bytes per miss
came out at exactly one expert stride in five arms, and dividing the bytes a token
needs by §5w's measured *in-burst* rate puts that delivery at 3.80 GB/s mean,
**97% of the four-thread ceiling** — the burst is not slow, the bytes are the bill,
and fetching them sooner needs them known sooner, which is the router's readback,
not the drive. The prefetch ring already tries, adopting 18.56 of 73.5 demand
misses per token with `free=0.99`, about one spare landing slot. Same section's
falsifier also put a number on the shipped 96-slot default: halving the cache took
misses x1.83 and that gap x1.70-1.91 in both paired rounds with byte-identical
output, so the default is worth **+12.2% decode** — the largest single knob in the
campaign, and already at the top of this host's RAM ceiling (`docs/qwen38-decode-12gb-measurements.md`
§5v, §5w; the offline timeline built to beat it is `benchmark/continuous_feeder_sim.py`,
which refuses to publish any rate until its control arm reproduces a measured clock). Two
follow-ons from that section are measured. The wait the decode loop pays once per layer
is already the cheapest primitive on this machine — `waitUntilCompleted()` at 101.6 µs p50
beats both spin arms by 56% with a 3× tighter tail — so the ~0.44 ms/layer §5w left
unattributed is host work, not wake latency, and the lever in that direction is *fewer,
larger* command buffers (§5x). And the offline miss replay is now calibrated well enough to
rank placement rules: it counts 89.28 placements/token inside the engine's own 92.26 and
reproduces §5w's capacity response to 2.0%. Through it, the shipped LFU is already the best
*victim order* at 4 608 slots — LRU, FIFO and random are all worse — so §5y pointed at how the
budget is divided across layers. §5z tested that and closed it. A heat-proportional split does
transfer: learned on one session and spent on another, six out of six transfers beat the uniform
split and four beat an oracle that read the future of the trace they were scored on, because
*which layer is busy* correlates +0.957 to +0.976 across sessions even where not one route row
agrees. It is still rejected, on the plan's own bar — at 480 expert requests per token a percent
of placements buys a fifth of a point of hit rate, so every static partition of these slots is
capped near +1 point and the bar was +7. §5y's other reason for not building it, that a
non-uniform split is a data-layout change, was wrong: each layer already owns its slot table, so
the change is one expression. The headroom at this budget is temporal, not spatial — Belady on
the same 4 608 slots reaches +8.4 points — which is the feeder question, not the budget one (§5z). Before that,
the 32K context cap is measured **neutral** on v5.20. It was the one
configuration the decode campaign ever found that beat
the shipped default (+9% in `docs/qwen38-decode-12gb-measurements.md` §5o), and it
won by freeing the headroom `45f55bb` now frees by default, so seven interleaved
cold runs at the derived 96 slots put the paired median at −0.10%, inside the
1.6% identical-arm band, with byte-identical output text (§5u). `--max-context` is
therefore a capacity ceiling again, not a speed knob. Before that, the two
load-time RAM lines began reporting the slots *actually* allocated — an operator
who overrode the derivation with `--expert-cache-slots` used to get a log line
naming the rung that never ran (shipped in v5.20); and before that, a local caller
stopped being judged by the OpenAI wire's caps (`RequestRules`, `.local` from the
facade, `.wire` for HTTP), which is what `TT-046` was really about. The toolchain
rule is not a task: **Xcode 27 / Swift 6.4, and nothing else, is supported** —
stated in `AGENTS.md` and carried by the README, the wiki and the release
process. One consequence is worth recording here because it closed a planned
stage: the shipped `.swiftmodule` is not stable across toolchains, and does not
need to be, so the XCFramework was never a fix for a promise this project makes.
The plugin bundles' DeepSeek Harness pin moved to `0.2.1-alpha.2` on 2026-10-11:
both bundles and `tools/dsh_local.sh` support exactly that release, enforced at
load, and the autonomy preset mounts the harness's own ralph bundle where
0.2.1's standard no longer ships the row. It moved again on 2026-10-17, to
`0.2.1-rc.2`, after that release was installed systemwide and the exact-version
gate did what it is for — it denied the plugin rather than letting it write into
a harness home it was not written against. The bump is four pin sites and one
pre-release tag: both `SUPPORTED_DSH_VERSION` constants, three `peerDependencies`
rows, the launcher default and both READMEs, with the refused-release list
updated first so the old release is provably refused, and rc.2's own shipped
`standard` composition verified to parse through the preset builder. The 2026-10-06 source audit closed the
same day with every finding fixed or measured and shipped as v5.19, the first
release the installer's own checksum check accepts. The one open row is an
operator decision and cannot be closed by an automated step here: TT-048 needs a
~69 GB fetch plus both repacks, which no gate or release is permitted to run.

After that, the context ceiling moved: the engine accepts
`--rope-scaling yarn --max-context 2097152` — the LongRoPE 8× over the native
262,144 — while 262,144 stays the native default and 1,048,576 the YaRN default.
It is a position range, not a quality guarantee: the per-dimension `λ` search
from arXiv 2402.13753 is still unimplemented, and at 2M this family costs 12 KB of
KV per token (24.6 GB at 8-bit) before the model, so the rung is for hosts that
can hold it.
