# 22 · Generative-Media-Skills —— 依托 MuAPI 的 AI Agent 多模态生成技能包

## 📌 一句话定位

SamurAIGPT 出品的 **Agent 技能包 + Schema 驱动的媒体生成工具集**：让 Claude Code、Cursor、Gemini CLI、OpenCode 等 Agent 通过一条 `muapi-cli` 调用 **100+ 图像/视频/音频模型**（Midjourney、Flux、Seedance、Kling、Veo、Suno…），附 41 个现成工作流配方、专家库和 MCP Server——但**底层要 MuAPI 的 API Key/额度**。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/SamurAIGPT/Generative-Media-Skills |
| 底层 CLI | https://github.com/SamurAIGPT/muapi-cli |
| 平台（需注册/计费） | https://muapi.ai （官方称一个 API 接 250+ 生成模型） |
| 作者主页 | https://github.com/SamurAIGPT |
| 仓库内文档 | `core/media/SKILL.md`、`/library`（专家库）、`/library/motion/seedance-2/` 等、`.opencode/skills/` 下的 SKILL 示例 |

## ⭐ 热度与许可（核实于 2026-12-29）

- **Star**：**93** ｜ **Fork**：13 ｜ 主语言：**Shell**
- **License**：**MIT** ✅（代码/技能文档）
- **创建**：2026-09-29 ｜ **最后 push**：**2026-09-29**（创建后未再更新，属早期仓库）
- **Release**：无已发布 Release
- ⚠️ **原文号称「3826 Stars / 433 Forks」与实测严重不符**（见文末核对表）

## 🛠 核心功能与亮点

### 1️⃣ 能力面（官方 README）
- **100+ 模型一键接入**：Midjourney v7、Flux Kontext、Seedance 2.0、Kling 3.0、Veo3 等，图像/视频/音频/编辑都走同一个 CLI
- **CLI 驱动核心**：所有原语委托给 `muapi-cli`（npm 包），不用自己 curl 和解析 JSON
- **本地文件上传**：自动把本地图片/视频/人脸/音频上传到 CDN 再处理
- **Schema 驱动**：`core/media/SKILL.md` 用 schema 描述生成原语，Agent 按 schema 拼参数

### 2️⃣ 专家库 + 41 个工作流配方
- **Expert Library（`/library`）**：把摄影、原子设计、品牌逻辑等专业知识写成技能，如 `Seedance 2` 电影级视频生成（文生视频/图生视频/视频续写，原生音频）、`AI Clipping`（长视频 → 竖屏切片排序）
- **Recipe Pack**：**41 个**由 LLM 编排的端到端配方（如「人物照片 → 3D 手办」「产品图 → 电影感广告」「音乐视频」「无人机视角」等），按输出类型分组：Motion/Video 16 个等

### 3️⃣ MCP Server
```bash
muapi mcp serve
```
把 **19 个工具**直接暴露给 Claude Desktop、Cursor 或任何兼容 MCP 的 Agent。

### 4️⃣ 适配的 Agent（官方标题）
Claude Code、Cursor、Gemini CLI、OpenCode；README 也有 `.opencode/skills/` 示例（如 Logo Creator）。

## 📋 安装与使用步骤

### 1. 准备 MuAPI 账号与 Key
- 到 https://muapi.ai 注册并获取 API Key（生成按量计费，**不是免费无限**）

### 2. 安装 CLI 与技能
```bash
# CLI（npm 包）
npm install -g muapi-cli
# 配置 Key（以 CLI 当前文档为准，一般为环境变量 MUAPI_API_KEY）
export MUAPI_API_KEY="你的key"

# 把技能放进你的 Agent（按官方 README Quick Start 操作；也可直接 clone 仓库读 core/media/SKILL.md）
git clone https://github.com/SamurAIGPT/Generative-Media-Skills.git
```
> README 的 Quick Start 以 `muapi-cli` 为主，具体环境变量名/登录命令以 `muapi-cli` 仓库为准。

### 3. 用起来
```bash
# 示例思路（具体子命令以 muapi-cli --help 为准）
muapi --help
muapi mcp serve          # 暴露 19 个 MCP 工具
```
或在 Agent 里直接说：「用 Generative-Media-Skills 的 Product Video Ad Maker 配方，把这张产品图做成 10 秒广告。」

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| Runtime | Node.js（`muapi-cli` 是 npm 包）+ Bash |
| 账号 | **MuAPI API Key**（必需，付费/额度制） |
| 系统 | macOS / Linux / Windows（WSL 或原生视 CLI 支持） |
| Agent | Claude Code、Cursor、Gemini CLI、OpenCode、Claude Desktop（MCP） |

