<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

Open work only: a bug to fix, an improvement to make, an investigation to close.
Nothing here is a promise or a supported feature. Closed items are removed — this
page is the queue, not the history. The table follows
`docs/task-table-standard.md` in the source repository.

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TT-044 | Library load failures are classified only sometimes | Improvement | Library API | S | Open | here | `.unsupportedFormat` and `.integrityFailure` are declared but unreachable because `ModelError` is internal to the runtime target: expose the cases (or map them) so a caller can tell "wrong format" from "corrupt install" |
| TT-042 | No event says the prompt was processed | Improvement | Library API | S | Open | here | `GenerationEvent.promptProcessed` exists but is never emitted; the orchestrator knows the token and cached counts at prefill, so forward them |
| TT-041 | Streaming mode and integrity policy are not facade knobs | Improvement | Library API | S | Open | here | `ServerModelSession.load` already takes both; expose them on `EngineConfiguration` instead of deriving them from the install |
| TT-047 | The dense Qwen 3.5 prefill chunk regressed 4096 → 128 | Bug | Runtime | S | Open | here | The CLI's own switch used `qwenLongPrefillChunkTokens` for `qwen35Dense`; the library's `defaultPrefillChunkTokens` falls back to 128. Restore it (output is byte-identical per the recorded measurement) or record why 128 is right |
| TT-039 | The library's concurrency and lifetime contract is untested | Improvement | Library API | M | Open | here | Write and run the §5 tests: one generation per session, two engines on one device, cancel mid-decode, unload while idle |
| TT-040 | The engine honours only the system default Metal device | Improvement | Library API | M | Open | here | Thread a caller-provided device through the load path (`MetalContext` takes none today) and delete the `.metalUnavailable` refusal in `Engine.init` |
| TT-043 | Reasoning text and tool calls are dropped by the facade | Improvement | Library API | M | Open | here | Carry both on the event and summary types; `ServerCompletion` already has them, so this is plumbing rather than new inference |
| TT-046 | A local caller is validated by the server's wire rules | Improvement | Library API | M | Open | here | Give the facade a request vocabulary of its own; the OpenAI rules (message and stop-string caps, a `tool` role needing a tool-call id) belong to the server |

The toolchain rule is not a task: **Xcode 27 / Swift 6.4, and nothing else, is
supported**. It is stated in `AGENTS.md` and carried by the README, the wiki and
the release process. One consequence is worth recording here because it closed a
planned stage: the shipped `.swiftmodule` is not stable across toolchains, and
does not need to be, so the XCFramework was never a fix for a promise this
project makes.
