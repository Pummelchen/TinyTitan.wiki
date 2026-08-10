# Getting Started

This guide installs one Qwen 3.6 35B-A3B quantization and verifies it with the
CLI. Use the 4-bit model first unless you have a specific quality requirement:
it uses the least disk space and is the fastest measured option on the base M3.

## 1. Check the Mac

You need Apple Silicon, macOS 26 or later, Xcode 26, Swift 6.3.3 or a newer
compatible toolchain, and enough free SSD space for the selected installation.

| Quantization | Installed size | M3 decode reference | Practical choice |
| --- | ---: | ---: | --- |
| 4-bit | about 19.55 GB | 12.41 tok/s | Fastest and smallest |
| 6-bit | about 29.12 GB | 6.99 tok/s | Middle quality/storage option |
| 8-bit | about 37.8 GB | 5.31 tok/s | Highest fidelity; slowest measured |

Before loading a model, confirm that memory pressure is acceptable and that no
other NVMAI, TurboFieldfare (upstream), MLX, or local-model process is active.

```bash
memory_pressure -Q
pgrep -fl 'NVMAIServer|NVMAIMac|NVMAIDecodeService|NVMAICLI|mlx_lm|mlx-lm'
```

Do not start a second model process. Stop only a process that you launched.

## 2. Build NVMAI

```bash
git clone https://github.com/Pummelchen/NVMAI.git
cd NVMAI
swift build -c release
```

## 3. Install one quantization

The repacker downloads verified ranges directly into `.gturbo`; it does not
stage a second complete checkpoint. Pick one command:

```bash
# 4-bit
swift run -c release NVMAIRepack \
  --model qwen36 \
  --output scratch/qwen3.6_35B_A3B_4Bit

# 6-bit
swift run -c release NVMAIRepack \
  --model qwen36-6bit \
  --output scratch/qwen3.6_35B_A3B_6Bit

# 8-bit
swift run -c release NVMAIRepack \
  --model qwen36-8bit \
  --output scratch/qwen3.6_35B_A3B_8Bit
```

Optional native MTP acceleration uses one reusable tensor-only sidecar for all
three target quantizations:

```bash
swift run -c release NVMAIRepack \
  --model qwen36-mtp \
  --output scratch/qwen3.6_35B_A3B_MTP_4Bit
```

The sidecar is about 475 MB at the source. It does not duplicate the target's
embedding, LM head, or tokenizer.

If an install is interrupted, repeat its command with `--resume`. Set
`HF_TOKEN` only when Hugging Face explicitly requires authentication.

Verify the completed installation without loading it:

```bash
swift run -c release NVMAIRepack \
  --verify-install \
  --input-gturbo scratch/qwen3.6_35B_A3B_4Bit
```

Use the path matching your selected quantization.

## 4. Run a CLI smoke test

```bash
.build/release/NVMAICLI \
  --model scratch/qwen3.6_35B_A3B_4Bit \
  --prompt "The capital of France is" \
  --max-new 32 \
  --max-context 4096 \
  --temperature 0
```

Generated text appears on standard output and the timing footer on standard
error. A successful run should end normally and report generated-token and
decode timing.

## 5. Choose an interface

- For OpenCode and API clients, continue with
  [OpenAI-Compatible Server](OpenAI-Compatible-Server).
- For interactive local use, build the complete package and launch
  `.build/release/NVMAIMac`.
- For scripts and controlled measurements, continue using
  `NVMAICLI` and read [Runtime Controls](Runtime-Controls).

The Mac app selects its model through the `NVMAI` preference. For
example, select 6-bit before launching it:

```bash
defaults write NVMAI model qwen36-6bit
.build/release/NVMAIMac
```

Valid Qwen values are `qwen36`, `qwen36-6bit`, and `qwen36-8bit`.

## Common problems

| Symptom | Check |
| --- | --- |
| Install will not resume | Use the same `--model` and `--output` values as the interrupted run. |
| Model process exits during load | Check `memory_pressure -Q`, free disk space, and whether another model process is active. |
| API client stays in “Thinking” | Use the explicit NVMAI OpenCode profile and inspect server request/prefill diagnostics. |
| First token is slow | Long prompts require prefill; use exact prompt-state reuse for repeated prefixes. |
| Higher-bit model is unexpectedly slow | 6-bit and 8-bit read more expert data from SSD per generated token. |
