# 06 · Stickman Video Director —— 把脚本变成火柴人动画视频的 AI Agent Skill

## 📌 一句话定位

一个装进 **Claude Code / Codex 等 AI 编程 Agent** 的开源 Skill：输入一段文章、故事或想法，Agent 自动完成**钩子开头 → 分镜 → 火柴人画面 → 配音 → 字幕 → 音效 → 渲染**，产出可直接发 YouTube / Shorts / TikTok 的「不露脸」解说视频。

> 原文提到「内置 17 种画风」，核实后官方为 **20 种**（10 种 Model Engine + 10 种 Code Engine）。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/doorlessai/stickman-video-director |
| 项目主页 | https://doorlessai.github.io/stickman-video-director/ |
| 安装目录 | 仓库内 `skills/directing-stickman-videos/`（含 `SKILL.md` 与安装排障文档 `references/installation-troubleshooting.md`） |
| 作者 | doorlessai |

## ⭐ 热度与许可（核实于 2026-12-24）

- **Star**：13,381（约 1.34 万，原文写 9.2k 为较早快照）｜**Fork**：2,209
- **License**：**MIT**（Skill 本身免费，**个人与商业项目均可用**，无订阅费）
- **创建时间**：2026-08-03；持续更新（2026-12 仍有提交）
- **形态**：不是独立 App，而是一份「Skill 包」（Markdown 指令 + 脚本），依赖宿主 Agent 执行；本地用到 **Python、Node.js、ffmpeg**（README 声明零遥测）
- **API Key**：仅从环境变量读取（如 Google Gemini / 图像视频服务），没有 Key 也能用 Code Engine 的部分流程

## 🛠 核心功能与亮点

### 两种制作引擎
| | **A · Model Engine（模型引擎）** | **B · Code Engine（代码引擎）** |
|---|---|---|
| 画面来源 | 调用**视频生成模型**生成连贯镜头（示例用 Google Flow） | 用 `gpt-image-2` 生成分层素材，再由**代码驱动动画**、本地渲染 |
| 优点 | 视觉表现力强、镜头自然 | **不消耗视频模型额度**、角色与画风一致性更稳、可长片（8 分钟+） |
| 适合 | 追求质感、短片、30 秒–2 分钟 | 爱吃算力但不想掏视频模型钱、长解说、系列化内容 |
| 一致性 | 复杂发型/服装容易跑偏 | 角色素材先做好后复用，跨镜头稳定 |

### 20 种画风
- **A 系列（Model Engine）**：A1 经典黑白、A2 现代波普、A3 史前洞穴、A4 温馨故事、A5 历史卡通、A6 琥珀黑色电影、A7 橡皮管动画、A8 吉卜力风、A9 体素沙盒、A10 定格纸艺
- **B 系列（Code Engine）**：B1 极简线条、B2 彩色手绘、B3 复古电视、B4 生存惊悚、B5 虚拟形象讲解、B6 表情包故事、B7 像素剧场、B8 希腊神话、B9 白板动画（官方称可替代 VideoScribe / Doodly）、B10 日常治愈；B11 及更多风格在筹备

### 其他能力
- **自动编导**：开头钩子（hook）设计、分镜安排、把抽象概念转成视觉梗
- **成片配套**：一键生成**封面（16:9 缩略图）+ 标题 + 描述**的发布套件
- **画幅**：横屏 **16:9** / 竖屏 **9:16**
- **声音**：配音（可接多供应商 TTS）、字幕（captions）、音效（sound effects）
- **输入形式**：想法、文章、网页链接、完整脚本均可

## 📋 安装与使用步骤

### Step 1：安装 Skill
把下面这段直接发给你的 AI Agent（官方推荐话术）：
```text
Help me install this skill:
https://github.com/doorlessai/stickman-video-director

After installation, read SKILL.md and tell me you're ready.
```
- Agent 首次使用时会自检依赖（Python / Node.js / ffmpeg 等）并提示补装。
- 超时或想手动装：看 `skills/directing-stickman-videos/references/installation-troubleshooting.md`。

### Step 2：选风格 + 选引擎，发一句提示词
官方示例（Model Engine）：
```text
Use Model Engine (A) to turn the following topic or text into a stickman video:
<粘贴你的文章或主题>

Requirements: 16:9 landscape, style A3 "Prehistoric Cave." Start with a 30-second video.
```
官方示例（Code Engine）：
```text
Use Code Engine (B) to turn the following topic or article into an engaging stickman video:
<粘贴内容>

Requirements: 16:9 landscape, 8 minutes, style B1 "Minimal Line Art," with voiceover, captions, and sound effects.
```
> 建议第一支视频**先做 30 秒**确认风格，再铺完整条。

