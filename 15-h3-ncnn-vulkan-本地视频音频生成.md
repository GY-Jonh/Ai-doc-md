# 15 · h3-ncnn-vulkan（MiniMax-H3 ncnn Vulkan）—— 本地跑「视频 + 立体声」生成

## 📌 一句话定位

把 **MiniMax-H3**（一个同时生成**画面与音频**的视频模型）用腾讯 **ncnn** 框架重写成**便携命令行工具**：支持 Vulkan 显卡加速，Windows / Linux / macOS 一个十几 MB 的压缩包就能跑，**从文字、首尾关键帧、或多模态参考**生成带立体声音频的 WebM 视频。**代价是模型文件极大（128 GB 起步）**。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/nihui/h3-ncnn-vulkan |
| 上游模型（HuggingFace） | https://huggingface.co/MiniMaxAI/MiniMax-H3 |
| 本实现的模型权重（HF） | https://huggingface.co/nihui-szyl/h3-ncnn （`models/h3` 等） |
| Releases（便携包） | https://github.com/nihui/h3-ncnn-vulkan/releases |
| 姊妹项目 | https://github.com/nihui/h3image-ncnn-vulkan （MiniMax-H3-Image，文生图 + 多参考图编辑） |
| 第三方 GUI | `dsAI-Q/h3-ncnn-Studio`（Windows 图形界面，封装命令行 + 一键下模型 + LoRA） |
| 作者 | nihui（ncnn 主要作者，同系列还有 realesrgan-ncnn-vulkan、waifu2x-ncnn-vulkan 等著名工具） |

## ⭐ 热度与许可（核实于 2026-12-24）

- **Star**：**2,936** ｜ **Fork**：334 ｜ 主语言：C++ ｜ 创建 2026-11-19（非常新，几乎每天更新）
- **License**：**Apache-2.0**
- **推理框架**：ncnn（Tencent/ncnn），**Vulkan** GPU 加速
- **性能对比（README 自测）**：在 RX 9060 XT / RTX 3060、50 点调度、14 GiB RAM 限制下，与 stable-diffusion.cpp、ComfyUI、DiffSynth-Studio 对比——h3-ncnn-vulkan 在速度和内存占用上有优势（详见 README 基准表）
- 官方每天 CI 构建，版本号按日期（如 `20261222`）

## 🛠 核心功能与亮点

- **三种工作流**：
  - **T2VA**：文本 → 视频 + 音频
  - **FL2VA**：首帧 / 首尾关键帧（1–4 张图）→ 视频 + 音频（支持多段拼接，每段可独立提示词与帧数，共享画布）
  - **Ref2VA**：图片 / 视频 / 音频**多模态参考**（用 `<Picture 1>`、`<Audio 1>` 在提示词里引用）
- **音视频同步生成**：不是先出画面再配音，模型一次生成画面 + 立体声
- **磁盘权重流式加载**：显存不够也能跑（按 `--vram-budget` 规划，权重分页从磁盘流式读取，`H3_WEIGHT_TMPDIR` 可指定临时盘）
- **rough-mode 0–3**：多档粗化模式，降低算力开销（速度与质量权衡）
- **可配调度点数**（默认 50 点）、提示词、分辨率、帧数、种子等
- **CPU 也能跑**（走 Vulkan 软渲染/兼容设备，只是慢）；**便携包极小（十几 MB）**，模型另行下载
- 多硬件覆盖：Linux x86-64（glibc 2.28+）、**macOS universal（Apple Silicon 与 Intel）**、Windows x86-64

## 📋 安装与使用步骤

### Step 1：下载便携包
到 https://github.com/nihui/h3-ncnn-vulkan/releases 下对应平台 ZIP（Linux x86-64 / macOS universal / Windows x86-64），解压。包里只有十几 MB。

### Step 2：准备模型（**最耗时的一步**）
模型放在**可执行文件同级的 `models/`** 目录（默认路径 `models/h3`，可用 `-m` 改）。

```bash
# 安装 HuggingFace CLI（需 Python 与 hf 命令）
pip install -U "huggingface_hub[cli]"

# 【最小可用】T2VA（文本→视频+音频）约 128 GB
hf download nihui-szyl/h3-ncnn --local-dir models \
    --include 'h3/LICENSE' \
    --include '<按 README 给出的 T2VA 文件清单>'
# ⚠️ 具体 include 清单见仓库 README「prepare model files」段，务必照抄，
#    其中 fixed-build 文件要保留（运行时校验 bank、计算其他调度点）

# 【可选】FL2VA（首尾帧）：在 T2VA 基础上加 vision encoder、空间 VAE encoder、video bank，约 +2.9 GB
# 【可选】Ref2VA（图/音/视频参考）：再加 Ref2VA core、producer 与对应 bank，约 +70 GB
# 【完整模型目录】约 206 GB：
hf download nihui-szyl/h3-ncnn --local-dir models --include 'h3/*'
```

