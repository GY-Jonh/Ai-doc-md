# 12 · GitHub 周报四工具 —— Humanoit / 3D Model Anything / OpenTV / 「改字不重抽」宣传片工具

> 原第 12 条是一期「本周 GitHub 超神项目」的合集，提到 4 个工具：**Humanoit**（网页 3D 捏人做衣服）、**手机拍房间转 3D 模型改布景**、**改字不用整条重抽的宣传片工具**、**OpenTV**（210+ 套模板的短剧软件）。
> 前 3 个里 2 个已核实到官方仓库；第 3 个原文信息太少，**未能唯一锁定**，本篇如实标注并给出最可能的候选。

## ⚡ 一览

| 原文描述 | 对应项目 | 核实结果 |
|---|---|---|
| 打开网页就能 3D 捏人做衣服 | **Humanoit** — `azakhary/humanoit` | ✅ ★ 7,248，MIT，humanoit.dev |
| 手机拍房间直接转 3D 模型改布景 | **3D Model Anything** — `wesbos/3d-model-anything` | ✅ ★ 3,707，iPhone LiDAR + Agent → Three.js 可编辑房间 |
| 改字不用整条重抽的宣传片工具 | 未唯一锁定（见文末「待确认」） | ⚠️ 见第 3 节候选 |
| 自带 210 多套模板的短剧软件 | **OpenTV** — `nexu-io/opentv` | ✅ ★ 2,362，Apache-2.0，210+ 模板 |

---

## 一、Humanoit —— 在浏览器里捏人、梳毛、做衣服

### 📌 定位与地址
- 「**Shape, dress and animate 3D characters in your browser**」：把 MetaHuman Creator 的身体/面部控制、Ornatrix 的毛发梳理、Marvelous Designer 的版型+布料模拟，三件事塞进一个**开源网页编辑器**；一个角色、一个工程、一个编辑器，不用在多个软件之间倒文件。
- GitHub：https://github.com/azakhary/humanoit ｜ 官网/在线编辑器：https://humanoit.dev ｜ 作者：Avetis Zakharyan（@azakhary，一人开发，赞助页 humanoit.dev/donate，有中文文档 `docs/zh-CN.md`）
- ★ **7,248** ｜ Fork 1,068 ｜ **MIT**（代码）｜ 2026-12-15 创建，一周左右冲上热榜（非常新）

### 🛠 核心功能
- **角色身体/面部**：MetaHuman 级别的参数化捏脸捏身（Body → Params，身高可锁定，改比例自动适配）
- **眼球与表情**：虹膜/睫毛/反光细节、**眼球跟随鼠标**等运动编辑器
- **毛发（Grooming）**：**逐绺（strand-based）**梳理、剪裁、卷曲
- **服装**：画 2D 版型 → 缝合衣片 → **布料模拟**（走 Companion 本地求解器）→ 转身再改比例看合身度
- **动画**：姿势/动作编辑
- **导出**：**GLB / OBJ**
- 已有社区维护的衍生版（如 `PopeyeP1ay/Humanoit-Character-Studio`，非官方，加了实时面捕/动捕）

### 📋 安装与使用
**A. 直接用在线版**：打开 https://humanoit.dev → New Project。
**B. 本地运行（想要完全本地/改代码）**：
```bash
# 要求 Node.js 22.12 或更新
git clone https://github.com/azakhary/humanoit.git
cd humanoit
npm ci
npm run setup:local     # 问你角色文件存哪、展示发布方条款，同意后下载并校验；
                        # 会把 HUMANOIT_PREVIEW_HOME 写入被忽略的 .env.local
npm run dev
# 浏览器打开 http://localhost:5848 → New Project
```
- 首次使用浏览器会下载约 **83 MB** 角色数据
- 项目保存位置由你选（Open / Save As 时选文件夹）

### 💻 环境要求
- 桌面版 **Chrome 或 Edge**（本地浏览器预览在桌面 Chrome/Edge 可用；不装 Companion 也能预览 Petite 示例）
- **Node.js 22.12+**（本地跑）
- 布料模拟等原生求解器需要 **Companion**（可选，见 `docs/companion.md`）

### ⚠️ 注意事项
- **发布方条款**：本地 setup 时会展示并让你同意 publisher terms；**代码是 MIT，但角色资产/发布方内容可能有单独条款**，商用前看清。
- 项目极新（一周），API/功能变化快；文档以 `docs/editor.md`、`docs/local-setup.md` 为准。
- 不是「一键出成品模型」：它是**创作工具**，需要你动手梳毛、画版型。
- 性能吃浏览器（Three.js 实时渲染 + 布料模拟），建议 Apple Silicon / 独显机器、Chrome 最新版。

### 🎯 适合谁
独立游戏/3D 内容作者、需要给视频或虚拟形象做角色的创作者、想替代闭源订阅（MetaHuman / Marvelous Designer / Ornatrix）的 3D 爱好者。

---

## 二、3D Model Anything —— 手机拍一圈，把房间变成可编辑的 3D 场景

