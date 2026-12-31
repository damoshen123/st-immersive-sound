# Irodori-TTS v5 音色、标签与参考音频指南

> **语言**：[English (Primary / Agent Reference)](./irodori-v5-guide.md) | **中文版**
>
> 配套指南：[audio.cpp 本地部署与接入指南（英文）](./audiocpp-deployment-and-setup.md) | [中文版](./audiocpp-deployment-and-setup_zh.md)
>
> **参考来源**：本文档中所有关于 Irodori-TTS v5 的演技标签语法、CFG 甜点参数、二阶情绪锚点与耳听核查流程均改编整理自 [`pathetic777/irodori-character-asmr-sop`](https://github.com/pathetic777/irodori-character-asmr-sop)。

这是一份**不依赖任何私有脚本**的通用指南，说明如何在 **SillyTavern `st-immersive-sound`** 中通过 `audio.cpp v0.9.9` 用好 **Irodori-TTS v5 Small（`irodori_tts_v5`，F16 GGUF）**，涵盖插件配置、双标签语法、单 `voice_ref` 二阶情绪锚点制作思路、实听避坑经验与 7 档角色匹配模板。

---

## 1. 插件设置与推荐推理参数

### 1.1 双层架构（纯日文配音 + 洁净字幕）

Irodori-TTS v5 是**纯日文模型**（插件强制传 `language: "ja"`）：
- **`text_ja=/.../`**：实际送往模型合成的日文脚本（允许小写英文 `[...]` 与 7 个官方闭口 `<...>` 标签）。
- **`text_zh=/.../`** / **`text_en=/.../`**：仅用于歌词播放器显示的洁净字幕（严禁包含任何 v5 标签）。
- **旁白**、**旁白内嵌拟声词**、**机械/物体声响**：一律不进 `<VOICE>`、不翻译。

### 1.2 必开 / 推荐插件开关

1. 开启 **多语种对白与字幕**（实现日配 + 中/英洁净字幕）。
2. 开启 **长对白自动分句**（默认阈值 `70` 字，让长段内不同情绪句子拆为 `Sxx.1` / `Sxx.2` 分别合成）。
3. 在 **TTS → `audio.cpp` → Irodori-TTS v5** 中选择任意基础 LLM 预设，点击 **生成 / 同步 Irodori v5 专用**（派生出 `[源预设]-Irodoriv5专用`，不改动原预设），再切换使用。
4. 开启 **优先使用台词 `context_texts` 作为 `style_instruct`**。

### 1.3 实测甜点 CFG 与调度参数

官方默认 `speaker_guidance_scale = 5.0` 会把参考音的平静语调锁死，压制演技变化。推荐基线：

| 参数 | 官方默认 | 推荐基线 | 作用 |
| --- | --- | --- | --- |
| `t_schedule_mode` | `linear` | **`sway`** | 语气与气息过渡更平滑 |
| `sway_coeff` | `-1.0` | **`-1.0`** | Sway 调度曲线系数 |
| `text_guidance_scale` | `3.0` | **`3.0`** | 假名与文本准确度 |
| `speaker_guidance_scale` | `5.0` | **`3.6`**（`3.6–3.9`） | 保留音色的同时放开情绪表现 |
| `style_guidance_scale` | `5.0` | **`5.3`**（`5.0–5.3`） | 增强对日文 `style_instruct` 的响应 |
| `tag_guidance_scale` | `5.0` | **`5.5`**（`5.0–5.5`） | 增强对 `[...]` 与 `<...>` 标签的响应 |
| `text_chunk_mode` | `endline` | **`tag_aware`** | 避免在作用域标签中间切分 |
| `trim_tail` | `true` | **`true`** | 裁切句尾多余静音 |
| `duration_scale` | `1.0` | **`1.0`**（`0.9–1.1`） | 受插件通用 `speed` 换算（`duration_scale = 1 / speed`） |

### 1.4 两个关键接口限制

- **`voice_ref` 与 `instruct`（音色描述）严格互斥**：使用参考音频克隆时绝不能同时传 `instruct`，所有语气/节奏/气息要求统一放进 `style_instruct`。
- **`continuation_audio` 连续对白自动续写**：
  - 通过 `POST /v1/ui/upload` 上传紧邻前句 WAV（**服务端必须开启 `--ui`**）；
  - 插件仅在同角色、同音色锚点、同特效下续写，跨锚点切换（如 `passion` → `t4_climax` → `t5a_after`）时自动断开，防止前句情绪串扰。

---

## 2. v5 双标签语法与硬性校验规则

插件前端内置 `sanitizeIrodoriV5TtsInput()` 运行时清洗器，发送前会自动剥离非法符号、非白名单标签、未闭合标签与嵌套作用域标签；但仍建议在 LLM 预设中直接输出合规脚本。

### 2.1 六条硬性禁令

1. **严禁 Emoji**（如 `😊`、`🌬️`、`👅`、`🥵`）及 **爱心/音符符号**（`♡`、`♥`、`❤`、`♪`）。
2. **严禁中日文方括号标签**（`[笑い]`、`[ため息]`、`[娇喘]` 在 v5 中全部无效）。
3. **严禁舞台括注**（`(laughs)`、`*sigh*`、`（笑）`）。
4. **严禁自造或未闭合 `<...>` 标签**（如 `<angry>`、`<happy>`、`<moan>`）。
5. **严禁任意两个 `<...>` 作用域标签互嵌，严禁嵌套 `[...]`**：
   - 错误：`<whisper><slow>...</slow></whisper>`、`<soft><emphasis>...</emphasis></soft>`。
   - 如需叠加“轻柔 + 慢速”，把慢速写进 `style_instruct` 或拆成前后两段。
6. **严禁无标点长音 `あああああ` 与直译怪音 `おほ`/`ほぉ`/`んほ`**：用促音 `っ`、小假名 `ぁ/ぃ/ぅ`、`、`、`……` 拆成短节奏。

### 2.2 Delivery 语气标签（小写英文 `[...]`）

句首放 1 个确立基调；**句中出现明显情绪转折时，在 `、`、`……`、`。`、`！` 后切换第 2 个 Delivery 标签**。

常用白名单：`[calm, measured narration]`、`[warm, gentle]`、`[teasing, intimate]`、`[shy, breathy]`、`[flustered, hesitant]`、`[breathless, flustered]`、`[breathless, trembling]`、`[breathless, trembling, overwhelmed]`、`[breathless, exhausted, trembling]`、`[muffled, shy]`。

### 2.3 已验证 Event 事件标签（小写英文 `[...]`）

放在句首、句尾或标点停顿后（绝不插在词语中间），搭配短促日文假名：

| 类别 | 可靠标签 |
| --- | --- |
| **吸气 / 惊喘 / 叹气** | `soft inhale`, `sharp inhale`, `shaky inhale`, `sharp gasp`, `breathy gasp`, `panting gasp`, `breathy sigh`, `long breathy sigh`, `shaky breathy exhale`, `soft trailing exhale` |
| **喘息** | `panting`, `panting breath`, `panting and gasping`, `rapid panting`, `rapid breathy panting`, `shaky panting breaths` |
| **轻笑 / 呻吟 / 哭喘** | `soft breathy giggle`, `breathy moan`, `soft breathy moan`, `drawn-out breathy moan`, `drawn-out wavering moan`, `high-pitched breathy moan`, `high-pitched strained cry`, `breathy whimper`, `strained whimper` |
| **亲吻 / 口腔湿润 / 吞咽** | `kissing sound`, `wet kissing sound`, `wet lip-smacking sound`, `wet mouth sound`, `wet mouth sounds`, `wet mouth and tongue sounds`, `wet sucking sound`, `wet sucking and slurping sounds`, `audible gulp` |

> 注意：训练词表中**没有独立的 `[licking]` 标签**，舔舐/口腔湿润请用 `[wet mouth and tongue sounds]` 或 `[wet sucking and slurping sounds]` 搭配假名。

### 2.4 精确 7 个官方闭合作用域标签

白名单：**`<soft>`**、**`<whisper>`**、**`<slow>`**、**`<fast>`**、**`<forceful>`**、**`<emphasis>`**、**`<stress>`**。

- **`<whisper>`**：真正的耳边气声耳语（无强声带共鸣）。
- **`<soft>`**：有声轻柔/低弱（非耳语）。

**严格嵌套顺序**：
- **整句 `<whisper>` / `<soft>`**：前置 Event 放标签**外**，Delivery 放标签**内**：
  - `✓ [soft breathy exhale]<whisper>[teasing, intimate]ねえ、こっちに来て。</whisper>`
  - `✗ [breathless, flustered]<whisper>……</whisper>`
- **局部 `<forceful>` / `<slow>` / `<fast>` / `<emphasis>` / `<stress>`**：Delivery 放作用域标签**前**：
  - `✓ [sharp gasp][breathless, trembling, overwhelmed]っ……やだ、<forceful>もう……ダメだってば……！</forceful>`
- **严禁作用域互嵌**：`✗ <whisper><slow>……</slow></whisper>`。

### 2.5 `style_instruct`（`context_texts`）写法

使用 **纯日文（15~40 字）**，**只**描述当前句的情绪、语气、语速、气息与距离感，**严禁**写年龄、性别、音高或固定声线词（音色由 `voice_ref` 决定）：
- `✗` `低い声で、試すように静かに。`（含音高词 `低い声`，会与参考音冲突）
- `✓` `落ち着いた口調で、試すように静かに。`
- `✓` `甘い吐息を混ぜて、耳元でそっと囁くように。`

### 2.6 情绪连贯、口ごもり与 SFX 防叠影

- **高潮后防瞬移**：高潮句（`t4_climax` / `<forceful>`）后的 **1~3 句**同角色对白必须保留 `[shaky breathy exhale][breathless, exhausted, trembling]` 或 `<soft>[breathless, exhausted, trembling]...</soft>` 余韵，切至 `t5a_after`（无则回退 `breath` / `whisper`）。
- **口ごもり（口含模糊发声）**：仅在原文明确描写嘴被塞住时触发。配 `[wet sucking and slurping sounds][muffled, shy]` 与适度子音模糊改写（`わたし→わはし`、`あなた→あんぁた`、`のど→のろ`、`おくまで→おくまれ`、`だめ→らめ`、`いっぱい→いっふぁい`、`[audible gulp]んくっ……`），中/英字幕保持正常可读。
- **SFX 防叠影与接续**：当某段 Irodori `<VOICE>` 正在发出湿润口腔/亲吻/吮吸声或激烈娇喘时，避让该段重叠的循环口交/同角色呻吟 SFX，并在该对白前后的连续旁白段立即接续对应循环 SFX。

---

## 3. 参考音频制作与二阶情绪锚点方法论

`audio.cpp` 单次请求仅支持**一条** `voice_ref` 路径。为同时保住角色本色与高张力表现，推荐采用 **「2 条干声原声 + 1 条情绪锚点」复合参考 WAV**。

### 3.1 目标音频规格

- **格式**：48 kHz、单声道、16-bit PCM WAV。
- **裁剪**：温和裁剪首尾静音（如 10 ms RMS 阈值 `-55 dBFS`，保留 `0.15 s` 自然头尾）。
- **响度**：每段独立归一至 **`-19.0 LUFS`**、True Peak **`<= -1.5 dBTP`**。
- **复合拼接**：`[干声 1] + 0.35 s 静音 + [干声 2] + 0.35 s 静音 + [情绪锚点 8–12 s]`，总长 **`<= 28.0 s`**。

### 3.2 阶段 1：筛选约 10 条无 BGM 多情绪干声池

覆盖不同情绪面向（`base`、`firm`、`tease`、`warm`、`shy`、`sigh`、`sleepy`、`laugh`、`serious`），客观门禁参考：
- 时长：`3–26 s`（避开 `< 2.5 s`）。
- 无硬削波（`|x| >= 0.9995` 占比 `<= 0.0005`，连续平顶对 `<= 0.0001`）。
- Welch PSD 胸腔共振比：`lo_ratio = 150–500 Hz / 20–12000 Hz >= 0.28`。
- Welch PSD 高频尖啸比：`squeal_ratio = 6000–12000 Hz / 20–12000 Hz <= 0.045`。
- 20 ms 帧 RMS SNR 代理（`P90 - P10`）：`>= 20 dB`。
- 成熟/中低音角色不要把尖细紧绷的 `shy` 干声放进复合参考对。

### 3.3 阶段 2：生成 6 类情绪锚点并合并

用 WebUI 或脚本多抽几个 seed 生成 8–12 s 锚点，筛选后按情绪近邻挑 2 条池内干声，用 FFmpeg / Python / 音频软件拼接：

| 档位 / 后缀 | 用途 | 推荐配对干声 | 要点 |
| --- | --- | --- | --- |
| `<角色名>-jp.wav` | 日常主力 | 单条优质干声（15–28 s） | 常规对话、大多数 `内心OS` |
| `<角色名>-亲密-whisper-jp.wav` | 纯耳边耳语 | `sigh / sleepy / warm / base` | `<whisper>` 锚点；锚点可豁免胸腔比，复合最终仍需 `>= 0.28` |
| `<角色名>-亲密-breath-jp.wav` | 温暖近距有声呼吸 | `sigh / sleepy / warm / base` | 与纯气声耳语区分 |
| `<角色名>-亲密-passion-jp.wav` | 持续激烈喘息 / 推进 | `tease / firm / base / serious` | 高潮前的热情阶段 |
| `<角色名>-亲密-t4_climax-jp.wav` | 高潮爆发峰值（仅 1~2 句） | `tease / firm / base / serious` | 遵循下方防夹嗓经验 |
| `<角色名>-亲密-t5a_after-jp.wav` | 高潮后颤抖余韵 | `sigh / sleepy / warm / base` | 高潮后 1~3 句防瞬移 |
| `<角色名>-亲密-muffled-jp.wav` | 口含湿润模糊发声 | `sleepy / warm / serious / base` | 湿润口腔事件标签 + 模糊假名 |

### 3.4 实听验收避坑经验（重要）

1. **`t4_climax` 参考锚点切忌使用 `<forceful>` 或 `[high-pitched strained cry]`**：
   - 实听发现，一旦把它们放进参考锚点，胸腔共振会塌陷（`lo_ratio` 跌至 `0.0001–0.05`）变成尖细夹嗓，且后续实际对白推理再叠 `<forceful>` 会二次失真。
   - 正确做法：锚点用纯元音 + `[drawn-out wavering moan]` + `<slow>...</slow>` + `[shaky breathy exhale]`，把 **`<forceful>` 留给实际对白推理**。
2. **按声线档位区分 `t4_climax` 风格与 CFG**：
   - `neutral`（通用）：`理性が融け落ちるほど激しい絶頂に達し、息を乱しながら大きく震える熱い吐息と嬌声を漏らす。`
   - `mid_low`（成熟中低音防夹嗓）：`喉の力を抜いた温かみのある落ち着いた声のまま、喉を開いて深く熱く震える絶頂の吐息と嬌声を漏らす。`，并将 `speaker_cfg` 抬高至 **`~4.0`**、`style/tag_cfg` 略降至 **`~4.8`**。
   - `bright`（明亮/清脆女声）：`理性が融け落ちるほど激しい絶頂に達し、涙混じりの艶やかで熱い吐息と震える甘い嬌声を上げる。`
   - 锚点阶段加非零胸腔底线（`mid_low >= 0.12`，通用 `>= 0.08`），最终复合参考仍必须 `>= 0.28`。
3. **`muffled` 要用真实湿润口腔标签**：用 `[wet mouth and tongue sounds]` / `[wet sucking and slurping sounds]` / `[audible gulp]` + 模糊假名，不要写成普通“害羞捂嘴”。
4. **区分 `clip_warn` 与硬削波**：原始输出贴近 `0 dBFS`（无平顶硬削波）属常见现象；优先选 `clip_warn=false`，无可用时仅选用无硬削波且 `-19 LUFS` 归一后 TP `<= -1.5 dBTP` 的候选。
5. **严守 28 s 上限**：首选情绪近邻干声对超长时先换同组更短组合，再回退核心干声对。
6. **男性角色默认策略**：通常只制作标准日常参考（`<男性角色>-jp.wav`），不生成亲密锚点。

### 3.5 推荐目录结构

```text
refs/
└── irodoriv5ref/
    └── <角色名>/
        ├── <角色名>-jp.wav
        ├── <角色名>-亲密-whisper-jp.wav
        ├── <角色名>-亲密-breath-jp.wav
        ├── <角色名>-亲密-passion-jp.wav
        ├── <角色名>-亲密-t4_climax-jp.wav
        ├── <角色名>-亲密-t5a_after-jp.wav
        └── <角色名>-亲密-muffled-jp.wav
```

在插件中扫描 `refs/irodoriv5ref` 时把子目录深度设为 **`1`** 即可一键导入，文件名带 `-jp` 会自动识别为 `ja`。

---

## 4. 可直接粘贴的 7 档角色匹配规则模板

贴入 **TTS → `audio.cpp` → 角色与音色匹配设定**：

```text
1. 同名优先：所有角色优先按角色名字匹配 <人声列表> 中的同名音色；若存在多语种同名音色或当前为单语种模型，优先选用与该句目标配音语种一致的同名音色。
2. 同角色多情绪锚点切换（7 档分级 + 基础主力 + 向下回退）：若某角色在 <人声列表> 中拥有基础音色（如「角色名-jp」）及带「whisper / breath / passion / t4_climax / t5a_after / muffled」标记的锚点变体，仅允许在该角色专属音色组内按音量与情绪烈度切换：
   - 默认主力（基础音色，如「角色名-jp」）：常规对话，以及亲密场景中正常音量的害羞抗议、撒娇、慌乱吐槽、急促阻止、带感叹号的对白、大多数内心OS（内心OS 已有混响特效，非极轻喃喃自语时默认用基础音色）；
   - 「whisper」类音色（严格限定）：仅限真正压低声线的贴耳耳语、悄悄话、偷声求饶（无强声带共鸣，常搭配 <whisper>），严禁把普通音量亲密对白或常规内心OS归入 whisper；
   - 「breath」类音色：有声轻柔、温暖贴近的呼吸感、近距离轻喘撒娇或低声诱惑（常搭配 <soft> 或 [shy, breathy]）；
   - 「passion」类音色：高潮前的持续激烈喘息、情动娇喘、主动催促与推进过程；
   - 「t4_climax」类音色：真正的高潮爆发、潮吹、失控喊叫峰值瞬间（仅高潮峰值 1~2 句，不用于普通喘息）；
   - 「t5a_after」类音色：高潮/潮吹后的颤抖脱力余韵、气喘未平的弱声低语（承接高潮后 1~3 句防瞬移）；
   - 「muffled」类音色：仅在明确捂嘴、口含含糊发声（口ごもり）时切换。
   向下回退规则：该角色缺少「t4_climax」时回退同角色「passion」；缺少「t5a_after」时回退同角色「breath」或「whisper」；缺少「breath」时按音量回退基础音色或「whisper」；缺少「muffled」时回退基础音色。严禁跨角色借用锚点，严禁为没有锚点的角色虚构音色名。
3. 兜底与一致性：未出现同名音色的男性角色统一使用指定的默认男性基础音色；其他未出现同名音色的女性角色从可用女性参考音色中任选其一。除第 2 条同角色专属锚点切换外，同一段对话中同一角色的选定音色必须始终保持一致，不得随意更换。
4. 男性角色演技克制：男性角色无亲密锚点且不得虚构亲密音色名，全程使用基础音色，以自然、低沉、克制的口吻为主（可用 [calm, measured narration]、[teasing, intimate] 或 <soft>），避免对其使用 <whisper>、激烈娇喘/高潮标签，纯口腔吮吸/水声独立拟声不配男声 VOICE，改交由 SFX 处理。
```

---

## 5. 上线前耳听核查清单

客观指标不能替代人耳，新参考音投入使用前建议抽听确认：
1. **音色还原与胸腔厚度**：是否自然像本人、无紧绷夹嗓？
2. **零标签朗读**：是否有英文标签被念出？
3. **高潮峰值与余韵**：`t4_climax` 是否避免尖细假声，后续 1~3 句是否自然过渡到 `t5a_after`？
4. **口含质感**：`muffled` 是否真实湿润、吐字含糊且无杂音？
5. **字幕洁净**：`text_zh` / `text_en` 是否完全不含 `[...]` 与 `<...>` 标签？

---

## 致谢与参考来源

本文档中的 Irodori-TTS v5 双标签语法、Delivery/Event 标签词表、ASMR 推荐 CFG 参数基线、二阶情绪锚点方法论、Welch PSD 胸腔/尖啸频谱门禁、口ごもり模糊发音技巧以及耳听核查清单均参考并改编自：

- **[pathetic777/irodori-character-asmr-sop](https://github.com/pathetic777/irodori-character-asmr-sop)**（`IRODORI_V5_SKILL.md` 与 `SKILL.md`）

衷心感谢原仓库作者整理的 Irodori-TTS v5 实践规范与调参经验。
