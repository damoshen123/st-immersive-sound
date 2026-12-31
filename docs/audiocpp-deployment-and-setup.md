# audio.cpp Deployment & ST-Immersive-Sound Setup Guide (`v0.9.9`)

> **Language**: **English (Primary / Agent Reference)** | [中文版](./audiocpp-deployment-and-setup_zh.md)
>
> Related guide: [Irodori-TTS v5 Voice & Tagging Guide](./irodori-v5-guide.md) ([中文版](./irodori-v5-guide_zh.md))

This guide describes how to deploy a portable local **audio.cpp (`v0.9.9`)** multi-model TTS server and connect it natively to this fork of **SillyTavern `st-immersive-sound`**. It focuses on **local deviations from upstream defaults**, **model selection**, and **exact plugin configuration** rather than duplicating upstream installation steps.

### Upstream References

- Repository: <https://github.com/0xShug0/audio.cpp>
- Pinned release: <https://github.com/0xShug0/audio.cpp/releases/tag/v0.9.9>
- Server README: <https://github.com/0xShug0/audio.cpp/blob/main/app/server/README.md>
- Server config examples: <https://github.com/0xShug0/audio.cpp/blob/v0.9.9/examples/server/README.md>
- Model docs index: <https://github.com/0xShug0/audio.cpp/blob/main/docs/models/index.md>
- Irodori-TTS v5 tagging & reference-audio SOP: <https://github.com/pathetic777/irodori-character-asmr-sop>

> Do not mix `v0.9.9` binaries with model specs or preview weights from newer releases.

---

## 0. Placeholder Conventions

Replace all angle-bracket placeholders with values from your environment:

| Placeholder | Meaning | Example |
| --- | --- | --- |
| `<DEPLOY_ROOT>` | Portable server root directory | `D:/audio-service` |
| `<CONFIG>` | Server JSON config filename inside `<DEPLOY_ROOT>` | `server.json` |
| `<PORT>` | HTTP listen port | `8080` |
| `<NARRATION_PORT>` | Optional second server port for dual-process parallelism | `8081` |
| `<SERVER_EXE>` | Server binary inside `<DEPLOY_ROOT>/runtime/` | `audiocpp_server.exe` |
| `<MODEL_ID>` | Logical model ID defined in `server.json` | `indextts25`, `cosyvoice3`, `irodori-v5-f16`, `omnivoice`, `qwen3-tts-06b` |
| `<FRONTEND_ORIGIN>` | Exact browser Origin of SillyTavern | `http://192.0.2.10:8000` |

`192.0.2.10` is an RFC 5737 documentation IP, not a real server address.

---

## 1. Key Deviations from Upstream Defaults

Follow the upstream release instructions to unpack `runtime/` (binaries + CUDA runtime DLLs) and install model packages into `models/`. The table below summarizes the deviations used by this setup:

| Item | Upstream Default / Example | Recommended Setup | Rationale |
| --- | --- | --- | --- |
| Model paths | Absolute paths in examples | **Relative paths** (relative to `<CONFIG>` directory, NOT `models_root` or CWD) | Entire `<DEPLOY_ROOT>` stays portable across drives/machines |
| Listen address / port | `127.0.0.1:8080` | Keep loopback `127.0.0.1`; custom `<PORT>` optional | Safe default; avoid exposing management UI without a proxy |
| CORS | Disabled by default | Explicit Origin allowlist (never `*`), **or** use SillyTavern `/proxy` | CORS is not authentication; non-browser clients ignore it |
| `max_loaded_models` | `0` (unlimited); small-VRAM examples use `1` | `2` on 12 GB+ GPUs if running dual-model parallel; `1` if VRAM-constrained | Allows dialogue + narration models to stay resident |
| Model source | Hugging Face default packages | Official default GGUF packages; ModelScope mirror if HF is unreachable | Same runtime format |
| `qwen3-tts-06b` | Pre-quantized GGUF | Fallback: native safetensors directory + `session_options["qwen3_tts.weight_type"] = "q8_0"` | Use only when default GGUF source is unreachable |
| `irodori-v5-f16` | Official package / converter | Fallback: convert upstream weights locally with `--type f16` | Self-contained GGUF; Python + `torch`/`safetensors` needed only at convert time |
| `Qwen3-ASR` | Not required | Optional CLI-only model for transcription/QA | Do **not** register in `<CONFIG>` online models list |
| `refs/` & sidecar `.txt` | Not shipped in Release | User-maintained dry reference WAVs + optional UTF-8 `<stem>.txt` | Plugin can auto-load sidecar `.txt` into `refText` |

