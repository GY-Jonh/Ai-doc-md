# 24 · FreeVideo —— 在自己电脑上跑 MiniMax H3 的开源 AI 视频工作室

## 📌 一句话定位

一个**本地运行的开源 AI 视频工作室**：最低 **8 GB 显存 + 16 GB 内存**就能跑 **MiniMax H3**，自动适配你的硬件加速路径；支持文本/图片/参考片段生成**带声音的视频**，在**无限画布**上排镜头、做剪辑，还支持 Claude Code / Codex 这类 AI Agent 自主出片（v0.4.0 起，视频可超 1 分钟）。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/FlashML-org/FreeVideo |
| 中文 README | `README.zh-CN.md` |
| 安装包（Releases） | Windows `FreeVideo.exe`、macOS `FreeVideo-Mac-arm64.dmg`、Linux `FreeVideo-Linux-x86_64.AppImage` |
| 社区样板 | https://freevideo-community.pages.dev/ （Gallery 与画质四档对比）；QQ/微信群、Discord |
| 源码构建脚本 | `setup.sh` / `setup.ps1` / `setup.cmd`（仓库根目录，已确认存在） |

## ⭐ 热度与许可（核实于 2026-12-29）

- **Star**：**6,753** ｜ **Fork**：976 ｜ 主语言：**Python**
- **License**：**Apache-2.0** ✅
- **创建**：2026-09-13 ｜ **最后 push**：2026-12-28 ｜ 最新 Release：**v0.7.14**（2026-12-28）

## 🛠 核心功能与亮点

### 1️⃣ 本地跑 MiniMax H3，显存门槛低
- 官方描述：**8 GB 显存 + 16 GB 内存**起跑，按硬件自动选择加速路径（RTX 30 系 int8 等）
- 覆盖：Windows/Linux 的 NVIDIA 显卡（RTX 30 系及更新）、Apple Silicon Mac、服务器与云 GPU

### 2️⃣ 一站式工作室
- 用**文本、图片、参考片段**生成**带声音的视频**
- 在**无限画布**上排列镜头并编辑（v0.7.0）
- **时间线编辑视图**（v0.4.0）

### 3️⃣ 版本演进（官方 News 摘录）
- **v0.7.5**（2026-12-21）：一句话一部短片——输入「一只小狗第一次看到海」，AI 在画布上写故事、画参考图、做每个镜头、合成成片；可对话改图/加镜头、可整句撤销
- **v0.7.0**（2026-12-18）：无限画布 + 独立优化后的 FreeVideo 模型调度器
- **v0.6.0**（2026-11-16）：全新界面，任意页面管理运行/排队任务，强化隐私保护
- **v0.5.0**（2026-11-10）：H3 Image，本地出最高 16 MP 图片
- **v0.4.0**（2026-10-13）：AI Agent（Claude Code / Codex 等）可自主做视频；视频超 1 分钟；时间线编辑
- **v0.3.x**：先出半分辨率预览、保留的才出终稿；int8 模型（RTX 3090 上 5 秒视频约快 2.3×）
- **v0.2.0**：Light / Medium / High / Max 四档画质；**v0.1.2**：Apple Silicon Mac 本地跑 H3
- 支持社区 **MiniMax H3 LoRA**（`docs/LoRA.md`）

## 📋 安装与使用步骤

### 路线 A：直接下安装包（最简单）
- **Windows**：下载 `FreeVideo.exe`
- **macOS（Apple Silicon）**：下载 `FreeVideo-Mac-arm64.dmg`
- **Linux**：下载 `FreeVideo-Linux-x86_64.AppImage`
（均为 GitHub Releases 最新版附件）

### 路线 B：源码一键脚本（原文 Linux 命令已验证）
```bash
git clone https://github.com/FlashML-org/FreeVideo.git && cd FreeVideo && ./setup.sh
```
- Windows 用 `setup.ps1` / `setup.cmd`
- 仓库根目录确有 `setup.sh`、`setup.ps1`、`setup.cmd`

