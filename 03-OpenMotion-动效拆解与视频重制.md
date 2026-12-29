# 03 · OpenMotion —— 把参考视频「一键拆解」再重制（开源版 Claude Motion / 剪映替代）

> 原文第 03 条只有两句话：「OpenMotion 的免费和一键拆解确实很香，GitHub 或作者安装包都能上手，适合想玩动效的同学试试。」
> 信息量极少，本篇已通过 GitHub、官方 README 与官网补全。

## 📌 一句话定位

**开源的 Agent 驱动动效视频工作台**：上传一条参考视频（或粘贴社交平台链接），让本地 AI 编程 Agent 把它的**镜头顺序、节奏、转场**拆出来（"拉片"），再用你自己的品牌素材和文案用 HTML 代码重做一遍，最后在 Studio 时间轴里微调并导出 MP4。

官方自述：*The open-source Claude Motion & CapCut alternative*。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/nexu-io/openmotion |
| 官网 | https://open-design.ai/motion/ |
| 云端版（免装环境） | https://open-design.ai/studio/motion |
| 桌面端（OpenDesign） | GitHub Releases 中的 `desktop-v*` 标签安装包（macOS 已签名公证 / Windows x64 安装版与便携版） |
| 中文说明 | 仓库 `docs/README.zh-CN.md` |
| 社区 | Discord / 飞书群 / X @OpenDesignHQ |
| 上游/姊妹项目 | OpenDesign（https://github.com/nexu-io/open-design ）、html-video（见 07 号文档）、OpenTV（见 12 号文档） |

## ⭐ 热度与许可（核实于 2026-12-24）

- **Star**：20,765（约 2.08 万）｜**Fork**：2,084｜2026 年新项目，每日仍有更新
- **License**：**Apache-2.0**（可商用、可二次开发）
- **作者/团队**：nexu-io（Open Design 团队）
- **Agent 支持**：22 个本地 Agent，官方点名 Claude Code、Codex、DSH、WorkBuddy 等（BYOA：Bring Your Own Agent）
- **模型支持**：BYOK（自带 Key），图像/视频/音乐/配音走你自己的服务商（README 举例：GPT Image、Seedance、Suno、ElevenLabs 等）
- **Motion.md**：项目提出的 Markdown 格式，用来**描述一条片子的镜头顺序、时间点和转场**，可作为「动效配方」分享与复用；官方称库内有 **300+ 份 Motion.md 指南**

## 🛠 核心功能与亮点

1. **参考视频一键拆解（最核心）**
   - 上传本地视频，或粘贴 YouTube / Reels / Shorts / TikTok 链接
   - Agent 自动分析：**镜头切分、每镜时长与节奏、转场类型、构图与动效风格**，生成一份 Motion.md 式的「拆解报告」
   - 再基于拆解结果用你的文案+品牌素材重建，而不是简单套模板
2. **HTML 写视频（Code-video）**
   - 每一帧都是 HTML/CSS/JS（动画能力来自浏览器渲染），Agent 生成缺失素材，Studio 里改时长，同一工程导出 MP4
3. **Studio 时间轴编辑器**
   - 可视化编辑镜头时间点、替换素材、调整转场，预览即所见
4. **品牌套件（Brand Kit）**
   - 上传 Logo、色板、字体，重制时自动套用，适合批量做同风格内容
5. **AI 素材生成**
   - 图像（如 GPT Image 系列）、视频片段（如 Seedance 系列）、配乐（Suno）、旁白（ElevenLabs 等）按需调用
6. **多种交付形态**
   - 网页云端 Studio、macOS/Windows 桌面端、ChatGPT Marketplace 插件、在 AI Agent 里通过 **Skills CLI + MCP** 调用、或本地源码自托管
7. **典型用例（官方 Showcase）**
   - 爆款视频「AI 复刻/改编」、产品发布 Demo、品牌片与动效、科普讲解、数据可视化、音乐视觉、数字人口播剪辑

## 📋 安装与使用步骤

### 路线 A：云端（零安装，最快看到效果）
1. 打开 https://open-design.ai/studio/motion
2. 新建项目 → 上传参考视频或粘贴链接 → 等拆解
3. 改文案/套品牌套件 → 预览 → 导出 MP4

### 路线 B：桌面 App（macOS / Windows）
1. 到 https://github.com/nexu-io/openmotion/releases → 找 `desktop-v*` 标签
2. macOS 下载签名公证的 `.dmg`；Windows 选 `OpenDesign-Setup-<ver>-win-x64.exe` 或 `Portable` 版
3. 安装后内置本地 Agent MCP 自动连接，登录 OpenDesign 账号即可用云端能力