---

## 2. Model Roles, Capabilities & Recommended Pairings

### 2.1 Five Supported Model Families

| Model Family (`family`) | Primary Role | Languages | Voice Cloning | Expressive Control | Resource / Speed Notes | Key Requirements |
| --- | --- | --- | --- | --- | --- | --- |
| **`index_tts2`** (IndexTTS 2.5) | **Chinese character dialogue** | `zh` `en` `ja` `es` `ar` | Required (`voice_ref`) | Strong: `emotion_text` + `emotion_alpha` or 8-D `emotion_vector` | Heavier VRAM and first-load cost | `emotion_alpha` defaults to `1.0` upstream; `0.6` is more natural |
| **`irodori_tts_v5`** (Irodori-TTS v5 Small F16) | **Japanese character dialogue / ASMR / whispers** | `ja` only | Optional (`voice_ref` and `instruct` are mutually exclusive) | Strongest: `style_instruct`, 7 closed `<...>` tags, lowercase `[...]` event/delivery tags, `continuation_audio` | Non-quantized F16 (~2.4 GiB GGUF); experimental in `v0.9.9` | See [Irodori-TTS v5 Guide](./irodori-v5-guide.md) |
| **`omnivoice`** (OmniVoice Q8_0) | **Fast multilingual narration / batch reading** | 600+ | Optional (`voice_ref` OR voice design `instruct`) | Basic: `instruct` when no `voice_ref`; no fine-grained emotion decoupling | Fastest narration model; supports native `/v1/tasks/batch` (optimal `batch=2`) | **When `voice_ref` is sent, `reference_text` is mandatory** (HTTP 500 otherwise). Non-commercial CC-BY-NC |
| **`cosyvoice3`** (CosyVoice 3 Q8_0) | **Balanced multilingual narration / reading** | `zh` `en` `ja` `ko` `de` `es` `fr` `it` `ru` `yue` | Required (`voice_ref`) | Moderate: `zero_shot`, `cross_lingual`, `instruct` | Fast, moderate VRAM, 24 kHz output; commercially usable | **Set `text_chunk_size: 50`** (default `600` causes early-EOS truncation on long narration). Mismatched `reference_text` worsens truncation |
| **`qwen3_tts`** (Qwen3-TTS 0.6B CustomVoice) | **Preset-voice narration fallback** | 10 langs | CustomVoice uses built-in `voice_id` presets (not arbitrary cloning) | Limited at 0.6B | Slower than OmniVoice/CosyVoice 3; no `reference_text` needed | For arbitrary cloning, use a Qwen3-TTS Base package instead |

### 2.2 Recommended Pairings for `ST-Immersive-Sound`

Because `ST-Immersive-Sound` natively routes **character dialogue (`<VOICE>`)** and **narration** to separate models within `audio.cpp`, pair one expressive dialogue model with one fast narration model:

| Profile | Best For | Dialogue Model | Narration Model | License & Hardware Notes |
| --- | --- | --- | --- | --- |
| **A: Japanese Dialogue (Recommended)** | Galgame, light novels, ASMR (`ja` speech + `zh`/`en` subtitles) | `irodori-v5-f16` (`irodori_tts_v5`) | `cosyvoice3` (`cosyvoice3`) | Balanced quality/VRAM, commercial-friendly narration |
| **B: Japanese Dialogue (Fastest Parallel)** | Personal / non-commercial speed priority | `irodori-v5-f16` (`irodori_tts_v5`) | `omnivoice` (`omnivoice`, `batch=2`) | Fastest dual-model parallel throughput (~18–20% faster than CosyVoice 3 in mixed workloads); OmniVoice is CC-BY-NC |
| **C: Chinese Dialogue** | Chinese roleplay with emotional nuance | `indextts25` (`index_tts2`) | `omnivoice` or `cosyvoice3` | Highest Chinese expressiveness; heavier VRAM (12 GB+ recommended for dual residency) |

