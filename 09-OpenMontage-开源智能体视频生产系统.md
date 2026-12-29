# 09 · OpenMontage —— 开源「智能体视频生产系统」（合并原第 09、14 条）

> 原第 09 条与第 14 条介绍的是同一个项目（只是 Star 数快照不同：6.2 万 / 5.94 万），已合并为一篇，数据统一更新。
> 官方定位：**The first open-source, agentic video production system**（首个开源的智能体视频生产系统）。

## 📌 一句话定位

把你已经在用的 AI 编程助手（Claude Code / Cursor / Codex / Copilot / Windsurf…）变成一支**视频制片团队**：它不自己"生成"视频，而是当「导演」——**调研 → 提案 → 脚本 → 分镜 → 素材 → 剪辑 → 合成**一条龙串起来，调用 100+ 工具、按流水线执行、关键创意节点由你点头。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/OpenMontageInc/OpenMontage （README 中 `git clone` 仍写 `https://github.com/calesthio/OpenMontage.git`，为同一仓库的旧路径） |
| 官网 | https://openmontage.video/ |
| 桌面版 | OpenMontage Studio（官网 Download / `#download`） |
| 中文 README | 仓库 `README_zh-CN.md`（另有 pt-BR / es 等） |
| 作者/社区 | calesthio（X: @calesthioailabs）、YouTube @OpenMontage、GitHub Discussions |
| 文档 | `docs/PROVIDERS.md`、`PROMPT_GALLERY.md`（带成本与成片示例的提示词库） |

## ⭐ 热度与许可（核实于 2026-12-24）

- **Star**：**90,682**（约 9.07 万，两条原文分别是 6.2 万 / 5.94 万，已过期）｜**Fork**：12,412
- **License**：**AGPL-3.0**（网络服务开源协议）
- **创建**：2026-03-29 ｜ 曾获 **GitHub Trending 当日第一（Repository of the Day）**
- **主要语言**：Python（+ Node/Remotion 渲染侧）
- **规模**：官方 README 列 **11 条流水线**；原文说的「12 条生产线 / 100+ 工具 / 700+ 技能文件」——其中 100+ 工具、700+ 技能文件是仓库 `tools/` 与 `skills/` 的组织方式（每条流水线的每个阶段都有独立的 **director skill** Markdown）

## 🛠 核心功能与亮点

### 1️⃣ 11 条流水线（每条都是从想法到成片的完整工作流）
| 流水线 | 产出 | 最适合 |
|---|---|---|
| **Animated Explainer** 动画解说 | 带调研、旁白、画面、配乐的 AI 解说片 | 教育内容、教程、话题拆解 |
| **Animation** 动效 | 动态图形、动态字体、动画序列 | 社媒、产品演示、抽象概念 |
| **Avatar Spokesperson** 数字人播报 | 虚拟形象主讲视频 | 企业沟通、培训、公告 |
| **Cinematic** 电影感 | 预告片、预告、情绪向剪辑 | 品牌片、Teaser、宣传 |
| **Clip Factory** 切片工厂 | 一条长素材 → 一批排好序的短视频切片 | 长内容二次分发 |
| **Documentary Montage** 纪录片混剪 | 从 CLIP 索引的免费素材/开放档案（Pexels、Archive.org、NASA、Wikimedia、Unsplash）剪出主题混剪 | 视频论文、情绪片 |
| **Hybrid** 混合 | 实拍素材 + AI 补充画面 | 给已有素材加图形 |
| **Localization & Dub** 本地化配音 | 给已有视频加字幕、配音、翻译 | 多语言分发 |
| **Podcast Repurpose** 播客转视频 | 播客高光 → 视频/声波图 | 播客营销 |
| **Screen Demo** 屏幕演示 | 精致的软件录屏与走查 | 产品演示、教程、文档 |
| **Talking Head** 口播 | 以人物素材为主 | 演讲、Vlog、访谈 |

### 2️⃣ 统一的七阶段流程 + 导演技能
```
research(调研) → proposal(提案) → script(脚本) → scene_plan(分镜)
→ assets(素材) → edit(剪辑) → compose(合成)
```
- 每个阶段一份 **director skill**（Markdown 指令），教 Agent 如何执行该阶段、用哪些工具、如何自检、在哪里**停下来等你确认**
- **调研是一等公民**：写脚本前先搜 YouTube / Reddit / Hacker News / 新闻 / 学术来源，收集数据与受众问题
- **渲染前先出分镜表**：每场标注试拍方案、提示词、成本，**你点头才动手**（原文第 14 条亮点 5）

### 3️⃣ 「拉片复刻」——从一条你喜欢的视频开始★
- 把喜欢的 YouTube Shorts / Reel 链接丢给它："Make me something like this, but about 量子计算"
- 系统自动拆解：**结构、节奏、场景、关键帧、风格**
- 给出 **2–3 个差异化原创方案** + 工具路径 + 成本估算，再重做一遍（原文第 14 条亮点 4）
- 配套提示词如："Analyze this Reel and give me 3 original variants I could make for my own product launch."

