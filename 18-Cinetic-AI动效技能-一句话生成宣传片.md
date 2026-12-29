# 18 · Cinetic —— 给 AI 编程助手的「动效设计技能」，一句话出宣传片和源码

## 📌 一句话定位

一个给 AI 编程助手用的 **动效设计 Skill（Cinetic Studio）**：你把主题、用途（发布会 / 功能演示 / 产品更新 / 解说）和时长告诉 Agent，它帮你**写脚本、做动画、跟着音乐剪辑、检查导出**，交付的是**成片 + 可继续改的代码**，而不是一次性视频。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/Leonxlnx/cinetic |
| 作者 | Leon Lin（Leonxlnx，GitHub Sponsors 可赞助） |
| 技能目录 | `skills/cinetic-studio/`（新片子用它）｜`cinetic`（旧的 Cinetic 2 Remotion 套件，已有项目继续用） |
| 文档 | `docs/studio.md`（上手）、`skills/cinetic-studio/references/motion-design.md`（动效设计指南）、`CHANGELOG.md` |
| 示例 | `examples/launch`（成片剪辑拆解）、`examples/jump`（单字改色改动画）、`examples/loop`（4 秒无缝循环） |

## ⭐ 热度与许可（核实于 2026-12-29）

- **Star**：**15,282** ｜ **Fork**：966 ｜ 主语言：**TypeScript**
- **License**：**MIT** ✅
- **创建**：2026-09-28 ｜ **最后 push**：2026-12-26（持续更新中）
- **最新版本**：**v3.1.0**（2026-12-26）｜ 发布页同时提供 `.skill` 包与示例影片源码 ZIP（`Cinetic-3.1-Source.zip`）

## 🛠 核心功能与亮点

### 它交付什么
- **成片**（本地渲染的 MP4，自带音频轨：旁白、音乐、音效分开）
- **可改的源码**：动画是代码写的，换一个词、改一个配色就能重渲染（官方示例：把 `ink = "Cobalt"` 改成 `"Coral"` 只改一个变量）

### 安装形态（多种入口）
- **skills CLI**：`npx skills add Leonxlnx/cinetic --skill cinetic-studio`（装的是 `cinetic-studio`）
- **Codex CLI 插件**：`codex plugin marketplace add Leonxlnx/cinetic` → `codex plugin add cinetic@cinetic`
- **Claude Code 插件**：在 Claude Code 里依次 `/plugin marketplace add Leonxlnx/cinetic`、`/plugin install cinetic@cinetic`
- **手动**：把 `skills/cinetic-studio` 整个文件夹复制到你的 Agent skills 目录（保持文件夹名与内容完整）

### 3.1 新增能力（官方 README）
- 在一段文字里嵌入「会动的镜头」（moving shot inside a word）
- 让文字沿路径弯曲（bend type along a path）
- **逐词对语音打点**：打开 `assets/phrasing.html`，载入录音、拖动每个词对齐波形、回放，再复制 Python 动画或存成 HTML 片段
- 新的动效设计指南 `references/motion-design.md`：教 Agent 围绕「一句话」搭场景

### 本地渲染工具链（Skill 内置）
- **Python 3.10+**：绘图、音频、审片工具（`numpy`、`scipy`、`skia-python`、`uharfbuzz`、`opencv-python-headless`）
- **FFmpeg**：需带 `libx264` 与 `ffprobe`
- **可选**：Python Playwright + 本地 Chromium，用于 Canvas 逐帧导出；只玩交互式小研究用浏览器即可

## 📋 安装与使用步骤

### 路线 A：最快的试用（skills CLI）
```bash
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```
> 社区文章称该安装器能识别几十种 Agent 应用（Codex、Claude Code、Cursor、Qwen Code 等）；这一点属社区实测，具体支持列表以 `skills` CLI 当前版本为准。

### 路线 B：Codex / Claude Code 插件
```bash
# Codex CLI
codex plugin marketplace add Leonxlnx/cinetic
codex plugin add cinetic@cinetic

# Claude Code（在 Claude Code 内逐条执行）
/plugin marketplace add Leonxlnx/cinetic
/plugin install cinetic@cinetic
```

