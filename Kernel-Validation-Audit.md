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

## Remaining work

The per-kernel chain trace. For each of the 18 no-shared-reference suites,
follow what it compares against until the chain either reaches a CPU reference
or does not. Only the ones that do not are real gaps, and the two spot checks
above both terminated correctly — so the expected yield is small but the ones
it finds are exactly the errors nothing else can catch.

Priority order, by novelty of the maths and by blast radius:

1. `SampleTopK64Tests`, `SampleTests` — the sampler is where an intermittent
   out-of-range token id was traced to a softmax data race; see the 3.6 notes.
2. `MPPPrefillInt4QMMTests`, `AffineQuantTests` — quantised matmul paths.
3. The fused-QKV suites — `FusedQKVGEMVTests`, `FusedQKVEpilogueTests`,
   `FusedQKVPipelineTests`.
4. The remaining prefill suites.

Then move the two local references into
`sources/NVMAIValidation/Support/Reference/`.

## Method note

Two spot checks in this audit initially looked like gaps and were not:
GDN appeared to have no reference (it has one, in its test file), and prefill
RoPE appeared to be GPU-vs-GPU only (it is transitively anchored). Grep-level
classification is a starting point, not a verdict — every candidate gap needs
its chain followed before it is reported as one.
