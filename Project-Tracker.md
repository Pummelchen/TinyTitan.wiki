<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

> **Audit IDs.** `AUD-####` rows are the 2026-11-26 repository audit, moved here from the retired `AUDIT/ledger.json`; their evidence is in the audit branch history at `2260f1d9`. Closed audit work is in git history only; this tracker lists open work.

Open work only: a concrete problem with a reproduction, or an unresolved
decision. Status vocabulary is exactly **Open | In Progress | Blocked | Done |
Won't Do**; IDs are stable and never reused. Closed rows leave the active table
and are archived on the [Tracker Archive](Tracker-Archive) page.

> **Performance work (owner instruction, 2026-11-27).** Target: the two Inkling
> installs and Ornith 35B 4-bit as fast as this M3 allows — ANE prefill and GPU
> decode timed with a stopwatch, waits removed. **Measurements are deferred**
> while another workload (FXAI) shares the machine: only builds and technical
> tests run now, and every change must land numerics-neutral (golden identity)
> and carry a paired measurement before it is called a win.
>
> **Verification host (owner decision, 2026-11-27).** Phase E — an independent
> fresh-clone Mac — is not run and is not required: **this Mac plus CI is the
> standard** (`AUD-0008` closes with this). The other host-dependent rows close
> with it: there is one machine, and the audit's evidence is measured here and
> in CI.
>
> **Supported models (owner decision, 2026-11-27).** The shipped matrix is
> **Ornith 1.5 35B-A3B 4-bit and the two Inkling 2 Mini installs** (GGUF
> UD-Q4_K_XL, Original NVFP4/MXFP8). Everything else leaves: the blocked rows
> for KAT, Laguna, Qwen3.8 including its GGUF route, Ornith 122B, dense Qwen
> 3.5, Qwen 4.0 and the Maya/QSA remainder are closed with the decision, and the
> README states the matrix.
>
> **Withdrawn scope (owner decisions, 2026-11-27).** Three retirements, and the
> rule they share: **a retired model returns only if a user asks for it on
> GitHub**, never from the plan.
>
> - **MTP drafting** is out of the shipped paths — it does not work over
>   SSD-streamed experts, so a verify pass costs more than it saves
>   (`docs/qwen38-mtp-and-overlap-verdict.md`). **Its code stays**: kept, tested
>   and unused, not unused-code scope.
> - **K2-Horizon** left the matrix (install-only, probe path, no serving graph)
>   and its code is removed — 202 files, −17,127 lines; the shared
>   `K2MoEStage`/`K2Head` stay because Laguna's probe links them.
> - **Nemotron 3.5 Bolt** is retired on the same terms (CLI/bench port only, no
>   catalogue or server path); the code is removed — 19 files, −5,209 lines,
>   including the C kernels and the `--nemotron` bench/CLI routes.

## Tasks

