<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Multimodal Input

TinyTitan serves image, video and PDF input on every install whose engine plugin
declares it and whose weights are present. The route tells a client what it can
accept in `GET /v1/models`, so a client no longer has to guess — or be told by
hand that a model is text-only.

> [!IMPORTANT]
> **The shipped routes** (v7.6 LTS): Qwen 4 35B-A3B 4E-16R (image, video, PDF),
> Ornith 1.5 35B-A3B 4-bit (image, video, PDF), Inkling 2 Mini UD-Q4_K_XL
> (image, PDF) and Inkling 2 Mini NVFP4 (image, PDF). A route reports only what
> its install actually carries: an install without the vision sidecar answers
> `"vision": false` and refuses image content by name.

## What the server advertises

`GET /v1/models` includes, for each route:

| Field | Meaning |
| --- | --- |
| `context_length`, `max_model_len` | the window the server accepts |
| `architecture.input_modalities` | `text`, `image`, `video`, `pdf` as supported |
| `architecture.modality` | e.g. `text+image+video+pdf->text` |
| `capabilities.vision` / `.video` / `.pdf` | booleans clients read before attaching |
| `capabilities.tools` / `.reasoning` / `.streaming` | the rest of the route |
| `meta.n_ctx`, `meta.multimodal` | llama.cpp's dialect |

