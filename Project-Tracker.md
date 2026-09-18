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
| TT-018 | `plugins/dsh-tinytitan` is not published | Chore | Harness | M | Resubmitted 2026-09-18 as [PR #5396](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/5396): #5094 had been closed by this account with no comment and its fork was gone, so there was nothing to reopen. Both CI checks are green and the PR is mergeable, so the merge is a maintainer's. npm publishing is still the operator's account |
| TT-034 | The n-gram table sharing path has no test | Chore | Packaging | S | `TinyTitanRepack --share-ngram-table`'s link-and-size path (`RemoteStreamingRepacker`) and `prepare_qwen38.py --reuse-ngram-table`'s PLE-constants gate are both unexercised. The gate is the dangerous half — a table addressed by different multipliers reads wrongly and nothing else notices — and its only verification is the one live run on 2026-09-01 (`docs/ngram-table-sharing-plan.md`). The Swift side needs a `qwen38flash` fixture that carries `ngram_table.bin` and `ple_constants.json` |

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
| TT-027 | A streaming path for KAT-Coder and AgentWorld | Improvement | Packaging | Both are built by downloading a ~70 GB checkpoint and converting it; for KAT the fetch, not the conversion, was the whole critical path |
| TT-033 | Retrieval (T7) has no caller that can afford it | Improvement | Memory | It ranks well: on an authored recall set it takes recall@1 from 1 of 4 to 4 of 4 and recall@3 from 3 of 4 to 4 of 4, the same at the 4B and the 9B (`benchmark/side_engine_recall.py`). It is parked on the price, not the accuracy — every question-shaped caller is a request the person waits on and a judgement is 15.2 s, so reviving it needs a caller off that path, such as a background pre-rank |
