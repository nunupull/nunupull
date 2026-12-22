### 个人开源项目

平时主要围绕外文阅读、音视频学习、文献整理与长文写作做一些自己日常在用的桌面软件和浏览器扩展。所有工具默认在本地保存数据，涉及模型或语音识别调用的部分均直接连接用户自己的 API Key 或本机模型，不设中间转发服务。

#### 阅读、视听与写作工具

| 场景 | 项目 | 说明 | 预构建下载 |
| --- | --- | --- | --- |
| 阅读外文网页 | [ContextFlow](https://github.com/nunupull/contextflow) | 结合全文语境做双语对照翻译的 Chrome / Edge 扩展，保留数学公式与原有排版；支持单击查词、原词旁词义留痕与带原句出处的本地生词本。 | [Releases (v1.0.3)](https://github.com/nunupull/contextflow/releases) |
| 观看外语视频 | [SubFlow](https://github.com/nunupull/subflow) | 专注于网页视频与本地音视频的双语字幕扩展，支持无字幕实时语音转写、碎轴字幕按句意重断句及浏览器本地音视频多格式字幕导出。 | [Releases (v1.0.3)](https://github.com/nunupull/subflow/releases) |
| 离线精读与打印复习 | [foreign-press-pdf](https://github.com/nunupull/foreign-press-pdf) | 将网页中的英文长文转换为双语对照精读 PDF，附核心词汇解析、文章结构图与写作练习，适合平板批注或纸质精读。 | [Releases](https://github.com/nunupull/foreign-press-pdf/releases) |
| 文献梳理与长文写作 | [Cure](https://github.com/nunupull/cure) | 本地优先的白板与长文同步写作桌面应用，内置本地 PDF 阅读摘录与网页剪藏，二维卡片排布与一维连续文稿基于同一份 SQLite 数据实时同步。 | [Releases (v0.1.1)](https://github.com/nunupull/cure/releases) |

#### 音频与硬件工具

- **[Meteor Studio](https://github.com/nunupull/meteor-studio)**：面向水月雨流星（Moondrop Meteor）与水解贰式：钛的参数均衡器调音、自动对齐响度的 A/B 听感盲测与 Equalizer APO 配置桌面工具（[Releases v1.0.1](https://github.com/nunupull/meteor-studio/releases)）。

#### 维护与发布约定

各仓库均包含 `AGENTS.md`、`ROADMAP.md`、`BACKLOG.md`、`CHANGELOG.md`、`RELEASE.md` 与 `docs/decisions/` 架构决策记录，按两周一个发布窗口分优先级维护：日常高频迭代 `ContextFlow` 与 `SubFlow`，重点保障 `Cure` 的本地与跨设备数据一致性，其余工具按实际使用需求做稳定性维护；当期没有值得用户升级的改动时直接跳过发布窗口。

所有项目的通用开发红线、历史踩坑反倒退守则与新一代大模型接手升级协议，统一整理在 **[ENGINEERING_CONSTITUTION.md](./ENGINEERING_CONSTITUTION.md)**。
