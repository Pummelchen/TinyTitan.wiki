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
| AUD-0007 | Complete L0–L7, facade and unused-code audit, remediation and convergence | The pass's findings (AUD-0065–0103) are closed with tests that fail on the old code, or recorded as not reproducible; its record is `docs/audit-coverage-matrix.md`. What is still unread is that document's residual: the Metal kernel source behind the `TinyTitanBench` arms (the harness bodies, argument clamps, cadence/keep-warm and head-selection arms, routed-MoE body, and the sampling/RoPE/GDN/MoE and attention references have since been read), two skimmed tools (`export_ane_prefill` — its argument/geometry/conversion paths are read — and `render_badges`), the tokenizer and the checkpoint store's remaining files (the JSON grammar/constraint, checkpoint planner, `AnthropicBuilder`, the Anthropic request mapper, and the store's `+Maintenance`/`+Disk` have since been read end-to-end; the mapper yielded AUD-0118). `release.sh`, `ci-green.sh`, `docs-facts.py`, `compact-release-notes` and `client_config_merge` have since been read in full and fixed. The latest fixes: AUD-0102 (the Ornith converter's finish is idempotent and its index atomic) and AUD-0103 (four install readers bound metadata at the descriptor), AUD-0104 (the notes compactor's `--width`/`--max-chars`/`--require` are validated) AUD-0105 (the client config merge refuses a zero/negative `--context` and an empty `--model`), AUD-0106 (the installer's disk guard now budgets on the snapshot's index, so a killed conversion is not approved for a 2 GB restart that then fetches ~90 GB), AUD-0107 (the standalone installer refuses an install root of `/`, `$HOME` or a relative path instead of `rm -rf`-ing it) AUD-0108 (the README inside the binary archive named the withdrawn 8-bit Ornith as the repacker default) and AUD-0109 (the CI gate accepted `--allow-red` with no reason when the flag was its last argument, and ignored a fifth) AUD-0110 (the docs gate counted a never-run suite as registered, so its summary said 2/2 while naming it) AUD-0111 (the internal-speeds record defaulted to the deleted dense Qwen 3.5 4B, so the release runbook's no-argument record measured a directory that no longer exists) AUD-0112 (a negative `TINYTITAN_BENCH_HEAD_CADENCE_MS` reached `Thread.sleep`, so the cadence arm trapped or measured the wrong control) AUD-0113 (the subset MoE bench arm also ran the production phase-1 kernel and charged its bytes) AUD-0114 (an unknown `head_*` benchmark name measured affine8 under the typo's label) AUD-0115 (a padded prefill query past its windowed key range trapped instead of returning a zero row) AUD-0116 (the GDN chain bench arm kept qwen36's 32 value heads while measuring the qwen38 48-head shape) AUD-0117 (a negative `--max-history` that is a multiple of the chunk passed the ANE exporter's only check and produced an empty variant list) and AUD-0118 (the Anthropic mapper checked a thinking budget against the context-clamped output cap, refusing Claude Code's ceiling-sized requests on a smaller server), 2026-11-27–28. | audit gate | Open | P1 | here | 2026-11-26 | 2026-11-28 | [evidence](https://github.com/Pummelchen/TinyTitan/blob/2260f1d9/AUDIT/evidence/0007.md), [matrix](../docs/audit-coverage-matrix.md) |
| TT-143 | Sweep the last retired-engine leftovers | Two artifacts still name routes the tree no longer has. `export_ane_prefill.py`'s `SUPPORTED_FAMILIES` lists no shipped family (the Inklings measure slower on ANE, Ornith fails the quality gate, TT-099), so the onboarding gate exports nothing, yet `docs/adding-a-model.md` still makes an ANE sidecar step 8. `side_engine_tasks.py` documents a `cpu35batch` invocation the bench refuses, though `t6_prose_cases.py` and `memory_scenarios.py` still use its case builders. The uncalled Ornith CPU kernels and the dead benchmark drivers are gone (`75b2b71a`, `119d5974`). Next: the owner decides whether the ANE exporter keeps its family list as an onboarding gate or is deleted with that runbook step; the three shipped installs import none of it. | A route deleted in code still looks runnable in tooling — the drift TT-142 exists to remove. | Open | P3 | here | 2026-11-28 | 2026-11-28 | [adding a model](../docs/adding-a-model.md), [layout](../docs/repository-layout.md) |



Last verified: 2026-11-28 by `grep -cE '^\| (TT|AUD)-' Project-Tracker.md` = 2 (1 TT + 1 AUD; Open 2, In Progress 0, Blocked 0). Closed audit rows and the previous 60 Done/Won't Do are in the [Tracker Archive](Tracker-Archive).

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
| Active work | Open 2, In Progress 0, Blocked 0 | the table above |

## Archive

Closed items are archived on the [Tracker Archive](Tracker-Archive) page, which
is the single archive the one-tracker standard names. Nothing closed is kept here.