### 📌 定位与地址
- 用 **带激光雷达的 iPhone Pro / iPad Pro** 扫一圈房间，导出几何 + 照片；再让**编码 Agent（Skill）**按尺寸和照片重建为**可编辑的 Three.js 场景**，在浏览器里以娃娃屋/漫游/俯视/线框等视角查看——用来**改布景、量尺寸、摆家具**。
- GitHub：https://github.com/wesbos/3d-model-anything ｜ 在线 Demo（Wes 的办公室）：https://wesbos.github.io/3d-model-anything/ ｜ 作者：**Wes Bos**（知名 Web 开发者/讲师）
- iPhone App：App Store（id6825843398，免费）｜ 视频演示：YouTube `JGQCcCzuS88`
- ★ **3,707** ｜ Fork 532 ｜ 许可：仓库 `LICENSE` 为 NOASSERTION（**以仓库 LICENSE 文件为准**，使用/商用前自行确认）｜ 2026-10-21 创建

### 🛠 核心功能
- **iPhone App（house-capture）**：LiDAR 扫描房间 + 拍照，记录「证据」（几何 + 照片 + 位姿）
- **导出**：通过系统分享导出房间/会话 → 解压到 `data/captures-in/<room>/`
- **Agent Skill（scan-to-threejs）**：引导编码 Agent 完成**测量 → 建模 → 同机位对比修正**的迭代重建流程（**不是一键完美**）
- **Three.js 浏览器查看器**：多种视图（dollhouse 娃娃屋、walking 漫游、overhead 俯视、wireframe 线框、knolling 拆解摆放）
- **可编辑**：生成的 Three.js 源码可以改（换家具、改材质、改布局）——这正是「改房间布景」的用法

### 📋 安装与使用
```bash
# 1) 装 iPhone App（需 LiDAR 的 iPhone Pro / iPad Pro，iOS/iPadOS 17+），扫描房间并导出
# 2) 克隆仓库并启动查看器：
git clone https://github.com/wesbos/3d-model-anything.git
cd 3d-model-anything
npm ci
npm run dev            # 打开 http://localhost:5188
# 其他命令：
npm run build && npm run preview
# 3) 把 App 导出的房间解压到 data/captures-in/<room>/，让 Agent 按仓库的 scan-to-threejs Skill 重建
```
- Demo 自带重建好的办公室与部分贴图；**原始扫描数据未随仓库分发**，示例里 Scan / Overlay 模式是关闭的，自己扫描后才可用。

### 💻 环境要求
- **采集**：LiDAR 版 iPhone Pro 或 iPad Pro，iOS/iPadOS 17+
- **重建/查看**：Node.js **22.12+**，任意现代浏览器；一个能读 Skill 的 AI 编码 Agent
- 可选：Xcode（想自己从源码构建 App）

### ⚠️ 注意事项
- **必须有 LiDAR 设备**（普通 iPhone 没有 LiDAR 扫不了）。
- **不是一键成品**：多人实测需 Agent 迭代多轮（量尺寸、对照片、调位姿）才能对得上；厨房/杂乱房间更难。
- **许可要自查**：仓库未标注标准 SPDX 协议（NOASSERTION）。
- 隐私：房间照片/几何数据是你自己的，导出文件别随便公开；在线 Demo 只有作者自己的办公室。

### 🎯 适合谁
室内设计/装修前期量房、影视/短视频布景替换、3D 场景原型、想用 Agent 把现实搬进 Three.js 的 Web 开发者。

---

## 三、待确认：「改字不用整条重抽」的宣传片工具

> 原文仅一句：「**改字不用整条重抽的宣传片工具**」。
> 2026 年 GitHub 上符合「AI 生成宣传片 + 只改局部（改字/改镜头）而不用整条重新抽卡」描述的项目有好几个，**无法从这一句话唯一确定**。可能候选（按相似度）：

| 候选 | 为什么像 | 地址 |
|---|---|---|
| **小马导演 xiaoma-director** | 给 AI Agent 用的编导分镜 Skill，明确强调**「局部修改」而不是整镜重出**，覆盖 TVC/品牌宣传片 | https://github.com/crawfordxx/xiaoma-director |
| **liyupi/ai-promo-video-maker** | 一句话让 AI 做产品宣传片；基于**代码渲染**（截真实页面 + 合成），改字只需改代码/重渲染局部，不必整条重抽 | https://github.com/liyupi/ai-promo-video-maker |
| **Popost** | 爆款视频/图文复刻，代码化描述便于局部改 | 见 2026-12 社区文章 |
| **OpenMotion（03 号）** | 代码即视频（HTML），改文案重渲染即可；Studio 可改单镜时间点 | https://github.com/nexu-io/openmotion |

**建议**：如果你还记得那期视频里该工具的**界面截图/项目名英文拼写**，可以补一句给我，我再精确成篇；否则先把上表当候选清单，**最接近原文「改字不用整条重抽」语义的是「代码化/局部重渲染」类工具（小马导演、ai-promo-video-maker、OpenMotion）**。

---

## 四、OpenTV —— 开源版「短剧 / 漫剧」流水线（210+ 可一键二创模板）