### 2.3 Canonical `/v1/audio/speech` Payload Examples

Dialogue — IndexTTS 2.5 (`index_tts2`):

```json
{
  "model": "indextts25",
  "input": "<dialogue text>",
  "voice_ref": "<server-side path to character WAV>",
  "language": "zh",
  "options": {
    "use_emotion_text": true,
    "emotion_text": "低声、带一点委屈和气声",
    "emotion_alpha": 0.6
  }
}
```

Dialogue — Irodori-TTS v5 (`irodori_tts_v5`):

```json
{
  "model": "irodori-v5-f16",
  "input": "[soft trailing exhale]<whisper>[teasing, intimate]ねえ、こっちに来て。</whisper>",
  "voice_ref": "<server-side path to character WAV>",
  "language": "ja",
  "options": {
    "style_instruct": "落ち着いた口調で、少し息を混ぜて優しく。",
    "t_schedule_mode": "sway",
    "sway_coeff": -1.0,
    "text_guidance_scale": 3.0,
    "speaker_guidance_scale": 3.6,
    "style_guidance_scale": 5.3,
    "tag_guidance_scale": 5.5
  }
}
```

Narration — CosyVoice 3 (`cosyvoice3`):

```json
{
  "model": "cosyvoice3",
  "input": "<narration paragraph>",
  "voice_ref": "<server-side path to narrator WAV>",
  "reference_text": "<exact transcript matching narrator WAV>",
  "language": "zh",
  "options": {
    "template_name": "zero_shot",
    "text_chunk_size": 50
  }
}
```

Narration — OmniVoice (`omnivoice`):

```json
{
  "model": "omnivoice",
  "input": "<narration paragraph>",
  "voice_ref": "<server-side path to narrator WAV>",
  "reference_text": "<exact transcript matching narrator WAV>",
  "language": "zh"
}
```

---

## 3. Portable Directory Layout & `server.json`

```text
<DEPLOY_ROOT>/
├── runtime/          # Unpacked official audio.cpp v0.9.9 release + CUDA DLLs
├── models/           # Model GGUF files or safetensors directories
├── server.json       # Portable config using relative paths only
├── refs/             # Optional user reference WAVs (+ optional matching <stem>.txt)
├── logs/             # Optional server logs
└── outputs/          # Optional smoke-test outputs
```

Rules:
- Use forward slashes `/` and **relative paths** in `server.json` (no drive letters or usernames).
- Relative `models_root` and every `models[].path` resolve relative to **`server.json`'s directory**, NOT `models_root` itself. Always keep the `models/` prefix in `models[].path`.

```json
{
  "host": "127.0.0.1",
  "port": 8080,
  "backend": "cuda",
  "device": 0,
  "threads": 4,
  "lazy_load": true,
  "max_loaded_models": 2,
  "ui": true,
  "ui_management": true,
  "models_root": "models",
  "cors_origins": [
    "http://127.0.0.1:8000",
    "http://localhost:8000",
    "http://192.0.2.10:8000"
  ],
  "models": [
    {
      "id": "indextts25",
      "family": "index_tts2",
      "path": "models/IndexTTS2.5-GGUF/index-tts2_5-q8_0.gguf",
      "task": "tts",
      "mode": "offline"
    },
    {
      "id": "cosyvoice3",
      "family": "cosyvoice3",
      "path": "models/CosyVoice3-GGUF/cosyvoice3-q8_0.gguf",
      "task": "tts",
      "mode": "offline"
    },
    {
      "id": "irodori-v5-f16",
      "family": "irodori_tts_v5",
      "path": "models/Irodori-TTS-v5-Small-GGUF/irodori-tts-v5-small-f16.gguf",
      "task": "tts",
      "mode": "offline"
    },
    {
      "id": "omnivoice",
      "family": "omnivoice",
      "path": "models/OmniVoice-GGUF/omnivoice-q8_0.gguf",
      "task": "tts",
      "mode": "offline"
    },
    {
      "id": "qwen3-tts-06b",
      "family": "qwen3_tts",
      "path": "models/Qwen3-TTS-12Hz-0.6B-CustomVoice",
      "task": "tts",
      "mode": "offline",
      "session_options": {
        "qwen3_tts.weight_type": "q8_0"
      }
    }
  ]
}
```

