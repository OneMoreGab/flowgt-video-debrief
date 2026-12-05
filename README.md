<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img alt="Video Debrief: turn a video link into one HTML report where every claim has a play button that jumps back to that moment." src="docs/readme/banner-light.svg" width="100%"></picture>

<p align="center">
  <img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-2563eb">
  <img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude%20Code-plugin-2563eb">
  <img alt="Works with Codex, Cursor and other agents" src="https://img.shields.io/badge/also-Codex%20·%20Cursor%20·%20any%20agent-2563eb">
  <img alt="Whisper runs locally" src="https://img.shields.io/badge/whisper-local-FAC42A">
</p>

## 1 · What it is

**Give it a YouTube or Bilibili link, an audio file or a subtitle file. It gives you back one HTML report you can read in five minutes, and every point in it has a ▶ button that plays the exact moment it came from.**

An ordinary AI summary asks you to trust it. This one lets you check it: the key points, chapters, segment notes and quotes all carry a timestamp copied from the transcript, and quotes are word for word. While the audio plays, live captions float over the page and the transcript follows along. Chinese videos give a Chinese report; anything else gives the original next to a Chinese translation.

<img alt="The report: title, platform, length and language chips, an index on the left, a bilingual overview, theme tags, four number cards and a player bar at the bottom" src="docs/readme/shot-main.png" width="100%">

