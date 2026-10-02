<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

Open work only: a bug to fix, an improvement to make, an investigation to close.
Nothing here is a promise or a supported feature. Closed items are removed — this
page is the queue, not the history. The table follows
`docs/task-table-standard.md` in the source repository.

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |

Empty is a healthy state — the standard says so, and this is the first time it
has been true since the library split began. What closed last: a local caller is
no longer judged by the OpenAI wire's caps (`RequestRules`, `.local` from the
facade, `.wire` for HTTP), which is what `TT-046` was really about. The toolchain
rule is not a task: **Xcode 27 / Swift 6.4, and nothing else, is supported** —
stated in `AGENTS.md` and carried by the README, the wiki and the release
process. One consequence is worth recording here because it closed a planned
stage: the shipped `.swiftmodule` is not stable across toolchains, and does not
need to be, so the XCFramework was never a fix for a promise this project makes.