### Step 3：把可执行文件加入 PATH（按需）
```bash
# Linux / macOS
export PATH="$PWD:$PATH"
# Windows PowerShell
$env:Path = "$PWD;$env:Path"
```

### Step 4：生成
```bash
# ① 文本 → 视频+音频（T2VA）
h3-ncnn-vulkan -p "A red ceramic teapot slowly rotates on a pale oak table in daylight." \
    -s 384,256 -f 56 -o teapot.webm

# 对应原文示例（中文提示词）
h3-ncnn-vulkan -p "雨夜电车" -s 832,480 -f 124 -o out.webm

# ② 首尾帧 → 视频+音频（FL2VA）
h3-ncnn-vulkan -t fl2va -i first.png -i last.png \
    -p "The red ceramic teapot slowly turns cobalt blue." \
    -s 384,256 -f 124 -o keyframes.webm

# ③ 多模态参考（Ref2VA）
h3-ncnn-vulkan -t ref2va -i teapot.png --reference-audio tone.wav \
    -p "Using <Picture 1> as the reference, show the teapot rotating slowly. Use <Audio 1> as the sound reference." \
    --reference-short-edge 512 -s 384,256 -f 124 -o reference.webm
```
常用参数：`-p` 提示词、`-s W,H` 分辨率、`-f` 帧数（24fps，124 帧≈5.17 秒、56 帧≈2.33 秒）、`-o` 输出（WebM）、`-t` 任务类型、`-i` 输入图/多参考、`-m` 模型目录、`--vram-budget`、`H3_WEIGHT_TMPDIR` 环境变量。

## 💻 系统与环境要求

### 硬性要求
- 支持 **Vulkan** 的 GPU 与驱动（RX 9060 XT、RTX 3060 级别可跑；Apple Silicon 走 MoltenVK）
- **硬盘**：T2VA 约 **128 GB**；加 FL2VA +2.9 GB；加 Ref2VA +70 GB；**完整约 206 GB**
- 还要额外留出**几十 GB 做权重流式加载缓存**（`H3_WEIGHT_TMPDIR` 指向有空间的盘）
- 内存/显存按分辨率与帧数查表

### 官方预算表（节选，单位 MiB；50 调度点、BF16 bank、rough-mode 0、WebM）
| 分辨率 | 帧数 | 时长 | RAM | VRAM |
|---|---:|---:|---:|---:|
| 640×352 | 56 | 2.33 s | 1408 | 1280 |
| 640×352 | 124 | 5.17 s | 1408 | 1792 |
| 832×480 | 56 | 2.33 s | 1408 | 1792 |
| **832×480** | **124** | **5.17 s** | **1408** | **2944** |
| 832×480 | 243 | 10.13 s | 1408 | 3968 |
| 1024×1024 | 124 | 5.17 s | 1664 | 5120 |
| 1280×736 | 124 | 5.17 s | 1664 | 4608 |
| 1280×736 | 243 | 10.13 s | 1664 | 8320 |
| 1920×1088 | 56 | 2.33 s | 3200 | 4736 |
| **1920×1088** | **124** | **5.17 s** | **3200** | **9344** |
| 1920×1088 | 243 | 10.13 s | 3200 | **17408** |

> 运行时 H3 会自动给驱动留 5% 当前可用显存（最多 500 MiB）；`--vram-budget` 设更低则不再额外扣。
> 操作系统与 Vulkan 驱动自身还需额外内存/显存。

### 与原文数字的对照
| 原文说法 | 核实 |
|---|---|
| 16GB 显存跑 832×480 5 秒 | ✅ 官方 832×480×124 帧约需 **2.9 GiB 显存**，6GB 卡即可跑（rough-mode 更低） |
| 内存 1.6 GB 就够 | ✅ 官方 832×480 的表为 **1408 MiB ≈ 1.4 GiB**，接近 |
| **1080p 基本别想** | ⚠️ 偏绝对：1920×1088 × 56 帧（2.33 秒）需约 **4.7 GiB 显存 + 3.2 GiB 内存**，124 帧（5 秒）约 **9.3 GiB 显存**；**12GB+ 显存的卡可以跑 5 秒 1080p**，但 10 秒以上要 17 GiB 显存，确实不现实 |
| 模型 128 GB，完整版 206 GB | ✅ 完全一致（T2VA 约 128 GB；完整 `h3/*` 约 206 GB） |

