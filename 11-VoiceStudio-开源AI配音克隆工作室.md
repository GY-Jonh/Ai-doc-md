# 11 · VoiceStudio —— 开源、完全本地运行的 ElevenLabs 替代（配音 / 克隆 / 有声书）

## 📌 一句话定位

**不用独显、CPU 能跑、完全本地、免费开源**的 AI 配音工作室：声音克隆（5–15 秒参考音频）、声音设计（用文字描述造声音）、视频配音/口型、听写、转写、有声书制作，覆盖 **646 种语言**，Windows / macOS / Linux 桌面 + Android / iOS + Docker 全平台。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/debpalash/VoiceStudio |
| 官网 / 一键安装 | https://voicestudio.sh |
| 中文社区译版 | https://github.com/bayshier/voicestudio-zh （★ 600+，AGPL-3.0，中文说明；非官方） |
| 镜像仓库 | https://github.com/VoiceStudio-Labs/VoiceStudio （官方 Mirror，Issue/PR 请提到主仓库） |
| iOS App | App Store（id6825961700）或 GitHub Releases 下载 IPA 侧载 |
| 作者 | debpalash（社区显示原名 OmniVoice / OmniVoice Studio，Docker 镜像仍叫 `omnivoice`） |

## ⭐ 热度与许可（核实于 2026-12-24）

- **Star**：**134,751**（约 13.5 万，原文 128.7k 是较早快照）｜**Fork**：15,110（原文 14.5k）
- **License**：**AGPL-3.0**（应用代码）
- **创建**：2026-04-09 ｜ 主语言：Python ｜ 每日活跃提交
- **商业化（Pro / Cloud）**：官方提供闭源桌面版 + 账号服务（含 **商业授权**、7 天全额退款）；官方原话：**AGPL-3.0 的开源版本身仍可免费，包括按其条款商用**；但**两种许可都不覆盖模型权重** —— **默认的 OmniVoice 权重仅限非商业使用**
- **技术栈**：Electron 桌面端 + 本地推理引擎（GGUF / ONNX / PyTorch），支持 Vulkan（AMD/Intel/NVIDIA）、CUDA、Metal(MPS)、ROCm（Windows 可选）

## 🛠 核心功能与亮点

| 能力 | 说明 |
|---|---|
| **声音克隆** | 上传/录一段清晰参考音频即可克隆；官方引导里提到 **5–15 秒**即可（越长越稳）；可本地管理多个声音 |
| **声音设计（Voice Design）** | 不需要参考音频，**用文字描述**生成新声音（年龄、口音、语气、情绪） |
| **OmniVoice 模型** | 内置/默认的零样本 TTS 引擎，**600+ 语言**（产品整体标称 **646 种语言**）；默认权重非商用 |
| **有声书 / 长文朗读** | 导入文本 → 调语速/音量 → 生成带章节的有声书；支持批量 |
| **视频配音 / Dubbing** | 给视频换语言配音（配合转写与时间轴） |
| **听写 / 转写（Dictation & Transcription）** | 语音转文字、会议/音频转写 |
| **情感与拟声** | 支持笑声、耳语等行内反应；官方推荐 **Fish Audio Drama 3** 模型 | 
| **模型管理** | 应用内按显存/硬件自动推荐模型文件，可下载/切换多个本地引擎（OmniVoice、CosyVoice、IndexTTS、Fish 等）；自动选择或手动指定 |
| **隐私** | 完全本地、离线可用（除首次下载模型）；不强制账号 |
| **安装极简** | macOS：Homebrew cask；Windows：PowerShell 一行；Linux：一行脚本 / AUR / deb / snap / Nix；Docker：GHCR / Docker Hub；**还能把提示词交给电脑 AI 助手自动装** |
| **跨平台** | Windows 10/11 x64、macOS 13.3+（Apple Silicon）、Linux、Android 10+（预览）、iOS/iPadOS 17+（预览）、Docker |

## 📋 安装与使用步骤

