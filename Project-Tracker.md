<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

Open work only: a bug to fix, an improvement to make, an investigation to close.
Nothing here is a promise or a supported feature. Closed items are removed — this
page is the queue, not the history. The table follows
`docs/task-table-standard.md` in the source repository.

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TT-037 | Rename the `.gturbo` model format to `.ssdai` end to end (extension, manifest magic, type and CLI surface, docs) | Chore | Format | L | Open | here | Decide the compatibility contract before any code is written: does an existing `.gturbo` install (manifest magic `GTURBO`, directory `.gturbo`) keep loading through a dual-read for one release, or is it refused and has to be repacked and re-verified? Everything else scales from that answer, because the install's integrity is hash-bound (`verified-install.json`, `sourceSnapshotHash`) and 8 installs already exist on this machine. Known scope: 115 tracked files name the format (73 Swift, 19 Markdown, 12 Python, 4 shell, 3 JS, 1 yml), 36 Swift files carry the `GTurbo*` type prefix, `--input-gturbo` appears in 10, 9 Python readers live in `tools/`, plus `README.md`, `AGENTS.md`, `docs/gturbo-format.md`, the wiki and the DeepSeek-V4.1-Flash port's third band. The name itself records nothing: it is a fossil from the Gemma-4/TurboFieldfare era (root commit `6b9070f`) |
| TT-020 | The LAN Manager cannot be reached from another machine | Improvement | Harness | — | Blocked | upstream | **Expected** a manager on one Mac can drive the harness API on another over the LAN. **Next step (the capability, which works today):** reach the peer through a forwarder in front of its loopback listener — a tailnet forwarder, or `ssh -N -L 3081:127.0.0.1:3080 <peer>` from the manager's Mac — then seed the manager with `DSH_LAN_PEERS=<authority>:<port>`; the manager's own fence already admits RFC1918, link-local and CGNAT peers, and `--trusted-host <authority>` covers the GUI's `/api` when the forwarder preserves a non-loopback `Host`. **Why the direct bind stays upstream:** [Discussion #7111](https://github.com/deepseek-ai/deepseek-harness/discussions/7111) was answered on 2026-09-19 — the gate is `@deepseek-ai/dsh-host-webserver`'s schema (`127.0.0.1`/`0.0.0.0` only; the CLI refuses just the `0.0.0.0` literal, for the RCE-reach reason in its message), and `resolveLanTrust` derives LAN authorities only for a wildcard bind, so a specific interface would also have to be folded into the request fence. Do not patch the installed harness to get there: the refusal is deliberate and a patched install sits outside the pinned release |
