<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

Open work only: a bug to fix, an improvement to make, an investigation to close.
Nothing here is a promise or a supported feature. Closed items are removed — this
page is the queue, not the history. The table follows
`docs/task-table-standard.md` in the source repository.

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TT-018 | The inert `awesome-dsh-plugin` fork cannot be deleted from this checkout | Chore | Harness | S | Blocked | operator | **Expected** the inert fork is deleted like any other repository. **Actual** this checkout's token has no `delete_repo` scope, so the delete has to happen in the GitHub web UI, or after `gh auth refresh -h github.com -s delete_repo`. Nothing else is outstanding on this row: the plugin's delivery path is settled (the installer adds `plugins/dsh-tinytitan` from the release source archive, and it is deliberately not published to npm) |
| TT-020 | The LAN Manager cannot be reached from another machine | Improvement | Harness | — | Blocked | upstream | **Expected** a manager on one Mac can drive the harness API on another over the LAN. **Actual** the harness webserver's schema admits exactly `127.0.0.1` and `0.0.0.0` (`packages/host/webserver/src/index.ts`), so a specific-interface bind is refused at validation; this needs an upstream change, tracked as [Discussion #7111](https://github.com/deepseek-ai/deepseek-harness/discussions/7111). Until then: launch the manager over SSH, or tunnel to loopback |