### Important Runtime Flags

- **`--ui` and `continuation_audio`**: The plugin's Irodori v5 **auto-continuation (`continuation_audio`)** uploads the previous WAV through audio.cpp's built-in `POST /v1/ui/upload` endpoint. **Disabling `--ui` disables `/v1/ui/upload` and breaks auto-continuation.** Keep `--ui` enabled on trusted local networks (you can still disable `--ui-management` separately if you want to lock down model downloads).
- **`max_loaded_models`**: Set `2` to keep one dialogue model + one narration model resident for dual-model parallel synthesis; drop to `1` if you hit VRAM OOM.

---

## 4. Model Fallbacks & Reference Audio Basics

### 4.1 Model Installation Fallbacks

- **Default packages (`index_tts2`, `cosyvoice3`, `omnivoice`)**: Install via upstream `tools/model_manager_v2.py` or WebUI Models tab. If Hugging Face is unreachable, pass the ModelScope mirror repo documented in upstream README (`--source modelscope --source-repo <mirror>`).
- **`qwen3-tts-06b` safetensors fallback**: Only if the pre-quantized GGUF is unreachable. Place the full official `Qwen3-TTS-12Hz-0.6B-CustomVoice` directory under `models/`, point `path` at the directory, and set `session_options["qwen3_tts.weight_type"] = "q8_0"`.
- **`irodori-v5-f16` local conversion fallback**: Download upstream `Irodori-TTS-v5-Small` and `Semantic-DACVAE-Japanese-32dim` weights, prepare the codec `.safetensors`, then run the official converter with `--type f16` (requires Python with `torch` and `safetensors` only during conversion). The resulting GGUF is self-contained.

### 4.2 Reference Audio Format Requirements

- Recommended format: **48 kHz, mono, 16-bit PCM WAV**, duration **15–28 s**, gently trimmed head/tail silence, loudness normalized near **-19.0 LUFS**, true peak **<= -1.5 dBTP**.
- Always verify valid RIFF/WAV headers and back up active files before replacing them.
- In `/v1/audio/speech`, `voice_ref` must be a **path readable by the TTS server** (prefer absolute server-side paths). Client-local paths will fail in remote deployments.

---

## 5. Configuring `ST-Immersive-Sound` (Native Integration)

This fork natively integrates `audio.cpp` — **no external adapter or forwarding script is required**. Open **SillyTavern → Extensions → Immersive Sound → TTS → `audio.cpp`**.

### 5.1 Connection & Model Routing

1. **API URL**: Set to `http://127.0.0.1:<PORT>` (default `http://127.0.0.1:8080`).
2. **Browser Access Mode (`corsProxyMode`)**:
   - `auto` (recommended): tries direct fetch first, falls back to SillyTavern `/proxy/` if blocked by CORS.
   - `proxy`: forces SillyTavern `/proxy/` (requires `enableCorsProxy: true` in SillyTavern `config.yaml`, no `cors_origins` needed on audio.cpp).
   - `direct`: requires exact `<FRONTEND_ORIGIN>` in audio.cpp `cors_origins`.
