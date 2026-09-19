<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

Every open task: a bug to fix, an improvement to make, an investigation to close.
Nothing here is a promise or a supported feature. History, measurements and lessons
live in [Engineering Notes](Engineering-Notes), the [Changelog](Changelog), and the
repository's `docs/`. The table follows `docs/task-table-standard.md`.

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TT-018 | `plugins/dsh-tinytitan` is not published | Chore | Harness | M | Blocked | operator | **The catalogue half is done**: [PR #5396](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/5396) merged 2026-09-19 by `fkysly` (merge commit `4d136c1`), so `dsh-tinytitan` is in the catalogue. Remaining: the npm publish, the operator's account. The `Pummelchen/awesome-dsh-plugin` fork is now inert and **cannot be deleted from this checkout** — the token lacks `delete_repo` — so either `gh auth refresh -h github.com -s delete_repo` or remove it in the web UI |
| TT-020 | The LAN Manager cannot be reached from another machine | Improvement | Harness | — | Blocked | upstream | [Discussion #7111](https://github.com/deepseek-ai/deepseek-harness/discussions/7111) is still unanswered: the harness accepts only `127.0.0.1` or `0.0.0.0` and refuses the latter, so no bind exposes it. It needs the schema change in `dsh-host-webserver` plus `dsh-web-app` |
