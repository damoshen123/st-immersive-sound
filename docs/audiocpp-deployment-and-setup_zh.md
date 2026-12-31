# audio.cpp 本地部署与 ST-Immersive-Sound 接入指南（`v0.9.9`）

> **语言**：[English (Primary / Agent Reference)](./audiocpp-deployment-and-setup.md) | **中文版**
>
> 配套指南：[Irodori-TTS v5 音色与标签指南（英文）](./irodori-v5-guide.md) | [中文版](./irodori-v5-guide_zh.md)

本文说明如何部署可移植的本地 **audio.cpp（`v0.9.9`）** 多模型 TTS 服务，并直接接入本分支的 **SillyTavern `st-immersive-sound`** 插件。本文只聚焦**相对上游默认的差异**、**模型选型**与**插件原生配置流程**，不重复复制上游安装细节。

### 上游参考链接

- 官方仓库：<https://github.com/0xShug0/audio.cpp>
- 固定版本 Release：<https://github.com/0xShug0/audio.cpp/releases/tag/v0.9.9>
- Server 文档：<https://github.com/0xShug0/audio.cpp/blob/main/app/server/README.md>
- 配置示例：<https://github.com/0xShug0/audio.cpp/blob/v0.9.9/examples/server/README.md>
- 模型文档索引：<https://github.com/0xShug0/audio.cpp/blob/main/docs/models/index.md>
- Irodori-TTS v5 标签与参考音频 SOP 参考：<https://github.com/pathetic777/irodori-character-asmr-sop>

> 不要混用 `v0.9.9` 二进制与更新版本的模型规格或预览权重。

---

## 0. 占位符约定

| 占位符 | 含义 | 示例值 |
| --- | --- | --- |
| `<DEPLOY_ROOT>` | 部署根目录 | `D:/audio-service` |
| `<CONFIG>` | 位于 `<DEPLOY_ROOT>` 下的配置文件名 | `server.json` |
| `<PORT>` | 服务监听端口 | `8080` |
| `<NARRATION_PORT>` | 双进程并行时的旁白服务端口（可选） | `8081` |
| `<SERVER_EXE>` | `runtime/` 下的服务端可执行文件 | `audiocpp_server.exe` |
| `<MODEL_ID>` | `server.json` 中定义的模型 ID | `indextts25`、`cosyvoice3`、`irodori-v5-f16`、`omnivoice`、`qwen3-tts-06b` |
| `<FRONTEND_ORIGIN>` | 浏览器访问酒馆时的完整 Origin | `http://192.0.2.10:8000` |

`192.0.2.10` 为 RFC 5737 文档示例地址，不代表任何真实主机。

---

## 1. 相对上游默认的主要差异

按官方 Release 说明解压 `runtime/` 并安装模型到 `models/` 即可；以下列出本方案的核心差异：

| 项目 | 上游默认 / 示例 | 推荐做法 | 说明 |
| --- | --- | --- | --- |
| 模型路径 | 示例中常填本机绝对路径 | 统一使用**相对路径**（相对 `<CONFIG>` 所在目录，而非 `models_root` 或当前工作目录） | 整个 `<DEPLOY_ROOT>` 可随时迁移到其他盘符或机器 |
| 监听地址 / 端口 | `127.0.0.1:8080` | 保持回环 `127.0.0.1`，可按需改用 `<PORT>` | 最安全；跨机访问请通过反向代理 |
| CORS | 默认关闭 | 显式 Origin 白名单（禁用 `*`），**或**使用酒馆 `/proxy` | CORS 不是鉴权，非浏览器客户端不受限制 |
| `max_loaded_models` | `0`（不限）；小显存示例常设 `1` | 12 GB+ 显存并行场景设 `2`；显存紧张设 `1` | 允许对白与旁白模型同时常驻 |
| 模型来源 | Hugging Face 默认包 | 优先官方量化包；HF 不可达时改用上游说明的 ModelScope 镜像 | 运行格式相同 |
| `qwen3-tts-06b` | 预量化 GGUF | 回退方案：原生 safetensors 目录 + `session_options["qwen3_tts.weight_type"] = "q8_0"` | 仅在默认 GGUF 不可达时使用 |
| `irodori-v5-f16` | 官方包 / 转换器 | 回退方案：上游权重本地转换 `--type f16` | 仅转换时需要 Python + `torch`/`safetensors` |
| `Qwen3-ASR` | 非必需 | 可选，仅通过 CLI 做回读质检 | **不要**写入在线服务 `server.json` |
| `refs/` 与同名 `.txt` | Release 不包含 | 自备干声 WAV + 可选 UTF-8 同名 `.txt` | 插件扫描时可自动载入为 `refText` |