3. Click **Detect / Refresh Models** to query `/v1/models` and populate the model dropdowns strictly with models actually registered on the server.
4. Choose **Default Dialogue Model** and optional **Narration Model** (blank reuses dialogue model).
5. **Dual-Model Parallelism**: Enable **Parallel Dialogue & Narration** when:
   - Single server has `max_loaded_models: 2` (leave **Narration API URL** blank), **or**
   - A second audio.cpp worker runs on `http://127.0.0.1:<NARRATION_PORT>` (fill **Narration API URL**).
6. **Allow Per-Voice Model Override**: Off by default. Enable only when you intentionally load extra models and want individual voices to route to a different model than the default.

### 5.2 Pure-Frontend Voice Library & Scanning

The extension performs scanning purely in the browser (no SillyTavern server plugin required):

- **Method 1 — Local Folder Picker (zero extra service)**: Click **Select Local Folder** (or a row's folder icon), enter the corresponding server-side path prefix (e.g. `D:\audio-service\refs`), and pick the folder.
- **Method 2 — HTTP(S) Directory / JSON Scan**: Add one or more rows pointing at any `http://` / `https://` directory index (`python -m http.server`, Nginx `autoindex`, or a read-only JSON bridge), set the server-side prefix, and choose subdirectory depth **`0`–`3`**.
- **Reconciliation**:
  - Moved files with a unique matching filename automatically migrate their `refAudio` path while preserving metadata.
  - Deleted files within an authoritative scan scope (`ok && !truncated`, `depth <= maxDepth`) are flagged red for one-click pruning, or removed automatically when **Auto-remove missing scanned voices** is enabled.
- **Language Tagging & Strict Enforcement**:
  - Filename suffixes such as `-zh`, `-jp`/`-ja`, `-en` are auto-detected.
  - Files without a recognizable language suffix are marked **unknown** and strictly blocked until you manually assign a language.
  - Single-language models (such as `irodori_tts_v5`) only allow voices matching their supported language.
- **No-Reference Mode (`__noref__`)**: Supported by `irodori_tts_v5` (voice caption / `instruct`), `omnivoice` (auto voice / voice design), and `qwen3_tts` (`custom_voice`). Disallowed by `index_tts2` and `cosyvoice3`.

### 5.3 Reference Text (`reference_text`) Rules

- **Sidecar `.txt` auto-loading**: During local folder, HTTP HTML directory, or JSON scanning, a UTF-8 file sharing the audio stem in the same directory (e.g., `narrator-zh.wav` + `narrator-zh.txt`) is automatically loaded into the voice's `refText` (BOM stripped, newlines collapsed, max 2000 chars). Existing manually edited `refText` values are **never overwritten**.
- **Default Reference Text fallback**: Configurable in the scan card (`defaultRefText`). Resolution order:
  1. Per-request override
  2. Voice's own `refText` (manual or sidecar `.txt`)
  3. Global `defaultRefText`
- **Model-specific guards**:
  - **OmniVoice**: If `voice_ref` is sent without a resolved `reference_text`, the plugin blocks the request locally with an explicit Chinese prompt before hitting the server's HTTP 500.
  - **CosyVoice 3**: In `auto` / `instruct` / `cross_lingual` modes, the plugin **ignores** global `defaultRefText` and uses only the voice's own exact `refText` (falling back to `cross_lingual` when absent), preventing mismatched text from causing severe early EOS. Only explicit `zero_shot` falls back to `defaultRefText`.

### 5.4 Key Plugin Tuning Defaults

- **CosyVoice 3 `text_chunk_size`**: Defaults to **`50`** (recommended `50`, max `80`; blank uses server default `600`) to prevent early-EOS truncation on long narration.
- **Client-side WAV QA & Auto-Retry**: Inspects returned WAVs for silence, severe clipping, and conservative long-text early truncation (accounting for `speed` / `duration_scale`), automatically re-rolling with a new `seed` up to `maxBadAudioRetries`.
- **Inter-Line Pauses (audio.cpp only)**: Configurable same-speaker pause (`0.25 s` default) and speaker/narration switch pause (`0.40 s` default); set `0` for gapless playback.
- **Caching**: Clear cached message audio after changing model, `voice_ref`, `reference_text`, CFG, or LLM presets.

---

## 6. Startup, Verification, Troubleshooting & LAN Sharing

### 6.1 Portable Startup Script (PowerShell)

```powershell
$Root = (Resolve-Path (Join-Path $PSScriptRoot '..')).Path
$ServerExe = Join-Path $Root 'runtime\audiocpp_server.exe'
$ConfigPath = Join-Path $Root 'server.json'
$LogPath = Join-Path $Root 'logs\server.log'
New-Item -ItemType Directory -Force -Path (Split-Path $LogPath) | Out-Null

& $ServerExe --config $ConfigPath --ui --ui-management --backend cuda --log --log-file $LogPath
```

### 6.2 Verification Checklist

```bash
# 1. Health & loaded model paths
curl -s http://127.0.0.1:8080/health
curl -s http://127.0.0.1:8080/v1/models

# 2. CORS check (allowed vs disallowed Origin)
curl -i http://127.0.0.1:8080/health -H "Origin: http://192.0.2.10:8000"
curl -i http://127.0.0.1:8080/health -H "Origin: http://evil.example"
```

Verify:
1. `/health` reports expected version (`0.9.9`) and backend (`cuda`).
2. `/v1/models` returns exact model IDs with paths resolving under `<DEPLOY_ROOT>/models/...`.
3. Disallowed Origin receives no `Access-Control-Allow-Origin` header.
4. Each model succeeds via the plugin's built-in **Test Tool** (valid audible WAV, sane duration).
5. Moving `<DEPLOY_ROOT>` to another directory/drive still works when launched from a different CWD.

### 6.3 Troubleshooting

| Symptom | Check First |
| --- | --- |
| Model file not found | Confirm `models[].path` is relative to `server.json` and retains the `models/` prefix |
| Browser CORS error | Match exact `protocol://host:port` in `cors_origins`, or switch plugin `corsProxyMode` to `auto`/`proxy` |
| OmniVoice HTTP 500 / blocked | Provide matching `reference_text` (or sidecar `.txt` / `defaultRefText`), or pick `__noref__` (Voice Design) |
| CosyVoice 3 truncates narration | Keep `text_chunk_size` at `50` (max `80`) and ensure `reference_text` matches the WAV verbatim |
| `continuation_audio` fails | Ensure `--ui` is enabled so `/v1/ui/upload` is active |
| VRAM OOM on model switch | Set `max_loaded_models: 1` or disable **Parallel Dialogue & Narration** |
| Empty or near-silent WAV | Verify valid PCM WAV header, sufficient clip length, and accurate `reference_text` |

### 6.4 LAN / Remote Sharing

Do **not** bind `host: "0.0.0.0"` with management UI exposed directly. Instead:
1. Keep audio.cpp on `127.0.0.1:<PORT>`.
2. Place a reverse proxy (Nginx / Caddy) in front with TLS, authentication, firewall allowlisting, and extended read timeouts.
3. Put `--ui-management` off on shared/untrusted networks. Keep `--ui` enabled only if trusted clients need `/v1/ui/upload` (`continuation_audio`).
4. Add only exact trusted browser Origins to `cors_origins` (never `*`).

---

## 7. Minimal End-to-End Checklist

1. Unpack `audio.cpp v0.9.9` into `<DEPLOY_ROOT>/runtime/`.
2. Install your chosen model pair (e.g., `irodori-v5-f16` + `cosyvoice3`) under `<DEPLOY_ROOT>/models/`.
3. Create portable `<DEPLOY_ROOT>/server.json` with relative paths and `max_loaded_models: 2` (or `1` for tight VRAM).
4. Start server with `--ui` (keep `--ui` for `continuation_audio`).
5. In `ST-Immersive-Sound`, connect, click **Detect / Refresh Models**, select dialogue + narration models, scan `refs/` (with sidecar `.txt` where needed), and run one test synthesis per model.
6. If using Irodori-TTS v5, follow [Irodori-TTS v5 Voice & Tagging Guide](./irodori-v5-guide.md).
