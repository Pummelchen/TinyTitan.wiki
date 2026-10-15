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
| TT-049 | Re-measure the Benchmarks page's Qwen3.8-Flash-Next 4-bit decode row | Investigation | Benchmarks | M | Blocked | operator | The published 6.82 tok/s is the 2026-08-30 batch. The wiki's own instrument ran on the current build on 2026-10-15 at the shipped 96-slot default and returned a 5.713 tok/s median over five runs — with `--allow-busy-gpu` overriding the 15% preflight while the desktop held the GPU at 50–65% throughout, so that figure is recorded in the repository (`docs/qwen38-decode-12gb-measurements.md` §5t) and deliberately not published. Next action: close the apps holding the GPU and run `python3 benchmark/tinytitan_gate0_profile.py --quant 4bit --model-dir models/qwen3.8-flash-next_125B_A6B_4Bit --runs 5` at shipped defaults on mains power *without* the override, which refuses above 15% device utilisation (this Mac has measured 43–70% from its desktop alone). A contended median is not a benchmark level. Note on the instrument itself: the same `ioreg` AGX reader used to check it measured 61% with the machine idle and 69.6% mean through a decode run (`docs/qwen38-decode-12gb-measurements.md` §5v), so this Mac may simply be unable to satisfy that preflight however many apps are closed — a clean level here needs a different host, or an occupancy gauge that reads low at idle. Evidence: §5s, §5t, §5v. |

Two rows are open. What closed last: the **continuous weight feeder** — the idea
that the SSD should read steadily through a session instead of bursting per
request — is closed by measurement, not by rule. 112 one-second drive samples
taken over a decode window read **zero idle samples** (mean 1359.5 MB/s, 34.7% of
the measured four-thread ceiling), so there is no burst/idle alternation to
exploit; `io_hidden_pct=99.77` says the exposure a perfect feeder could still
remove is 0.075% of a token; and the prefetch ring already spends ~493 MB/s of
pure speculative reads on top of the demand traffic. Its own summary line,
`free=0.99`, names what actually limits it — about one spare cache slot, so RAM at
the tier, not bandwidth (`docs/qwen38-decode-12gb-measurements.md` §5v; the offline
timeline built to beat it is `benchmark/continuous_feeder_sim.py`, which refuses to
publish any rate until its control arm reproduces a measured clock). Before that,
the 32K context cap is measured **neutral** on v5.20. It was the one
configuration the decode campaign ever found that beat
the shipped default (+9% in `docs/qwen38-decode-12gb-measurements.md` §5o), and it
won by freeing the headroom `45f55bb` now frees by default, so seven interleaved
cold runs at the derived 96 slots put the paired median at −0.10%, inside the
1.6% identical-arm band, with byte-identical output text (§5u). `--max-context` is
therefore a capacity ceiling again, not a speed knob. Before that, the two
load-time RAM lines began reporting the slots *actually* allocated — an operator
who overrode the derivation with `--expert-cache-slots` used to get a log line
naming the rung that never ran (shipped in v5.20); and before that, a local caller
stopped being judged by the OpenAI wire's caps (`RequestRules`, `.local` from the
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
release the installer's own checksum check accepts. Both open rows are operator
decisions and neither can be closed by an automated step here: TT-048 needs a
~69 GB fetch plus both repacks, which no gate or release is permitted to run, and
TT-049 needs the machine quiet enough for the published protocol's own preflight
to accept it.
