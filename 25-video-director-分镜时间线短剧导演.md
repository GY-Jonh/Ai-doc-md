# 25 · video-director —— 「用代码拍片」的导演技能：先规划时间线，再逐帧渲染、量测修正

## 📌 一句话定位

一个给 Claude Code（主推 **Claude Opus 5.5**）用的**导演 Skill**：把「做视频」变成「写代码 → 逐帧渲染成 MP4 → 用脚本量测画面/声音 → 修具体缺陷」的闭环。覆盖发布片、宣传片、解说、数据故事、动态字体、**角色与插画短片、循环动画**、社媒短视频。

> ⚠️ **先说重要发现**：原文给的克隆地址 `github.com/windelbouwman/video-director` **不存在（404）**。按原文线索（「角色与插画动画、循环动画、分镜时间线规划、README 与 METHODOLOGY.md、逐帧渲染 MP4」）核对，真正对应的是 **`win4r/video-director`**——它仓库里就有 `METHODOLOGY.md`，且官方功能清单与原文逐条吻合。本文按 `win4r/video-director` 整理。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub（正确仓库） | https://github.com/win4r/video-director |
| 原始（404） | ~~https://github.com/windelbouwman/video-director~~ |
| 作者演示 | B 站：https://bilibili.com/video/BV1zjao66EhE/ 、https://www.bilibili.com/video/BV1bQ4n6GENf/ |
| 技能本体 | `video-director/SKILL.md`；参考 `video-director/references/`；脚本 `video-director/scripts/` |
| 方法论 | `METHODOLOGY.md`（研究 8 个公开仓库后提炼的「什么决定质量」） |
| 同类参考 | https://github.com/indieshade/video-director-workflow（★29，MIT，设计导向的视频工作流） |

## ⭐ 热度与许可（核实于 2026-12-29）

- **Star**：**632** ｜ **Fork**：71 ｜ 主语言：**Python**
- **License**：**MIT** ✅
- **创建**：2026-10-28 ｜ **最后 push**：2026-12-01
- 目录结构：`SKILL.md`、`references/`（treatment/timeline 模板、工艺数值、声音、QA 目录、评审 rubric）、`scripts/`（`check_timeline.py`、`qa_video.py`）、`evals/`（3 个测试 brief + 评分器）、`METHODOLOGY.md`

## 🛠 核心功能与亮点

### 1️⃣ 用「门控流程」拍片
- **先算再写**：`check_timeline.py` 在任何代码之前校验时间线计划（`timeline.json`）
- **再写代码**：用 HTML / Canvas / SVG / Three.js / GSAP / Remotion 做动画
- **量测再改**：`qa_video.py` 对成片做客观检测——钩子文字大小与对比度、第 0 帧、闪帧、切点、冻结帧、循环接缝、响度、静音段，并生成 contact sheet
- **明确「定义完成」**：Skill 内含 13 条原则（带理由）、每部片的旋钮（时钟、连续性、语域、文字策略）、brief 结构与交付报告

### 2️⃣ 刻意不提供「镜头库」
- 官方原话：**deliberately ships no shot library to copy**——它教原则与流程，不是让你拼模板；想抄镜头配方可看 **26 号 video-shotcraft**

### 3️⃣ 内置评测（evals）
- 两轮对比：有技能 vs 无技能（断言 28/28 vs 25/28，盲评 2–1）；新版 vs 第一版（30/32 vs 26/32，盲评 3–0）
- 代价：第一轮技能版约 **2× 时间与 token**

### 4️⃣ 能修片
- 不只能新做，也能审现有代码视频并修具体毛病（「节奏太慢」「文字看不清」）

## 📋 安装与使用步骤

### 1. 克隆并放入 Claude Code 技能目录
```bash
git clone https://github.com/win4r/video-director.git
cp -R video-director/video-director ~/.claude/skills/
```
- Claude 桌面/网页端：把内层 `video-director/` 文件夹打包成 zip 上传为自定义 skill

### 2. 装依赖
- 脚本：**ffmpeg/ffprobe** + **Python 3**（`numpy`、`Pillow`）
- 渲染 HTML 影片：Node + **Playwright + Chromium**（或用 Remotion）
- 可选：`faster-whisper`（检查旁白）；TTS 任意

### 3. 在 Claude Code（选 Claude Opus 5.5）里直接下单
```text
Make a 15 second looping launch video for our CLI. Everything you need is in the README.
```
```text
I need a ~30 second narrated explainer on how a bloom filter works, 16:9.
```
```text
A 20-second Reel from subscribers.csv for our public account. Keep it honest.
```