### 路线 C：当 Agent 工具用
- 装好后，让 Claude Code / Codex 这类 Agent 调用 FreeVideo 做视频（v0.4.0 起支持）

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| 显卡/内存 | **≥ 8 GB 显存、≥ 16 GB 内存**；Windows/Linux 需 NVIDIA **RTX 30 系及更新** |
| macOS | Apple Silicon（M 系列）可用 |
| 其他 | 服务器、云 GPU 也可 |
| 磁盘 | 需预留模型与视频空间（模型体积以官方说明为准） |

## 🎯 适用场景与目标用户

- **想本地白嫖 AI 视频的人**：不想按次付费、不想把素材传云端
- **素材敏感/离线场景**：本地运行、数据不出本机（官方强调隐私保护）
- **AI 视频创作者**：文生视频、图生视频、带声音的视频、多镜头短片
- **用 Agent 做片的人**：想把本地生成能力接进 Claude Code / Codex 工作流

## ⚠️ 注意事项与限制

1. **硬件门槛是硬门槛**：低于 8 GB 显存或非 RTX 30+ 的 NVIDIA 老卡（Windows/Linux）跑不动；Mac 仅 Apple Silicon。
2. **模型下载与磁盘**：本地推理依赖大模型权重，首次使用要下载，需预留磁盘与稳定网络。
3. **生成速度取决于显卡**：官方说 int8 下 RTX 3090 做 5 秒视频约快 2.3×，消费卡一分钟以上长视频仍要等。
4. **它和 27 号 Tela 不是同一个东西**：FreeVideo 是「工作室（画布+调度+界面）」，Tela 是「裸机 C++ 推理引擎」；两者都跑 MiniMax H3，可混用或择一。
5. **许可与模型权重分开看**：FreeVideo 代码 Apache-2.0，MiniMax H3 等权重/模型有各自许可与条款。
6. **原文给的信息很少**：只说「FreeVideo 免费开源工具、Linux 一键装」，本文已补全定位（它其实是 MiniMax H3 本地工作室）与功能演进。

## 📖 学习建议与进阶方向

1. **第一天**：下安装包（别先编译），用 Light 画质生成一段 5 秒带声音的视频，确认硬件能吃下。
2. **第二天**：试 v0.7 的「一句话一部短片」——在无限画布上看它怎么拆故事、生成镜头；用对话改一个镜头。
3. **第三天**：接入 Claude Code / Codex 让它自主做一条 >1 分钟的视频；导出分享图记录生成时间与 GPU（方便对比）。
4. **延伸**：
   - 想更极限压显存/更快：**27 号 Tela**（C++20/CUDA 引擎，官方称 +81% vs ComfyUI）
   - 想做「小说/剧本 → 整部漫剧」自动化：**28 号 ComfyUI + infinite-creation**
   - 想看另一种本地 H3 路线：**15 号 h3-ncnn-vulkan**
   - 想让 Agent 做全流程编排：**09 号 OpenMontage**、**26 号 video-shotcraft**（偏代码渲染宣传片）

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| 「FreeVideo 的 GitHub 地址：github.com/FlashML-org/FreeVideo」 | ✅ 仓库属实，**★6,753 / Fork 976**，**Apache-2.0**，最新 v0.7.14（2026-12-28） |
| 「Linux 终端一键安装命令：`git clone … && cd FreeVideo && ./setup.sh`」 | ✅ 仓库根目录确存在 `setup.sh`（另有 `setup.ps1` / `setup.cmd`） |
| 「Windows 和 macOS 用户直接下载对应安装包即可」 | ✅ Releases 提供 Windows `FreeVideo.exe`、macOS `FreeVideo-Mac-arm64.dmg`（Apple Silicon）、Linux `.AppImage` |
| 「（原文未说明它是什么工具）」 | ✅ 补全：本地 AI 视频工作室，**8 GB 显存 + 16 GB 内存**起跑 MiniMax H3，支持文/图/参考片段生带声音视频、无限画布、时间线编辑、四档画质、AI Agent 自主出片、社区 LoRA |