---

## 2. 模型定位、特色与推荐组合

### 2.1 五个支持模型对比

| 模型家族（`family`） | 主要定位 | 语种 | 参考音克隆 | 情感 / 表现力控制 | 速度与显存特点 | 关键要求 |
| --- | --- | --- | --- | --- | --- | --- |
| **`index_tts2`**（IndexTTS 2.5） | **中文角色对白** | `zh` `en` `ja` `es` `ar` | 必选 `voice_ref` | **强**：`emotion_text` + `emotion_alpha` 或 8 维 `emotion_vector` | 显存与首次加载相对较重 | 官方默认 `emotion_alpha=1.0`，建议 `0.6` 起调 |
| **`irodori_tts_v5`**（Irodori-TTS v5 Small F16） | **日文角色对白 / ASMR / 耳语** | 仅 `ja` | 可选（`voice_ref` 与 `instruct` 严格互斥） | **最强**：`style_instruct`、7 个闭口 `<...>` 标签、小写英文 `[...]` 事件/语气标签、`continuation_audio` | 非量化 F16（约 2.4 GiB GGUF）；`v0.9.9` 标记为 experimental | 详见 [Irodori-TTS v5 指南](./irodori-v5-guide_zh.md) |
| **`omnivoice`**（OmniVoice Q8_0） | **多语种快速旁白 / 批处理** | 600+ | 可选（`voice_ref` 或 `instruct` 音色设计） | 基础：无参考时可用 `instruct`；无细粒度情感解耦 | **旁白最快**，支持原生 `/v1/tasks/batch`（推荐 `batch=2`） | **传 `voice_ref` 时必须同时传 `reference_text`**（否则 HTTP 500）。许可为 CC-BY-NC 非商用 |
| **`cosyvoice3`**（CosyVoice 3 Q8_0） | **多语种均衡旁白** | `zh` `en` `ja` `ko` `de` `es` `fr` `it` `ru` `yue` | 必选 `voice_ref` | 中等：`zero_shot`、`cross_lingual`、`instruct` | 速度快、显存中等、24 kHz、可商用 | **长文本务必设 `text_chunk_size: 50`**（默认 `600` 会提前 EOS 截断）；错文会加重截断 |
| **`qwen3_tts`**（Qwen3-TTS 0.6B CustomVoice） | **内置音色旁白备选** | 10 语种 | CustomVoice 使用内置 `voice_id`，不支持任意克隆 | 较弱（0.6B 版本控制有限） | 略慢于前两者；无需 `reference_text` | 若要克隆任意声音请换用 Base 包 |

### 2.2 `ST-Immersive-Sound` 推荐双模型方案

本插件已原生支持将**角色对白（`<VOICE>`）**与**旁白**路由到 `audio.cpp` 内的不同模型：

| 方案 | 适用场景 | 对白模型 | 旁白模型 | 说明 |
| --- | --- | --- | --- | --- |
| **方案 A：日文对白（推荐均衡）** | Galgame、轻小说、ASMR（日配 + 中/英字幕） | `irodori-v5-f16` | `cosyvoice3` | 表现力最强、旁白可商用且显存压力均衡 |
| **方案 B：日文对白（非商用最快）** | 个人使用追求双模型并行极速 | `irodori-v5-f16` | `omnivoice`（`batch=2`） | 混合负载下并行最快；OmniVoice 仅限非商用 |
| **方案 C：中文对白** | 注重中文细腻情绪对白 | `indextts25` | `omnivoice` 或 `cosyvoice3` | 中文情感最强；建议 12 GB+ 显存 |

### 2.3 `/v1/audio/speech` 请求示例

中文对白（IndexTTS 2.5）：

