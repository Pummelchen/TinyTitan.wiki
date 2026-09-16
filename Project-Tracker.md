<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

One page for everything that is *not* finished: planned work, work blocked on
hardware or disk, observations that were never explained, traps that have
already cost time once, and ideas parked for later.

This page is engineering-facing. The rest of the wiki describes TinyTitan as it
ships today; nothing here is a promise, a roadmap commitment, or a supported
feature. Every claim carries the measurement it came from, and anything
unmeasured says so.

**Current handover:** `docs/handover-tinytitan.md` in the checkout — the only one,
after the three earlier handovers were deleted on 2026-09-14 so nothing competes
with it. It starts with
the prompt for the next session, and carries the rules a gate or a harness has to
follow — installed-models-only verification, when a baseline can be captured, and
the launcher mandate for the benchmark scripts.

---

## 1. Recently closed

| | |
| --- | --- |
| **The ANE prefill track is closed: the sparse fold works, the gather was rejected, and Qwen 3.8 stays on the GPU** | **2026-09-15** (`bdbf064`, `2aef73b`, `3543976`). Written up in [ANE Prefill Research](ANE-Prefill-Research). **(1) The QSA fold shipped and is correct.** 3.8's full-attention layers choose keys with a sparse indexer, so a sidecar fed the causal mask attended to keys the model drops past 2,051 visible keys. The runtime now folds the indexer's compacted selection into the additive mask the graph already takes — no graph change — refuses a sidecar that does not record `selectionFolded`, and throws rather than attending densely when a chunk past the dense-exact window has no selection. Verified on **both widths**: the graph tracks an independent NumPy reference under a QSA-shaped mask to **0.47 %**, against **7.6 %** for the causal-only control; a 32-token greedy continuation is textually identical to the GPU; the causal arm's `prefill_logits` differ by 13.6–17.8 %, so the mask does reach the graph; and lowering the QSA budget 2,048 → 8 moves `L3_after` by 10.2 % (logits 69 %). Two checks that looked sufficient were not: the 32-token text also agreed with the *wrong* mask, and the folded/causal arms being bit-identical at `L3_after` was a property of the masks at the first attention layer, not a stale dump — the dumps are live (2B ANE-vs-GPU 0.94 %). **(2) Measured, the ANE loses on this model: 0.72× at 4-bit and 0.87× at 8-bit** (`v5.6-ane-38-{4,8}bit.json`). Two causes, both measured: the GPU path already gathers ~2,051 keys while the ANE scores the whole context and masks the rest (~4× the arithmetic, widening with context), and per-variant setup dominates — one variant loads in **6.7 s (`h0`) / 13.6 s (`h4096`) / 37.5 s (`h8192`)** against the ~0.5 s the runtime's note records for the 35B, so the 24 variants a 4,333-token prompt visits cost ~245 s against a ~185 s prefill. The load tracks the score arena and **not** package composition (h0 loads in 6.68 s alone, 6.94 s beside `h4096`, 6.84 s beside a variant that cannot load). **(3) The gather-graph variant was sized and rejected** (`docs/ane-gather-graph-sizing.md`, `benchmark/ane_gather_probe.py`): a gathered key must be materialised once per query that selects it, so the graph holds `heads × chunk × budget × headDim` — **64× the dense score matrix, 103 GB at chunk 4,096**. The ANE *accepts* it (9–12 ops assigned), so it is cost, not support: **5.70× slower** at chunk 32, its prediction **fails** at chunk 64 (1.6 GB gathered), and the load is worse (1.4×/20×). **(4) `aneCompileVerified` now means what it says.** Three layers replaced "no error text appeared": compile markers, a load check, and a `MLComputePlan` assignment check (the refused 3.8 `h12288` measures **0 of 173** operations on the Neural Engine against 64–74 for healthy variants), the last running per variant because the plan reports only a package's default function. `--max-history 8192` (coverage 12,288) is the cap here; a larger sidecar now fails the export with exit 2 and writes nothing. **(5) The three open reports** (#7 the sidecar that failed ANE compilation, #8 the installer's arch-triple path, #9 the app's missing change-model control) were verified as true for the commits they named and already fixed on `main`; replied to and closed, and the workflow — verify, fix, test, verify again, audit, reply politely, close — is now recorded in `AGENTS.md` §Issues. Nothing was installed for 3.8: `tools/ane_sidecars.sh` skips the family, and the sidecars built to measure it were deleted, so the default path stays the fast one. **Re-open on** a cheaper per-variant specialisation (the term that dominates) or an attention implementation that need not materialise gathered keys — and run the probe first, because it takes minutes. |
| **Both per-request controls verified live: the thinking level, and the model itself** | **2026-09-14.** Two client-facing controls were checked against a running catalog server rather than read: `.build/release/TinyTitanServer --models-dir models --model qwen3.5-2b_4-Bit --port 8099` over the dense 2B/4B installs. **(1) The thinking level switches per request, in every direction, on all three surfaces.** With the server started `--reasoning off`, `chat_template_kwargs.enable_thinking: true` produced 48 reasoning tokens and 138 characters of `reasoning_content`; with `--reasoning on`, both `enable_thinking: false` and a top-level `reasoning_effort: "off"` produced **0**, and a later turn turned it back on — so a session switches both ways mid-conversation. The Messages API matched through `thinking`: `disabled` → 0 thinking characters, `adaptive` → the server default (219), a valid `enabled` budget (8000 under `max_tokens` 9000) → 657, and a budget at or above `max_tokens` stayed the 400 Anthropic's own rule demands. The Responses API honoured `reasoning: {effort: "off"}` (0) and its default (64). A level the model does not render is **mapped and logged, never refused**: `reasoning_effort: "xhigh"` on a binary-thinking model logged `reasoning level 'xhigh' is not supported by this model; applied on instead (supports: off, on)` and answered 200. **(2) The resident model changes when a request names a different one.** `GET /v1/models` listed 16 ids — 10 installs plus `<id>@cpu` for the six dense ones — in the OpenAI shape and, with `anthropic-version`, the Anthropic shape. A request naming another install made the server log `model unloaded qwen3.5-2b_4-Bit to load qwen3.5-4b_4-Bit`, load it and answer: **2.7 s** cold for the 4B, **5.1 s** for its `@cpu` alias, **1.5 s** for a `-fast` switch, and the same behaviour from Chat Completions, Responses and Messages alike (`Chat.swift:24`, `Responses.swift:65`, `Anthropic.swift:91` all resolve through `servedModel(named:)`). An unknown name is refused per surface (`model_not_found` / `not_found_error`), and `GET /v1/models/{id}` answers for a non-resident model **without loading it**. **Two documents were wrong about this and are fixed:** `docs/server-api.md` §"The model name" said a request must name the served model and that `GET /v1/models` lists the `-fast` alias — neither holds in catalog mode, and `-fast` is accepted but not listed — and this wiki listed "model switching" as unsupported at the top of the same page that documents `--models-dir` serving every installed model. One deviation is documented rather than fixed: a response to a `-fast` request reports the base id in its `model` field. |
| **The harness route is generated without a checkout, and the thread-sanitizer report has a first triage** | **2026-09-14** (`2d9daa9`). `plugins/dsh-tinytitan/src/generate.js` is the fallback the catalogue case needed: it discovers a `TinyTitanServer` (explicit `serverBinary` → `TINYTITAN_SERVER` → `PATH` → `~/Applications/TinyTitan.app/Contents/MacOS/…` → the checkout's release build), discovers `models/` (explicit `modelsDir` → `TINYTITAN_MODELS_DIR` → `<repoRoot>/models`), runs `--catalog` — which loads no model, so it is safe at every boot — and writes the same block and the same line-based settings surgery as the shell tool. The shell tool stays authoritative wherever it exists, so a checkout user still has one implementation; `selfContained: true` forces the built-in one. **It is pinned, not trusted:** `test/generate.test.js` compares `generateBlock` against `tools/dsh_route.sh --print` **byte-for-byte** on the real catalog and on a synthetic one (mixed backends, re-sorted levels, odd `thinking` shapes), and covers CRLF normalisation (the shell reads through Python's universal newlines), the missing-settings refusal, both discovery orders and the fallback wiring. Plugin suite **34 tests, 0 skipped**; `benchmark/test_dsh_route.py` 11. One deliberate difference from the shell tool: a refresh that would change nothing writes nothing and makes no backup, so a per-boot run does not pile up identical `.bak-*` files. **The `thread-sanitizer` CI failure was triaged to a hypothesis, not a verdict:** it reports a data race at `HTTPServerSupport.swift:106` in `SSEOutbox.next()` (write by a GCD worker, read by `UnsafeContinuation.resume` on the NIO loop, on the `SSEOutbox` allocated at `HTTPServerHandler+Responses.swift:107`), but that class's state is **fully lock-guarded**, the read frame is compiler-generated/NIO, and it **does not reproduce locally** — a targeted `--filter ResponsesAPIHTTPTests` run (9 tests) and the **full** instrumented suite (`swift test --no-parallel --sanitize=thread`, 1523 tests in 234 suites, 392 s, exit 0) are both clean on this M3 — and CI splits too: the same job **failed on `6f469e1` and passed on `a1ad1be`**, which changes only `docs/release-notes-v5.5.md`. The report is therefore **intermittent**, which is what a real race looks like and also what a continuation artifact looks like; open in planned work. |
| **5.5 is published, and the rename's loose ends are tied** **2026-09-14** (`v5.5`, `a1ad1be`). The first release under the project's own name, cut and published from tag `v5.5` — [release](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.5), `tinytitan-5.5-macos-arm64.tar.gz` (26,094,346 bytes, sha256 `1e6f10bb…`), six executables plus the `.bundle` resources. Gates on the tagged commit: four lint gates clean (2059 scanned), **1523 tests in 234 suites** (119.5 s), a warning-free clean scratch build (105 s), and **all ten installed golden baselines byte-identical** (`katcoder-4/8`, `qwen38-4/8`, `qwen35-{2b,4b,9b}-{4,8}`). The six pruned MoE targets (`ornith-4/8`, `qwen36-4/8`, `agentworld-4/8`) are reported **not checked** and are named in the release notes; nothing was fetched to change that, and the notes' digest matches the uploaded `.sha256` exactly. Note the dry run's archive was 26,093,424 bytes and the published one 26,094,346 — the same class of difference the `ARCHIVE_BYTES_PENDING` placeholder exists for. **Three loose ends from the rename, all closed here:** (1) **all eleven install receipts were invalid** — each bound the absolute path `/Users/andreborchert/Downloads/NVMAI/models/…` while the checkout is `Downloads/TinyTitan`, so every install would have failed to load with `trusted receipt invalid: model directory mismatch`; re-issued in place with `--verify-install` (461 GB re-hashed, **no re-download**), then a real generation on `qwen3.5_2B_4Bit` proved it (` Paris`, 48.6 tok/s). (2) The DSH `web` profile still depended on the deleted `file:/Users/andreborchert/Downloads/NVMAI/plugins/dsh-nvmai`; re-installed as `dsh-tinytitan` from this checkout, which refreshed the route to provider `tinytitan` (10 served models), generated the `tinytitan` preset, re-pointed the `qwen38` preset's compaction row at `dsh-tinytitan/backend`, and removed the stale `nvmai` preset. (3) `~/.dsh/settings.yaml` still carried hand-written `NVMAI` comments and an orphaned generated header; both removed. **Two defects were found by working it:** `tools/dsh_route.sh --write` left its own three-line generated header above the section it replaced, so a refresh — and the bundle does one at **every harness boot** — added three stale comment lines each time (`generated_header()` strips them now, a rewrite is byte-identical, `benchmark/test_dsh_route.py` pins it); and the plugin README claimed nineteen tests where the suite runs twenty. **One trap the rename left cost a dry run:** `.build/arm64-apple-macosx/debug` was still compiled against the old absolute path (7,312 files named it), so `swift test` died on `precompiled file …_Builtin_stdbool….pcm was compiled with module cache path '/Users/andreborchert/Downloads/NVMAI/…'` and **no test ever ran** — `release.sh` reports that as `swift test did not report a passing run`. The release build was already correct (rebuilt after the rename); only the debug half was stale. Removing that tree and rebuilding it gave the 1523 tests above. |
| **The project is TinyTitan** | **2026-09-14** (`d9313b9`). NVMAI is renamed everywhere a name is a name: the package, all 28 SwiftPM targets and their 581 paths (`sources/TinyTitan*`, `tests/TinyTitan*`), the executables (`TinyTitanServer`, `TinyTitanMac`, `TinyTitanCLI`, `TinyTitanRepack`, `TinyTitanDecodeService`, `TinyTitanBench`), the environment variables (`TINYTITAN_PORT`, `TINYTITAN_MODELS_DIR`, `TINYTITAN_CLIENTS`, …), the launcher and benchmark scripts, the DeepSeek Harness bundle (`plugins/dsh-tinytitan/`), the docs, the wiki and the website sources — 513 tracked files' contents and 581 moved paths, by one mechanical rule (`NVMAI_` → `TINYTITAN_`, `NVMAI` → `TinyTitan`, `nvmai` → `tinytitan`). **Deliberately not renamed:** `docs/release-notes-v5.0` … `v5.4` and this wiki's Changelog entries, which describe releases published under the old name (the Changelog carries a one-line note at the top saying so, and its links still resolve because GitHub redirects a renamed repository). **Two things the mechanical pass could not do:** the wordmarks in `assets/wordmark.svg` and the slogans split the name across two coloured spans, so `NVMAI` never appeared as one string — they now read `Tiny` (cyan) + `Titan` (orange) with the canvas widened from 132 to 176 and 660 to 700 so the longer name is not clipped; and the app icon is now the project's brand image rather than a wordmark drawn from text, stored as `assets/tinytitan-hero.png` with `tools/make_app_icon.py` clipping it to the macOS rounded square so the committed PNG stays reproducible. The README, this wiki's Home and the tracker lead with the same image. The GitHub repository is renamed to `Pummelchen/TinyTitan` and the git remotes updated. Verified after the rename: release build clean, four lint gates clean (2059 scanned), **1523 tests in 234 suites**, Markdown link gate clean (81 local links). **Carried forward:** the DeepSeek Harness bundle installed under `~/.dsh` still refers to `dsh-nvmai` (and its `file:` dependency points at a checkout whose folder is about to be renamed), so it has to be re-installed and its `llm-pi-ai` route regenerated under the new name — that work is held, not done. |
| **Structured output is enforced by a grammar over the sampler** | **2026-09-14** (`6b33000`). `response_format`, the Responses `text.format` and the Messages `output_config.format` were refused by name, and the reason was honest — the decoder had no grammar constraint, so a "JSON mode" that answered prose would be a client-visible lie. This makes the constraint real: a request that names a JSON format compiles into a byte-level grammar and masks the sampler on both engines, so every token is drawn from the set that keeps the document inside the schema. The schema picks nothing; it removes what is forbidden, and among the remaining tokens the model's distribution still decides. `JSONGrammar` is a pushdown automaton for JSON with a schema node at the current value that answers *is this byte string legal* and *can the document still be finished* — the second matters because a comma after the last allowed key is legal JSON that leads nowhere, and offering it would let the model walk into a state with no legal token. `JSONSchemaNode` compiles the subset (`type`, `properties`, `required`, `additionalProperties`, `items`, `enum`/`const`, annotations ignored) and refuses everything else by name at request time — `$ref`, `anyOf`, `pattern`, `minimum`, tuple `items`, … — because accepting a constraint and not enforcing it is worse than refusing it; unsatisfiable shapes (`false`, a `required` name not in `properties` while `additionalProperties: false`, enum values that prefix one another) are refused with the reason. `JSONTokenTable` is the vocabulary as bytes, built once per resident model; special tokens carry no bytes and are never allowed, since emitting one advances the document by nothing. `JSONConstraint` holds one generation's document state and caches the mask per position. The mask is written where the repetition penalty already was — a host-side pass over the shared logits buffer before the softcap+softmax front-end, on the GPU and CPU paths alike — with a disallowed logit set to the most negative FP16 value, which the softcap folds to exactly `-softcap`, strictly below anything a finite logit produces. With no format named, `GenerationConfig.constraint` is nil and generation is byte-identical, which the golden baseline re-checks. **Three findings from testing it, all fixed here:** (1) the validator's `withModel`/`withWorkspace`/`replacingMessages` rebuilt `ValidatedChatRequest` field by field and silently dropped `jsonSchema`, so requests validated as JSON and generated free text — they now go through one `copy` that carries every field it does not change; (2) whitespace is legal everywhere in JSON, which means legal forever — with a `{"type":"boolean"}` schema and a prompt that did not prime JSON the dense 2B emitted 32 whitespace tokens and stopped on `length`, so one whitespace-only token between structural tokens is allowed and a second in a row is not (pretty-printing survives, an indent being one token); (3) MTP drafts ahead of the sampler and the fused greedy head never writes the logits a mask would edit, so both are refused explicitly for a constrained request and the server skips MTP. Thinking is off for a constrained request — the grammar constrains every token, so a thought would have to be part of the document — and the validator records a reasoning note rather than ignoring the level the client asked for. Verified: 27 unit tests over the grammar, compiler, token sets and whitespace rule; a loop-level test that runs the real sampler over a scripted distribution which *prefers* a forbidden token and asserts the document that comes out, with the same script and no constraint as the control; 10 server tests over the three spellings, the refusals and the thinking-off rule; release build clean, four lint gates clean (2059 scanned), **1523 tests in 234 suites**, Markdown link gate clean (81 links), golden byte-identical on `qwen35-2b-4`. On a real install (`models/qwen3.5_2B_4Bit`, GPU and `--cpu`): `{"type":"boolean"}` → `false`, `{"enum":["HELLO"]}` → `"HELLO"`, `{"type":"json_object"}` → `{"name": "red", "hex": "#FF0000"}`, a required/properties schema → only the declared keys, and the same contract through `/v1/messages` and `/v1/responses`. What it does **not** claim: a response truncated by `max_tokens` is a truncated document, and content correctness is still the model's. |
| **Thinking on the Messages API is the request's own** | **2026-09-14** (`a8e7e65`). The Anthropic surface was the last place thinking was fixed at load time: `validateThinking` accepted `adaptive` whatever the server ran, refused `enabled` unless the server had been started with `--thinking on` (answering "restart with `--thinking on`"), and read `disabled` as a no-op — so a Claude Code session on a server started thinking on could not turn it off for its summarization turn, which is exactly the case `chat_template_kwargs.enable_thinking` was added for on the OpenAI side. `requestedThinking` replaces it: `disabled` is a real off, `adaptive` stays nil (Claude Code sends it every turn to mean "you decide"), and `enabled` maps Anthropic's `budget_tokens` onto the ladder the OpenAI path already uses — under 4k `low`, under 16k `medium`, else `xhigh`, the boundaries being Claude Code's own published budgets — while Anthropic's budget rules stay refusals (required, at least 1024, below `max_tokens`), because a budget outside them is a malformed request rather than a mapping choice this server could make. The dead `profile` parameter came off `chatRequest` and `chatRequest(counting:)` with it: it existed only so that refusal could read the loaded mode, and the validator already receives the profile at the call site and is what maps a level onto what the served model renders. Verified with teeth — two mapper tests pin the three budgets, `adaptive` and `disabled`, and an HTTP-level test starts a Qwen3.8-Flash-Next server loaded at `low` and drives `/v1/messages` three ways (no block keeps `low`, an enabled 32k budget gets `xhigh`, `disabled` gets off), asserting what the **backend** was handed rather than what the mapper returned; each fails with the mapping reverted (7 and 2 expectations). Two documents had drifted and were corrected: `docs/server-api.md` still said the thoughts are "not on the Messages API", which the response builder had already stopped being true of — it emits `thinking` blocks signed with the empty string, an Anthropic signature being an attestation this server cannot produce — and this wiki's own endpoint table did not list `/v1/messages` or `/v1/messages/count_tokens` at all. Full battery: release build clean, four lint gates clean, **1482 tests in 228 suites**, golden byte-identical on `qwen35-2b-4`. |
| **Chat Completions: a JSON-mode request is refused, and `parallel_tool_calls` is accepted** | **2026-09-14.** Two doc/code mismatches found by auditing the surface against the other two. `docs/server-api.md` claimed `response_format` was refused, but the chat request never decoded it, so a client asking for JSON mode got HTTP 200 with unconstrained prose — the one failure mode worse than a 400. The same paragraph described `parallel_tool_calls: false` as "echoed and not enforced", which was true on Responses (it drops the field when mapping and echoes it in the object) but a hard `unsupported_value` 400 on Chat Completions. The chat surface now decodes `response_format` and refuses a **named** format other than `text` — mirroring the Responses rule for `text.format`, so `{"type": "text"}` (the API's own default) and an unrecognized shape are still accepted — and `parallel_tool_calls` is accepted on either value with no enforcement, because the decoder emits the calls the model produces and refusing the field breaks every client that sends it defensively (the OpenAI SDKs default it, Codex sends `false` on every turn) for a preference it cannot verify. Three tests, each shown failing with the behaviour reverted (that run: 3 failures, and the plain-text case passing either way as it must). Full battery: release build clean, four lint gates clean, **1480 tests in 228 suites**, golden byte-identical on `qwen35-2b-4`. |
| **DeepSeek Harness: a route writer, a thin bundle, and two upstream asks** | **2026-09-14.** Three follow-ups from the native-route migration, none of which needed an adapter. **(1)** `tools/dsh_route.sh` generates the `llm-pi-ai` block from the server's own catalog — served ids, each template's thinking ladder, and the three traps that are easy to get wrong by hand (`thinkingFormat: chat-template`, the keyless-route auth header, `streamIdleTimeoutMs`) — and `--write` replaces just that section of `~/.dsh/settings.yaml` after a timestamped backup, line-based so the person's comments survive. A binary-thinking family's `on` is offered as `medium: on` with the wire value `on`, because pi-ai's own level vocabulary has no `on`; the generated block parses and DSH accepted the same shape by hand. 10 tests (`benchmark/test_dsh_route.py`), including the settings surgery and both refusal paths. **(2)** `plugins/dsh-tinytitan/` is the *thin* harness bundle the earlier analysis argued for, not a re-creation of the removed plugin: it runs the writer at boot (finding this checkout from the profile's own `file:` dependency, because a `file:` install is a hardlinked copy whose `import.meta.url` no longer points here) and generates/adopts a compaction preset whose backend forces `reasoningEffort: "off"` for the auxiliary calls. It does that by handing the engine a context that overrides exactly `llm.stream` — the one member `dsh-compaction-basic`'s summariser reads — so the instruction, checkpoint envelope, pricing and retry policy all stay the engine's, and a harness upgrade cannot desynchronise a copied implementation. 20 `node --test` tests; verified end to end from the *installed* copy against a temporary DSH home: route refreshed from the real catalog, the `tinytitan` preset generated, the current default preset's stock compaction row adopted with a backup, and `agent-presets.default` left alone. Installed into the `web` profile. **(3)** `docs/dsh-upstream-asks.md` carries the two asks that would make (2) unnecessary: honour `purpose` when a call names no reasoning level (`dsh-compaction-basic` and `dsh-session-title-llm` mark it, `dsh-llm` fills the route default instead, while the first-party DeepSeek adapter already disables thinking for titles and marks compaction), and map pi-ai's `reasoning` into `reasoningTokens` in `dsh-llm-pi-ai`'s `mapUsage`. Upstream has issues disabled and discussions enabled, so both are written to post there. |
| **Claude Code and Zed are installed, and one list names the clients** | **2026-09-14.** The launcher offered six client choices and the coder harness four, maintained separately: Claude Code was in the harness but not installed on this machine (so the coder round kept skipping it), and Zed — an *editor*, whose CLI only opens windows, diffs files and pipes stdin — was in the launcher and nowhere in the harness. `TINYTITAN_CLIENTS` in `tools/tinytitan_models.sh` is now the one list, as `id\|label\|kind\|binaries` entries: the launcher builds its menu, its labels, its `--client` validation and its binary search from it (its `--help` line is filled from it too, so the help cannot name a client the launcher refuses), and `benchmark/coder_cli_benchmark.py` reads the same array for `--clients`, `client_binaries()`, the versions it records and the new `--round clients`. Four entries are `coder` clients — `codex`, `claude`, `qwen`, `opencode` — and `zed` is `editor`: `--clients zed` is refused with a pointer to `--round clients`, which checks every client's wiring **without loading a model** (binary, version, the launcher's own setup line, and the config this harness writes for it). Installed here: Claude Code **2.1.270** (npm; npm 12 blocks install scripts by default, so the postinstall that fetches the native binary needs `--allow-scripts=@anthropic-ai/claude-code`), Codex 0.154.0, Qwen Code 0.23.3, OpenCode 1.18.30, Zed 1.19.2. `benchmark/test_coder_clients.py` (9 tests) pins the catalogue to both consumers, including that every coder client has a command builder. The coder round also gained the dense Qwen 3.5 installs (`qwen35-2b/4b/9b`): their second-long prefills are what make a *client* check cheap, and `--round features` refuses them by name because they have no routed experts. |
| **The Chat Completions surface serves the `developer` role as `system`** | **2026-09-14.** Found by pointing a harness at the server rather than by reading it: a `developer` message — the OpenAI role that replaced `system` — was parsed and validated as leading guidance (`OpenAIModels.swift:836`) and then handed to the chat template as its own raw value, and every template this project ships defines only `system`/`user`/`assistant`/`tool`, so the template's `raise_exception('Unexpected message role.')` surfaced as HTTP 500 `internal_error`. Reproduced twice, first from a real pi-ai route — which auto-detects a custom URL as OpenAI and sends `developer` only once the model reasons — then with `curl` beside a `system` control that answered 200. `GFTokenizer.Role.templateRole` now renders `developer` as `system`, in both prompt paths (the manual ChatML renderer and the Jinja tool path), so the protocol model keeps the role it was given while the prompt gets the turn it stands for; a leading `developer` message also takes the effort instruction into itself instead of getting a synthetic system block in front of it. Three tests with teeth, each shown failing with the mapping removed: the manual render, the Jinja render, and the Qwen3.8 effort fold — `swift test --filter 'ChatMLTemplateTests\|Qwen38TemplateTests'` goes from 26 passed to 4 failures without it. **What this does not fix:** the Responses surface still merges `developer` items into the leading system message, which is the same turn by a different road, and `docs/server-api.md` no longer claims a 500. |
| **The launcher offers only installs that are under `models/`** | **2026-09-14.** The server's own catalog is per-install already, but the *fallback* list — used when the built server binary, `python3` or a readable catalog is missing, and reachable through `TINYTITAN_CATALOG_JSON` pointed at an older build — was the built-in table: it offered every supported family at both widths with a `(not installed)` note, its default was Ornith 1.5 8-bit, which this checkout does not have, and it did not list the dense installs at all (with a special error explaining why). The menu is what someone is about to load, so a model or a width that is not on disk is no longer a choice: `tinytitan_static_catalog` checks each install directory and lists only what is there, `tinytitan_catalog_keep_installed` applies the same check to the catalog path so a stale `TINYTITAN_CATALOG_JSON` cannot resurface a deleted install, the families and widths left out are named in one line (`Supported but not installed here: …`), an empty `models/` is a hard error with the install runbook instead of a menu, and asking for a width that is not installed answers with the widths that are. Verified: a symlink subset holding only `qwen3.8-flash-next_125B_A6B_4Bit` offers exactly one entry and refuses `--bits 8` with `installed here: 4-bit`; a dense-only directory offers the 9B 4-bit and its engine question; an empty directory exits 2. Filtering also required the fallback's entries to be truthful: each key now carries its family's real name (`qwen36`, `qwen38flash`, `qwen3_5_dense` — the engine message used to print the launcher key) and its engines and thinking levels, and `TINYTITAN_MODELS_DIR` is the test seam. |
| **The launcher warns in red above 40% of physical memory, and starts anyway** | **2026-09-14.** The expert cache is wired and cannot be paged out, so it is not the only resident claim: the dense weights, the KV cache, the prompt cache, macOS and whatever else the person is running all have to fit beside it. The runtime holds the *derived* budget to half of physical memory (`RuntimeConfiguration.affordableExpertCacheBudget` = `min(profile, physicalMemory / 2)`), but an explicit `--ram-budget` is taken verbatim (`ServerInference.swift:671`) — and the launcher's menu offered 16 and 32 GB on any Mac, while the README's own example passed `--ram 16` on the 24 GB machine whose Qwen 3.8 profile row is 12 GiB. Measured on that Mac with `qwen3.8-flash-next_4-Bit` at the shipped default: server RSS **14.72 GB** and system-wide memory **11% free**, which is what glitches CoreAudio — so the launcher's own rule was then tightened from half to **40%** of `hw.memsize` (floored to whole GB: 3 on an 8 GB Mac, 6 on 16, 9 on 24, 12 on 32, 25 on 64). When `--ram` or the interactive choice crosses that line the launcher warns — bold red on a terminal, plain under `NO_COLOR`, `TERM=dumb` or a pipe — naming system instability, heavy swapping that stalls other apps, and slower generation, then `Starting anyway with N GB, because you asked for it`; the choice is kept, the summary line reads `N GB (your choice; over 40% of this Mac's RAM)`, and the banner repeats the warning before the model starts. The default path keeps the install's measured profile (the runtime's own half-of-memory clamp still applies there), and its note now says `40% of this Mac is N GB` so the recommendation is visible without pretending the default is bounded by it. An unreadable physical size means no rule and no warning rather than an invented one, and the CPU path is untouched. `benchmark/test_launcher_ram.py` pins the arithmetic and both sides of the boundary (5 tests: the rule per machine size, 9 GB silent and 10 GB warned on 24 GiB with `--ram-budget` kept, the default path silent, an unreadable size rule-free). **What this does not fix:** on a 24 GB Mac the default still lands at 12 GB, so this line is not the lever for that machine's audio pressure — a lower `--ram` (9 or 8) is, and the wiring gap below is the other half of it. |
| **DeepSeek Harness reaches TinyTitan natively; the QoL plugin is gone** | **2026-09-14.** The `dsh-qwen38-local-qol` bundle existed because the harness had no adapter for the local line: per-request thinking budgets, a compaction path that forces thinking off, and a settings tab. The server-side piece it depended on — `chat_template_kwargs.enable_thinking` — landed in `0739ccf`, so the harness's own `llm-pi-ai` route now covers the wire: `thinkingFormat: chat-template` puts `enable_thinking` and `reasoning_effort` inside `chat_template_kwargs` (pi-ai's `qwen` format sends the switch top-level, where TinyTitan ignores it), and `compat.supportsDeveloperRole: false` was needed then because the Qwen template rejected the `developer` role pi-ai sends once a model reasons — optional now that the server renders that role as `system` (see the row above, added the same day). Verified on `qwen3.8-flash-next_4-Bit` loaded with thinking off: a direct wire probe (kwargs off ⇒ 0 reasoning characters and `reasoning_tokens: 0`; kwargs on at `medium`/`xhigh` ⇒ 25/33 reasoning tokens), then three `dsh --profile headless` turns — thinking off, thinking on per request against a server loaded off, and the route served from `$DSH_HOME/settings.yaml` — each answering exactly the asked string with the thoughts streamed as reasoning. The plugin was then removed from `~/.dsh/profiles/web/package.json` and the generated `qwen38` preset's compaction row replaced with the stock `@deepseek-ai/dsh-compaction-basic` at `maxTokens: 32768`. One plugin behavior has no native equivalent and stays open: `compaction-basic` sends `purpose: 'compaction'` but names no effort, and `dsh-llm` fills in the route's `reasoning` default, so auxiliary calls think unless that default is `off`. Also measured: `dsh-llm-pi-ai`'s `mapUsage` folds pi-ai's `reasoning` count into `outputTokens`, so the harness meter carries no separate `reasoningTokens` on this route even though the server reports it. |
| **The six dense Qwen 3.5 installs now have golden baselines** | **2026-09-14** (`a5b9ae2`). They were the one supported shape a release never verified: `benchmark/golden/` held ten files, all for the MoE families, so the dense 2B/4B/9B had no target at all and were declared in `NON_GOLDEN_INSTALLS` because there was nothing to check them against. Found by the new coverage guard on its first real dry run. All six were captured while the installs were present — targets `qwen35-{2b,4b,9b}-{4,8}`, each re-checked byte-identical, each answer 400–425 characters of coherent prose rather than an empty capture — and the six left `NON_GOLDEN_INSTALLS`, which now holds only the MTP sidecar. The gate checks **ten** baselines here (four MoE plus six dense) and reports the six absent families as not checked, unchanged. Recorded with it: a baseline can only be captured while its model is installed, so the checked set moves with whatever is in `models/`, and a stored baseline is never deleted because its model is currently absent. |
| **The release gate verifies only what is installed, and never fetches a model** | **2026-09-14** (`c35d17d`, `b1b89bf`, `774f455`, `759da43`, `df12310`, released as **5.4**). `models/` is kept below the full supported set on purpose, so `tools/release.sh` now says what it could not check instead of skipping in silence: it prints every golden target absent from `models/` (and every explicit skip), `--publish` refuses to publish unless the release notes name all of them, an installed model that no `check_golden` line covers is a hard error unless declared in `NON_GOLDEN_INSTALLS` with a reason, and the phase fingerprints the install set under
`models/` before and after — every top-level entry by name, type, size and mtime,
plus every receipt's bytes — and fails if any of it changed, so a gate can no
longer install, remove or rewrite a model to pass. **Two defects were found by testing the new logic rather than trusting it:** target names were being recorded as the bare `4`/`8` alias, which would have made the notes check match almost anything (now `ornith-4`/`ornith-8`); and the first real dry run failed on `models/qwen3.5_2B_4Bit` because **the six dense installs have no stored baseline at all**, so the guard could not tell them from a forgotten model — which is how that gap surfaced (see planned work). A focused harness extracts the real block from `release.sh` and exercises the absence, coverage, immutability, skip and empty-`models/` cases. Documentation drift fixed in `AGENTS.md` (families, target layout, and the real default — `SupportedModelSource.default` is Ornith 1.5 **8-bit**, not 4-bit), `CONTRIBUTING.md` (four lint gates, the empty func-length ratchet) and `docs/adding-a-model.md`. The working copy was re-bound to `origin/main` (it had no `.git` at all), strays removed, and the wiki clone returned to `.qwen/wiki`. **All three open issues closed**: #3 (KAT) and #4 (Python) with evidence, #5 by replacing the upstream fork's bird icon with an TinyTitan mark in the wordmark's own palette, reproducible via `tools/make_app_icon.py`. Verified on the cut: four lint gates clean (0 baselined, 0 new, 2012 scanned), **1470 tests in 228 suites passed** (119.5 s), a warning-free release build, all four installed goldens byte-identical (`qwen38-4`, `qwen38-8`, `katcoder-4`, `katcoder-8`), and CI's Markdown link gate clean (77 links). |
| **A model that thinks with the switch off no longer hides its answer** | **2026-09-11** (**C90**, found by the "Capital of Paris" matrix). With thinking off and no tool template, `StructuredAssistantDecoder.forGeneration` returned no decoder and the output streamed verbatim, on the reasoning that a prompt which closes the `<think>` block cannot produce a thought. Qwen AgentWorld 35B-A3B 8-bit disproves it: it opens a block of its own, so the scaffold arrived as `content`, `reasoning_content` stayed empty, and a client that caps `max_tokens` got a thinking transcript where it expected an answer. Every generation now runs a decoder -- the channel still comes from the prompt, so a generation that opens no marker is byte-identical -- and the CPU path gave up its separate per-token detokenization, because that decode skips exactly the marker text the split needs. `ServerCompletion.unrequestedReasoning` counts the characters and the server logs them, so the operator sees the switch was ignored instead of finding out from a truncated answer. Verified on the live server (`content: ''`, 477 characters in `reasoning_content`, log line present), and `tools/verify_cpu_models.sh` re-run on all four dense installs (`all continuations correct`) because the CPU text path changed. |
| **The dense Qwen 3.5 models on the GPU engine** | **2026-09-11** (S1a `066b364` … the port's own commit). Family `qwen3_5_dense` is implemented on the GPU path, so the six dense installs (2B/4B/9B at 4 and 8 bits) are **no longer CPU-only**: decode and prefill skip the router, the prefetch probe, the residency classification and the streamed routed FFN when a model has no routed experts, and the dense `gate/up/down` FFN rides the shared-expert stage. The engine is now a *choice* for these installs and is selected per request — `<id>@cpu` or `<id>@gpu` beside the bare id, which stays GPU. Acceptance was **logit equivalence against the CPU engine on the real install**, layer by layer, before the refusal was lifted; then the three oracle continuations, both byte-identical golden baselines, 1461 tests in 227 suites and a clean lint. The port's real cost was not the FFN stage but five load- and dispatch-path assumptions that had never run without a mixture (**C85**–**C89**), the worst being `k_proj`/`v_proj` read through the attention slot's 4-bit kernel while the install stores them at 8 — a plausible-looking wrong attention output rather than an error. |
| **The CPU models' engine, and their thinking levels** | **2026-09-11; the CPU-only part superseded the same day** (see the row above). The dense Qwen 3.5 2B/4B/9B (4- and 8-bit) ran **CPU-only** at the time -- the GPU runtime refused their family `qwen3_5_dense` by name -- so the launcher states the engine instead of leaving it to a column, `--engine cpu|gpu` asserts it and refuses the other with the family as the reason, and the RAM/KV/context/YaRN steps are skipped and reported rather than silently ignored for them. Their thinking levels are exactly `off|on` (the binary `enable_thinking` switch), now shown in the model list and asked with `off` first. Two server bugs surfaced while verifying that: **C82**, both thinking-switch paths handed `GFTokenizer.load(from:)` a model directory, so any `reasoning_effort` change on an installed CPU model was an HTTP 500 (`configurationMissing("tokenizer.json")`), and **C83**, a single-model `--cpu` server could not open an installed dense model at all, failing with a raw Cocoa `config.json` error. Both fixed, both with teeth. |
| **Swift language standard enforced** | **2026-09-11** (`6bcd298`). The tree was already Swift 6.3.3 / tools-6.3 / Swift 6 language mode, but the three remaining upcoming features the tree is clean under were only *measured*, never enabled. `Package.swift` now declares `tinytitanLanguageStandard` once and applies it to all 28 targets: `InferIsolatedConformances` (0 diagnostics), `ImmutableWeakCaptures` (0) and `MemberImportVisibility` (12 files that used a module's members without importing it -- TinyTitan in five, NIOCore in four, Metal in two, Tokenizers in two). `ExistentialAny` (63 errors / 32,332 warnings), `InternalImportsByDefault` (918 errors) and `NonisolatedNonsendingByDefault` (79 errors plus a semantics change) are recorded as deliberate, with their cost, in `docs/swift-language-standard.md`. Verified with the flags from the manifest: build 0/0, lint clean, 1458 tests, golden baseline byte-identical. |
| **Structure pass: oversized files split, naming made uniform, warnings cleared** | **2026-09-11**. `HTTPServer.swift` (2,599 lines: an actor, a 2,111-line handler and five support types) is now eight files, the largest 604 lines. The bench went 1,153 → 3 files, `Model.swift` 1,472 → 878 + a 608-line loading file, `PreadExpertStreamer.swift` 1,590 → 1,391 + its 217 lines of value types. Two files named `main.swift` while holding `@main` are named after their type now — that layout stops compiling the moment a second file joins the target, which is how `TinyTitanBench` was caught — and the runtime's test target moved from `tests/TinyTitan/Core` to `tests/TinyTitan` so the test tree mirrors the source tree. Eight compiler warnings were fixed, including a `defer` inside an `if` in `ContinuityDemo` that deleted its scratch directory *before* the journal was written to it. Layout, conventions and the file-size policy: `docs/repository-layout.md`. |
| **Deep audit of the whole tree** | **83 code findings fixed, plus 8 false documents, 2026-09-11** (`fe46e82` … `5fcdd66`). **No finding is open; both golden baselines pass; the fused HC path is verified on the real model.** Seven read-only passes over every module, then verification of each finding against the source before any fix — a subagent's word is not evidence. The worst was an out-of-bounds router write on **Qwen3.8-Flash-Next** (a 512-expert model against a 256-float scratch, non-faulting only because driver allocations are page-granular), followed by a prompt-cache restore that left the sparse indexer holding the previous conversation's pooled keys — silently wrong output on a pinned model. Full register, with the 3 a reading disproved and nothing open or unconfirmed: `docs/audit-2026-09-11-findings.md`. |
| **Dense Qwen 3.5 models are `.gturbo` installs** | **Fixed 2026-09-11** (`abe78a0`). All six — 2B/4B/9B at 4-bit and 8-bit — repack byte-identically and now match their snapshots' logits exactly through the CPU engine, with manifests and receipts. The blocker was the writer dropping the source's per-tensor widths, not the reader; a 4-bit build's 8-bit embedding and K/V were being dequantized as 4-bit. |
| **Qwen 3.5 2B / 4B / 9B installable** | **Fixed 2026-09-11** (`195eb3c`). The 9B is the vision-language build and does not tie its output head; both the converter and the CPU engine assumed it did. Verified end to end: 831 tensors, 6.10 GB at 4-bit, 9.52 GB at 8, answering on the CPU. |
| **`reasoning_effort` is no longer a 400** | **Fixed 2026-09-11** (`195eb3c`). A coding agent's level is mapped onto the nearest one the served model renders, the request is served, and the server logs what it applied. |
| **Eleven launcher scripts, now one** | **Fixed 2026-09-11** (`bb261d8`). `tools/server_launcher.sh` starts the server alone or with Codex, Claude Code, Qwen Code, OpenCode or Zed, and asks about the model, the thinking level and the RAM limit. |
| **Qwen3.8-Flash-Next from Qwen's bf16 original** | **Fixed 2026-09-01** (`1cc393a`). Answers correctly; warm decode 6.73 tok/s reproduces the published 6.82. |

### Post-publication audit of 5.4

**2026-09-14.** An independent read-only audit checked the released state item by
item — git/tag/Release alignment, the notes' digest against the uploaded
`.sha256`, the README rework, the new gate's logic, the wiki sync, the receipts'
path binding and the process table — and everything it checked passed. It then
found four things the lead had missed, which is the point of running it:

- **A stray installer lock** (`models/ornith-1.5_35B_A3B_8Bit.install.lock`,
  0 bytes) that was not there when the audit began. `InstallLock.acquire` is
  called **only** from `RemoteStreamingRepacker`, so an installer was invoked
  against a model the operator had deliberately deleted — not by this session,
  which only ever ran `--verify-install`. Measured: **no bytes were fetched** (no
  HF cache entry, no `.partial`, no directory; `models/` still 461 GB and 11
  installs), so it aborted before transferring. The lock is removed, and whoever
  reaches for a pruned model should read the "Verification uses only the
  installed models" rule first.
- **The immutability guard's scope was overstated.** `install_fingerprint` hashed
  only `verified-install.json`, so it caught a changed install *set*, not
  "`models/` changed at all" as the 5.4 notes and this page claimed — and the lock
  above is a live example it could not see. It now fingerprints every top-level
  entry by name, type, size and mtime as well, and the wording says exactly that.
  Proven: adding the lock changes the fingerprint by exactly one line.
- **A release note quoted the dry run's archive size.** `--publish` rebuilds from
  scratch, so the archive that shipped weighs 24,770,200 bytes while the notes
  said 24,770,128 — the same class of false claim as a stale digest, which the
  notes already guard with `SHA256_PENDING`. The size now has a placeholder too
  (`ARCHIVE_BYTES_PENDING`), `--publish` refuses to publish unless the notes carry
  the placeholder or the real value, and the published body was corrected in
  place.
- One `## New in 5.` callout survived for a while in a handover document; both
  it and the handover are gone now, and the rule stands: an announcement belongs
  in this Changelog, not in the README or a handover.

