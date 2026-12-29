# 07 · html-video —— 用 HTML 写代码就能生成视频（HyperFrames 驱动的轻量剪辑替代）

## 📌 一句话定位

给**本地 AI 编程 Agent** 加一层「视频元层」：你描述一个视频、或贴一篇文章链接/仓库，Agent 挑模板、排分镜、逐帧生成**自包含的 HTML 动画**，再用无头 Chromium + ffmpeg 在**你自己的电脑上**渲染成真正的 MP4。定位是传统剪辑软件的轻量替代方案，主打知识博主快速产出教学视频。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/nexu-io/html-video |
| 团队 | Open Design（https://open-design.ai ），姊妹项目：OpenMotion（03 号）、OpenTV（12 号）、Open Design 设计工作台 |
| 核心渲染引擎 | **HyperFrames**：https://github.com/heygen-com/hyperframes （★ 112,923，Apache-2.0，HTML/CSS/GSAP + agent-skill 驱动，写 HTML 渲染 MP4） |
| 中文 README | 仓库 `README.zh-CN.md` |
| 云端免安装版 | https://open-design.ai/studio/motion （同团队托管版） |

## ⭐ 热度与许可（核实于 2026-12-24）

- **Star**：5,051 ｜ **Fork**：621 ｜ 创建于 2026 年，活跃更新
- **License**：**Apache-2.0**（可商用、无按次渲染费、无供应商锁定）
- **规模数字（官方徽章）**：**21 个模板**、**14 个 Agent 后端**（原文说「6 类 CodeAgent CLI」，是较早版本的数据）
- **渲染费**：**$0**，本地渲染；只有可选 AI 配乐/配音会走 MiniMax 付费 API

## 🛠 核心功能与亮点

1. **HTML → MP4，本地渲染**
   - 默认引擎 HyperFrames：HTML + CSS + GSAP 写动画；**无头 Chromium 逐帧录制** → ffmpeg（libx264）编码成 MP4
   - 无云渲染、无按条收费；引擎可插拔（架构上支持换引擎，如 Remotion 等）
2. **21 个现成模板**（每个都是真实动画的单文件 HTML，不是静态样机）
   - 例：NYT 风数据图表 `frame-data-chart-nyt`、故障故障字 `frame-glitch-title`、液体背景 Hero、漏光电影感、打字机光标特效、Logo 片尾……
   - 还有多场景产品宣传、动态字体、瑞士网格/Vignelli 数据卡、决策树讲解、Takram 有机动效、暖颗粒杂志风等
3. **打通 14 个本地编码 Agent 后端**
   - Open Design (Vela)、Windsurf CLI、Trae CLI、Claude Code、Cursor Agent、Codex CLI、Gemini CLI、Grok Build、Qwen Code、OpenCode、GitHub Copilot CLI、Aider、Hermes……以及 Anthropic API
   - 自动在 `PATH` 中探测，在 Studio 顶栏切换
4. **从链接/仓库/提示词生成**
   - 粘贴文章链接或 GitHub 仓库 → Studio 服务端抓取内容 → Agent 读材料、判断镜头数、写逐帧 HTML
   - Agent 本身是本地 CLI、无网络权限，抓取由 Studio 服务端完成
5. **内容图（content-graph）+ 逐帧 HTML**
   - 多帧中间表示：节点（实体/数据/文字）+ 边（顺序/因果）；每个节点落成一个 `index.html`
   - 单帧视频走快路径：一模板一 HTML 直接渲染
6. **可选 AI 配乐 + 配音（MiniMax）**
   - 设置 → Audio 填 MiniMax Key → 项目 Soundtrack 面板：描述情绪生成纯音乐；输入文稿生成 TTS 旁白
   - 用 ffmpeg 混入 MP4（音乐自动在旁白下压低、可淡入淡出）；不填 Key 其他功能照常
7. **Studio 可视化**
   - 选模板 → 和 Agent 对话 → 逐帧改文案 → 加配乐 → 导出 MP4

## 📋 安装与使用步骤

### 前置依赖
| 依赖 | 最低 | 检查 |
|---|---|---|
| Node.js | **20+** | `node --version` |
| pnpm | **9+** | `pnpm --version` |
| ffmpeg | 任意较新版本 | `ffmpeg -version` |
| Chromium（或 Playwright 浏览器） | — | `npx playwright install chromium` |

```bash
# 安装 Playwright 的 Chromium（系统没有 Chromium 时）
npx playwright install chromium
```
macOS 装 ffmpeg：`brew install ffmpeg`；pnpm：`npm i -g pnpm` 或 `corepack enable`。

### 安装并启动 Studio
```bash
git clone https://github.com/nexu-io/html-video.git
cd html-video
pnpm install
pnpm -r build
node packages/cli/dist/bin.js studio     # 启动 Studio：http://127.0.0.1:3071
```

