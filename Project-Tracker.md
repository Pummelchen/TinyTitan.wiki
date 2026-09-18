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

**The DeepSeek Harness plugins are tracked in their own section** —
[Plugins](#plugins), first below — because they follow the harness's pinned
version rather than the engine's release, and none of them ships in a TinyTitan
install.

**Current handover:** `docs/handover-tinytitan.md` in the checkout — the only one,
after the three earlier handovers were deleted on 2026-09-14 so nothing competes
with it. It starts with the prompt for the next session, and carries the rules a
gate or a harness has to follow — installed-models-only verification, when a
baseline can be captured, and the launcher mandate for the benchmark scripts.

---

## Plugins

The DeepSeek Harness bundles in `plugins/` are **clients and sidecars around the
loopback server, not the engine**, so they are tracked here rather than in the
numbered sections below: they follow the harness's pinned version instead of the
engine's release, and they are not part of what a TinyTitan install ships. One
subsection per plugin.

### `plugins/dsh-lan-manager` — TinyTitan DSH LAN Manager (`ttlanmanager`)

**2026-09-18 — the first commit (`0ddce77`) is pushed; everything below it is
uncommitted in the working tree.** The plugin mounts a LAN-scoped management API
on a running harness's web server; `ttlanmanager` (`sources/TinyTitanFleet/`) is
the CLI that drives a group of them. The plugins *find* each other; the CLI is
the only thing that prompts or mutates, and it talks to the member that owns the
thing it is acting on — **a plugin never relays a prompt**. User-facing page:
[LAN Manager](LAN-Manager).

**Working, and measured:**

- Discovery finds tailnet peers on any OS and any continent (the first cut
  filtered on `OS === "macOS"`, which hid every Linux box in every datacenter),
  plus Bonjour browse, configured seeds and an opt-in `/24` sweep, on a jittered
  60 s timer. One cycle over **513 candidates**: 2.5 s to find, 8.1 s to probe,
  and a **worst event-loop delay of 26 ms** — discovery does not block the
  harness it runs inside.
- A member's answer is cached **including a failure**. Twelve stale `.local`
  names cost **30 s per cycle** uncached and **0 s** on the second cycle cached,
  which is the difference between a Bonjour-heavy LAN working and not.
- Endpoints: `/peers`, `/peers/:id`, `/inventory`, `POST /gossip`, `POST /prompt`,
  `/prompt-all`, `POST /workspaces`, `/sessions/:id/archive`,
  `/workspaces/:id/delete`, `/health`.
- **82** plugin tests and **44** manager tests. The source-address fence is the
  best-covered part: every allowed range, the address just outside each one, the
  malformed literals that used to be repaired into an allowed range, and the
  spoofed forwarded header.

#### Open tasks

One heading each, so a task can be deleted when it closes rather than annotated.

#### Starting a session is not wired

The endpoint answers `501`, and the trust level (`read-only` /
`workspace-write` / `danger-full-access`) is not accepted at all. Registering an
existing folder works. `agents.create` wants a `sessionId` plus `meta.setup`, and
the reference implementation is the harness's own session controller. This is the
one capability asked for by name and not built.

#### Bonjour is browse-only

`discoverBonjour` runs `dns-sd -B` and `-L`; nothing runs `dns-sd -R`, so on a LAN
with neither Tailscale nor seeded peers it looks for records that no machine
publishes. The plugin README says "Browse/advertise" — that claim is **wrong**
until the registration exists.

#### `POST /gossip` has no caller

The mesh gossips by pull only: `/inventory` returns each member's peer list and a
probing table merges it. Either wire the push or delete the endpoint.

#### Nothing exposes a session's content

So a fleet-wide "audit" delivers the question and cannot collect the answers. The
plugin can instruct a fleet; it cannot yet report what the fleet said.

#### It has not run across two instances, or against a live model

**The mount half is closed (2026-09-18).** The plugin was installed and run inside
a real harness — **0.1.6-alpha.2**, in an isolated root — and every route
answered: `/health`, `/workspaces`, `/sessions`, `/inventory`, with
`self.dshVersion` resolving to `0.1.6-alpha.2`, `messageStrategy:
dsh-llm:createUserMessage` (upstream's own factory, not the fallback), and a
discovery cycle recorded in `lastDiscovery`. That also answers the release note
telling plugin authors to re-check their loading and unloading logic: loading is
verified, unloading is still only unit-tested.

What remains: **two instances finding each other** — the mesh has never seen a
second member — and a live prompt through the whole path. `apply()` still has no
test of its own.

The gap this leaves is narrower but real: the parts that are tested are still the
parts that were chosen, and no run has yet exercised the plugin against a
*model*.

**Verified against the harness we now pin.** `tools/dsh_local.sh` moved from
`0.1.5-rc.2` to **`0.1.6-alpha.2`** on 2026-09-18 — an alpha, and npm agrees:
`latest` and `next` are still `0.1.5-rc.2`. Two consequences were checked rather
than assumed: the notice version the pin "moves with" is unchanged
(`2026-08-13.1`), and the alpha falls *below* `^0.1.6-rc.1` in semver, so
`dsh-tinytitan`'s `dsh-compaction-basic` peer range was widened to
`^0.1.5-rc.2 || ^0.1.6-alpha.1`.

**The supported range is now exactly the pin (2026-09-18).** Those ranges were
widened only to *include* the release; they also admitted everything else, and
"supports this alpha" is not the same claim as "supports whatever npm resolves". So
`dsh-compaction-basic` and `dsh-agent-presets` are exact `0.1.6-alpha.2`, and **both
plugins refuse to run** on any other harness — older, newer, a build from `main`, or
a version that cannot be read at all. `dsh-lan-manager` carries the same gate, and
its constant is asserted against the launcher's pin so the two cannot drift apart.
`plugins/*/test/support.test.js` fails if either peer range, either constant, or the
pin disagrees — and CI now runs those suites, which nothing ran before.

Neither gate throws. A refusal is one log line naming both versions followed by a
return: no route, no preset, no watcher, and no writes into the harness home. DSH
still boots, every other plugin still loads, and removing ours leaves nothing to
undo. An unreadable version is refused rather than assumed, because a plugin that
writes into `~/.dsh` has no business proceeding on a harness it cannot identify.

**And the refusal had to move to stderr (2026-09-18).** Booting a throwaway harness
in a temporary `DSH_HOME` — with both plugins installed, on an unsupported version —
found what reading had not: the harness collects a plugin's log records into its
startup diagnostic and prints them **only when the boot itself fails**, and its
startup exporter is registered at `levels: { default: 2 }`, so `ctx.logger.info`
reaches nothing at all. The first gate therefore refused *silently*: DSH was fine
and nothing was written, but the operator had no way to learn why the plugin had
stopped. Both refusals now go to stderr as well as the host logger. The throwaway
run also showed the LAN manager never activates in a `headless` profile at all — it
injects `webServer`, so it sits pending and its gate is only reachable behind a web
profile, which is where it is tested.

**Where the gate stands (2026-09-18).** Both installed copies are refreshed to it.
The global harness was reloaded and took `0.1.6-alpha.2` without a refusal — its
`settings.yaml` was rewritten at boot by the route step while the agent preset was
left untouched, which is the gate passing *and* the preset generation staying
idempotent. The private harness's copy is refreshed but idle until its next start.
The four fleet nodes run plain DSH with no TinyTitan plugin, so there the gate has
nothing to refuse.

**Deliberate, so it is not re-litigated:**

- The group key ships with a **public default**, so by default it *groups* rather
  than *protects*. That was an explicit operator decision; change `DSH_LAN_KEY`
  on a network that is not solely yours.
- A plugin never sends a prompt or mutates another instance. Only the CLI does.
- Gossiped addresses are **candidates, validated like any other** against the
  LAN/Tailscale fence before anything is dialled, and the list is capped.
- `discoverSubnet` is **off** by default: it is the only source that touches hosts
  which never opted in.
- `ttlanmanager` is **not** a release product. It is an operator tool and stays
  out of `release.sh`'s `PRODUCTS`.
- The manager's scanner was deliberately *not* built on `worker_threads`: it never
  blocks the loop, and libuv's threadpool is per process, so a worker would share
  the same four threads and buy nothing.

### `plugins/dsh-tinytitan` — the bundle behind the browser chat window

The preset and route bundle that the launcher's `--web` installs. Its open item is
publication, below.

#### Publishing — the listing attempt closed without landing

**2026-09-18 — status corrected.** The research is settled and the code half is
done; what changed is the submission itself. **PR #5094 was closed on 2026-09-15
with no comment**, and the catalogue carries no entry for this plugin
(`data/plugins/Pummelchen__TinyTitan--plugins-dsh-tinytitan.yml` → 404). It is not
on npm either (`dsh-tinytitan` → 404), which was always optional for a listing.

So the open item is a **decision, not a review**: either resubmit the entry — the
file is ready in `docs/dsh-plugin-publication.md` — or take the other route the
research already found (npm, or a git host). Ask why the first one closed before
repeating it; no reason was left.

What is settled, so it is not re-researched:

- **Where a plugin is published.** Upstream has **no registry and no catalogue**;
  `dsh plugin --profile <name> …` forwards to **pnpm in the profile directory**.
  Distribution is therefore npm, a `pnpm pack` tarball, or a git host — the last
  needing a `prepare` script and the user's `allowBuilds` permission. Discovery is
  the **community** list `awesome-dsh-plugin/awesome-dsh-plugin`, whose whole
  submission is one generated file, `data/plugins/<owner>__<repo>.yml`: the
  handover's "one-file catalogue PR" is that repository, not upstream.
- **The licence is MIT on purpose**, recorded with its reason in the plugin
  README: the package is an independent work that talks to the server over its
  HTTP API and copies nothing from the fork's lineage, so it is deliberately *not*
  aligned with the repository's Apache-2.0.
- **The code half is closed** (`2d9daa9`): the route refresh no longer needs a
  checkout — `generate.js` runs the discovered
  `TinyTitanServer --catalog --models-dir <dir>` — and `test/generate.test.js`
  pins the generated block **byte-for-byte** to `tools/dsh_route.sh --print`.
- **Readiness passed** against the list's checklist before the first attempt:
  `dsh.bundle`, the `plugins/` subpackage, the `repository` field, 34 tests, repo
  age, the `dsh-plugin` topic, and the npm name unclaimed. One trap the dry run
  found, worth keeping: `build-site.mjs` parses the generated READMEs rather than
  `data/plugins/*.yml`, so a yml-only submission builds a site missing its own
  entry until the regeneration step runs — a local row count one below
  `readEntries()` is that, not a dropped entry.

---

## 1. Planned work

**The wiki `Roadmap` page was retired on 2026-09-18.** Planned features change
faster than a page keeps up with, so planned work is recorded here instead — one
item at a time, as it becomes real. There is deliberately no separate roadmap to
re-create: the navigation's `Project` section now holds this page alone.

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

**2026-09-18 — not seen since, still undiagnosed.** The job has been green in
every CI run on `main` since (`16f8d4e`, `ce3c1d8`, `44e1ae9`, `0bcf751`,
`008510e`, `0ddce77` — five successes and one cancelled by a push). A race that
has not recurred in six commits is quieter, not fixed, so the steps above stand
unchanged; if it stays silent for a release cycle, narrow the scope rather than
delete the job.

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

- **A model that loads and generates plausible text is not evidence it was built
  correctly.** KAT's first install passed every structural check and produced
  nonsense, because the converter filed routed experts by *arrival* order instead
  of by index: the checkpoint's index sorts lexicographically, so layer 0's
  experts arrive `0, 1, 10, 100, …`, and 12 of 40 layers also split them across
  two shards. Every expert's bytes matched the checkpoint, so nothing downstream
  could see it. Two things stand in the way now — `tools/lint.sh converter`
  asserts the fused axis is index-ordered, and the converter's `--plan` prints
  whether the converted experts land under `switch_mlp` — but the general lesson
  is the one to keep: had the manifest cap been permissive, the wrong install
  would have loaded, written plausible prose, and silently ignored SSD
  streaming.

- **A package update replaces the files *under* a running harness, and can take it
  down.** Confirmed the hard way on 2026-09-18: `npm install -g
  @deepseek-ai/dsh@0.1.6-alpha.2` changed 488 packages while
  `node /opt/homebrew/bin/dsh web` was serving a live session, and that process
  (pid 15900) ended inside that window. It left **no crash report**, so it was a
  signal or a clean error exit rather than a segfault — the exact trigger is not
  known, and it should not be guessed at. What is not in doubt is the shape: a
  Node process whose `node_modules` is replaced beneath it has nowhere to load
  its next not-yet-imported module from. The session came back only because the
  harness was restarted, and DSH resumes a session from its log — so restarting
  the harness you are talking through costs the *session*, not the conversation.
  **The rule: replace the files, then restart, and do not update the harness that
  is hosting the work you are doing.** A source tree is no different —
  `pnpm install && pnpm build` under a live `dsh web` rewrites `apps/cli/lib` and
  `node_modules` exactly the same way.

- **`npm install -g` can exit 0, report "changed N packages", and still be an
  incomplete install.** npm 11 blocks lifecycle scripts unless they are
  allow-listed, and DSH needs five of them. The one that matters is silent:
  `node-pty`'s `spawn-helper` — the 0.1.6 sidebar terminal — keeps its prebuilt
  binary but **loses the executable bit**, and
  `@deepseek-ai/dsh-subprocess-local`'s postinstall is what restores it. The
  version reports correctly and the harness boots either way, so nothing looks
  wrong until someone opens a terminal. Finish it with
  `npm install -g --allow-scripts=@deepseek-ai/dsh-subprocess-local,koffi,node-pty,@google/genai,protobufjs @deepseek-ai/dsh@<version>`
  and check that `node-pty/prebuilds/darwin-arm64/spawn-helper` is `-rwxr-xr-x`.

- **A hand-set `baseURL` can 404 every model call, because the harness defaults to
  the Messages protocol.** Found on 2026-09-18: all four fleet nodes (`node1`–`node4`)
  were failing every turn with `DeepSeek Messages request failed (404)`, which the
  UI shows as `HTTP_404` with the agent preset loading fine and the system prompt and
  context injections succeeding — so it reads as a *model* problem, not a
  configuration one. Each node carried
  `llm-deepseek: { baseURL: https://api.deepseek.com/v1 }`. `dsh-llm-deepseek`
  defaults to `protocol: messages` (`lib/index.js:3004`), whose official root is
  `https://api.deepseek.com/anthropic` (`MESSAGES_BASE_URL`, line 2952);
  `https://api.deepseek.com/v1` is the **chat-completions** root, and
  `messagesApiRoot()` leaves a path already ending in `/v1` alone — so the requests
  went to `/v1/messages`, a path DeepSeek does not serve. Settled by request rather
  than by reading: `/v1/messages` → **404**, `/anthropic/v1/messages` → **200** with
  `deepseek-flash`. All four were corrected to the anthropic root (each beside a
  `settings.yaml.bak-*`) and verified end to end — `dsh headless "Reply with
  exactly: OK"` → `OK` on every one.
  **MacBook-AB was never affected, and that is the part worth keeping:** its
  DeepSeek config is *generated* — `tools/dsh_route.sh` writes an `llm-pi-ai` route
  and no `llm-deepseek` block at all, so it inherits the correct default. The nodes
  were provisioned by hand in one sitting (all four `settings.yaml` mtimes fall
  within 11 seconds of each other, 2026-09-15 16:27), which is exactly why one wrong
  value reached all four. A `baseURL` copied from generic DeepSeek/OpenAI docs is
  wrong here unless `protocol: chat-completions` is set alongside it; generated
  config does not make that mistake, and config typed once per machine does.
  One member is still unaudited: **`node5`** (`100.99.92.66`) is up with sshd
  listening but refuses the key for every username tried, so what it runs is not
  known.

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
- **A streaming path for KAT-Coder and AgentWorld.** The repacker streams some
  families directly (`TinyTitanRepack --model ornith15-8bit` fetches and packages
  in one pass), while KAT and AgentWorld are built by downloading a ~70 GB
  checkpoint and converting it (`convert_qwen35moe`). For KAT the fetch, not the
  conversion, was the whole critical path — the session that built it spent its
  time on the download handshake, not on the quantiser.