A client that reads any one of these dialects (OpenRouter's `architecture`,
vLLM's `max_model_len`, llama.cpp's `meta`, pi's discovery fields) sees the same
truth. Check it before blaming the client:

```bash
curl -s http://127.0.0.1:8080/v1/models | python3 -m json.tool
```

## Start the server

```bash
.build/release/TinyTitanServer \
  --model models/qwen4-35b-a3b_4E16R \
  --ram-budget 12G --max-context 262144 \
  --reasoning off
```

Use `--reasoning on` (or a level) for tasks that need thinking; it is slower.
Vision work needs no extra flag: the plugin's sidecar decides availability.

## Attach a file

The API accepts three shapes, and the client picks one:

- OpenAI chat: `image_url` with a `data:` URL, `file` with `file_data` for a PDF,
  `video_url` with a `data:` URL.
- OpenAI Responses: `input_image` / `input_file`.
- Anthropic: `image` or `document` blocks with base64 sources.

Remote URLs are refused on purpose: the server does not fetch the network, and a
URL the client can reach is not a URL the model may read.

## Client recipes

Status is measured on this Mac (M3 24 GB) on 2026-12-07; see the Project Tracker
(TT-151) for the full client × media matrix.

| Client | Configure | Image | PDF | Video |
| --- | --- | --- | --- | --- |
| OpenCode | `plugins/opencode-tinytitan/opencode.json` | pending | pending | pending |
| Claude Code | `ANTHROPIC_BASE_URL=http://127.0.0.1:8080` | see tracker | see tracker | — |
| Codex CLI | `~/.codex/config.toml` | see tracker | — | — |
| Pi | `~/.pi/agent/models.json` | **pass** (`Apples`) | pending | — |
| Qwen Code | `--openai-base-url` | see tracker | see tracker | — |
| Cline | `cline auth -p openai -b ...` | see tracker | see tracker | — |
| Continue CLI | `~/.continue/config.yaml` | see tracker | see tracker | — |
| Crush | `~/.config/crush/crush.json` | see tracker | see tracker | — |
| Goose | `~/.config/goose/config.yaml` | see tracker | — | — |
| Aider | `--openai-api-base` | see tracker | — | — |
| Codewhale | `--base-url` | see tracker | — | — |
| OpenHands | `LLM_BASE_URL` | see tracker | — | — |

## "Model doesn't support image input"

1. Check `capabilities.vision` for the exact id the client sends (the `-fast`
   alias included). A route that says `false` is a text-only install.
2. Check the client's own model entry. Most clients keep a second copy of
   `input: ["text", "image"]` in their config and will drop the image before the
   request even leaves the machine.
3. Send the request with `curl` to separate the model from the client. A red PNG
   through `image_url` must answer "Red"; if it does, the client is the layer to
   fix.
4. An image smaller than ~64 px can be rejected by a client's resize step; use a
   normal screenshot or photo.
5. **A shipped install reports `vision: false` on a fresh install?** Every
   family's tower is a separate sidecar (`<install>/vision/`) because the text
   converter drops `model.visual.*`. `tools/install_models.sh` now extracts it
   as the last install step; if it was skipped, the server logs the missing path
   and this is the command per family:
   - Qwen 4: `--repo Qwen/Qwen4-35B-A3B --revision c06f0c19d9411aba77f8d5948f69ae825c7161cb`
   - Ornith: `--repo ornith-ai/Ornith-1.5-35B-A3B --revision 10fbf86fed7ecee4a061f8b499a618f46001cac1`
   - Inkling: `--repo thinkingmachines/Inkling-2-Mini --revision ed40e7da625f594fc9c4990f5f66be24873c22d7`

   `python3 tools/extract_qwen4_vision.py <those flags> --output models/<install>/vision`,
   then restart the server.

## Per-client recipes

Start the server as above, then use the client's own provider setting. The full
files are in the repository under `plugins/tinytitan-clients/`.

**OpenCode** — `plugins/opencode-tinytitan/opencode.json` already declares the
`tinytitan` provider with `image`, `video` and `pdf` modalities. Run:

```bash
opencode run --model tinytitan/qwen4-35b-a3b_4E16R -f photo.jpg "What is this?"
```

**Claude Code** — it speaks Anthropic `/v1/messages`. Point it at the server and
give it the served id (it warns about an unknown model; the window is real):

```bash
ANTHROPIC_BASE_URL=http://127.0.0.1:8080 ANTHROPIC_AUTH_TOKEN=tinytitan ANTHROPIC_API_KEY=tinytitan claude --model qwen4-35b-a3b_4E16R
```

Images and PDFs are attached in the client; headless use passes an
`image` or `document` content block in `--input-format stream-json`.

**Codex CLI** — `~/.codex/config.toml` names a `responses` provider:

```toml
model = "qwen4-35b-a3b_4E16R"
model_provider = "tinytitan"
[model_providers.tinytitan]
base_url = "http://127.0.0.1:8080/v1"
wire_api = "responses"
env_key = "TINYTITAN_API_KEY"
```

```bash
TINYTITAN_API_KEY=tinytitan codex exec "What is this?" -i photo.jpg
```

**Pi** — `~/.pi/agent/models.json` declares the provider and the model's
`input: ["text", "image"]`:

```bash
pi -p --model tinytitan/qwen4-35b-a3b_4E16R @photo.jpg "What is this?"
```

**Qwen Code** — OpenAI-compatible flags:

```bash
qwen -p "@photo.jpg What is this?" --auth-type openai   --openai-base-url http://127.0.0.1:8080/v1 --openai-api-key tinytitan   -m qwen4-35b-a3b_4E16R
```

**Cline** — `cline auth -p openai -k tinytitan -b http://127.0.0.1:8080/v1 -m
qwen4-35b-a3b_4E16R`, then `cline "…" -P openai-compatible -m …`.

**Continue CLI** — `~/.continue/config.yaml` with an `openai` model whose
`apiBase` is the server; `cn -p --prompt "@photo.jpg What is this?"`.

**Crush** — `~/.config/crush/crush.json` with a provider of type `openai`;
`crush run "@photo.jpg What is this?"`.

**Goose** — `~/.config/goose/config.yaml` sets `GOOSE_PROVIDER: openai`,
`OPENAI_HOST`, `OPENAI_BASE_PATH: v1/chat/completions`;
`goose run -t "What is this? The file is /abs/photo.jpg"`.

**Aider** — `aider --openai-api-base http://127.0.0.1:8080/v1 --model
openai/qwen4-35b-a3b_4E16R photo.jpg --message "What is this?"`.

**Codewhale** — `codewhale --provider openai --model qwen4-35b-a3b_4E16R
--base-url http://127.0.0.1:8080/v1 --api-key tinytitan exec --auto "@photo.jpg
What is this?"`.

**OpenHands** — set `LLM_MODEL=openai/qwen4-35b-a3b_4E16R`,
`LLM_BASE_URL=http://127.0.0.1:8080/v1`, `LLM_API_KEY=tinytitan`, then
`openhands --headless -t "What is this? The file is /abs/photo.jpg"`.

## Throughput and payload size

A client's own prompt is the dominant cost, not the media. Claude Code sends
about **10.8k tokens** for one JPEG (its tools, skills and system prompt), which
is 12-14 minutes of prefill on a 24 GB M3. Pi with `--no-tools
--no-context-files --system-prompt "Answer with one word."` sends ~470 tokens
and answers in under a minute once warm.

`--max-request-mib` (default 16) is the ceiling on one request body. A media
turn carries the file as base64 beside the prompt: the old 1 MiB default
refused a real Codex image turn with `413 Payload Too Large`.

## Hardware: GPU, not ANE

The vision tower runs on the **GPU** through MetalPerformanceShaders. The
Neural Engine does not serve media in this release: no shipped install carries
an ANE prefill sidecar, the measured Qwen 4 sidecar failed the identical-output
quality gate, the eligibility window only covers chunk-aligned prompts above
4,096 tokens (a single image never reaches it), and it is disabled entirely
when the KV cache is host-streamed at 256K. The reasoning, with file references
and measurements, is in `docs/ane-media-prefill-verdict.md` in the repository.

## Limits

- No client in the matrix sends video today; video is an API surface
  (`video_url`), so test it with `tools/api-feature-check.py --video`.
- PDF pages are rendered to images at 512 px on the long edge; a dense
  full-page scan may lose small print. Send a page crop for fine detail.
- Vision prefill is CPU/GPU work on a 24 GB Mac: a PDF page takes roughly a
  minute at 12G/256K, an image a few seconds.
