# Irodori-TTS v5 Voice, Tagging & Reference Audio Guide

> **Language**: **English (Primary / Agent Reference)** | [中文版](./irodori-v5-guide_zh.md)
>
> Related guide: [audio.cpp Deployment & ST-Immersive-Sound Setup](./audiocpp-deployment-and-setup.md) ([中文版](./audiocpp-deployment-and-setup_zh.md))
>
> **Source Attribution**: All Irodori-TTS v5 tagging, CFG tuning, two-stage emotional anchor, and ear-audit guidelines in this document are adapted from [`pathetic777/irodori-character-asmr-sop`](https://github.com/pathetic777/irodori-character-asmr-sop).

This is a self-contained, script-agnostic guide for using **Irodori-TTS v5 Small (`irodori_tts_v5`, F16 GGUF)** inside **SillyTavern `st-immersive-sound`** via `audio.cpp v0.9.9`. It covers plugin settings, strict dual-tag syntax, single-`voice_ref` emotional anchor curation, real-world ear-audit lessons, and ready-to-paste character-matching rules.

---

## 1. Plugin Setup & Recommended Inference Parameters

### 1.1 Dual-Layer Architecture (`ja` Speech + Clean Subtitles)

Irodori-TTS v5 is a **Japanese-only** model (`language: "ja"` is enforced by the plugin). In `ST-Immersive-Sound`:
- **`text_ja=/.../`** is the actual synthesis script (may contain lowercase English `[...]` tags and the 7 official closed `<...>` tags).
- **`text_zh=/.../`** and/or **`text_en=/.../`** are kept strictly clean for the lyrics player subtitles (zero v5 tags).
- **Narration**, **narration-embedded onomatopoeia**, and **mechanical/object sounds** are never sent to `<VOICE>` or translated.

### 1.2 Required / Recommended Plugin Controls

1. Enable **Multilingual Dialogue & Subtitles** (for `ja` speech + `zh`/`en` display subtitles).
2. Enable **Long Dialogue Auto-Split** (recommended threshold ~`70` chars) so emotional shifts across long paragraphs become separate synthesis turns (`Sxx.1`, `Sxx.2`).
3. In **TTS → `audio.cpp` → Irodori-TTS v5**, pick any compatible base LLM preset and click **Generate / Sync Irodori v5 Dedicated Preset** (creates `[BasePreset]-Irodoriv5专用` without mutating the source preset), then switch to it.
4. Enable **Prefer line `context_texts` as `style_instruct`**.

### 1.3 Verified Expressive CFG & Decoding Baseline

Default `speaker_guidance_scale = 5.0` locks onto the calm prosody of dry reference clips and flattens acting. Use the following sweet-spot baseline for expressive character dialogue / ASMR:

| Parameter | Upstream Default | Recommended Baseline | Purpose |
| --- | --- | --- | --- |
| `t_schedule_mode` | `linear` | **`sway`** | Smoother phrasing and breath transitions |
| `sway_coeff` | `-1.0` | **`-1.0`** | Sway schedule curve coefficient |
| `text_guidance_scale` | `3.0` | **`3.0`** | Kana/text fidelity |
| `speaker_guidance_scale` | `5.0` | **`3.6`** (`3.6–3.9`) | Frees tags/style to act while preserving identity |
| `style_guidance_scale` | `5.0` | **`5.3`** (`5.0–5.3`) | Responsiveness to Japanese `style_instruct` |
| `tag_guidance_scale` | `5.0` | **`5.5`** (`5.0–5.5`) | Responsiveness to `[...]` and `<...>` tags |
| `text_chunk_mode` | `endline` | **`tag_aware`** | Avoids splitting inside scoped tags |
| `trim_tail` | `true` | **`true`** | Cleans trailing silence |
| `duration_scale` | `1.0` | **`1.0`** (`0.9–1.1`) | Controlled by plugin `speed` (`duration_scale = 1 / speed`) |

### 1.4 Critical API Constraints

- **`voice_ref` and `instruct` (voice caption) are mutually exclusive**: When cloning from a reference WAV, never send `instruct` — put all emotion, pace, and manner direction into `style_instruct`.
- **`continuation_audio` (Auto-Continuation)**:
  - Uploads the immediately preceding WAV via audio.cpp's `POST /v1/ui/upload` (**requires server `--ui`**).
  - The extension automatically chains only when character, resolved voice anchor, and `special_effects` all match — switching across anchors (e.g. `passion` → `t4_climax` → `t5a_after`) cleanly breaks continuation to prevent mood bleed.

---

## 2. v5 Dual-Tag Syntax & Strict Validation Rules

The plugin includes a runtime sanitizer (`sanitizeIrodoriV5TtsInput()`) that strips forbidden symbols, non-whitelisted tags, unmatched tags, and nested scoped tags before calling `audio.cpp`. Still, your LLM preset should emit clean syntax directly.

### 2.1 Six Hard Prohibitions

1. **Zero emojis** (e.g. `😊`, `🌬️`, `👅`, `🥵`) and **zero heart/music symbols** (`♡`, `♥`, `❤`, `♪`).
2. **Zero non-English bracket tags** (`[笑い]`, `[ため息]`, `[娇喘]` are ignored/corrupted in v5).
3. **Zero script/stage directions** (`(laughs)`, `*sigh*`, `（笑）`).
4. **Zero invented or unclosed `<...>` tags** (`<angry>`, `<happy>`, `<moan>` are invalid).
5. **Zero nested `<...>` scoped tags and zero nested `[...]` brackets**:
   - Invalid: `<whisper><slow>...</slow></whisper>`, `<soft><emphasis>...</emphasis></soft>`.
   - If you need two effects (e.g., quiet + slow), put slow pacing into `style_instruct` or split into two adjacent spans.
6. **Zero unpunctuated vowel drones (`あああああ`) and zero meme groans (`おほ` / `ほぉ` / `んほ`)**: Break aroused speech into short fragments using `っ`, small kana (`ぁ`/`ぃ`/`ぅ`), `、`, and `……`.

### 2.2 Delivery Tags (Lowercase English `[...]`)

Place one at the start of the line to set baseline delivery; **add a second after `、`, `……`, `。`, or `！` whenever emotion shifts mid-line**.

Common verified delivery tags:
- `[calm, measured narration]`
- `[warm, gentle]`
- `[teasing, intimate]`
- `[shy, breathy]`
- `[flustered, hesitant]`
- `[breathless, flustered]`
- `[breathless, trembling]`
- `[breathless, trembling, overwhelmed]`
- `[breathless, exhausted, trembling]`
- `[muffled, shy]`

### 2.3 High-Reliability Event Tags (Lowercase English `[...]`)

Place at the start, end, or after punctuation pauses (never mid-word), paired with short Japanese kana:

| Category | Verified Tag Wordings |
| --- | --- |
| **Gasps & Breaths** | `soft inhale`, `sharp inhale`, `shaky inhale`, `sharp gasp`, `breathy gasp`, `panting gasp`, `breathy sigh`, `long breathy sigh`, `shaky breathy exhale`, `soft trailing exhale` |
| **Panting** | `panting`, `panting breath`, `panting and gasping`, `rapid panting`, `rapid breathy panting`, `shaky panting breaths` |
| **Giggles, Moans & Cries** | `soft breathy giggle`, `breathy moan`, `soft breathy moan`, `drawn-out breathy moan`, `drawn-out wavering moan`, `high-pitched breathy moan`, `high-pitched strained cry`, `breathy whimper`, `strained whimper` |
| **Wet Oral, Kisses & Gulp** | `kissing sound`, `wet kissing sound`, `wet lip-smacking sound`, `wet mouth sound`, `wet mouth sounds`, `wet mouth and tongue sounds`, `wet sucking sound`, `wet sucking and slurping sounds`, `audible gulp` |

> There is **no standalone `[licking]` tag**. Use `[wet mouth and tongue sounds]` or `[wet sucking and slurping sounds]` paired with kana (e.g., `れろ……ちゅぷ……`).

### 2.4 The 7 Official Closed Scoped `<...>` Tags

Allowed tags: **`<soft>`**, **`<whisper>`**, **`<slow>`**, **`<fast>`**, **`<forceful>`**, **`<emphasis>`**, **`<stress>`**.

- **`<whisper>`** = true breathy ear-whisper (minimal vocal cord resonance).
- **`<soft>`** = quiet voiced delivery (not a whisper).

**Mandatory Ordering Rules**:
- **Whole-line `<whisper>` / `<soft>`**: leading Event **outside**, Delivery **inside**:
  - `✓ [soft breathy exhale]<whisper>[teasing, intimate]ねえ、こっちに来て。</whisper>`
  - `✗ [breathless, flustered]<whisper>……</whisper>`
- **Local `<forceful>` / `<slow>` / `<fast>` / `<emphasis>` / `<stress>`**: Delivery **before** the scoped tag:
  - `✓ [sharp gasp][breathless, trembling, overwhelmed]っ……やだ、<forceful>もう……ダメだってば……！</forceful>`
- **Never nest two scoped tags**:
  - `✗ <whisper><slow>……</slow></whisper>`

### 2.5 `style_instruct` (`context_texts`) Rules

Write **pure Japanese (15–40 chars)** describing ONLY current-line emotion, pace, breathiness, and proximity. **Never include age, gender, pitch, or permanent timbre words** (identity comes from `voice_ref`).

- `✗` `低い声で、試すように静かに。` (contains pitch word `低い声` — conflicts with `voice_ref`)
- `✓` `落ち着いた口調で、試すように静かに。`
- `✓` `甘い吐息を混ぜて、耳元でそっと囁くように。`

### 2.6 Continuity, *Kuchikomori* & SFX Anti-Shadowing

- **No instant snap-back after climax**: For 1–3 turns after a climax line (`t4_climax` / `<forceful>`), keep trembling aftershock delivery (`[shaky breathy exhale][breathless, exhausted, trembling]` or `<soft>[breathless, exhausted, trembling]...</soft>`) and route to `t5a_after` (fallback: `breath` / `whisper`).
- ***Kuchikomori* (mouth-full speech)**: Trigger **only** when the source text explicitly depicts an obstructed mouth. Pair `[wet sucking and slurping sounds][muffled, shy]` with consonant-slurred kana (`わたし→わはし`, `あなた→あんぁた`, `のど→のろ`, `おくまで→おくまれ`, `だめ→らめ`, `いっぱい→いっふぁい`, `[audible gulp]んくっ……`) while keeping `text_zh`/`text_en` cleanly readable.
- **SFX anti-shadowing**: When an Irodori `<VOICE>` line actively generates wet oral/kissing/sucking sounds or intense moans, omit overlapping looping oral/same-character moan SFX on that exact `<VOICE>` segment, and resume the looping SFX immediately on the narration segments before and after.

---

## 3. Reference Audio Curation & 2-Stage Emotional Anchor Methodology

`audio.cpp` accepts **one** `voice_ref` path per request (unlike Python multi-reference `ref_wavs=[...]`). To preserve character timbre while achieving expressive high-arousal acting, use **composite reference WAVs (`2 dry original clips + 1 matching emotional anchor`)**.

### 3.1 Target Audio Spec

- **Format**: 48 kHz, mono, 16-bit PCM WAV.
- **Trimming**: Gentle head/tail silence trim (e.g. 10 ms RMS threshold `-55 dBFS`, keep `0.15 s` natural head/tail).
- **Loudness**: Iterative normalization to **`-19.0 LUFS`**, true peak **`<= -1.5 dBTP`** (each segment normalized independently before splicing).
- **Composite Reference Layout**: `[Dry Clip 1] + 0.35 s silence + [Dry Clip 2] + 0.35 s silence + [Emotion Anchor (8–12 s)]`, total duration **`<= 28.0 s`**.

### 3.2 Stage 1 — Build a ~10-Clip BGM-Free Dry Pool

Select ~10 clean, lossless, BGM-free original voice lines covering diverse tones (`base`, `firm`, `tease`, `warm`, `shy`, `sigh`, `sleepy`, `laugh`, `serious`).

Objective screening gates:
- Duration: `3–26 s` (avoid `< 2.5 s`).
- No hard digital clipping (`|x| >= 0.9995` fraction `<= 0.0005`, consecutive flat-top pairs `<= 0.0001`).
- Welch PSD **chest-resonance ratio**: `lo_ratio = power(150–500 Hz) / power(20–12000 Hz) >= 0.28`.
- Welch PSD **high-frequency squeal ratio**: `squeal_ratio = power(6000–12000 Hz) / power(20–12000 Hz) <= 0.045`.
- Frame-RMS SNR proxy (`P90 - P10` over 20 ms frames): `>= 20 dB`.
- **Mature voice tip**: Do **not** include squeaky/tight `shy` clips in composite dry pairs for naturally calm or mid-low characters.

### 3.3 Stage 2 — Generate 6 Emotional Anchors & Splice Composite Refs

Generate 8–12 s first-stage anchors via audio.cpp WebUI or `/v1/audio/speech` (using a clean daily reference or an emotion-neighbor dry clip from the pool), screen multiple seeds, then splice `2 dry clips + 1 anchor` in FFmpeg / Python / any DAW:

| Tier / Anchor Suffix | Role | Recommended Dry Pair Neighbors | Key Anchor Notes |
| --- | --- | --- | --- |
| `<Name>-jp.wav` | Daily baseline (primary workhorse) | Single curated clip (15–28 s) | Normal speech, playful lines, most `内心OS` |
| `<Name>-亲密-whisper-jp.wav` | True close-ear whisper | `sigh / sleepy / warm / base` | `<whisper>` anchor; exempt from anchor `lo_ratio`, final composite must still pass `>= 0.28` |
| `<Name>-亲密-breath-jp.wav` | Warm close voiced breath | `sigh / sleepy / warm / base` | Soft voiced proximity (distinct from whisper) |
| `<Name>-亲密-passion-jp.wav` | Active rising arousal / panting | `tease / firm / base / serious` | Rising energy before climax |
| `<Name>-亲密-t4_climax-jp.wav` | Climax peak (1–2 lines only) | `tease / firm / base / serious` | See anti-clamp rules in §3.4 |
| `<Name>-亲密-t5a_after-jp.wav` | Post-climax trembling afterglow | `sigh / sleepy / warm / base` | 1–3 recovery turns after climax |
| `<Name>-亲密-muffled-jp.wav` | *Kuchikomori* mouth-full wet oral | `sleepy / warm / serious / base` | Wet oral event tags + slurred kana |

### 3.4 Field-Tested Lessons (Critical Pitfalls)

1. **Do NOT put `<forceful>` or `[high-pitched strained cry]` inside the `t4_climax` anchor template**:
   - In ear audits, putting `<forceful>` or `[high-pitched strained cry]` into the reference anchor collapsed chest resonance (`lo_ratio` dropped to `0.0001–0.05`) and caused harsh pinched/squealing speech — and real dialogue synthesis later adds `<forceful>` on top, double-stacking the scream.
   - Instead, build the `t4_climax` anchor with pure vowels + `[drawn-out wavering moan]` + `<slow>...</slow>` + `[shaky breathy exhale]`. Reserve `<forceful>` strictly for **runtime dialogue inference**.
2. **Match `t4_climax` `style_instruct` and CFG to voice register**:
   - `neutral` (default): `理性が融け落ちるほど激しい絶頂に達し、息を乱しながら大きく震える熱い吐息と嬌声を漏らす。`
   - `mid_low` (mature mid-low anti-clamp): `喉の力を抜いた温かみのある落ち着いた声のまま、喉を開いて深く熱く震える絶頂の吐息と嬌声を漏らす。` — raise `speaker_guidance_scale` to **`~4.0`** and lower `style/tag_guidance_scale` to **`~4.8`**.
   - `bright` (bright/soprano): `理性が融け落ちるほど激しい絶頂に達し、涙混じりの艶やかで熱い吐息と震える甘い嬌声を上げる。`
   - Enforce a non-zero chest-resonance floor on `t4_climax` anchors (`>= 0.12` for `mid_low`, `>= 0.08` default) and `>= 0.28` on every final composite WAV.
3. **Make `muffled` genuinely wet & obstructed**: Use `[wet mouth and tongue sounds]` / `[wet sucking and slurping sounds]` / `[audible gulp]` + consonant-slurred kana, not a generic "hand over mouth" whisper.
4. **Distinguish `clip_warn` from `hard_clip`**: Irodori raw outputs often brush `0 dBFS` (inter-sample peaks) without true flat-top clipping. Prefer seeds with `clip_warn = false`; if none exist after rerolling, accept only `hard_clip = false` candidates whose true peak stays `<= -1.5 dBTP` after `-19 LUFS` normalization.
5. **Respect the 28 s composite cap**: If an emotion-neighbor dry pair plus anchor + `0.70 s` silence exceeds `28 s`, pick a shorter pair from the same emotion group before falling back to your core pair.
6. **Male voices default policy**: Maintain only the standardized daily reference (`<MaleName>-jp.wav`). Do not synthesize intimate anchors for male characters unless explicitly desired.

### 3.5 Recommended Folder Structure for Scanning

```text
refs/
└── irodoriv5ref/
    └── <CharacterName>/
        ├── <CharacterName>-jp.wav
        ├── <CharacterName>-亲密-whisper-jp.wav
        ├── <CharacterName>-亲密-breath-jp.wav
        ├── <CharacterName>-亲密-passion-jp.wav
        ├── <CharacterName>-亲密-t4_climax-jp.wav
        ├── <CharacterName>-亲密-t5a_after-jp.wav
        └── <CharacterName>-亲密-muffled-jp.wav
```

Add `refs/irodoriv5ref` in `ST-Immersive-Sound` with subdirectory scan depth **`1`**. All 7 files carry `-jp`, so the extension auto-tags them as `ja`.

---

## 4. 7-Tier Character-to-Voice Matching Rule Template

Paste and adapt this template inside **TTS → `audio.cpp` → Character & Voice Matching Rules**:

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

## 5. Final Ear Audit Checklist

Objective gates never replace listening. Before adopting any new reference WAV or preset change, listen directly to:
1. **Identity & Chest Warmth**: Does the timbre stay faithful without pinched/thin throat clamping?
2. **Zero Tag Leakage**: Are any English tags (`whisper`, `breathy`, etc.) read aloud?
3. **Peak & Recovery**: Does `t4_climax` avoid cartoon-like squealing, and do the next 1–3 turns smoothly decay via `t5a_after`?
4. **Oral Realism**: Does `muffled` sound genuinely obstructed and wet without synthetic background noise?
5. **Subtitle Cleanliness**: Are `text_zh` / `text_en` captions free of `[...]` and `<...>` tags?

---

## Acknowledgements / Source Attribution

The Irodori-TTS v5 dual-tag syntax, delivery/event tag vocabulary, expressive CFG sweet-spot baseline, two-stage emotional anchor methodology, Welch-PSD chest/squeal spectral gating, *kuchikomori* phonetic slurring technique, and ear-audit checklist documented in this guide are adapted from:

- **[pathetic777/irodori-character-asmr-sop](https://github.com/pathetic777/irodori-character-asmr-sop)** (`IRODORI_V5_SKILL.md` & `SKILL.md`)

All credits for the original Irodori-TTS v5 character ASMR SOP and empirical tagging/tuning methodology go to the upstream repository author.
