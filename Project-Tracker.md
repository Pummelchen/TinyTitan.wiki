<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

Every open task: a bug to fix, an improvement to make, an investigation to close.
Nothing here is a promise or a supported feature. History, measurements and lessons
live in [Engineering Notes](Engineering-Notes), the [Changelog](Changelog), and the
repository's `docs/`. The table follows `docs/task-table-standard.md`.

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TT-018 | `plugins/dsh-tinytitan` is not published | Chore | Harness | M | Blocked | maintainer / operator | Resubmitted 2026-09-18 as [PR #5396](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/5396): #5094 had been closed by this account with no comment and its fork was gone, so there was nothing to reopen. Both CI checks are green, `mergeStateStatus` is CLEAN and the PR is mergeable, but `Pummelchen` has no write access to that repository — a merge attempt is refused (`does not have the correct permissions to execute MergePullRequest`) — so a maintainer has to merge it. A ping was left on the PR; npm publishing is still the operator's account. The `Pummelchen/awesome-dsh-plugin` fork is only that PR's head (and a clone for running the catalogue's checks): **delete it once #5396 is merged or closed** |
| TT-020 | The LAN Manager cannot be reached from another machine | Improvement | Harness | — | Blocked | upstream | [Discussion #7111](https://github.com/deepseek-ai/deepseek-harness/discussions/7111) is still unanswered: the harness accepts only `127.0.0.1` or `0.0.0.0` and refuses the latter, so no bind exposes it. It needs the schema change in `dsh-host-webserver` plus `dsh-web-app` |