## 🎯 适用场景与目标用户

- 想在**自己机器上离线**生成「带声音的视频」的极客/研究者（云 API 以外的一种选择）
- 只有 **AMD / Intel 显卡**、没有 CUDA 的用户（ncnn+Vulkan 跨厂商）
- **Mac 用户**（macOS universal 含 Apple Silicon / Intel）
- 有 NAS/大硬盘、喜欢折腾命令行工具的人
- 想用 AI 生成带同步音效的短视频素材（雨声、脚步声、环境音）

## ⚠️ 注意事项与限制

1. **硬盘才是真正的门槛**：128 GB（T2VA）到 206 GB（完整）模型文件 + 数十 GB 流式加载空间；下载完之前什么都做不了。**提前腾好空间**（原文提醒正确）。
2. **下载前核对文件清单**：README 的 `hf download --include` 清单会随版本变化；漏了 `fixed-build` 文件或 bank 文件可能报错。
3. **首次生成慢**：需要加载/分页大量权重，后续会快一些；`rough-mode` 可提速但画质/音质下降。
4. **分辨率与帧数直接决定显存**：先按官方表格算预算，别一上手就 1080p/243 帧。
5. **输出是 WebM**（带音频），要 MP4 需自己 ffmpeg 转码。
6. **模型许可**：工具代码是 Apache-2.0，但 **MiniMax-H3 模型权重有自己的许可**（以 HuggingFace 模型卡为准），商用前确认。
7. **中文提示词**：模型训练语料以英文为主，中文提示词可能效果不稳定，建议英文或中英混合；多模态引用要用 `<Picture 1>`、`<Audio 1>` 这种格式。
8. **项目极新**（2026-11 创建，每日构建）：命令行参数与模型布局可能变，以 README 为准。
9. **发热与功耗**：长时间生成会让显卡满载，笔记本注意散热。

## 📖 学习建议与进阶方向

1. **先别下载 128GB**：先读 README 的基准表与预算表，确认你的显卡/硬盘能跑多大的分辨率；用 `--vram-budget` 试小规格（384×256、56 帧）。
2. **第一天**：T2VA 最小集下载 → 出 2 秒 384×256 测试片 → 确认 WebM 有声音。
3. **第二天**：试 FL2VA（首尾帧做「转变」效果，如茶壶变色）与多段拼接。
4. **进阶**：
   - 用 `rough-mode` / 调度点数 / `--vram-budget` 做速度-质量权衡
   - 配合 `h3image-ncnn-vulkan` 先出图再做首帧 → 视频
   - 第三方 GUI `h3-ncnn-Studio`（Windows，一键下模型 + LoRA）降低使用门槛
   - 与云端方案（Runway/Kling/即梦/Seedance）对比：本地胜在离线、私密、无按条费用，输在首装成本（硬盘）与速度
   - 学 ncnn 的 Vulkan 内存规划思路（权重分页、tile 调度）——对理解「大模型怎么塞进小显存」很有帮助

## 📚 与原文的核对

- 原文「nihui/h3-ncnn-vulkan 便携包，Win/Linux/macOS 都有，十几 MB」✅（还要注意 Linux 需 glibc 2.28+，macOS 是 universal）
- 原文「模型放到 models/h3」✅（默认 `models/h3`，可用 `-m` 改）
- 原文命令 `h3-ncnn-vulkan -p "雨夜电车" -s 832,480 -f 124 -o out.webm` ✅ 语法正确（注意 `-f 124` 是**帧数**不是秒；24fps 下 124 帧≈5.2 秒）
- 原文「显存跟着分辨率和帧数走，6GB 显存跑 832×480、5 秒一段」✅（约 2.9 GiB）
- 原文「内存 1.6 GB 够」✅（1408 MiB）
- 原文「1080p 基本别想」⚠️ 部分成立：短片段（56 帧）约 4.7 GiB 显存可跑，124 帧需约 9.3 GiB；10 秒以上确实很难
- 原文「模型 128GB / 完整 206GB」✅；另补充：Ref2VA 增约 70GB、FL2VA 增约 2.9GB，还需额外流式加载缓存空间
