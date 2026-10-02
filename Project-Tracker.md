<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

Open work only: a bug to fix, an improvement to make, an investigation to close.
Nothing here is a promise or a supported feature. Closed items are removed — this
page is the queue, not the history. The table follows
`docs/task-table-standard.md` in the source repository.

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TT-038 | An embeddable engine: a supported library API another Swift program can depend on | Improvement | Library API | L | Open | here | P2: write and test the §5 contract (one generation per session, two engines on one device, cancel mid-decode, unload while idle), then close the gaps recorded at the end of [the plan](https://github.com/Pummelchen/TinyTitan/blob/main/docs/plan-embedded-library.md) §4. The library itself is delivered: `TinyTitanLib` is the one library product, the server **and** the CLI generate through it, and every release ships `libTinyTitanLib.a` + `.dylib` (0cdba76, 786288a) |
