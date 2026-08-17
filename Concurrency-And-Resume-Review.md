# Concurrency and resume review

Phase 3 areas 2–4 of the production audit. Where the kernel validation audit
asked "is this checked against something independent", this one asks "can two
things touch this at once, and can a crash leave it half-done".

Method: targeted invariant checks, not a linear read. Every bug this audit found
by reading was a synchronisation or state-lifetime issue, so the review followed
that shape rather than sweeping line by line.

## Metal kernels — clean

Every `threadgroup` variable in all 13 modules checked for two shapes:

1. **The softmax-race shape** — an unguarded multi-thread write racing a
   single-thread write to the same variable. This is what made
   `logit_softcap_softmax` NaN an entire probability row in 3.6.
2. **Missing barriers** between a cooperative write and a later read.

No hits. Two candidates were false, both instructive:

- `prefill.metal`'s `row_max` / `row_sum` are per-thread locals that share a
  name with a `threadgroup` array in a *different kernel in the same file*. A
  file-scoped scan conflates them; the check has to be per-kernel.
- `sample_topk64_final` fills a tile cooperatively then reads it from thread 0.
  The barriers that make this safe live *inside* `sample_topk64_sort_tile`,
  which the caller invokes between the two — a scan that doesn't follow into
  helpers reports a false positive.

## `@unchecked Sendable` — 35 conformances, all now documented

The compiler cannot verify these, so the reasoning has to be written down or the
promise is unreviewable. `tools/lint.sh sendable` enforces it for new ones.

Writing them out separated four arguments that had been indistinguishable:

| Kind | Count | Examples |
| --- | ---: | --- |
| Guarded by a lock or condition | 13 | `SSEOutbox`, `DecodeCommandQueue`, `PreadExpertStreamer` |
| Immutable after construction | 9 | `TensorView`, `KVView`, `GFTokenizer`, `MetalContext` |
| Exclusively owned, unsynchronised | 7 | `RealForwardRunner`, `StreamingMTPDecoder` |
| Serialised by a framework | 3 | NIO event loop, URLSession delegate queue |

**The third group is the one that matters.** `RealForwardRunner` carries ~19
mutable decode cursors with no internal locking; nothing stops two callers, and
correctness rests entirely on it being a `private let` on the `ServerModelSession`
actor. That convention was written nowhere before this review.

`SendableContext` deserves its own note: the box makes a `@Sendable` capture
legal, but the `ChannelHandlerContext` inside is *not* thread-safe. Every use
hops back to the event loop first, and that hop — not the box — is what makes it
correct.

## Repack resume — sound

Two invariants checked, both hold.

**Checkpoint freshness.** The checkpoint is rewritten at most once per 16 ranges
or 64 MiB, which looks like a durability hazard: a checkpoint could claim a range
whose bytes are not yet on disk. It is safe because `validatedCompletedRanges`
recomputes `destinationDigest` from the bytes actually present and drops any
range that does not match. The checkpoint is a hint; the digest is the authority.

**Promote crash window.** A crash between renaming partial→final and deleting
the checkpoint is handled explicitly: the final directory is re-verified (both
`manifest.json` and the receipt must be regular files) before the stale
checkpoint is dropped. The "partial directory and checkpoint exist together"
invariant is enforced on both entry paths.

## App and decode-service IPC — sound

**Response routing.** `DecodeServiceResponseRouter` registers a per-request
semaphore *before* its first dequeue, and the reader appends to `pending`
unconditionally under the same lock as the waiter lookup. So a frame arriving
while no waiter is registered is still queued and found by the next call's
immediate dequeue. Combined with the counting semaphore, there is no lost-wakeup
window. The wait loop re-checks state under the lock, so a consumed or missed
signal cannot strand a caller.

**State machine liveness.** `cancelLoad` and `unloadModel` both enter a
transitional state (`.cancelling` / `.unloading`) and rely on a task to reset to
`.notLoaded`. A hang in `lifecycle.unload()` would strand the UI there. It
cannot: the decode-service unload is bounded by a 30-second response timeout,
and every failure path — timeout, wrong event kind, no handles — still returns,
so the reset always runs. Stale tasks are fenced off by a generation counter.

## What this review did not cover

The app layer's *logic* beyond the state machine and IPC paths above —
transcript handling, installation UI, presentation. Roughly 7,000 lines whose
failure mode is a wrong pixel or a stuck button rather than a corrupted token,
which is why it ranked last.
