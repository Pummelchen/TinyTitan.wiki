<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Cookbook

Copy-paste recipes for the things people actually do, each with what you should
see. They assume you have followed [Getting Started](Getting-Started): the Mac is
checked, the release build exists, and at least one model is installed. Every
command here uses `models/qwen3.5_4B_4Bit`; substitute any directory
`tools/install_models.sh` prints as `installed`.

The recipes are independent, but three of them in order are one complete round
trip — [Start the API and call it](#start-the-api-and-call-it), [Ask for
JSON](#ask-for-json), and stopping the server when you are done.

> [!TIP]
> **One model process at a time.** Before any run below, this should print
> nothing:
>
> ```bash
> pgrep -fl 'TinyTitanServer|TinyTitanCLI|TinyTitanPackageTests|swiftpm-testing-helper|mlx_lm|mlx-lm'
> ```
>
> If it prints a process you did not start, stop rather than killing it.

## Run a single prompt

```bash
.build/release/TinyTitanCLI \
  --model models/qwen3.5_4B_4Bit \
  --prompt "The capital of France is" \
  --max-new 8 \
  --temperature 0
```

```text
 Paris.
A. True
<think>
```

The generated text goes to **stdout**; the timing footer goes to **stderr**, so a
pipeline sees only the answer:

```text
[stop=maxTokens prefill=5tok/0.27s new=8tok decode=0.75s tok/s=10.627]
```

`--quiet` drops the footer, `--max-new` caps the answer, and `--temperature 0`
makes it greedy. `.build/release/TinyTitanCLI --help` lists everything.

## Send a whole conversation

`--messages-file` takes an OpenAI-style array, which is how you keep roles and
multi-turn history without shell quoting:

```bash
cat > /tmp/chat.json <<'JSON'
[
  {"role": "system", "content": "You are terse."},
  {"role": "user", "content": "Name three primary colours."},
  {"role": "assistant", "content": "Red, green, blue."},
  {"role": "user", "content": "Which of those is a wavelength range?"}
]
JSON
.build/release/TinyTitanCLI --model models/qwen3.5_4B_4Bit \
  --messages-file /tmp/chat.json --max-new 64 --temperature 0
```

The model's chat template is applied for you, so the turn structure the model was
trained on is preserved.

## Reproduce an answer exactly

Fix the seed as well as the sampler:

```bash
.build/release/TinyTitanCLI --model models/qwen3.5_4B_4Bit \
  --prompt "List four primes." --max-new 32 --temperature 0.7 --seed 1234
```

Run it twice and the text is identical. `--temperature 0` is greedy and
deterministic on its own; `--seed` is what makes a *sampled* run repeatable.

## See what is installed

```bash
tools/install_models.sh
```

```text
MODEL                WIDTH    STATE      SOURCE
ornith15             4-bit    -          convert_qwen35moe
qwen36               4-bit    installed  convert_qwen35moe
qwen38flash          4-bit    installed  convert
qwen35-4b            4-bit    installed  convert_qwen35
qwen35-9b-8bit       8-bit    installed  convert_qwen35
...
```

`STATE` is `installed` or `-`, and depends on this Mac. The first column is what
`tools/install_models.sh <key>` accepts. The **launcher** takes the base family
keys — `ornith`, `ornith122`, `qwen36`, `agentworld`, `katcoder`, `qwen38`,
`qwen35-2b`, `qwen35-4b`, `qwen35-9b` — with `--bits 4|8` choosing the width, so
a key like `qwen38flash-8bit` installs but is not a launcher key.

## Install a model

```bash
tools/install_models.sh katcoder both      # both widths from ONE download
tools/install_models.sh                    # re-run with no argument to confirm
```

Two widths of the same checkpoint convert from a single fetch, so `both` is
cheaper than installing each width separately. `tools/install_models.sh --help`
lists every key with its source and disk size; [Installation and
Configuration](Installation-and-Configuration) covers staging, disk checks and
the environment variables that move them.

An interrupted download continues where it stopped. The catalogue installer
resumes automatically when you re-run it:

```bash
tools/install_models.sh ornith15-8bit    # same command again
```

`TinyTitanRepack`'s direct-download path takes the flag explicitly:

```bash
swift run -c release TinyTitanRepack \
  --model ornith15-8bit \
  --output models/ornith-1.5_35B_A3B_8Bit \
  --resume
```

To fetch through a mirror, set the Hub's own variable (the converter also takes
`--endpoint`):

```bash
HF_ENDPOINT=https://hf-mirror.com tools/install_models.sh qwen38flash
```

## Start the API and call it

