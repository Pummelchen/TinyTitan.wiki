<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

One page for everything that is *not* finished: planned work, work blocked on
hardware or disk, observations that were never explained, traps that have
already cost time once, and ideas parked for later.

**Closed work is pruned from this page.** It used to carry a "recently closed"
log of every finished item; that log is gone, because what shipped is recorded in
the [Changelog](Changelog) and the release notes, and a tracker that repeats it
grows without bound and buries the open work. If something here is finished,
delete the entry rather than annotating it.

This page is engineering-facing. The rest of the wiki describes TinyTitan as it
ships today; nothing here is a promise, a roadmap commitment, or a supported
feature. Every claim carries the measurement it came from, and anything
unmeasured says so.

**Current handover:** `docs/handover-tinytitan.md` in the checkout — the only one,
after the three earlier handovers were deleted on 2026-09-14 so nothing competes
with it. It starts with the prompt for the next session, and carries the rules a
gate or a harness has to follow — installed-models-only verification, when a
baseline can be captured, and the launcher mandate for the benchmark scripts.

---

## 1. Planned work

### Publishing `plugins/dsh-tinytitan` — researched; what is left is a decision, not code

**2026-09-14.** Handover open item 2. All three parts are now resolved or
documented in `docs/dsh-plugin-publication.md`:

- **Where a plugin is published is known.** Upstream has **no registry and no
  catalogue**: a tree search of `deepseek-ai/deepseek-harness` at `master` (11,905
  entries) finds no catalogue, marketplace or `screenshots.json`, and
  `dsh plugin --profile <name> …` only forwards to **pnpm in the profile
  directory** (confirmed in the launcher's `--help`, the shipped README and the
  command itself). Distribution is therefore npm, a `pnpm pack` tarball, or a git
  host — the last needing a `prepare` script and the user's `allowBuilds`
  permission, which upstream describes as permission to execute the package's code
  at install time. Discovery is the **community** curated list
  `awesome-dsh-plugin/awesome-dsh-plugin` (15,655 stars, CC0-1.0), whose whole
  submission is one generated-data file, `data/plugins/<owner>__<repo>.yml`, at
  most 3 per PR, behind CI checks for `dsh.bundle`, repo age, the `dsh-plugin`
  topic and an accurate description. **The handover's "one-file catalogue PR" is
  that repository, not upstream.** The ready-to-copy entry for this subpackage
  (`Pummelchen__TinyTitan--plugins-dsh-tinytitan.yml`, `category: model`, quoted
  because the description contains `: `) is in the document.
- **The licence is settled: MIT on purpose.** The operator's decision, recorded —
  with its reason — in the plugin README: the package is an independent work that
  talks to the server over its HTTP API and copies nothing from the fork's
  lineage, so it is deliberately *not* aligned with the repository's Apache-2.0.
  The tracker's earlier "licence is unsettled" note was wrong.
- **The code half is closed** (`2d9daa9`): the route refresh no longer needs a
  checkout — `generate.js` runs the discovered
  `TinyTitanServer --catalog --models-dir <dir>`, formats the same block and
  applies the same settings surgery, and `test/generate.test.js` pins it
  **byte-for-byte** to `tools/dsh_route.sh --print`.

