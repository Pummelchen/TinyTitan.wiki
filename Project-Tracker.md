<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

Every open task: a bug to fix, an improvement to make, an investigation to close.
Nothing here is a promise or a supported feature. History, measurements and lessons
live in [Engineering Notes](Engineering-Notes), the [Changelog](Changelog), and the
repository's `docs/`. The table follows `docs/task-table-standard.md`.

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TT-035 | Memory keeps an amended fact beside the original when consolidation names it under a new key | Bug | Memory | M | Open | here | On `contract`, session 1 distilled `mga/governing_law=england`, `mga/termination_notice_days=60`, `mga/sub_processors_permitted=true`; session 2 distilled the amendment under a second prefix, `msa/calder/governing_law=singapore` etc., and later sessions distilled 1/0/0/0 facts, so both values stayed live. The model then answered either value session to session: memory auto 13/24 carryable, 9/12 foundation, 7 stale, against the summary arm's 24/24 and 12/12. Decide between entity resolution across key prefixes and a consolidation instruction that must reuse an existing address, and pin it with a two-session test. Evidence: `docs/master-benchmark-results.md`, run logs under `.build/benchmark-logs/memory-contract-qwen36-4bit/` (not committed) |
| TT-018 | `plugins/dsh-tinytitan` is not published | Chore | Harness | M | Blocked | operator | **The catalogue half is done**: [PR #5396](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/5396) merged 2026-09-19 by `fkysly` (merge commit `4d136c1`), so `dsh-tinytitan` is in the catalogue. Remaining: the npm publish, the operator's account. The `Pummelchen/awesome-dsh-plugin` fork is now inert and **cannot be deleted from this checkout** — the token lacks `delete_repo` — so either `gh auth refresh -h github.com -s delete_repo` or remove it in the web UI |
| TT-020 | The LAN Manager cannot be reached from another machine | Improvement | Harness | — | Blocked | upstream | [Discussion #7111](https://github.com/deepseek-ai/deepseek-harness/discussions/7111) **answered 2026-09-19 by `PerryLink`**: the gate is the webserver's schema, which admits exactly `127.0.0.1` and `0.0.0.0` (`packages/host/webserver/src/index.ts:126`), not the CLI guard — that one refuses only the wildcard, so an interface literal passes it and dies at validation. A specific-interface bind would also need its address folded into `resolveLanTrust`'s `trustedHosts`, which branches on the wildcard. Upstream's call: a LAN bind changes reach, not the credential, since `/api` already requires the launch token's signed cookie. Workaround today: an SSH launch, or a tunnel to loopback |
