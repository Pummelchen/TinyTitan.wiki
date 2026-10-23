<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

Open work only: a concrete problem with a reproduction, or an unresolved
decision. Status vocabulary is exactly **Open | In Progress | Blocked | Done |
Won't Do**; IDs are stable and never reused. Closed rows leave the active table
and are archived on the [Tracker Archive](Tracker-Archive) page.

## Tasks

| ID | Title | Problem | Impact | Status | Priority | Owner | Created | Updated | Links |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TT-048 | Re-verify a fresh KAT-Coder-V2.5-Dev install, both widths | After the per-expert converter fix in `025dacb`, a fresh install is verified only up to the failure point (2,075 per-expert tensors, both widths, fused `[256, …]` stacks). Repro: run `tools/install_models.sh katcoder both` to completion, then walk `docs/adding-a-model.md` §4 (continuations, golden, receipt, catalog, measured row). Expected: both widths install, verify and match the documented checks; actual: the ~69 GB fetch and both repacks have never completed on this host. | The KAT-Coder install path is not verified end to end, so a regression after the fix point could ship unnoticed. | Open | P2 | here | not recorded | 2026-10-23 | [issue #19](https://github.com/Pummelchen/TinyTitan/issues/19) |

Last verified: 2026-10-23 by running `gh issue list --repo Pummelchen/TinyTitan --state open --json number --jq length` → `0`.

## Archive

- **TT-049** (closed 2026-10-17): the stale Qwen3.8-Flash-Next decode row on the
  [Benchmarks](Benchmarks) page was withdrawn and replaced with the current
  build's measured levels. Evidence: `docs/qwen38-decode-12gb-measurements.md`
  §5r, §5s, §5t, §5bd and §5bn in the source repository.
- The 2026-10-06 source audit closed with every finding fixed or measured; its
  ledger is `docs/audit-2026-10-06/ledger.json` (210 rows, all done). It is
  retained until its deletion is approved.
