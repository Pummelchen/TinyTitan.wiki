<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Tracker Archive

Closed items, kept for the record. Active work lives in [Project Tracker](Project-Tracker).

## 5.12 pre-production audit — 28 findings, closed 2026-09-25

The audit ran on branch `audit/2026-09-25`, merged as PR #18 (merge commit `c6fa5c1`).
Its per-finding evidence — what each finding looked like before, the command that
proved it fixed, and the measured after-state — lived in `AUDIT/ledger.json` in the
repository until the 2026-09-27 cleanup. It is preserved in git history:
`git show 0690c61:AUDIT/ledger.md`. The table below is the archive of record.

| ID | Severity | Finding | Status | Resolution | Commit(s) |
| --- | --- | --- | --- | --- | --- |
| AUD-001 | S1 | swift-nio 2.99.0 carries three known CVEs, fixed in 2.100.0 | DONE | Pin swift-nio at 2.100.0 (the advisory fix version); Package.resolved re-resolved, only swift-nio changed. | `6786b6b` |
| AUD-002 | S2 | Swift warnings-as-errors is not enforced by the build config | DONE | -warnings-as-errors added to tinytitanLanguageStandard, the swiftSettings array all 23 targets carry. | `6b23c96` |
| AUD-003 | S2 | C target does not enforce strict C99 or the hardening warning set | DONE | cLanguageStandard .c99 on the package + full hardening warning set and -Werror in TinyTitanKernelsC cSettings. | `e89637e` |
| AUD-004 | S3 | No committed swift-format config | DONE | Committed `.swift-format` with two decisions and the rest at the formatter's defaults: `indentation.spaces` 4 (the tree's actual style; the default 2 accounted for ~94k… | `7016b7c` |
| AUD-005 | S2 | No committed SwiftLint config run with --strict | DONE | Committed `.swiftlint.yml`: safety opt-ins on (force_unwrapping, implicitly_unwrapped_optional), layout delegated to swift-format, size/complexity delegated to… | `68a6945 (config) 8ebfdac (gate + pinned…` |
| AUD-006 | S2 | No pinned Ruff config; 386 findings under the default rule set | DONE | Root pyproject.toml pins target py313, line-length 100 and select E4/E7/E9/F/W/B/E722/S101/PT, with PT009 and PT027 excluded for the unittest suite (reason in the… | `4c33f30 1b03728` |
| AUD-007 | S2 | Undefined name `pathlib` (F821) used in annotations; module never imports it | DONE | Added `import pathlib` to benchmark/tinytitan_mtp_phases.py. | `fa2ec9a` |
| AUD-008 | S3 | SwiftLint correctness-adjacent rules fire in tests: force casts and optional data-string… | DONE | Scope folded into AUD-020 (explicit note here per §0): the force_cast and optional_data_string_conversion instances SwiftLint reports are fixed together with the other… | `n/a (folded into AUD-020)` |
| AUD-009 | S3 | Swift test warning: result of `contains` is unused inside #expect | DONE | Bound the replay message (`let replayContent = ...`) so Testing's macro no longer emits a bare `contains` call; assertion unchanged. | `252a6ab` |
| AUD-010 | S3 | shellcheck reports 14 warnings across the shell tools | DONE | Real defects fixed: unguarded `rm -rf "$MODELS/$dir"` -> `${MODELS:?}/${dir:?}`; ane_sidecars' constant-word case -> membership loop; release.sh's bare cd -> `\|\| die`.… | `c199467` |
| AUD-011 | S3 | Secret scan reports 3 false positives; no gitleaks config | DONE | `.gitleaks.toml`: default ruleset kept, the three benign identifiers allowlisted by exact secret value. | `10ebbc0` |
| AUD-012 | S2 | JavaScript packages have no formatter, linter or lockfile | DONE | Each plugin package now owns a pinned toolchain: eslint 10.11.0 with @eslint/js 10.0.1 and globals 17.12.0, and prettier 3.9.9, exact-pinned in devDependencies and… | `b24edf0` |
| AUD-013 | S2 | No independent host is available for the Phase E verification | DONE | Resolved by using the repository's CI runner as the independent host: `.github/workflows/audit-verification.yml` runs the whole Phase E sequence from a fresh checkout… | `d30bcae` |
| AUD-014 | S3 | No coverage measurement exists in the baseline | DONE | Coverage measured with `swift test --no-parallel --enable-code-coverage`, profraw merged with llvm-profdata, reported per test bundle over sources/. | `none (measurement)` |
| AUD-015 | S3 | CI actions are pinned by mutable major tag, and checkouts disagree (v4 vs v7) | DONE | All CI actions pinned to full commit SHAs, and the two workflows now share one checkout pin (were v4 vs v7). | `cb21c4c` |
| AUD-016 | S3 | Warnings surfaced by warnings-as-errors: redundant #require on an optional and an unused… | DONE | Read `selectedLine` directly; replaced the presence check with `#expect(frame.selectedLine != nil)` and kept the same bounds and content assertions. | `4ba3973` |
| AUD-017 | S2 | Ruff's py314 target emitted Python-3.14-only except syntax, and no Python version was… | DONE | target-version py313 with parentheses restored; CI pins Python 3.13 via actions/setup-python@v5; `tools/lint.sh python` parses every script at feature_version (3,13) so… | `29e7ab2` |
| AUD-018 | S3 | SwiftLint rule-set decision: what is enforced, configured, or delegated, and why | DONE | Rules delegated to swift-format (layout, 16 rules) and to tools/lint.sh's function-length ratchet (size/complexity, 7 rules), each with its reason and measured count in… | `68a6945` |
| AUD-019 | S2 | force_unwrapping in sources: 171 sites that crashed instead of failing | DONE | Scope change, noted here and carried by the new AUD-021: the original row covered all 390 sites. This task now covers the production half, which is complete. Batch 1… | `51aef05 d2ba27e c9669b3 80d696f` |
| AUD-020 | S2 | 96 remaining SwiftLint findings across 11 rules (data/string conversion, casts, type… | DONE | Fixed in four reviewed groups rather than one sweep. (1) Style/idiom, 29 findings: prefer_type_checking (`as? T != nil` -> `is T`), for_where (loop-level `if` becomes a… | `8ebfdac` |
| AUD-021 | S2 | force_unwrapping in test fixtures: 139 sites that crash the test process | DONE | Batches 5-8, each reviewed and followed by the full suite: batch 5 (eab2a5a) converted the 76 unambiguous sites (`makeCommandBuffer`, `.first!`, `data(using:)`) to `try… | `eab2a5a 1514796 f35f44f e2415ed` |
| AUD-022 | S3 | 10 ESLint findings in the plugin packages, found by the newly wired linter | DONE | Two dead initializers removed (`let childStat` / `let entries` assigned in the try, used after it), the unused re-exported-elsewhere import dropped, three unused test… | `b24edf0` |
| AUD-023 | S1 | A fleet-scanner test asserted nothing (`\|\| true`), so the joined-members path was never… | DONE | The test now scans a one-host fleet as a baseline (asserting the group is that host and `newMembers` is empty), adds Node3 to the transport's inventory and to the seed's… | `8bca11f` |
| AUD-024 | S3 | The AUD-004 formatter sweep pushed 14 functions past the 120-line ratchet | DONE | The gate's documented remedy for exactly this case is a baseline row with a reason, so `tools/func-length-baseline.txt` now carries the 14 keys with 'AUD-024: the… | `7016b7c` |
| AUD-025 | S2 | unchecked-sendable scanner missed the invariant comment on wrapped declarations | DONE | The scanner now walks the whole contiguous non-blank block above the `@unchecked Sendable` line and collects its comments, so a declaration that wraps still associates… | `7016b7c` |
| AUD-026 | S1 | The Phase E host could not run the Python suite: three dependencies were never installed | DONE | Added `benchmark/requirements.txt` pinning the three versions the local baseline runs them under (numpy 2.5.3, safetensors 0.8.0, ml_dtypes 0.6.0; cp313 macOS arm64… | `1078c77` |
| AUD-027 | S2 | The merged audit work turned main's Markdown link check red: node_modules was scanned | DONE | `/node_modules/` joins the exclusion list in the link check, with the reason written next to it: installed dependencies are build output exactly like `/.build/`, and a… | `cda30a9` |
| AUD-028 | S1 | The Swift SAST scan never ran: CodeQL died before compiling a single file | DONE | Two changes on main. (1) `--disable-sandbox` on every extraction build: SwiftPM no longer spawns `sandbox-exec` at all. The manifest sandbox contains a hostile… | `f226863 7303e33` |

## Earlier items

None archived yet.
