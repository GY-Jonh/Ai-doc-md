# Ai-doc-md · AI 工具与技术文档集

收集整理与 AI 相关的开源项目 / 工具 / 方法论文档，**一条目一文档**，每条均标注 GitHub Star、许可、安装方式与「与原文的核对（勘误）」。

> 信息核实时间：**2026-12-24**（00–17 第一批）、**2026-12-29**（18–33 第二批）。Star 数会持续变化，以链接为准。

## 从哪里开始读

- **先看总目录**：[`00-总目录与去重说明.md`](./00-总目录与去重说明.md) —— 条目 → 文档映射、去重说明、全部勘误汇总、按需求的使用入口
- **看原文来源**：[`ai文档.md`](./ai文档.md)（本仓库所有文档由它拆分、核实、扩写而成）

## 文档导航（原文 01–33 共 33 条，其中 05、14 已合并 → **31 篇编号文档** + `00` 总目录）

### 一、AI 视频生产 / 视频 Agent 工具链

| 编号 | 文档 | 主题 |
|---|---|---|
| 03 | [OpenMotion 动效拆解与视频重制](./03-OpenMotion-动效拆解与视频重制.md) | 拆解成片动效并重制 |
| 06 | [Stickman-Video-Director 火柴人动画 Skill](./06-Stickman-Video-Director-火柴人动画Skill.md) | 火柴人动画 / 打斗片 |
| 07 | [html-video 用 HTML 写视频](./07-html-video-用HTML写视频.md) | HTML + 模板出片 |
| 08 | [AI 视频生产工作流（脚本 → Remotion 成片）](./08-AI视频生产工作流-脚本到Remotion成片.md) | 方法论：一人流水线 |
| 09 | [OpenMontage 开源智能体视频生产系统](./09-OpenMontage-开源智能体视频生产系统.md) | Agent 全流程制片（14 合并入此篇） |
| 10 | [Pixelle-Video AI 全自动短视频引擎](./10-Pixelle-Video-AI全自动短视频引擎.md) | 一句话成片 |
| 15 | [h3-ncnn-vulkan 本地视频音频生成](./15-h3-ncnn-vulkan-本地视频音频生成.md) | MiniMax H3 的 ncnn-vulkan 实现 |
| 16 | [frame-atlas AI 视频审美画风图鉴](./16-frame-atlas-AI视频审美画风图鉴.md) | 画风提示词图鉴 |
| 17 | [Animation Handbook 网页动画参考手册](./17-Animation-Handbook-网页动画参考手册.md) | 176 个网页动效技法 |
| 18 | [Cinetic AI 动效技能](./18-Cinetic-AI动效技能-一句话生成宣传片.md) | 一句话出宣传片 + 源码 |
| 21 | [Hypit 一键复刻爆款视频结构](./21-Hypit-一键复刻爆款视频结构.md) | 爆款视频结构复刻 |
| 22 | [Generative-Media-Skills AI 视频生成工具箱](./22-Generative-Media-Skills-AI视频生成工具箱.md) | 视频/图像生成 Skill 工具箱 |
| 23 | [rea-video 本地视频分析复刻](./23-rea-video-本地视频分析复刻.md) | 拆镜头 + 反推 prompt |
| 24 | [FreeVideo 开源 AI 视频工具](./24-FreeVideo-开源AI视频工具.md) | 8GB 显存跑 MiniMax H3 |
| 25 | [video-director 分镜时间线短剧导演](./25-video-director-分镜时间线短剧导演.md) | 「用代码拍片」的导演 Skill |
| 26 | [video-shotcraft 视频制作 Skill](./26-video-shotcraft-视频制作Skill.md) | 124 张镜头卡 + Remotion |
| 27 | [MiniMax H3 + Tela 低显存本地长视频](./27-MiniMax-H3-Tela-低显存本地长视频生成.md) | C++20/CUDA 推理，~3GB 显存流式 |
| 28 | [ComfyUI + infinite-creation 本地 AI 视频方案](./28-ComfyUI-infinite-creation-本地AI视频生成方案.md) | 漫剧/短剧长视频工作台 |
| 30 | [板野马戏运镜提示词](./30-板野马戏运镜提示词-高速追逐弹幕空战.md) | 提示词方法论（无仓库） |

### 二、效率工具 / 硬件 / 设计 / 平台

| 编号 | 文档 | 主题 |
|---|---|---|
| 01 | [Immich 开源私人云相册](./01-Immich-开源私人云相册.md) | 自建相册 |
| 02 | [Mac 效率工具五件套](./02-Mac效率工具五件套-Vorssaint-OneSwitch-SysData-Rectangle-Recordly.md) | Vorssaint 等 5 款（05 合并入此篇） |
| 04 | [Freefall Mac 语音屏幕自动化助手](./04-Freefall-Mac语音屏幕自动化助手.md) | macOS 自动化 |
| 11 | [VoiceStudio 开源 AI 配音克隆工作室](./11-VoiceStudio-开源AI配音克隆工作室.md) | 本地 TTS / 声音克隆 |
| 12 | [GitHub 周报四工具](./12-GitHub周报四工具-Humanoit-OpenTV等.md) | 4 个工具合写 |
| 13 | [Roomy Windows C 盘清理工具](./13-Roomy-WindowsC盘清理工具.md) | Windows 磁盘清理 |
| 19 | [esp-labs / esp32.fans ESP32 开源硬件社区](./19-esp-labs-esp32fans-ESP32开源硬件社区.md) | ESP32 入门实验 |
| 20 | [小智 xiaozhi-esp32 开源 AI 机器人](./20-小智xiaozhi-esp32-开源AI机器人.md) | ESP32 AI 硬件 |
| 29 | [GeZi-downloader 视频下载工具](./29-Gezi-downloader-视频下载工具.md) | 八网盘下载器（Windows） |
| 31 | [Apple Design Skill 苹果设计规范 Skill](./31-Apple-Design-Skill-苹果设计规范Skill.md) | 123 页 HIG 进 Agent |
| 32 | [Tinkercad 电路/3D 设计平台](./32-Tinkercad-Autodesk电路3D设计平台.md) | Autodesk 免费 Web 平台（非 AI） |
| 33 | [Freepi 免费大模型 Token 平台](./33-Freepi-免费大模型Token平台.md) | 广告换算力（含隐私风险提示） |

## 每篇文档的结构

`一句话定位` → `项目地址` → `热度与许可` → `核心功能与亮点` → `安装与使用步骤` → `系统与环境要求` → `适用场景与目标用户` → `注意事项与限制` → `学习建议与进阶方向` → `与原文的核对（勘误表）`

## 说明

- 本仓库**只收录 Markdown 文档**；文档里涉及的示例工程、代码案例、生成的视频/音频均不在本仓库内。
- 原文中的 Star 数、许可、仓库地址等均已逐条核实，**原文有误的地方在各篇末尾「📚 与原文的核对」与 `00` 号文档的勘误表中如实标注**；查不到可靠来源的内容会明写「未找到可靠来源」，不做编造。