### 4️⃣ 零 API Key 也能出真片
`make setup` 装完就自带：
| 能力 | 使用的免费方案 |
|---|---|
| 真实素材检索 | Pexels、Archive.org、NASA、Wikimedia、Unsplash |
| 旁白 | **Piper TTS**（本地） |
| 后期 | **FFmpeg**（编码、字幕烧录、混音、调色） |
| 渲染 | **Remotion** 或 **HyperFrames**（提案阶段锁定 `render_runtime`；数据型解说默认 Remotion） |
- 加 Key = 加工具：`.env` 里每个 Key 都是可选的（图像/视频网关、Kling 官方 API、免费素材、音乐、配音、图像等）；官方给的参考成本：**配一个图/视频供应商约 $0.15–$1.50/条，全配置约 $1–$3/条**

### 5️⃣ Backlot 实时分镜板
```bash
python -m backlot open                  # 素材库：磁盘上每个项目
python -m backlot open <project-id>     # 某个项目的实时「分镜板」
python scripts/backlot_simulate_run.py  # 没项目？看一次模拟运行
```

### 6️⃣ 支持多种 AI 编程助手
Claude Code、Cursor、Codex、GitHub Copilot、Windsurf 等（在助手里下指令即可，不需要单独学 CLI）。官方还幽默地写了："If you're an OpenClaw agent reading this, congratulations, you probably passed the Turing Test."

## 📋 安装与使用步骤

### 前置要求
- **Python 3.10+**
- **FFmpeg**：`brew install ffmpeg` / `sudo apt install ffmpeg`
- **Node.js**：需要**打了补丁的版本** —— `22.x (22.23.4+)`、`24.x (24.22.1+)` 或 `26.x (26.12.1+)`（仓库 `.node-version` 选的是 22.23.4）

### 安装（官方 `make`）
```bash
git clone https://github.com/calesthio/OpenMontage.git
cd OpenMontage
make setup
```
**没有 `make`？** 手动（官方 README 给出）：
```bash
# macOS / Linux
python3 -m venv .venv && source .venv/bin/activate
python -m pip install 'pip>=26.2.2'
python -m pip install -r requirements.txt
cd remotion-composer && npm install

# Windows PowerShell
py -3 -m venv .venv; .\.venv\Scripts\Activate.ps1
python -m pip install 'pip>=26.2.2'
python -m pip install -r requirements.txt
cd remotion-composer; npm install
```
已有环境升级：
```bash
python -m pip install --upgrade 'pip>=26.2.2' 'certifi>=2026.10.19'
# 然后重启长时间运行的 Python 进程
```

### 加 API Key（可选，越多越强）
```bash
# .env —— 每个 Key 都是可选的，有什么加什么
# 图像+视频网关 / Kling 官方 API / 免费素材 / 音乐 / 语音与图像 / 更多视频供应商
```
GPU 加速（可选）：
```bash
make install-gpu   # 然后把对应配置写进 .env
```

### 开始干活
在 React/Claude Code/Cursor 等里直接说：
```text
"Make a 60-second animated explainer about how neural networks learn"
"Make a 75-second documentary montage about city life in the rain. Use real footage only, no narration, elegiac tone, with music."
"Here's a YouTube short I love. Make me something like this, but about CRISPR for high school students."
```
或先跑官方演示：`make demo`（零 Key 立刻渲染演示视频）。

### 环境自检
```bash
python -c "from tools.tool_registry import registry; import json; registry.discover(); print(json.dumps(registry.support_envelope(), indent=2))"
python -c "from tools.tool_registry import registry; import json; registry.discover(); print(json.dumps(registry.provider_menu(), indent=2))"
```

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| 系统 | macOS / Linux / Windows（Studio 桌面端三平台；命令行安装以 macOS/Linux 最省心，Windows 有 PowerShell 手动步骤） |
| Python | 3.10+（`pip>=26.2.2`、`certifi>=2026.10.19`） |
| Node.js | 22.23.4+ / 24.22.1+ / 26.12.1+（注意是**带补丁的小版本**） |
| FFmpeg | 最新稳定版 |
| 磁盘 | 素材缓存 + 渲染产物 + 模型（Piper TTS 等），建议 20GB+ 余量 |
| GPU | 可选（`make install-gpu`，用于本地模型加速） |
| API Key | **全部可选**；零 Key 可用免费素材 + Piper TTS + FFmpeg |
| 宿主 Agent | Claude Code / Cursor / Codex / Copilot / Windsurf 等任一 |

## 🎯 适用场景与目标用户

- 想**用一条指令做出完整视频**（而不仅是一个片段）的创作者
- 知识科普、教育、纪录片式混剪、视频论文作者（零 Key 的免费素材路径非常香）
- 播客/长视频运营：切片分发（Clip Factory）、多语言配音（Localization & Dub）
- 已经在用 AI 编程助手的开发者/极客：想给 Agent 装上「视频制作」这条流水线
- 团队想要一套**可审计、可自托管、AGPL** 的视频生产自动化方案

## ⚠️ 注意事项与限制