### macOS（Apple Silicon，macOS 13.3+，本地引擎用 Metal/MPS）
```bash
# 方式 A：Homebrew Cask（官方推荐）
brew tap debpalash/tap
brew trust --cask debpalash/tap/voicestudio
brew install --cask debpalash/tap/voicestudio

# 方式 B：一行脚本
curl -fsSL https://voicestudio.sh/install | sh
# 指定版本 / 当前 main / 卸载（保留数据）
# curl -fsSL https://voicestudio.sh/install | sh -s -- --version X.Y.Z
# curl -fsSL https://voicestudio.sh/install | sh -s -- --main
# curl -fsSL https://voicestudio.sh/install | sh -s -- --uninstall

# 方式 C：Releases 下载 DMG
```
> macOS 若提示「**VoiceStudio is damaged and can't be opened**」，那是 **Gatekeeper 拦截**（不是下载损坏），按官方文档 `docs/install/macos.md#gatekeeper-quarantine` 处理。

### Windows（10/11 x64；CUDA、可选 ROCm、或纯 CPU）
```powershell
irm https://voicestudio.sh/install.ps1 | iex
# 或下载 Releases 里的 Windows 安装器；Windows on ARM 为实验性（CPU 仿真）
```

### Linux
```bash
curl -fsSL https://voicestudio.sh/install | sh     # 一行脚本
# 或：AUR（Arch）、.deb（sudo apt install ./VoiceStudio-*-linux-x64.deb）、snap、Nix
```

### Docker（无桌面环境 / 服务器）
```bash
docker run -d --name omnivoice \
  -p <端口>:<端口> \
  --gpus all \                     # 有 NVIDIA 显卡时
  palashdeb/omnivoice-studio:stable # 或 GHCR 镜像
# 详细 NVIDIA / AMD ROCm / Compose 见 docs/install/docker.md
```

### 手机端（预览）
- **Android 10+**：下载 APK（`adb install -r VoiceStudio-*-android.apk`），或 Obtainium / F-Droid 仓库；首次下载模型后**离线可用**
- **iOS / iPadOS 17+**：App Store 安装，或下 IPA 自签侧载；下载模型后离线可用

### 首次使用（5 步）
1. 打开应用 → 它会先**征求同意再下载模型**（按你的显存推荐模型文件）
2. **声音克隆**：选已有声音或「添加参考音频」（把 5–15 秒清晰人声拖进去）→ 输入文本 → 生成
3. **声音设计**：不选参考音频，直接写描述（如「18 岁青年男声、温柔语气」）→ 生成
4. **有声书**：导入文本 → 设语速/音量 → 批量生成
5. **视频配音**：导入视频 → 转写 → 翻译/改稿 → 生成配音；导出

### 用 AI 助手自动安装（原文提到的「一键安装」）
把类似这样的提示词发给你的电脑 AI 助手即可（它会执行安装脚本 / 下载客户端）：
```text
请帮我在这台电脑上安装 VoiceStudio（开源 AI 配音工具）：
参考 https://github.com/debpalash/VoiceStudio 的 README，
按我的系统（macOS Apple Silicon / Windows x64）用官方安装方式装好，
完成后告诉我桌面图标在哪、首次打开需要下载什么模型。
```
> 注意：屏幕录制/磁盘等系统权限只有你自己能授予，AI 助手无法代劳。

## 💻 系统与环境要求

| 平台 | 要求 |
|---|---|
| macOS | **macOS 13.3+，Apple Silicon**（Metal/MPS 本地推理）；Homebrew / DMG / 脚本 |
| Windows | **Windows 10/11 x64**；NVIDIA CUDA（推荐）、AMD ROCm（可选、仅部分 RDNA2 RX 6000：gfx1030/1031/1032，RX 6500 XT 除外）、**纯 CPU 可用**；ARM 实验性 |
| Linux | x64；安装脚本 / AUR / deb / snap / Nix；原生 GGUF 引擎支持 Vulkan（AMD/Intel/NVIDIA） |
| Android | 10+（预览，端上离线） |
| iOS | 17+（预览，端上离线） |
| Docker | NVIDIA / AMD ROCm / Compose |
| GPU | **不需要独显**：官方明确「No GPU? The app is fully usable on the CPU, just slower.」；有显卡则按显存自动选模型，小显卡也能回退 CPU |
| 磁盘 | 模型数百 MB 到数 GB（按引擎不同），建议预留 10GB+ |

## 🎯 适用场景与目标用户

- **视频/口播创作者**：给 08 号工作流的 Remotion 成片配音、克隆固定人设音色
- **有声书 / 播客 / 课程制作**：长文本批量朗读，多语言版本
- **多语言出海**：给已有视频做配音/翻译（646 种语言）
- **隐私敏感用户**：合同、医疗、内部资料不想上传云端
- **无独显的普通用户**：CPU 也能跑的本地 TTS
- 想替代 ElevenLabs 订阅（$5–$330/月）的个人与小团队

