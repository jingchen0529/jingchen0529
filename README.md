<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img src="./assets/header-light.svg" width="100%" alt="Jingchen — Make ideas work. AI workflows, full-stack tools.">
</picture>

# 景琛 · Jingchen

把想法做成能用的工具。关注 **AI 视频工作流、全栈应用与自动化**。

我喜欢把模型、接口和界面连起来，做成一套完整的工作流程——最好是下载、安装、双击就能跑的那种。这里放着我公开的项目，以及我在持续研究和二开的开源工具。

[精选作品](#精选作品) · [技术与实践](#技术与实践) · [开源探索](#开源探索) · [全部仓库](https://github.com/jingchen0529?tab=repositories)

## 精选作品

### [ticket-lens](https://github.com/jingchen0529/showVisit) <sub>/ showVisit</sub>

**把分散的演出信息，整理成可查询、可导出的本地数据。**

跨平台桌面工具，覆盖大麦、猫眼、秀动等 18 个票务来源，串起采集、整理、查询和导出。一个安装包装完即用。

- **多源采集**：大麦、猫眼走 Playwright，秀动走签名 HTTP API，另有 15 个公开票务来源；统一演出、艺人、场馆、场次与票价字段。
- **原生桌面端**：Rust 原生 UI（CPU 渲染，无 WebView），配合 PyInstaller 打包的 FastAPI 后端，数据保存在本地 SQLite。
- **交付结果**：界面内按条件筛选，导出 CSV / Excel，用于后续分析与整理。

`Python` `FastAPI` `Rust` `Vue 3` `TypeScript` `Playwright` `SQLite`

[查看代码与文档 →](https://github.com/jingchen0529/showVisit#readme)

### [Fast Video Whisper](https://github.com/jingchen0529/fast-video-whipser)

**从参考视频到结构化分镜，再到内容创作。**

面向短视频与电商内容的 AI 视频工作平台，把分析、创作和素材管理放进同一条工作流。

- **理解视频**：镜头切分、语音转写、结构化分镜与内容分析。
- **组织创作**：参考视频复刻、根据 brief 生成脚本，预留豆包 / 可灵 / Veo / 万相等多 provider 视频生成配置。
- **沉淀素材**：动作片段提取（规则粗筛 + AI 精标）、素材预览、资产检索与审核。
- **产品化**：用户 / 角色 / 菜单权限体系、任务时间线、模型参数界面化管理。

`Python` `FastAPI` `SQLAlchemy` `Nuxt 4` `Vue 3` `faster-whisper` `PySceneDetect` `FFmpeg`

[查看代码与文档 →](https://github.com/jingchen0529/fast-video-whipser#readme)

### [Vertex AI ADC Proxy Lab](https://github.com/jingchen0529/vertex-adc-proxy-lab)

**用一把代理 Key，调用 Vertex AI 上的 Gemini 与 Veo。**

服务端用 Google Application Default Credentials 鉴权，对外暴露 OpenAI 风格接口；客户端只需要一个代理地址和 Key，不必各自配置 Google 凭据。

- **动态模型发现**：`/v1/models` 实时查询 Model Garden，返回每个模型的路由元数据与 `supported_actions`。
- **多协议入口**：OpenAI Chat / Responses、Anthropic Messages、Gemini 图片生成、Veo 长任务轮询，以及 Vertex 原生 REST 透传。

基于 [SinerZ1/VertexADCProxy](https://github.com/SinerZ1/VertexADCProxy) 的个人改造版本。

`Python` `FastAPI` `Google Vertex AI` `Gemini` `Veo`

[查看代码与文档 →](https://github.com/jingchen0529/vertex-adc-proxy-lab#readme)

### [helper](https://github.com/jingchen0529/helper) <sub>二开</sub>

**Windows 微信机器人插件框架，加上一套自己的管理台和群功能。**

在上游插件框架的基础上持续扩展（领先上游 270+ 次提交），让机器人更适合日常运营。

- **独立管理台**：插件卡片统计、增删改查、启停与调试模式（调试只记预览、不真正发送）。
- **定时任务**：网页上新建、改时间、启停、立即执行和删除。
- **对话增强**：艾特对话携带本群最近 200 条聊天，并识别被艾特群友、附带其最近 100 条发言。
- **本地群功能**：群人格、群总结、排行榜与每日播报。

Fork 自 [ASDK-123/wx-helper](https://github.com/ASDK-123/wx-helper)。

`Python` `C++` `JavaScript`

[查看代码与文档 →](https://github.com/jingchen0529/helper#readme)

## 技术与实践

<table>
<thead>
<tr><th width="132" align="left">方向</th><th align="left">工具与关注点</th></tr>
</thead>
<tbody>
<tr><td><strong>AI 与媒体</strong></td><td>faster-whisper · PySceneDetect · FFmpeg · Vertex AI（Gemini / Veo）；视频理解、生成工作流、动作资产</td></tr>
<tr><td><strong>界面与桌面</strong></td><td>Vue · Nuxt · TypeScript · Rust 原生 UI；把复杂流程做成装完即用的界面</td></tr>
<tr><td><strong>服务与数据</strong></td><td>Python · FastAPI · SQLAlchemy · MySQL · SQLite；API、任务编排与数据管理</td></tr>
<tr><td><strong>采集与自动化</strong></td><td>Playwright · 签名 HTTP API · PyInstaller；多源数据采集、验证码处理、跨平台打包</td></tr>
</tbody>
</table>

## 开源探索

这些是我 fork 来研究和二次开发的仓库，感谢各位上游作者。除特别说明外，我对它们没有提交改动。

### Android 与逆向

- [Vector](https://github.com/jingchen0529/Vector) · 现代 Xposed 框架。Fork 自 [JingMatrix/Vector](https://github.com/JingMatrix/Vector)。
- [apk-reverse](https://github.com/jingchen0529/apk-reverse) · Android APK 逆向分析工具。Fork 自 [zzusec/apk-reverse](https://github.com/zzusec/apk-reverse)。

### AI 网关与效率工具

- [SnowAPI](https://github.com/jingchen0529/SnowAPI) · 模型网关、用量分析与健康监测。Fork 自 [Ooxygen7/SnowAPI](https://github.com/Ooxygen7/SnowAPI)。
- [AntiGravity-Unlocked](https://github.com/jingchen0529/AntiGravity-Unlocked) · Google Antigravity 全客户端地区限制解锁。Fork 自 [iliaoke/AntiGravity-Unlocked](https://github.com/iliaoke/AntiGravity-Unlocked)。

### 数据采集与自动化

- [Douyin_TikTok_Download_API](https://github.com/jingchen0529/Douyin_TikTok_Download_API) · 抖音 / 快手 / TikTok / Bilibili 异步采集与下载。Fork 自 [Evil0ctal](https://github.com/Evil0ctal/Douyin_TikTok_Download_API)。
- [wechat-local-viewer](https://github.com/jingchen0529/wechat-local-viewer) · 微信本地聊天记录查看器，全本地运行。Fork 自 [ops120](https://github.com/ops120/wechat-local-viewer)。
- [slider-captcha-lab](https://github.com/jingchen0529/slider-captcha-lab) · 阿里云滑块验证码求解：YOLO 识别 + 轨迹生成 + CDP 注入。Fork 自 [kangleyao](https://github.com/kangleyao/slider-captcha-lab)。
- [eUICC-Nexus](https://github.com/jingchen0529/eUICC-Nexus) · Android 备用机远程 eSIM 切卡与短信网关。Fork；上游仓库已不可访问，基于 NekokoLPA 2（MIT）。

### 开发工具

- [Winc](https://github.com/jingchen0529/Winc) · Rust 自研渲染引擎的文本编辑器。Fork 自 [DEEIX-AI/Winc](https://github.com/DEEIX-AI/Winc)。
- [icloud-mail](https://github.com/jingchen0529/icloud-mail) · Apple 隐藏邮箱管理与取码服务。Fork 自 [t508708/icloud-mail](https://github.com/t508708/icloud-mail)，补充了发布打包。

---

对某个项目有想法或遇到问题，欢迎到对应仓库的 **Issues** 交流。

[浏览全部仓库 →](https://github.com/jingchen0529?tab=repositories)　[查看开源收藏 →](https://github.com/jingchen0529?tab=stars)