```bash
swift build -c release --product TinyTitanServer
.build/release/TinyTitanServer \
  --model models/qwen3.5_4B_4Bit \
  --port 8083
```

Keep that terminal open. From another one:

```bash
curl --silent http://127.0.0.1:8083/health
curl --silent http://127.0.0.1:8083/v1/models
```

```text
{"status":"ok"}
{"object":"list","data":[{"id":"qwen3.5-4b_4-Bit", ...}, {"id":"qwen3.5-4b_4-Bit-fast", ...}]}
```

```bash
curl --silent http://127.0.0.1:8083/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen3.5-4b_4-Bit",
    "messages": [{"role": "user", "content": "Reply with exactly READY."}],
    "temperature": 0,
    "max_completion_tokens": 16
  }'
```

```json
{
  "choices": [{"message": {"role": "assistant", "content": "READY"},
               "finish_reason": "stop"}],
  "usage": {"prompt_tokens": 17, "completion_tokens": 2, "total_tokens": 19}
}
```

**Take the model id from `/v1/models` rather than typing it.** A server started
with a single `--model <dir>` serves exactly one id and may report it under the
directory's own name; a **catalogue** server (`--models-dir`, which
`tools/server_launcher.sh` starts) lists every install, with `@cpu`/`@gpu`
alternatives for the dense models. The server is loopback-only and has no
authentication — never proxy or expose it. [Local Server and
API](OpenAI-Compatible-Server) has the full endpoint reference.

**Stop it with `Ctrl-C`** in the terminal it runs in, or `pgrep -fl
TinyTitanServer` to find it first — and then read [Ask for JSON](#ask-for-json)
for the rest of the round trip.

## Stream the answer as it is written

Add `"stream": true`; the server sends Server-Sent Events and ends with
`data: [DONE]`:

```bash
curl --no-buffer --silent http://127.0.0.1:8083/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model": "qwen3.5-4b_4-Bit",
       "messages": [{"role": "user", "content": "Count from 1 to 5."}],
       "max_completion_tokens": 40,
       "stream": true}'
```

```text
data: {"choices":[{"delta":{"content":"1"}}]}
data: {"choices":[{"delta":{"content":","}}]}
...
data: [DONE]
```

## Ask for JSON

An object, with no schema beyond "must be an object":

```bash
curl --silent http://127.0.0.1:8083/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model": "qwen3.5-4b_4-Bit",
       "messages": [{"role": "user", "content": "The colour red, as JSON."}],
       "response_format": {"type": "json_object"},
       "max_completion_tokens": 32}'
```

```json
{"choices":[{"message":{"content":"{\n\"The colour\": \"red\"\n}"}}]}
```

A named shape, which the server compiles into a grammar that masks the sampler —
the reply cannot violate the schema:

```bash
curl --silent http://127.0.0.1:8083/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen3.5-4b_4-Bit",
    "messages": [{"role": "user", "content": "Name a colour and give its hex code."}],
    "max_completion_tokens": 64,
    "response_format": {
      "type": "json_schema",
      "json_schema": {
        "schema": {
          "type": "object",
          "properties": {
            "colour": {"type": "string"},
            "hex": {"type": "string"}
          },
          "required": ["colour", "hex"],
          "additionalProperties": false
        }
      }
    }
  }'
```

The schema is nested under `json_schema.schema`. It constrains the **shape, never
the truth** of the content. The supported subset is small and explicit, and
anything outside it is refused by name with the offending keyword — see
`docs/structured-output.md` in the repository.

## Let the model call a function

Send OpenAI-style `tools`; the model answers with `tool_calls` and it is the
client that decides whether to run them:

```bash
curl --silent http://127.0.0.1:8083/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen3.5-4b_4-Bit",
    "messages": [{"role": "user", "content": "What is the weather in Berlin?"}],
    "max_completion_tokens": 128,
    "tools": [{
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Current weather for a city",
        "parameters": {
          "type": "object",
          "properties": {"city": {"type": "string"}},
          "required": ["city"]
        }
      }
    }]
  }'
```

```json
{"choices":[{"message":{"role":"assistant","content":null,
  "tool_calls":[{"id":"call_…","type":"function",
    "function":{"name":"get_weather","arguments":"{\"city\":\"Berlin\"}"}}]},
  "finish_reason":"tool_calls"}]}
```

TinyTitan never executes the call: it generates the request, and the client
applies its own permission policy. Feed the result back as a `role: "tool"`
message to continue the loop.

## Start the API and a coding client together

```bash
tools/server_launcher.sh --client codex --model qwen38 --bits 4
tools/server_launcher.sh --client zed --model qwen38 4 --ram 12
tools/server_launcher.sh                       # ask me everything
tools/server_launcher.sh --client server --port 9123   # API only, your port
```

The launcher starts the server and wires the chosen client's provider config to
it, on `127.0.0.1:8080` unless you answer the port question otherwise (`--port`
or `TINYTITAN_PORT` skips the question). Clients: `server`, `codex`, `claude`,
`qwen`, `opencode`, `zed`. `--ram` targets the whole server process in GB;
anything over half of physical memory is warned about and used anyway, and the
question's default is that half (an unattended run leaves the budget to the
install's own measured profile). Every other installed model stays
reachable by name, one resident at a time.

## Use it from Python

Any OpenAI-compatible client works — point it at the loopback URL. These two
dependencies are enough:

```bash
python3 -m venv .build/client-venv
.build/client-venv/bin/pip install openai
```

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8083/v1", api_key="not-needed")
reply = client.chat.completions.create(
    model="qwen3.5-4b_4-Bit",
    messages=[{"role": "user", "content": "Explain a mutex in two sentences."}],
    temperature=0,
    max_tokens=128,
)
print(reply.choices[0].message.content)
```

The server accepts any API key because it never authenticates, and the same
pattern works for `client.responses` (the Responses API) and the Anthropic SDK
against `/v1/messages`.

## Switch models, or thinking, without restarting

Name a different model in the next request — the server unloads one and loads
the other:

```bash
curl --silent http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model": "qwen3.5-9b_8-Bit",
       "messages": [{"role": "user", "content": "hi"}],
       "reasoning_effort": "off"}'
