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
budget the actual model working set. Cache misses are filled in parallel, but
decode speed can still be limited by scattered SSD reads when the active expert
pool does not fit in memory.

## Prefill and decode

- **Prefill** processes the prompt in chunks, builds model state, and produces
  the first-token state. Larger chunks reduce repeated expert sweeps but need
  more temporary GPU memory.
- **Decode** generates one token at a time. Each token runs the model's attention or
  gated-DeltaNet path, routes to the active experts, combines the shared and
  routed branches, and evaluates the output head.
- **KV state** uses FP16 and grows from 8,192 tokens as the request expands,
  rather than reserving the maximum context at load.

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
