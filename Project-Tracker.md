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

## Open

| ID | Task | Type | Area | Next step |
| --- | --- | --- | --- | --- |
| TT-001 | The `thread-sanitizer` CI job reports an intermittent data race in `SSEOutbox.next()` | Bug | CI | Green in every run since 2026-09-18, which is quieter rather than fixed. Reproduce under load, or with `TSAN_OPTIONS=halt_on_error=0` to collect every report; then fix it, document a suppression, or narrow the scope. Deleting the job is not an option |
| TT-002 | Qwen 3.5 2B 4-bit answers degenerately on the GPU path and cleanly on the CPU path from the same weights | Bug | Engine | Find which near-tie diverges, and how close a tie must be for the two engines to disagree. The port's equivalence gate compares layer dumps, not the argmax of the final logits |
| TT-003 | AgentWorld 35B-A3B 8-bit reasons inside `<think>` with `--reasoning off`; the 4-bit install of the same family does not | Investigation | Engine | Explain why two widths of one checkpoint disagree, and decide what `/v1/models` should advertise for that install. The client-facing half is fixed (C90) |
| TT-004 | The ANE decode gap: three hypotheses tested and dead, the fourth untested | Investigation | Engine | Test whether Core ML's E5RT arenas are actually returned at `releaseModels()`. The reads are identical either way, and the ANE path waits 3.6x longer for them |
| TT-005 | Residual −14.7% ANE decode gap at 4-bit, after the allocation-time pin | Investigation | Engine | Separate first-token re-warm inside the measurement window from remaining ANE arena footprint and drift |
| TT-006 | 0.4–0.7x of the MTP width-2 verify cost is unaccounted for | Investigation | Engine | `verifyGreedyPair` routing through `executePrefillChunk` explains part of it; account for the rest. The expert union itself is closed on both models |
| TT-007 | Steady-state decode past the ANE handover transient has never been measured | Investigation | Engine | Every ANE decode figure is a ~60-token window because the pinned prompt hits end-of-turn early; find a prompt that generates past the transient |
| TT-008 | `TINYTITAN_KEEP_WIRED` can only turn the expert-cache wiring on | Improvement | Engine | Add a `TINYTITAN_KEEP_WIRED=0` path, or a launcher flag, so an operator can trade the TTFT win for a pageable cache. On a 24 GB Mac the wired 12 GiB cache leaves 11% of system memory free and glitches CoreAudio while a model is loaded |
| TT-009 | Ship the 2B CPU side-engine as memory's resident helper | Improvement | Memory | The store and its guard ship. Build the resident service and the scheduler that reads whether a client generation is in flight; then measure T2–T5 (durability, contradiction, supersession, duplication) |
| TT-010 | Move the QSA indexer selections to the GPU | Improvement | Engine | Both selections are host computations behind a barrier, on prefill and decode alike; the current code is the reference to optimize against |
| TT-011 | Raise the expert slot budget for Qwen3.8 | Improvement | Engine | 128 slots gives a 78% hit against 65% at the default 64, at 15.8 GiB resident — a memory decision, not a code one |
| TT-012 | The README and wiki claim M1 through M6 while every measurement comes from one M3 | Bug | Docs | Measure on the other chips or narrow the claim. Nothing is known to be wrong there; nothing has been tested |
| TT-013 | The LAN mesh has never seen a second member | Investigation | Harness | Run two instances and prove they find each other |
| TT-014 | No live prompt has gone through the LAN Manager end to end | Investigation | Harness | Drive a prompt through the route against a real model. Loading is verified; unloading is only unit-tested |
| TT-015 | `plugins/dsh-lan-manager`'s `apply()` has no test of its own | Chore | Harness | Unit-test the mount path: config, route registration, disposal |
| TT-016 | The mesh gossips by pull only, and nothing calls `POST /dsh-lan/gossip` | Improvement | Harness | Wire the push, or delete the endpoint. Addresses actually travel in `/inventory`'s `peers` array |
| TT-017 | Nothing exposes a session's content, so a fleet-wide audit cannot collect answers | Improvement | Harness | The plugin can instruct a fleet; it cannot yet report what the fleet said |
| TT-018 | `plugins/dsh-tinytitan` is not published | Chore | Harness | Resubmit the catalogue entry (PR #5094 closed 2026-09-15 with no comment), or take npm or a git host. Ask why it closed before repeating it; the entry is ready in `docs/dsh-plugin-publication.md` |
| TT-019 | The upstream asks in `docs/dsh-upstream-asks.md` are unposted | Chore | Upstream | Post them, and add TT-020's — every one is a blocker this repository cannot clear itself |

## Blocked

| ID | Task | Type | Area | Blocked by |
| --- | --- | --- | --- | --- |
| TT-020 | The LAN Manager cannot be reached from another machine | Improvement | Harness | The harness accepts only `127.0.0.1` or `0.0.0.0` and refuses the latter, so no bind exposes it. Needs upstream to allow a specific interface — see TT-019 |
| TT-021 | Validate on M1, M2, M4, M5 and M6 | Chore | Release | Those machines |
| TT-022 | ANE behaviour across chip generations | Investigation | Engine | Those machines |
| TT-023 | Long-context parity beyond the exactness window | Investigation | Engine | A machine that can hold the bf16 reference (~360 GB). Qwen3.8 is verified only at a lowered budget |

## Parked

| ID | Task | Type | Area | Why it is worth reviving |
| --- | --- | --- | --- | --- |
| TT-024 | CPU co-execution (`docs/cpu-coexecution-plan.md`) | Improvement | Engine | The GPU is idle over half of every decode token — occupancy 39.5–48.5% across six runs — and inter-command-buffer gaps are 18.9 ms of that, 53% of the idle |
| TT-025 | Per-tensor bit widths in the resident index | Improvement | Engine | The runtime binds one pipeline per quantization slot, so ~10 MB of precision-sensitive tensors cannot be promoted. The original motivation, the QSA indexer, is measured and rejected — a revival needs a different reason |
| TT-026 | Share `ngram_table.bin` between quantizations (`docs/ngram-table-sharing-plan.md`) | Improvement | Packaging | The table is 95.4 GiB and byte-identical across widths: 95 GiB of disk and about 102 GB of download for a second quantization |
| TT-027 | A streaming path for KAT-Coder and AgentWorld | Improvement | Packaging | Both are built by downloading a ~70 GB checkpoint and converting it; for KAT the fetch, not the conversion, was the whole critical path |
