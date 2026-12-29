# 23 · rea-video —— 把任何视频逐镜头拆开：拍的、AI 生成还是代码做的，再告诉你怎么复刻

## 📌 一句话定位

一个**面向 AI Agent 的视频逆向工具**：丢进去一条本地视频，Agent 逐镜头分析它是**实拍、AI 生成还是代码/3D 制作**，拆出镜头结构与制作方法，输出两份结果——给人看的 **报告（HTML/PDF）** 和给 AI 读的 **`VIDEO.md`**（一种分层开放格式，Agent 按需读取、省 token），并给出复刻方案。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/JuneYaooo/rea-video |
| 官网 | https://www.reavideo.ai/ |
| 输出格式规范 | https://videomd.github.io/videomd/ |
| 中文 README | 仓库 `i18n/README_zh.md`（另有日/韩/俄/西/葡/法/德/越/孟/土等 10+ 语言） |
| 评测榜 | https://reavideobench.org （用 17 条视频横评 GPT / Gemini / Claude 的拆解能力） |
| 社区 | Discord、微信群（见 README）、X `@yao_june12106` |

## ⭐ 热度与许可（核实于 2026-12-29）

- **Star**：**22,611** ｜ **Fork**：3,141 ｜ 主语言：**Python**
- **License**：**Apache-2.0** ✅
- **创建**：2026-10-29 ｜ **最后 push**：2026-12-28（非常活跃）｜ 最新 Release：**v0.1.0**（2026-11-11）｜ 曾登 Trendshift
- **⛔ 官方防骗声明**：作者明确表示**没有发行也不会发行任何加密货币代币**，任何借项目名义的代币都与其无关

## 🛠 核心功能与亮点

### 1️⃣ 逐镜头判断「怎么做的」
- 每个镜头判定为：**实拍（filmed）/ AI 生成（AI-generated）/ 代码制作（coded）**（以及 3D 等细分结论）
- 官方演示案例：左边一条 TikTok 实拍广告 vs 右边某 AI 复刻版，工具给出「左边全是实拍：1 个场景 2 个机位；右边全程 AI：3 代模型、8 个镜头」
- 如果配了支持看视频的模型（**Gemini 或豆包**，给 Agent 端点与 Key），实拍/AI/3D 判断更准，并能为每个镜头**反推 prompt**

### 2️⃣ 两种输出，各有读者
| 输出 | 给谁 | 特点 |
|---|---|---|
| `report.html` / PDF | 人 | 结构清晰、易读易学，讲清视频怎么做出来、怎么重做 |
| **`VIDEO.md`** | AI | 分层结构，Agent 只读回答问题需要的那层，**更省 token**；格式开放（videomd.github.io） |

### 3️⃣ 不配模型也能跑
- 不接视频模型也能用；如果你的 Agent 能看图，它会自己核对不确定的镜头

### 4️⃣ 一次安装，多 Agent 可用
- 支持 Claude Code、Codex、Antigravity 等（通过插件市场或通用 marketplace.json）

## 📋 安装与使用步骤

### 路线 A：一句话让 Agent 自己装（官方 Quick Start）
在 Claude Code / Codex 或任何能执行命令的 Agent 里说：
```text
Install https://github.com/JuneYaooo/rea-video, then break down this video: /path/to/video.mp4
```
Agent 会安装 CLI、学习工作流并完成拆解。**你需要：ffmpeg + Python 3.10+**。

### 路线 B：作为 Agent 插件安装
```bash
# Codex
codex plugin marketplace add JuneYaooo/rea-video
codex plugin add rea-video@rea-video

# Claude Code
claude plugin marketplace add JuneYaooo/rea-video
claude plugin install rea-video@rea-video

# Antigravity
npx skills add JuneYaooo/rea-video -g -a antigravity -y
```

### 路线 C：接视频模型提高精度（可选）
- 把 Gemini 或豆包的 endpoint + API key 给 Agent
- 好处：实拍/AI/3D 判断更准 + 每个镜头有反推 prompt
- 不接也能跑

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| 运行环境 | **Python ≥ 3.10** + **ffmpeg** |
| Agent | Claude Code、Codex 或其他可执行命令的 Agent |
| 可选模型 | Gemini 或豆包（视频理解），需自备 Key |
| 输入 | 本地视频文件（`/path/to/video.mp4`） |

## 🎯 适用场景与目标用户

- **做「拉片/拆片」的创作者**：想知道爆款视频是实拍还是 AI、几镜头、怎么剪的
- **二创作者**：先分析再复刻，降低「凭感觉学」的成本
- **AI 视频学习者**：用 17 条基准视频对比不同模型的拆解能力（ReaVideo Bench）
- **做竞品/广告分析**：把对手广告拆成结构化 VIDEO.md 存档
- **Agent 工作流搭建者**：把 rea-video 当「分析前置环节」，再接 Hypit/OpenMontage 去生产

## ⚠️ 注意事项与限制

1. **反推 prompt 需要视频模型**：不接 Gemini/豆包时，逐镜头 prompt 这一项会弱化或缺失（依赖 Agent 自己看图判断）。
2. **分析结论不是 100% 确定**：工具会做判断，存在误判可能；重要决策请人工复核（官方也把不确定镜头交给 Agent 再看）。
3. **这只是一个分析工具，不负责生成**：要复刻请配合 **21 号 Hypit**、**09 号 OpenMontage**、**18/26 号**等生产工具。
4. **防骗**：仓库置顶声明无加密代币，遇到同名代币/空投都是诈骗。
5. **视频版权与隐私**：拆解别人视频用于学习可以，直接搬运成片有版权与平台判重风险；不要把私密视频交给第三方模型。
6. **版本还早期**（v0.1.0），CLI 参数与输出格式可能变动；以仓库 README 为准。

## 📖 学习建议与进阶方向

1. **第一天**：拿一条 15–30 秒竖屏广告跑一次，只看 `report.html`，建立「镜头 → 类型 → 做法」的阅读习惯。
2. **第二天**：打开 `VIDEO.md`，看它分层格式；再给 Agent 配个 Gemini/豆包 Key 跑同一条，对比反推 prompt 的差别。
3. **第三天**：把拆解结果当输入，交给 **21 号 Hypit** 或 **09 号 OpenMontage** 做你自己的版本。
4. **延伸**：
   - 输出格式 `VIDEO.md` 规范：videomd.github.io/videomd/
   - 模型横向评测：reavideobench.org
   - 同类「拆解 + 复刻」：**21 号 Hypit**（直接产出可跑 workflow）、**09 号 OpenMontage** 的「拉片复刻」流水线、**03 号 OpenMotion**（动效拆解）

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| 「项目地址 github.com/JuneYaooo/rea-video，免费开源工具」 | ✅ 仓库属实，**Apache-2.0**，★22,611，Fork 3,141，Python，v0.1.0（2026-11-11），仍在高频更新 |
| 「支持本地视频分析，把视频丢进去就能自动拆镜头」 | ✅ 逐镜头拆解，输出 `report.html`/PDF + `VIDEO.md` |
| 「判实拍/AI/代码动效」 | ✅ 判定实拍 / AI 生成 / 代码制作（coded）；配 Gemini 或豆包等视频模型时更准 |
| 「还能反推 prompt 和复刻方案」 | ✅ 需接视频模型（给 endpoint + key）后为每个镜头反推 prompt；不接时依赖 Agent 看图判断，能力较弱 |
| （原文未提环境与防骗） | ✅ 补全：需 Python 3.10+ 与 ffmpeg；作者声明无加密货币代币 |