### 路线 C：装好渲染依赖，给它一个 brief
```bash
python -m pip install numpy scipy skia-python uharfbuzz opencv-python-headless
```
然后在 Agent 里直接下指令（官方示例句式）：
```text
Use $cinetic-studio to make a 20-second feature launch film about <主题>.
```
> 想改官方成片学习：下载 Releases 里的 `Cinetic-3.1-Source.zip`，内含 10 个章节、字母遮罩动画、独立的旁白/音乐/音效轨。

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| Agent | Codex、Claude Code、Cursor 等支持 SKILL.md 或插件的编程助手 |
| Node.js | 用 `npx skills` 安装时需要（社区反馈需 Node 22 及以上） |
| 渲染 | Python 3.10+、FFmpeg（libx264 + ffprobe） |
| 浏览器 | 仅做 Canvas 逐帧导出时才需要 Playwright + Chromium；看交互式小研究任意浏览器即可 |
| 自带渲染器 | 可接入你自己的渲染器（Skill 里的方向指南不锁死工具） |

## 🎯 适用场景与目标用户

- **做产品/项目宣传片**：发布会、功能演示、版本更新、解说视频，要「电影感」又要能改
- **开发者**：希望成片是可读、可维护的代码资产，而不是黑盒视频文件
- **用 AI 写视频的人**：不想学动效软件，只想把主题和时长丢给 Agent
- **教程/课程作者**：用 `phrasing.html` 做逐词卡点的口播动画

## ⚠️ 注意事项与限制

1. **它是 Skill，不是模型**：不生成画面素材，画面由代码绘制，效果取决于 Agent 能力与你的 brief；官方主推在 Codex / Claude Code 里用。
2. **「配音乐」靠工作流**：官方说的是写脚本、做动画、卡着音乐剪、审片；BGM 素材是否自带以仓库说明为准，涉及版权音乐请自行确认授权。
3. **本地渲染有依赖门槛**：FFmpeg 必须带 libx264，Python 环境要装齐上述包，否则只能出分镜/代码不能出 MP4。
4. **版本更新快**：v3.1 刚引入逐词语音打点与新指南，旧项目仍在用 `cinetic`（Cinetic 2 Remotion 套件），新片请用 `cinetic-studio`。
5. **原文「装到 Codex 一句话出片」**：官方支持多种 Agent，不是 Codex 独占。

## 📖 学习建议与进阶方向

1. **第一天**：按官方示例跑一条 20 秒功能演示，别一上来做 1 分钟大片——先确认渲染链路通畅。
2. **第二天**：下载 `Cinetic-3.1-Source.zip`，对照 `examples/launch` 的剪辑图（edit map）逐帧看「转场是怎么写的」。
3. **第三天**：改 `examples/jump` 的 `ink` 与时长，看代码改动如何影响画面；再试 `examples/loop` 做 4 秒无缝循环。
4. **延伸**：
   - 动效灵感与技法补充看 **17 号 Animation Handbook**（网页动效 176 种，带可复制的 prompt）
   - 想要「用 HTML 写视频、多模板」看 **07 号 html-video**
   - 想要 Agent 从调研到成片整条流水线，看 **09 号 OpenMontage**
   - 产品宣传片偏 Remotion + 镜头配方卡，可对照 **26 号 video-shotcraft**
   - 复刻别人成片的结构，对照 **21 号 Hypit** 与 **23 号 rea-video**

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| 开源项目 **Cinetic**（Leonxlnx） | ✅ `Leonxlnx/cinetic`，作者 Leon Lin；**MIT**，★15,282，v3.1.0（2026-12-26），TypeScript |
| 「AI 动效技能，装好后只把主题和时长告诉 Codex 就自动写脚本、做动画、配音乐」 | ✅ 大方向属实：官方定位是「给 coding agents 的 motion design skill」，帮它写脚本、动画、卡音乐剪辑、检查导出；**不限于 Codex**（Codex / Claude Code 插件 + skills CLI） |
| 「成片和源码一起交付」 | ✅ 官方原话「You get the film **and the code to change it**」；v3.1 发布页附成片源码 ZIP |
| （原文未给安装方式、许可、规模） | ✅ 补全：`npx skills add Leonxlnx/cinetic --skill cinetic-studio`；MIT；★1.53 万；Python 3.10+/FFmpeg 本地渲染 |
