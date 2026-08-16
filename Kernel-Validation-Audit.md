# Kernel validation audit

Which Metal kernels are checked against an **independent** implementation, and
which are checked only against another GPU kernel. Self-consistency between two
GPU paths cannot catch an error both paths share, so the distinction matters
more than raw test coverage.

Scope: 71 kernels across 13 `.metal` modules, 42 kernel test suites, 9 shared
CPU reference implementations in `sources/NVMAIValidation/Support/Reference/`.

Status: **first pass complete.** The classification below is sound; the
per-kernel chain trace in "Remaining work" is not yet done.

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

\* The prefill suite compares against `encodeBF16WPerHead`, while `RMSNormTests`
covers the plain variant. Worth confirming the per-head variant is on the
anchored path rather than assumed to be.

**Locally anchored — independent, just not shared.** `PrefillMoETests`
(`cpuReduce`), `MPPPrefillInt4QMMTests` (`cpuReference`), `GDNKernelTests` and
`PrefillAttentionTests` (in-file references).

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

**Still open.** `PrefillSharedExpertTests` compares `prefill.encodeBlock`
against the split `encodePhase1`/`encodeDown` path; neither side has been traced
to a CPU implementation yet. Treat as unresolved rather than sound.

## Remaining work

- Trace `PrefillSharedExpertTests` to a CPU implementation, or add one.
- Confirm the per-head RMS norm variant sits on the anchored path.
- Move `GDNKernelTests` and `PrefillAttentionTests` references into
  `sources/NVMAIValidation/Support/Reference/` so all of them are reviewed
  together. GDN in particular is the most novel maths in the model and its
  reference is currently the least visible.

## Method note

Three candidate gaps in this audit dissolved on inspection: GDN appeared to
have no reference (it has one, in its test file), prefill RoPE appeared to be
GPU-vs-GPU only (transitively anchored), and the fused-QKV suites appeared the
same (also anchored). One did not: the sampler. Grep-level classification is a
starting point, not a verdict -- every candidate needs its chain followed before
it is reported.