The lesson worth keeping: both defects that reached a dry run or a published
Release were **claims broader or more specific than the code** — a guard described
as covering more than it read, and a number copied from the wrong run. Both were
caught by testing the claim rather than trusting it.

### Code scanning never analysed the Swift runtime

**2026-09-14.** The repository's CodeQL *default setup* covered `actions`,
`c-cpp` and `python` — and not `swift`, which is **5.1 MB of the tree** against
0.8 MB of Python, 356 KB of Metal and 30 KB of C. The product is almost entirely
Swift, so the runtime has never been code-scanned since default setup was
configured on 2026-08-17. Open alerts were zero on both code scanning and
Dependabot, which is exactly why the gap was invisible: nothing was looking.

CodeQL does support Swift, so it is not a platform limit. Enabling it in default
setup was tried and does work — an analysis ran on `macos-26-arm64` and its
autobuild invoked `swift build` — but it was still compiling after 13 minutes,
and default setup runs on **every push**. That puts a 15–25 minute macOS job in
front of the compile, lint, test and link gates that actually block a merge, on
the same shared runner pool.

**Decision (the operator's):** Swift is analysed by an advanced-setup workflow
instead — `.github/workflows/codeql-swift.yml`, weekly (Mondays 04:17 UTC) and on
demand, on `macos-26`, with an explicit `swift build -c release` between `init`
and `analyze`, and deliberately **no** `push`/`pull_request` trigger. Default
setup keeps the other three languages.

**How to read the Actions tab honestly.** Every CI run for the 5.4 commits shows
`cancelled` with the jobs never started: the concurrency rule cancels the
previous push's run, and the last one was cancelled while queued. So **the
Actions CI workflow has not executed for any commit in this session**, and the
evidence behind the 5.4 release is local — the same gates were run on this
machine against the same tree (`swift build -c release` with 0 warnings,
`tools/lint.sh` clean, `swift test --no-parallel` 1470 tests in 228 suites, the
Markdown link check). That is weaker than a green CI run, and it is recorded as
such rather than presented as one.

### CI was red: the Metal RoPE was asserted bit-identical to a CPU reference

**2026-09-14.** The first CI run to actually execute in this repository for some
time failed on both jobs (`test` and `thread-sanitizer`), and it failed on one
test: `YaRNRoPETests.scalarKernelMatchesCPUAtExtendedPositions`, at the two
extended positions it exists to cover.

`#expect(actual == expected)` demanded **bit-identical** fp16 between a Metal
kernel and a CPU reference. Both evaluate `cos`/`sin` at about 145 radians —
position 524287 times that pair's inverse frequency — Metal through its fast
transcendentals and the reference through libm, so the argument reduction
differs. Measured on the GitHub `macos-26` runner: the largest differing
component was `0.3416` against `0.3247` (about 0.017 of full scale) at 524287 and
`0.3196` against `0.3071` at 1048575. On this M3 the same cases agree exactly,
which is why four local suite runs passed and CI did not.

Bit-exactness against a CPU reference is not a property of the kernel, and this
project already treats GPU-family numerics as machine-specific — the SCOPE note
in `tools/golden-baseline.sh` says a baseline is valid for one (machine, build,
model) triple, and `chunkedPrefillMatchesScalarYaRN` (two Metal paths, not Metal
against the CPU) stayed exact throughout.

**Fix:** the assertion bounds the worst component deviation at 2% of full scale
and names the index and value when it fails (`e4837c7`). It still catches a wrong
rotation — a swapped pair, a sign error or a wrong partial-rotary split moves a
component by O(full scale) — and **runtime numerics were not touched**, because
changing the kernel would invalidate the machine-bound golden baselines and needs
its own deliberate re-capture.

Worth carrying: a test that asserts bit-identity across a GPU/CPU boundary is a
latent CI failure that only shows up on hardware you do not develop on. The
suite is otherwise green on both machines.

### The CPU models: which engine, and which thinking levels

**2026-09-11.** The three dense Qwen 3.5 models -- 2B, 4B and 9B, each at 4 and
8 bits -- are the only CPU models this project ships, and the launcher treated
that as a fact to display rather than to explain.

**What is true, measured rather than assumed.** All six installs are `.gturbo`
with family `qwen3_5_dense`, and the runtime refuses that family on the GPU path
by name:

```
$ TinyTitanServer --model models/qwen3.5_2B_4Bit            # the GPU path
error: model declares family qwen3_5_dense, which this runtime does not implement
```

So they were **CPU-only** *at that point*, and there was no GPU option to offer
-- the engine was a property of the family, and the server routed on it. The
mirror is true of the 35B-A3B and 125B-A6B families, which the CPU engine does
not implement. **That part was superseded later the same day**: the dense family
is implemented on the GPU path now, and these installs are the one shape where
the engine is a per-request choice -- see
[the GPU port](#the-dense-qwen-35-models-on-the-gpu-engine) below. Everything
else in this section stands unchanged: the binary `off|on` thinking levels,
C82/C83, and what the launcher asks and reports.

Their thinking levels are **`off` and `on`**: `CPUModelFamily.qwen35Dense` carries
`reasoningControl == .binaryThinking`, the Qwen 3.5 template defines only the
binary `enable_thinking` switch, and the catalog advertises exactly that (the
Qwen3.8-Flash-Next family is the one with `off, low, medium, xhigh`). `off` is
the default and the first option, a client can switch it per request with
`reasoning_effort`, and the reasoning reaches it as `reasoning_content`.

**Two bugs came out of verifying that**, both in the server and both fixed:
**C82** -- the two paths that re-render a prompt for a switched thinking mode
handed `GFTokenizer.load(from:)` the *model directory*, which has no
`tokenizer.json` for a `.gturbo` install, so every thinking switch on an
installed CPU model was an HTTP 500 with
`HubClientError.configurationMissing("tokenizer.json")`; and **C83** -- a
single-model `--cpu` server could not open an installed dense model at all,
dying with a raw `NSCocoaErrorDomain` "config.json couldn't be opened" instead
of naming the family, which also meant the single-model form of CPU serving did
not work. Both have tests whose teeth are the production error verbatim.

**What the launcher does now.** The model list shows each install's engine and
its thinking levels; the choice is followed by the engine and the family that
decides it; `--engine cpu|gpu` asserts the engine and refuses the other with
that reason (`--engine gpu` on a dense model and `--engine cpu` on a 35B both
exit 2); a CPU model skips the expert-cache RAM question and `--ram`, `--kv`,
`--context` and `--yarn` are reported as not applying; the thinking question
names the binary switch, `off` first and default, with what each level does; an
`TINYTITAN_THINKING_MODE` the model cannot render is reported instead of silently
replaced; and the no-catalog fallback no longer calls an installed CPU model
"not installed" -- it names both ways to start one. Verification used the new
`TINYTITAN_LAUNCHER_ASSUME_TTY=1` seam, which answers the questions from a pipe
under `--dry-run`: the six dense installs and the GPU models were driven through
the interactive flow, and the flag refusals were checked by exit status.

### The dense Qwen 3.5 models on the GPU engine

**Asked for, designed and finished 2026-09-11.** The design and the step plan
are `docs/plan-dense-gpu-engine.md`; this is what it took and what verifies it.
The three dense models (2B/4B/9B at 4 and 8 bits) were CPU-only not by omission
but by refusal: the GPU path encoded the router, the prefetch probes, the
residency classification and the streamed routed FFN *unconditionally*,
clamping with `cfg.numExperts - 1` -- which is `-1` for a model with no experts.
Running dense tensors through that stage is the silent-fluent-nonsense failure
this project has shipped once before, so the refusal was correct until the stage
was made conditional.

**Why it was a port and not a rewrite.** Every structural feature the family
needs was already implemented and exercised by Ornith and Qwen 3.6: Gated-DeltaNet
linear attention, full attention every 4th layer (`fullAttentionLayerMask`),
partial RoPE 0.25 with NeoX subdim, the attention output gate, a dense
`gate/up/down` FFN, and a tied or separate LM head. The dense installs carry the
full geometry and per-tensor quantization. What was missing was the dense
*branch*: a tensor schema with the family's real names, a dense layer check, and
conditional stages.

**What the port changed.**

- **Schema and configuration.** A dense tensor schema (the LM head is
  `language_model.lm_head.weight` for the 9B, which does not tie), and
  `ArchConfig` now comes from the manifest's `arch` block
  (`ArchConfig.resolved(forFamily:directoryURL:)`), so the layer conventions are
  *required* rather than assumed -- GDN on the first layer, full attention every
  fourth, partial RoPE 0.25, the attention gate. A wrong convention is fluent
  nonsense, not a shape error, so it is read and checked.
- **The two stages.** Decode and prefill grew a dense branch that skips the
  router, the probes, the residency classification and the routed FFN entirely,
  and prefill grew `encodeDenseFFNPrefill` so the dense MLP runs through the
  shared-expert block and adds back through the residual.

**The one conceptual finding: a role is not a width.** Quantization overrides
are keyed by tensor *stem*, and they are not uniform within a role -- a dense
install's MLP is 4-bit while its `sharedExpert` slot says 8, and its
`k_proj`/`v_proj` are 8-bit while the rest of attention is 4. Validation resolved
those widths; the runner did not, so `k_proj`/`v_proj` were read through the
attention slot's 4-bit kernel: a plausible-looking wrong attention output rather
than an error (**C89**). The fix is the shape of the port -- widths resolve per
tensor stem, and the runtime builds **one affine dispatcher per width** the
model's roles need (`affineByWidth`), with each projection routed by its own
role width and the fused-qkv path taken only when both roles agree. The first
layer of a dense model is a Gated-DeltaNet layer with no `k_proj` at all, so
asking layer 0 is how the original lookup missed; that is why role-based
resolution, not per-layer resolution, is the right unit.

**Five assumptions that had never run without a mixture** (all in the register):

- **C85** -- the prefill attention kernel's keep-mask placeholder was one byte
  against a 4-byte argument; Metal validation refused it. It is a zeroed 4-byte
  placeholder now.
- **C86** -- `MoE`'s `(1...16)` precondition trapped a construction with
  `topK == 0`, which is every dense model.
- **C87** -- the prefetch ring's `(1..<topK)` guard had the same shape
  (`Range requires lowerBound <= upperBound` at `RealForwardRunner.swift:428`).
- **C88** -- four load-path places demanded packed expert layers: the manifest
  required `packed_experts/layer_NN.bin` for every layer, the layout validator
  required `expertsPerLayer > 0`, its cross-check demanded a size for files the
  repacker never writes for a dense model, and the trusted-install receipt wanted
  the same files.
- **C89** -- the role-versus-slot widths above.

Plus two smaller ones with teeth: the checkpoints keep `A_log` and the gated norm
in fp32 while `gdn.metal` reads `bfloat`, so the runtime now promotes them once
at load to bf16 read views (the same rounding the MoE installs already ship);
and the Gated-DeltaNet staging tile covered 2816 elements while the 9B is 4096
wide -- the tile is named (`kGDNActivationMaxD`) and the geometry guard is
family-aware, because a dense model never dispatches the MoE kernels.

**One bug of our own, recorded as a hazard.** The dense prefill branch did not
commit the command buffer carrying the layer's attention work, so that work never
ran: buffers stayed zero, the stack produced a zero hidden state, and the model
emitted fluent nonsense. The activation-dump comparison found it in a single run.
It is exactly why the port's rule is that the refusal is lifted only after the
numbers match.

**What verifies it, in the order it was required.**

1. **Logit equivalence against the CPU engine** on the real install, layer by
   layer (`TINYTITAN_DENSE_GPU_EQUIV=1`,
   `tests/TinyTitan/CPUEngine/DenseGPUEquivalenceTests.swift`; dump positions drive
   both engines from the same prompt). L0-L2 matched the Python reference to
   bf16 rounding; **L3 -- the first full-attention layer -- exposed C89**: after
   the fix `v` matched exactly, and `k` differed only because the dump reads
   post-norm/post-RoPE in place.
2. **The three oracle continuations** on the real install through the GPU:
   `Once upon a` → " time", `The capital of France is` → " Paris", `…lazy` →
   " dog".
3. **All six installs answer correctly on the GPU** (2B/4B/9B × 4/8-bit).
4. **The engine is selectable per request**: the server registers
   `<id>@cpu`/`<id>@gpu` beside each dense install, the bare id stays GPU, and
   `@cpu` is listed as the alternative. Verified on the wire -- `/v1/models`
   lists bare + `@cpu`, `count_tokens` works on `@cpu`, and the load log names
   the engine (`model loaded qwen3.5-2b_4-Bit@cpu on the cpu`). The acceptance
   test was proven to fail when the width fix is reverted.
5. **Both golden baselines are byte-identical** (`ornith-4`, `qwen38-4`) and the
   suite is 1461 tests in 227 suites with a clean `tools/lint.sh`.

**The trade-off that remains, stated rather than hidden.** Residency is still one
model at a time, so switching a dense install between engines reloads it; the
alias chooses an engine, it does not keep two copies warm. The 9B's untied head
is a real 4096-wide projection, so its 8-bit install is the one to watch on
RAM-limited machines -- measured on the same install, the GPU decodes at
8.7 tok/s and the CPU at 3.1-4.4, both with the same answer. Its first CPU
fault-in is the expensive moment: one matrix run recorded 167 s to first token
with a 53.8 s load under memory pressure, and five later measurements of the
same row put TTFT at 1.5 s (GPU) and 2.9-4.0 s (CPU). The per-run numbers are
in [One Prompt, Every Model](Capital-of-Paris-Smartness).

### The structure pass: what was too big, and what that measurement found

**2026-09-11.** A review of the tree's folders, file sizes and names, then the
changes it justified. The method was the one `docs/modularity-refactor.md`
already sets for this repository: incremental and behaviour-preserving, with
the full gates — warning-free build, `tools/lint.sh`, the serial suite, and a
byte-identical golden baseline — run over the result.

**Files that were genuinely too big.** `sources/TinyTitanServer/Core/HTTPServer.swift`
held 2,599 lines: the `TinyTitanHTTPServer` actor, a 2,111-line connection handler
covering routing, three API surfaces and the response plumbing, and five
support types. It is eight files now, split along the seams the code already
had (`+Routes`, `+Chat`, `+Responses`, `+Anthropic`, `+Plumbing`,
`HTTPServerSupport`, and the handler's own state and lifecycle), the largest
604 lines. `TinyTitanBench/main.swift` had grown three unrelated benchmark families
into one file and is now `TinyTitanBench.swift` + `MetalBenchmarks.swift` +
`CPUCommands.swift`. `Model.swift` kept its loading pipeline inline and is now
878 lines plus `Model+Loading.swift` (608); `PreadExpertStreamer.swift` kept six
public value types above a 1,336-line class and is now 1,391 plus
`ExpertCacheTypes.swift` (217).

The splits cost one thing, stated so it is reviewable: `private` is file-scoped
in Swift, so a member reached from a new file of the same module becomes
`internal`. 95 members of `ServerHTTPHandler`, 4 around `Model`, and the five
support types were widened; no signature, body or access from outside the
module changed. The alternative — leaving 2,599 lines in one file to preserve
file-private access — is worse for the person reading it.

**Two names were wrong.** `TinyTitanBench/main.swift` and
`ContinuityDemo/main.swift` both held an `@main` type. That compiles only while
the target is a single file and fails the moment a second file joins it, which
is exactly what the bench split did to it; both are named after their type now
(`TinyTitanBench.swift`, `ContinuityDemo.swift`). The convention — `main.swift` for
top-level code, a type-named file for `@main` — is written down in
`docs/repository-layout.md`, along with the test-tree mirroring rule that the
runtime's test target was breaking by sitting at `tests/TinyTitan/Core` (it is
`tests/TinyTitan` now, target `TinyTitanTests`).

**The warnings were real, and one of them was a bug.** The tree was not
warning-free, which this repository's own method document requires. A clean
rebuild — not an incremental one, which hides them — showed eight: five
non-`Sendable` captures in `Int8AffineGEMV.threaded` and
`CPUTensorOps.threaded` (fixed with the `nonisolated(unsafe)` bindings the
streaming files already use, each with the invariant written above it), two
dead values in tests, an unused `try?`, and **a `defer` inside an `if`** in
`ContinuityDemo.diagnose`. That last one is C81 in the register: `defer` binds
to its enclosing scope, so it ran immediately and deleted the demo's scratch
directory before the journal was written to it, then leaked the directory the
journal recreated. Hoisting it to the function scope is the fix; the demo runs
clean and leaves nothing behind.

**Two things that look wrong and are not**, recorded so the next reader does
not "fix" them:

- `tests/TinyTitan/Runtime/qwen38_tensor_names.txt` and
  `tests/TinyTitanRepack/Core/Support/qwen38_tensor_names.txt` are byte-identical
  200 KB fixtures. SwiftPM gives resources to one target, the two files belong
  to two different test targets, and neither may read the other's
  `Bundle.module`: the duplication is the mechanism.
- The `func-length` gate is not blind. `TinyTitanBench.main` measures 113 lines and
  not 663, because the 4-space `}` lines inside its span are the real ends of
  the functions around it; the two harness functions that do exceed 120 lines
  (`runMoE` 234, `runGDN` 208) carry inline `lint:allow-long` reasons, which is
  the design. Measured, not assumed.

**Gates.** 1,456 tests in 225 suites pass; `tools/lint.sh` clean; a full clean
`swift build --build-tests` reports zero warnings; and both pinned families are
byte-identical to their stored baselines (`--check ornith-4`, `--check
qwen38-4`), which is what says the runtime splits changed nothing. The bench's
three files were each exercised (`baseline`, `moe_phase1`, `cpu35`) and the
whole-model CPU check still prints `all continuations correct` on the shipped
install with the same three logits.

### The deep audit: what is fixed, and what verifies it

**Fixed 2026-09-11** across the audit's rounds (`fe46e82` … `5fcdd66`). Seven
read-only passes covered every module: kernels and quantization, the format and
model IO, the HTTP server, the forward runner and KV cache, tokenization and
sampling, the repacker and memory, and the app/CLI/decode service. Every finding
was verified against the source before it was fixed — a subagent's word is not
evidence — and the register at `docs/audit-2026-09-11-findings.md` lists all 79
code fixes, the 8 documentation corrections, no finding left open, the 3 that
reading disproved, what is deliberate and why, and nothing left unconfirmed.

Beyond the two above, the ones worth knowing about, because each was live rather
than theoretical:

- **`/v1/models/unload` did nothing while the model was loading.** It looped on
  `while session != nil`, and `session` stays nil until a load finishes, so an
  unload arriving during the first load returned false *and the load then
  completed and stayed resident* — on a memory-tight machine, the exact request
  the endpoint exists for.
- **A reply in one session could consume another session's prompt.**
  `turns(taskID:)` folded a whole task with one `pendingPrompt` while
  `events(taskID:)` groups per session, so an unanswered prompt in session A was
  filed under session B carrying A's text, and that pair then fed context
  assembly.
- **The n-gram table reader trapped on a file.** `precondition(rowDim > 0 && …)`
  guarded values from `ple_constants.json`, and `rowCount &* bytes` wrapped — so
  a huge row count collapsed the expected size and defeated the check that
  exists to catch a table built for another geometry.
- **The PLE sidecar's geometry was never compared with the architecture.**
  `headCount * pleHeadDim` is the gather width while the destination buffer is
  sized from `cfg.ple.embedDim`, so a foreign sidecar wrote past it (host heap,
  not a GPU fault) or fed the block wrong-width rows.
- **A hidden size wider than the kernels' tiles was unbounded.** The MoE and GDN
  kernels stage into fixed 2816-element threadgroup tiles and nothing bounded the
  configured hidden size that indexes them.
- **A streaming request refused by the queue wrote a body with no HTTP head**,
  so the intended 429 was undeliverable on every streaming surface. NIO's own
  protocol handler preconditions on that if you revert the guard, which is how
  the test proves itself.

Later batches added, in the same "silent wrongness made loud" vein:

- **`--verify-install` skipped the format layer's structural validation**, so it
  could certify a directory the runtime refuses — and a manifest naming its own
  `verified-install.json` was hashed by the tool and then overwritten by the
  receipt the same run wrote. It runs the same validation the runtime does now;
  the old code is shown to accept that manifest by the test.
- **The CPU affine GEMVs never checked their input width**, and both kernels
  derive the row stride *and* the scale/bias group count from it, so a width that
  is not a whole number of 64-element groups mis-strides every row after the
  first — silently wrong, not short.
- **The repetition penalty only ever folded the last appended token**, so a
  speculative path adding two left the first unpenalized entirely (the frequency
  count does not scale the penalty; being in the table is the whole effect).
- **The grouped-query SWA attention span could silently produce garbage**: the
  kernel returns without writing its partials above two queries per KV head, and
  only a clause in `splitGeometry` kept it off that path.
- **The n-gram reader trapped on `ple_constants.json`** and its size arithmetic
  wrapped, defeating the geometry check; **the PLE sidecar's geometry was never
  compared with the architecture** at all, so a foreign one wrote past the
  embedding buffer; and **a hidden size wider than the MoE/GDN threadgroup tiles
  was unbounded**.
- **A turn whose journal write failed was dropped with no trace (C79).** This was
  the one silence the audit had recorded as deliberate, with an `os.Logger` line
  proposed as the improvement. The unmerged branch did better, and its design is
  the one to keep: `MemoryError.notPersisted` is deliberately *not* a backend
  failure, so the **model** is told the fact did not reach disk, the failure is
  read back **from the engine** (the path that journals a turn has no caller that
  could see the write fail), and it is reported **once per workspace**, cleared
  when the workspace reopens — one line for a full disk instead of one per tool
  call. `record` still never throws, so the documented contract is unchanged.
  Cherry-picked with zero conflicts; its 8 tests came with it.
- **The whole-model CPU check could not run on a single shipped dense model
  (C80).** It loaded `config.json` and read `vocab.json` from the top level — both
  snapshot-only shapes — and `loadTokenizer` wanted `tokenizer.json` in the
  directory it was handed, which for an install is the `tokenizer/` sidecar. So
  the command whose entire job is "does the Swift CPU forward pass match the
  oracle" only ever ran against a 2B conversion intermediate, and `cpu35gen` /
  `cpu35batch` had never worked on an install at all. The shape is now chosen by
  what is on disk, the vocabulary falls back to the engine's own tokenizer, and
  `tools/verify_cpu_models.sh` runs all four shipped installs: "all continuations
  correct" x4, exit 0, peak RSS 1.5 / 2.2 / 3.0 / 4.7 GB.
- **All seven false-documentation items are corrected**, including a `ConcisePrompt`
  function that claimed to select per quantization and returned one prompt for
  every width, plus the manifest reads that computed the value it ignored.
- **`count_tokens` did not count what generation renders.** It encoded the request
  verbatim while `preparePrompt` applies the CLI strip and then the concise system
  prompt — inflated for the `<model>-fast` alias, under-reported in concise mode,
  which is why neither direction showed up as one suspicious number.
- **The manual ChatML renderer kept a historical turn's whole chain of thought.**
  The bundled template strips it and keeps it only for the turn being continued;
  `applyChatTemplate` is the only prompt path, so every multi-turn prompt was
  off-distribution against the model's own template.
- **The disk-tier prompt-cache restore could never succeed past 8192 tokens.**
  `snapshotSegmentLengths` records `min(position, capacity)`, so the lengths depend
  on capacity — and a fresh receiver starts at `initialCapacityTokens`. Longer
  prefixes were refused as `invalidLayout`, which is the case the disk tier exists
  for. The save/restore path had **no test at all**, which is how it survived; it
  has two now.
- **A sliding-window layer (mask 0) would have been run as full attention on the
  GPU path**, with the wrong row geometry and the wrong RoPE theta, silently. No
  shipped preset declares one, so it is refused at load.
- **Unbounded request headers, and a 413 that arrived after reading everything.**
  NIO caps one header field and nothing else, and exposes no aggregate limit; the
  oversized-body check was enforced only at `.end`, so a client could make the
  server consume an arbitrary number of bytes first.
- **The KV quantizer's rounding order is a recorded deferral, not an oversight**:
  a real one-line improvement worth ~1.5% of a 4-bit step, but a numerics change
  that invalidates the stored golden baselines, which cannot be re-captured here.
- **Two streaming races, found by chasing a flaky crash rather than re-running
  until it passed.** A heartbeat could be written *after* the response's terminal
  `.end` (a body with no head — NIO traps on it, and the suite runs heartbeats at
  10 ms, so a full run hit it about one time in four), and an empty terminal frame
  — what the responses surface sends on cancellation — left the drainer parked
  forever, so the request task and its in-flight count never finished.

The later batches kept finding the same class, and three of them were new
rather than variations on the above:

- **A NaN logit emptied the whole probability row, and the sampler answered
  token 0 from it.** `softcap_value` is `softcap * tanh(z / softcap)`, so one
  `tanh(NaN)` made the running max and sum NaN, `1/NaN` made every probability
  NaN, and the sampler — which can only answer an in-range index — fell back to
  token 0 for that position *and every position after it*, since the token is fed
  back. A broken model, a bad prompt and a bad temperature all looked identical.
  Fixed by folding NaN to `-inf` in one place, and by publishing the row max so
  `sampleOnce` can report `GeneratorError.degenerateLogitsRow` instead. The same
  investigation found a second route to an empty row that needs no NaN at all: a
  `-inf` logit as the first element a thread sees made `exp(-inf - -inf)` NaN and
  poisoned that thread's sum, reachable whenever the logit softcap is disabled
  (the Qwen 3.6 production setting).
- **The workspace cap deleted a workspace another process was inside.** It
  removed candidates past `maximumWorkspaces` by path, including the `.lock` file
  another process's `flock` is attached to, so the owner kept appending to a
  deleted inode and its next compaction rewrote that inode into nothing. The
  guard is the same `flock` the journal takes.
- **An unreadable journal replayed as an empty one.** `FileManager.contents`
  answers `nil` for a file that is absent *and* for one it merely failed to read,
  and the engine replays before it compacts — so a workspace whose file could not
  be read came up new and the compaction wrote a checkpoint containing nothing
  over it. Absence and failure are distinguished now, and the failed read leaves
  the file alone.
- **A force-quit left the decode helper resident and the next launch added a
  second one.** The launchd label is built fresh from pid+token and nothing
  scanned for existing jobs, so an orphan kept ~20 GB mapped while a new helper
  loaded the model again. Launch now sweeps jobs under this app's prefix whose
  owning pid is gone — conservatively, because leaving an orphan is recoverable
  and killing a stranger's helper is not.

The last batches closed Unconfirmed items that had been read but not yet acted
on, and each was the same shape — a guard that contradicted something else in
the same pipeline:

- **Four Inspector controls were never persisted.** `AppRuntimeOptions` carries
  `expertCachePolicy`, `prefillChunkTokens`, `rdadvisePolicy` and
  `modelVerification`, and the Inspector binds two of them straight to those
  fields, but the settings file had no field for any of the four: it was
  rewritten on every change, so persistence looked fine while the values reverted
  on the next launch or model switch.
- **The receipt verifier's per-file cap was half the repacker's own**, so an
  install the repacker had just written by design was one `--verify-install`
  refused. Both now read one constant.
- **A tensor name over 65535 bytes aborted the process** — a `precondition` on
  input from the source manifest, now a thrown error naming the tensor. Removing
  the new guard reproduces the abort: signal 5, mid-repack.

Three more came out of the HTTP server, and each was a rule stated in one place
and contradicted in another:

- **A `HEAD` outside the two read routes carried a body.** `HEAD
  /v1/chat/completions` returned a 405 *with* the `method_not_allowed` JSON, and
  `HEAD` on an unknown path a 404 with its JSON — which a keep-alive client reads
  as the start of its next response head.
- **A drainer cancelled between iterations parked forever.** `next()`'s
  cancellation handler runs before its continuation exists when the task is
  already cancelled, so nothing was left to resume it and the request task stayed
  outstanding; `shutdown()` then waited for a drain that had no drainer.
- **A re-stored response kept its first insertion's place in the eviction
  order**, so the cap evicted the response just written and kept the one it
  replaced — the opposite of the store's own "the oldest entry goes".

Then four more, each a contract that held only by coincidence or by comment:

- **The CPU expert layout hardcoded 4-bit packing**, a `/ 2` with `// 4-bit`
  beside it and no check — an 8-bit caller would get a block half the size it
  needed with offsets that still looked plausible. The width is a parameter now.
- **The KV quantizer's dispatch width was tied to its group size by coincidence**
  (both 64 because both came from one constant), while the kernel derives every
  element index from the dispatch width. A new KV layout would have quantized
  each group from the wrong elements silently; it is a precondition now.
- **`PreadExpertStreamer.readFull` treated an interrupted read as a failure**,
  where every other read loop in the codebase retries — turning a delivered
  signal into an I/O error its callers cannot tell apart from real damage.

- **A safetensors shape from the file reached a trapping `Int` multiplication.**
  `Entry.count` was `shape.reduce(1, *)` on every access, so a header declaring
  `[Int.max, 2]` beside four bytes of data parsed cleanly and aborted the process
  the first time anything asked for the count. Validated once, with reporting
  arithmetic, at load.

- **The fused hyper-connection read kernel could not be built at all**, so the
  path was dead code and every measurement of it measured the unfused path: two
  live 10,240-half threadgroup arrays came to 40,992 bytes against Apple's
  32,768-byte limit. The staging copy bought nothing -- each thread reads only
  what it wrote -- so the second vector is read from device memory now, the
  kernel builds, and the driver's own refusal ("Threadgroup memory size (40992)
  exceeds the maximum threadgroup memory allowed (32768)") is the test's teeth.
  The fused path stays opt-in via `TINYTITAN_HC_FUSED=1` and still wants a Qwen3.8
  measurement; the convert is a resourcing question, not a capability one.
- **The consumer trusted a sampled token id to be in range.** The sampler's tests
  pin that every draw is inside the vocabulary, yet an out-of-range id has been
  seen intermittently under full-suite GPU load and never identified. A token id
  indexes the embedding and extends the KV history, so a sampled id is checked
  against the vocabulary now and reported with both numbers if it is not. That
  does not identify the intermittent producer, but the next occurrence names
  itself instead of corrupting a generation.
- **The attention scratch's two ceilings were never checked against the config.**
  `Attention.maxQHeads` (32) and `kAttnMaxHeadDim` (512, which declares `q_smem`)
  size the kernels' scratch, and nothing bounded a model against either: too many
  query heads aborts the process at the first attention encode, a head dimension
  above the kernel constant overruns threadgroup memory silently. Both refused at
  load now, beside the hidden-size bound C31 added.
- **A stride from a `.gturbo` layout reached a trapping narrowing.** The expert
  streamer's slot allocation began `Int(layout.expertStride)`, which traps above
  `Int.max` -- on a value that arrives in a layout file. It converts exactly now
  and reports; with the conversion restored the new test dies with signal 5 and
  "Fatal error: Not enough bits to represent the passed value". Found by auditing
  *derivations* rather than files, one conversion along from C74.
- **`wait()` on the termination-signal stream trapped if a caller cancelled
  first.** Both calls are public, so the ordering is reachable; production waits
  before cancelling, which is why it never happened. It returns nil for a
  cancelled wait now, and restoring the trap makes the new test die with signal
  5. This came from auditing by *invariant* -- all 283 trap sites in `sources/`
  were classified by the layer their values come from, and the file- and
  request-parsing layers contain none.
- **The generation loop detokenized with a different tokenizer than the one it
  rendered with** — the session's level rather than the request's resolved
  reasoning. Their control tokens coincide today, which is why it looked
  harmless; they are not guaranteed to.
- **A Stop pressed inside the generation-start window was dropped.** The cancel
  targets the active generation on purpose (so a late cancel cannot hit a later
  one), but the service's untargeted cancel only stops a generation it already
  has running -- so a press in the microseconds before the id was published let
  the whole answer run. It is latched and re-sent targeted after the generate
  frame now.
- **The intermittent full-suite abort was a test killing its own test run.** The
  register carried it as "a run can end without a summary" for several rounds; it
  was the termination-signal suite sending a second signal, which the production
  handler answers with `exit(1)` by design. The forced exit is injectable now, so
  the behaviour is asserted without ending the process — and it was found by
  running the two suites that bracket the abort together, which reproduces it
  deterministically, rather than re-running the full suite until it passed.

Two register corrections came out of the same reading, and both are recorded
rather than quietly dropped: one entry filed under the code series was a
documentation correction and is now `D8`, and **one finding was disproved** —
`tensor::slice` keeps the parent tensor's extents, so the "unclamped M tile" that
would have read past the activations reads only the rows it declared, and the
`k % 64` guard exists because K is the statically stated extent. The register says
which of my own claims were wrong and how.

The two worst were both on pinned models, and both were the silent-wrongness
class this project refuses:

- **An out-of-bounds router write on Qwen3.8-Flash-Next.** `MoE.routerLogits` was
  allocated at 256 floats while `encodeRouter`'s guard had been raised to 512
  "for Qwen3.8-Flash-Next", in a comment that called the old 256 *"a conservative
  guard rather than a width limit"*. The buffer was never resized, so the router
  GEMV wrote 2048 bytes through a 1024-byte `MTLBuffer` and the selector read them
  back — every layer, every token. It did not fault only because the driver's
  allocation is page-granular: undefined behaviour that happens to work. The
  allocation and the guard now share one constant, and a length precondition
  would have caught them drifting apart.
- **A prompt-cache restore that left the sparse indexer holding the previous
  conversation's keys.** `reset()` clears the indexer and the PLE block;
  `restoreInferenceState` called only `resetTransientState()`, which does not. A
  restored prefix then ranked blocks from pooled keys never rebuilt for it and
  hashed n-grams from the wrong predecessors. Carrying those buffers in the
  snapshot is the real fix and is not small — the indexer's state lives in Metal
  buffers, so it needs readback, a payload layout and a version bump. Rather than
  write that quickly in the area whose subtlety caused the bug, the restore is
  now **refused** when either subsystem is live: the caller re-prefills, which
  costs time and cannot produce a wrong answer. The MoE families are unaffected.

Two verification gaps, stated plainly:

0. **The fused hyper-connection path is verified on the real model.** The kernel
   C78 fixed now not only builds: running the golden baseline with the path opted
   in reproduces the stored baseline exactly
   (`TINYTITAN_HC_FUSED=1 tools/golden-baseline.sh --check qwen38-4` -> identical), so
   the composed path is numerically equivalent to the unfused one on the family
   that uses it. It stays opt-in because the profile rows are measured optima and
   benchmarking experimental controls is out of bounds here; the remaining step is
   that measurement, not a correctness question.
0. **The golden baseline passes on both pinned families.** With all models
   converted and present in `models/` (including Qwen3.8-Flash-Next 125B-A6B at
   162 GB), `tools/golden-baseline.sh --check qwen38-4` and `--check ornith-4` both
   report "ok — output identical to baseline": greedy, fixed-seed, byte-identical
   to `benchmark/golden/` at `765e9f0`. That covers every runtime change the audit
   made, and it closed the verification gap this tracker carried for thirty
   rounds. Two blockers had to go first, and one was the audit's own stale test
   helper (pid 34114) left by a teeth check whose shell was killed before its
   child; it was killed here, having been started here.
0. **What did run on real weights: the opt-in dense equivalence gate.** It was
   **re-run after the C63-C77 batches** (83.4 s, `worst == 0` on both 2B widths), so
   the dense reader and CPU engine are unchanged by everything those rounds
   touched. The original note follows.
 The original note follows. Both 2B
   widths passed on the current tree — `worst == 0` logit difference between each
   install and the snapshot it came from, through the CPU engine, 89.95 s. It is
   the only real-weights check that can run here (the 4B/9B snapshots were deleted
   to reclaim disk) and it does not cover the GPU sampler or the 35B families.
0. **How much of the tree has been audited, measured rather than claimed.**
   The register now carries a coverage section: 15 of 15 modules read once, 293
   files / 76,753 lines, 59 files (20%) and 43% of lines carrying a recorded
   finding, 79 of 82 findings resolved, 6 fixes explicitly read-verified. A
   second and third passes over the largest never-cited files
   (`RealForwardRunner+Prefill.swift`, `moe.metal`, `gdn.metal`,
   `OpenAIModels.swift`, then `RealForwardRunner+MTP.swift`, `QSAIndexer.swift`,
   `attention.metal`) produced no findings, and the section names what each
   suspicious pattern turned out to be. File-by-file scanning is now low-yield,
   so the remaining depth audits by *invariant* across the tree instead. Two are
   now executed and written down as assertions a reader can check: **no trap
   reachable from input** (all 283 trap sites classified by the layer their
   values come from; the file- and request-parsing layers contain none, and the
   one reachable by call ordering was fixed as C73) and **no file-derived value
   reaches arithmetic unvalidated** (the resident index's ranges, the
   packed-expert layout's offsets, sizes and tensor ranges, the runtime's use of
   them, quantization widths, safetensors shapes, and the PLE/n-gram/receipt
   sidecars). The third invariant -- every silent fallback is documented
   or reports -- is done too: all 203 `try?` sites were classified by what the
   fallback is, and the one silent-by-contract case (`ContinuityJournalStore`
   dropping a turn it cannot write, which `SessionJournal` documents in as many
   words) is recorded under Deliberate with its residual.
   A ninth probe -- narrowing conversions on file
   headers, the class C75 found one instance of -- came back clean: the resident
   index decoder guards `entryCount <= UInt64(Int.max)` before any `Int(...)` and
   bounds each name the same way, so a corrupt `model_weights.bin` is a thrown
   error rather than a trap.
      All eight derivation classes are now walked: four
   produced fixes (C74 width-to-group-count, C75 size-to-allocation, C76
   geometry-to-scratch-ceiling, C77 token-id-to-vocabulary) and four came back
   clean with their reasoning and the layer that catches each failure written
   down (length-versus-index, expert-rank-to-offset, buffer-length-versus-index,
   byte-striding in the repacker).
      The derivation checklist continues to be the productive
   instrument: width-to-group-count (C74), size-to-allocation (C75) and
   geometry-to-scratch-ceiling (C76) each yielded a bug where three file-by-file
   passes had yielded none, and the buffer-length-versus-index class came back
   clean with its reasoning written down.
      No Unconfirmed claim is left: the last one -- a quantized width
   outside whole groups truncating the group count and then being accepted by
   the very check that compares the scale count -- is fixed as C74, with a test
   that fails without the guard.
0. **The disk item, closed: 15.7 GB reclaimed, and no worktree is left.** The
   standing note referred to 24.5 GB of retained `.build` staging snapshots, which
   earlier rounds cleared; the real occupant turned out to be **twelve registered
   git worktrees** inside the tree totalling **16 GB**, not the 2.9 GB of "nested
   copies" an earlier measurement had flagged (that reading only looked at two of
   the twelve directories).

   Seven were **merged into `origin/main` and clean**, so their working trees were
   removed with `git worktree remove` -- never `rm -rf`, which would have left
   `.git/worktrees` metadata behind -- reclaiming **9,050 MB**:
   `.worktrees/{dynamic,followups,launcher,reasoning,reasoning-split,server}` and
   `api-compat`. Every branch and every commit remains in the repository (14
   branches still listed), so nothing was lost even in principle.

   Two more were removed once what they held had landed: `launch-cleanup`
   (3,259 MB together with the `.claude` worktree of the journal branch, below)
   was stale -- it retires per-model start scripts that the catalog replaced and
   it predates `qwen35Dense` support -- and `claude/distracted-perlman-28dcfe`,
   whose commit is now **C79**, so its worktree had nothing left to carry.

   The last three were settled deliberately, **and all three working trees are
   gone** (the branches stay, so each is one `git worktree add` away, and disk is
   now 71 GB free):

   - **`ux-cpu-models`** holds **no commit that is not in `main`** and an empty
     diff against its merge base -- it is residue, not work. Its untracked
     `verify-when-free.sh` was the seed for `tools/verify_cpu_models.sh`, which
     is now committed and runs all four shipped installs, so the only copy that
     mattered is superseded.
   - **`integrate`** is the same shape: no unique commit, and its 19-entry merge
     in progress is a merge of work that still exists on
     `ux-thinking-per-request`. Eighteen of those entries were auto-merged and the
     nineteenth (`CPUModelBackendTests.swift`) was never resolved, so no
     hand-made resolution is lost. Its staged residue is saved to
     `.git/integrate-merge-residue.patch` (1,426 lines) inside the repository, in
     case whoever picks that feature up wants the merge half-done.
   - **`ux-thinking-per-request`** ("Let a request turn thinking off for itself",
     19 files, +841/-96 including a 294-line `ThinkingOverrideTests.swift`) is a
     **real feature and is kept as its own piece of work, not as leftover merge
     state**. The conflicts land in five files (`Tokenizer.swift`,
     `CPUModelBackend.swift`, `OpenAIModels.swift`, `ServerInference.swift`,
     `CPUModelBackendTests.swift`), and it is in C20's territory: that fix made a
     mid-session reasoning switch invalidate the prompt cache, and a per-request
     switch has to answer the same question. Landing it wants its own
     verification pass rather than a hurry inside the audit.

   `claude/nifty-pike-9113bc` ("Wait on the generation itself, not on wall clock,
   in the app tests") is also **kept deliberately and not merged**. It is a real
   diagnosis of a real flake -- during a full-suite run the `@MainActor` app
   suites are starved for 60-80 s and six assertions failed on wall-clock sleeps
   that pass in isolation -- but `main` already carries an *independent* fix for
   the same flake (`19aafd8`: a polling `waitUntil` with a 180 s hang-guard budget
   that every caller asserts on). Landing the branch would replace the mock's
   boolean holds with step counters and rewrite the tests to await `runTask`
   directly: a test-infrastructure rewrite to solve a problem that no longer
   reproduces, which is exactly the churn the audit's own standard rejects. Its
   reusable idea is recorded instead -- `runTaskForTesting` is the one
   synchronization point that proves the terminal event *and* a trailing stream
   error were applied, where watching `isRunning` only proves the former.

The earlier framing of the two gaps below follows, kept because it records what
each one was and how it closed: the baseline now runs and passes on both pinned
families, and the disk item returned **15.7 GB** across three rounds (9.1 GB,
then 3.3 GB, then 3.4 GB).

1. **The golden baseline did not run** — *superseded, see above*.
   `tools/golden-baseline.sh` is the only
   check that exercises real inference, and it refused to start because another
   checkout's `swiftpm-testing-helper` was running; this project never terminates
   a process it did not start. Three fixes therefore have unit-test and lint
   coverage but **no real-inference verification**: the router-scratch bound,
   the restore refusal, and the indexer's bf16 prefill branch. Run
   `tools/golden-baseline.sh --check ornith-4` and `--check qwen38-4` before
   trusting them. The first should be numerically inert (it removes an
   out-of-bounds access without changing which values are read or written).
   The later runtime fixes are in the same position, and the register marks each
   one's reachability: the attention-width fix (C44) cannot be reached by either
   shipped profile, the NaN-row fixes (C47/C48) are inert for any finite logit,
   and the prefill timeout (C53) and load-identity fix (C54) are app-side. One full-suite run also ended
   between suites with status 1 and no summary, on a tree that passed on the next
   run; that is recorded under `Unconfirmed` rather than shrugged off.
2. **The indexer's bf16 prefill branch cannot be reached here.** It fires only
   for an 8-bit Qwen3.8 install past ~2048 visible keys, which needs a 360 GB
   convert to produce. It is gated on `dtype == 1`, so the shipped 4-bit path
   cannot enter the new code.

**The one finding that needed a human decision is resolved, and the code gave the
answer.** The app exposes Prefill, Prefill chunk and Concise controls, and three
layers decided whether changing one needs a reload — `AppLoadedRuntimeKey` (the
UI's staleness rule), the client's `SessionLoadKey`, and the decode service's
comparison against its loaded options. The first omitted all three settings; the
other two compared every field. So changing Prefill left the session "ready" with
no Reload and the next generation failed with *"generation runtime options do not
match the loaded session"* while the control did nothing, and changing Concise
was refused the same way even though it is applied per request while the prompt
is rendered.

The per-field answer comes from the allocations rather than from intent:
`prefillChunkTokens` is load-time (`RealForwardRunner` hands it to
`KVCacheManager(maxPrefillChunkTokens:)`, uses it for the gated blocks' resident
rows, and the prefill validation checks the KV ring against it), `prefillEnabled`
selects the prefill policy inside the same load-time `RuntimeConfiguration`, and
`conciseMode` changes only the text the model reads. All three readers now
compare one list — `AppRuntimeOptions.loadIdentity`, mirrored by
`DecodeRuntimeOptions.loadIdentity` for the IPC guard — so the Reload the UI
offers and the refusal the helper gives can no longer disagree. `SessionLoadKey`
became a pure key, with the options passed alongside `ensureLoaded` as the
payload to load with. The two tests that asserted prefill was request-time
encoded the assumption that caused the bug and are rewritten; new tests pin both
directions, and reverting either half fails them by name.

### The dense Qwen 3.5 models are `.gturbo` installs now

**Fixed 2026-09-11** (`abe78a0`). Design and evidence in
`docs/plan-dense-gturbo-installs.md`; the format itself is written down in
`docs/gturbo-format.md`, which `GTurboEncoders.swift` had referenced since the
resident index was first written and which did not exist until now.

The 2B, 4B and 9B were the only installs here that were affine safetensors
snapshots rather than `.gturbo` directories, so they carried no manifest and no
`verified-install.json`, and `--verify-install` did not apply to them. All six —
both widths — are `.gturbo` now, built from the converted snapshot with
`tools/repack_dense.sh`, and `tools/install_models.sh qwen35-*` converts and
repacks in one step.

**The blocker was the writer, not the reader**, and that is the part worth
keeping. The previous entry recorded the CPU reader as the problem and refused
the install rather than serving nonsense. The reader was right.
`GTurboJSON.encodeManifest` built `quant` from the five width *slots* and
dropped the source checkpoint's per-tensor widths, and the slots cannot describe
a build on their own: the 2B keeps its embedding and the K/V projections of its
six full-attention layers at 8 bits while the slot says `attention: 4`. Both are
true of different tensors. A reader that trusts the slots unpacks those 8-bit
tensors as 4-bit — the word count changes, the strides still divide evenly, every
shape check passes, and the model answers fluently and wrongly. The contract for
the per-tensor entries already existed on both the codec and the reader side; only
the writer was missing. Making the manifest say what was actually packed is what
turned "fluent nonsense" into "identical logits".

Two more, both found by migrating rather than by reading:

- `--verify-install` demanded a `packed_experts/layer_NN.bin` for every layer,
  and a dense install has none: `expertsPerLayer` is 0, so each layer's expected
  size is 0 and no file is written. The validator now skips a layer whose
  expected size is zero, and still requires the file when it is not.
- `routedExpert` was initialised to a literal `4` and only overwritten from the
  layer plan, which a dense model never reaches. Every dense install therefore
  claimed to be 4-bit — and that value is what becomes the `_<bits>-Bit` suffix
  in `/v1/models`, so all three 8-bit installs advertised themselves as
  `qwen3.5-2b_4-Bit` and the catalog skipped them as duplicates. It now starts
  from the source's base affine width. Reading `TinyTitanServer --catalog` caught
  this; nothing in the test suite compares a manifest's slots to its contents.

**The gate is the equivalence test, and it is a real test now** rather than a
throwaway probe: `TINYTITAN_DENSE_EQUIV=1` with `TINYTITAN_DENSE_EQUIV_PAIRS`,
`tests/TinyTitan/Core/CPUEngine/DenseGTurboEquivalenceTests.swift`, driven by
`tools/repack_dense.sh`. It is opt-in because it loads models, which the unit
tests otherwise never do. Its tokens are compared as logits, not as text: greedy
text can agree while two argmaxes differ by 1e-9, and the claim being made is
that the two paths are the same arithmetic on the same bytes.

    install            residents  byte-diff   receipt  logits
    qwen3.5_2B_4Bit          320   320/320      PASS    0 (exact)
    qwen3.5_4B_4Bit          426   426/426      PASS    0 (exact)
    qwen3.5_9B_4Bit          427   427/427      PASS    0 (exact)
    qwen3.5_2B_8Bit          320   320/320      PASS    0 (exact)
    qwen3.5_4B_8Bit          426   426/426      PASS    0 (exact)
    qwen3.5_9B_8Bit          427   427/427      PASS    0 (exact)

The 9B is in there on purpose, at both widths: it is the untied-head case, so it
re-proves the `lm_head` mapping survives a repack. And it is verified served,
not just loaded — the catalog lists all six with distinct ids on the `cpu`
backend, and the server answers through the catalog path on a 4-bit and an 8-bit
install, including unloading one to load the other.

    qwen3.5-2b_4-Bit  Qwen 3.5 2B  quant=4 backend=cpu
    qwen3.5-2b_8-Bit  Qwen 3.5 2B  quant=8 backend=cpu
    qwen3.5-4b_4-Bit  Qwen 3.5 4B  quant=4 backend=cpu
    qwen3.5-4b_8-Bit  Qwen 3.5 4B  quant=8 backend=cpu
    qwen3.5-9b_4-Bit  Qwen 3.5 9B  quant=4 backend=cpu
    qwen3.5-9b_8-Bit  Qwen 3.5 9B  quant=8 backend=cpu

The conversion staging snapshots live in `.build/qwen35-<size>-affine-<bits>bit`
and are intermediate build artifacts. The 4B and 9B ones for both widths
(21.8 GB) were deleted on 2026-09-11 to reclaim disk; re-running
`tools/install_models.sh qwen35-4b|9b` or `tools/repack_dense.sh` rebuilds them
from a fresh convert. The **2B pair is kept deliberately**: those two paths are
the default `SNAPSHOT`/`DEFAULT` inputs of `tools/qwen35_reference.py`,
`tools/compare_qwen35_precision.py` and `tools/precision_plan_qwen35.py`, and the
2B 4-bit snapshot is what the dense equivalence gate re-runs against — 3.2 GB to
keep that verification reachable without a re-download.

**Anyone who installed these before has to be migrated, not skipped.** The
installer treats "the directory exists" as "installed", so a legacy snapshot at
`models/qwen3.5_2B_4Bit` would have been reported as installed and left without
a manifest and receipt forever — the exact inconsistency this removed, kept
alive for everyone who installed first. A dense directory with no manifest is now
recognised as a legacy snapshot and moved into the converter's staging area
rather than being downloaded and quantized again; it is already the same bytes
(`1cd9fb8`). Verified by planting a snapshot at `models/qwen3.5_2B_8Bit` with the
staging directory gone: the installer staged it, repacked, passed
`--verify-install`, and produced a `.gturbo` byte-identical across all 320
resident tensors. A second run says "already installed" and touches nothing.

### The verifier now checks that a manifest describes its payload

**Fixed 2026-09-11** (`f8d33b0`).

Both bugs above were the same shape, and this is the part worth keeping: a
manifest that is internally consistent and lies about the bytes beside it.
Everything `--verify-install` did was hash well-formed files. Nothing asked
whether the manifest's *description* of the payload was true, and the second bug
was caught only by reading `--catalog` output by hand.

It does not have to be trusted. A packed u32 weight's byte extent determines its
width exactly — `sizeBytes = rows * columns * bits / 8` — so the payload is the
authority and the manifest is the thing that gets checked. `--verify-install` now
does that for every packed tensor, resolving the width the way the CPU reader
does and requiring it to match the bytes. The reader's rule is reproduced
deliberately: that rule *is* the contract being verified, and it is why the
failure names the tensors that would be dequantized wrongly rather than every
tensor the writer happened not to annotate.

Scoped so it cannot invent a contract: the slot fallback applies only to an
install with no packed experts, which is the shape the CPU reader serves by name.
A packed-expert install keeps its routed-expert widths in
`packed_experts/layout.json`, so only its explicit entries are checked — every
existing MoE install verifies unchanged, which was confirmed against
Ornith, Qwen 3.6 and AgentWorld at 4-bit.

The `routedExpert` slot is checked separately, because with no routed experts it
describes no tensor and is derived from nothing: it must name a width the payload
actually uses. Ties resolve as a *set*, not by picking a maximum — an earlier
draft used `max(by:)` over a dictionary, which made the verdict depend on
iteration order.

Enforcement is install-time, which is enough and avoids a second copy of the
rule in the runtime: the check runs before the receipt is written, a receipt
cannot be issued by a run that failed, and the runtime validates the receipt and
binds it to the manifest by hash. An install that serves has passed it.

Twelve tests, no model, under a second
(`tests/TinyTitanRepack/Core/Verification/QuantManifestPayloadAgreementTests.swift`).
Two go end to end through a real repack of the synthetic snapshot: the writer
must record the per-tensor widths, and a manifest edited to lie must fail
verification. Reintroducing the writer bug makes them fail, which is how the
tests were checked rather than assumed.

**What is still not automatic**, and it is the honest gap: the *logit*
equivalence gate loads real models, so it cannot be part of `swift test` and
stays opt-in behind `tools/repack_dense.sh`. A regression that keeps the manifest
honest but changes *which tensor is read* — an offset, a name, a stride — would
pass every automatic check.

### Reasoning levels: accepted, mapped, and what is still load-time

The failure was narrow and total: OpenCode, Zed and Qoder send
`reasoning_effort`, and the server rejected anything the served template did
not name exactly. `xhigh` on an on/off model, `high` on a model that defines
only low/medium/xhigh, `ultra`, `none` — each was a `400`, which ends the
agent's turn and often the session. Agents cannot be expected to know which
of four families is loaded.

What now happens: the requested value is turned into a level
(`ReasoningLevel.requested(_:)` maps the free-text spellings, including
`extra-high`, `thinking`, `auto`, `highest`, `ultra`, `none`), mapped through
`ReasoningFallback.effectiveLevel` — the same function the server-wide
`--reasoning` already used, so a request and a launch flag cannot disagree —
and served. The difference is logged, not returned. Ties go to the cheaper
level. A word that means nothing on any ladder is not fatal either.

Verified against the running 9B (an on/off model): `xhigh`, `ultra`, `none`,
`extra high`, `minimal`, `max` and a nonsense word all returned 200 with a
log line saying what was applied; every one was a 400 before.

**Mid-session switches are real** (`main`). The level is carried on the
request as `RequestReasoning` and the session resolves a tokenizer for it
through the existing `(folder, thinking, effort)` cache instead of reusing the
loaded one. The resolved tokenizer carries its own think-block and stop token
IDs, so the decoder follows the switch and not only the prompt text. A repeat
switch is a cache lookup, not a load.

The prompt cache needed no change, and that was checked rather than assumed:
`ServerPromptCache.match` compares *rendered* token IDs, and two levels render
different prompts, so a cached KV range from one level cannot be spliced onto
another — a switch is simply a miss and re-prefills. That is the documented
cost.

Verified on the running 9B, both directions, no restart:

| server loaded | request | result |
| --- | --- | --- |
| `--reasoning off` | omit | direct answer, no think block |
| `--reasoning off` | `reasoning_effort: "xhigh"` | `reasoning_content` present |
| `--reasoning on` | omit | `reasoning_content` present |
| `--reasoning on` | `reasoning_effort: "off"` | direct answer, no think block |

The fourth row is the one that was missing before: turning thinking off inside
a live session. Exact levels log nothing; only a clamp or an unrecognised word
writes a line.

### Qwen 3.5 9B: two places assumed a tied output

The 9B is the vision-language build. Its config nests the text model under
`text_config` and carries a `model.visual.*` tower — both already handled —
but it also does **not** tie its output to the embedding, where the 2B and 4B
do. Two independent assumptions broke:

- the converter hard-coded `tie_word_embeddings: true` and had no mapping for
  a root-level `lm_head.weight`, so 9B would not even plan;
- `CPUQwen35.head` read `embed_tokens.weight` as the output projection
  unconditionally. An untied model would have **loaded, run, and produced
  fluent nonsense** — the same failure shape as the AgentWorld norm bug.

Both now follow the size's flag. The engine test fails if the head is ignored:
the untied head is a distinct matrix, so the logits must differ from the tied
ones and must move when only the head moves.

These now install like every other model: a `.gturbo` directory with a manifest
and a path-bound `verified-install.json`, so `--verify-install` applies to them
too. They were affine snapshots until the repacker learned the dense shape; that
follow-up is closed (see the dense-install entry above).


### The launcher consolidation

The eight `tools/start-<model>-<bits>.sh` wrappers held no logic — each was a
one-line `exec` into the launcher with fixed answers. The retired-branch
commit that compared all eight dry runs against the launcher called directly
found them **byte-identical**, which is the evidence that removing them lost
nothing. `tools/cli_launcher.sh` was where the real client knowledge lived,
and all of it moved: the Codex TOML and Qwen Code JSON configs, the dedicated
config homes that leave a user's real setup untouched, Qwen Code's
stream-timeout disables, and Claude Code's model variables — including the two
whose absence makes it request a `claude-*` id for its own background tasks
and get a 404.

Zed is new, via an `openai_compatible` provider. OpenCode previously got only
a warning that its global config did not point at TinyTitan; the provider block is
now written, **in OpenCode's own schema** — the first attempt wrote Zed's
schema into OpenCode's file, which is the kind of error that looks like it
worked because the JSON is valid and the keys are simply ignored. Both JSONC
merges preserve every other key, keep a `.tinytitan-backup`, and leave an
unparseable file alone rather than truncating it.

The `--ram` limit (1/2/4/8/16/32 GB) the request asked for maps to
`--ram-budget`, with the install's measured profile as the default, and the
launcher says so when the chosen model is a CPU one that has no expert cache.

**Verified:** every client path dry-run, every positional form including the
old five-argument and `openai|anthropic` forms the benchmark harness uses, the
RAM tiers and their rejection, a full Codex run against a stand-in server, and
both JSONC merges against copies of a real Zed config and OpenCode config.
`tools/lint.sh` and `benchmark/test_tinytitan_profile.py` pass.

### Documentation defects found and fixed in the same pass

Three stale claims, each of which a reader would have believed:

- **The wiki's Runtime Controls table listed `ANE prefill` as default `on`.**
  That is correct — `RuntimePrefillANE.environmentValue` returns `.on` when
  the variable is unset, and the runner degrades quietly to the GPU — but
  `docs/v4.5-ane-prefill.md` still says "Off by default; nothing changes
  without `TINYTITAN_PREFILL_ANE=on`", and the enum's own doc comment says "off by
  default". The code and the wiki agree; the two design notes are stale. No
  shipped install carries the sidecar, so the fallback is what users get.
- **`--expert-cache-slots`' accepted set is wider than its help text.**
  `RuntimeConfiguration.allowedExpertCacheSlots` accepts
  8/16/24/32/40/48/64/96/112/128/160/192/256; the `--help` text stops at 128.
  The wiki now lists the accepted set and notes the discrepancy.
- **The launcher section of `OpenAI-Compatible-Server` documented the old
  per-model argument positions** (`[codex|qwen|opencode] [fast|full] [4|8] …`)
  and a per-quantization port scheme (8081 for 4-bit, 8083 for 8-bit) that the
  one-port catalog launcher replaced. Rewritten.


The converter is now the supported path, so TinyTitan no longer depends on a
third-party MLX repack for this model.

The cause was a convention, not arithmetic. `Qwen3_5RMSNorm` initialises its
parameter to zeros and computes `normalized * (1.0 + weight)`, so the
checkpoint stores the *offset from one*, not the gain. The runtime multiplies
by the stored value, so the +1 must be folded at conversion -- which MLX does
and we did not, leaving gamma wrong by one on 148 tensors: all 97
hyper-connection norms, the three PLE norms, and QSA's `q_norm`/`k_norm` and
indexer layernorms. `linear_attn.norm` is correctly excluded, being
`Qwen3NextRMSNormGated`, which uses `weight` directly.

The same commit fixed the MTP `pre_fc` norms, which were being quantised where
the working build passes them through and needed the same fold.
`3cc8a59`'s stray `TINYTITAN_ABLATE_HC` / `TINYTITAN_HC_REPEAT` diagnostics were
removed in `13bbcb1`; both Ornith goldens stayed byte-identical.

**Verified after the fix:** " Paris. The capital of Germany is Berlin. The
capital of Italy is Rome."; `"1 2 3 4 5 6 7"` -> `" 8 9 10 11"`; full-stack
position-0 parity across all 48 layers with stack-out cosine 0.99998; stateful
sequence parity 0.998-0.99998 where it had been 0.96, now predicting the
prompt's own next tokens.

**Why every check had passed** -- this is the part worth keeping. The install
matched the checkpoint at cosine 1.000000 because the checkpoint genuinely
stores that form; the weights were never wrong, the interpretation was. Names,
per-tensor bit widths, the `gate_up` split, the 95.4 GiB n-gram table and the
PLE constants all matched the known-good build because none of them is the
affected quantity. Even running `transformers`' own modules on our weights
passed, because the hyper-connection, PLE and QSA ground truths were built from
*transcribed* norm classes that carried the same assumption.

What isolated it was running the numpy reference on the known-good build's
weights over HTTP range requests -- identical code, different weights,
` Paris` -- and then comparing the two installs **directly**, which had never
been done because both had been compared against the checkpoint instead.

`tools/reconcile_snapshot.py --check` now reports the fold state (`ad5525e`),
so an unfolded snapshot is caught rather than repacked.

### Left over

**Both stale artifacts are gone.** The housekeeping pass on 2026-09-14 removed
the unfolded `.build/qwen38-affine` shard tree (72.9 GB, superseded by the
unfolded converter) and the 3.2 GB
`models/qwen3.8-flash-next_125B_A6B_4Bit/model_weights.bin.prefold` backup of the
broken state. A `find` for either returns nothing, and `.build` itself was
rebuilt from scratch. Nothing else was removed: the installs that remain are the
operator's deliberate set (see the 5.3/5.4 entry below).

---

## 2. Planned work

### Publishing `plugins/dsh-tinytitan` — researched; what is left is a decision, not code

**2026-09-14.** Handover open item 2. All three parts are now resolved or
documented in `docs/dsh-plugin-publication.md`:

- **Where a plugin is published is known.** Upstream has **no registry and no
  catalogue**: a tree search of `deepseek-ai/deepseek-harness` at `master` (11,905
  entries) finds no catalogue, marketplace or `screenshots.json`, and
  `dsh plugin --profile <name> …` only forwards to **pnpm in the profile
  directory** (confirmed in the launcher's `--help`, the shipped README and the
  command itself). Distribution is therefore npm, a `pnpm pack` tarball, or a git
  host — the last needing a `prepare` script and the user's `allowBuilds`
  permission, which upstream describes as permission to execute the package's code
  at install time. Discovery is the **community** curated list
  `awesome-dsh-plugin/awesome-dsh-plugin` (15,655 stars, CC0-1.0), whose whole
  submission is one generated-data file, `data/plugins/<owner>__<repo>.yml`, at
  most 3 per PR, behind CI checks for `dsh.bundle`, repo age, the `dsh-plugin`
  topic and an accurate description. **The handover's "one-file catalogue PR" is
  that repository, not upstream.** The ready-to-copy entry for this subpackage
  (`Pummelchen__TinyTitan--plugins-dsh-tinytitan.yml`, `category: model`, quoted
  because the description contains `: `) is in the document.
- **The licence is settled: MIT on purpose.** The operator's decision, recorded —
  with its reason — in the plugin README: the package is an independent work that
  talks to the server over its HTTP API and copies nothing from the fork's
  lineage, so it is deliberately *not* aligned with the repository's Apache-2.0.
  The tracker's earlier "licence is unsettled" note was wrong.
- **The code half is closed** (`2d9daa9`): the route refresh no longer needs a
  checkout — `generate.js` runs the discovered
  `TinyTitanServer --catalog --models-dir <dir>`, formats the same block and
  applies the same settings surgery, and `test/generate.test.js` pins it
  **byte-for-byte** to `tools/dsh_route.sh --print`.

Readiness against the catalogue's checklist: `dsh.bundle` ✓, a `plugins/`
subpackage (which its CI reads) ✓, the `repository` field ✓, 34 tests ✓, a repo
older than a day ✓, the `dsh-plugin` keyword ✓, and the npm name `dsh-tinytitan`
unclaimed ✓. **Submitted 2026-09-14:** the `dsh-plugin` topic is set on the
repository (it was the only topic there) and
[PR #5094](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/5094)
adds the one data file — +6/−0, mergeable, fork kept level with `main`. Before
opening it, the catalogue's own tooling was run against that fork:
`validateEntries()` clean over 3,633 entries with the filename matching
`slugFor(url)`, `generate-readme.mjs` regenerating the entry into both READMEs,
`awesome-lint` at **79 warnings / 0 errors — identical to a pristine `main`
checkout** (a first run in the fork clone showed an extra `awesome-github` error
that came from that clone's remote layout, not the entry), `added-dates.test.mjs`
3 passed, and `build-site.mjs` producing **3,633 rows × 2 locales** with detail
pages at `docs/p/Pummelchen/TinyTitan--plugins-dsh-tinytitan/` and sitemap entries
in both locales. One trap came out of it: **`build-site.mjs` parses the generated
READMEs, not `data/plugins/*.yml`**, so a yml-only submission builds a site
missing its own entry until `pr-check.yml`'s regeneration step is replicated — a
local row count one below `readEntries()` is that, not a dropped entry. What
remains: `npm publish` (optional for listing, and the operator's npm account) and
the catalogue maintainer's review, plus an optional `screenshots.json`.

### The `thread-sanitizer` gate is intermittent

**2026-09-14.** The job fails on some commits and passes on others with the same
Swift: it reported `data race HTTPServerSupport.swift:106 in closure #1 in
SSEOutbox.next()` on `6f469e1` and passed on `a1ad1be`, which changes only the
v5.5 release notes. Two local instrumented runs are clean — the targeted
`--filter ResponsesAPIHTTPTests` (9 tests) and the full
`swift test --no-parallel --sanitize=thread` (1523 tests in 234 suites, 392 s,
exit 0). `SSEOutbox`'s state is fully lock-guarded and the read frame is
compiler-generated/NIO, so the shape is benign — but an *intermittent* report is
exactly what the gate exists to catch, and a flaky gate reddens unrelated pushes.
Next: reproduce it under load, or with `TSAN_OPTIONS=halt_on_error=0` so every
report is collected, and then fix it, document a suppression, or narrow the
scope. Deleting the job is not one of the options.

### The expert cache cannot be unwired on the models that wire it

**2026-09-14.** `TINYTITAN_KEEP_WIRED` can only turn the wiring *on* —
`ModelProfile.resolve` reads `if env["TINYTITAN_KEEP_WIRED"] == "1" { profile
.keepExpertCacheWired = true }` — while the Qwen3.8 and 35B profile rows already
set it to true for the measured time-to-first-token win. On a 24 GB Mac the
result is a 12 GiB cache that cannot be paged out, measured at 14.72 GB RSS and
11% system-wide memory free with the server idle, which is what makes CoreAudio
glitch while a model is loaded. A `TINYTITAN_KEEP_WIRED=0` path (or a launcher flag
for it) would let an operator trade that TTFT win for a pageable cache. The
half-of-RAM warning added the same day is a different lever and does not help
here: it only fires for an explicit `--ram`, and the default already sits at
that line.

**The dense-GPU item that used to open this section is closed** — the dense
Qwen 3.5 models run on both engines now, and the engine is a per-request
choice for them; the full account is
[the GPU port](#the-dense-qwen-35-models-on-the-gpu-engine) under Recently
closed.

### Release 5.3 — tagged but never published; superseded by 5.4

**2026-09-14 — resolved by shipping the content as 5.4.** 5.3's code was
complete; only the gate record and the publish were missing, and the blocker was
never the release. It was the storage provider: Dropbox had made most installs
online-only on a nearly-full volume and then refused to fetch them
(`FP -1004 "Sync paused" … domain: serverUnreachable`), so `ornith-4` and then
`qwen38-8` could not be read and the phase reported
`parallel expert read failed: Operation timed out`.

Leaving Dropbox removed the cause permanently. What the next session found, and
the state it left:

| Piece | State |
| --- | --- |
| Checkout | moved out of Dropbox to `~/Downloads/TinyTitan`; no Dropbox copy remains, so `models/` now exists on one disk |
| Hydration | **complete** — zero dataless files; every file each manifest declares is present at its declared size, and every `manifestSha256` matches its receipt |
| Install set | **11 installs**, not 19: the Ornith 1.5, Qwen 3.6 and Qwen-AgentWorld 35B installs (6 golden targets plus their MTP sidecars) were **deleted deliberately to save disk and must stay deleted** |
| Golden targets | **4 of 10 present** — `katcoder-4`, `katcoder-8`, `qwen38-4`, `qwen38-8`; `ornith-4/8`, `qwen36-4/8`, `agentworld-4/8` are absent |
| Receipts | all 11 were path-bound to the Dropbox root, so **0 loaded**; re-issued in place on 2026-09-14 (`--verify-install` re-hashes the payload; no re-download) |
| `.build` | rebuilt from scratch — the old products carried the Dropbox absolute path |
| Publish | 5.3 is **not** published and will not be; its content first shipped to users as 5.4 |

**The rule this leaves behind.** Verification uses only the installs already in
`models/` and never fetches a missing one. `tools/release.sh` now reports every
unchecked target by name, refuses to publish unless the notes name them, errors
on an installed model that no gate covers, and fails if the golden phase changed
`models/` at all. `docs/release-process.md` §5 states it; do not reintroduce a
download, conversion or re-install as a way to make a gate pass.

### The six dense installs have no golden baseline

**Found 2026-09-14 by the new coverage guard on its first real dry run; closed
the same day.** Kept here as the record of how it was found.

The guard errors on an installed model that no `check_golden` line covers, and it
immediately failed on `models/qwen3.5_2B_4Bit`. The cause was not an oversight in
the list: `benchmark/golden/` held **ten** files, all for the five MoE families,
and there had never been a stored baseline for the dense Qwen 3.5 2B/4B/9B at
either width. So a release verified **none** of the dense installs — the opt-in
`TINYTITAN_DENSE_EQUIV` / `TINYTITAN_DENSE_GPU_EQUIV` tests were the only things that
touched them, and the release gate does not run those.

**Closed** by capturing all six while the installs were present
(`a5b9ae2`): targets `qwen35-{2b,4b,9b}-{4,8}` in `tools/golden-baseline.sh` and
in `release.sh`'s `check_golden`, the six removed from `NON_GOLDEN_INSTALLS`
(which now holds only the MTP sidecar), and six stored baselines each re-checked
byte-identical. The gate now checks ten baselines on this machine: four MoE plus
six dense.

**The constraint that made this urgent, and that governs it from here:** a
baseline can only be captured while its model is installed, and `models/` is
pruned for disk. The checked set therefore moves with whatever is on the machine
— a target with no install is reported as *not checked* and named in the release
notes, and its stored file stays in the repository for whenever the install
returns. Never delete a stored baseline because its model is currently absent.

### KAT-Coder-V2.5-Dev: four converter/loader bugs fixed, then the ordering bug the install exposed

> **Status, 2026-09-13 — RESOLVED, KAT is supported at both widths.** The four
> converter/loader bugs below were fixed first, and the conversion that followed
> produced an install which passed every structural check and generated nonsense;
> that turned out to be a **fifth** bug, the converter filing routed experts by
> arrival order instead of index, and it is fixed in `862241d` (see
> [RESOLVED — the converter fused experts in arrival order](#resolved--the-converter-fused-experts-in-arrival-order)
> below). Both installs are in `models/` —
> `kat-coder-v2.5_35B_A3B_4Bit` and `..._8Bit` — with 256 experts per layer,
> `expertStride 1769472`, 41 packed expert files, verifying receipts, verified
> continuations at both widths, and a stored golden baseline per width
> (`katcoder-4`, `katcoder-8`, checked in `tools/release.sh`). Measured on the
> base M3: **17.86 tok/s** at 4-bit, **6.91** at 8-bit. The consumer installers
> cover both (`tools/install_models.sh katcoder`, `katcoder-8bit`, or
> `katcoder both`).

#### The four bugs (all fixed, with tests)

| # | Where | What was wrong | Fix |
| --- | --- | --- | --- |
| B1 | `TinyTitanRepack/Core/Format/IndexLoader.swift` (`maximumIndexBytes: 4 MiB`) | Refused KAT's **9.7 MB** snapshot index. The bound scales with `tensors x key length` and the converter's renames roughly double key length; the literal came from replacing `Data(contentsOf:)` with a bounded read, not from a measurement. `RemoteSnapshotLoader` had **the same 4 MiB cap copied in**, so neither the local nor the remote install path could build KAT. | Raised to 64 MiB (matching the repo's other metadata caps); the remote loader now references the same constant so the two cannot drift. |
| B2 | `TinyTitanRepack/Core/Writing/ResidentWriter.swift` (`BoundedScratch.defaultLimitBytes`, 1 MB) | Refused a resident index of ~4.2 MB. `BoundedScratch` is documented as the **per-worker staging** budget; the resident index is the finished output and scales with the expert count. | Bounded by `GTurboFormatV1.residentIndexMaxBytes` (32 MiB), the same constant `GTurboResidentIndexCodec` and `VerifiedInstallTool` enforce on read. |
| B3 | `TinyTitan/Infrastructure/ModelIO/ManifestReader.swift` (`defaultMaxBytes: 4 MiB`) | The runtime refused to **load** the install with `manifest.json size 6248789 exceeds metadata cap 4194304`, after `--verify-install` had already accepted the same file against its own 64 MiB cap. The manifest's `quant` table carries one entry per differing-width tensor. | Raised to 64 MiB; `VerifiedInstallReceiptReader.defaultMaxBytes` now references it, and a cross-module test asserts runtime == repacker so they cannot diverge again. |
| B4 | `tools/prepare_agentworld.py` | **The important one.** KAT ships routed experts **unfused** (`model.language_model.layers.N.mlp.experts.E.{gate,up,down}_proj.weight`, 30,720 tensors), but the converter only fused the `experts.gate_up_proj` spelling, and `RepackPlanner.routedExpertRole` only recognises `.mlp.switch_mlp.`. So **every routed expert was classified as a resident weight**: the built install declared `expertsPerLayer: 0`, had no `packed_experts/layer_NN.bin`, and would have kept all 256 experts per layer **in RAM instead of streaming them from SSD** -- defeating the entire point of TinyTitan. It was loadable, which is the dangerous part. | New `FusedExperts` accumulator stacks each layer's 256 per-expert tensors into the fused `switch_mlp.{gate,up,down}_proj.weight` form the repacker and runtime already understand, so KAT follows exactly the Qwen 3.6/AgentWorld path. It is bit-exact (group-64 quantization is last-dimension only), releases a layer as soon as its last expert lands (peak ~1.5 GiB), and `main` refuses to write the index if any layer is incomplete. `--plan` now reports the consolidation. |

#### Verification evidence

- **The fusion is bit-exact and correctly ordered**, measured directly:
  quantization of a stacked `[E, F, H]` tensor is byte-identical per expert to
  quantizing each expert alone (`packed`, `scales` and `biases` all compared),
  and expert ordering is preserved (checked through the biases, which is where
  an affine offset lands).
- **A conversion built with B4 ran to completion**: 20.0 GB, 13 shards, exit 0.
  The snapshot index has **all 40 layers** with `switch_mlp` gate/up/down at
  **256 experts each** (120 tensors per role) and **zero** leftover
  `mlp.experts.N` names. That snapshot was then lost (below).
- **B1–B3 have regression tests that reproduce the production error**: with the
  old 4 MiB bound restored, `IndexLoaderSizeTests` fails with the exact
  `size ... exceeds 4194304-byte cap` message; `ResidentWriterTests` pins the
  format ceiling and both sides of it; `ManifestReaderTests` pins runtime ==
  repacker. The release binary was also checked directly to accept a 13.5 MB
  index.
- **Full suite green on the fixed tree**: `swift test --no-parallel` →
  **1470 tests in 228 suites passed**, plus `tools/lint.sh` clean.
- **Install receipts re-issued after the checkout move**: all **17/17** installs
  verify (`reissued ok=17 fail=0`). No install was lost to the move.

#### The download is the whole critical path: what was tried, and what worked

Four things were changed to get the 69 GB checkpoint down this link, and each
was measured rather than assumed:

| Attempt | Result |
| --- | --- |
| HTTP/2 (the default) | Unusable: the host resets the stream every few seconds (`curl: (92) HTTP/2 stream N reset`), so the run lived in retries. 214 KB/s over a 90 s sample and it never finished the range. |
| HTTP/1.1 | 908 KB/s over the same range and it completed. Forced from then on. |
| Concurrent connections | **This beats the throttle.** The host limits *per connection*: while one download ran at 205 KB/s, a second beside it added 488 KB/s. A pool of three holds ~2.2 MB/s aggregate. |
| **The Intel VPS as a relay** | **Tested and rejected -- do not retry.** The VPS pulls from Hugging Face at **40 MB/s** (5.37 GB in 45 s), but this Mac pulls *from the VPS* at **1.40 MB/s**, the same as from Hugging Face. The Mac's own link is the ceiling, so no relay can help. |

The last change is the one that makes the run possible at all. A single
connection cannot hold 5.3 GB: the host truncates the response every few
minutes (`curl: (18) end of response with N bytes missing`). Downloading whole
files made every truncation cost everything, so a run could never finish -- the
attempts were shorter than the interval between truncations. Shards are now
fetched as **64 MiB ranged requests**, each length-verified before it is
accepted, and a partial file is resumed at its own offset. Byte ranges do work
(the CDN answers 206), and a truncation now costs one chunk.

Resuming is safe *because of the length check*: the dangerous case -- curl
appending a fresh copy to a truncated prefix -- yields a file whose size is not
the header's, so it is rejected instead of decoded into silently wrong weights.
The expected size is derived from the shard's own header (8 + header length +
the last tensor's end offset) and cross-checked against the CDN's
`Content-Length`; the two agreed exactly on every shard checked.

#### The operator error, recorded rather than hidden

The first fully-correct 4-bit snapshot was deleted by this session when
`.build` was removed to clear a stale SwiftPM module cache (the move to
`…/Dropbox/Coding/TinyTitan` had left precompiled modules bound to the old path).
The conversion had been writing to `.build/katcoder-affine-4bit`, so the
snapshot went with the cache. The handover's own note calls `.build`
disposable, which is true of build products but was not true of a conversion
output stored inside it. **The re-run writes to `.katcoder-snapshot/` and
`.katcoder-work/` (outside `.build`, and listed in `.git/info/exclude`) so no
build cleanup can touch it again.** Cost: one 69 GB re-download.

#### RESOLVED — the converter fused experts in arrival order

> **2026-09-13, fixed in `862241d`.** The fault was in
> `tools/prepare_agentworld.py`'s expert accumulator, and it is the kind that no
> downstream check can see.
>
> **The bug.** KAT ships routed experts one tensor per expert, and the converter
> stacked them into the fused axis the repacker packs. It did so by **appending**,
> which is only correct when the experts arrive in ascending index order. They do
> not: the checkpoint index is lexicographically sorted, so layer 0's experts
> arrive `0, 1, 10, 100, 101, … 109, 11, 110, …` -- **48 non-consecutive steps**
> -- and 12 of the 40 layers also split their experts across two shards. The
> fused axis was therefore ordered by *arrival*: expert 3's weights sat at index
> 0, expert 0's at index 1, and so on. The runtime routed to expert *k* and read
> expert *j*'s weights.
>
> **Why nothing caught it.** Every expert's bytes matched the checkpoint exactly;
> the shapes, the manifest, the `packed_experts` layout and
> `validateRoleUniformity` were all right; the receipt verified; and
> `gturbo_diff_snapshot` reported all 613 residents byte-identical. The model
> answered fluently and *partly* correctly -- "the capital of France" appeared,
> then collapsed into repetition -- at **both** 4-bit and 8-bit, because the
> logits were computed from the wrong experts. A byte-faithful conversion of the
> wrong arrangement.
>
> **How it was found.** Not by reading. A **control conversion** of Qwen 3.6 --
> the same geometry, whose source ships experts already fused -- through this
> same converter answered correctly (" Paris, a city renowned for its rich"), which
> isolated the fault to the per-expert path. Comparing **expert 255** rather than
> 0 or 1 against the checkpoint then exposed the ordering. Two earlier readings
> of this code had called the fusion correct because they spot-checked experts 0
> and 1 -- which happen to arrive first. That is the lesson worth keeping: for an
> ordering bug, spot-checking the first elements is worse than useless, because
> it produces false confidence.
>
> **The fix.** The accumulator preallocates the expert axis and files each expert
> at its own index, rejecting a duplicate rather than silently overwriting. Both
> widths were rebuilt from the checkpoint and re-installed:
>
> | prompt | before | after (4-bit and 8-bit) |
> | --- | --- | --- |
> | `The capital of France is` | `the capital of the capital of the capital` | **` Paris.`** |
> | `Once upon a` | `, the, the, the, the` | **` time, there was a young and curious`** |
> | `1, 2, 3, 4,` | `5, 6, 7,` | `5, 6, 7` |
>
> **The gate.** `tools/lint.sh converter` (part of `all`, which CI runs) feeds
> experts in shuffled order and asserts each lands at its index. Reverting to
> append reproduces `[3,0,7,1,5,2,6,4]` and fails it, so the bug cannot come back
> silently. It lives in `lint.sh` rather than the Swift suite because no Swift
> test can observe a Python converter bug.

#### (Superseded) VERIFICATION FAILED — the install is built correctly and generates nonsense

> **2026-09-13.** The conversion and install completed, and every structural
> check passes, but **the model's output is wrong**, so KAT is **not** supported
> and must not be described as verified. This is a correctness blocker, not a
> download or disk one.
>
> **What the run produced.** 69.33 GB checkpoint fetched (13/13 shards); a
> 20.04 GB snapshot; an install at
> `models/kat-coder-v2.5_35B_A3B_4Bit` (19 GB) whose receipt verifies
> (`Verified 47 files (20078208411 bytes)`).
>
> **The install is structurally correct — the bug that mattered is fixed.** The
> pre-fix build declared `expertsPerLayer: 0` with no `packed_experts/`; this one
> declares **256** experts, `expertStride 1769472`, **41 packed expert files**
> (`layer_00.bin` = 432 MB), `model_weights.bin` only 1.8 GB, and 17 GB of routed
> experts streamed from SSD. Snapshot: 40/40 layers, 120 fused tensors per role,
> **0 leftover per-expert names**.
>
> **The fusion itself is byte-correct — measured, not assumed.** Source expert 0
> was range-fetched from the checkpoint, quantized here, and compared against the
> snapshot's fused tensor: `packed`, `scales` and `biases` all matched exactly
> for `gate_proj`, `up_proj` and `down_proj`.
>
> **What is wrong.** Output is fluent but unrelated to the prompt:
>
> | prompt | output |
> | --- | --- |
> | `The capital of France is` | `the capital of the capital of the capital` |
> | `Once upon a` | `, the, the, the, the` |
> | `def add(a, b):` | `a, b` / `a, b` |
> | `1, 2, 3, 4,` | `5, 6, 7,` (**correct**) |
> | `The three primary colors are red, blue and` | `, and the three primary colors are red, blue and,` |
>
> The pattern is **prompt echoing / no context integration**. A trivial counting
> completion is right; anything needing context collapses. On the same runtime and
> the same prompt, `qwen-agentworld_35B_A3B_4Bit` opens a proper think block, so
> the runtime is sound.
>
> **Ruled out, each by measurement:** the runtime (two other installs answer
> "Paris" correctly); expert fusion (byte-compared against source); the `arch`
> block (**byte-identical** to AgentWorld's); rope parameters (identical
> `partial_rotary_factor 0.25`, theta 10M, `mrope_interleaved`); the tensor
> inventory (full-attention vs linear-attention layers both complete, q/k norms
> present); norm folding (layer-0 input norm mean ≈ 1.03, i.e. folded);
> quantisation widths (`quant_bits` matches what is packed); and the router's
> representation (`router: 8` with no per-tensor entry is exactly what the
> working AgentWorld install has, so it is **not** the cause).
>
> **Not yet ruled out / next probes, in order:** the attention and GDN tensors'
> *values* as opposed to their presence; whether a shorter-than-prompt context
> (positional) fault sits in the full-attention path that only the 4th layer
> uses; and a differential conversion where a *known-good* model
> (AgentWorld/Qwen 3.6) is re-run through this exact path and its output compared
> — which needs a fresh conversion from source, since no local snapshot exists
> for them.
>
> **Cost note:** diagnosing this further wants the source checkpoint available
> for reference comparisons, which means re-fetching. The artifact itself is
> correct enough that a fix to the runtime path would not require re-downloading.

#### Remaining tasks

> **The earlier pause is over: the checkpoint downloaded (13/13), the snapshot
> was written (20.04 GB) and the 4-bit install exists and verifies.** The task
> list below is therefore superseded where it says "paused" or "blocked on 1".
> The real blocker is now the verification failure above.

| # | Task | State |
| --- | --- | --- |
| 1 | 4-bit conversion | **DONE** — 20.0 GB, 40/40 layers × 256 experts, fused correctly |
| 2 | 4-bit install | **DONE** — `expertsPerLayer: 256`, 41 packed expert files, receipt verifies (47 files) |
| 3 | Real-model verification, 4-bit | **PASSED** — the three oracle continuations behave; `katcoder-4` baseline captured and re-checks identical |
| 4 | Receipt | **DONE** — re-issued and verified at both widths |
| 5 | 8-bit build | **DONE** — 36.9 GB snapshot, installed, `expertsPerLayer: 256`, receipt verifies |
| 6 | 8-bit verification | **PASSED** — same continuations; `katcoder-8` baseline captured and re-checks identical |
| 7 | App descriptors | **DONE** — both `converted(...)` entries with the per-width `sourceSnapshotHash`, `all`, `installerTarget`, `selectedDescriptor`; `AppModelInstallTests` now lists ten builds and passes |
| 8 | Docs flipped to supported | **DONE** — README, `Getting-Started`, `Features`, `Roadmap` |
| 9 | Root cause of the wrong output | **FOUND AND FIXED** — expert fusion was by arrival order (`862241d`), with a `tools/lint.sh converter` gate |
| 10 | Idea: stream KAT from Hugging Face directly | parked (a real feature, not scheduled) |

#### What the handover got wrong, and what to carry forward

The handover said KAT "is the geometry **and the code path** this runtime
already runs". The geometry and the config cross-check were right; the **tensor
naming was not**, and that assumption is exactly what hid B4 until a real
conversion ran. The cheap pre-flight checks in `docs/adding-a-model.md` all
passed and none of them could have caught it, because they inspect the config
and the index *namespaces*, not whether the routed experts are fused. The check
that would have caught it -- and which is now part of `--plan`'s output -- is:
**do the converted routed experts land under `switch_mlp`?**

Also worth carrying: an install that *loads and runs* is not evidence that it
was built correctly. KAT's wrong install answered nothing in this session
because the manifest cap stopped it first, but had that cap been permissive it
would have loaded, generated plausible text, and quietly ignored SSD
streaming.

#### KAT-Coder-V2.5-Dev: the pre-conversion research (kept for reference)

**2026-09-11.** Asked for as a new family member at 4 and 8 bits.
`Kwaipilot/KAT-Coder-V2.5-Dev` is `qwen3_5_moe` -- a Qwen3.6-35B-A3B
fine-tune -- so it is the geometry and the code path this runtime already runs
for AgentWorld and Qwen 3.6 (2048 hidden, 40 layers, 256 experts at top-8,
gated DeltaNet with full attention every fourth layer). Its `rope_parameters`
block is AgentWorld's exactly (`mrope_interleaved`, `mrope_section [11, 11, 10]`,
partial 0.25, theta 10M), which is why the text path needs no new kernel.

**Checked before any download**, against the checkpoint's own index at the
pinned revision `7be56fe`: 31,333 tensors, none outside the three namespaces
`prepare_agentworld.py` knows, `lm_head.weight` present, and **no
`model.visual.*` and no `mtp.*`** -- the config declares a vision tower, the
checkpoint does not carry one, so `skipped()` removes nothing. `--plan
--bits 4 8` classifies the 4-bit build as 30,970 tensors at 4 bits with 2 at 8
(embedding and head) and 361 kept at bf16 (52 MB), the 8-bit build as 30,972 at
8 bits with the same 361 keeps, and puts the output at **20.0 GB at 4-bit and
36.9 GB at 8-bit** -- the latter identical to Ornith's and AgentWorld's 8-bit
outputs, which is what identical geometry should give. Both EOS ids its
`generation_config.json` lists (248044 `<|endoftext|>`, 248046 `<|im_end|>`)
already resolve as stop tokens in this runtime.

**Four checks done by reading, before any download** (all of them recorded in
`docs/adding-a-model.md`, because each has a failure mode that would otherwise
surface at the end of a 69 GB conversion):

- **The chat template is byte-identical to AgentWorld's** everywhere that
  matters -- ChatML markers, the `<tool_call>` block, the thinking block and the
  generation prompt -- with exactly two differences: AgentWorld carries an extra
  `audio` content branch, and a mid-conversation system message raises on
  AgentWorld where KAT renders it inline. The runtime renders with the model's
  own `chat_template.jinja`, so this also answers the roadmap's tool-call
  question: the dialect is the one the parser already handles on real output.
  Real-output checking still belongs to verification.
- **Every key the repacker's `loadQwen35MoE` requires is present** in KAT's
  `text_config` -- all seventeen `try i(...)` keys, `layer_types`, and both
  `rope_parameters` values.
- **KAT matches `crossCheckProductionQwen35MoE` exactly** (2048 hidden, 40
  layers, 16 heads / 2 KV, head 256, vocab 248320, theta 1e7, partial 0.25, 256
  experts at top-8, tied head false, gate true, the same 3-linear-then-full
  mask), so the repacker's strictest config check will treat it as the
  production geometry rather than an unknown variant.
- **The tokenizer sidecar is complete for what each side needs**: the two
  required files are present, `special_tokens_map.json` and
  `chat_template.json` are absent but optional (the converter skips a missing
  optional file), and `chat_template.jinja` -- which the runtime requires and
  errors without -- is there.

**Landed:** the converter's pinned `katcoder` entry, the installer catalogue
(`katcoder`, `katcoder-8bit`), the launcher's key/stem/label and its fallback
list, the served id `kat-coder-v2.5` with its display name, and ModelProfile
rows for both widths. The naming was cross-checked rather than assumed: the
installer's two directory names, the launcher's `katcoder` stem and its
no-server fallback catalogue all resolve to
`kat-coder-v2.5_35B_A3B_{4,8}Bit`, verified by sourcing `tools/tinytitan_models.sh`
and resolving the key (the launcher's help and unknown-model error name it
too). No other place in the tree enumerates models: the app's only list is the
descriptor table below, and `AppModelLocation` composes paths from the
directory name. The rows carry **KAT's own temperature (1.0)**, not
Qwen 3.6's 0.6: its `generation_config.json` specifies 1.0 / top-k 20 /
top-p 0.95, and a fine-tune does not inherit its base's sampling by default.
The cache budget, prefetch depth and wired cache are **inherited from the
identical geometry, not measured on this install** -- stated in the row's
comment rather than implied.

The golden targets are declared ahead of the install, which is deliberate: the
check skips a target whose directory has no receipt, so the release gate stays
green here, and the first machine that installs KAT cannot release without
capturing its baseline. `--check katcoder-4` today fails closed with
`no verified install at models/kat-coder-v2.5_35B_A3B_4Bit`.

**Pending, in order** (superseded on 2026-09-12 by the status block at the top
of this entry -- kept because it records what was expected before the
conversion ran):

1. The conversion and the two installs, after the checkout has been moved to
   its final path (an install receipt is bound to an absolute path, and this
   move invalidates all of them; `Getting-Started` has the re-issue command).
   **Done 2026-09-12**: the receipts were re-issued, 17/17 OK.
2. The app's two install descriptors. Their `sourceIndexSHA256` is the
   **converted snapshot's** index hash -- the value the install manifest
   records as `sourceSnapshotHash` -- so it cannot be pinned before the
   conversion, and the descriptors land with the install. **Still pending, and
   the pre-fusion value `cd431080…` must not be used**: the fixed converter
   changes the index, so the hash has to be read from the new install's
   manifest.
3. Real-model verification (the continuations this project uses) and the first
   measured row. **Still pending**, blocked on the install.

**Two deviations from the checkpoint's own recommendations, stated rather than
hidden.** Its card and `generation_config.json` use `presence_penalty: 1.5`;
this runtime implements exactly one value, `0.0`, and refuses others by name, so
KAT runs at 0.0. That is a sampler change with a numerics argument to make, not
a config line, and it stays on the roadmap as the one genuine capability gap.
Its template also accepts `preserve_thinking` (keep reasoning from *historical*
turns instead of only the latest), which has no equivalent here: TinyTitan renders
the latest turn's thought, as it does for every Qwen-family model. Both are
inherited limitations of the platform KAT is joining, not regressions -- and
neither is measured yet, so neither is claimed to be harmless. The
`qwen3_coder` tool-call dialect also remains unchecked against real output.

The brief that covered this work -- what is verified, the receipt loop after a
move, the conversion and its checks, the disk decision and the traps -- lived in
a KAT-era handover document. Those handovers were deleted on 2026-09-14 and the
traps that still bite were folded into `docs/handover-tinytitan.md`, which is the
one current brief.

**Disk is the constraint on the 8-bit build, and it is arithmetic now, not an
estimate.** The volume holds 473 GB of installs with 70 GB free. Both builds run
the same way: at most two source shards in flight (~11 GB), then a snapshot and
an install that exist at the same time, so:

| Build | Shards | Snapshot | Install | Peak |
| --- | ---: | ---: | ---: | ---: |
| 4-bit | ~11 GB | 20.0 GB | ~20 GB | **~51 GB** -- fits in 68 GB |
| 8-bit | ~11 GB | 36.9 GB | ~35 GB | **~83 GB** -- does not |

After the 4-bit install lands, roughly 50 GB is free, so 8-bit is short by about
33 GB. What can be freed without deleting a model is about 1 GB (the staged
release under `.build/releases` and test logs) -- the 6.9 GB of `.build` is
mostly build products that rebuild, and 3.2 GB of it is the dense 2B snapshots
the CPU equivalence gate runs against, so it is not free space either. My own
temporary files are ~25 MB; `/private/tmp` is 6.9 GB but almost all of it
belongs to other checkouts. That leaves a model:

| Candidate | Frees | Rebuild cost |
| --- | ---: | --- |
| One 35B-A3B 8-bit install (`ornith15-8bit`, `qwen36-8bit` or `agentworld-8bit`) | 34 GB | ~70 GB streamed through the converter, then the install |
| `qwen3.8-flash-next_125B_A6B_8Bit` | 220 GB (162 GB for the 4-bit) | the 125B conversion, hours and a much larger stream |

**Correcting an earlier figure in this entry:** the 125B installs are 162 GB and
220 GB on disk (174 GB and 236 GB of manifest payload), not "125-162 GB" as
first written here. 125 is the parameter count, not the install size.

This is recorded rather than worked around: nothing here deletes an existing
install, and the converter streams shards instead of staging the 69.3 GB
checkpoint, which is already the reason the peak is not 90 GB larger.

Numbering follows `docs/v4.6-optimization-inventory.md`, which holds the full
detail for each.

For model and interface work that people have asked for but nothing here
commits to — KAT-Coder-V2.5-Dev, the Open Responses specification, an iPhone
app, and DeepSeek V4.1-Flash — see the [Roadmap](Roadmap). It is deliberately
separate: this page records work that is real and its state, that page records
what each request would actually take.

| # | Item | Gate | Risk |
| --- | --- | --- | --- |
| 3 | chunk-1024 ANE variants | ANE prefill engages below 4,096 tokens without losing to GPU | low |
| 4 | MoE prefill tiles | one GPU counter profile before any kernel work | low |
| 9 | exact block-wise attention merge | matches dense within fp16 tolerance; a today-refused prompt completes | low |
| 10 | online in-process A/B tuner | converges to the known-good config; never latches a regression | medium |
| 11 | adaptive resident/ring split | beats best-fixed at ≥2 budgets; hit rate ≥ 89.7% | higher |
| 12 | churn-stable residency priority | fewer evictions at equal-or-better hit rate | low |

**Items 9–12 come from
[`RaymondHuang210129/llama.cpp-adaptive-kv-streaming`](https://github.com/RaymondHuang210129/llama.cpp-adaptive-kv-streaming)**
(branch `feature/adaptive-kv-stream`). That is research code validated on one
GPU, one model, one quantization pair and one server slot; none of its
benchmark numbers are reproduced here or relied on.

Item 9 was written to remove a limitation that no longer exists. `599d454`
refused contexts past the window where dense attention is exact, but the QSA
indexer was implemented the same day — `f5b1720` on decode, `23eb4c4` on
prefill — and the gate is now unreachable: `requireQSAExact` throws only when
`qsaIndexer` is nil, and `qsaIndexer` is non-nil exactly when the sparse
indexer is enabled, which is the same condition that makes `qsaExactness`
non-nil. So **nothing is refused today** for this reason. Exact block-wise
merging is still worth having on its own merits — it would make attention over
arbitrarily long KV exact in bounded memory, and it is arithmetic rather than
CUDA, so it ports to Metal — but it is no longer unblocking a shipped refusal.
The doc comment at `RealForwardRunner` says the same thing: the gate "only
fires for a family that declares a sparse indexer without one being built —
which nothing does today".

Item 10's minimum-gain threshold in the source is 0.5%, which is far inside our
noise floor and **must be re-derived** before the tuner decides anything.

### The CPU side-engine, as memory's resident helper

The memory **store and its guard ship**; the Qwen 3.5 2B is not yet wired in
as the resident service that proposes and checks facts. What exists is the
measurement that decides the design: with a 35B generating, one CPU thread
costs it **3%** (inside the noise) and still yields ~7 tok/s of 2B, two threads
cost 13%, and past that the two engines take turns at the memory controller.
So engine width is a *scheduling* decision — one thread while a person waits,
four in the gaps — which is the opposite of what "the CPU is idle" predicts.

What a 2B can be trusted with is also measured, and it is narrow: asked to
decompose a 1,500-character fact and return the surviving clauses it echoed
its input in **38 of 47** answers, but asked **one clause at a time** —
"did the person state this?" — it scored **92%**, kept 28 of 30 of the person's
clauses and rejected 7 of 8 model inventions. One decision per call, a closed
answer set, and no lazy branch; the five prompt rules are in
`docs/side-engine-tasks.md`.

Still missing before it ships: the resident service, the scheduler that reads
whether a client generation is in flight, and T2–T5 (durability, contradiction,
supersession, duplication), which are designed but unmeasured.

### Also planned, from the Qwen 3.8 port

- **Move the QSA indexer selections to the GPU.** They run on both prefill and
  decode now, so neither long prompts nor long generations are refused, but
  both selections are host computations behind a barrier. The current code is
  the reference to optimize against.
- **Raise the expert slot budget.** At 512 experts and top-10 the route trace
  gives 65% hit at the default 64 slots and 78% at 128, where it saturates —
  against Qwen 3.6's 93.6% at 256 experts and top-8. 128 slots costs 15.8 GiB
  resident, so this is a memory decision, not a code one.
- **Issue the n-gram gather a token ahead.** It sits inline on the decode path.
  Recorded for completeness only: 5 KiB a token against the experts' hundreds
  of megabytes, so it is not where the time is.

### What does *not* transfer from the KV-streaming work

Recorded so it is not re-litigated: the transport design (pinned host to VRAM
over PCIe, `cudaMalloc` pools, Unified Memory interplay) and the residency cost
model. Unified memory has no VRAM/host split to manage, our bottleneck is NVMe
to RAM under `F_NOCACHE`, and their planner assumes every KV page is needed
every token. Routed experts are sparsely selected — ten of 512 — and reused, so
our problem is prediction, not bounded full scans.

### Requested app features (from issue #5)

The icon request in issue #5 also listed three Fieldfare features the requester
would like here. They are separate from the icon, which is done and shipped in
5.4, and are recorded so they are not lost:

- **Image upload** — a prompt that carries an image. Note this is a runtime
  feature rather than wiring: every model here is text-only, the Qwen 3.5 9B
  among them (its vision tower is deliberately not repacked), so nothing in the
  current engine can consume an image.
- **Conversation history** — durable, resumable conversations in the Mac app.
  The server already has stored Responses and the app has "Last run"; what is
  missing is a per-conversation history the UI persists and reopens.
- **LaTeX rendering** — typeset math in responses. `ResponseMarkdownRenderer`
  exists on the app side, so this is a renderer feature with no runtime impact.

Not scheduled, not sized, and not a commitment.

---

## 3. Blocked on hardware or disk

| Blocked | Needs |
| --- | --- |
| Validation on M1, M2, M4, M5, M6 | those machines |
| ANE behaviour across chip generations | same |
| Qwen3.8-Flash-Next 8-bit build | *not* disk -- see section 6, the runtime cannot execute it |
| Long-context parity beyond the exactness window | a machine that can hold the bf16 reference (~360 GB) |

**The chip-range claim is the one to watch.** The README and wiki state M1
through M6; all published measurements come from a single M3. Nothing is known
to be wrong on other chips — nothing has been tested on them. Treat the range
as a design intent, not a measured result, until someone runs the benchmark
suite on other hardware.

Long-context behaviour for Qwen 3.8 is verified only at a *lowered* budget,
where the sparse path engages after 67 tokens. The arithmetic is identical at
2,051, but nothing has been diffed against a reference at that length because
the reference cannot hold this model.

A related harness limit, not hardware: **steady-state decode past the ANE
handover transient has never been measured.** Every decode figure in the ANE
work is a ~60-token window, because the pinned benchmark prompt hits
end-of-turn early and cannot be made to generate more.

---

## 4. Unexplained observations

Open questions with real measurements behind them and no accepted cause.

### Two engines, one install, two answers at 4-bit

**2026-09-11, "Capital of Paris" matrix, three repeats each.** Qwen 3.5 2B
4-bit, asked the ambiguous prompt, answers *degenerately* on the GPU path --
"The capital of France, and the capital of the country **France**, is
**Paris**. Paris is the capital and capital city of France. It is the capital
of the French Republic and the capital of the French Republic." -- and cleanly
on the CPU path with the same weights: "The capital of France is **Paris**.
Located on the left bank of the Seine River..." (51 tokens). The GPU text is
identical in all three repeats, and the plain control question is clean on both
engines ("The capital of France is Paris.", 8-9 tokens), so this is not
sampling noise and not the prompt alone.

The port's equivalence gate is what makes this a puzzle rather than a bug
report: it drives both engines from the same prompt and the layer dumps agree
-- L0-L2 matched the Python reference to bf16 rounding, and after the width fix
L3's `v` matched exactly. Greedy decoding needs only one near-tie to diverge,
and at 4-bit this one diverges into a repetition on the GPU path. What is
unexplained is which near-tie, and how close a tie has to be for the two engines
to disagree; the gate compares dumps, not the argmax of the final logits.
Measurements: [One Prompt, Every Model](Capital-of-Paris-Smartness), prompt 1, rows 1-2.

### AgentWorld 8-bit thinks with the switch off

**2026-09-11, "Capital of Paris" matrix.** Qwen AgentWorld 35B-A3B 8-bit, asked
that prompt with the server's `--reasoning off`, spends its whole 128-token cap
inside a `<think>` block and stops there (`finish_reason: length`); the re-run
reproduced it exactly (128 tokens, 9.02 tok/s). The 4-bit install under the same
server answers in 8 tokens (`stop`).

The template is not the difference, and neither is the request path: both
installs carry a byte-identical `chat_template.jinja`, which with
`enable_thinking: false` renders a *closed* `<think>\n\n</think>` block, and the
only differing sidecar is `config.json`'s quantization spec (4-bit honours two
8-bit overrides -- embedding and head -- and 8-bit is uniform). So the 8-bit
weights reopen a block the prompt had closed. It is not a runaway either: at a
512-token cap it stops by itself at 482 tokens with the answer after the closing
`</think>`.

**What the model does to a client is fixed** (**C90**): a thought the model
starts while the switch is off is reasoning, not the answer, so it rides
`reasoning_content` and the server logs `thinking off, but the model wrote N
characters of reasoning` on the request's line. Before that fix the scaffold
arrived as `content` and a client capping tokens got a thinking transcript where
it expected an answer.

**What stays unexplained** is why two widths of one checkpoint disagree this
sharply, and what the catalog should advertise: `/v1/models` offers `off` for
this install as for every other Qwen 3.6-family one, and for the 8-bit install
`off` still means "think anyway" -- it now says so in the log and in
`reasoning_content` rather than silently. Three repeats make the shape of it
sharper: the thought appears on the ambiguous prompt only (3/3, 477 characters
each time), never on the plain control question, and never on the 4-bit install
of the same family. No cause is accepted; the report is
[One Prompt, Every Model](Capital-of-Paris-Smartness) and the raw rows are in
`benchmark/benchmark-results/capital-of-paris-20260911T1935/`.

### The ANE decode gap

Three hypotheses are tested and dead:

- handover wiring latency — 136 ms, cannot account for it;
- expert-cache eviction during prefill — wiring the cache across prefill
  measured identically, 3,139.9 ms of expert-I/O await against 3,128.7 ms;
- extra expert I/O — this was the documented claim and it is **false**. Decode
  reads the same bytes either way: 9.18 GiB at 70.5% hit with ANE off, 9.16 GiB
  at 70.6% with it on.

What differs is how long those identical reads take to complete: **859 ms of
await against 3,129 ms — same reads, 3.6x the wait.** The remaining candidate
is that Core ML's E5RT arenas are not actually returned at `releaseModels()`
and keep costing memory bandwidth or residency through decode. Nothing has
tested that.

### Residual −14.7% at 4-bit

After the allocation-time pin (`1b3fdfe`) the 4-bit ANE decode gap went from
−53.6% to −14.7%. The remainder is unexplained: first-token re-warm still
inside the measurement window, remaining ANE arena footprint, or drift.

### MTP width-2 verify cost

A width-2 verify measured **1.965x** a single token where the union model
predicts under 1.3x. Partly explained — `verifyGreedyPair` routes through
`executePrefillChunk`, so it runs the prefill machinery rather than the decode
scheduler — but **0.4–0.7x of the gap remains unaccounted for**.

---

## 5. Traps that have already cost time

Each of these produced a confident wrong conclusion at least once.

- **Renaming the checkout folder invalidates more than the model receipts.**
  `.build`'s *debug* half is compiled against absolute paths, and after
  `Downloads/NVMAI` → `Downloads/TinyTitan` it held 7,312 files naming the old
  path, so `swift test` died with `precompiled file …_Builtin_stdbool….pcm was
  compiled with module cache path '/Users/andreborchert/Downloads/NVMAI/…'`
  before a single test ran. `release.sh` surfaces that as `swift test did not
  report a passing run`, which reads like a failing test and is not one — check
  the test log for a compiler error. The release build had been rebuilt after the
  rename and was fine; only the debug tree was stale. The fix is to remove
  `.build/arm64-apple-macosx/debug` and let it rebuild: it is not a cache purge
  to make a gate pass, it is invalid build output. Every install receipt is
  invalidated by the same rename, for the same reason (absolute paths) — see 5a.

- **Benchmark noise is ±15% run-to-run.** Only interleaved within-run
  comparisons are load-bearing. Absolute numbers are not comparable across
  runs and must be re-taken on a verified-idle machine before publication.
- **Sequential config sweeps fake wins** through page-cache warming. Interleave
  arms, discard a warmup per arm, and always re-measure an unchanged config as
  a control.
- **GPU contention looks exactly like a regression.** A background game halved
  decode once. Check `ioreg` before believing any regression.
- **A full `swift test` starves `@MainActor` tests for 60–80 s.** Wall-clock
  waits in app tests are wrong by construction.
- **Top-k A/B is chaotic.** Compare sparse-selection paths at the first layer
  on shared input, never on downstream logits.
- **Dispatch-count arithmetic predicts cost badly here.** Folding two gates
  removed 192 encoders per token and recovered 0.59 ms, not the 3.8 ms that the
  usual ~20 µs per encoder implies — the real figure is nearer 3 µs.
- **Family constants silently carry over.** Four of five Qwen 3.8 porting bugs
  were Qwen 3.6 constants reused unchanged. Audit every baked function
  constant when adding a family.
- **The parity harness reads the same weights as the runtime.** Quantization is
  common-mode by design, which is a feature — but so is any weight-mapping or
  shared-architecture error, and those are then invisible. Ground-truth against
  `transformers`' own modules and against the source checkpoint, not only
  against the runtime.
- **Two false alarms from the Qwen 3.8 debug**, both measurement error, both
  worth not re-chasing: a "layer 0 GDN cosine 0.803" that compared a
  first-token reference against a position-1 dump, and a "PLE conv 2.6x
  magnitude" that compared a pre-silu value against a post-silu buffer.
- **A model install in a synced folder can be online-only, and then the golden
  gate fails with a runtime-looking error.** Found cutting 5.3. Dropbox had left
  seven installs with zero blocks allocated (`fileproviderctl evaluate <path>`
  → `isDownloaded = 0`), and every packed-expert read returned
  `parallel expert read failed: Operation timed out`, which `release.sh` reports
  as `golden baseline mismatch (<target>)`. It is neither a mismatch nor a
  runtime fault: `cat` on one of the files fails the same way, in 0.6–12 s. Two
  things make it look like a bug in the model — the message names a read failure
  inside the streaming pool, and the *first* target in the list still passes
  because that install happened to be local. Diagnose with
  `find models -type f -size +1M -exec stat -f "%b %z %N" {} \; | awk '$1*512 < $2*0.9'`
  before touching the runtime. Materializing is the fix (`cat <file> > /dev/null`,
  which is what the provider hydrates on, at ~2–15 MB/s); it needs the full
  install's worth of free disk, and a volume that is too full makes the provider
  refuse the fetch outright, so the failure mode appears with no disk-space
  message at all. Seven installs cost 24 GB to hydrate; the 125B 8-bit install
  would have needed 134 GB against 123 GB free, so `qwen38-8` was skipped by
  name for the 5.3 release rather than deleted from the gate's list — see
  `TINYTITAN_RELEASE_SKIP_GOLDENS` in `docs/release-process.md`.

---

## 5a. Renaming an install invalidates its receipt, and re-issuing loses the source

Two facts about `verified-install.json` that cost time on 2026-09-01 and will
confuse a provenance audit later.

**The receipt binds to an absolute path.** Renaming or moving an installed
model makes it refuse to load: *"the receipt was issued for &lt;old&gt; but the
model is now at &lt;new&gt;"*. The runtime is right to refuse -- it will not run an
unverified payload -- and the error names both paths and the exact fix. Repair
is `TinyTitanRepack --verify-install --input-gturbo &lt;dir&gt;`, which re-hashes in
place with no re-download: a few minutes for a 162 GiB install, seconds for a
1.4 GiB draft head. **Plan the re-issue as part of any rename**, not as a
discovery at load.

**A re-issued receipt drops `sourceRepoID`.** After re-issue the field reads
`None` and `toolVersion` becomes `TinyTitanRepack verify-install`. This is not
damage from the re-issue path being wrong -- Ornith installs nobody has touched
show the same, having been verified at some point too -- but it means a
re-issued receipt records *what the payload hashes to* and no longer *where it
came from*. Provenance survives in `sourceRevision`, which keeps the snapshot
hash, and in `manifest.json`'s own `sourceSnapshotHash`.

Practical consequence: **do not read `sourceRepoID` as evidence of origin.**
For the Qwen3.8 pair it is `None` on both the target and the draft head, and
both were nevertheless built from Qwen's own bf16 release -- the snapshot
hashes are what prove it.

---

## 5b. 8-bit for Qwen3.8-Flash-Next, and the seven families kept at 16-bit

**Shipped.** 8-bit was refused at load from `3e86f78` until the kernels were
given a path for it; it is now the model's *golden* build.

### Why it was refused, and what fixed it

`HyperConnection`, `PLEBlock` and `QSAIndexer` each constructed a
`DequantInt4GEMV` with no affine variant and no bit-width parameter, so an
8-bit install handed them 8-bit weights that they read as nibbles. It did not
throw: the install built, passed the snapshot verifier, loaded, answered
" Paris" and then degenerated. Each kernel now dispatches on width.

**The build pipeline was verified by that exercise**, which was the point of
running 8-bit before the 4-bit rebuild. It also found five defects, four latent
in code predating the day: an argument-parser loop that never terminated, a
tokenizer requirement that refused draft heads, an `entryKind` double-optional
that made a "file exists" test true for absent files, and a converter that had
**never** fetched tokenizer files -- every snapshot it ever produced would have
been rejected at repack, hidden because the 4-bit one was hand-repaired.

The lesson is not "be more careful". These paths had one caller and one
hand-held run; every assumption in them went unchallenged until a second
consumer arrived. The same shape recurred four more times during the promotion
work below.

### The 16-bit promotion, and why

8-bit exists for a different user than 4-bit does: someone with a correctness-
sensitive, time-insensitive job -- reviewing a design, fixing a subtle bug --
who will run the model overnight or on a dedicated machine and needs to trust
the output. For that user, speed is the cheap currency and quality is the dear
one. So eight tensor suffixes across seven families are carried at **bf16**
even in the 8-bit build, chosen by per-tensor error from
`tools/precision_probe.py` -- the tensors where quantisation error changes a
*decision* rather than nudging a value:

| family | params | what it decides |
|---|---|---|
| `mlp.gate` | 62.91M | which experts run |
| `ple.key_proj` | 26.21M | n-gram retrieval keys |
| `indexer.index_q_proj` / `index_k_proj` | 19.66M | which KV entries QSA attends to |
| `linear_attn.in_proj_a` / `in_proj_b` | 8.85M | GDN gating |
| `*_hyper_connection.block_inject_weight` | 3.93M | the write gate on every layer |
| `mlp.shared_expert_gate` | 0.12M | 1 row; highest measured error |
| **total** | **121.7M** | |

Every one of these is a **resident** weight. `model_weights.bin` grows by about
114 MB and the streamed expert files are byte-for-byte unchanged, so this does
not touch the decode I/O floor in 5c at all -- the cost is RAM and a little
compute, not bytes.

Promotion is decided in `prepare_qwen38.py:PROMOTE_TO_BF16_AT_8BIT`, checked
**before** the slot rules, because the runtime reads a promoted tensor's width
from its own dtype rather than from the slot it nominally belongs to.

### What promotion cost in defects

Four separate consumers had to be taught the same lesson, each found only after
the previous fix: `encodePrimaryGEMV` (8-bit builds skip the fused GDN path
entirely), `encodeAffineProjection`'s batched MPP/QMM, the `prefillGateProjection`
closure, and the PLE batched projection closure. Each one read scale and bias
pointers out of a struct that a promoted tensor does not populate.

Three of the four surfaced as NaN at `L0_attn_out` and were quick. **The fourth
was not**: it produced fluent output on most prompts and truncated on some.
"What is a mutex?" and a haiku both answered correctly while "Explain what a
mutex is and when you would use one." ended the turn after one token -- a
corrupted PLE injection does not always overwhelm a strong prior. Probe count
did not find it; **prompt diversity** did. Sequential prefill was correct
throughout, which localised it to the batched path both times.

### Verification standing behind the golden

- install audit: 497 8-bit entries, 582 bf16, 0 problems
- full-stack parity against the numpy reference, all 48 layers, **stack-out
  cosine 0.99999**
- 10-prompt sweep on the batched path, all coherent (arithmetic, code,
  translation, factual recall)
- `qwen38-8` golden captured and re-checked identical; `qwen38-4` golden still
  reproduces, so the shared-kernel changes did not regress 4-bit

**Not measured:** the decode throughput cost of the promotion, and the
end-to-end quality gain. The first is predicted small (compute-only, no extra
bytes) but the machine has been contended for days and this project has a
standing rule against timings taken under contention. The second was argued
from per-tensor error, not benchmarked -- there is no coding-quality harness
here yet, and this page's own rule is to label that rather than imply a number.

---

## 5c. Decode throughput has a hard ceiling

`docs/qwen38-decode-20tps-concept.md`. Decode reads 480 expert records of
2.77 MB per token -- 1.33 GB if every read missed. The cache measured
saturating at **78% around 128 slots**, and effective read bandwidth measured
**3.6 GB/s**, so 292 MB / 3.6 GB/s = **81 ms of I/O alone: a 12.3 tok/s
ceiling** for perfect engineering at the shipped geometry.

Overlap, prefetch depth, dispatch fusion and kernel work hide latency. **None
reduces bytes, and the floor is bytes over bandwidth.** Engineering is worth
6.82 -> ~12 tok/s (+75%); 20 tok/s needs an 86.5% hit rate at that bandwidth,
or 7.2 GB/s at that hit rate, and only three things cross it: more resident
memory, faster storage, or reading fewer experts -- the last of which changes
the model's output.

**Provisional.** The decode split for this model has never been measured;
everything but the cache curve and the 3.6 GB/s is derived. The concept states
what would falsify it, and this project has twice designed against estimates
wrong by more than an order of magnitude.

---

## 5d. The goldens only ever drove the CLI

Found 2026-09-02 while checking whether the 4-bit MTP head pairs with the
promoted 8-bit target. The pairing failed with

    tensor ...layers.0.mlp.gate.weight size 2621440 does not match expected 1310720

which is exactly the promoted bf16 router -- 512 x 2560 at 2 bytes against the
8-bit slot's 1. It looked like a fifth unpatched consumer of a promoted tensor.

**It was a stale binary.** `TinyTitanServer` was 15 hours older than the last
promotion fix: the whole four-bug loop in 5b had rebuilt `TinyTitanCLI` and nothing
else. On a rebuild the server loads the promoted model, and the 4-bit sidecar
attaches to it and speculates correctly (`mtp=on:384MiB`,
`emitted_per_pass=2.000`). Mixed-width pairing is supported by design --
`sharingTargetWeights` checks family, hidden size, vocab and lineage, never
width.

The reason it went unnoticed is structural, not careless. `golden-baseline.sh`
ran `TinyTitanCLI` exclusively, and its contention guard *refuses to run while a
server is up*, so no gate in the repository had ever executed a line of the
server path. It could drift arbitrarily far behind and every check would still
be green.

`tools/golden-baseline.sh --server` now closes it, and deliberately **stores
nothing**. A recorded server baseline would need re-capturing after every
intentional numerics change and could go stale exactly as the binary did.
Instead it renders one message list through both front ends at the same
settings and requires the text to match, so:

| mode | catches |
|---|---|
| the stored file | the runtime changed, against its own past output |
| `--server` | the two front ends diverged, on one build |

Both legs go through `--messages-file`: the server has no raw completions route
and always applies the chat template, so comparing it against raw `--prompt`
output would have compared two different prompts. Verified on `qwen38-8` --
agrees, 439 bytes. The comparator was checked separately to actually fail on
differing text, because a gate that can only print "ok" is worse than none.

**The generalisation, third instance now:** verification that drives one caller
proves one caller. It was true of the family kernels in 5b, of the four
promoted-tensor call sites, and now of an entire front end.

---

## 6. Closed by measurement — do not re-propose

Three cheap-looking ways to raise 4-bit quality, each measured and each
rejected. The numbers are here so the ideas are not re-derived from first
principles a third time.

### Reference points

Quantizing real checkpoint tensors with TinyTitan's own quantiser, affine group-64:

| | 4-bit | 8-bit |
| --- | ---: | ---: |
| weight error (mean\|err\|/mean\|w\|) | 10.8-12.0% | 0.64-0.72% |
| cosine vs bf16 | 0.9936-0.9949 | 0.99990-0.99998 |

The shipped "4-bit" build is already mixed precision -- `router` and
`embedding` (which carries `lm_head`) are 8-bit, `attention`, `routedExpert`
and `sharedExpert` are 4-bit. The parts whose error does *not* average away are
already protected.

### A smarter quantisation range · REJECTED, 3.9%

Min/max per group wastes levels when one outlier stretches the range, so search
a clip factor that minimises MSE instead. Zero runtime cost, same format, same
kernels -- a change to `quantize_affine` alone.

Measured across five real tensors: **10.92% -> 10.49%, a 3.9% reduction.**
Real weights inside a 64-group are well-conditioned enough that min/max is
already near-optimal. Not worth the change.

### 8-bit QSA indexer · REJECTED, 2.4 points on marginal keys

The indexer is the only *ranking* still at 4 bits. A synthetic test on random
Gaussian input suggested a large effect -- 90.0% top-8 agreement at 4-bit
against 99.3% at 8-bit -- which is what made this look worth building.

On **real activations** it is much smaller. Driving the numpy reference through
layer 3 for 110 real tokens at budget 32 (keeping 32% of keys, a reasonable
proxy for a ~6k-token context at the production 2048 budget):

| keep-set agreement with bf16 | mean | worst position |
| --- | ---: | ---: |
| 8-bit indexer | 99.77% | 91.43% |
| 4-bit indexer (shipped) | **97.41%** | 85.71% |

**2.4 points**, and the keys that differ are by construction the marginal ones
at the selection boundary -- the lowest-scoring blocks, where swapping one for
another is close to a no-op. Real activations separate the block scores far
better than random input does, which is why the synthetic number was
misleading.

The cost side is not small either. `QSAIndexer` unconditionally constructs
`DequantInt4GEMV` with no bits parameter, where every other call site uses the
`weightBits == 4 ? int4 : affine` pattern -- so this is a kernel-selection
change, a new manifest slot to carry the width, a converter change, and a
rebuilt install. And a second install does not fit: 128 GB free against a
165 GB install, so it would need the unimplemented hardlink sharing.

**The lesson worth keeping:** measure ranking stability on real activations,
never on synthetic input. The two answers differed by 7 points and pointed to
opposite decisions.

### 8-bit attention slot · NOT REJECTED, but constrained by RAM

The one option that needs no code change: the runtime already supports the slot
at 8 bits (Ornith 8-bit runs `attention=8`), so it is a converter policy
change. It is also the largest lever, because dense is resident rather than
streamed:

| active params per token | |
| --- | ---: |
| routed experts (10 of 512, 48 layers) | 2.36 B (39%) |
| dense / attention slot | **3.68 B (61%)** |

Taking 61% of the active computation from 11% error to 0.7% costs **no SSD
bandwidth**, which is what bounds decode. It costs +2.10 GB resident.

The measured RAM is what constrains it. Qwen3.8 4-bit on the 24 GB M3, 3093-token
context: RSS 3.66 GB after load, peak RSS 15.12 GB, **phys_footprint peak
18 GB**. That is 3.2 GB of resident weights plus a 12 GiB expert-cache budget,
so the cache is essentially all of it. Adding 2.10 GB pushes peak to ~20 GB of
24 GB, and the only way to claw it back is shrinking the expert cache -- which
is what buys the throughput.

Worth revisiting on a machine with more memory, or against a measured
cache-size/quality trade. Not free on this one.

### What none of this establishes

There is still **no end-to-end quality measurement at any width** -- no pass@k,
no coding benchmark, no A/B on real tasks. Every number above is weight-space
fidelity or selection stability. They bound how much the model *could* differ;
they do not say how much the answers do.

---

## 7. Parked ideas

- **CPU co-execution** (`docs/cpu-coexecution-plan.md`). The GPU is idle over
  half of every decode token — occupancy 39.5–48.5% across six runs — and
  inter-command-buffer gaps are 18.9 ms of that, 53% of the idle. One thread
  orchestrates and seven sit idle; roughly half the memory bus is unused.
- **Per-tensor bit widths in the resident index.** The runtime binds one
  pipeline per quantization slot and rejects per-tensor overrides, so ~10 MB of
  precision-sensitive tensors cannot be promoted. Note that the headline
  motivation for this -- the QSA indexer -- is now measured and rejected
  (section 6), so anyone reviving it should have a different reason.
- **Share `ngram_table.bin` between quantizations**
  (`docs/ngram-table-sharing-plan.md`). The table is 95.4 GiB and byte-identical
  across widths; sharing it saves 95 GiB of disk and about 102 GB of download
  for a second quantization.
- **MTP expert union** — closed on both models, kept here so it is not
  reopened: width-2 verify costs ~2.8x against a 2.0x ceiling, and 71%
  acceptance does not close that.