Readiness against the catalogue's checklist: `dsh.bundle` ✓, a `plugins/`
subpackage (which its CI reads) ✓, the `repository` field ✓, 34 tests ✓, a repo
older than a day ✓, the `dsh-plugin` keyword ✓, and the npm name `dsh-tinytitan`
unclaimed ✓. **Submitted 2026-09-14:** the `dsh-plugin` topic is set on the
repository (it was the only topic there) and
[PR #5094](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/5094)
adds the one data file — +6/−0, mergeable, fork kept level with `main`. Before
opening it, the catalogue's own tooling was run against that fork:
`validateEntries()` clean over 3,633 entries with the filename matching
`slugFor(url)`, `generate-readme.mjs` regenerating the entry into both READMEs,
`awesome-lint` at **79 warnings / 0 errors — identical to a pristine `main`
checkout** (a first run in the fork clone showed an extra `awesome-github` error
that came from that clone's remote layout, not the entry), `added-dates.test.mjs`
3 passed, and `build-site.mjs` producing **3,633 rows × 2 locales** with detail
pages at `docs/p/Pummelchen/TinyTitan--plugins-dsh-tinytitan/` and sitemap entries
in both locales. One trap came out of it: **`build-site.mjs` parses the generated
READMEs, not `data/plugins/*.yml`**, so a yml-only submission builds a site
missing its own entry until `pr-check.yml`'s regeneration step is replicated — a
local row count one below `readEntries()` is that, not a dropped entry. What
remains: `npm publish` (optional for listing, and the operator's npm account) and
the catalogue maintainer's review, plus an optional `screenshots.json`.

### The `thread-sanitizer` gate is intermittent

**2026-09-14.** The job fails on some commits and passes on others with the same
Swift: it reported `data race HTTPServerSupport.swift:106 in closure #1 in
SSEOutbox.next()` on `6f469e1` and passed on `a1ad1be`, which changes only the
v5.5 release notes. Two local instrumented runs are clean — the targeted
`--filter ResponsesAPIHTTPTests` (9 tests) and the full
`swift test --no-parallel --sanitize=thread` (1523 tests in 234 suites, 392 s,
exit 0). `SSEOutbox`'s state is fully lock-guarded and the read frame is
compiler-generated/NIO, so the shape is benign — but an *intermittent* report is
exactly what the gate exists to catch, and a flaky gate reddens unrelated pushes.
Next: reproduce it under load, or with `TSAN_OPTIONS=halt_on_error=0` so every
report is collected, and then fix it, document a suppression, or narrow the
scope. Deleting the job is not one of the options.

### The expert cache cannot be unwired on the models that wire it

**2026-09-14.** `TINYTITAN_KEEP_WIRED` can only turn the wiring *on* —
`ModelProfile.resolve` reads `if env["TINYTITAN_KEEP_WIRED"] == "1" { profile
.keepExpertCacheWired = true }` — while the Qwen3.8 and 35B profile rows already
set it to true for the measured time-to-first-token win. On a 24 GB Mac the
result is a 12 GiB cache that cannot be paged out, measured at 14.72 GB RSS and
11% system-wide memory free with the server idle, which is what makes CoreAudio
glitch while a model is loaded. A `TINYTITAN_KEEP_WIRED=0` path (or a launcher flag
for it) would let an operator trade that TTFT win for a pageable cache. The
half-of-RAM warning added the same day is a different lever and does not help
here: it only fires for an explicit `--ram`, and the default already sits at
that line.

**The dense-GPU item that used to open this section is closed** — the dense
Qwen 3.5 models run on both engines now, and the engine is a per-request
choice for them; the full account is
[the GPU port](#the-dense-qwen-35-models-on-the-gpu-engine) under Recently
closed.

### Release 5.3 — tagged but never published; superseded by 5.4

**2026-09-14 — resolved by shipping the content as 5.4.** 5.3's code was
complete; only the gate record and the publish were missing, and the blocker was
never the release. It was the storage provider: Dropbox had made most installs
online-only on a nearly-full volume and then refused to fetch them
(`FP -1004 "Sync paused" … domain: serverUnreachable`), so `ornith-4` and then
`qwen38-8` could not be read and the phase reported
`parallel expert read failed: Operation timed out`.

Leaving Dropbox removed the cause permanently. What the next session found, and
the state it left:

| Piece | State |
| --- | --- |
| Checkout | moved out of Dropbox to `~/Downloads/TinyTitan`; no Dropbox copy remains, so `models/` now exists on one disk |
| Hydration | **complete** — zero dataless files; every file each manifest declares is present at its declared size, and every `manifestSha256` matches its receipt |
| Install set | **11 installs**, not 19: the Ornith 1.5, Qwen 3.6 and Qwen-AgentWorld 35B installs (6 golden targets plus their MTP sidecars) were **deleted deliberately to save disk and must stay deleted** |
| Golden targets | **4 of 10 present** — `katcoder-4`, `katcoder-8`, `qwen38-4`, `qwen38-8`; `ornith-4/8`, `qwen36-4/8`, `agentworld-4/8` are absent |
| Receipts | all 11 were path-bound to the Dropbox root, so **0 loaded**; re-issued in place on 2026-09-14 (`--verify-install` re-hashes the payload; no re-download) |
| `.build` | rebuilt from scratch — the old products carried the Dropbox absolute path |
| Publish | 5.3 is **not** published and will not be; its content first shipped to users as 5.4 |

**The rule this leaves behind.** Verification uses only the installs already in
`models/` and never fetches a missing one. `tools/release.sh` now reports every
unchecked target by name, refuses to publish unless the notes name them, errors
on an installed model that no gate covers, and fails if the golden phase changed
`models/` at all. `docs/release-process.md` §5 states it; do not reintroduce a
download, conversion or re-install as a way to make a gate pass.

### The six dense installs have no golden baseline

**Found 2026-09-14 by the new coverage guard on its first real dry run; closed
the same day.** Kept here as the record of how it was found.

The guard errors on an installed model that no `check_golden` line covers, and it
immediately failed on `models/qwen3.5_2B_4Bit`. The cause was not an oversight in
the list: `benchmark/golden/` held **ten** files, all for the five MoE families,
and there had never been a stored baseline for the dense Qwen 3.5 2B/4B/9B at
either width. So a release verified **none** of the dense installs — the opt-in
`TINYTITAN_DENSE_EQUIV` / `TINYTITAN_DENSE_GPU_EQUIV` tests were the only things that
touched them, and the release gate does not run those.

**Closed** by capturing all six while the installs were present
(`a5b9ae2`): targets `qwen35-{2b,4b,9b}-{4,8}` in `tools/golden-baseline.sh` and
in `release.sh`'s `check_golden`, the six removed from `NON_GOLDEN_INSTALLS`
(which now holds only the MTP sidecar), and six stored baselines each re-checked
byte-identical. The gate now checks ten baselines on this machine: four MoE plus
six dense.

**The constraint that made this urgent, and that governs it from here:** a
baseline can only be captured while its model is installed, and `models/` is
pruned for disk. The checked set therefore moves with whatever is on the machine
— a target with no install is reported as *not checked* and named in the release
notes, and its stored file stays in the repository for whenever the install
returns. Never delete a stored baseline because its model is currently absent.

### KAT-Coder-V2.5-Dev: four converter/loader bugs fixed, then the ordering bug the install exposed

> **Status, 2026-09-13 — RESOLVED, KAT is supported at both widths.** The four
> converter/loader bugs below were fixed first, and the conversion that followed
> produced an install which passed every structural check and generated nonsense;
> that turned out to be a **fifth** bug, the converter filing routed experts by
> arrival order instead of index, and it is fixed in `862241d` (see
> [RESOLVED — the converter fused experts in arrival order](#resolved--the-converter-fused-experts-in-arrival-order)
> below). Both installs are in `models/` —
> `kat-coder-v2.5_35B_A3B_4Bit` and `..._8Bit` — with 256 experts per layer,
> `expertStride 1769472`, 41 packed expert files, verifying receipts, verified
> continuations at both widths, and a stored golden baseline per width
> (`katcoder-4`, `katcoder-8`, checked in `tools/release.sh`). Measured on the
> base M3: **17.86 tok/s** at 4-bit, **6.91** at 8-bit. The consumer installers
> cover both (`tools/install_models.sh katcoder`, `katcoder-8bit`, or
> `katcoder both`).

#### The four bugs (all fixed, with tests)

| # | Where | What was wrong | Fix |
| --- | --- | --- | --- |
| B1 | `TinyTitanRepack/Core/Format/IndexLoader.swift` (`maximumIndexBytes: 4 MiB`) | Refused KAT's **9.7 MB** snapshot index. The bound scales with `tensors x key length` and the converter's renames roughly double key length; the literal came from replacing `Data(contentsOf:)` with a bounded read, not from a measurement. `RemoteSnapshotLoader` had **the same 4 MiB cap copied in**, so neither the local nor the remote install path could build KAT. | Raised to 64 MiB (matching the repo's other metadata caps); the remote loader now references the same constant so the two cannot drift. |
| B2 | `TinyTitanRepack/Core/Writing/ResidentWriter.swift` (`BoundedScratch.defaultLimitBytes`, 1 MB) | Refused a resident index of ~4.2 MB. `BoundedScratch` is documented as the **per-worker staging** budget; the resident index is the finished output and scales with the expert count. | Bounded by `GTurboFormatV1.residentIndexMaxBytes` (32 MiB), the same constant `GTurboResidentIndexCodec` and `VerifiedInstallTool` enforce on read. |
| B3 | `TinyTitan/Infrastructure/ModelIO/ManifestReader.swift` (`defaultMaxBytes: 4 MiB`) | The runtime refused to **load** the install with `manifest.json size 6248789 exceeds metadata cap 4194304`, after `--verify-install` had already accepted the same file against its own 64 MiB cap. The manifest's `quant` table carries one entry per differing-width tensor. | Raised to 64 MiB; `VerifiedInstallReceiptReader.defaultMaxBytes` now references it, and a cross-module test asserts runtime == repacker so they cannot diverge again. |
| B4 | `tools/prepare_agentworld.py` | **The important one.** KAT ships routed experts **unfused** (`model.language_model.layers.N.mlp.experts.E.{gate,up,down}_proj.weight`, 30,720 tensors), but the converter only fused the `experts.gate_up_proj` spelling, and `RepackPlanner.routedExpertRole` only recognises `.mlp.switch_mlp.`. So **every routed expert was classified as a resident weight**: the built install declared `expertsPerLayer: 0`, had no `packed_experts/layer_NN.bin`, and would have kept all 256 experts per layer **in RAM instead of streaming them from SSD** -- defeating the entire point of TinyTitan. It was loadable, which is the dangerous part. | New `FusedExperts` accumulator stacks each layer's 256 per-expert tensors into the fused `switch_mlp.{gate,up,down}_proj.weight` form the repacker and runtime already understand, so KAT follows exactly the Qwen 3.6/AgentWorld path. It is bit-exact (group-64 quantization is last-dimension only), releases a layer as soon as its last expert lands (peak ~1.5 GiB), and `main` refuses to write the index if any layer is incomplete. `--plan` now reports the consolidation. |

#### Verification evidence

- **The fusion is bit-exact and correctly ordered**, measured directly:
  quantization of a stacked `[E, F, H]` tensor is byte-identical per expert to
  quantizing each expert alone (`packed`, `scales` and `biases` all compared),
  and expert ordering is preserved (checked through the biases, which is where
  an affine offset lands).
- **A conversion built with B4 ran to completion**: 20.0 GB, 13 shards, exit 0.
  The snapshot index has **all 40 layers** with `switch_mlp` gate/up/down at
  **256 experts each** (120 tensors per role) and **zero** leftover
  `mlp.experts.N` names. That snapshot was then lost (below).
- **B1–B3 have regression tests that reproduce the production error**: with the
  old 4 MiB bound restored, `IndexLoaderSizeTests` fails with the exact
  `size ... exceeds 4194304-byte cap` message; `ResidentWriterTests` pins the
  format ceiling and both sides of it; `ManifestReaderTests` pins runtime ==
  repacker. The release binary was also checked directly to accept a 13.5 MB
  index.
- **Full suite green on the fixed tree**: `swift test --no-parallel` →
  **1470 tests in 228 suites passed**, plus `tools/lint.sh` clean.
- **Install receipts re-issued after the checkout move**: all **17/17** installs
  verify (`reissued ok=17 fail=0`). No install was lost to the move.

#### The download is the whole critical path: what was tried, and what worked

Four things were changed to get the 69 GB checkpoint down this link, and each
was measured rather than assumed:

| Attempt | Result |
| --- | --- |
| HTTP/2 (the default) | Unusable: the host resets the stream every few seconds (`curl: (92) HTTP/2 stream N reset`), so the run lived in retries. 214 KB/s over a 90 s sample and it never finished the range. |
| HTTP/1.1 | 908 KB/s over the same range and it completed. Forced from then on. |
| Concurrent connections | **This beats the throttle.** The host limits *per connection*: while one download ran at 205 KB/s, a second beside it added 488 KB/s. A pool of three holds ~2.2 MB/s aggregate. |
| **The Intel VPS as a relay** | **Tested and rejected -- do not retry.** The VPS pulls from Hugging Face at **40 MB/s** (5.37 GB in 45 s), but this Mac pulls *from the VPS* at **1.40 MB/s**, the same as from Hugging Face. The Mac's own link is the ceiling, so no relay can help. |

The last change is the one that makes the run possible at all. A single
connection cannot hold 5.3 GB: the host truncates the response every few
minutes (`curl: (18) end of response with N bytes missing`). Downloading whole
files made every truncation cost everything, so a run could never finish -- the
attempts were shorter than the interval between truncations. Shards are now
fetched as **64 MiB ranged requests**, each length-verified before it is
accepted, and a partial file is resumed at its own offset. Byte ranges do work
(the CDN answers 206), and a truncation now costs one chunk.

Resuming is safe *because of the length check*: the dangerous case -- curl
appending a fresh copy to a truncated prefix -- yields a file whose size is not
the header's, so it is rejected instead of decoded into silently wrong weights.
The expected size is derived from the shard's own header (8 + header length +
the last tensor's end offset) and cross-checked against the CDN's
`Content-Length`; the two agreed exactly on every shard checked.

#### The operator error, recorded rather than hidden

The first fully-correct 4-bit snapshot was deleted by this session when
`.build` was removed to clear a stale SwiftPM module cache (the move to
`…/Dropbox/Coding/TinyTitan` had left precompiled modules bound to the old path).
The conversion had been writing to `.build/katcoder-affine-4bit`, so the
snapshot went with the cache. The handover's own note calls `.build`
disposable, which is true of build products but was not true of a conversion
output stored inside it. **The re-run writes to `.katcoder-snapshot/` and
`.katcoder-work/` (outside `.build`, and listed in `.git/info/exclude`) so no
build cleanup can touch it again.** Cost: one 69 GB re-download.

#### RESOLVED — the converter fused experts in arrival order

> **2026-09-13, fixed in `862241d`.** The fault was in
> `tools/prepare_agentworld.py`'s expert accumulator, and it is the kind that no
> downstream check can see.
>
> **The bug.** KAT ships routed experts one tensor per expert, and the converter
> stacked them into the fused axis the repacker packs. It did so by **appending**,
> which is only correct when the experts arrive in ascending index order. They do
> not: the checkpoint index is lexicographically sorted, so layer 0's experts
> arrive `0, 1, 10, 100, 101, … 109, 11, 110, …` -- **48 non-consecutive steps**
> -- and 12 of the 40 layers also split their experts across two shards. The
> fused axis was therefore ordered by *arrival*: expert 3's weights sat at index
> 0, expert 0's at index 1, and so on. The runtime routed to expert *k* and read
> expert *j*'s weights.
>
> **Why nothing caught it.** Every expert's bytes matched the checkpoint exactly;
> the shapes, the manifest, the `packed_experts` layout and
> `validateRoleUniformity` were all right; the receipt verified; and
> `gturbo_diff_snapshot` reported all 613 residents byte-identical. The model
> answered fluently and *partly* correctly -- "the capital of France" appeared,
> then collapsed into repetition -- at **both** 4-bit and 8-bit, because the
> logits were computed from the wrong experts. A byte-faithful conversion of the
> wrong arrangement.
>
> **How it was found.** Not by reading. A **control conversion** of Qwen 3.6 --
> the same geometry, whose source ships experts already fused -- through this
> same converter answered correctly (" Paris, a city renowned for its rich"), which
> isolated the fault to the per-expert path. Comparing **expert 255** rather than
> 0 or 1 against the checkpoint then exposed the ordering. Two earlier readings
> of this code had called the fusion correct because they spot-checked experts 0
> and 1 -- which happen to arrive first. That is the lesson worth keeping: for an
> ordering bug, spot-checking the first elements is worse than useless, because
> it produces false confidence.
>
> **The fix.** The accumulator preallocates the expert axis and files each expert
> at its own index, rejecting a duplicate rather than silently overwriting. Both
> widths were rebuilt from the checkpoint and re-installed:
>
> | prompt | before | after (4-bit and 8-bit) |
> | --- | --- | --- |
> | `The capital of France is` | `the capital of the capital of the capital` | **` Paris.`** |
> | `Once upon a` | `, the, the, the, the` | **` time, there was a young and curious`** |
> | `1, 2, 3, 4,` | `5, 6, 7,` | `5, 6, 7` |
>
> **The gate.** `tools/lint.sh converter` (part of `all`, which CI runs) feeds
> experts in shuffled order and asserts each lands at its index. Reverting to
> append reproduces `[3,0,7,1,5,2,6,4]` and fails it, so the bug cannot come back
> silently. It lives in `lint.sh` rather than the Swift suite because no Swift
> test can observe a Python converter bug.

#### (Superseded) VERIFICATION FAILED — the install is built correctly and generates nonsense

> **2026-09-13.** The conversion and install completed, and every structural
> check passes, but **the model's output is wrong**, so KAT is **not** supported
> and must not be described as verified. This is a correctness blocker, not a
> download or disk one.
>
> **What the run produced.** 69.33 GB checkpoint fetched (13/13 shards); a
> 20.04 GB snapshot; an install at
> `models/kat-coder-v2.5_35B_A3B_4Bit` (19 GB) whose receipt verifies
> (`Verified 47 files (20078208411 bytes)`).
>
> **The install is structurally correct — the bug that mattered is fixed.** The
> pre-fix build declared `expertsPerLayer: 0` with no `packed_experts/`; this one
> declares **256** experts, `expertStride 1769472`, **41 packed expert files**
> (`layer_00.bin` = 432 MB), `model_weights.bin` only 1.8 GB, and 17 GB of routed
> experts streamed from SSD. Snapshot: 40/40 layers, 120 fused tensors per role,
> **0 leftover per-expert names**.
>
> **The fusion itself is byte-correct — measured, not assumed.** Source expert 0
> was range-fetched from the checkpoint, quantized here, and compared against the
> snapshot's fused tensor: `packed`, `scales` and `biases` all matched exactly
> for `gate_proj`, `up_proj` and `down_proj`.
>
> **What is wrong.** Output is fluent but unrelated to the prompt:
>
> | prompt | output |
> | --- | --- |
> | `The capital of France is` | `the capital of the capital of the capital` |
> | `Once upon a` | `, the, the, the, the` |
> | `def add(a, b):` | `a, b` / `a, b` |
> | `1, 2, 3, 4,` | `5, 6, 7,` (**correct**) |
> | `The three primary colors are red, blue and` | `, and the three primary colors are red, blue and,` |
>
> The pattern is **prompt echoing / no context integration**. A trivial counting
> completion is right; anything needing context collapses. On the same runtime and
> the same prompt, `qwen-agentworld_35B_A3B_4Bit` opens a proper think block, so
> the runtime is sound.
>
> **Ruled out, each by measurement:** the runtime (two other installs answer
> "Paris" correctly); expert fusion (byte-compared against source); the `arch`
> block (**byte-identical** to AgentWorld's); rope parameters (identical
> `partial_rotary_factor 0.25`, theta 10M, `mrope_interleaved`); the tensor
> inventory (full-attention vs linear-attention layers both complete, q/k norms
> present); norm folding (layer-0 input norm mean ≈ 1.03, i.e. folded);
> quantisation widths (`quant_bits` matches what is packed); and the router's
> representation (`router: 8` with no per-tensor entry is exactly what the
> working AgentWorld install has, so it is **not** the cause).
>
> **Not yet ruled out / next probes, in order:** the attention and GDN tensors'
> *values* as opposed to their presence; whether a shorter-than-prompt context
> (positional) fault sits in the full-attention path that only the 4th layer
> uses; and a differential conversion where a *known-good* model
> (AgentWorld/Qwen 3.6) is re-run through this exact path and its output compared
> — which needs a fresh conversion from source, since no local snapshot exists
> for them.
>
> **Cost note:** diagnosing this further wants the source checkpoint available
> for reference comparisons, which means re-fetching. The artifact itself is
> correct enough that a fix to the runtime path would not require re-downloading.

#### Remaining tasks

> **The earlier pause is over: the checkpoint downloaded (13/13), the snapshot
> was written (20.04 GB) and the 4-bit install exists and verifies.** The task
> list below is therefore superseded where it says "paused" or "blocked on 1".
> The real blocker is now the verification failure above.

| # | Task | State |
| --- | --- | --- |
| 1 | 4-bit conversion | **DONE** — 20.0 GB, 40/40 layers × 256 experts, fused correctly |
| 2 | 4-bit install | **DONE** — `expertsPerLayer: 256`, 41 packed expert files, receipt verifies (47 files) |
| 3 | Real-model verification, 4-bit | **PASSED** — the three oracle continuations behave; `katcoder-4` baseline captured and re-checks identical |
| 4 | Receipt | **DONE** — re-issued and verified at both widths |
| 5 | 8-bit build | **DONE** — 36.9 GB snapshot, installed, `expertsPerLayer: 256`, receipt verifies |
| 6 | 8-bit verification | **PASSED** — same continuations; `katcoder-8` baseline captured and re-checks identical |
| 7 | Install descriptors | **DONE** — both widths carry the per-width `sourceSnapshotHash` in the install manifest |
| 8 | Docs flipped to supported | **DONE** — README, `Getting-Started`, `Features`, `Roadmap` |
| 9 | Root cause of the wrong output | **FOUND AND FIXED** — expert fusion was by arrival order (`862241d`), with a `tools/lint.sh converter` gate |
| 10 | Idea: stream KAT from Hugging Face directly | parked (a real feature, not scheduled) |

#### What the handover got wrong, and what to carry forward

The handover said KAT "is the geometry **and the code path** this runtime
already runs". The geometry and the config cross-check were right; the **tensor
naming was not**, and that assumption is exactly what hid B4 until a real
conversion ran. The cheap pre-flight checks in `docs/adding-a-model.md` all
passed and none of them could have caught it, because they inspect the config
and the index *namespaces*, not whether the routed experts are fused. The check
that would have caught it -- and which is now part of `--plan`'s output -- is:
**do the converted routed experts land under `switch_mlp`?**

Also worth carrying: an install that *loads and runs* is not evidence that it
was built correctly. KAT's wrong install answered nothing in this session
because the manifest cap stopped it first, but had that cap been permissive it
would have loaded, generated plausible text, and quietly ignored SSD
streaming.

#### KAT-Coder-V2.5-Dev: the pre-conversion research (kept for reference)

**2026-09-11.** Asked for as a new family member at 4 and 8 bits.
`Kwaipilot/KAT-Coder-V2.5-Dev` is `qwen3_5_moe` -- a Qwen3.6-35B-A3B
fine-tune -- so it is the geometry and the code path this runtime already runs
for AgentWorld and Qwen 3.6 (2048 hidden, 40 layers, 256 experts at top-8,
gated DeltaNet with full attention every fourth layer). Its `rope_parameters`
block is AgentWorld's exactly (`mrope_interleaved`, `mrope_section [11, 11, 10]`,
partial 0.25, theta 10M), which is why the text path needs no new kernel.

**Checked before any download**, against the checkpoint's own index at the
pinned revision `7be56fe`: 31,333 tensors, none outside the three namespaces
`prepare_agentworld.py` knows, `lm_head.weight` present, and **no
`model.visual.*` and no `mtp.*`** -- the config declares a vision tower, the
checkpoint does not carry one, so `skipped()` removes nothing. `--plan
--bits 4 8` classifies the 4-bit build as 30,970 tensors at 4 bits with 2 at 8
(embedding and head) and 361 kept at bf16 (52 MB), the 8-bit build as 30,972 at
8 bits with the same 361 keeps, and puts the output at **20.0 GB at 4-bit and
36.9 GB at 8-bit** -- the latter identical to Ornith's and AgentWorld's 8-bit
outputs, which is what identical geometry should give. Both EOS ids its
`generation_config.json` lists (248044 `<|endoftext|>`, 248046 `<|im_end|>`)
already resolve as stop tokens in this runtime.

**Four checks done by reading, before any download** (all of them recorded in
`docs/adding-a-model.md`, because each has a failure mode that would otherwise
surface at the end of a 69 GB conversion):

- **The chat template is byte-identical to AgentWorld's** everywhere that
  matters -- ChatML markers, the `<tool_call>` block, the thinking block and the
  generation prompt -- with exactly two differences: AgentWorld carries an extra
  `audio` content branch, and a mid-conversation system message raises on
  AgentWorld where KAT renders it inline. The runtime renders with the model's
  own `chat_template.jinja`, so this also answers the roadmap's tool-call
  question: the dialect is the one the parser already handles on real output.
  Real-output checking still belongs to verification.
- **Every key the repacker's `loadQwen35MoE` requires is present** in KAT's
  `text_config` -- all seventeen `try i(...)` keys, `layer_types`, and both
  `rope_parameters` values.
- **KAT matches `crossCheckProductionQwen35MoE` exactly** (2048 hidden, 40
  layers, 16 heads / 2 KV, head 256, vocab 248320, theta 1e7, partial 0.25, 256
  experts at top-8, tied head false, gate true, the same 3-linear-then-full
  mask), so the repacker's strictest config check will treat it as the
  production geometry rather than an unknown variant.
- **The tokenizer sidecar is complete for what each side needs**: the two
  required files are present, `special_tokens_map.json` and
  `chat_template.json` are absent but optional (the converter skips a missing
  optional file), and `chat_template.jinja` -- which the runtime requires and
  errors without -- is there.

**Landed:** the converter's pinned `katcoder` entry, the installer catalogue
(`katcoder`, `katcoder-8bit`), the launcher's key/stem/label and its fallback
list, the served id `kat-coder-v2.5` with its display name, and ModelProfile
rows for both widths. The naming was cross-checked rather than assumed: the
installer's two directory names, the launcher's `katcoder` stem and its
no-server fallback catalogue all resolve to
`kat-coder-v2.5_35B_A3B_{4,8}Bit`, verified by sourcing `tools/tinytitan_models.sh`
and resolving the key (the launcher's help and unknown-model error name it
too). No other place in the tree enumerates models: `tools/install_models.sh`
and its shared `tools/tinytitan_models.sh` catalogue are the list, the
repacker's pinned source table (`SupportedModelSource.all`) is the source list,
and an install path is composed from the install's directory name. The rows
carry **KAT's own temperature (1.0)**, not
Qwen 3.6's 0.6: its `generation_config.json` specifies 1.0 / top-k 20 /
top-p 0.95, and a fine-tune does not inherit its base's sampling by default.
The cache budget, prefetch depth and wired cache are **inherited from the
identical geometry, not measured on this install** -- stated in the row's
comment rather than implied.

The golden targets are declared ahead of the install, which is deliberate: the
check skips a target whose directory has no receipt, so the release gate stays
green here, and the first machine that installs KAT cannot release without
capturing its baseline. `--check katcoder-4` today fails closed with
`no verified install at models/kat-coder-v2.5_35B_A3B_4Bit`.

**Pending, in order** (superseded on 2026-09-12 by the status block at the top
of this entry -- kept because it records what was expected before the
conversion ran):

1. The conversion and the two installs, after the checkout has been moved to
   its final path (an install receipt is bound to an absolute path, and this
   move invalidates all of them; `Getting-Started` has the re-issue command).
   **Done 2026-09-12**: the receipts were re-issued, 17/17 OK.
2. ~~The two install descriptors.~~ **Superseded**: KAT is wired through the
   pinned `katcoder` revision in `tools/prepare_agentworld.py` and the
   `katcoder`/`katcoder-8bit` catalogue rows, and the install manifest records
   the converted snapshot's index hash as `sourceSnapshotHash`. The pre-fusion
   value `cd431080…` must not be used: the fixed converter changes the index, so
   the hash is read from the new install's manifest.
3. Real-model verification (the continuations this project uses) and the first
   measured row. **Still pending**, blocked on the install.

**Two deviations from the checkpoint's own recommendations, stated rather than
hidden.** Its card and `generation_config.json` use `presence_penalty: 1.5`;
this runtime implements exactly one value, `0.0`, and refuses others by name, so
KAT runs at 0.0. That is a sampler change with a numerics argument to make, not
a config line, and it stays on the roadmap as the one genuine capability gap.
Its template also accepts `preserve_thinking` (keep reasoning from *historical*
turns instead of only the latest), which has no equivalent here: TinyTitan renders
the latest turn's thought, as it does for every Qwen-family model. Both are
inherited limitations of the platform KAT is joining, not regressions -- and
neither is measured yet, so neither is claimed to be harmless. The
`qwen3_coder` tool-call dialect also remains unchecked against real output.

The brief that covered this work -- what is verified, the receipt loop after a
move, the conversion and its checks, the disk decision and the traps -- lived in
a KAT-era handover document. Those handovers were deleted on 2026-09-14 and the
traps that still bite were folded into `docs/handover-tinytitan.md`, which is the
one current brief.

**Disk is the constraint on the 8-bit build, and it is arithmetic now, not an
estimate.** The volume holds 473 GB of installs with 70 GB free. Both builds run
the same way: at most two source shards in flight (~11 GB), then a snapshot and
an install that exist at the same time, so:

| Build | Shards | Snapshot | Install | Peak |
| --- | ---: | ---: | ---: | ---: |
| 4-bit | ~11 GB | 20.0 GB | ~20 GB | **~51 GB** -- fits in 68 GB |
| 8-bit | ~11 GB | 36.9 GB | ~35 GB | **~83 GB** -- does not |

After the 4-bit install lands, roughly 50 GB is free, so 8-bit is short by about
33 GB. What can be freed without deleting a model is about 1 GB (the staged
release under `.build/releases` and test logs) -- the 6.9 GB of `.build` is
mostly build products that rebuild, and 3.2 GB of it is the dense 2B snapshots
the CPU equivalence gate runs against, so it is not free space either. My own
temporary files are ~25 MB; `/private/tmp` is 6.9 GB but almost all of it
belongs to other checkouts. That leaves a model:

| Candidate | Frees | Rebuild cost |
| --- | ---: | --- |
| One 35B-A3B 8-bit install (`ornith15-8bit`, `qwen36-8bit` or `agentworld-8bit`) | 34 GB | ~70 GB streamed through the converter, then the install |
| `qwen3.8-flash-next_125B_A6B_8Bit` | 220 GB (162 GB for the 4-bit) | the 125B conversion, hours and a much larger stream |

**Correcting an earlier figure in this entry:** the 125B installs are 162 GB and
220 GB on disk (174 GB and 236 GB of manifest payload), not "125-162 GB" as
first written here. 125 is the parameter count, not the install size.

This is recorded rather than worked around: nothing here deletes an existing
install, and the converter streams shards instead of staging the 69.3 GB
checkpoint, which is already the reason the peak is not 90 GB larger.

Numbering follows `docs/v4.6-optimization-inventory.md`, which holds the full
detail for each.

For model and interface work that people have asked for but nothing here
commits to — KAT-Coder-V2.5-Dev, the Open Responses specification, and
DeepSeek V4.1-Flash — see the [Roadmap](Roadmap). It is deliberately
separate: this page records work that is real and its state, that page records
what each request would actually take.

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

Item 9 was written to remove a limitation that no longer exists. `599d454`
refused contexts past the window where dense attention is exact, but the QSA
indexer was implemented the same day — `f5b1720` on decode, `23eb4c4` on
prefill — and the gate is now unreachable: `requireQSAExact` throws only when
`qsaIndexer` is nil, and `qsaIndexer` is non-nil exactly when the sparse
indexer is enabled, which is the same condition that makes `qsaExactness`
non-nil. So **nothing is refused today** for this reason. Exact block-wise
merging is still worth having on its own merits — it would make attention over
arbitrarily long KV exact in bounded memory, and it is arithmetic rather than
CUDA, so it ports to Metal — but it is no longer unblocking a shipped refusal.
The doc comment at `RealForwardRunner` says the same thing: the gate "only
fires for a family that declares a sparse indexer without one being built —
which nothing does today".

Item 10's minimum-gain threshold in the source is 0.5%, which is far inside our
noise floor and **must be re-derived** before the tuner decides anything.

### The CPU side-engine, as memory's resident helper

The memory **store and its guard ship**; the Qwen 3.5 2B is not yet wired in
as the resident service that proposes and checks facts. What exists is the
measurement that decides the design: with a 35B generating, one CPU thread
costs it **3%** (inside the noise) and still yields ~7 tok/s of 2B, two threads
cost 13%, and past that the two engines take turns at the memory controller.
So engine width is a *scheduling* decision — one thread while a person waits,
four in the gaps — which is the opposite of what "the CPU is idle" predicts.

What a 2B can be trusted with is also measured, and it is narrow: asked to
decompose a 1,500-character fact and return the surviving clauses it echoed
its input in **38 of 47** answers, but asked **one clause at a time** —
"did the person state this?" — it scored **92%**, kept 28 of 30 of the person's
clauses and rejected 7 of 8 model inventions. One decision per call, a closed
answer set, and no lazy branch; the five prompt rules are in
`docs/side-engine-tasks.md`.

Still missing before it ships: the resident service, the scheduler that reads
whether a client generation is in flight, and T2–T5 (durability, contradiction,
supersession, duplication), which are designed but unmeasured.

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

### Requests from issue #5 that do not apply here

The icon request in issue #5 is done and shipped in 5.4. The same issue listed
three Fieldfare features the requester wanted here, and all three were features
of a GUI front end — which TinyTitan does not have: it is an engine and a
loopback server, and the client owns everything with a window. They are
recorded as closed rather than open, so nothing here sends a future session
after a front end:

- **Image upload** — a prompt that carries an image. Every model here is
  text-only, the Qwen 3.5 9B among them (its vision tower is deliberately not
  repacked), so nothing in the current engine can consume an image with or
  without a UI.
- **Conversation history** — durable, resumable conversations. This was a
  renderer feature. A client gets the equivalent from the server's stored
  Responses and its prompt-state reuse; the engine persists no conversation of
  its own.
- **LaTeX rendering** — typeset math in responses. This was a renderer
  feature; typesetting is the client's job now.

Not scheduled, not sized, and not a commitment.

---

## 2. Blocked on hardware or disk

| Blocked | Needs |
| --- | --- |
| Validation on M1, M2, M4, M5, M6 | those machines |
| ANE behaviour across chip generations | same |
| Qwen3.8-Flash-Next 8-bit build | *not* disk -- see section 5, the runtime cannot execute it |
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

## 3. Unexplained observations

Open questions with real measurements behind them and no accepted cause.

### Two engines, one install, two answers at 4-bit

**2026-09-11, "Capital of Paris" matrix, three repeats each.** Qwen 3.5 2B
4-bit, asked the ambiguous prompt, answers *degenerately* on the GPU path --
"The capital of France, and the capital of the country **France**, is
**Paris**. Paris is the capital and capital city of France. It is the capital
of the French Republic and the capital of the French Republic." -- and cleanly
on the CPU path with the same weights: "The capital of France is **Paris**.
Located on the left bank of the Seine River..." (51 tokens). The GPU text is
identical in all three repeats, and the plain control question is clean on both
engines ("The capital of France is Paris.", 8-9 tokens), so this is not
sampling noise and not the prompt alone.

The port's equivalence gate is what makes this a puzzle rather than a bug
report: it drives both engines from the same prompt and the layer dumps agree
-- L0-L2 matched the Python reference to bf16 rounding, and after the width fix
L3's `v` matched exactly. Greedy decoding needs only one near-tie to diverge,
and at 4-bit this one diverges into a repetition on the GPU path. What is
unexplained is which near-tie, and how close a tie has to be for the two engines
to disagree; the gate compares dumps, not the argmax of the final logits.
Measurements: [One Prompt, Every Model](Capital-of-Paris-Smartness), prompt 1, rows 1-2.

### AgentWorld 8-bit thinks with the switch off

**2026-09-11, "Capital of Paris" matrix.** Qwen AgentWorld 35B-A3B 8-bit, asked
that prompt with the server's `--reasoning off`, spends its whole 128-token cap
inside a `<think>` block and stops there (`finish_reason: length`); the re-run
reproduced it exactly (128 tokens, 9.02 tok/s). The 4-bit install under the same
server answers in 8 tokens (`stop`).

The template is not the difference, and neither is the request path: both
installs carry a byte-identical `chat_template.jinja`, which with
`enable_thinking: false` renders a *closed* `<think>\n\n</think>` block, and the
only differing sidecar is `config.json`'s quantization spec (4-bit honours two
8-bit overrides -- embedding and head -- and 8-bit is uniform). So the 8-bit
weights reopen a block the prompt had closed. It is not a runaway either: at a
512-token cap it stops by itself at 482 tokens with the answer after the closing
`</think>`.

**What the model does to a client is fixed** (**C90**): a thought the model
starts while the switch is off is reasoning, not the answer, so it rides
`reasoning_content` and the server logs `thinking off, but the model wrote N
characters of reasoning` on the request's line. Before that fix the scaffold
arrived as `content` and a client capping tokens got a thinking transcript where
it expected an answer.

**What stays unexplained** is why two widths of one checkpoint disagree this
sharply, and what the catalog should advertise: `/v1/models` offers `off` for
this install as for every other Qwen 3.6-family one, and for the 8-bit install
`off` still means "think anyway" -- it now says so in the log and in
`reasoning_content` rather than silently. Three repeats make the shape of it
sharper: the thought appears on the ambiguous prompt only (3/3, 477 characters
each time), never on the plain control question, and never on the 4-bit install
of the same family. No cause is accepted; the report is
[One Prompt, Every Model](Capital-of-Paris-Smartness) and the raw rows are in
`benchmark/benchmark-results/capital-of-paris-20260911T1935/`.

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

## 4. Traps that have already cost time

Each of these produced a confident wrong conclusion at least once.

- **`find` does not follow a symlink given as its own starting point, and a
  release shipped without its resources because of it.** `release.sh` staged the
  products with `cp "$BIN/$product"` and the bundles with `find "$BIN" -maxdepth
  1 -name '*.bundle'`. Both are correct as written — except that this toolchain's
  `$SCRATCH/release` is a symlink to `out/Products/Release`, which `cp` follows
  and `find` does not. The bundle copy matched nothing, no gate noticed (nothing
  asserted the archive's *contents*), and the 5.6 release was published with six
  executables and no `TinyTitan_TinyTitan.bundle`: every downloaded binary died
  with `Fatal error: unable to find bundle named TinyTitan_TinyTitan` on the first
  model load. The script now resolves the products directory physically, refuses
  to stage without that bundle, and greps the finished archive for it. **The rule
  this cost a release to learn: after publishing, download the artifact and run
  it from a clean directory.** Every gate in the runbook passed while the
  published binaries were unusable; the asset was repaired from the same tagged
  build, without moving the published tag.

- **Renaming the checkout folder invalidates more than the model receipts.**
  `.build`'s *debug* half is compiled against absolute paths, and after
  `Downloads/NVMAI` → `Downloads/TinyTitan` it held 7,312 files naming the old
  path, so `swift test` died with `precompiled file …_Builtin_stdbool….pcm was
  compiled with module cache path '/Users/andreborchert/Downloads/NVMAI/…'`
  before a single test ran. `release.sh` surfaces that as `swift test did not
  report a passing run`, which reads like a failing test and is not one — check
  the test log for a compiler error. The release build had been rebuilt after the
  rename and was fine; only the debug tree was stale. The fix is to remove
  `.build/arm64-apple-macosx/debug` and let it rebuild: it is not a cache purge
  to make a gate pass, it is invalid build output. Every install receipt is
  invalidated by the same rename, for the same reason (absolute paths) — see 5a.

- **Benchmark noise is ±15% run-to-run.** Only interleaved within-run
  comparisons are load-bearing. Absolute numbers are not comparable across
  runs and must be re-taken on a verified-idle machine before publication.
- **Sequential config sweeps fake wins** through page-cache warming. Interleave
  arms, discard a warmup per arm, and always re-measure an unchanged config as
  a control.
- **GPU contention looks exactly like a regression.** A background game halved
  decode once. Check `ioreg` before believing any regression.
- **A full `swift test` can starve a task for tens of seconds.** Wall-clock
  waits are wrong by construction: a test that sleeps for a fixed interval and
  then asserts is a flake, so wait on a signal or inject the clock instead.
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
- **A model install in a synced folder can be online-only, and then the golden
  gate fails with a runtime-looking error.** Found cutting 5.3. Dropbox had left
  seven installs with zero blocks allocated (`fileproviderctl evaluate <path>`
  → `isDownloaded = 0`), and every packed-expert read returned
  `parallel expert read failed: Operation timed out`, which `release.sh` reports
  as `golden baseline mismatch (<target>)`. It is neither a mismatch nor a
  runtime fault: `cat` on one of the files fails the same way, in 0.6–12 s. Two
  things make it look like a bug in the model — the message names a read failure
  inside the streaming pool, and the *first* target in the list still passes
  because that install happened to be local. Diagnose with
  `find models -type f -size +1M -exec stat -f "%b %z %N" {} \; | awk '$1*512 < $2*0.9'`
  before touching the runtime. Materializing is the fix (`cat <file> > /dev/null`,
  which is what the provider hydrates on, at ~2–15 MB/s); it needs the full
  install's worth of free disk, and a volume that is too full makes the provider
  refuse the fetch outright, so the failure mode appears with no disk-space
  message at all. Seven installs cost 24 GB to hydrate; the 125B 8-bit install
  would have needed 134 GB against 123 GB free, so `qwen38-8` was skipped by
  name for the 5.3 release rather than deleted from the gate's list — see
  `TINYTITAN_RELEASE_SKIP_GOLDENS` in `docs/release-process.md`.

---

## 4a. Renaming an install invalidates its receipt, and re-issuing loses the source

Two facts about `verified-install.json` that cost time on 2026-09-01 and will
confuse a provenance audit later.

**The receipt binds to an absolute path.** Renaming or moving an installed
model makes it refuse to load: *"the receipt was issued for &lt;old&gt; but the
model is now at &lt;new&gt;"*. The runtime is right to refuse -- it will not run an
unverified payload -- and the error names both paths and the exact fix. Repair
is `TinyTitanRepack --verify-install --input-gturbo &lt;dir&gt;`, which re-hashes in
place with no re-download: a few minutes for a 162 GiB install, seconds for a
1.4 GiB draft head. **Plan the re-issue as part of any rename**, not as a
discovery at load.

**A re-issued receipt drops `sourceRepoID`.** After re-issue the field reads
`None` and `toolVersion` becomes `TinyTitanRepack verify-install`. This is not
damage from the re-issue path being wrong -- Ornith installs nobody has touched
show the same, having been verified at some point too -- but it means a
re-issued receipt records *what the payload hashes to* and no longer *where it
came from*. Provenance survives in `sourceRevision`, which keeps the snapshot
hash, and in `manifest.json`'s own `sourceSnapshotHash`.

Practical consequence: **do not read `sourceRepoID` as evidence of origin.**
For the Qwen3.8 pair it is `None` on both the target and the draft head, and
both were nevertheless built from Qwen's own bf16 release -- the snapshot
hashes are what prove it.

---

## 4b. 8-bit for Qwen3.8-Flash-Next, and the seven families kept at 16-bit

**Shipped.** 8-bit was refused at load from `3e86f78` until the kernels were
given a path for it; it is now the model's *golden* build.

### Why it was refused, and what fixed it

`HyperConnection`, `PLEBlock` and `QSAIndexer` each constructed a
`DequantInt4GEMV` with no affine variant and no bit-width parameter, so an
8-bit install handed them 8-bit weights that they read as nibbles. It did not
throw: the install built, passed the snapshot verifier, loaded, answered
" Paris" and then degenerated. Each kernel now dispatches on width.

**The build pipeline was verified by that exercise**, which was the point of
running 8-bit before the 4-bit rebuild. It also found five defects, four latent
in code predating the day: an argument-parser loop that never terminated, a
tokenizer requirement that refused draft heads, an `entryKind` double-optional
that made a "file exists" test true for absent files, and a converter that had
**never** fetched tokenizer files -- every snapshot it ever produced would have
been rejected at repack, hidden because the 4-bit one was hand-repaired.

The lesson is not "be more careful". These paths had one caller and one
hand-held run; every assumption in them went unchallenged until a second
consumer arrived. The same shape recurred four more times during the promotion
work below.

### The 16-bit promotion, and why

8-bit exists for a different user than 4-bit does: someone with a correctness-
sensitive, time-insensitive job -- reviewing a design, fixing a subtle bug --
who will run the model overnight or on a dedicated machine and needs to trust
the output. For that user, speed is the cheap currency and quality is the dear
one. So eight tensor suffixes across seven families are carried at **bf16**
even in the 8-bit build, chosen by per-tensor error from
`tools/precision_probe.py` -- the tensors where quantisation error changes a
*decision* rather than nudging a value:

| family | params | what it decides |
|---|---|---|
| `mlp.gate` | 62.91M | which experts run |
| `ple.key_proj` | 26.21M | n-gram retrieval keys |
| `indexer.index_q_proj` / `index_k_proj` | 19.66M | which KV entries QSA attends to |
| `linear_attn.in_proj_a` / `in_proj_b` | 8.85M | GDN gating |
| `*_hyper_connection.block_inject_weight` | 3.93M | the write gate on every layer |
| `mlp.shared_expert_gate` | 0.12M | 1 row; highest measured error |
| **total** | **121.7M** | |

Every one of these is a **resident** weight. `model_weights.bin` grows by about
114 MB and the streamed expert files are byte-for-byte unchanged, so this does
not touch the decode I/O floor in 5c at all -- the cost is RAM and a little
compute, not bytes.

Promotion is decided in `prepare_qwen38.py:PROMOTE_TO_BF16_AT_8BIT`, checked
**before** the slot rules, because the runtime reads a promoted tensor's width
from its own dtype rather than from the slot it nominally belongs to.

### What promotion cost in defects

Four separate consumers had to be taught the same lesson, each found only after
the previous fix: `encodePrimaryGEMV` (8-bit builds skip the fused GDN path
entirely), `encodeAffineProjection`'s batched MPP/QMM, the `prefillGateProjection`
closure, and the PLE batched projection closure. Each one read scale and bias
pointers out of a struct that a promoted tensor does not populate.

Three of the four surfaced as NaN at `L0_attn_out` and were quick. **The fourth
was not**: it produced fluent output on most prompts and truncated on some.
"What is a mutex?" and a haiku both answered correctly while "Explain what a
mutex is and when you would use one." ended the turn after one token -- a
corrupted PLE injection does not always overwhelm a strong prior. Probe count
did not find it; **prompt diversity** did. Sequential prefill was correct
throughout, which localised it to the batched path both times.

### Verification standing behind the golden

- install audit: 497 8-bit entries, 582 bf16, 0 problems
- full-stack parity against the numpy reference, all 48 layers, **stack-out
  cosine 0.99999**
- 10-prompt sweep on the batched path, all coherent (arithmetic, code,
  translation, factual recall)
- `qwen38-8` golden captured and re-checked identical; `qwen38-4` golden still
  reproduces, so the shared-kernel changes did not regress 4-bit

**Not measured:** the decode throughput cost of the promotion, and the
end-to-end quality gain. The first is predicted small (compute-only, no extra
bytes) but the machine has been contended for days and this project has a
standing rule against timings taken under contention. The second was argued
from per-tensor error, not benchmarked -- there is no coding-quality harness
here yet, and this page's own rule is to label that rather than imply a number.

---

## 4c. Decode throughput has a hard ceiling

`docs/qwen38-decode-20tps-concept.md`. Decode reads 480 expert records of
2.77 MB per token -- 1.33 GB if every read missed. The cache measured
saturating at **78% around 128 slots**, and effective read bandwidth measured
**3.6 GB/s**, so 292 MB / 3.6 GB/s = **81 ms of I/O alone: a 12.3 tok/s
ceiling** for perfect engineering at the shipped geometry.

Overlap, prefetch depth, dispatch fusion and kernel work hide latency. **None
reduces bytes, and the floor is bytes over bandwidth.** Engineering is worth
6.82 -> ~12 tok/s (+75%); 20 tok/s needs an 86.5% hit rate at that bandwidth,
or 7.2 GB/s at that hit rate, and only three things cross it: more resident
memory, faster storage, or reading fewer experts -- the last of which changes
the model's output.

**Provisional.** The decode split for this model has never been measured;
everything but the cache curve and the 3.6 GB/s is derived. The concept states
what would falsify it, and this project has twice designed against estimates
wrong by more than an order of magnitude.

---

## 4d. The goldens only ever drove the CLI

Found 2026-09-02 while checking whether the 4-bit MTP head pairs with the
promoted 8-bit target. The pairing failed with

    tensor ...layers.0.mlp.gate.weight size 2621440 does not match expected 1310720

which is exactly the promoted bf16 router -- 512 x 2560 at 2 bytes against the
8-bit slot's 1. It looked like a fifth unpatched consumer of a promoted tensor.

**It was a stale binary.** `TinyTitanServer` was 15 hours older than the last
promotion fix: the whole four-bug loop in 5b had rebuilt `TinyTitanCLI` and nothing
else. On a rebuild the server loads the promoted model, and the 4-bit sidecar
attaches to it and speculates correctly (`mtp=on:384MiB`,
`emitted_per_pass=2.000`). Mixed-width pairing is supported by design --
`sharingTargetWeights` checks family, hidden size, vocab and lineage, never
width.

The reason it went unnoticed is structural, not careless. `golden-baseline.sh`
ran `TinyTitanCLI` exclusively, and its contention guard *refuses to run while a
server is up*, so no gate in the repository had ever executed a line of the
server path. It could drift arbitrarily far behind and every check would still
be green.

`tools/golden-baseline.sh --server` now closes it, and deliberately **stores
nothing**. A recorded server baseline would need re-capturing after every
intentional numerics change and could go stale exactly as the binary did.
Instead it renders one message list through both front ends at the same
settings and requires the text to match, so:

| mode | catches |
|---|---|
| the stored file | the runtime changed, against its own past output |
| `--server` | the two front ends diverged, on one build |

Both legs go through `--messages-file`: the server has no raw completions route
and always applies the chat template, so comparing it against raw `--prompt`
output would have compared two different prompts. Verified on `qwen38-8` --
agrees, 439 bytes. The comparator was checked separately to actually fail on
differing text, because a gate that can only print "ok" is worse than none.

**The generalisation, third instance now:** verification that drives one caller
proves one caller. It was true of the family kernels in 5b, of the four
promoted-tensor call sites, and now of an entire front end.

---

## 5. Closed by measurement — do not re-propose

Three cheap-looking ways to raise 4-bit quality, each measured and each
rejected. The numbers are here so the ideas are not re-derived from first
principles a third time.

### Reference points

Quantizing real checkpoint tensors with TinyTitan's own quantiser, affine group-64:

| | 4-bit | 8-bit |
| --- | ---: | ---: |
| weight error (mean\|err\|/mean\|w\|) | 10.8-12.0% | 0.64-0.72% |
| cosine vs bf16 | 0.9936-0.9949 | 0.99990-0.99998 |

The shipped "4-bit" build is already mixed precision -- `router` and
`embedding` (which carries `lm_head`) are 8-bit, `attention`, `routedExpert`
and `sharedExpert` are 4-bit. The parts whose error does *not* average away are
already protected.

### A smarter quantisation range · REJECTED, 3.9%

Min/max per group wastes levels when one outlier stretches the range, so search
a clip factor that minimises MSE instead. Zero runtime cost, same format, same
kernels -- a change to `quantize_affine` alone.

Measured across five real tensors: **10.92% -> 10.49%, a 3.9% reduction.**
Real weights inside a 64-group are well-conditioned enough that min/max is
already near-optimal. Not worth the change.

### 8-bit QSA indexer · REJECTED, 2.4 points on marginal keys

The indexer is the only *ranking* still at 4 bits. A synthetic test on random
Gaussian input suggested a large effect -- 90.0% top-8 agreement at 4-bit
against 99.3% at 8-bit -- which is what made this look worth building.

On **real activations** it is much smaller. Driving the numpy reference through
layer 3 for 110 real tokens at budget 32 (keeping 32% of keys, a reasonable
proxy for a ~6k-token context at the production 2048 budget):

| keep-set agreement with bf16 | mean | worst position |
| --- | ---: | ---: |
| 8-bit indexer | 99.77% | 91.43% |
| 4-bit indexer (shipped) | **97.41%** | 85.71% |

**2.4 points**, and the keys that differ are by construction the marginal ones
at the selection boundary -- the lowest-scoring blocks, where swapping one for
another is close to a no-op. Real activations separate the block scores far
better than random input does, which is why the synthetic number was
misleading.

The cost side is not small either. `QSAIndexer` unconditionally constructs
`DequantInt4GEMV` with no bits parameter, where every other call site uses the
`weightBits == 4 ? int4 : affine` pattern -- so this is a kernel-selection
change, a new manifest slot to carry the width, a converter change, and a
rebuilt install. And a second install does not fit: 128 GB free against a
165 GB install, so it would need the unimplemented hardlink sharing.

**The lesson worth keeping:** measure ranking stability on real activations,
never on synthetic input. The two answers differed by 7 points and pointed to
opposite decisions.

### 8-bit attention slot · NOT REJECTED, but constrained by RAM

The one option that needs no code change: the runtime already supports the slot
at 8 bits (Ornith 8-bit runs `attention=8`), so it is a converter policy
change. It is also the largest lever, because dense is resident rather than
streamed:

| active params per token | |
| --- | ---: |
| routed experts (10 of 512, 48 layers) | 2.36 B (39%) |
| dense / attention slot | **3.68 B (61%)** |

Taking 61% of the active computation from 11% error to 0.7% costs **no SSD
bandwidth**, which is what bounds decode. It costs +2.10 GB resident.

The measured RAM is what constrains it. Qwen3.8 4-bit on the 24 GB M3, 3093-token
context: RSS 3.66 GB after load, peak RSS 15.12 GB, **phys_footprint peak
18 GB**. That is 3.2 GB of resident weights plus a 12 GiB expert-cache budget,
so the cache is essentially all of it. Adding 2.10 GB pushes peak to ~20 GB of
24 GB, and the only way to claw it back is shrinking the expert cache -- which
is what buys the throughput.

Worth revisiting on a machine with more memory, or against a measured
cache-size/quality trade. Not free on this one.

### What none of this establishes

There is still **no end-to-end quality measurement at any width** -- no pass@k,
no coding benchmark, no A/B on real tasks. Every number above is weight-space
fidelity or selection stability. They bound how much the model *could* differ;
they do not say how much the answers do.

---

## 6. Parked ideas

- **CPU co-execution** (`docs/cpu-coexecution-plan.md`). The GPU is idle over
  half of every decode token — occupancy 39.5–48.5% across six runs — and
  inter-command-buffer gaps are 18.9 ms of that, 53% of the idle. One thread
  orchestrates and seven sit idle; roughly half the memory bus is unused.
- **Per-tensor bit widths in the resident index.** The runtime binds one
  pipeline per quantization slot and rejects per-tensor overrides, so ~10 MB of
  precision-sensitive tensors cannot be promoted. Note that the headline
  motivation for this -- the QSA indexer -- is now measured and rejected
  (section 5), so anyone reviving it should have a different reason.
- **Share `ngram_table.bin` between quantizations**
  (`docs/ngram-table-sharing-plan.md`). The table is 95.4 GiB and byte-identical
  across widths; sharing it saves 95 GiB of disk and about 102 GB of download
  for a second quantization.
- **MTP expert union** — closed on both models, kept here so it is not
  reopened: width-2 verify costs ~2.8x against a 2.0x ceiling, and 71%
  acceptance does not close that.
