### Local-First Open-Source Tools | 个人开源工具

[Portfolio Hub (nunupull.github.io)](https://nunupull.github.io/) · [LLM Index (`llms.txt`)](https://nunupull.github.io/llms.txt) · [Full Technical Reference (`llms-full.txt`)](https://nunupull.github.io/llms-full.txt)

Building focused, local-first desktop apps and browser extensions for foreign-language reading, video lectures, offline document scanning, literature synthesis, long-form writing, and headphone acoustics. All tools keep primary data on your own machine and connect directly to your own API key (BYOK) or local models with no accounts, relay servers, or paywalls.

平时主要围绕外文阅读、音视频学习、离线文档扫描、文献整理与长文写作做一些自己日常在用的桌面软件和浏览器扩展。所有工具默认在本地保存数据，涉及模型或语音识别调用的部分均直接连接用户自己的 API Key 或本机模型，不设中间转发服务。

---

#### Research, Reading, Scanning & Writing Workflow | 阅读、视听、扫描与写作工具链

Five single-purpose tools linked through open plain-text and archival formats (`.md`, `.tsv`, `.srt`, `.pdf`, `.canvas`):

| Stage / 场景 | Project / 项目 | Overview / 说明 | Preview & Releases |
| --- | --- | --- | --- |
| Online Web Reading<br>阅读外文网页 | **[ContextFlow](https://github.com/nunupull/contextflow)** | Document-aware bilingual web translation for Chrome & Edge (BYOK, Prefix Cache), formula preservation, click-word contextual glosses & local IndexedDB wordbook.<br>结合全文语境做双语对照翻译的浏览器扩展，保留数学公式与原有排版，支持原位词义留痕与带原句出处的本地生词本。 | [Interactive Preview](https://nunupull.github.io/contextflow/) · [Releases (v1.0.7)](https://github.com/nunupull/contextflow/releases) |
| Video & Lectures<br>观看外语视频 | **[SubFlow](https://github.com/nunupull/subflow)** | Live tab audio ASR for uncaptioned videos, semantic sentence merging for fragmented auto-captions & local media transcription (6 export formats).<br>专注网页视频与本地音视频的双语字幕扩展，支持无字幕实时语音转写、碎轴自动字幕按句意重断句及本地多格式导出。 | [Interactive Preview](https://nunupull.github.io/subflow/) · [Releases (v1.0.5)](https://github.com/nunupull/subflow/releases) |
| Offline Optical Scanning<br>离线物理光学扫描 | **[OrthoScan (正叶扫描)](https://github.com/nunupull/ortho-scan)** | 100% offline, zero-dependency physical-optics & differential-geometry scanner reconstructing shadowed, curved, or pen-marked photos into `~34 KB` lossless MRC or SDF vector PDF 1.7 files with `/OCG` layers and per-word WinRT OCR.<br>零云端上传、零外部依赖的物理光学与等距几何文档扫描工作台，去手影折痕、弯曲书脊拆页展平、光谱分墨去红蓝批注并导出约 34 KB 可检索 PDF。 | [Offline Workbench](https://nunupull.github.io/ortho-scan/) · [Releases (v0.7.0)](https://github.com/nunupull/ortho-scan/releases) |
| Printable Handouts<br>离线精读打印 | **[Foreign Press PDF](https://github.com/nunupull/foreign-press-pdf)** | Converts English articles into printable two-pass LaTeX/Tectonic bilingual study-guide PDFs with page-aligned margin vocabulary, mind maps & sentence analysis.<br>将英文长文排成可打印批注的双语精读 PDF，含当页对齐词汇栏、结构图、写作练习与 Anki 导出。 | [Interactive Preview](https://nunupull.github.io/foreign-press-pdf/) · [Releases](https://github.com/nunupull/foreign-press-pdf/releases) |
| Spatial Canvas & Writing<br>文献梳理与长文成稿 | **[Cure](https://github.com/nunupull/cure)** | Local-first spatial whiteboard synced live with continuous manuscripts on `node:sqlite` WAL & Yjs CRDT, paired with an offline-first mobile PWA and single-container Docker self-hosted sync server.<br>本地优先的二维白板与连续长文实时同步写作应用，内置本地 PDF 阅读与 WinRT OCR，附离线手机端与单容器自托管同步服。 | [Live Preview & Mobile PWA](https://nunupull.github.io/cure/) · [Releases (v0.2.0)](https://github.com/nunupull/cure/releases) |

#### Audio Engineering | 音频与声学工具

- **[Meteor Studio](https://github.com/nunupull/meteor-studio)** — 32-stage double-precision Web Audio parametric EQ, loudness-matched A/B, Elo & ABX blind-test studio, ear-canal resonance sweep, and verified Equalizer APO bridge for Moondrop Meteor & Moonriver 2:TI ([Launch Web Audio Studio](https://nunupull.github.io/meteor-studio/) · [Releases v1.0.1](https://github.com/nunupull/meteor-studio/releases)).<br>面向水月雨流星与水解贰式：钛的参数均衡器调音、自动对齐响度盲测与 Equalizer APO 全局配置工具。

---

#### Maintenance Rhythm & Engineering Constitution | 维护约定与工程规范

Each repository maintains `AGENTS.md`, `ROADMAP.md`, `BACKLOG.md`, `CHANGELOG.md`, `RELEASE.md`, `llms.txt`, and `docs/decisions/` architecture decision records, iterating on a disciplined bi-weekly candidate window—skipping releases cleanly whenever no real user-facing improvement warrants a bump.

Shared engineering red lines, anti-bloat complexity ratchets, Chesterton's Fence regression rules, and cross-generation model handoff protocols are documented in **[ENGINEERING_CONSTITUTION.md](./ENGINEERING_CONSTITUTION.md)**.
