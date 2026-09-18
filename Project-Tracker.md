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
| TT-018 | `plugins/dsh-tinytitan` is not published | Chore | Harness | M | Resubmitted 2026-09-18 as [PR #5396](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/5396): #5094 had been closed by this account with no comment and its fork was gone, so there was nothing to reopen. Both CI checks are green, `mergeStateStatus` is CLEAN and the PR is mergeable, but `Pummelchen` has no write access to that repository — a merge attempt is refused (`does not have the correct permissions to execute MergePullRequest`) — so a maintainer has to merge it. A ping was left on the PR; npm publishing is still the operator's account. The `Pummelchen/awesome-dsh-plugin` fork is only that PR's head (and a clone for running the catalogue's checks): **delete it once #5396 is merged or closed** |

## Blocked

| ID | Task | Type | Area | Blocked by |
| --- | --- | --- | --- | --- |
| TT-020 | The LAN Manager cannot be reached from another machine | Improvement | Harness | The harness accepts only `127.0.0.1` or `0.0.0.0` and refuses the latter, so no bind exposes it. Asked upstream 2026-09-18: [discussion #7111](https://github.com/deepseek-ai/deepseek-harness/discussions/7111); needs the schema change in `dsh-host-webserver` plus `dsh-web-app` |
