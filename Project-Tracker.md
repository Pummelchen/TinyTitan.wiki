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
| TT-155 | Record a client that cannot attach a format as `unsupported` | Chore | Multimodal | S | Open | here | Pi's model schema allows `input` items from `["text","image"]` only, so a Pi PDF row can never pass by attachment, and `client_supports()` still grades it as a normal row. |
| TT-156 | Verify video input end to end on Qwen 4 | Investigation | Multimodal | M | Open | here | The path is frame sampling (2 fps, temporal patch size 2) through the image tower with `<|video_pad|>` tokens, and no live run has been made since the corpus was renamed; `tools/api-feature-check.py --video` drives a red clip. |
| TT-148 | Add vision support to every shipped model that supports it | Improvement | Multimodal | L | Done | here | **All 3 LLMs / 4 installs live-verified** (`2226eeb`, `86323cd`): TPP/1.2 plugin media contract (`imageInput`/`videoInput`/`pdfInput`), Qwen 4 4E-16R (11/11 + video `'Red'` + PDF `'Red'`), Ornith 1.5 35B-A3B 4-bit (11/11 + video `'Red.'` + PDF `'Red.'`), Inkling 2 Mini UD-Q4_K_XL (12/12: 10/10 + image `'red'` + PDF `'Red'`), Inkling 2 Mini NVFP4 (12/12: 10/10 + image `'The image is red.'` + PDF `'Red'`). 12G/1M remains a 15.06G floor on bf16 rest; ANE remains rejected on quality. |
| TT-151 | Fix multimodal client discovery (#37), verify the media corpus and make vision fast | Improvement | Multimodal | L | Done | here | `ee4fb98`: `GET /v1/models` reports context, modalities and capabilities per install; `--max-request-mib` replaces the 1 MiB body cap; the vision tower runs on Metal (MPS) at 135.5 s -> 24.6 s end-to-end (vision ~118 -> ~7.3 s) with max \|diff\| 9.9e-06; image/video decode is bounded and a refused container falls back to one ffmpeg transcode; media without a template placeholder is appended (Cline); 75-file corpus decoded (62/75 exact or synonym), Pi image pass; wiki Multimodal Input page. The 62/75 figure predates the CRC32 rename (`554f78b3`), when a file name could answer the question on its own. |
| TT-152 | Fresh installs advertise text-only (issue #38) | Bug | Multimodal | M | Done | here | `7f9708c`: `tools/install_models.sh` extracts each family's vision sidecar from its pinned revision (Qwen 4 333, Ornith 333, Inkling 422 tensors, all byte-identical to the qualified sidecars); `b4c8204`: the load path warns with the path and the retry command. Released in v7.6.2 (Qwen 4 and Ornith) and v7.6.3 (the Inkling repack path). |
| TT-154 | Re-validate the Ornith and Inkling installs against their golden baselines | Chore | Release | M | Parked | owner | Not installed on this machine and not fetched to satisfy a gate or a release (owner decision, 2026-12-11). Revive when a user asks for a validation on GitHub; `docs/release-notes-v7.6.4.md` reports `ornith-4`, `inkling2-gguf-q4` and `inkling2-nvfp4` as not checked. |
| TT-157 | Make the OpenCode media row measurable | Improvement | Multimodal | M | Parked | here | Measured 2026-12-11: the PDF is attached and read, but the turn is 16,002 prompt tokens (1,163 s) and the agent then calls a tool and never terminates. Revive when the harness can drive OpenCode with a tool-less agent. |

Last verified: 2026-12-11 by `grep -cE '^\| TT-' Project-Tracker.md` = 7 (Open 2, Blocked 0, Parked 2). Closed audit rows and the previous closed rows are in the [Tracker Archive](Tracker-Archive).

## What can move, and what waits (2026-11-26 record — all decided)

The 2026-11-26 advisory below is kept as the record of what the 2026-11-27
owner decisions closed. **Superseded 2026-12-04:** the owner added Qwen 4
35B-A3B as TT-149, so the matrix now has a fourth route, qualified on 2026-12-04.
Every other wait it named is decided: the supported matrix is
**Ornith 1.5 35B-A3B 4-bit and the two Inkling 2 Mini installs** (KAT, Laguna,
Qwen3.8 including its GGUF route, Ornith 122B, dense Qwen 3.5, Qwen 4.0 and the
Maya/QSA remainder all left), the K2/Nemotron front-end questions closed with
their retirements, and any new model now requires a fully working pull request
using the LLM plugin specification. `models/` holds the three shipped
installs (Ornith 4-bit, Inkling GGUF Q4, Inkling NVFP4; checked 2026-11-28).

## Engine status at a glance (2026-11-28, rows refreshed since)

The figures are measured from `main` after the 2026-11-28 audit/perf merge
(`5c083ecf`); a row refreshed since then carries its own date in its evidence
cell.

| Area | State | Evidence |
| --- | --- | --- |
| Current release | `v7.6.4` (LTS), published 2026-12-11 | Four live-verified multimodal routes: Ornith 4-bit, Qwen 4 4E-16R, Inkling Q4, Inkling NVFP4 |
| Plugin protocol (TPP/1.2) | Done | `TinyTitanPluginAPI`, `PluginRegistry`, `PluginConformance` (enforces `--kv-bits 4\|8\|16`, `--max-concurrent-sequences`, and `imageInput`/`videoInput`/`pdfInput` `media-contract`), `TinyTitanCLI plugin-check`, `PluginRegistryConformanceTests`, out-of-tree `examples/plugin` (TT-130, TT-131, TT-133, TT-148) |
| Plugins compiled in | 6 | Template (golden base), Qwen 4 35B-A3B (4E-16R qualified 2026-12-04), Inkling 2 Q4, Inkling 2 NVFP4, Ornith 1.5 35B 4-bit, reference-only Qwen 3.8 — no 6.x adapter, no dense plugins (TT-142, TT-149) |
| Installs on disk served by their own plugin | 4 of 4 `.ssdai` | Ornith 4-bit, Inkling Q4, Inkling NVFP4 and Qwen 4 35B-A3B are installed and registered |
| api-feature-check | 10/10 | Ornith 4-bit, Inkling Q4, Inkling NVFP4 and Qwen 4 (GPU routes; streaming cadence enforced) |
| Golden baselines | identical | `ornith-4`, `inkling2-gguf-q4`, `inkling2-nvfp4` re-verified 2026-11-28; `qwen4` 4E-16R captured and re-checked identical 2026-12-04 (SHA-256 `d245d782…`) |
| Inkling KV cache & concurrency | Done | `--kv-bits 4\|8\|16` affine Metal kernels (default 8-bit; up to 2.23–2.94× faster at 256K) and `--max-concurrent-sequences` per-slot KV/conv state |
| 6.x runtime | gone (TT-142) | zero external `import TinyTitan` files and no `sources/TinyTitan` target remain |
| Lint gates | 19/19 passing | `tools/lint.sh` re-run 2026-12-11 |
| Out-of-tree plugin check | passing | `tools/plugin-dependency-check.sh` in CI (TT-133) |
| Active work | Open 2, Blocked 0, Parked 2 | TT-155 and TT-156 are open; TT-154 and TT-157 wait on a user request and a tool-less agent |

## Archive

Closed items are archived on the [Tracker Archive](Tracker-Archive) page, which
is the single archive the one-tracker standard names. Nothing closed is kept here.
