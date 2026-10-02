<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Project Tracker

Open work only: a bug to fix, an improvement to make, an investigation to close.
Nothing here is a promise or a supported feature. Closed items are removed — this
page is the queue, not the history. The table follows
`docs/task-table-standard.md` in the source repository.

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TT-038 | An embeddable engine: a supported library API another Swift program can depend on | Improvement | Library API | L | Blocked | maintainer | Answer [the plan](https://github.com/Pummelchen/TinyTitan/blob/main/docs/plan-embedded-library.md) §9.3 (a separate package or a product of this one) and §9.5 (the name), then start P1; the dependency premise was measured and corrected in 54652aa, and `examples/embedded` already proves a consumer resolves, links and opens an install |