### 路线 C：在 AI 编程 Agent 里用（BYOA）
```bash
# 用 Vercel Skills CLI 安装主 Skill（详见 docs/install.md）
npx skills add nexu-io/openmotion
# 然后在 Agent 里说：
# "Use OpenMotion to connect Cloud MCP, then help me make a video."
```
MCP 端点走 OAuth 2.1，不需要手动复制 Key；也支持让 Agent 直接读仓库的 `docs/install.md` 自行完成接入。

### 路线 D：本地跑源码（自托管）
```bash
# 要求：Git、Node.js 26.11.1（README 指定）
git clone https://github.com/nexu-io/openmotion.git
cd openmotion
npm ci
npm run build:studio
npm start
```
自托管/私有部署说明在 `deploy/README.md`；旧版 npm 全局安装方式已归档到 `docs/templates/legacy-npm-install.md`。

## 💻 系统与环境要求

| 场景 | 要求 |
|---|---|
| 云端 | 任意现代浏览器；账号 |
| 桌面端 | macOS（已签名公证）或 Windows 10/11 x64 |
| 源码运行 | Node.js **26.11.1**（README 指定；package.json 徽章标注 Node 22.18+ 为通用下限）、npm、Git |
| 渲染 | 浏览器内核（HTML→MP4）；本地渲染还需 ffmpeg（云端版免） |
| 模型 | BYOK：准备你所用图像/视频/音乐/语音服务的 API Key，或使用官方云订阅 |
| 硬件 | 本机不需要独显；重活都在云端模型与浏览器渲染 |

## 🎯 适用场景与目标用户

- **想快速复刻爆款动效**：知道「别人那条片子为什么好看」但说不清结构的人
- **品牌/营销运营**：同一模板换文案、换 Logo 批量出片
- **知识博主**：数据图表、产品讲解、口播剪辑
- **AI 尝鲜者**：已在用 Claude Code / Codex，想把「写代码的 Agent」变成「做视频的导演」

## ⚠️ 注意事项与限制

1. **项目非常新**：API/CLI/目录结构迭代快，命令以仓库最新 README 为准；老版本 npm 安装文档已归档，别照旧教程操作。
2. **强依赖 Agent 质量**：拆解与重制的效果和你在本地 Agent（Claude Code/Codex 等）的模型能力直接相关；模型弱则拆得糙。
3. **BYOK 有成本**：调用 GPT Image / Seedance / Suno / ElevenLabs 等会按量计费；做 30 秒成片可能花几毛到几美元。
4. **云端默认与开源要分清**：云端 Studio 与付费订阅是商业服务；开源的是代码（Apache-2.0），自己部署需要自备 Key 和部署能力。
5. **参考视频版权**：拿别人视频「拆解结构」学习没问题，但**照搬画面/素材/音乐**可能侵权，重制时请用自有素材与可商用音乐。
6. **人名/商标**：Claude Motion、CapCut、剪映等是他人商标，官方定位语只是类比。
7. 渲染质量取决于 Chromium 字体与系统字体，跨机器导出可能需统一字体。

## 📖 学习建议与进阶方向

1. **先读 Motion.md 概念**：理解「镜头顺序 / 时间点 / 转场」三要素，比学任何工具都重要。
2. **先拆后做**：拿 3 条你喜欢的 15 秒短片各拆一遍，对比拆解报告，训练自己的「结构感」。
3. **进阶**：
   - 把常用品牌动效沉淀成自己的 Motion.md / 模板库，团队复用
   - 用 MCP 接入自己的 Agent 工作流（批量脚本化出片）
   - 学一点 GSAP/CSS 动画（见 17 号 Animation Handbook），Agent 生成的 HTML 你就能手动救场
4. **同类对比**（详见 09 号文档）：CapCut/剪映（GUI 剪辑 + 模板）、Claude Motion（闭源云端）、OpenMontage（全流程智能体，偏长片/纪录片）、html-video（纯 HTML→MP4 引擎）、OpenTV（短刷/漫剧模板）。

## 📚 与原文的核对

- 原文「免费」→ ✅ 代码 Apache-2.0 免费；但**云端/模型调用有付费项**，需自备 API Key 才能完全免费本地跑（模型费用另算）。
- 原文「一键拆解」→ ✅ 即「参考视频 → 分镜结构 → 动效方案」的能力，官方叫 recreate / remake。
- 原文「GitHub 或作者安装包都能上手」→ ✅ 仓库、桌面端 Releases、云端 Studio、Agent Skill 四种入口均存在。
- 原文未提及：Apache-2.0、20.8k 星、Motion.md、22 个 Agent、Node 26.11.1 —— 已补全。