### 📌 定位与地址
- 官方自述：**Open-source Higgsfield & LibTV alternative** —— 在**无限画布 + Agent 工作流（DAG）**上直接做 **9:16 竖屏短剧、动态漫、AI 短片、口播广告、音乐 MV**；自带 **210+ 可一键 Remix 的短视频/短剧模板**。
- GitHub：https://github.com/nexu-io/opentv ｜ 云端：https://open-design.ai/studio/short-drama ｜ 团队：Open Design（与 03 OpenMotion、07 html-video 同一家）
- ★ **2,362** ｜ Fork 465 ｜ **Apache-2.0** ｜ 2026-12-14 创建（极新，日更）｜ TypeScript

### 🛠 核心功能
- **Native BYOA（Bring Your Own Agent）**：用本地编码 Agent 驱动「剧本拆解 → 无限画布 DAG → 关键帧 → 视频 → 对口型（lip-sync）→ FFmpeg 成片」，支持 **22 个本地 Agent**（Codex、Claude、Cursor、OpenCode、WorkBuddy、DeepSeek…），内置 **49 个 headless MCP 工具**
- **210+ 模板**：短剧、漫剧、对口型广告、A/B 版本；**换演员、画风、音色、语言**几分钟搞定
- **无限画布 + Agent DAG**：单节点精修、LLM/VLM 节点（剧本拆解、读帧、字幕）
- **成片本地化**：纯本地文件夹 + `.opentv.zip` 导出 + FFmpeg 母版，不用被锁在云里
- 多镜头/多语言：SRT、角色锁定（locked cast）

### 📋 安装与使用
```bash
# 路线 A：桌面 App（macOS / Windows / Linux）—— 内置本地引擎、原生目录选择、自动发现本地 Agent
# 从 Releases 下载安装

# 路线 B：Web Studio 源码运行（需 Node.js >= 22.19.0 与 FFmpeg/FFprobe）
#   macOS 装 FFmpeg：brew install ffmpeg
git clone https://github.com/nexu-io/opentv.git
cd opentv
npm install
npm run build && npm start      # 打开 http://127.0.0.1:41730（开发：npm run dev）

# 路线 C：桌面端源码
cd opentv && npm install && npm run build
cd desktop && npm install && npm run dev

# 连接本地 Agent（BYOA）：配置宿主、安装内置 Skill、验证 MCP 握手
npm run setup -- --host codex   # 也支持 claude | agy | cursor | opencode | workbuddy | deepseek
npm run mcp:check
```
示例指令（发给 Agent）：
```text
# 9:16 竖屏悬疑短剧（锁定演员 + SRT）
# 小说章节 → 16:9 动态漫
```
> 注意：yt-dlp 相关依赖在 `npm install` 时会下载到 `node_modules/.cache/opentv`；CI 或不想装可设 `OPENTV_SKIP_YTDLP_DOWNLOAD=1`；代理下载可设 `NODE_USE_ENV_PROXY=1`。

### 💻 环境要求
| 路线 | 要求 |
|---|---|
| 桌面 App | macOS / Windows / Linux；内置引擎 |
| Web Studio 源码 | **Node.js ≥ 22.19.0**、**FFmpeg / FFprobe** |
| Agent | 22 个受支持的本地 Agent 之一（Codex / Claude Code / Cursor 等） |
| 模型 | 自带 Key（Seedance 等视频模型、TTS、LLM），或用官方云端方案（有订阅优惠） |

### ⚠️ 注意事项
- **极早期项目**（2026-12-14 创建），模板数、命令、文档每天在变，以仓库最新 `install.md` 为准。
- 视频模型（如 Seedance 2.6）**按量计费**，桌面版有时有折扣；别把演示脚本直接批量跑 100 条。
- 短剧题材涉及平台内容审核与版权（小说改编需授权、AI 生成需标注）。
- 与同团队 OpenMotion（动效重制）/html-video（HTML→MP4）/Open Design 生态重合度高，**先选一个主线**，别装一堆。
- 22 个 Agent / 49 个 MCP 工具是官方口径，实际可用数量取决于你装了哪些 Agent。

### 🎯 适合谁
短剧/漫剧/小说推文团队、需要批量换演员换语言的矩阵号、想用 Agent 做「剧集流水线」的创作者。

---

## 📚 与原文的核对

| 原文 | 核实 |
|---|---|
| Humanoit：打开网页就能 3D 捏人做衣服 | ✅ azakhary/humanoit，MIT，★ 7.2k，humanoit.dev；含捏脸捏身、毛发、版型+布料模拟、GLB/OBJ 导出 |
| 手机拍房间直接转 3D 模型改布景 | ✅ wesbos/3d-model-anything（需要 LiDAR 的 iPhone Pro/iPad Pro），★ 3.7k；是「App 采集 + Agent 迭代重建 Three.js」，**不是一键** |
| 改字不用整条重抽的宣传片工具 | ⚠️ 未能唯一锁定，已给候选与理由 |
| 自带 210 多套模板的短剧软件 OpenTV | ✅ nexu-io/opentv，Apache-2.0，官方徽章为 **200+/210+ 模板**；核实星数 2.4k |