<sub>Demo data from `--demo`; there is no real video behind it. **[Open the live demo report](https://gabrielpower1969.github.io/video-debrief/)** (click any ▶).</sub>

## 2 · Architecture

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/architecture-dark.svg"><img alt="Architecture: a video link, an audio file or an SRT goes through the v2d pipeline (media and asr, translate, summarize), then the skill (SKILL.md, data-contract.md, render_report.py) renders report.html next to the audio, SRTs and data.json." src="docs/readme/architecture-light.svg" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-dark.svg"><img alt="One video: download, transcribe, translate, summarise, render, check coverage." src="docs/readme/flow-light.svg" width="100%"></picture>

## 3 · Screenshots

| Key points, each with the original words and a ▶ | Segment by segment, next to the audio |
|---|---|
| <img alt="Key points: English headline, Chinese translation, the quote and a play button at 00:14" src="docs/readme/shot-viewpoints.png"> | <img alt="Segment notes: time range on the left, what was said and the quote on the right" src="docs/readme/shot-segments.png"> |

<p align="center"><img alt="The report on a phone" src="docs/readme/shot-mobile.png" width="300"></p>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stats-dark.svg"><img alt="6 report sections, 2 standard-library scripts in the skill, 5 Whisper model sizes, 0.09 seconds to render the demo. Lines of code: template 685, cli 294, srt and summarize 201, media 186, skill scripts 168, SKILL.md 94." src="docs/readme/stats-light.svg" width="100%"></picture>

<details><summary><b>What is in one report</b></summary>

| # | Section | What it holds |
|---|---|---|
| 00 | Overview and verdict | A short summary, theme tags, length, chapters, key points, transcript size |
| 01 | Key points | 4–8 claims, each with its verbatim quote and a ▶ timestamp |
| 02 | Chapter timeline | The structure of the whole video; click to jump |
| 03 | Segment by segment | What was said in each part and the line that carries it |
| 04 | Quotes | 3–6 sentences worth keeping |
| 05 | Full transcript | Original and translation, highlighted and scrolled as the audio plays |

Sentences marked `==like this==` in the summary are highlighted in yellow; quotes and the transcript are never marked, because they must stay verbatim. A button in the corner switches night and day (it follows the system and remembers your choice).

</details>

## 4 · Install

**Claude Code (plugin marketplace):**

```bash
/plugin marketplace add GabrielPower1969/flowgt-video-debrief
/plugin install video-debrief@gabriel-tools
```

Then just say: *"Make this into a debrief report: https://www.bilibili.com/video/BV…"*

**Try it offline in ten seconds** (no virtualenv, no model, no API key):

```bash
git clone https://github.com/GabrielPower1969/flowgt-video-debrief.git
cd flowgt-video-debrief
python3 -m v2d.cli --demo        # writes output/demo/report.html
```

<img alt="Terminal: the demo writes output/demo/report.html and data.json; render_report.py re-renders the same data" src="docs/readme/terminal.svg" width="100%">

**The full pipeline, link to report:**

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt   # ./handle expects exactly .venv
./handle "https://www.youtube.com/watch?v=…"
```

| You need | Version | Why |
|---|---|---|
| Python | 3.10+ | The pipeline in `v2d/`. The two skill scripts need only the standard library |
| `yt-dlp`, `faster-whisper`, `imageio-ffmpeg`, `anthropic`, `pydantic` | see `requirements.txt` | Download, local transcription, a bundled ffmpeg, summaries, data checks |
| Anthropic credentials | | `ANTHROPIC_API_KEY`, or a Claude Code login. Summaries and translation cost tokens |
| Claude Code, Codex, Cursor or another agent | any recent | Only for the skill route; the agent follows `SKILL.md` |

<details><summary><b>Other ways to use it, and the options</b></summary>

**Claude.ai / Claude desktop:** download [`dist/video-debrief-skill.zip`](dist/video-debrief-skill.zip), then Settings → Capabilities → Skills → `+` → upload it (Pro, Max, Team or Enterprise, with code execution on). Drop in an `.srt` / `.vtt` and ask for a debrief. The cloud sandbox has no `yt-dlp` and cannot download videos, so this route takes subtitles only.

**Any other agent (Codex, Cursor, Windsurf, a local model):** clone the repo and tell the agent to read `skills/video-debrief/SKILL.md` and follow its workflow and hard rules. [`AGENTS.md`](AGENTS.md) has the short version. Without cloning, point it at `https://raw.githubusercontent.com/GabrielPower1969/flowgt-video-debrief/main/skills/video-debrief/SKILL.md`.

**Just the renderer:**

```bash
python3 skills/video-debrief/scripts/srt_to_transcript.py a.srt --zh a.zh.srt > t.json
python3 skills/video-debrief/scripts/render_report.py data.json report.html
```

**Pipeline options:**

```bash
./handle "https://…" --asr-model medium               # tiny / base / small (default) / medium / large-v3
./handle "https://…" --force-asr                      # ignore poor platform captions, transcribe with Whisper
./handle "https://…" --cookies-from-browser chrome    # videos that need a login
./handle --demo                                       # offline sample report
```

**Output, one folder per video** (named with a short title):

```
output/<short title>/
├── report.html        the report; plays the audio next to it
├── audio.mp3
├── transcript.srt     original captions or transcript
├── transcript.zh.srt  Chinese, only when the source is not Chinese
└── data.json          the report's data
```

`report.html` has no outside dependencies. Sent alone it still opens; the player hides and timestamps become plain text.

</details>

## 5 · The architecture in plain words

Think of it as **a court stenographer and a clerk.** The stenographer writes down every word with the time it was said. The clerk writes the summary, but is only allowed to cite the record: every point must name the minute and second, and every quote must be copied, not remembered.

| Part | In plain words | Where in the code |
|---|---|---|
| The fetcher | Gets the audio and any captions the platform already has | [`v2d/media.py`](v2d/media.py) |
| The stenographer | When there are no captions, writes the transcript on your own computer with Whisper | [`v2d/asr.py`](v2d/asr.py), [`v2d/srt.py`](v2d/srt.py) |
| The translator | Adds a Chinese line under every original line, keeping the lines in step | [`v2d/translate.py`](v2d/translate.py) |
| The clerk | Reads the transcript in pieces of about 9,000 characters, then writes the overview, points, chapters and quotes | [`v2d/summarize.py`](v2d/summarize.py) |
| The rulebook | The workflow and hard rules for any AI agent: copy timestamps, never invent them; quote word for word | [`skills/video-debrief/SKILL.md`](skills/video-debrief/SKILL.md) |
| The form | Every field the report expects | [`references/data-contract.md`](skills/video-debrief/references/data-contract.md) |
| The printer | Pours the data into a fixed, self-contained page with the player and captions built in | [`scripts/render_report.py`](skills/video-debrief/scripts/render_report.py), [`assets/report_template.html`](skills/video-debrief/assets/report_template.html) |

**Follow one video:** you run `./handle` with a Bilibili link. The **fetcher** downloads only the audio. There are no captions, so the **stenographer** writes an SRT locally. The talk is in English, so the **translator** adds a Chinese SRT line by line. The **clerk** reads each piece with every line prefixed like `[123s|02:03]`, so timestamps can only be copied from those marks, and then joins the pieces into one summary. The **printer** fills the **form** and writes `report.html` next to `audio.mp3`. Finally the pipeline checks that the transcript reaches the end of the video and warns if it stops more than 10% early.

**Why it is built this way:**
- **Checkable beats clever.** A summary you can verify in one click is worth more than a smoother one you cannot.
- **Pieces, then a whole.** Feeding a long transcript in one go loses the middle; chunk notes joined at the end do not.
- **The skill stands alone.** `skills/video-debrief/` needs nothing from `v2d/`, so Claude Code, Codex, Cursor or a person can use it. `v2d/report.py` calls the same `render()`, so both routes give identical HTML.
- **Media stays local.** Transcription runs on your machine; only text goes to the model.

<details><summary><b>Known limits</b></summary>

- Downloads depend on `yt-dlp` and the platforms' anti-bot rules; some Bilibili videos need `--cookies-from-browser`.
- Whisper `small` on a CPU takes about 0.5–1× the video's length.
- Summaries and translation use the Claude API and cost tokens; long videos are split into ~9,000-character pieces.
- The report contains a verbatim transcript of the video. Fine for yourself; make sure you have the right before you publish one.

The visual language comes from the `interview-analysis` skill in [InterviewAnalysis](https://github.com/GabrielPower1969/flowgt-interview-analysis) (MIT), reworked for video content. After changing the skill, run `./scripts/pack-skill.sh` to rebuild the zip.

</details>

---

<details><summary><b>中文速览</b></summary>

**一句话：** 把一个视频链接（YouTube / B 站）、音频或字幕文件，变成一份可播放、可交互的 HTML 复盘报告；每个论断都带 `▶` 时间戳，点了就跳回原片那一刻。原文中文出中文报告，非中文出「原文 + 中文」双语报告。

**怎么装：** Claude Code 里 `/plugin marketplace add GabrielPower1969/flowgt-video-debrief`，再 `/plugin install video-debrief@gabriel-tools`，然后直接说「把这个链接做成复盘报告」。想先看样子：`python3 -m v2d.cli --demo`，不用装任何包。完整流水线：建 `.venv` 装 `requirements.txt`，再 `./handle "<链接>"`，需要 `ANTHROPIC_API_KEY` 或 Claude Code 登录态。

**架构一句话：** 像速记员加书记员：`v2d/` 负责下载、本地 Whisper 转写、逐行翻译、分片摘要；`SKILL.md` 定规矩（时间戳只能抄不能编，引文一字不改）；`render_report.py` 把 `data.json` 填进固定模板，产出单文件报告。

</details>

<sub>MIT · © 2026 Gabriel Chen · Christchurch, New Zealand</sub>