```json
{
  "model": "indextts25",
  "input": "<角色台词>",
  "voice_ref": "<服务端角色参考音路径>",
  "language": "zh",
  "options": {
    "use_emotion_text": true,
    "emotion_text": "低声、带一点委屈和气声",
    "emotion_alpha": 0.6
  }
}
```

日文对白（Irodori-TTS v5）：

```json
{
  "model": "irodori-v5-f16",
  "input": "[soft trailing exhale]<whisper>[teasing, intimate]ねえ、こっちに来て。</whisper>",
  "voice_ref": "<服务端角色参考音路径>",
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

旁白（CosyVoice 3）：

```json
{
  "model": "cosyvoice3",
  "input": "<旁白文本>",
  "voice_ref": "<服务端旁白参考音路径>",
  "reference_text": "<与参考音完全匹配的转写文本>",
  "language": "zh",
  "options": {
    "template_name": "zero_shot",
    "text_chunk_size": 50
  }
}
```

旁白（OmniVoice）：

```json
{
  "model": "omnivoice",
  "input": "<旁白文本>",
  "voice_ref": "<服务端旁白参考音路径>",
  "reference_text": "<与参考音完全匹配的转写文本>",
  "language": "zh"
}
```

---

## 3. 推荐目录结构与可移植 `server.json`

```text
<DEPLOY_ROOT>/
├── runtime/          # 官方 Release v0.9.9 二进制与 CUDA 运行库
├── models/           # GGUF 文件或原生 safetensors 模型目录
├── server.json       # 全相对路径配置文件
├── refs/             # 可选：参考音频 WAV（及可选同名 .txt）
├── logs/             # 可选：运行日志
└── outputs/          # 可选：自检输出
```

路径规则：
- 配置文件统一用正斜杠 `/` 与**相对路径**，不写盘符与用户名；
- `models_root` 与每条 `models[].path` 都相对于 **`server.json` 所在目录** 解析，不会自动拼接 `models_root`，因此 `models[].path` 必须保留 `models/` 前缀。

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

### 重要启动项提醒

- **`--ui` 与 `continuation_audio` 自动续写**：插件的 Irodori v5 **连续对白自动上下文续写**通过服务端内置 `POST /v1/ui/upload` 上传上一句 WAV。**关闭 `--ui` 会同时禁用该接口，导致自动续写不可用**。可信内网可保留 `--ui`（只需按需关闭 `--ui-management` 锁住模型管理页）。
- **`max_loaded_models`**：启用双模型并行时设 `2`；显存吃紧时改回 `1`。

---

## 4. 模型回退安装与参考音频基础规范

### 4.1 模型安装回退方案

- **默认包（`index_tts2` / `cosyvoice3` / `omnivoice`）**：优先用官方 `tools/model_manager_v2.py` 或 WebUI Models 安装；若 HF 网络不可达，按上游说明加 ModelScope 镜像参数（`--source modelscope --source-repo <镜像仓库>`）。
- **`qwen3-tts-06b` safetensors 回退**：仅当预量化 GGUF 无法下载时使用。放好完整目录后将 `path` 指向目录，并设置 `session_options["qwen3_tts.weight_type"] = "q8_0"`。
- **`irodori-v5-f16` 本地转换回退**：下载上游 `Irodori-TTS-v5-Small` 与 `Semantic-DACVAE-Japanese-32dim` 原始权重，准备 codec `.safetensors`，再运行官方转换器 `--type f16`（仅转换时需要 `torch` / `safetensors`）。生成的 GGUF 自包含全部组件。

### 4.2 参考音频基础要求

- 推荐规格：**48 kHz、单声道、16-bit PCM WAV**，时长 **15–28 秒**，温和裁剪首尾静音，响度归一约 **-19.0 LUFS**、True Peak **<= -1.5 dBTP**。
- 确保 WAV 文件头合法；替换正在使用的文件前先备份。
- 请求中的 `voice_ref` 必须是 **TTS 服务器本机可读路径**（建议写服务端绝对路径），不能填客户端本地路径。

---

## 5. 在 `ST-Immersive-Sound` 插件中直接配置（无需外部适配层）

本分支已原生完整接入 `audio.cpp`，**不需要再自己写转发服务**。打开：**酒馆 → 扩展 → 声临其境 → TTS → `audio.cpp`**。

### 5.1 连接与双模型路由

1. **API 地址**：填写 `http://127.0.0.1:<PORT>`（默认 `http://127.0.0.1:8080`）。
2. **浏览器访问方式（`corsProxyMode`）**：
   - `自动`（推荐）：优先直连，跨域失败时自动回退酒馆 `/proxy/`；
   - `酒馆代理`：强制经 `/proxy/`（需在酒馆 `config.yaml` 开启 `enableCorsProxy: true`，此时 `audio.cpp` 可不配 `cors_origins`）；
   - `仅直连`：需在 `audio.cpp` 的 `cors_origins` 精确写入 `<FRONTEND_ORIGIN>`。