## ⚠️ 注意事项与限制

1. **许可最容易踩坑**：
   - **代码 AGPL-3.0**：可用于商业项目，但分发/提供修改版服务需开源修改部分；官方另卖**商业授权**（Pro/Cloud）用于闭源集成。
   - **模型权重不跟代码走**：**默认 OmniVoice 权重仅限非商业使用**；其他引擎（Fish Audio、CosyVoice、IndexTTS 等）各有自己的许可，商用前逐个确认。**「代码开源」≠「生成内容一定能商用」**。
2. **克隆他人声音需授权**：未获许可克隆真人音色（尤其公众人物）可能侵犯声音权/人格权，平台也会限流。
3. **CPU 能用但慢**：长文本有声书用 CPU 需要耐心；想快用 GPU 或选更小的模型文件。
4. **macOS 安装提示「已损坏」**= Gatekeeper（官方有专门修复文档），不要以为文件坏了。
5. **模型自动下载**：首次会下载模型（需要网络与磁盘）；App 会先征求同意。
6. **Windows AMD 支持有限**：ROCm 仅部分 RX 6000 系显卡，RX 6500 XT 明确不支持。
7. **移动端为预览**：Android/iOS 功能与稳定性弱于桌面端，长文本建议在桌面端做。
8. **名称混淆**：仓库/应用名从 OmniVoice 演进为 **VoiceStudio**，Docker 镜像名、bundle 仍保留 `omnivoice` 字样；社区有多个同名/镜像仓库，**认准 debpalash/VoiceStudio 主仓库**。
9. **「128.7k Star、8908 次提交」等数据会变**：看 GitHub 实时数据。

## 📖 学习建议与进阶方向

1. **第一天**：装好 → 用内置示例声音生成一段 30 秒中文 → 试一次「声音设计」。
2. **第二天**：录 10–15 秒干净人声（无伴奏、无混响、近麦）做参考 → 克隆 → 生成整篇文章；对比不同引擎（OmniVoice / CosyVoice / IndexTTS）的效果与速度。
3. **进阶**：
   - 与 08 号工作流串联：TTS 出 wav → Whisper 出 srt → Remotion 成片
   - 有声书：章节切分 + 批量队列 + 元数据（作者/封面/章节）打包
   - 多语言出海：一次转写，多语配音 + 字幕
   - 接自家后端：用其本地 HTTP/CLI 能力（或 ComfyUI 工作流）做批量生产；或用 Docker 部署到 NAS
   - 想完全离线+可控：本地模型 + Linux + Docker；想最省事：桌面端 + 默认模型
   - 对比：ElevenLabs（云端、音质标杆、按字符计费）、Fish Audio / IndexTTS-2.5（纯模型，需要自己搭界面）、GPT-SoVITS（需训练，适合单一固定音色）、CosyVoice（阿里，工程化强）。

## 📚 与原文的核对

| 原文 | 核实 |
|---|---|
| 无需独显、CPU 可跑、本地免费、支持 646 种语言 | ✅ 官方：CPU 完全可用（只是慢）；本地优先；646 languages |
| GitHub 128.7k Star、Fork 14.5k、AGPL-3.0 | ✅ 现 13.5 万★ / Fork 1.51 万；AGPL-3.0 正确；「8908 次提交」为当时快照（提交数随维护变化） |
| 上传 5–15 秒清晰语音即可克隆音色 | ✅ 官方引导为「参考录音」；12–15 秒效果更稳，5 秒为下限 |
| 导入文本、调语速音量生成有声书 | ✅ |
| 内置 OmniVoice 模型，零样本，600 多种语言，默认权重仅限非商业使用 | ✅ 完全正确，这是最重要的限制 |
| 无需参考音频，输入年龄、口音、语气生成新声音 | ✅ Voice Design |
| 覆盖 Windows/macOS/Linux 桌面端 + Android/iOS | ✅ 桌面三端正式；Android 10+ / iOS 17+ 为 **预览** |
| 把提示词交给电脑 AI 助手自动安装，双击图标使用 | ✅ 官方支持「with a coding agent」安装（但权限仍需本人授予） |
| 原文「4. 金句总述与下载链接、调用提示词...」 | 原文此处截断，只给了下载/安装信息，已由上表与安装章节补全 |
