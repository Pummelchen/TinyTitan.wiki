<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Tracker Archive

Closed tracker items, kept as the record the active [Project Tracker](Project-Tracker)
no longer carries. IDs are stable and never reused.

## TT-070 closed Won't Do (2026-11-14): re-publish the v5.18 tools archive (harvested from the removed audit ledger as AUD-139)

The 2026 pre-production audit's one blocked row, harvested here before its
ledger was deleted so the finding survives it. Symptom: `v5.18` published no
`tinytitan-5.18-tools.tar.gz` (confirmed against the release assets on
2026-10-06), so `tools/install_tinytitan.sh` — which downloads and checksums
the tools archive of the release it installs — refused the newest release for
anyone installing from that tag. The remedy the audit proposed (an owner
re-publish of the v5.18 asset) was never needed: the installer always targets
`releases/latest` (`latest_tag`, `install_tinytitan.sh` line 400), and v6.3
(2026-11-14) ships `tinytitan-6.3-tools.tar.gz`, verified against its
published `.sha256` at publish time. The v5.18 asset stays missing
deliberately — re-publishing a superseded release's archive rewrites release
history for no user who can still reach it. Closed Won't Do with that reason
recorded rather than silently dropped.

## TT-069 closed Done (2026-11-13): the audit records are deleted, with their gate