### 在 Studio 里出片
1. 浏览器打开 `http://127.0.0.1:3071`
2. 选一个模板；或者直接「描述一个视频」/「粘贴文章链接」
3. 与 Agent 对话：让它填内容 → 逐帧改文字 → 加 Soundtrack（可选）
4. 点导出 → 本地渲染 MP4

### 常用 CLI
```bash
node packages/cli/dist/bin.js doctor                              # 检测已安装的 Agent 与渲染引擎
node packages/cli/dist/bin.js search-templates --intent "github stars race" --top 3
```
> 原文提到的 `npm run dev` 是早期脚本；当前版本用上面 `pnpm` + CLI `studio` 的流程，以仓库 README 为准。

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| 系统 | macOS / Linux / Windows（需有可用的 Node 与 Chromium） |
| Node | **20+** ｜ pnpm **9+** |
| 渲染 | ffmpeg + Chromium（Playwright 版即可） |
| 硬件 | 普通笔记本即可；渲染是 CPU 密集（逐帧截图），长视频较慢 |
| Agent | 至少安装一个被支持的 CLI（Claude Code / Codex / Cursor / Gemini CLI 等） |
| 可选 | MiniMax API Key（配乐/配音）、Anthropic API Key（直接用 API 而不装 CLI） |
| 云端替代 | 不想装环境：Open Design 云端 Studio（浏览器直接用） |

## 🎯 适用场景与目标用户

- **知识博主**：把文章/资料变成 1–3 分钟讲解视频，改字改数据只需让 Agent 改 HTML 再重渲染
- **开发者布道 / 开源项目发布**：仓库 → 发布短片
- **数据新闻 / 数据可视化短视频**：NYT 风图表模板
- **不想学剪辑软件**：宁可写代码/跟 Agent 说话的人

## ⚠️ 注意事项与限制

1. **渲染速度**：无头浏览器逐帧截图 + ffmpeg 编码，**几分钟的视频可能要渲染较久**；复杂动画更慢。重渲染是常态，所以文案最好在渲染前定稿。
2. **复杂动效需要手工调**：模板之外的定制动画，本质是在写 HTML/CSS/GSAP，Agent 写不好时要自己上手（建议配合 17 号 Animation Handbook）。
3. **字体依赖**：HTML 渲染依赖本机字体，跨机器导出需统一字体或内嵌 Web Font，否则排版会变。
4. **MiniMax 是付费项**：不填 Key 就没有 AI 配乐/旁白，其余照常。
5. **素材版权**：模板里的图片仅作演示；替换为你自有或可商用素材再发布。
6. **14 个 Agent 都要自己装好**：Studio 只是在 PATH 里探测并调用；Agent 自身需已登录可用。
7. **项目迭代快**：CLI 路径、启动命令、模板数量变化频繁，以 README 为准（`doctor` 可自检）。
8. **和 OpenMotion 的关系**：同团队，OpenMotion 偏「参考视频拆解重制 + 品牌套件 + 云端」，html-video 偏「纯本地、模板+链接→视频的元层」，二选一即可，想都玩可共用同一套 Agent。

## 📖 学习建议与进阶方向

1. **第一天**：跑通 Studio → 选 1 个模板 → 改文字 → 导出 MP4。
2. **第二天**：贴一篇自己的文章链接 → 看 Agent 如何拆镜头、生成 content-graph。
3. **进阶**：
   - 学 GSAP 基础（gsap-core / gsap-timeline 技能 + 17 号手册），自己改模板动画
   - 写自己的模板（单文件 HTML + CSS/GSAP 时间轴），放进模板库复用
   - 接 MiniMax 做配乐+旁白，或导出后用 11 号 VoiceStudio 配音、06 号 Skill 做火柴人素材
   - 对比：Remotion（React 写视频，需写 JSX/TSX，适合开发者工程化）、HyperFrames（HTML/GSAP，Agent 友好）、CapCut/剪映（GUI，快但不可编程）、OpenMontage（全流程智能体）。

## 📚 与原文的核对

| 原文 | 核实 |
|---|---|
| 开源工具，用 HTML 写代码生成视频，定位传统剪辑轻量替代 | ✅ Apache-2.0 |
| 基于 HyperFrames 框架 | ✅ 官方为默认渲染引擎，且架构支持可插拔引擎 |
| 内置 20 多种视频模板 | ✅ 官方 21 个模板 |
| 横屏竖屏多比例 | ✅ 模板支持横屏/竖屏等比例 |
| 打通 6 类 CodeAgent CLI | ⚠️ 现已扩到 **14 个 Agent 后端**（Claude Code、Codex、Cursor、Gemini CLI、Copilot CLI 等） |
| 可调用 MiniMax 一键生成配音配乐 | ✅ 设置 → Audio 填 MiniMax Key，Soundtrack 面板生成纯音乐 + TTS 旁白 |
| 面向知识博主快速产教学视频 | ✅ |
| 终端流程 npm run dev 启动到生成 mp4 | ⚠️ 当前是 `pnpm install && pnpm -r build && node packages/cli/dist/bin.js studio`；`npm run dev` 属旧流程 |