| ID | Title | Problem | Impact | Status | Priority | Owner | Created | Updated | Links |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TT-142 | Retire the unsupported families from the shipped surface | **Slice (a) done 2026-11-27 (`25d02638`, `a060046a`, `989c1373`, `1ef7aa5d`):** the 6.x runtime is gone — `sources/Engines/Legacy6xRuntime` (279 files, 54,729 lines) and `tests/Engines/Legacy6xRuntime` (293 files, 50,353 lines), `TinyTitanLegacyEngine` and `LegacyEngineAdapter`, the GGUF/Laguna/PassCost/VerifyProbe routes, the adapter product membership, and 24 non-shipped goldens; 698 files changed, 115,507 deletions, 1,405 test declarations removed. `routingFactory`/`gpuFactory` now throw for an install no plugin claims (no fallback), doctor's fit moved to `InstallFitEstimator` on the plugin's load plan, and the catalogue/doctor tests were reworked onto supported installs. 1,422 tests pass, 19/19 lint gates. The Inkling kernel reference suite was restored against the plugin's own types (`13c840e3`), because its subject survives. **Open 2026-11-27, owner decision taken (`58e09030` era):** the matrix is Ornith 1.5 35B-A3B 4-bit and the two Inkling 2 Mini installs. Everything else is unsupported but still present in code and tooling, which is drift. Measured scope: `sources/Engines/Legacy6xRuntime` (304 files / 60,358 lines, 1,397 tests) and `TinyTitanLegacyEngine` (9 / 1,099) exist only for families no longer supported; the dense family (`DenseGPU` 276 / 55,355, the six `Qwen35Dense*` ~21k) is shipped code with no supported model; plus the installer/launcher menu keys, catalogue entries, golden targets, CLI and bench routes, and the README rows that are already marked as records. Next: split into slices — (a) the 6.x runtime + `LegacyEngineAdapter` + its routes/tests, verified by full suite and the two goldens; (b) the dense family, which is a **library-surface decision** because `TinyTitanCPUEngine` is a public product (`docs/plan-embedded-library.md`): keep the facade or retract it, then delete the engine behind it; (c) installer/launcher/golden/doc pruning. Do not delete the three supported plugins or anything they import.| A tree that advertises families it does not support is the defect the audit keeps finding. | Open | P2 | here | 2026-11-27 | 2026-11-27 | [README](../README.md), [plan](../docs/plan-embedded-library.md) |
| AUD-0007 | Complete L0–L7, facade and unused-code audit, remediation and convergence | **AUD-0007 fixes 2026-11-27 (goal session, continued):** 0088 (a failed chunked prefill resets only its slot — two-slot toy test, RED drops slot 0 to 0), 0091 (one-token decode-attention reference test, max |error| 2.6e-08) and 0101 (sampler width clamped to the tokenizer vocabulary, RED fails the narrower case) are closed with tests. 0090/0092/0093/0094/0095/0096/0097/0098/0099 closed earlier in the same session; 0100 is half done; 0089 is deferred with its reason recorded. **AUD-0007 fixes 2026-11-27 (goal session):** nine findings closed with tests that fail on the old code — 0090 (ring counters under the lock, all copies), 0092 (quantized-KV head geometry refused), 0093 (QSA needs both budget and ratio), 0094 (router top-k > experts refused), 0095 (PLE ranges validated in the signed domain; the old code trapped), 0096 (two dead kernels deleted), 0097 (stale fused-read claim corrected), 0098 (control markers refused in content, tool arguments and message names), 0099 (a list with no user turn is a 400, not a 500). 0100 is half done (tool body appended in place). Full suite on the merged tree: **2,823 tests / 482 suites, 0 failures**; func-length caught a 120-line breach in the validator and it was split (`5dab2cf1`). **AUD-0087 closed 2026-11-27 (`d2d6530b`):** the scope-keyed consolidation state is bounded at 128 scopes (LRU, evicting cancels the timer and drops the pending context/rollover/chain); the `refusedDirectories` half was **not** a defect — the refusal predicate admits exactly three paths, pinned by a test. RED: removing the eviction fails at 130 != 128 for the three maps. **AUD-0007 review pass 2 (2026-11-27, three read-only reviews at `0f8d599f`):** Metal kernels not previously reached (logit/rope/utility/fused/tensorops/qsa/depth_decode/drafthead/short_conv), the engine runtime bodies in all three copies, and the tokenizer + prompt path — line-by-line. `logit.metal`, `rope.metal`, `utility.metal`, `fused.metal`, `qsa.metal`, `DraftHeadOps.metal` and the depth-decode dispatch widths verified clean, as were the prefetch budget, host-KV arithmetic, the KV write layouts and the prompt/cache token accounting. Fourteen findings recorded (AUD-0088…0101): two S1 (channeled prefill resets all slots on one slot's failure; decode-attention threadgroup overflow above head_dim 128), one S1 owner decision (template injection via unescaped content/tool results), and the rest S2/S3. Each carries the exact location, the concrete break and the test that should pin it; three are marked open investigation rather than asserted. **AUD-0007 batch 2026-11-27 (merged tree, all four worktrees integrated):** install `audit(0075)` unattested entries printed, `audit(0076)` compress swaps on success, `audit(0077)` atomic qwen38 marker; native `audit(0081)` rANS cap exported, `audit(0083)` 16-byte planner alignment + per-dtype index validation (both installed models swept: 740 and 646 entries, clean), `audit(0084)` checked manifest conversions in every copy, `audit(0085)` the `sgemm` leading-dimension contract documented; server `audit(0067)`/`audit(0069)` earlier. Two recorded findings did not survive verification and are closed with tests instead of fixes: AUD-0070 (the route already returns a model object) and AUD-0065/0072-0074 were real. K2 left the tree under TT-086/TT-053 (`222eb6f3`…`4e21df83`, 202 files, −17,127 lines) and MTP is withdrawn with its code kept. Verification on the merged tree: full suite **2,808 tests / 480 suites**, clean-worktree lint **19/19**, both goldens and `--server` agreement, API **10/10 on both routes**, converter 175, launcher 379. Still open from this pass: AUD-0087 (three more unbounded maps in the memory actor) and the four open investigations recorded on this row. **Server trio merged 2026-11-27:** `audit(0067)` bounds the per-conversation state (128, LRU, companions dropped; RED 8+2 issues) and `audit(0069)` admits `count_tokens` through the coordinator (peak ≤ width, 429 beyond `width + queueLimit`; RED fails four assertions). **AUD-0070 did not reproduce**: the route already writes `OpenAIModelList.Model` (`object: "model"`, `id`, `owned_by`), verified over HTTP at the parent commit; it is closed with a regression test instead of a fix, and `created` stays omitted by the recorded S30 decision. The sibling unbounded maps found on the way are AUD-0087. **AUD-0007 continued 2026-11-27 (evening):** server-side fixes `audit(0066)` request accounting (three EmbeddedChannel tests, each failing before), `audit(0068)` CPU residency flags refused, `audit(0071)` refused HEAD carries no body — rows removed. Open from this pass: AUD-0067 (per-conversation memory never evicted), AUD-0069 (`count_tokens` bypasses admission), AUD-0070 (`GET /v1/models/{id}` shape), AUD-0075 (unexpected entries not shown), AUD-0076 (`--compress-experts --overwrite` deletes first), AUD-0077 (qwen38 marker write), AUD-0081/0083/0084/0085 (native). **AUD-0007 pass 2026-11-27 (`5407ad32`):** the coverage matrix is `docs/audit-coverage-matrix.md` — one row per module, one column per level, `–` for unreviewed. Three read-only reviews at `92abaf92`: all 41 server files line-by-line (trust boundary, bounds, response store, coordinator/router verified clean), the installer/format/converter (path handling, resume ordering, fingerprints, credentials verified clean), and every C file plus the Metal kernels with their Swift wrappers. Findings: AUD-0065…0086; **fixed**: 0065 (tokenizer cache path), 0072 (receipt bound to the physical path), 0073/0074 (verifier traps / certified what the loader refuses), 0078/0079/0080 (C width and divisor guards), 0082 (attention dispatch width), 0086 (two unreachable public declarations); open rows keep their break and their test. Clean verified: loopback policy, body/header bounds, response store, coordinator, router, `openat`/`O_NOFOLLOW`, resume fingerprints, HF token handling, C reader bounds, RANS bounds, GDN bounds, `-Wconversion` build. **S0** `AUDIT/ledger.md:1`. Discovery only. Tier A source lines and scanners have not been exhaustively evaluated; no substantive remediation performed. **State:** Discovery only. Tier A source lines and scanners have not been exhaustively evaluated; no substantive remediation performed.| audit gate | Open | P1 | here | 2026-11-26 | 2026-11-27 | [evidence](https://github.com/Pummelchen/TinyTitan/blob/2260f1d9/AUDIT/evidence/0007.md) |
| AUD-0089 | A thrown decode abandons a committed routed command buffer while its expert slots are unpinned | **Deferred with reason 2026-11-27:** the fix is a do/catch around the decode loop body that waits the committed routed command before rethrowing, but `decodeLayerLoop` re-indents ~230 lines and there is no fault-injection seam to test the failure path — rushing it would be an untested change to the hottest path. Next: add the seam (env-gated throw after layer 0's routed commit on the toy install), then the drain. **S3** `sources/Engines/*/Runtime/Inference/RealForwardRunner+DecodeLayers.swift:24` holds the pending routed command as a local; every throw before the drain at `:265-269` drops it, `ExpertCacheLease.deinit` unpins the slots, and the next plan may evict/overwrite them while the committed buffer still reads them (the file states the opposite rule for phase-1 buffers at `DecodeMoE.swift:105-117`). Queue FIFO masks the read for later consumers; the invariant and the CPU/GPU race remain. Sibling: `PrefillMoE.swift:277-298` drops committed tile buffers on a failed wait. Fix: `defer`/`catch` that waits every committed buffer before rethrowing. Test: needs a fault-injection seam.| Open | P3 | here | 2026-11-27 | 2026-11-27 | [AUD-0007](Project-Tracker) |
| AUD-0100 | Both assistant parsers are quadratic in the answer length | **Text stream fixed 2026-11-27 (`8fe7a55a`):** `InklingQ4TextStream` re-decoded the whole answer per token (O(n^2)); it now decodes each token once through `GFDetokenizer`, pinned by two model-free tests that the streamed deltas join to the one-shot decode. **Open:** `InklingAssistantParser.delta()` still re-decodes the segment per token, and it takes an opaque `decode` closure — the fix is an incremental-decoder seam plus the tool path keeping its ids, in Core with the parser's three call-site copies. **Benchmarks deferred:** the owner reports another workload on this machine, so no paired measurement or micro-benchmark runs until it is quiet. **Half fixed 2026-11-27 (`0a080ad8`):** the tool body is appended in place, so a 64K-token body no longer copies the whole buffer per token (copy-on-write); the 256 KiB cap is still enforced. **Open half:** `InklingAssistantParser` re-decodes the whole segment per token (O(n^2) with `max_tokens` client-chosen up to the context), which needs an incremental decoder seam rather than a one-line change, in all three copies. **S3** `InklingAssistantParser.swift:133-163` copies the token list and re-decodes the whole prefix per token (O(n^2) decodes; a client-chosen `max_tokens` makes it unbounded work); `StructuredAssistantDecoder.swift:286-292` appends to a copied tool-body buffer once per token (copy-on-write of the whole buffer; at the 256 KiB cap that is gigabytes of memcpy per call). Fix: append in place and decode only the new token plus the UTF-8 holdback (reuse `GFDetokenizer`); make the tool body non-optional behind an open flag. Test: count decodes per token (Inkling takes an injected `decode`) and a timed 60K-token body feed.| Open | P3 | here | 2026-11-27 | 2026-11-27 | [AUD-0007](Project-Tracker) |



Last verified: 2026-11-26 by `grep -cE '^\| (TT|AUD)-' Project-Tracker.md` = 4 (3 TT + 1 AUD; Open 4, In Progress 0, Blocked 0). Closed audit rows and the previous 60 Done/Won't Do are in the [Tracker Archive](Tracker-Archive).

## What can move, and what waits (2026-11-26)

- **Can start now, code only:** TT-134 groups (e) and (f) -- the 6.x MoE runtime into its own engine target, and the host's
  last model knowledge and 6.x benches. Verified by build, lint, the full suite and the goldens of the installs on disk.
- **Waits on an owner decision:** TT-086 (keep or drop K2), TT-055 (Nemotron's front end), TT-085 (keep or fold into
  TT-083). Each decides whether its 6.x code is ported or deleted under TT-134.
- **Waits on an install the owner must approve:** TT-048 (KAT), TT-053 (K2), TT-054 (Laguna), TT-056/058/059/060
  (Qwen3.8 GGUF), TT-061 and TT-083 (Qwen3.8), TT-084 (Ornith 122B), TT-071 (a QSA-family install that fits RAM, plus
  3 Macs), and TT-132's remaining plugins. `models/` holds only the two Inkling 2 Mini installs (GGUF Q4, NVFP4; checked 2026-11-27) — the Ornith 1.5 35B 4-bit and six dense Qwen 3.5 installs these notes were written against are no longer on disk.
- **Waits on a publication:** TT-114 (Qwen 4.0 Flash weights).

## Engine 7 status at a glance (2026-11-26)

The figures are measured from `main` at `7b0901d7` (release `v7.4.1`).

| Area | State | Evidence |
| --- | --- | --- |
| Current release | `v7.4.1` | `v7.4` (Inkling 4/8/16-bit affine KV cache + TPP/1.1 mandatory parameter enforcement) and `v7.4.1` (issue #35 prompt-cache `ENOENT` eviction fix + chaos tests) |
| Plugin protocol (TPP/1.1) | Done | `TinyTitanPluginAPI`, `PluginRegistry`, `PluginConformance` (enforces `--kv-bits 4\|8\|16` and `--max-concurrent-sequences`), `TinyTitanCLI plugin-check`, `PluginRegistryConformanceTests`, out-of-tree `examples/plugin` (TT-130, TT-131, TT-133) |
| Plugins compiled in | 6 | Template (golden base), Inkling 2 Q4, Inkling 2 NVFP4, Ornith 1.5 35B 4-bit, dense Qwen 3.5 (six widths), 6.x adapter |
| Installs on disk served by their own plugin | 9 of 9 `.ssdai` | Inkling 2 Mini (`inkling2mini`) and Inkling 2 Mini UD-Q4_K_XL (Unsloth) (`inkling-q4-k-xl-unsloth`), Ornith 4-bit, dense 2B/4B/9B at 4 and 8 bits (all 9 discovered by `TinyTitanServer --catalog` and registered in `registry/registry.json`) |
| api-feature-check | 10/10 | Inkling Q4, Inkling NVFP4, Ornith 4-bit, dense 4B GPU and CPU (`--cpu`); streaming cadence enforced |
| Golden baselines | identical | `ornith-4`, 6 dense GPU baselines, 6 dense CPU baselines, `--server qwen35-4b-4`/`-8`, and `inkling2-gguf-q4`/`inkling2-nvfp4` (byte-identical on default 8-bit affine KV) |
| Inkling KV cache & concurrency | Done | `--kv-bits 4\|8\|16` affine Metal kernels (default 8-bit; up to 2.23–2.94× faster at 256K) and `--max-concurrent-sequences` per-slot KV/conv state |
| 6.x runtime still in the tree | 23 external importers; 60,289 lines in 304 files | down from 78 (`TinyTitanBench` 9, `TinyTitanLegacyEngine` 8, `TinyTitanCLI` 4, `TinyTitanServerCore` 2); TT-134 lists what unblocks each |
| Lint gates | 20/20 passing | `tools/lint.sh` (0 files > 500 lines, 0 `TODO`/`FIXME`/`HACK` in `sources/`) |
| Out-of-tree plugin check | passing | `tools/plugin-dependency-check.sh` in CI (TT-133) |
| Active work | Open 4, In Progress 0, Blocked 0 | the table above |

## Archive

Closed items are archived on the [Tracker Archive](Tracker-Archive) page, which
is the single archive the one-tracker standard names. Nothing closed is kept here.