The retention the 2026-10-06 archive note asked for ended: with the owner's
approval, `AUDIT/` (brief, ledger.json, ledger.md, baseline, environment,
scope tiers, tool coverage), `audit_2310.md` and `docs/audit-ledger.json` are
removed. The docs gate's ledger machinery went with them —
`ledger_commit_evidence` FAILS when no ledger is tracked, so the gate could
not survive the deletion unchanged: the ledger checks are excised from
`tools/docs-facts.py` (the tag-citation and derived-count checks stay, and
CI's `fetch-depth: 0` is still needed for the tag resolution), and
`benchmark/test_docs_facts_ledger.py` with its CI step is deleted with its
subject. The first excision cut also removed five keeper functions sitting
inside the range; the gate caught it as a NameError rather than a silent pass,
and they were reinserted from HEAD. `sources/.../RepackAudit.swift` stays —
the verify-install trail is engine code, not an audit report. Gates green:
docs 133 documents / 108/113 suites, ruff 241 scripts; 87 tests across the
docs-facts, lint-scan-guard and release suites, OK. Evidence: commit
`92566b7a` in the source repository.

## TT-068 closed Done (2026-11-13): the dead-file cleanup sweep

38 tracked files removed by a reference scan, not by hand: a file went only if
nothing in CI, the lint gates, the installer, the release path, tests, sources,
plugins or live docs names it — a CI-registered suite naming its subject keeps
that subject alive, so all 55 coupled benchmark scripts and their 114 suites
stay. Gone: 12 free analysis scripts, 12 cache/MTP A/B result JSONs, 9
ANE-prefill and 10 internal-speeds measurement records (READMEs and the still-
referenced records stay), 2 dead Swift benches, `quality_rubric.md`, and the
two dead tools `compare_qwen35_precision.py` and `prepare_qwen35_2b.py`
(`prepare_qwen35.py --size 2b` handles the 2B natively). Kept on purpose:
`benchmark/golden` (release baselines) and `AUDIT/` + `audit_2310.md` (live
`docs-facts` gate inputs — the ledger gate glob-discovers every tracked
`*ledger.json`). Gates green after the sweep; the docs gate's counts adapted
on their own (140 documents, 242 python scripts, 270 ledger references
resolved). Evidence: commit `a3185a07` in the source repository.

## TT-067 closed Won't Do (2026-11-13): the Qwen3.8 RAM matrix

The planned `--ram-budget 8-18G` decode sweep for the 4/8/16 hybrid install
(`tools/ram-matrix.sh`, ~30 min) was dropped on the owner's decision — no
time for it, and the sweep would have cost the same session time again for
numbers with no decision waiting on them. Not measured: the only decode
number the install carries is the smoke run's 3.09 tok/s at `--ram-budget
12G` (64 tokens, cold). The tool stays in the tree and runs when a budget
decision actually needs it.

## TT-066 closed Done (2026-11-13): the OpenCode provider file lists every installer model

`plugins/opencode-tinytitan/opencode.json` — the checked-in source of truth
`server_launcher.sh` merges into `~/.config/opencode/` — now carries all
nineteen models `install_models.sh` supports, keyed by the ids
`ServerModelIdentity.apiModelID` derives from each installer `--model-id`
(`<modelID>` without `-4bit`/`-8bit`, plus `_<bits>-Bit`). The default is
`tinytitan/qwen3.8-flash-next-8bitrest_4-Bit`, the 4/8/16 hybrid; the stale
`qwen3.8-flash-next-mtp_4-Bit` default (the retired 4/4/16 build) is replaced.
OpenCode cannot read a custom provider's `/v1/models`, so the list is static by
design: a model whose install is missing shows in the picker and serves 404
`model_not_found` until it is installed. Verified on the machine: the merge
wrote the block into the local `opencode.jsonc` (backup made, one stale
leftover entry removed) and `opencode models` lists exactly the nineteen
tinytitan ids. Evidence: commit `aa0a8f63` in the source repository.

## TT-065 closed Done (2026-11-13): the 4/8/16 hybrid is the canonical `_4Bit` install

The two superseded Qwen3.8 installs were deleted (the gutted 4-bit install,
whose experts and n-gram table had been moved out, and the BF16Rest conversion
source — about 72 GB freed; the hardlinked n-gram table survives under the
hybrid's link), and the 4E-8R-16N hybrid was renamed to the canonical
`qwen3.8-flash-next_125B_A6B_4Bit`. The receipt was re-issued in place by
`--verify-install` (57 files, 175.8 GB, exit 0 — the receipt is path-bound, so
a rename always needs this), and the manifest's modelID is
`qwen3.8-flash-next-8bitrest`, matching a fresh installer hybrid. The install
directory keeps the canonical `_4Bit` spelling and the recipe lives in the
manifest, so the installer row, the golden target, the release gate and
`tinytitan_install_dirname` (now uniform) are back on `_4Bit`. `start.sh` and
`link_qwen38_shared.sh` were retired: their only job was the one-time move
into the hybrid folder, and a rerun of `--move` against the renamed install
would have gutted it. The golden `--check qwen38-4` passes against the renamed
install. Evidence: commit `5ff93048` in the source repository.

## TT-064 closed Done (2026-11-13): the installer ships qwen3.8 as two hardcoded recipe types

`tools/install_models.sh` now offers exactly two Qwen3.8-Flash-Next types: the
4-bit selection is the **4E-8R-16N hybrid** (routed experts 4-bit, every
resident tensor 8-bit, the n-gram table fp16), installed under a directory
named for the recipe and produced with `prepare_qwen38.py --bits 4
--rest-8bit`; the 8-bit selection is uniform 8-bit over the same fp16 table.
The `qwen38flash-mtp` row and its converter plumbing are removed, and the
no-Python fallback no longer suggests `TinyTitanRepack --model qwen38flash`
(the RockTalk streaming build is 4/4/16, a recipe the installer no longer
produces). `tinytitan_install_dirname` is the single source of the install
directory spelling for the launcher catalog, the server launcher's install
lookups and the release golden gate; `release.sh` dropped the qwen38 MTP
NON_GOLDEN entry. The qwen38-4 golden target points at the hybrid and its
baseline is re-captured from the real install (a new recipe, the sanctioned
re-capture); `--check` passes. The hybrid install itself was verified three
ways the same day: structural (786 resident tensors all exactly 8-bit
derived from their own payload bytes, 293 bf16 carried through, zero 4-bit
residents, experts and n-gram hash-identical to the originals), content
(written 8-bit bytes decode within 0.49 median / 0.88 max quantisation steps
of the bf16 source; all bf16 passthroughs byte-identical), and integrity
(`--verify-install` re-hashed 57 files / 175.8 GB, exit 0). Evidence:
commit `a8463106` in the source repository.

## TT-063 closed Done (2026-11-13): the 4E-8R-16N hybrid install is built and verified

`models/qwen3.8-flash-next_125B_A6B_4E-8R-16N` — routed experts 4-bit, every
other quantised resident tensor 8-bit, n-gram table fp16 — was built locally
from the two installs already on disk, no download: experts and n-gram table
moved from the 4-bit install, the rest requantised bf16 -> 8-bit from the
BF16Rest install (`tools/requantize_qwen38_rest.py`, decode self-check, 786
quantised tensors, 688 changed width). `--verify-install` passed and wrote the
receipt; the smoke run (64 greedy tokens, `--ram-budget 12G`) generated
coherent text at 3.09 tok/s cold, expert hit rate 63.6%. Consequences: the
4-bit install is dismantled (empty `packed_experts/`), so the qwen38-4 golden
target's final baseline is the 2026-11-13 re-capture (`5488ee02`); the RAM
matrix was later dropped (TT-067). Evidence: `docs/qwen38-flash-next-port.md` in the source repository.

## TT-062 closed Won't Do (2026-11-12): GLM-5.3-Flash is not ported

(Renumbered from the draft's TT-061, which the wide-verify task took before
this entry could be pushed.) `zai-org/GLM-5.3-Flash` (320B, 18B active) was
planned through the normal converter path with 4-bit routed experts and an
8-bit remainder, and closed before any code or download. It is a runtime port,
not a wiring job: KDA linear attention, MLA attention without positional
encoding, the DSA indexer and mHC have no kernel in the engine. The install
would be about 181 GB, and the decode projection on the 24 GB M3, calibrated
on the Qwen3.8-Flash-Next measurements, is **1.0-1.6 tok/s at uniform 4-bit
and 0.8-1.2 tok/s with the 8-bit remainder** — a calculation, not a
measurement. Each expert is about 14 MB, so a token reads 2.4-3.1 GB from an
SSD that tops out at 3.9 GB/s. Evidence, the unstarted plan and what would
reopen it: `docs/glm53-flash-port.md` in the source repository (commit
`1d5b1da`).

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
