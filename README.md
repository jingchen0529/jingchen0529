<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img src="./assets/header-light.svg" width="100%" alt="Jingchen — Make ideas work. AI workflows, full-stack tools.">
</picture>

# 景琛 · Jingchen

把想法做成能用的工具。关注 **AI 视频工作流、全栈应用与自动化**。

从视频里的一个镜头，到桌面上的一套数据工具，我喜欢把模型、接口和界面连起来，做出完整的工作流程。这里放着我的公开项目，以及值得继续探索的开源工具。

[精选作品](#精选作品) · [技术与实践](#技术与实践) · [开源探索](#开源探索) · [全部仓库](https://github.com/jingchen0529?tab=repositories)

## 精选作品

### [Fast Video Whisper](https://github.com/jingchen0529/fast-video-whipser)

**从参考视频到结构化分镜，再到内容创作。**

面向短视频与电商内容的 AI 视频工作平台，把分析、创作和素材管理放进同一条工作流。

- **理解视频**：镜头切分、语音转写、结构化分镜与内容分析。
- **组织创作**：参考视频复刻、根据 brief 生成脚本、接入视频生成模型。
- **沉淀素材**：动作片段提取、素材预览、资产检索与审核。

`Python` `FastAPI` `Nuxt 4` `Vue 3` `faster-whisper` `FFmpeg`

[查看代码与文档 →](https://github.com/jingchen0529/fast-video-whipser#readme)

### [ticket-lens](https://github.com/jingchen0529/showVisit) <sub> / showVisit</sub>

**把分散的演出信息，整理成可查询、可导出的本地数据。**

跨平台桌面工具，围绕大麦、猫眼、秀动的演出数据，串起采集、整理、查询和导出。

- **多源整理**：统一演出、艺人、场馆、场次与票价等字段。
- **本地使用**：Tauri 桌面界面，数据保存在本地 SQLite。
- **交付结果**：按条件筛选，导出 CSV / Excel，用于后续分析与整理。

`Python` `FastAPI` `Vue 3` `Tauri 2` `Playwright` `SQLite`

[查看代码与文档 →](https://github.com/jingchen0529/showVisit#readme)

## 技术与实践

| 方向 | 工具与关注点 |
| :--- | :--- |
| **AI 与媒体** | Whisper · FFmpeg · PySceneDetect；视频理解、生成工作流、动作资产 |
| **界面与桌面** | Vue · Nuxt · TypeScript · Tauri；把复杂流程做成可操作的界面 |
| **服务与数据** | Python · FastAPI · MySQL · SQLite；API、任务编排与数据管理 |
| **自动化与交付** | Playwright · Docker · GitHub Actions；流程自动化与跨平台打包 |

## 开源探索

除了自己的项目，也会通过 Fork 阅读和探索开源实现。下面这些项目来自各自的上游作者：

| 项目 | 探索方向 | 上游 |
| :--- | :--- | :--- |
| [DEEIX-Chat](https://github.com/jingchen0529/DEEIX-Chat) | AI 工作空间、模型路由与多模态交互 | [DEEIX-AI](https://github.com/DEEIX-AI/DEEIX-Chat) |
| [SnowAPI](https://github.com/jingchen0529/SnowAPI) | 模型网关、用量分析与健康监测 | [Ooxygen7](https://github.com/Ooxygen7/SnowAPI) |
| [Netcatty](https://github.com/jingchen0529/Netcatty) | SSH 工作空间、SFTP 与终端体验 | [binaricat](https://github.com/binaricat/Netcatty) |

---

对某个项目有想法或遇到问题，欢迎到对应仓库的 **Issues** 交流。

[浏览全部仓库 →](https://github.com/jingchen0529?tab=repositories)　[查看开源收藏 →](https://github.com/jingchen0529?tab=stars)
