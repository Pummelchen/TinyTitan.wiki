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
| TT-148 | Add vision support to every shipped model that supports it | Improvement | Multimodal | L | Open | here | Identify which of Ornith 4-bit, Inkling Q4, Inkling NVFP4 and Qwen 4 35B-A3B have a vision encoder, then add image/video input and tests for each capable model. Qwen 4's 27-layer ViT is currently excluded by the converter and the server is text-only. |
| TT-149 | Add Qwen 4 35B-A3B as a TPP/1 plugin — routed experts 4-bit, rest 8-bit, n-gram table fp16 (owner goal, 2026-12-04) | Feature | Engines | L | Open | here | Code landed on `main`: converter/repack, `Qwen4_35B` plugin, installer/launcher/opencode wiring, card reasoning levels (low/high/xhigh, default high), mode-dependent sampling, `reasoning_content`/preserve-thinking, native 1M ceiling and KV+indexer RAM accounting. Install converting; next: golden, api-feature-check 10/10, paired 12G/256K performance, ANE measurement, registry qualification. |

Last verified: 2026-12-04 by `grep -cE '^\| TT-' Project-Tracker.md` = 2 (Open 2, Blocked 0, Parked 0). Closed audit rows and the previous closed rows are in the [Tracker Archive](Tracker-Archive).

## What can move, and what waits (2026-11-26 record — all decided)

The 2026-11-26 advisory below is kept as the record of what the 2026-11-27
owner decisions closed. **Superseded 2026-12-04:** the owner added Qwen 4
35B-A3B as TT-149, so the matrix now has a fourth route in qualification.
Every other wait it named is decided: the supported matrix is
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
| Current release | `v7.5` (LTS) | Three shipped plugins plus the Qwen 4 route in qualification (TT-149) |
| Plugin protocol (TPP/1.1) | Done | `TinyTitanPluginAPI`, `PluginRegistry`, `PluginConformance` (enforces `--kv-bits 4\|8\|16` and `--max-concurrent-sequences`), `TinyTitanCLI plugin-check`, `PluginRegistryConformanceTests`, out-of-tree `examples/plugin` (TT-130, TT-131, TT-133) |
| Plugins compiled in | 6 | Template (golden base), Qwen 4 35B-A3B (in qualification), Inkling 2 Q4, Inkling 2 NVFP4, Ornith 1.5 35B 4-bit, reference-only Qwen 3.8 — no 6.x adapter, no dense plugins (TT-142, TT-149) |
| Installs on disk served by their own plugin | 3 of 4 `.ssdai` | Ornith 4-bit, Inkling Q4, Inkling NVFP4 are installed and registered; Qwen 4's install is converting (TT-149) |
| api-feature-check | 10/10 | Ornith 4-bit, Inkling Q4, Inkling NVFP4 (GPU routes; streaming cadence enforced); Qwen 4 pending its install |
| Golden baselines | identical | `ornith-4`, `inkling2-gguf-q4`, `inkling2-nvfp4` re-verified 2026-11-28; `qwen4` target wired, baseline pending the install |
| Inkling KV cache & concurrency | Done | `--kv-bits 4\|8\|16` affine Metal kernels (default 8-bit; up to 2.23–2.94× faster at 256K) and `--max-concurrent-sequences` per-slot KV/conv state |
| 6.x runtime | gone (TT-142) | zero external `import TinyTitan` files and no `sources/TinyTitan` target remain |
| Lint gates | 19/19 passing | `tools/lint.sh` re-run 2026-12-04 |
| Out-of-tree plugin check | passing | `tools/plugin-dependency-check.sh` in CI (TT-133) |
| Active work | Open 2, Blocked 0, Parked 0 | TT-148 (vision/video) and TT-149 (Qwen 4 qualification) |

## Archive

Closed items are archived on the [Tracker Archive](Tracker-Archive) page, which
is the single archive the one-tracker standard names. Nothing closed is kept here.
