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
| TT-144 | Ornith: the first valid scheduling-control sweep — land a winner or record the completed knob map | Improvement | Ornith decode | M | Open | here | The round-robin sweep (barrier / gpu-residency / event / immediate / per-layer × 3 rounds) is running; round 1 measured gpu-residency at 18.70 tok/s against the default's 14.05 with an identical output hash and the mode engaged (`gpu_classified_hits=77072`). When it completes: verify hash identity and counters across all rounds, run a confirmation study on any winner, flip the default only with the golden, full serial suite and lint green, and commit the pending perf-doc records (NVFP4 8-bit-KV premise refuted, Q4 96-slot default confirmed) with it. Evidence: `docs/perf-baseline-2026-11-28.md`, the handoff fix `f1465af5` that made these controls real. |
| TT-145 | Ornith: re-measure the two structural gaps under the post-sweep default and bound the all-hit fast path | Investigation | Ornith decode | L | Open | here | After TT-144 lands: re-run the layer trace (`TINYTITAN_LAYER_TRACE`) under the new default; if the per-layer router-readback wait is gone, re-measure the `moe_phase1_hit -> miss_fixup` and `shared_expert -> routed` gaps. Whatever remains is the final boundary, or the prototype target — the `..._u16load_byid` kernel (device address table) is the recorded enabler for a GPU-decided all-resident path. |
| TT-146 | Inkling 2 Mini: decide whether an Inkling-grade decode stall map is owed | Investigation | Inkling decode | M | Parked | here | The measured map is complete: the NVFP4 8-bit-KV premise is refuted on clean runs, the 96-slot default is confirmed optimal at the default context, and NVFP4's deficit against Q4 is attributed to its BF16 resident weights (TT-135). An Ornith-style per-layer stall map for the Inkling graph is new scope — revive it only if the owner wants Ornith-level exhaustion for the Inklings too. |

Last verified: 2026-11-28 by `grep -cE '^\| TT-' Project-Tracker.md` = 3 (Open 2, Parked 1, Blocked 0). Closed audit rows and the previous closed rows are in the [Tracker Archive](Tracker-Archive).

## What can move, and what waits (2026-11-26 record — all decided)

The 2026-11-26 advisory below is kept as the record of what the 2026-11-27
owner decisions closed. Every wait it named is decided: the supported matrix is
**Ornith 1.5 35B-A3B 4-bit and the two Inkling 2 Mini installs** (KAT, Laguna,
Qwen3.8 including its GGUF route, Ornith 122B, dense Qwen 3.5, Qwen 4.0 and the
Maya/QSA remainder all left), the K2/Nemotron front-end questions closed with
their retirements, and TT-114 (Qwen 4.0 Flash) remains the one publication
wait — run once it ships, no date promised. `models/` holds the three shipped
installs (Ornith 4-bit, Inkling GGUF Q4, Inkling NVFP4; checked 2026-11-28).

## Engine status at a glance (2026-11-28)

The figures are measured from `main` after the 2026-11-28 audit/perf merge
(`5c083ecf`), on top of release `v7.4.1`.

| Area | State | Evidence |
| --- | --- | --- |
| Current release | `v7.4.1` — **v7.5 will be the final release** | `v7.4` (Inkling 4/8/16-bit affine KV cache + TPP/1.1 mandatory parameter enforcement) and `v7.4.1` (issue #35 prompt-cache `ENOENT` eviction fix + chaos tests) |
| Plugin protocol (TPP/1.1) | Done | `TinyTitanPluginAPI`, `PluginRegistry`, `PluginConformance` (enforces `--kv-bits 4\|8\|16` and `--max-concurrent-sequences`), `TinyTitanCLI plugin-check`, `PluginRegistryConformanceTests`, out-of-tree `examples/plugin` (TT-130, TT-131, TT-133) |
| Plugins compiled in | 4 | Template (golden base), Inkling 2 Q4, Inkling 2 NVFP4, Ornith 1.5 35B 4-bit — no 6.x adapter, no dense plugins (TT-142) |
| Installs on disk served by their own plugin | 3 of 3 `.ssdai` | Ornith 4-bit (`ornith`), Inkling 2 Mini UD-Q4_K_XL (Unsloth) (`inkling-q4-k-xl-unsloth`), Inkling 2 Mini Original (`inkling2mini`) — all three registered in `registry/registry.json`; an install no plugin claims is refused by name |
| api-feature-check | 10/10 | Ornith 4-bit, Inkling Q4, Inkling NVFP4 (GPU routes; streaming cadence enforced) |
| Golden baselines | identical | `ornith-4`, `inkling2-gguf-q4`, `inkling2-nvfp4` re-verified byte-identical on 2026-11-28 after the merge |
| Inkling KV cache & concurrency | Done | `--kv-bits 4\|8\|16` affine Metal kernels (default 8-bit; up to 2.23–2.94× faster at 256K) and `--max-concurrent-sequences` per-slot KV/conv state |
| 6.x runtime | left the serving paths (TT-142, 2026-11-28) | `sources/TinyTitan` retains only an empty `Infrastructure/` shell; zero external `import TinyTitan` files remain |
| Lint gates | 20/20 passing | `tools/lint.sh` (0 files > 500 lines, 0 `TODO`/`FIXME`/`HACK` in `sources/`) — re-run 2026-11-28 |
| Out-of-tree plugin check | passing | `tools/plugin-dependency-check.sh` in CI (TT-133) |
| Active work | Open 2, Parked 1, Blocked 0 | the table above — TT-144 in flight (sweep), TT-145 waits on its outcome, TT-146 is an owner decision |

## Archive

Closed items are archived on the [Tracker Archive](Tracker-Archive) page, which
is the single archive the one-tracker standard names. Nothing closed is kept here.