### Step 3：出封面与发布文案
成片后对 Agent 说：生成 YouTube 缩略图 + 标题 + 描述。官方会按你选定的画风、色板与核心冲突生成 1 张 16:9 封面，并给标题与描述建议。

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| 宿主 Agent | **Codex 或 Claude Code**（官方推荐，代码能力越强出片越接近样例）；也支持其他能读 Skill 的 Agent |
| 本地依赖（B 引擎） | **Python**、**Node.js**、**ffmpeg**（本地渲染/合成） |
| 图像/视频模型 | A 引擎：Google Flow 或同类视频生成平台；B 引擎：示例为 Codex 内置 `gpt-image-2`（也可换自己的图像模型） |
| 配音/字幕 | TTS 服务（样例里出现的 Bodi、Fola 等是 TTS 音色名）；也可对接 OpenSpeaker 等多供应商语音 API |
| 硬件 | 本地渲染主要吃 CPU；A 引擎在云端生成，本机压力小 |
| 网络 | 首次安装依赖与调用模型时需要 |

## 🎯 适用场景与目标用户

- **不露脸做知识科普 / 故事解说**的 YouTuber、B 站 UP 主、Shorts/TikTok 创作者
- 有文章但不想自己剪片的自媒体运营
- 老师/培训师做概念讲解（B9 白板动画、B8 希腊神话等）
- 已在用 Claude Code / Codex，想「把代码额度变成视频产能」的开发者

## ⚠️ 注意事项与限制

1. **不是一键软件**：它是 Skill，必须由 Agent 驱动；**Agent 模型越强效果越好**，用弱模型会明显走样。
2. **A 引擎花钱**：视频模型按条计费；原文说「不消耗视频模型额度」指的是 B 引擎。
3. **B 引擎依赖 `gpt-image-2`**：样例是用 Codex 内置图像工具做的，需要对应能力或自备图像模型 API。
4. **角色一致性**：A 引擎靠文本很难保持一致（复杂发型/服饰尤其明显）；重要角色请用 B 引擎并把角色图固定下来。
5. **音频版权**：第三方音乐/音效遵循各自许可与署名要求（README 已声明）。
6. **画风/样例更新快**：B11+ 风格仍在增加，以仓库当前 `SKILL.md` 为准。
7. **Skill 安全**：安装第三方 Skill 等于让 Agent 按它的指令执行脚本，建议先读 `SKILL.md` 与脚本再装（公开仓库，可审计）。

## 📖 学习建议与进阶方向

1. **先跑通最小闭环**：Code Engine + B1 极简线条 + 30 秒，不要一上来 8 分钟。
2. **写好自己的脚本模板**：钩子（3 秒内抛出冲突）→ 3 幕结构 → 每幕一个梗/比喻。Agent 只负责视觉化，**经验类内容不要让它代写**（与 08 号工作流观点一致）。
3. **进阶**：
   - 固定角色（多镜头复用同一角色图）+ 固定色板，做系列 IP
   - 用 B9 白板动画做教学，替代 VideoScribe/Doodly 订阅
   - 把配音换成自己的克隆音色（见 11 号 VoiceStudio），形成统一人设
   - 读它的 `SKILL.md`，把「分镜 → 素材 → 字幕」提示词抽出来，改造成自己的 Skill

## 📚 与原文的核对

| 原文 | 核实 |
|---|---|
| GitHub 9.2k 星 | 现 **1.34 万星**（9.2k 为旧快照） |
| 内置 17 种画风 | 现 **20 种**（A1–A10 + B1–B10，B11 筹备中） |
| 一键做成带配音、字幕、音效的火柴人视频 | ✅ |
| 两种模式：Model Engine / Code Engine | ✅ 描述准确 |
| 支持 16:9 和 9:16 | ✅ |
| 成片后一键生成封面和发布文案 | ✅（YouTube Thumbnails & Publishing Kit） |
| 可装进 Codex、Claude Code 等 | ✅ |
| 适合不露脸科普/故事解说 | ✅ |
| 原文未提 | **MIT 许可（可商用）**、依赖 Python/Node/ffmpeg、A 引擎需 Google Flow 类服务 |
