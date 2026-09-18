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
| TT-025 | Per-tensor bit widths in the resident index | Improvement | Engine | L | Revived 2026-09-18 by the operator. The runtime half ships (`3af08ee`): the hyper-connection gates, PLE key projection and QSA-indexer keys resolve a per-tensor width, uniform per family, and their widths are checked against SlotGEMV's 4 and 8. The quality case was then measured end to end and **is not there**: the 4B's own 16 MB `k_proj`/`v_proj` promotion scores 18/20 against a `--no-promote` control's 18/20 on a twenty-prompt checkable suite, and 4-bit vs 8-bit is 18/20 vs 17/20 (4B) and 18/20 vs 18/20 (9B) — the failures are reasoning, not precision (Engineering Notes, `benchmark/quant_quality_ab.py`). The 125B that would exercise the slot-reading tensors cannot be rebuilt here: its source is 360 GB bf16 and only the 95.4 GiB table could be reused. Left, with no measured justification: the converter policy, and the GDN a/b kernel's int8 branch. A held-out perplexity check then sharpened the bound: over 1,023 paired token positions the 16 MB promotion is 0.0097 ± 0.0067 nats ahead of its `--no-promote` control (t −1.46) and the whole-slot 8-bit build 0.0012 nats (t −0.09), so the effect is either absent or below this machine's floor rather than shown to exist (`benchmark/quant_perplexity_ab.py`) |
| TT-018 | `plugins/dsh-tinytitan` is not published | Chore | Harness | M | Resubmitted 2026-09-18 as [PR #5396](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/5396): #5094 had been closed by this account with no comment and its fork was gone, so there was nothing to reopen. Both CI checks are green, `mergeStateStatus` is CLEAN and the PR is mergeable, but `Pummelchen` has no write access to that repository — a merge attempt is refused (`does not have the correct permissions to execute MergePullRequest`) — so a maintainer has to merge it. A ping was left on the PR; npm publishing is still the operator's account |

## Blocked

| ID | Task | Type | Area | Blocked by |
| --- | --- | --- | --- | --- |
| TT-020 | The LAN Manager cannot be reached from another machine | Improvement | Harness | The harness accepts only `127.0.0.1` or `0.0.0.0` and refuses the latter, so no bind exposes it. Asked upstream 2026-09-18: [discussion #7111](https://github.com/deepseek-ai/deepseek-harness/discussions/7111); needs the schema change in `dsh-host-webserver` plus `dsh-web-app` |
