# 27 · MiniMax H3 + Tela —— 零 Python 的 C++20/CUDA 推理引擎，把本地视频生成压到 3 GB 显存

## 📌 一句话定位

**Tela 是专门为 MiniMax-H3 打造的裸机 C++20 + CUDA 单二进制推理引擎**（sfumato-ai 出品）：不用 Python、不用 PyTorch、不用 ComfyUI 节点图，一条命令装完；靠显存流式加载（roofline VRAM streaming）把整栈压到 **约 3 GB 显存 + 8 GiB 内存**，官方称在 RTX 4090 上比 ComfyUI 0.45 **冷启动快 2.7–4.0×、INT8 推理快 1.38–1.60×**，并用 MultiDiffusion 重叠时间窗支持 **10 秒到 60 秒+ 的常显存长视频**。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/sfumato-ai/tela |
| 权重（HuggingFace） | https://huggingface.co/sfumato-ai/MiniMax-H3-INT4 ｜ https://huggingface.co/sfumato-ai/MiniMax-H3-NVFP4 ｜ https://huggingface.co/Comfy-Org/MiniMax-H3 |
| 官方 CLI / Server 文档 | 仓库 `docs/cli.md` |
| Agent Skill | 仓库 `skills/tela/SKILL.md` |
| ComfyUI 轻节点 | 仓库 `comfyui/README.md` |
| 第三方中文 GUI（非官方） | https://github.com/dsAI-Q/h3-tela-Studio（★288，MIT）｜ https://github.com/FX-FeiHou/H3-tela-Studio（★102） |
| 同作者其他项目 | `sfumato-ai/seppia`（裸机 C++/CUDA LLM 推理） |

## ⭐ 热度与许可（核实于 2026-12-29）

- **Star**：**3,319** ｜ 官方描述：*Bare-metal C++20/CUDA inference engine for MiniMax-H3 — +81% faster than ComfyUI, 3 GB VRAM streaming, native 4–16 MP stills, FL2VA & decoder-free pi-H3 1.5*
- **License**：**BUSL-1.1**（不是 MIT/Apache）——个人、学术、评估、以及**营收/融资 < 100 万美元**的商用免费；≥ 100 万美元商用生产、对外提供托管推理 API 需商业授权（`ENTERPRISE.md`）
- **状态**：作者自称 **beta，v1.0.0 前不要当稳定版**（修复很频繁）
- **支持显卡**：NVIDIA RTX 20 / 30 / 40 / 50 系（sm_75 Turing / T4、sm_86、sm_89、sm_120/121 Blackwell、RTX PRO 6000、DGX Spark）；**不支持 sm_80（A100）**；发布安装包内置 sm_86/sm_89/sm_120 fatbin

## 🛠 核心功能与亮点

### 1️⃣ 速度与显存（官方基准，RTX 4090 对比 ComfyUI 0.45）
- 冷启动 **2.7×–4.0×** 更快；默认 INT8（`--quant dit=int8 --quant text=int8`）下稠密推理 **1.38×–1.60×** 更快（仓库描述写「+81% faster than ComfyUI」）
- **显存流式**：Roofline VRAM 规划 + 分片 NVMe `O_DIRECT` 溢出，整栈可跑在 **< 2.82 GiB 显存 + 3.57 GiB 主机内存**且零 swap（官方称 3 GB VRAM / 8 GiB Host RAM 级别）
- 可选 4-bit 量化：**INT4（11.8 GB）** 与 Blackwell 专用 **NVFP4（12.8 GB）**，比 INT8 降 34%–43% 显存

### 2️⃣ 长视频与多场景
- **MultiDiffusion 重叠时间窗 + 金字塔融合**：宣称 **10 s – 60 s+ 恒定显存**视频（对应原文「时间轴自动切段、前后帧重叠衔接、6 秒拉到 60 秒」的思路）
- 模式覆盖：Ref2VA（多参考/换人）、FL2VA（文/图生视频）、MiniMax-H3-Image（原生 4–16 MP 静帧）、FastH3 Omni、pi-H3、Viggle Remake（换角色/编辑）
- **Ideogram 4.6** 图像（文生图、多参考编辑、掩码重绘）、原生 2D/3D 放大（RelayVSR / SeedVR2）、ControlNet、Plato Keys 动态文本编码器（8B/4B/2B 替换 32B，省 85.8% 磁盘）
- **蒸馏/加速 LoRA**：AnyFlow 2.0（4 步）、pi-H3 1.5、Pika Flex 6 步、LightX2V 8 步 turbo 等（`--preset`）
- 完整能力一句话：`tela render`（出片）、`tela refmod`、`tela serve`（OpenAI 兼容 HTTP 服务）、`tela doctor`、`tela quantize`、`tela pull`