3. 点击 **检测 / 刷新模型**：自动读取 `/v1/models` 并仅展示服务端实际存在的模型。
4. 选择 **默认对白模型** 与 **旁白 / 疗愈中心模型**（留空沿用对白模型）。
5. **双模型并行**：
   - 单服务设 `max_loaded_models: 2` 时，**旁白专用 API 地址留空**即可；
   - 若启动两个独立进程（如 `http://127.0.0.1:<NARRATION_PORT>`），填写 **旁白专用 API 地址**。
6. **允许单音色覆盖默认模型**：默认关闭；仅在显存允许同时常驻更多模型、且希望特定音色走独立模型时开启。

### 5.2 纯前端音色扫描与语种治理

插件已改成纯前端扫描（无需任何酒馆服务端插件）：

- **方式一：选择本地文件夹（最简单，零额外服务）**：点击「选择本地文件夹」或单行文件夹图标，输入该目录在 TTS 服务器上的绝对路径前缀（如 `D:\audio-service\refs`）即可导入。
- **方式二：HTTP(S) 目录列表 / JSON 接口**：可填写 `python -m http.server`、Nginx `autoindex` 或任意只读 JSON 中转服务地址，配合子目录扫描深度 **`0`–`3` 级**一键扫描。
- **新增 / 迁移 / 缺失清理**：
  - 同名文件更换子目录后会自动迁移路径并保留原有元信息；
  - 权威扫描范围内（`ok && !truncated` 且深度 `<= maxDepth`）已被远端删除的音色默认标红提示，支持一键清理，或开启「扫描时自动移除远端已删除的音色」。
- **语种识别与严格拦截**：
  - 自动识别 `-zh`、`-jp` / `-ja`、`-en` 等后缀；
  - 无明确语种后缀的音色标记为「未知」，在手动指定语种前严格拦截；
  - 单语种模型（如 `irodori_tts_v5`）只允许选用对应语种的音色。
- **无参考模式（`__noref__`）**：`irodori_tts_v5`（音色描述）、`omnivoice`（自动音色 / Voice Design）、`qwen3_tts`（内置音色）支持；`index_tts2` 与 `cosyvoice3` 必须提供参考音频。

### 5.3 参考文本（`reference_text`）机制

- **同名 `.txt` 自动载入**：三种扫描方式均支持自动读取同目录同主名的 UTF-8 `.txt` 文件（自动去 BOM、压缩换行、限 2000 字），**不会覆盖你已手填的参考文本**。
- **全局「默认参考文本」兜底**：优先级为 **临时覆盖 > 音色自身参考文本（手填或同名 `.txt`） > 默认参考文本**。
- **模型级安全拦截与隔离**：
  - **OmniVoice**：带 `voice_ref` 但无可用 `reference_text` 时，插件在发请求前直接拦截并提示，不再撞 HTTP 500；
  - **CosyVoice 3**：`auto` / `instruct` / `cross_lingual` 模式下**绝不借用全局默认参考文本**（无音色自身文本时自动走 `cross_lingual`），防止错文导致严重提前截断；仅显式选 `zero_shot` 时才回退默认参考文本。

### 5.4 其他关键默认项

