<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

Every open task: a bug to fix, an improvement to make, an investigation to close.
Nothing here is a promise or a supported feature. History, measurements and lessons
live in [Engineering Notes](Engineering-Notes), the [Changelog](Changelog), and the
repository's `docs/`; closed items are archived in the [Tracker Archive](Tracker-Archive). The table follows `docs/task-table-standard.md`.

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TT-018 | The inert `awesome-dsh-plugin` fork cannot be deleted from this checkout | Chore | Harness | S | Blocked | operator | **The delivery question this row opened is closed** (2026-09-25): `dsh-tinytitan` is deliberately **not** published to npm — the installer downloads the release tag's source archive, which carries `plugins/`, and `tools/dsh_local.sh ensure` adds the bundle from there, so the code reaches a user from the web with no registry account on either side. The catalogue listing is done ([PR #5396](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/5396) merged 2026-09-19, pointing at the repository), and `npm pack --dry-run` stays verified clean (13 files, 27.3 kB) should anyone ever want the registry path. What remains here is only the fork: **Expected** the inert fork is deleted like any other repository; **Actual** this checkout's token has no `delete_repo` scope, so the delete must happen in the web UI or after `gh auth refresh -h github.com -s delete_repo` |
| TT-020 | The LAN Manager cannot be reached from another machine | Improvement | Harness | — | Blocked | upstream | [Discussion #7111](https://github.com/deepseek-ai/deepseek-harness/discussions/7111) **answered 2026-09-19 by `PerryLink`**: the gate is the webserver's schema, which admits exactly `127.0.0.1` and `0.0.0.0` (`packages/host/webserver/src/index.ts:126`), not the CLI guard — that one refuses only the wildcard, so an interface literal passes it and dies at validation. A specific-interface bind would also need its address folded into `resolveLanTrust`'s `trustedHosts`, which branches on the wildcard. Upstream's call: a LAN bind changes reach, not the credential, since `/api` already requires the launch token's signed cookie. Workaround today: an SSH launch, or a tunnel to loopback |
| TT-036 | A missing `--model` directory is reported as a tokenizer problem | Bug | CLI | S | Open | — | **Expected** `--model` given a directory that does not exist fails with a message naming the path, e.g. `model directory not found: models/x`; **Actual** both `.build/release/TinyTitanCLI --model models/does-not-exist --prompt hi --max-new 4` and `--model models/qwen3.5_2B_4Bit` (a catalogue key that is not installed) exit 1 with `error: installed tokenizer is missing chat_template.jinja; reinstall the model`. The wording sends the reader to reinstall a model that is simply absent, and it was the first thing the README quickstart hit. Repro and both exit-1 outputs recorded 2026-09-28 in the documentation-verification pass |
