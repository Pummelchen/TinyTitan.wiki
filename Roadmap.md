<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Roadmap

Four things people have asked for, with what each would actually take. This page
is **aspirational, not a commitment** — nothing here is promised, scheduled, or
supported today. Work that is real lives in the [Project Tracker](Project-Tracker).

| Item | Size of the job | Builds on |
| --- | --- | --- |
| [KAT-Coder-V2.5-Dev](#kat-coder-v25-dev) | small — a new family row, plus one real capability gap | the existing Qwen 3.6 35B-A3B path, unchanged |
| [Open Responses](#open-responses) | medium — a spec-conformance pass over an endpoint that already exists | `/v1/responses` as it ships today |
| [iOS app](#ios-app-streaming-larger-models-on-iphone) | large — a new front end against the same engine | the expert-streaming design, which is the whole reason it is conceivable |
| [DeepSeek V4.1-Flash](#deepseek-v41-flash) | very large — a new architecture, not a new model | the installer/streaming pipeline; little else transfers |

---

## KAT-Coder-V2.5-Dev

> **Status: DONE, 2026-09-13.** KAT-Coder-V2.5-Dev is built, installed and
> verified at both 4-bit and 8-bit, and ships as a supported model. The three
> continuations behave on the real install (`…France is` → ` Paris`,
> `Once upon a` → ` time`, `…the lazy` → ` dog`), both widths have a stored
> golden baseline that re-checks byte-identical, and both receipts verify.
>
> Getting there took **five** real bugs, and one of them is worth knowing
> about because no byte-level check could see it: the converter fused the
> routed experts in **arrival order** rather than by expert index, so the
> runtime selected one expert and read another's weights. The model answered
> fluently and partly correctly, at both widths, with every byte matching the
> checkpoint. The tracker's *KAT-Coder-V2.5-Dev: four converter/loader bugs
> fixed* and *RESOLVED — the converter fused experts in arrival order* entries
> have the full set.
>
> Two documented deviations stand: the model card's `presence_penalty: 1.5`
> (this runtime supports `0.0` only) and `preserve_thinking` (no equivalent).

**What it is.** An agentic-coding MoE from KwaiKAT, released 2026 as
[`Kwaipilot/KAT-Coder-V2.5-Dev`](https://huggingface.co/Kwaipilot/KAT-Coder-V2.5-Dev)
under Apache-2.0. The model card states 35B total parameters, 3B activated,
262,144 native context, and a YaRN path to about 1M tokens. Its declared base
model is **Qwen3.6-35B-A3B** — post-trained with SFT on 127K examples and then RL
for 10 epochs. Reported SWE-bench Verified 69.40, Terminal-Bench 2.1 41.02,
KAT-Code-Bench 46.21.

**Why it fits.** This is the cheapest item here by a wide margin, because it is
the architecture TinyTitan already runs. The card is explicit that the open-weight
release **ships language-model weights only** — "the vision/multimodal components
are not included and are unavailable" — which is exactly the shape TinyTitan's
converter wants: it already drops the `model.visual.*` tower when converting the
Qwen 3.5 9B and the Qwen3.8 build. The rope parameters on the card (`rope_theta`
1e7, `partial_rotary_factor` 0.25, YaRN factor 4.0, `original_max_position_embeddings`
262144) match the Qwen 3.6 family TinyTitan already serves, and 262,144 native with a
4× YaRN extension lands on the context limits TinyTitan already supports.

**What exists today.** The Qwen 3.6 35B-A3B install, kernels, family defaults,
sampling profile, and the `convert_qwen35moe` install path — all of it
architecture-identical and already verified against a golden baseline.

**What it would take.**

1. ~~A catalogue row and an install path~~ **Done in prep**: the revision is
   pinned (`7be56fe`), the catalogue rows exist (`katcoder`, `katcoder-8bit`),
   the served id is `kat-coder-v2.5`, and `--plan` classifies the checkpoint.
   The app's fingerprint is the one piece that needs the conversion to exist.
2. **Presence penalty.** The card's own recommended sampling uses
   `presence_penalty: 1.5` for both the thinking and non-thinking defaults.
   TinyTitan implements exactly one value, `0.0`, and refuses others by name. This
   is the one genuine capability gap, and it is a sampler/kernel change with a
   numerics argument to make, not a config line.
3. **Its chat template.** Thinking is on by default and is disabled with
   `chat_template_kwargs: {"enable_thinking": false}`, which maps onto TinyTitan's
   existing load-time thinking switch. A second kwarg, `preserve_thinking`,
   keeps reasoning from *historical* turns instead of only the latest — TinyTitan
   has no equivalent, and it interacts with the reasoning-level handling and the
   prompt cache.
4. **Tool-call parsing.** The card serves it with `--tool-call-parser qwen3_coder`
   and `--reasoning-parser qwen3`. Whether TinyTitan's parser accepts the same
   dialect needs checking against real output, not against the name. **Half
   answered by reading (2026-09-11):** the runtime renders with the model's own
   `chat_template.jinja`, and KAT's `<tool_call>` section is byte-identical to
   AgentWorld's, whose tool parsing is proven on real output — so the dialect is
   the one the parser already handles. The real-output check still belongs to
   verification.
5. Verification to this project's standard: byte-diff the repack, re-issue and
   check the receipt, and pass the golden baseline before it is called supported.

**Open questions.** Whether the text-only config still carries the multimodal
`mrope_interleaved` / `mrope_section` keys, and whether `ArchInfo` ignores or
trips over them. Whether its template is close enough to Qwen 3.6's to reuse the
existing byte-verified fixture or needs its own.

**First step.** Convert it, diff the repack against the source, and see whether
the existing family validation accepts the config — that answers most of the
above in an afternoon.

---

## Open Responses

**What it is.** [Open Responses](https://www.openresponses.org/specification) is
an open specification for interoperable LLM interfaces built on the OpenAI
Responses API shape — a shared schema, event model, and client library so the
same request runs against different providers. Current version **2026-04-24**.

**Why it fits.** TinyTitan already serves `/v1/responses`, so this is a conformance
pass rather than a new surface: the endpoint, the coordinator, the streaming
outbox and the request models all exist. It is also the item with an objective
external yardstick — the spec ships acceptance tests at
[openresponses.org/compliance](https://www.openresponses.org/compliance), which
is exactly the kind of evidence this project prefers to opinion.

**Concrete requirements named by the spec**, so the gaps can be checked one by
one rather than guessed:

- **Streaming framing.** `Content-Type: text/event-stream`; the terminal event
  MUST be the literal string `[DONE]`; the `event` field MUST match the `type`
  in the event body; servers SHOULD NOT use `id`; every event carries a
  `sequence_number` and an `output_index`.
- **Event order.** The first event MUST be `response.output_item.added`, then
  `response.content_part.added`, then `response.output_text.delta` … repeated,
  `response.output_text.done`, `response.content_part.done`, and finally
  `response.output_item.done`. State-machine events (`response.in_progress`,
  `response.completed`, `response.failed`) are separate from delta events.
- **Items are state machines.** `in_progress` → `incomplete` (token budget
  exhausted, terminal, and the response must then also be `incomplete`) or
  `completed`. No updates after a terminal status.
- **Reasoning items.** `reasoning` items may carry `summary`, raw `content`, or
  opaque `encrypted_content` — all optional, provider's choice. TinyTitan has both a
  thinking mode and a structured reasoning decoder, so the mapping is a modelling
  question, not a capability one.
- **Errors.** A structured `error` object with `type` from a fixed set
  (`server_error`, `invalid_request`, `not_found`, `model_error`,
  `too_many_requests`), an optional `code`, `param` and `message`. Any error
  during a stream MUST be followed by `response.failed`.
- **`previous_response_id`.** The server MUST load the referenced response's
  input *and* output and sample over `previous_response.input +
  previous_response.output + input`. This is the largest gap: TinyTitan has a prompt
  KV cache, but not response identifiers with stored input/output.
- **`tool_choice`.** `auto` / `required` / `none`, plus a structured
  `{"type":"function","name":…}` form that *requires* that function. TinyTitan accepts
  `auto` and `none` and refuses the rest by name today.
- **`allowed_tools`.** A hard constraint that narrows which tools may actually be
  invoked without mutating `tools` (deliberately, to preserve prompt/schema
  cacheability). The spec requires servers to enforce it.

**What it would take.** Phase 1 is a conformance audit against the acceptance
tests for the HTTP/SSE surface and the event model, which is bounded and
testable. Phase 2 is the stateful half — `previous_response_id`, `store`,
compaction — which touches the memory layer and the prompt cache and is a real
design job. There is no Phase 3: the WebSocket transport is out of scope by
decision, below.

**Landed: `/v1/responses/compact`.** The endpoint returns the compacted input
window the spec describes — the caller's instructions verbatim, then one
`compaction` item carrying the note — and a client sends that back as the base
`input` of its next response instead of the whole transcript, which is what keeps a
long session affordable to continue. The note is produced with thinking off, then
verified with the server's own tokenizer: over budget it is compressed by a second
pass rather than truncated, and lines echoed from the instruction or a repetition
loop are recognised as failed passes. `docs/server-api.md` has the contract,
including what `encrypted_content` actually holds. The Open Responses acceptance
suite has not been re-run against it yet; those two tests are what it was written
for.

**Open questions.** How much of `previous_response_id` TinyTitan can serve from the
existing prompt cache rather than by persisting responses.

**Out of scope: the WebSocket transport.** The spec added it (2026-04-24) as an
optional transport for servers, and TinyTitan will not implement it. The server is
loopback-only with one resident model, so a persistent socket buys no reach; the
same event model already travels over HTTP and SSE; and the continuity the
transport would add — continuing a turn without resending and re-prefilling the
context — is what the prompt cache already does. The conformance record keeps the
seven suite tests that exercise it, recorded as the suite reported them and
excluded from the score, so the decision is visible rather than a gap that keeps
being re-litigated.

**First step.** Run the spec's acceptance tests against a served model and
publish the list of failures. A named gap list is worth more than an estimate.

---

## iOS app: streaming larger models on iPhone

**What it is.** A companion iPhone app that runs the same engine and streams
expert weights, so a model far larger than the device's memory can still answer.

**Why it is plausible at all.** TinyTitan's design is already the one this needs: a
`.gturbo` install is built so the runtime never holds the whole model, routed
experts live in per-layer files streamed with `pread` into a bounded slot cache,
and the resident weights are read through explicit offsets rather than by mapping
the world. That is the same reason a 236 GB install is served from a 24 GB Mac.
The measurements that make it a *maybe* on a Mac are the ones to re-take on a
phone, not the ones to assume.

**What is different on iOS, concretely.**

- **No helper process.** The macOS app never loads a model in-process; it owns one
  through a launchd-managed `TinyTitanDecodeService`. iOS gives third-party apps no
  XPC service of that kind, so the app itself would own the model. That is not
  merely plumbing: the decode service is where cancellation, one-model-at-a-time
  and the outbox live today.
- **Memory limits are not macOS's.** macOS `mmap`s `model_weights.bin` and holds
  the mapping for the process's life. On iOS both the app's memory budget and
  `MTLDevice` limits are far smaller, so the streaming path stops being an
  optimisation and becomes mandatory for the resident weights too — including the
  embedding, which is currently read as one mapping.
- **Storage and download.** A 20 GB install in the app container, downloaded
  resumably and verified against its receipt, with the user able to delete it.
  The installer's range-resume machinery is the right shape; the App Store and
  sandbox rules around it are not something the current CLI answers.
- **Thermals and power.** Sustained decode at Mac rates will throttle a phone.
  This is where ANE prefill earns its place — it is already on by default here
  with a quiet GPU fallback, and a Core ML sidecar is the difference between a
  usable and an unusable power budget on a phone. (The sidecar is roughly 540 MB
  per model and is not yet covered by the install receipt — that would need to be
  fixed first.)
- **Foreground/background.** iOS will not let the app hold the model across
  suspension in the way a Mac process does; the model has to be released and
  reloaded, which changes what "one model resident" costs.

**What it would take.** A shared inference core with the file-backed layers
swappable (this is the modularity work already noted in the tracker), an iOS
storage/download/verification layer, an in-process session owner replacing the
decode service, and an app that is honest about the memory ceiling — the model
picker should show what fits, and refuse the rest, rather than fail on load.

**Open questions.** Whether `MTLDevice` limits on the target devices allow the
expert slot cache to be large enough for the routing working set. What the real
sustained decode rate is before thermal throttling. Whether the smallest useful
model is a 4-bit 35B-A3B (about 20 GB) or something smaller still.

**First step.** Measure, on one device, the two numbers everything else depends
on: achievable read bandwidth from the app container, and sustained decode rate
before the phone throttles. If either is far below the Mac's, the design changes
before any UI is written.

---

## DeepSeek V4.1-Flash

**What it is.** A multimodal Mixture-of-Experts release, MIT-licensed, posted to
Hugging Face as [`deepseek-ai/DeepSeek-V4.1-Flash`](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)
in September 2026. As the model card and its coverage report: **552B** backbone
parameters with an asymmetric activation budget — **8B per token in prefill and
16B in decode** — organised as a 40-layer transformer, described as a 20-layer
causal encoder followed by a 20-layer decoder. Each MoE layer holds 1 shared
expert and 384 routed experts, with 6 routed experts activated per token. Context
runs to 1M tokens, with a KV-cache footprint quoted at **890 bytes per token**,
claimed as roughly a quarter of V4-Flash's. Instruct benchmarks at maximum
reasoning effort are quoted as Terminal-Bench 2.1 90.6 Pass@1, DeepSWE v1.1 74.2,
GSM8K 93.0, MMLU-Pro 74.1, Codeforces 3471.

**Why it is wanted.** 552B parameters that fire 8B per token is a shape this
project's whole architecture is aimed at: the streaming installer and the expert
slot cache exist so that a model larger than memory can still be served, and an
8B activation budget means the *compute* per token is not the problem — the read
bandwidth is. The MIT licence also removes the usual distribution question. At
about 276 GB for a 4-bit install it would be the largest thing this project has
packaged, above the 236 GB Qwen3.8 8-bit install, and it is only conceivable at
all because nothing is held whole.

**Why it is very large.** This is a new architecture, not a new checkpoint, and
several of its defining features have no counterpart in the codebase:

- **A causal encoder *and* a decoder.** Every family TinyTitan runs is a single
  decoder stack with a mask per layer. A 20+20 split with different behaviour in
  each half is a new execution shape, new mask handling and new position
  semantics, not a config change.
- **Asymmetric activation per phase.** TinyTitan assumes one top-K per model; this
  activates 8B in prefill and 16B in decode, i.e. a different expert count per
  phase. The routing, the fetch planning and the slot cache all currently assume
  one K.
- **384 routed experts with 6 active.** Within reach of the existing kernels,
  which are written for up to 512 experts, but the working-set and stride
  arithmetic would all need re-deriving and re-measuring.
- **A KV scheme TinyTitan does not have.** 890 bytes/token at 1M context is not
  FP16 KV and not the 4/8-bit group-64 quantization this project implements; it
  implies a different attention/KV design that would have to be read from the
  released implementation and then implemented.
- **Multimodal by default.** Native vision, where TinyTitan is deliberately text-only
  and converts towers away.

**What it would take.** Treat it as a project the size of the Qwen3.8-Flash-Next
port, and then some. The order that minimises wasted work: read the released
config and reference implementation and write down the architecture *first*;
decide whether the causal-encoder half reduces to something the existing kernels
can express; only then write a converter. A 276 GB install that fails halfway is
an expensive way to find out the mask model does not fit.

**Open questions.** Whether the encoder half is architecturally distinct or a
naming choice for the first 20 layers. Whether the 6-routed-expert and the
asymmetric K can be represented as two routing budgets, or need a genuinely
different fetch planner. What the 890 bytes/token is made of, and whether it can
be approximated acceptably with the existing quantized-KV kernels for a first
cut.

**First step.** An architecture note from the released config and weights — no
install, no downloads beyond the config and index. If that note says the mask and
routing model does not fit what the runner does today, that is the finding, and
it is much cheaper than discovering it mid-install.

---

## On ordering

If any of these is picked up, the useful order is the one that buys information
cheapest: **KAT-Coder** is nearly free and tests the install path against a
familiar architecture; **Open Responses** has an external conformance suite and
turns an estimate into a list; **iOS** depends on two measurements that can be
taken in an afternoon before any code is written; **DeepSeek V4.1-Flash** is a
research question first and an engineering task second, and should not start with
a download.