### 4. 手动跑检查
```bash
python3 video-director/scripts/check_timeline.py timeline.json
python3 video-director/scripts/qa_video.py film.mp4 --out qa/ --beats timeline.json
```

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| Agent / 模型 | **Claude Code + Claude Opus 5.5**（官方主推；其他强编码 Agent 也能跟流程，但效果依赖模型能力） |
| 脚本依赖 | Python 3 + `numpy` + `Pillow`；`ffmpeg`/`ffprobe` |
| 渲染依赖 | HTML 影片需 Node + Playwright + Chromium；或改用 Remotion |
| 可选 | `faster-whisper`（旁白检查）、任意 TTS（配音） |

## 🎯 适用场景与目标用户

- **做短剧/故事短片、角色与插画动画**：原文点名的场景，官方覆盖「character and illustrated shorts」
- **循环动画 / 社媒 Reel**：官方示范 15 秒循环发布片、20 秒竖屏
- **解说/数据故事/动态字体**：约 30 秒旁白解说 + 数据驱动
- **想要「可量测质量」的人**：有 QA 脚本，不靠肉眼猜
- **完全不想写代码的人**：不适合——它产出的是代码 + 渲染，不是一键出片 App

## ⚠️ 注意事项与限制

1. **原文仓库地址错误**：`windelbouwman/video-director` 404；`windelbouwman` 账号存在但无此仓库。正确仓库是 **`win4r/video-director`**（同名仓库还有多个，如 JohnChow90 等，注意认准 owner）。
2. **强绑定 Claude Opus 5.5**：官方明说 primary model 是 Claude Opus 5.5（Claude Code），换其他模型效果不保证。
3. **逐帧渲染有计算开销**（原文提醒属实）：HTML/Canvas/Three.js 逐帧渲染耗时随分辨率、时长、帧率线性上升；官方评测显示技能流程约 2× 时间与 token。
4. **不提供镜头库/素材**：需要自己给 brief、素材与数据；它也不会生成配音/音乐（只提供检查与设计原则）。
5. **仓库较新**（2026-10 创建，★632）：接口、脚本参数可能变，以仓库为准。
6. **原文说「可以做短剧」**：官方把 character and illustrated shorts、loops 列入覆盖范围，但它是指导 + 质检流程，成片复杂度取决于你的 brief 与模型编码能力，不是全自动剧集工厂。

## 📖 学习建议与进阶方向

1. **第一天**：用官方示例短句（15 秒循环发布片）跑通完整闭环：检查时间线 → 渲染 → QA 报告。
2. **第二天**：读 `METHODOLOGY.md`，对照 13 条原则看自己的片子哪里违反（第 0 帧黑屏、文字过小、响度不足等）。
3. **第三天**：做一条「角色/插画 + 循环」短片（原文场景），重点看 `qa_video.py` 的循环接缝检测。
4. **延伸**：
   - 想要**镜头配方库 + Remotion + 剪映导出**：**26 号 video-shotcraft**
   - 想要**动效设计 Skill + 成片源码**：**18 号 Cinetic**
   - 想要**HTML 写视频多模板**：**07 号 html-video**
   - 想要**全流程调研→成片**：**09 号 OpenMontage**
   - 想做**打斗/高速运镜**：**30 号 板野马戏提示词**

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| 「本地安装第一步：`git clone https://github.com/windelbouwman/video-director.git`」 | ❌ **仓库不存在（404）**；`windelbouwman` 账号存在但无此仓库 |
| 「建议看 README 和 METHODOLOGY.md」 | ✅ 正确仓库 `win4r/video-director` 确实同时有 `README.md` 与 **`METHODOLOGY.md`**（研究 8 个公开仓库的质量方法论） |
| 「可以做短剧，支持角色与插画动画、循环动画」 | ✅ 官方描述覆盖「character and illustrated shorts, loops」 |
| 「分镜时间线规划适合叙事类内容」 | ✅ 有 `timeline.json` 规划 + `check_timeline.py` 校验 + `references/` 的时间线模板 |
| 「逐帧渲染 MP4 会有计算开销，取决于分辨率和时长」 | ✅ 逐帧渲染（HTML/Canvas/SVG/Three.js/GSAP/Remotion → MP4）；官方评测也显示流程约 2× 时间与 token |
| （原文未提模型绑定与许可） | ✅ 补全：主推 **Claude Code + Claude Opus 5.5**，**MIT**，★632，仓库 2026-10-28 创建；不提供镜头库 |
