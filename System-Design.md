<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# System Design

TinyTitan runs a model larger than the desired resident working set by separating
always-needed tensors from routed mixture-of-experts weights.

## Engine architecture (TPP/1)

Since 7.4, **every model is an engine plugin (TPP/1)**: one standalone SwiftPM
library target under `sources/Engines/` that owns its whole engine path —
geometry, quantization, kernels and runner — importing only the plugin API,
`TinyTitanCore` and system frameworks. The host resolves an install only
through `PluginRegistry` (`EngineFactories.pluginRegistry`); an install no
shipped plugin claims is refused by name, and there is no fallback engine.

- **`TinyTitanCore`** is the generic library the plugins share: the contract
  types, the install-reading stack (`SSDAIManifestReader`, `BoundedMetadataRead`,
  `ResidentIndex`) and the Metal context. It carries **no model knowledge** —
  the `core-purity` lint gate refuses model names, `ModelFamily`,
  `ModelProfile` or `ModelCatalog` inside it.
- **Plugin isolation** is enforced by the `variant-isolation` gate: a plugin
  imports only the generic library — never another plugin and never a runtime
  target. The gate fails on an empty scan, so a check that read nothing cannot
  report a pass.
- **One registry, checked.** `registry/registry.json` is the single inventory of
  shipped installs; `tinytitan catalog --check` refuses an entry with no target,
  an orphan target, or a shipped-but-unqualified row. A row is *shipped* only
  when it carries a qualification record (golden SHA-256 plus measured decode),
  not merely when it compiles.

The shipped plugins are `Ornith35B4Bit` (Ornith 1.5 35B-A3B 4-bit, GPU engine
with SSD expert streaming) and the two Inkling 2 Mini plugins (Q4 and NVFP4);
`sources/Plugins/TemplatePlugin` is the golden base a new plugin is copied
from, and `docs/plugin-api-v1.md` is the spec. The 6.x engine path and the
dense GPU/CPU engines left the tree on 2026-11-28 (TT-142); the owner's
2026-11-27 decision fixed the shipped matrix, and release 7.5 narrows to it
for good (see [Model Support](Model-Support)).

## Data flow

```text
pinned checkpoint (safetensors)
      ↓ affine group-64 quantization   (skipped if already quantized)
      ↓ TinyTitanRepack
verified .ssdai directory
      ↓ model load
resident shared weights + bounded expert cache
      ↓ each token
Metal attention/router → selected expert reads → Metal MoE/head → token
```

## Installation format

`TinyTitanRepack` converts a pinned Hugging Face checkpoint into a directory that
contains aligned tensor data, a manifest, tokenizer assets, and a
`verified-install.json` receipt. The receipt binds the payload to its absolute
path. Moving the directory requires a local `--verify-install` pass, not a
re-download.

### What TinyTitan actually requires of a checkpoint

TinyTitan does not use MLX, and does not depend on an MLX release existing. It has
no MLX dependency at runtime: inference is native Swift over hand-written Metal
kernels, and the only package dependencies are a tokenizer and an HTTP server.

What it requires is a *quantization layout* — affine, group size 64, BF16 scale
and bias, packed into `u32` words. That happens to be the layout MLX writes,
which is why an `mlx-community` release can be repacked directly and why the
tensor names in this project mention MLX. Publishing in that layout is a
convenience, not a precondition.

`TinyTitanRepack` is a repacker rather than a quantizer: it expects `.weight`
already packed with companion `.scales` and `.biases`. The quantization step is
separate and lives in this repository — `quantize_affine()` in
`tools/prepare_ornith_mtp.py`, with a Swift equivalent in
`Quantization.quantizeInt4Affine`. So an unquantized bf16 or fp16 checkpoint is
a perfectly good source, and generally a *better* one: quantizing once from the
original weights avoids inheriting somebody else's quantization error.

GGUF is a poor source by comparison. Its k-quants use super-blocks with a
different structure, so there is no direct reinterpretation into affine
group-64; converting means dequantizing and re-quantizing, which is lossy
twice. Prefer the original weights where they exist.