### 3️⃣ 与 ComfyUI 共存
- 优先查 `$TELA_MODELS`，只读回退到 `$COMFYUI_MODELS` 与 HuggingFace 缓存（零软链）
- 提供零依赖的轻量 ComfyUI 节点（`TelaImageRender` / `TelaVideoRender` 走 `tela serve`）

## 📋 安装与使用步骤

### 1. 安装二进制（Linux / Windows）
```bash
# Linux x86_64
curl -fsSL https://raw.githubusercontent.com/sfumato-ai/tela/main/install.sh | sh
```
```powershell
# Windows x86_64 (PowerShell)
irm https://raw.githubusercontent.com/sfumato-ai/tela/main/install.ps1 | iex
```
- 安装器会自动选 cu134/cu128 fatbin 并运行 `tela doctor`；需要 PATH 里有 `ffmpeg`/`ffprobe`
- 环境变量可覆盖：`TELA_CUDA`、`TELA_VERSION`、`TELA_INSTALL_DIR`

### 2. 下载权重（INT8 默认栈）
```bash
export TELA_MODELS="${TELA_MODELS:-$HOME/.tela/models}"
mkdir -p "$TELA_MODELS"/{diffusion_models,text_encoders,vae,loras,refmods}

huggingface-cli download Comfy-Org/MiniMax-H3 \
  text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors \
  vae/minimax_h3_video_vae_int8_convrot.safetensors \
  vae/minimax_h3_audio_vae_fp32.safetensors \
  diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors \
  diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors \
  loras/minimax_h3_fl2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors \
  --local-dir "$TELA_MODELS"
```
> 嫌麻烦可用 `tela pull --list` 看内置配方，`tela pull ref2va --yes` 一键拉取（含许可门禁与校验）。

### 3. 跑一条视频 / 长视频
- 生成命令与参数见 `docs/cli.md`；长视频用 MultiDiffusion 时间窗、低显存加 `--vram-budget 8gb/3gb`
- 想让 Agent 用：读 `skills/tela/SKILL.md`

### 4. 中文可视化工作站（第三方，非官方）
- **dsAI-Q/h3-tela-Studio**（★288，MIT）：Windows 图形界面，出片 / 局部重绘 / 分镜 / RefMod，环境自检一键装，显存内存自限
- **FX-FeiHou/H3-tela-Studio**（★102）：另一款 Windows 桌面工作台（多图参考、首尾帧、人物替换、生图）
> 原文说「作者封装成中文可视化工作站，双击即用」——官方仓库只有 CLI/HTTP Server 与 ComfyUI 节点，**中文 GUI 是社区第三方**做的，用之前看各自许可（有的标非商业）。

### 5. 从源码编译（可选，ARM64/DGX Spark 必需）
- 需要 CUDA Toolkit 12.8+、CMake 3.28+、Ninja、Linux `g++-13/15` 或 Windows MSVC 2022；Turing/T4 需 `-DCMAKE_CUDA_ARCHITECTURES=75`

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| GPU | NVIDIA RTX 20/30/40/50 系（不支持 A100 sm_80）；Blackwell 可用 NVFP4 |
| 驱动/CUDA | CUDA 12.8+ 或 13.0+（安装器自动选 cu128/cu134） |
| 必需工具 | `ffmpeg`、`ffprobe` 在 PATH；HuggingFace CLI（下权重） |
| 显存/内存 | 流式模式官方称约 3 GB 显存 + 8 GiB 主机内存；常规 INT8 栈权重约 21 GB/文件，需预留磁盘（可下 INT4 11.8 GB 减小体积） |
| 系统 | Linux / Windows x86_64；ARM64（DGX Spark）需源码编译 |

## 🎯 适用场景与目标用户

- **显存小（6–8 GB）又想本地玩 MiniMax H3** 的 NVIDIA 用户
- **嫌 ComfyUI 节点图麻烦**、想命令行/脚本化出片或接自己的服务（`tela serve` 提供 OpenAI 兼容接口）
- **需要长视频（10–60 秒+）** 且希望显存恒定
- **做视频换人、参考生视频、16 MP 静帧、放大**等 H3 全家桶功能的用户
- **纯 Mac / AMD / 无 NVIDIA 显卡**：不适用（看 **24 号 FreeVideo** 的 Apple Silicon 路线或云端方案）