```

Thinking and effort switch per request in both directions; a switch re-prefills,
because the prompt renders differently. See
[Runtime Controls](Runtime-Controls#switching-mid-session).

## Run a dense model on the CPU

The dense Qwen 3.5 installs run on either engine. Start the server through
`tools/server_launcher.sh` (or any `--models-dir` server), which lists the
`@cpu` id in `/v1/models`, then name it:

```bash
curl --silent http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model": "qwen3.5-4b_4-Bit@cpu",
       "messages": [{"role": "user", "content": "hi"}]}'
```

The CLI reaches the same engine directly, without a server:

```bash
.build/release/TinyTitanCLI --model models/qwen3.5_4B_4Bit \
  --prompt "The capital of France is" --temperature 0 --max-new 8 --engine cpu
```

`--engine gpu` (or no flag) selects the 7.0 GPU path. Only the dense models have
this choice — the MoE families stream experts and are GPU-only.

## Give the model memory

```bash
TINYTITAN_MEMORY=1 .build/release/TinyTitanServer \
  --model models/qwen3.5_4B_4Bit --port 8083
```

Memory is scoped per workspace and outlives the conversation. The workspace
defaults to `default`: the launcher scripts export
`TINYTITAN_WORKSPACE_DIR="$PWD"`, so a launch through them is scoped to the
working directory, while the bare server command above writes to the shared
default store under `~/.tinytitan/memory`. `TINYTITAN_MEMORY_TOOLS=full` exposes
the six `memory_*` functions to the model, and `TINYTITAN_MEMORY_DIR` moves the
store. Off by default; see `docs/agent-memory.md` in the repository.

## Repair a model directory that moved

Moving or renaming an install makes it fail with `trusted install receipt
invalid: model directory mismatch`. The payload is fine — re-issue the receipt in
place:

```bash
swift run -c release TinyTitanRepack \
  --verify-install \
  --input-ssdai models/qwen3.5_4B_4Bit
```

```text
Verified 7 files (2724545695 bytes)
Receipt: …/models/qwen3.5_4B_4Bit/verified-install.json
```

It re-hashes the payload and rebinds it, with no download. Never hand-edit
`verified-install.json`: the path binding is what detects a moved or swapped
directory.

## Measure your own machine

Build once, then follow the [Benchmarking Guide](Benchmarking-Guide) — it fixes
the prompt, seed, context and controls so two runs are comparable. The guided
starting points are `python3 benchmark/coder_cli_benchmark.py --round clients`
(checks every client's wiring without loading a model) and the scripts that page
names. Numbers from one Mac do not transfer to another; measure rather than
assume.

## Where to go next

| To do this | Read |
| --- | --- |
| See every flag, default and environment variable | [Runtime Controls](Runtime-Controls) · [Installation and Configuration](Installation-and-Configuration) |
| Connect Codex, Claude Code, Qwen Code, OpenCode or Zed | [Local Server and API](OpenAI-Compatible-Server) |
| Understand why it is fast, and what is not measured | [System Design](System-Design) · [Benchmarks](Benchmarks) |
| Fix something that is not behaving | [FAQ](FAQ) |
