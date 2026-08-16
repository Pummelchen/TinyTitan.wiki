# Kernel validation audit

Which Metal kernels are checked against an **independent** implementation, and
which are checked only against another GPU kernel. Self-consistency between two
GPU paths cannot catch an error both paths share, so the distinction matters
more than raw test coverage.

Scope: 71 kernels across 13 `.metal` modules, 42 kernel test suites, 9 shared
CPU reference implementations in `sources/NVMAIValidation/Support/Reference/`.

Status: **complete.** Classification and per-kernel chain trace both done.
One real gap was found and fixed.

## The three kinds

| Kind | Meaning |
| --- | --- |
| **Direct** | The suite calls a shared CPU reference (`RopeRef`, `MoeRef`, …) and compares against it. |
| **Transitive** | The suite compares kernel B against kernel A, where A is itself validated directly somewhere else. Sound, but only as strong as the link it depends on. |
| **Local** | The suite carries its own CPU reference implementation rather than using a shared one. Independent, but not reusable and not centrally reviewed. |
| **Self-consistency only** | The suite compares two GPU paths and nothing anchors either to a CPU implementation. **This is the category that needs work.** |

## Shared CPU references available

`AttentionRef`, `MoeRef`, `RmsNormRef`, `RopeRef`, `WhtRef`, `EmbedLookupRef`,
`LogitSoftcapSoftmaxRef`, `DequantInt4GemvRef`, `DequantInt8GemvRef`.

## Classification

**Direct — 22 suites.** `AttentionTests`, `AttentionReferenceTests`,
`RMSNormTests`, `RMSNormReferenceTests`, `RoPETests`, `RoPEReferenceTests`,
`MoEFusedFFNTests`, `MoEReferenceTests`, `EmbedLookupTests`,
`EmbedLookupReferenceTests`, `LogitSoftcapSoftmaxTests`,
`LogitSoftcapSoftmaxReferenceTests`, `WHTReferenceTests`,
`DequantInt4GEMVTests`, `DequantInt4GEMVReferenceTests`,
`DequantInt8GEMVTests`, `DequantInt8GEMVReferenceTests`,
`SharedExpertInt4Tests`, `SharedExpertInt8Tests`, `RouterTopKTests`,
`LMHeadChainInt4Tests`, `PrefillGroupedRoutedMoETests`.

**Local reference — 2 suites.** `GDNKernelTests` and `PrefillAttentionTests`
each define their own CPU reference in the test file. Both are genuinely
independent; the objection is organisational, not correctness. Worth moving
into the shared module so they are reviewed alongside the other nine — GDN in
particular is the most novel maths in the model and its reference is the least
visible.

**No shared reference — 18 suites.** Chiefly the prefill family, plus
`AffineQuantTests`, `SampleTests`, `SampleTopK64Tests`, `MPPPrefillInt4QMMTests`
and the fused-QKV suites.

**This is not the same as unvalidated**, and the audit's main finding is that
the obvious reading is wrong. Two examples checked in detail:

- `PrefillRoPETests` compares the block kernel against the *scalar* GPU kernel
  run row by row. That looks like self-consistency — but `RoPETests` validates
  that same scalar kernel against `RopeRef`, so the chain terminates at a CPU
  implementation. **Transitive, and sound.**
- `PrefillMoETests` computes its expectation with an in-file `cpuReduce`.
  **Local, and independent.**

## Chain trace results

Every no-shared-reference suite followed to a CPU implementation or not.

**Transitively anchored — sound.** The suite compares against another GPU
kernel that is itself CPU-validated:

| Suite | Compared against | Anchored by |
| --- | --- | --- |
| `PrefillRoPETests` | scalar RoPE kernel | `RoPETests` → `RopeRef` |
| `PrefillAffineTests` | `DequantInt4GEMV` | `DequantInt4GEMVTests` → `DequantInt4GemvRef` |
| `FusedQKVGEMVTests` | `DequantInt4GEMV` | same |
| `FusedQKVEpilogueTests` | legacy epilogue path | same |
| `FusedQKVPipelineTests` | legacy pipeline path | same |
| `PrefillPerHeadNormTests` | scalar per-head RMS norm | `RMSNormTests` → `RmsNormRef` * |

\* Resolved: the per-head variant uses a distinct pipeline, so it looked
unanchored, but `RMSNormTests` validates `encodeBF16WPerHead` against a loop of
`encodeBF16W` and validates `encodeBF16W` against `RmsNormRef` in the same file.

| `PrefillSharedExpertTests` | split `encodePhase1`/`encodeDown` | `SharedExpertInt8Tests` → `DequantInt8GemvRef` |

`SharedExpertInt8.encode` delegates to exactly those two entry points, so
validating `encode` validates both.

**Locally anchored — independent.** `PrefillMoETests` (`cpuReduce`) and
`MPPPrefillInt4QMMTests` (`cpuReference`) compute expectations inline, which is
proportionate for what they cover. `GDNKernelTests` and `PrefillAttentionTests`
previously did too; both references now live in the shared module.

**Property tests, not numeric comparisons.** `PrefillFinalRowHeadTests`,
`PrefillMoEGroupingTests`, `PrefillPrimitiveTests`, `PrefillQKVEpilogueTests`,
`PrefillRoutedTileSchedulerTests`, `PrefillRouterTests`, `AffineQuantTests`.
These assert shapes, scheduling and grouping rather than arithmetic, which is
appropriate for what they cover.

**Real gap — fixed.** The sampler. `SampleTopK64Tests` compared the specialised
top-64 kernel against the general `Sample` kernel, and `SampleTests` checked
`Sample` only by properties: argmax lands on a known index, a fixed seed
replays, ids stay in range, the peak is drawn often enough, draws come from the
top-k set. An error in the top-p truncation, top-k capping, temperature
reweighting or inverse-CDF walk shared by both GPU paths passes all of them.

`SampleSelectionRef` now implements that selection stage on the CPU, mirroring
logit.metal's order and its xorshift64* RNG, and `selectionMatchesCPUReference`
compares 6 configurations x 6 seeds bit-exactly. This is the module where 3.6's
softmax data race lived.

**Nothing open.** Every kernel suite now terminates at a CPU implementation,
directly or transitively, or is a property test where that is the right shape.

## Shared reference module

Every CPU reference the suite uses now lives in
`sources/NVMAIValidation/Support/Reference/`, so they are reviewed together:

`AttentionRef`, `PrefillAttentionRef`, `RopeRef`, `GDNReference`, `MoeRef`,
`RmsNormRef`, `WhtRef`, `DequantInt4GemvRef`, `DequantInt8GemvRef`,
`EmbedLookupRef`, `LogitSoftcapSoftmaxRef`, `SampleSelectionRef`.

Two were added or moved by this audit: `SampleSelectionRef` is new and closes
the one real gap, and `GDNReference` and `PrefillAttentionRef` were lifted out
of their test files. That matters beyond tidiness — GDN's reference was
invisible enough that this audit first recorded it as missing.

## Remaining work

None for this area.

## Method note

Three candidate gaps in this audit dissolved on inspection: GDN appeared to
have no reference (it has one, in its test file), prefill RoPE appeared to be
GPU-vs-GPU only (transitively anchored), and the fused-QKV suites appeared the
same (also anchored). One did not: the sampler. Grep-level classification is a
starting point, not a verdict -- every candidate needs its chain followed before
it is reported.