## 🎯 适用场景与目标用户

- **想用一个 API 横向试多个模型**的人（Flux / Midjourney / Seedance / Kling / Veo / Suno）
- **Agent 开发者**：需要把「生成图片/视频/音乐」做成 Agent 可调用的原语或 MCP 工具
- **做短视频/广告/口播素材**的创作者：想套官方 41 个配方直接出片
- **不想自建 GPU** 的团队：按量调用云端模型

## ⚠️ 注意事项与限制

1. **不是免费工具**：所有生成都走 MuAPI 云端并计费；原文没说收费，这是最大误解点。
2. **数据高度不准**：原文「3826 Stars / 433 Forks」→ 实测 **★93 / Fork 13**；「3705 个项目库」在 README 里找不到对应数字（实际是 **100+ 模型 + 41 个配方 + Expert Library**）；原文「MFC 协议」应为 **MCP**。
3. **仓库 2026-09-29 建后未更新**：模型列表、定价、CLI 版本可能已落后，以 `muapi-cli` 与 muapi.ai 最新文档为准。
4. **底层调用第三方云服务**：生成内容的版权/审核、数据隐私遵循 MuAPI 与各模型厂商条款；不要把敏感素材上传。
5. **技能文档与 CLI 版本耦合**：Schema 变化时旧配方可能失灵，跑不通先看 `muapi-cli` 版本。
6. **它更像 MuAPI 的官方推广仓库**：README 大量链接指向 SamurAIGPT/Anil-matcha 的周边 SDK 仓库，选型时可对比其他方案（如本套文档的 09/26/18）。

## 📖 学习建议与进阶方向

1. **先验证钱包**：注册 MuAPI 拿小额度，只跑一个最简单的图像生成，确认 CLI + Key 通。
2. **读 Schema**：打开 `core/media/SKILL.md`，学它怎么把「模型参数」写成 Agent 可读的 schema——这套写法可复用到你自己的 Skill。
3. **试一个配方**：从 Recipe Pack 挑「Product Showcase Video」跑通端到端。
4. **延伸对比**：
   - 想**零 API 费**本地生成：**24 号 FreeVideo**、**27 号 Tela**、**28 号 infinite-creation**、**15 号 h3-ncnn-vulkan**
   - 想**代码驱动、可改源码**的宣传片：**18 号 Cinetic**、**26 号 video-shotcraft**
   - 想**从调研到成片整条流水线**：**09 号 OpenMontage**
   - 想**拆解/复刻爆款**：**21 号 Hypit**、**23 号 rea-video**

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| 「AI 视频生成工具箱 Generative-Media-Skills，GitHub 地址 github.com/SamurAlGPT/Generative-Media-Skills」 | ⚠️ 仓库真实存在，但 owner 是 **SamurAIGPT**（大写 I，不是小写 l）；全名 `SamurAIGPT/Generative-Media-Skills` |
| 「当前 3826 Stars / 433 Forks」 | ❌ 实测 **★93 / Fork 13**；仓库创建于 2026-09-29，之后未更新 |
| 「支持 Flux/Midjourney 高质量文生图，含 3705 个项目库，MFC 协议无缝对接」 | ⚠️ 支持 Flux/Midjourney 等 **100+ 模型**属实；「3705 个项目库」未在 README 找到（实为 Expert Library + 41 个配方）；「MFC」应为 **MCP**（`muapi mcp serve` 暴露 19 个工具） |
| 「集成 Suno 音乐与语音合成能力，兼容 Claude/Gemini 架构」 | ⚠️ 有音频/音乐类模型与周边 `suno-api` 仓库，但生成全部经 **MuAPI 云端 API**（需 Key、计费）；不是自带模型的本地工具 |
| 「原生支持 Claude Code/Cursor，适配 Gemini；统一 API 调度 Kling 等模型」 | ✅ 适配 Claude Code/Cursor/Gemini CLI/OpenCode；统一走 `muapi-cli` 调度 100+ 模型（含 Kling、Seedance、Veo 等） |
| 「开源驱动、免费」 | ⚠️ 技能仓库本身 MIT，但**使用需付费 API**；原文未提计费 |
