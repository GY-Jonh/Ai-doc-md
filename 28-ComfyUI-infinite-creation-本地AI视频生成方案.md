# 28 · ComfyUI + infinite-creation —— 本地免费生成「任意时长」AI 漫剧/短剧的国产全流程工作台

## 📌 一句话定位

**infinite-creation**（`SwotAtmk/infinite-creation`）是一个搭在 **ComfyUI** 之上的中文「AI 视频工作室」：Agent 无限创作（小说/剧本 → 分镜 → 素材 → 合成**任意时长长视频**，走本地 ComfyUI）+ 无限·秩影（纯代码渲染的「代码电影」，66 套风格模板，**不需要 ComfyUI**）。原文「显卡 8G 以上、内存 32G 以上」需要修正：**官方要求最低 12G+ 显存**，8G 尚未适配。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/SwotAtmk/infinite-creation |
| 官网（README 标注 homepage） | http://tx3247.t.taoxiangyoushu.com/infinite-creation |
| README 中文/英文 | 仓库 `README.md`（中）与 `README_EN.md`（英） |
| 前置框架 | **ComfyUI**（必须先装好并跑通仓库里的 `comfyui_original_workflows/`） |
| 云端算力方案 | RunningHub（低配显卡可切云端） |
| AMD 专用方案 | 社区 `happymy/MinimaxH3-7900xtx`（README 的 plan3） |
| 赞助/关联站点 | 淘项有术（README 顶部有赞助商链接） |

## ⭐ 热度与许可（核实于 2026-12-29）

- **Star**：**542** ｜ **Fork**：120 ｜ 主语言：**JavaScript**
- **License**：**PolyForm-NC 1.0.0**（⚠️ **不是 OSI 开源协议**，source-available：非商业用途可用，**商业使用需向作者申请授权**）
- **创建**：2026-09-09 ｜ **最后 push**：2026-12-28（非常活跃，几乎每天更新）
- 版本迭代快，原文自己也提醒「以官方 README 为准」

## 🛠 核心功能与亮点

### 1️⃣ 两个工作台，各管一条路线

| 工作台 | 做什么 | 是否依赖 ComfyUI |
|---|---|---|
| **Agent 无限创作** | 输入小说/剧本/大纲 → 自动拆解分镜、生成画面素材、合成**任意时长**长视频 | ✅ 必须 |
| **无限·秩影** | 「代码电影」：用代码渲染，内置 **66 套风格模板** | ❌ 不需要 |

### 2️⃣ 本地模型链路（README 口径）
- **图像**：**Qwen-Image 2.1**
- **视频 / 配音**：**MiniMax H3**
- 硬件门槛：**最低 12G+ 显存**（作者明确说 8G 显存尚未适配）；**内存推荐 32GB+**
- 低配可一键切换到 **RunningHub** 云端执行

### 3️⃣ 典型用途（README 场景）
- 漫剧 / 短剧 / 小说改编长视频
- 搞笑视频、跳舞视频的**结构复刻**
- 参考图生视频、文案生视频

## 📋 安装与使用步骤

> ⚠️ 顺序很重要：**先装 ComfyUI 并验证工作流能跑，再装 infinite-creation**。下文命令为 README 提供的标准流程。

### 步骤 0 · 前置
- 装好 **ComfyUI**（单独安装，能正常出图/出视频）
- 装 **Node.js ≥ 22**、**pnpm ≥ 9**、**Bun**、**ffmpeg**
- 按 README 在 ComfyUI 中跑通 `comfyui_original_workflows/` 里的原始工作流

### 步骤 1 · 拉取并构建
```bash
git clone https://github.com/SwotAtmk/infinite-creation.git
cd infinite-creation

pnpm install
pnpm build
pnpm run install:skills      # 可选：安装内置 Agent Skills
```

### 步骤 2 · 启动
```bash
pnpm run dev
# 浏览器打开 http://127.0.0.1:4600
```
生产模式：
```bash
./start-studio-prod.sh --builder
```

### 步骤 3 · 新建项目
1. 选工作台：**Agent 无限创作**（走本地 ComfyUI）或 **无限·秩影**（代码电影，免 ComfyUI）
2. 导入参考图 / 文案 / 小说
3. 让工具自动生成素材、拆解分镜、合成成片
4. 显存不足或无本地环境时，切 RunningHub 云端执行

### AMD 显卡路线
- 按 README 的 **plan3** 搭配 `happymy/MinimaxH3-7900xtx`（社区适配的 MiniMax H3 7900XTX 方案）

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| 运行指针 | Node.js **≥ 22**、pnpm **≥ 9**、**Bun**、**ffmpeg**（在 PATH） |
| 前置框架 | **ComfyUI**（Agent 无限创作路线必需） |
| 显存 | **最低 12G+**（8G 未适配）；推荐 16G 以上更稳 |
| 内存 | **32GB+** |
| GPU 厂商 | NVIDIA 优先；AMD 走 plan3 社区方案；纯 Mac/核显请走 RunningHub 云端 |
| 磁盘 | 需放下 Qwen-Image 2.1 + MiniMax H3 全套权重（几十 GB 级，注意预留） |

