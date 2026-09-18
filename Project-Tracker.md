<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

Every open task: a bug to fix, an improvement to make, an investigation to close.
Nothing here is a promise or a supported feature. History, measurements and lessons
live in [Engineering Notes](Engineering-Notes), the [Changelog](Changelog), and the
repository's `docs/`.

## Task numbers

`TT-nnn` — three digits, assigned when a task is opened, and **never reused or
renumbered**. A closed task is deleted from the table, which leaves a gap; that is
intended, and it is what keeps a number quoted in a commit message, a release note
or an issue pointing at the same task forever. The number says nothing about
priority.

| Type | Meaning |
| --- | --- |
| **Bug** | Something behaves wrongly today |
| **Improvement** | Something that works and would work better |
| **Investigation** | A measurement or an explanation nobody has produced yet |
| **Chore** | No behaviour change: publishing, tests, validation runs |

| Status | Meaning |
| --- | --- |
| **Open** | Anyone can start it |
| **Blocked** | Needs hardware, a machine, or an upstream change first |
| **Parked** | A real idea deliberately not scheduled; reviving it needs a reason, not time |

**Size** is the order the work is taken in, easiest first: **S** is a self-contained
change with its test, **M** needs a model run, a second instance or real
investigation, **L** is engine work or a feature. The Open table is sorted easiest
first, and within a size by what each task costs to close: a change whose test is a
fast unit suite comes before an intermittent that needs an instrumented run under
load, which comes before a measurement that needs a loaded model, which comes before
engine work. The two chores that need the operator's account are last, because no
work in this checkout closes them.

## Open

| ID | Task | Type | Area | Size | Next step |
| --- | --- | --- | --- | --- | --- |
| TT-009 | Ship the 2B CPU side-engine as memory's resident helper | Improvement | Memory | L | Model-agnostic and verified on the 4B then the 9B. The port, the server host and the consolidation checks ship: duplication plus advisory contradiction over the session scope and the shared workspace, budgeted at four questions per consolidation because a judgement costs 15.2 s on the 4B and 29.8 s on the 9B. A third prompt draft decides durability (4B 95%, 9B 65% — the bigger model is worse) and supersession (both 100% once the stored rule is supplied), but neither is wired: durability has no port method, and nothing looks up the rule supersession needs. Next: wire durability into consolidation, and give supersession a rule source; T7 has no caller that can afford a 15-second question and T6 needs the 9B (`docs/side-engine-tasks.md`) |
| TT-018 | `plugins/dsh-tinytitan` is not published | Chore | Harness | M | Resubmitted 2026-09-18 as [PR #5396](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/5396): #5094 had been closed by this account with no comment and its fork was gone, so there was nothing to reopen. The entry is unchanged and the plugin's suite is 65/66; the merge is the maintainers'. npm publishing is still the operator's account |

## Blocked

| ID | Task | Type | Area | Blocked by |
| --- | --- | --- | --- | --- |
| TT-020 | The LAN Manager cannot be reached from another machine | Improvement | Harness | The harness accepts only `127.0.0.1` or `0.0.0.0` and refuses the latter, so no bind exposes it. Asked upstream 2026-09-18: [discussion #7111](https://github.com/deepseek-ai/deepseek-harness/discussions/7111); needs the schema change in `dsh-host-webserver` plus `dsh-web-app` |
| TT-021 | Validate on M1, M2, M4, M5 and M6 | Chore | Release | Those machines |
| TT-022 | ANE behaviour across chip generations | Investigation | Engine | Those machines |
| TT-023 | Long-context parity beyond the exactness window | Investigation | Engine | A machine that can hold the bf16 reference (~360 GB). Qwen3.8 is verified only at a lowered budget |

## Parked

| ID | Task | Type | Area | Why it is worth reviving |
| --- | --- | --- | --- | --- |
| TT-024 | CPU co-execution (`docs/cpu-coexecution-plan.md`) | Improvement | Engine | The GPU is idle over half of every decode token — occupancy 39.5–48.5% across six runs — and inter-command-buffer gaps are 18.9 ms of that, 53% of the idle |
| TT-025 | Per-tensor bit widths in the resident index | Improvement | Engine | The runtime binds one pipeline per quantization slot, so ~10 MB of precision-sensitive tensors cannot be promoted. The original motivation, the QSA indexer, is measured and rejected — a revival needs a different reason |
| TT-026 | Share `ngram_table.bin` between quantizations (`docs/ngram-table-sharing-plan.md`) | Improvement | Packaging | The table is 95.4 GiB and byte-identical across widths: 95 GiB of disk and about 102 GB of download for a second quantization |
| TT-027 | A streaming path for KAT-Coder and AgentWorld | Improvement | Packaging | Both are built by downloading a ~70 GB checkpoint and converting it; for KAT the fetch, not the conversion, was the whole critical path |