- **CosyVoice 3 `text_chunk_size`**：插件默认设为 **`50`**（上限建议 `80`，留空走服务端 `600`），避免长旁白提前 EOS 截断。
- **前端 WAV 质检与自动重抽**：检测静音、严重削波与保守的长文本疑似提前截断（结合 `speed` / `duration_scale` 计算），自动换 `seed` 重抽。
- **句间停顿（仅 `audio.cpp` 生效）**：默认同角色连句 `0.25 s`、换人/旁白切换 `0.40 s`，设为 `0` 即无缝衔接。
- **缓存提示**：改动模型、参考音、`reference_text`、CFG 或预设后，请清理对应消息缓存再重新播放。

---

## 6. 启动脚本、验证清单、排查表与局域网共享

### 6.1 可移植启动脚本（PowerShell）

```powershell
$Root = (Resolve-Path (Join-Path $PSScriptRoot '..')).Path
$ServerExe = Join-Path $Root 'runtime\audiocpp_server.exe'
$ConfigPath = Join-Path $Root 'server.json'
$LogPath = Join-Path $Root 'logs\server.log'
New-Item -ItemType Directory -Force -Path (Split-Path $LogPath) | Out-Null

& $ServerExe --config $ConfigPath --ui --ui-management --backend cuda --log --log-file $LogPath
```

### 6.2 验证清单

```bash
curl -s http://127.0.0.1:8080/health
curl -s http://127.0.0.1:8080/v1/models
curl -i http://127.0.0.1:8080/health -H "Origin: http://192.0.2.10:8000"
curl -i http://127.0.0.1:8080/health -H "Origin: http://evil.example"
```

确认：版本与后端符合预期、所有模型 `path` 解析在 `<DEPLOY_ROOT>/models/...` 下、非白名单 Origin 无 `Access-Control-Allow-Origin`、在插件测试工具中各模型均能成功生成可播放 WAV、把 `<DEPLOY_ROOT>` 换目录后仍能正常启动推理。

### 6.3 常见问题排查

| 症状 | 优先检查 |
| --- | --- |
| 找不到模型文件 | `models[].path` 是否相对 `server.json` 且保留了 `models/` 前缀 |
| 浏览器跨域失败 | `cors_origins` 是否精确匹配 `协议://主机:端口`，或改用插件 `自动 / 酒馆代理` |
| OmniVoice 报 500 / 被拦截 | 是否提供匹配的 `reference_text`（或同名 `.txt` / 默认参考文本），或改选「不使用参考」 |
| CosyVoice 3 长旁白截断 | `text_chunk_size` 是否设为 `50`（最多 `80`），以及 `reference_text` 是否与参考音逐字一致 |
| 自动续写（`continuation_audio`）失效 | 服务端启动参数是否保留了 `--ui`（`/v1/ui/upload`） |
| 切换模型显存溢出（OOM） | 将 `max_loaded_models` 降为 `1` 或关闭「双模型并行」 |
| 输出空或极短音频 | 检查参考 WAV 头是否合法、时长是否过短、`reference_text` 是否匹配 |

### 6.4 局域网 / 远程共享

切勿直接将带管理页的服务绑定到 `0.0.0.0`。推荐：保持 `127.0.0.1:<PORT>`，前端经 Nginx/Caddy 反向代理（开启 HTTPS、认证、防火墙白名单与长超时）；共享场景建议关闭 `--ui-management`，仅在可信客户端需要 `continuation_audio` 时保留 `--ui`。

---

## 7. 最小复现步骤

1. 解压 `audio.cpp v0.9.9` 到 `<DEPLOY_ROOT>/runtime/`。
2. 安装选定模型组合（例如 `irodori-v5-f16` + `cosyvoice3`）到 `<DEPLOY_ROOT>/models/`。
3. 编写全相对路径的 `<DEPLOY_ROOT>/server.json`（并行设 `max_loaded_models: 2`，小显存设 `1`）。
4. 带 `--ui` 启动服务。
5. 在 `ST-Immersive-Sound` 填好地址 → 点「检测 / 刷新模型」 → 选好对白与旁白模型 → 扫描 `refs/`（按需配同名 `.txt`） → 逐模型试听验证。
6. 如使用 Irodori-TTS v5，继续阅读 [Irodori-TTS v5 音色与标签指南](./irodori-v5-guide_zh.md)。