## 🎯 适用场景与目标用户

- **想做漫剧 / 短剧 / 小说改编长视频**：一次生成任意时长，不用一镜一镜手搓
- **复刻别人爆款结构**：搞笑视频、跳舞视频的结构模仿
- **已有 ComfyUI 环境**、想加一层「Agent 全流程」的年玩家
- **显存 8G 的老卡用户**：不推荐本地硬跑，先用 RunningHub 云端
- **纯商业闭源分发**：⚠️ 先看许可（PolyForm-NC，商业需授权）

## ⚠️ 注意事项与限制

1. **许可不是开源协议**：**PolyForm-NC 1.0.0**，仅限非商业用途，商业使用必须联系作者授权——原文写「本地免费生成 AI 视频」容易让人误以为是普通开源项目。
2. **显存门槛原文写低了**：原文「显卡 8G 以上」，官方 README 写 **最低 12G+ 显存**，并明确 **8G 尚未适配**（作者在更新里说明）。
3. **必须先装 ComfyUI**：infinite-creation 不是自带推理框架，它依赖 ComfyUI 执行工作流；「无限·秩影」代码电影路线才不需要 ComfyUI。
4. **内存 32G+ 属实**，但原文没提 CPU/磁盘要求，实际还要预留几十 GB 给模型权重。
5. **版本极快**：2026-09-09 才创建，最后 push 2026-12-28，API/启动脚本/工作流目录都可能在变；按固定 commit 使用更稳。
6. **项目带赞助商链接**（淘项有术），官网域名也挂在该站点下；别把 homepage 当独立官方站。
7. **AMD/纯 Mac 用户**：AMD 只能按 plan3 社区方案，Mac 基本无解（除非走云端）。

## 📖 学习建议与进阶方向

1. **第一天**：先单独装 ComfyUI + 跑通 `comfyui_original_workflows/`；再 `pnpm install && pnpm build && pnpm run dev`，看到 127.0.0.1:4600 界面。
2. **第二天**：先用「无限·秩影」做一条代码电影（免 ComfyUI，快速感受流程），再用「Agent 无限创作」跑一条 30 秒短剧。
3. **第三天**：读 README 的模型清单与工作流目录，把 Qwen-Image 2.1 / MiniMax H3 权重换成本地已有版本；对比 RunningHub 云端出片质量与耗时。
4. **延伸**：
   - 同样跑 **MiniMax H3**、想要轻量 CLI/CUDA 推理（~3GB 显存流式）：**27 号 Tela**
   - 想对比 ncnn-vulkan 本地路线的 H3：**15 号 h3-ncnn-vulkan**
   - 想要带工作室界面 + 8GB 显存起跑 H3：**24 号 FreeVideo**
   - 想从爆款视频反推结构再复刻：**21 号 Hypit**、**23 号 rea-video**
   - 运镜/分镜写词：**30 号 板野马戏提示词**

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| 「核心是 ComfyUI + infinite-creation 两个开源项目搭配，本地免费生成 AI 视频」 | ⚠️ 项目真实存在（`SwotAtmk/infinite-creation`，★542），但许可为 **PolyForm-NC 1.0.0**（非 OSI 开源，商业需授权），「免费」仅指非商业用途 |
| 「配置要求显卡 8G 以上、内存 32G 以上」 | ❌ 显存写低了：README 要求 **最低 12G+ 显存**，并注明 **8G 未适配**；内存 **32GB+** 属实 |
| 「在 GitHub 搜索 infinite-creation，克隆或下载到本地」 | ✅ 仓库 `SwotAtmk/infinite-creation`（同名仓库有多个，认准此 owner） |
| 「安装 ComfyUI 作为运行框架，把 infinite-creation 接入」 | ✅ 路线正确：必须**先装 ComfyUI 并跑通 `comfyui_original_workflows/`**；另外还有免 ComfyUI 的「无限·秩影」代码电影路线 |
| 「启动后新建项目，导入参考图或文案，让工具自动生成素材、分镜，最后合成视频」 | ✅ 与 README 的「Agent 无限创作」流程一致；实际启动是 `pnpm install → pnpm build → pnpm run dev`，访问 `http://127.0.0.1:4600` |
| 「用来做漫剧、短剧、搞笑视频复刻、跳舞视频复刻」 | ✅ README 场景覆盖漫剧/短剧/搞笑与跳舞结构复刻 |
| （原文未提） | ✅ 补全：需 Node ≥ 22 / pnpm ≥ 9 / Bun / ffmpeg；本地模型 Qwen-Image 2.1 图像 + MiniMax H3 视频/配音；低配可切 RunningHub 云端；AMD 走 `happymy/MinimaxH3-7900xtx`（plan3） |
