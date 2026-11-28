<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

> **Audit IDs.** `AUD-####` rows are the 2026-11-26 repository audit, moved here from the retired `AUDIT/ledger.json`; their evidence is in the audit branch history at `2260f1d9`. Closed audit work is in git history only; this tracker lists open work.

Open work only: a concrete problem with a reproduction, or an unresolved
decision. Status vocabulary is exactly **Open | Blocked | Parked** per
[`docs/task-table-standard.md`](https://github.com/Pummelchen/TinyTitan/blob/main/docs/task-table-standard.md)
in the repository; IDs are stable and never reused. Closed rows leave the
active table and are archived on the [Tracker Archive](Tracker-Archive) page.

> **Performance work (owner instruction, 2026-11-27; measurement runs directed
> by the owner, 2026-11-28).** Target: the two Inkling installs and Ornith
> 35B 4-bit as fast as this M3 allows — ANE prefill and GPU decode timed with
> a stopwatch, waits removed. Every change must land numerics-neutral (golden
> identity) and carry a paired measurement before it is called a win.
>
> **Verification host (owner decision, 2026-11-27).** Phase E — an independent
> fresh-clone Mac — is not run and is not required: **this Mac plus CI is the
> standard** (`AUD-0008` closes with this). The other host-dependent rows close
> with it: there is one machine, and the audit's evidence is measured here and
> in CI.
>
> **ANE exporter (owner decision, 2026-11-28).** `tools/export_ane_prefill.py` and step 8 of
> `docs/adding-a-model.md` stay, as the onboarding gate for a model whose ANE arm is
> measured to pay. No shipped install carries a sidecar today — both Inklings measured
> slower on the ANE and Ornith fails the quality gate (`TT-099`) — and the runbook says
> so. `AUD-0117` fixed the exporter's negative-history argument path.
>
> **Audit closed (2026-11-28).** `AUD-0007` closes: every area the coverage
> matrix names is read, and its findings are closed with tests that fail on the old
> code — the last was `AUD-0119` (`LogitMask.apply` floored only to `vocab`, leaving
> padded rows sampleable). The matrix (`docs/audit-coverage-matrix.md`) is the record;
> closed rows live in git history.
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

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TT-145 | Ornith: the all-hit fast path — the one remaining decode lever (campaign authorized) | Investigation | Ornith decode | L | In Progress | here | Step 2 was implemented end to end and **rejected** on the quality gate (2026-11-28, commit `3afb0eba`; full record in `docs/perf-baseline-2026-11-28.md`): the byid-early schedule — address table, pre-readback phase 1, one-step-stale planning, fail-closed guard that refused two real disagreements — diverged deterministically from decode step 2, and the bisection proved every act value shipped-equivalent (byid = full = subset, pinned by the probe test) with the discriminator being the hit pass's presence itself. **Owner decision 2026-11-28: run the redesign campaign.** Authorized: make the load/first-stage publication machinery numerics-transparent, then re-attempt the byid-early schedule under its own quality gate and golden re-baseline. Explicitly a deliberate-numerics change; the campaign's acceptance bar is its own gate + golden re-baseline + paired benchmark, and a failure closes the row Won't Do with that record. |
| TT-146 | Inkling 2 Mini: full exhaustion — stall map + ANE wiring (authorized) | Investigation | Inkling decode | M | In Progress | here |
| TT-147 | Both Inkling 2 Mini engines are nondeterministic on greedy decode | **Open 2026-11-28.** Three identical `TinyTitanCLI --model models/inkling-2-mini_GGUF-Q4 --prompt "The capital of France is" --max-new 8` runs produce three different greedy continuations ("Paris. Paris is the most famous city" / "Paris. It is the largest city in" / "Paris.\n\nMeaning: This sentence"); the NVFP4 twin differs too ("Paris. Paris is the capital city of" vs "Paris.\nParis ist die Hauptstadt"). Pre-existing: reproduced on unmodified HEAD before the trace commit (`6ff52d4f`), and the instrumented trace-off path adds only a branch. Exonerated so far: the golden gate passes (`tools/golden-baseline.sh --check inkling2-gguf-q4` — the golden prompts land on stable argmaxes, so the contract is weaker than believed, not broken); event routing is exonerated by a discriminator run (3 runs with `eventRouting=false` — temporarily patched, reverted — still differ); the decode GEMV kernels accumulate in per-thread fp32 with `simd_sum`, no atomics. Prime suspects: the expert-cache load path racing the GPU reads (slot bytes depend on whether a load completed), slot-assignment timing, or a missing-dependency wait in the visit schedule. Impact: the same prompt gives different answers (a quality defect); every output-identity gate on Inkling — llama.cpp parity, the TT-146b ANE identical-greedy bar, paired-benchmark identity checks — is unreliable near ties until fixed or bounded. Next: systematic root-cause (bisect with the new per-visit trace + dump per-visit logits across runs), fix or bound, and re-derive the identity gates. | A shipped engine's greedy output depends on the machine's timing; the project's byte-identity contract cannot be verified on the Inklings until this is fixed or explicitly bounded. | In Progress | P1 | here | 2026-11-28 | 2026-11-28 | [trace commit](https://github.com/Pummelchen/TinyTitan/commit/6ff52d4f) |
 The measured map is complete: the NVFP4 8-bit-KV premise is refuted on clean runs, the 96-slot default is confirmed optimal at the default context, and NVFP4's deficit against Q4 is attributed to its BF16 resident weights (TT-135). **Owner decision 2026-11-28: full exhaustion authorized.** Revive the Ornith-style per-layer decode stall map for the Inkling graph AND run the ANE wiring project to its gates (batched Inkling prefill -> weight-format probe -> llama.cpp greedy parity -> paired prefill benchmark) per the 2026-11-22 GO probe record. |

Last verified: 2026-11-28 by `grep -cE '^\| TT-' Project-Tracker.md` = 2 (Open 1, Parked 1, Blocked 0). Closed audit rows and the previous closed rows are in the [Tracker Archive](Tracker-Archive).

## What can move, and what waits (2026-11-26 record — all decided)

The 2026-11-26 advisory below is kept as the record of what the 2026-11-27
owner decisions closed. Every wait it named is decided: the supported matrix is
**Ornith 1.5 35B-A3B 4-bit and the two Inkling 2 Mini installs** (KAT, Laguna,
Qwen3.8 including its GGUF route, Ornith 122B, dense Qwen 3.5, Qwen 4.0 and the
Maya/QSA remainder all left), the K2/Nemotron front-end questions closed with
their retirements, and any new model now requires a fully working pull request
using the LLM plugin specification. `models/` holds the three shipped
installs (Ornith 4-bit, Inkling GGUF Q4, Inkling NVFP4; checked 2026-11-28).

## Engine status at a glance (2026-11-28)

The figures are measured from `main` after the 2026-11-28 audit/perf merge
(`5c083ecf`), on top of release `v7.4.1`.

| Area | State | Evidence |
| --- | --- | --- |
| Current release | `v7.4.1` — **v7.5 will be the long-term support (LTS) release** | `v7.4` (Inkling 4/8/16-bit affine KV cache + TPP/1.1 mandatory parameter enforcement) and `v7.4.1` (issue #35 prompt-cache `ENOENT` eviction fix + chaos tests) |
| Plugin protocol (TPP/1.1) | Done | `TinyTitanPluginAPI`, `PluginRegistry`, `PluginConformance` (enforces `--kv-bits 4\|8\|16` and `--max-concurrent-sequences`), `TinyTitanCLI plugin-check`, `PluginRegistryConformanceTests`, out-of-tree `examples/plugin` (TT-130, TT-131, TT-133) |
| Plugins compiled in | 4 | Template (golden base), Inkling 2 Q4, Inkling 2 NVFP4, Ornith 1.5 35B 4-bit — no 6.x adapter, no dense plugins (TT-142) |
| Installs on disk served by their own plugin | 3 of 3 `.ssdai` | Ornith 4-bit (`ornith`), Inkling 2 Mini UD-Q4_K_XL (Unsloth) (`inkling-q4-k-xl-unsloth`), Inkling 2 Mini Original (`inkling2mini`) — all three registered in `registry/registry.json`; an install no plugin claims is refused by name |
| api-feature-check | 10/10 | Ornith 4-bit, Inkling Q4, Inkling NVFP4 (GPU routes; streaming cadence enforced) |
| Golden baselines | identical | `ornith-4`, `inkling2-gguf-q4`, `inkling2-nvfp4` re-verified byte-identical on 2026-11-28 after the merge |
| Inkling KV cache & concurrency | Done | `--kv-bits 4\|8\|16` affine Metal kernels (default 8-bit; up to 2.23–2.94× faster at 256K) and `--max-concurrent-sequences` per-slot KV/conv state |
| 6.x runtime | left the serving paths (TT-142, 2026-11-28) | `sources/TinyTitan` retains only an empty `Infrastructure/` shell; zero external `import TinyTitan` files remain |
| Lint gates | 20/20 passing | `tools/lint.sh` (0 files > 500 lines, 0 `TODO`/`FIXME`/`HACK` in `sources/`) — re-run 2026-11-28 |
| Out-of-tree plugin check | passing | `tools/plugin-dependency-check.sh` in CI (TT-133) |
| Active work | Open 1, Parked 1, Blocked 0 | the table above — TT-145 (structural gaps under the shipped default; the all-hit fast path), TT-146 (owner decision) |

## Archive

Closed items are archived on the [Tracker Archive](Tracker-Archive) page, which
is the single archive the one-tracker standard names. Nothing closed is kept here.