## ⚠️ 注意事项与限制

1. **许可不是开源协议**：**BUSL-1.1**，营收/融资 ≥ 100 万美元的商用生产或提供托管 API 必须买商业授权。
2. **仍是 beta**：作者明说 v1.0 前不稳定，更新快、可能有回归；生产使用要锁版本。
3. **原文数字与官方口径有差异**：
   - 「6G 显存」→ 官方称流式可低至 **~3 GB VRAM / 8 GiB RAM**，但流畅体验建议 8 GB+；
   - 「8 步比 ComfyUI 快约 145 秒、提速 25%」→ 官方基准是 **1.38×–1.60×（INT8）**、冷启动 2.7–4.0×、仓库描述 +81%，具体秒数取决于分辨率/步数/显卡，社区实测数字不能直接套用；
   - 「时间轴自动切段 6→60 秒」→ 对应 **MultiDiffusion 重叠时间窗**，官方口径是 10 s–60 s+ 常显存。
4. **中文可视化工作站是第三方**：`dsAI-Q/h3-tela-Studio`、`FX-FeiHou/H3-tela-Studio` 等非 sfumato-ai 官方，功能和许可各不相同（部分标注非商业）。
5. **不支持 A100（sm_80）**，Turing/T4 需自行编译 `sm_75`。
6. **磁盘是大头**：INT8 权重单文件约 21 GB，文本编码器约 27 GB；可选 INT4/NVFP4 或 Plato Keys 降磁盘，但仍需几十 GB 空间。

## 📖 学习建议与进阶方向

1. **第一天**：跑安装器 + `tela doctor`，用 `tela pull` 拉一套最小配方（INT4 或 INT8），出最短一条视频确认能跑。
2. **第二天**：读官方基准表（`docs/cli.md` 与 README Benchmarks），对比你显卡上的实际耗时；试 `--vram-budget` 流式与 8 步 turbo LoRA。
3. **第三天**：试 `tela serve` + ComfyUI 轻节点，或起一个第三方中文 GUI 做「参考图换人」。
4. **延伸**：
   - 想要完整工作室界面（画布/时间线/Agent 协作）：**24 号 FreeVideo**（同为 H3，8 GB 显存起）
   - 想自动化做整部漫剧：**28 号 ComfyUI + infinite-creation**
   - 想对比另一种本地 H3 实现：**15 号 h3-ncnn-vulkan**
   - 运镜写词：**30 号 板野马戏提示词**

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| 「把 MiniMax H3 和 Tela 推理框架组合起来降低本地跑 AI 视频门槛」 | ✅ Tela = `sfumato-ai/tela`（★3,319），专为 MiniMax-H3 的裸机 C++20 + CUDA 单二进制引擎 |
| 「Tela 用纯 C++20/CUDA 重写推理，绕开 Python 性能限制，6G 显存就能出片，支持低显存流式处理」 | ✅ 零 Python、单二进制属实；低显存流式属实，官方称可压到 **~3 GB 显存 / 8 GiB 主机内存**（原文 6G 偏保守） |
| 「长镜头不爆显存：时间轴自动切段，前后帧重叠衔接，6 秒能拉到 60 秒，峰值显存保持稳定」 | ✅ 对应 **MultiDiffusion 重叠时间窗 + 金字塔融合**，官方称 10 s–60 s+ 常数显存 |
| 「作者封装成中文可视化工作站，双击即用，全模式一键直出」 | ⚠️ 官方仓库只提供 CLI / `tela serve` / ComfyUI 轻节点 / Agent Skill；**中文 GUI 是第三方**（dsAI-Q/h3-tela-Studio 等），部分非商业 |
| 「实测 8 步生成比 ComfyUI 快约 145 秒，提速 25% 左右」 | ⚠️ 官方基准：INT8 稠密推理 **1.38×–1.60×**、冷启动 2.7–4.0×、仓库描述 **+81% vs ComfyUI**；具体秒数随卡/分辨率/步数变化，原文数字属社区实测口径 |
| （原文未提许可与状态） | ✅ 补全：**BUSL-1.1**（营收 < $1M 免费，超过需授权），beta 状态，不支持 A100，RTX 20–50 系 |