The expensive part of adding a model is never the weight format. It is the
architecture: a new family needs its config, its Metal kernels and a numerical
parity pass against a reference implementation. A model that fits an existing
family is mostly a conversion job; a new architecture is not.

## Bounded expert streaming

Ornith 1.5 streams 256 routed experts per layer and selects eight for
each token; the Inkling 2 Mini installs stream 128 and select eight.
Shared weights remain resident. Routed expert weights are loaded into a bounded
per-layer cache only when selected.

Expert reads bypass the OS page cache by default, making the configured cache
budget the actual model working set. Cache misses are filled in parallel. During
decode, TinyTitan immediately executes phase 1 for cache hits while those miss reads
are in flight, then runs a bounded fixup for the newly loaded experts. Slot
leases prevent the GPU from observing an evicted or overwritten buffer. Decode
speed can still be limited by scattered SSD reads when the active expert pool
does not fit in memory.

## Prefill and decode

- **Prefill** processes the prompt in chunks, builds model state, and produces
  the first-token state, on the GPU. Larger chunks reduce repeated expert
  sweeps but need more temporary GPU memory. The Apple Neural Engine arm was
  measured and retired: both Inkling installs measured slower on the ANE, and
  Ornith fails the text-quality gate (TT-099) because the ANE's fp16
  accumulation changes generated text — so **no shipped install carries a
  sidecar today**, the exporter stays only as an onboarding gate for a model
  whose ANE arm is measured to pay, and `TINYTITAN_PREFILL_ANE=on` is refused
  by name on Ornith.
- **Decode** generates one token at a time. Each token runs the model's attention or
  gated-DeltaNet path, routes to the active experts, combines the shared and
  routed branches, evaluates the output head, and samples the next token with
  a tiled GPU Top-K reduction.
- **KV state** uses selectable 16-, 8-, or 4-bit storage (8-bit default) and
  grows from 8,192 tokens rather than reserving maximum context at load.

## Native MTP

The native MTP sidecar implements a checkpoint's one-layer draft: normalized
next-token embedding plus target hidden state, projection, one full-attention
MoE layer, final norm, and the target's shared output head. The target
verifies every proposed token. Draft routed experts stay SSD-resident behind
their own fixed cache, and the draft KV/state allocation is included in a
strict incremental memory budget.

**MTP is out of the shipped paths** (owner decision, 2026-11-27): under SSD
streaming it does not pay, because a verify pass reads more unique experts per
block than it saves in passes. On the 35B MoE family a width-2 verify measured
1.585× the experts per layer against a 1.574× benefit — they cancel, and the
per-pass overhead makes it a net loss (~0.85× end to end). The Inkling NVFP4
install keeps its bundled DSpark MTP as an opt-in aside behind
`TINYTITAN_INKLING_MTP=on` (measured 0.423×, 14.7% acceptance), and the code
stays tested and unused rather than deleted. The same technique wins on
machines that hold the whole model in RAM, where a verify re-reads weights
that are already resident.

## Prompt-state reuse

The server can restore an exact compatible conversation prefix. Model snapshots
include both full-attention KV rows and gated-DeltaNet recurrent state; restoring
only KV would be incorrect. Entries are rejected when the model, runtime
profile, context, template, tools, or prompt lineage differs.

RAM reuse is enabled by default. An optional private SSD tier survives server
restarts. The cache stores inference state rather than completed responses.

## Interfaces

The engine and its tools share one runtime and one model format:

- `TinyTitanRepack`: install, resume, discard, and verify models
- `TinyTitanCLI`: one-process command-line generation
- `TinyTitanServer`: one-model loopback OpenAI-compatible API
- `TinyTitanBench`: kernel and runtime measurements

One more builds from this repository but **not** from the engine: `tinytitan-memory`
(with the `ContinuityDemo` harness beside it) is the persistent agent memory, which
keeps its own store. It does not load a model or read a `.ssdai` install.

Read [Features](Features) for product capabilities and
[Runtime Controls](Runtime-Controls) for supported settings.
