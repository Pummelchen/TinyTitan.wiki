<img src="assets/wordmark.svg" alt="NVMAI" height="34">

# System Design

NVMAI runs a model larger than the desired resident working set by separating
always-needed tensors from routed mixture-of-experts weights.

## Data flow

```text
pinned checkpoint
      ↓ NVMAIRepack
verified .gturbo directory
      ↓ model load
resident shared weights + bounded expert cache
      ↓ each token
Metal attention/router → selected expert reads → Metal MoE/head → token
```

## Installation format

`NVMAIRepack` converts a pinned Hugging Face checkpoint into a directory that
contains aligned tensor data, a manifest, tokenizer assets, and a
`verified-install.json` receipt. The receipt binds the payload to its absolute
path. Moving the directory requires a local `--verify-install` pass, not a
re-download.

## Bounded expert streaming

Qwen 3.6 and Ornith 1.5 use 256 routed experts per layer and select eight for
each token.
Shared weights remain resident. Routed expert weights are loaded into a bounded
per-layer cache only when selected.

Expert reads bypass the OS page cache by default, making the configured cache
budget the actual model working set. Cache misses are filled in parallel. During
decode, NVMAI immediately executes phase 1 for cache hits while those miss reads
are in flight, then runs a bounded fixup for the newly loaded experts. Slot
leases prevent the GPU from observing an evicted or overwritten buffer. Decode
speed can still be limited by scattered SSD reads when the active expert pool
does not fit in memory.

## Prefill and decode

- **Prefill** processes the prompt in chunks, builds model state, and produces
  the first-token state. Larger chunks reduce repeated expert sweeps but need
  more temporary GPU memory. An experimental opt-in path
  (`NVMAI_PREFILL_ANE=on`) runs full-attention prefill blocks on the Neural
  Engine from an exported Core ML sidecar; short prompts and decode stay on
  the GPU.
- **Decode** generates one token at a time. Each token runs the model's attention or
  gated-DeltaNet path, routes to the active experts, combines the shared and
  routed branches, evaluates the output head, and samples the next token with
  a tiled GPU Top-K reduction.
- **KV state** uses selectable 16-, 8-, or 4-bit storage (8-bit default) and
  grows from 8,192 tokens rather than reserving maximum context at load.

## Native MTP

The optional Qwen/Ornith MTP sidecar implements the checkpoint's native
one-layer draft: normalized next-token embedding plus target hidden state,
4096-to-2048 projection, one full-attention MoE layer, final norm, and the
target's shared output head. The target verifies every proposed token. Draft
routed experts stay SSD-resident behind their own fixed cache, and the draft
KV/state allocation is included in a strict incremental memory budget.

The graph is shared between Ornith and Qwen 3.6 because they use the same
Qwen3.5-MoE tensor contract; model IDs prevent cross-pairing their
independently trained weights. Qwen3.8-Flash-Next has its own draft adapter,
which fuses the target's wide hyper-connection residual with the next token's
embedding rather than a 4096-to-2048 projection.

MTP is optional because the benefit depends on acceptance and hardware cost,
and under SSD streaming it currently does not pay. A width-2 verify must hold
the union of both rows' experts, which measures 1.62x the experts and 1.81x
the reads; at 71% acceptance a step yields 1.71 tokens, so the read cost
exceeds what the extra token returns. The same technique wins on machines that
hold the whole model in RAM, where a verify re-reads weights that are already
resident.

## Prompt-state reuse

The server can restore an exact compatible conversation prefix. Model snapshots
include both full-attention KV rows and gated-DeltaNet recurrent state; restoring
only KV would be incorrect. Entries are rejected when the model, runtime
profile, context, template, tools, or prompt lineage differs.

RAM reuse is enabled by default. An optional private SSD tier survives server
restarts. The cache stores inference state rather than completed responses.

## Interfaces

- `NVMAIRepack`: install, resume, discard, and verify models
- `NVMAICLI`: one-process command-line generation
- `NVMAIMac` plus `NVMAIDecodeService`: interactive app with model work in a
  sibling service
- `NVMAIServer`: one-model loopback OpenAI-compatible API
- `NVMAIBench`: kernel and runtime measurements

All interfaces share the same runtime and model format. Read [Features](Features)
for product capabilities and [Runtime Controls](Runtime-Controls) for supported
settings.
