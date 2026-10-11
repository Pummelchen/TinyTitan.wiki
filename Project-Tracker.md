<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

Open work only: a bug to fix, an improvement to make, an investigation to close.
Nothing here is a promise or a supported feature. Closed items are removed — this
page is the queue, not the history. The table follows
`docs/task-table-standard.md` in the source repository.

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TT-048 | Re-verify a fresh KAT-Coder-V2.5-Dev install, both widths | Chore | Converter | M | Open | here | Run `tools/install_models.sh katcoder both` to completion, then walk `docs/adding-a-model.md` §4 (continuations, golden, receipt, catalog, measured row). The install-path bug is fixed in `025dacb` and the failure point is verified on the real checkpoint (2,075 per-expert tensors, both widths, fused `[256, …]` stacks); the rest of the ~69 GB fetch and both repacks remain. Evidence: issue #19. |

One row is open. What closed last: a local caller is
no longer judged by the OpenAI wire's caps (`RequestRules`, `.local` from the
facade, `.wire` for HTTP), which is what `TT-046` was really about. The toolchain
rule is not a task: **Xcode 27 / Swift 6.4, and nothing else, is supported** —
stated in `AGENTS.md` and carried by the README, the wiki and the release
process. One consequence is worth recording here because it closed a planned
stage: the shipped `.swiftmodule` is not stable across toolchains, and does not
need to be, so the XCFramework was never a fix for a promise this project makes.
The plugin bundles' DeepSeek Harness pin moved to `0.2.1-alpha.2` on 2026-10-11:
both bundles and `tools/dsh_local.sh` support exactly that release, enforced at
load, and the autonomy preset mounts the harness's own ralph bundle where
0.2.1's standard no longer ships the row. The 2026-10-06 source audit closed the
same day with every finding fixed or measured and shipped as v5.19, the first
release the installer's own checksum check accepts. TT-048 is the one open row
and stays an operator decision: it needs a ~69 GB fetch plus both repacks, which
no automated step here is permitted to run.