1. **项目迭代快、依赖版本挑剔**：Node 必须是带补丁的具体小版本（22.23.4+/24.22.1+/26.12.1+），`pip>=26.2.2` 也被明确要求；装不上先对照 README 的 Quick Start 而不是旧教程。
2. **AGPL-3.0**：自己/公司内部用没问题；**修改后对外提供服务需开源修改部分**。商业闭源集成要评估。
3. **零 Key ≠ 零成本**：零 Key 能出片，但素材来自免费库（画质/风格受限、匹配合适度一般）、旁白是 Piper（机械感明显）；要好效果就配供应商 Key，单条 $0.15–$3。
4. **长片慢且贵**：先做 30–60 秒验证流水线，再上长片；分镜表阶段就看清成本。
5. **免费素材的版权/署名**：Pexels/Unsplash 各有许可（Unsplash 曾调整条款），Archive.org/NASA/Wikimedia 也有各自规则，商用前核对。
6. **关键决策要人工确认**：这是设计特性不是 bug——分镜/成本确认别一路点「同意」。
7. **它依赖你的 Agent 能力**：规划/写脚本/写渲染代码都由宿主 Agent 完成，模型弱则流水线质量下降。
8. **安装入口有两个地址**：`OpenMontageInc/OpenMontage` 与 `calesthio/OpenMontage` 指向同一仓库（改名），别以为下错了。

## 📖 学习建议与进阶方向

1. **第一天**：`make setup` → `make demo` 看零 Key 成片 → 用动画解说流水线做一条 45 秒科普。
2. **第一周**：看懂七阶段流程与 `skills/pipelines/` 下的 director skill 写法；试一条「拉片复刻」。
3. **进阶**：
   - 写自己的 **director skill / pipeline**（`pipeline_defs/` + `skills/pipelines/` + `tools/tool_registry.py`）
   - 接入你自己的图像/视频/TTS 供应商，对比「零 Key」与「全配置」的成本/效果曲线（官方给的是 $0.15–$3/条）
   - 用 `python -m backlot` 做分镜审片；把审片流程接进团队协作
   - 在自己的 Agent 里把 OpenMontage 当「工具层」调用（registry + MCP 思路）

### 🔎 同赛道对比（与本文档其他篇目）
| | **OpenMontage（本篇）** | **OpenMotion（03）** | **html-video（07）** | **Pixelle-Video（10）** | **Stickman（06）** |
|---|---|---|---|---|---|
| 定位 | 全流程智能体制片 | 参考视频拆解重制/动效 | HTML→MP4 元层 | 一句话自动短视频 | 火柴人解说 Skill |
| 许可 | AGPL-3.0 | Apache-2.0 | Apache-2.0 | Apache-2.0 | MIT |
| 输入 | 自然语言 / 参考链接 | 参考视频 / 链接 | 描述 / 文章链接 | 一个主题 | 脚本/文章 |
| 渲染 | Remotion / HyperFrames（可选） | HTML/Studio | HyperFrames（Chromium+ffmpeg） | ComfyUI/API + ffmpeg | 视频模型 or 本地代码渲染 |
| 零 Key | ✅（免费素材+Piper+FFmpeg） | ❌ 基本要 Key | ✅（模板渲染免费） | ⚠️ 可用 Edge-TTS/直连 API | ⚠️ A 引擎要模型 |
| 最适合 | 纪录片式/长片/多语种/团队 | 爆款动效**重制** | 本地、模板化、可控 | 零门槛竖屏短视频 | 不露面解说 IP |

## 📚 与原文的核对

| 原文 | 核实 |
|---|---|
| 首个开源智能体视频生产系统 | ✅ 官方自称 The first open-source, agentic video production system |
| 59.4k / 6.2 万 Star | 现 **9.07 万星**，Fork 12.4k |
| AGPL-3.0 | ✅ |
| 内置 11 条流水线（解说、动画、数字人、预告片、拉片复刻、洗稿、字幕配音翻译、播客转视频、产品演示、纪录片、混合剪辑） | ✅ 官方表为 11 条：Animated Explainer、Animation、Avatar Spokesperson、Cinematic、Clip Factory、Documentary Montage、Hybrid、Localization & Dub、Podcast Repurpose、Screen Demo、Talking Head（原文「12 条」「短视频洗稿」是口语化表述） |
| 统一流程 调研→提案→脚本→分镜→素材→剪辑→合成，每阶段有 director skill，关键决策人工确认 | ✅ |
| 拉片复刻：给视频链接 → 拆解结构/节奏/场景/关键帧/风格 → 2–3 个差异化方案 + 工具路径 + 成本估算 | ✅ |
| 渲染前输出分镜表，标注试拍方案、提示词、成本 | ✅ |
| 零 API Key 可用：Pexels/Archive.org/NASA/维基百科/Unsplash 免费素材、Piper TTS、FFmpeg | ✅ 完全一致 |
| `git clone` + `make setup`；在 Claude Code/Cursor/Copilot/Windsurf/Codex 里下指令 | ✅ |
| 原文「100+ 工具、700+ 技能文件」 | 仓库确有 `tools/`、`skills/` 大规模组织，README 未在首页给出精确数字，可视为社区统计口径 |
| 原文第 14 条结尾「8、结尾建...」 | 原文此处被截断，无更多信息可用 |
