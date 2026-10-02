<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

Open work only: a bug to fix, an improvement to make, an investigation to close.
Nothing here is a promise or a supported feature. Closed items are removed — this
page is the queue, not the history. The table follows
`docs/task-table-standard.md` in the source repository.

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TT-038 | An embeddable engine: a supported library API another Swift program can depend on | Improvement | Library API | L | Open | here | Phase A2: fold `TinyTitanCLI`'s driver onto the `TinyTitanKit` facade, then close the seven gaps recorded at the end of [the plan](https://github.com/Pummelchen/TinyTitan/blob/main/docs/plan-embedded-library.md) §4. A1 landed in 715df2c: `TinyTitanKit` is the one library product, the server serves through it, and `examples/embedded` streams tokens from a real install |
