# 10 · Pixelle-Video —— 输入一个主题，自动出一条短视频（AI 全自动短视频引擎）

## 📌 一句话定位

**输入一个主题 → 自动写文案 → 自动配图/配视频 → 自动合成语音解说 → 自动加 BGM → 一键合成视频**。零剪辑经验也能用，面向「日更口播/科普/情感/知识类竖屏短视频」的批量生产。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub（原地址） | https://github.com/AIDC-AI/Pixelle-Video （现跳转到 **ATH-MaaS/Pixelle-Video**，同一仓库已迁移） |
| 使用文档 | https://aidc-ai.github.io/Pixelle-Video/zh |
| Windows 整合包 | GitHub Releases（`AIDC-AI/Pixelle-Video/releases`，带 Windows 一键包） |
| 视频教程 | 官方 README 顶部 B 站视频（BV1WzyGBnEVp） |
| 技术底座 | **ComfyUI**（图像/视频工作流）、LLM（文案）、TTS（语音）、FFmpeg（合成） |

## ⭐ 热度与许可（核实于 2026-12-24）

- **Star**：31,069（约 3.1 万；2026-10 时 27.6k，增长快）｜ **Fork**：数千级
- **License**：**Apache-2.0**（允许商用与二次开发）
- **维护方**：AIDC-AI（阿里智能计算团队），现仓库归 ATH-MaaS 组织
- **版本节奏**：2025-12 起密集迭代，社区记录到 **v0.1.15**（2026-10），README 的「最近更新」以 2026-06 为最新条目（直连 API 媒体模型配置）
- **语言/栈**：Python、Streamlit（WebUI）、ComfyUI/RunningHub 工作流、uv 管理依赖

## 🛠 核心功能与亮点

### 全自动流水线
```
输入主题 → 文案生成 → 配图/配视频规划 → 逐帧处理 → 语音合成 → BGM → 视频合成
```

### 能力清单（官方 README）
- ✅ **全自动生成**：输入主题，自动生成完整视频
- ✅ **AI 智能文案**：根据主题创作解说词，无需自己写脚本
- ✅ **AI 生成配图**：每句话配上 AI 插图
- ✅ **AI 生成视频**：支持视频生成模型（如 WAN 2.1）生成动态画面
- ✅ **直连模型 API**：DashScope、OpenAI、Seedream、Seedance、Kling 等图像/视频服务（WebUI 里配供应商、Base URL、代理开关）
- ✅ **多种 TTS**：Edge-TTS、Index-TTS 等，支持多语言音色
- ✅ **背景音乐** 与 **多种视觉模板**
- ✅ **灵活尺寸**：竖屏（9:16）/横屏（16:9）等
- ✅ **多 LLM**：GPT、通义千问、DeepSeek、Ollama（本地）
- ✅ **原子能力可替换**：图像、视频、TTS、VLM 都能按需换（ComfyUI / RunningHub 工作流 或 直连 API）
- ✅ **扩展模块**（更新日志）：**数字人口播**、**图生视频**、**动作迁移**（上传参考视频+图片）、**自定义素材**（上传自己的照片/视频，AI 分析生成脚本）
- ✅ **批量与并发**：历史记录、批量创建任务、RunningHub 并发限制可配置、支持 RunningHub 48G 显存机器

## 📋 安装与使用步骤

### 路线一：Windows 一键整合包（零基础推荐）
1. 打开 GitHub Releases，下载 Windows 整合包（zip）
2. **解压到纯英文路径**（中文路径是旧版启动失败的头号原因）
3. 双击 `start.bat`，按提示填写必要信息（如邮箱/模型配置）
4. 浏览器会自动打开 WebUI（Streamlit），输入主题 → 生成

### 路线二：源码 + 纯 API（无 NVIDIA 显卡也能跑）
```bash
# 前置：安装 uv（Python 包管理器）与 ffmpeg
# macOS: brew install ffmpeg；Windows: choco/scoop 或官网下载

git clone https://github.com/AIDC-AI/Pixelle-Video.git
cd Pixelle-Video
uv sync                                # 或按仓库说明安装依赖
uv run streamlit run web/app.py        # 启动 WebUI（默认 http://localhost:8501）
```
在 WebUI 里：
- 配置 LLM（如 DeepSeek / 通义千问 / OpenAI，或本地 Ollama）
- 配置图像/视频供应商（DashScope / OpenAI / Seedream / Seedance / Kling 的 API Key 与 Base URL）
- 选择 TTS（Edge-TTS 免 Key，Index-TTS 需本地模型）
- 选择模板与画幅 → 输入主题 → 开始生成

### 路线三：本地全栈（有 NVIDIA 显卡）
1. 装好 **ComfyUI**（含所需图像/视频模型）
2. 部署 Docker 版或源码版 Pixelle-Video，指向本机 ComfyUI 地址
3. 可选：`docker compose` 一键起（社区有 compose 模板，注意镜像与端口）
4. 或在 WebUI 里选择 **RunningHub**（云端 ComfyUI，官方支持，48G 显存机器可按需调用）

> 部署路径差异较大，**以 https://aidc-ai.github.io/Pixelle-Video/zh 的当前文档为准**。

## 💻 系统与环境要求

| 路线 | 要求 |
|---|---|
| Windows 整合包 | Windows 10/11 64 位；解压路径纯英文；无需自己装 Python |
| 源码 + 纯 API | 任意系统（Win/macOS/Linux）；**uv**、**ffmpeg**、Python（uv 管理）；不需要显卡；需要 LLM 与图像/视频 API Key |
| 本地全栈 | **NVIDIA 显卡**（建议 8GB+ 显存，跑 WAN/视频模型需更多）+ ComfyUI + 相应模型文件 |
| 无卡但想用 ComfyUI | RunningHub 云端工作流（按量付费，支持 48G 显存实例） |
| 磁盘 | 本地模型动辄数 GB 到数十 GB，预留充足空间 |

## 🎯 适用场景与目标用户

- **自媒体/矩阵号**：每天批量出竖屏口播、科普、情感、冷知识视频
- **不会剪辑的新手**：只想「输入主题拿成片」
- **有 ComfyUI 的玩家**：用自己的工作流与模型换掉默认能力
- **电商/营销**：产品口播、数字人播报、图生视频、动作迁移
- 想低成本试水 AI 视频，又不想学 Remotion/代码的人

## ⚠️ 注意事项与限制

1. **成片质量取决于配置**：默认 Edge-TTS 音色与通用模板能出片，但「像个模板」；想有质感要换更好的 LLM（文案）、更好的图像/视频模型、自己的模板。
2. **依赖第三方服务**：多数画质升级都要 API Key（DashScope/OpenAI/Kling 等）或 RunningHub；这些按量计费，且需要网络。
3. **中文路径/符号路径会启动失败**（Windows 老问题），必须纯英文目录。
4. **占位素材与版权**：AI 生成图片/视频的商用许可，取决于你调的模型服务条款；BGM 也要用可商用来源。
5. **开源 ≠ 免费使用所有模型**：Apache-2.0 只覆盖代码，模型权重与服务另行计价。
6. **直接自动化发布有平台风控风险**：批量生成的同质化内容容易被限流，建议二次剪辑与人工润色。
7. **仓库迁移**：原 `AIDC-AI/Pixelle-Video` 已指向 `ATH-MaaS/Pixelle-Video`，克隆时用新地址；旧教程里的版本号/命令可能过期。
8. **数字人/动作迁移** 等新模块对显卡与模型要求更高，先跑通最小流程再加模块。

## 📖 学习建议与进阶方向

1. **第一天**：Windows 整合包或纯 API 模式跑一条 30–60 秒竖屏视频，观察「文案→配图→配音→合成」四段产物。
2. **第二天**：把 LLM 换成你信任的模型（如 DeepSeek/通义千问）；把 TTS 换成自己的克隆音色（配合 11 号 VoiceStudio）。
3. **进阶**：
   - 自己写模板（HTML/组件）替换默认视觉风格
   - 接 ComfyUI 工作流：用 LoRA、控制网等提升画面一致性
   - 批量生成 + 人工精选 + 二次剪辑，形成稳定产能（参考 08 号工作流）
   - 对比：OpenMontage（09，重流程与长片）、OpenMotion（03，重动效重制）、MoneyPrinterTurbo 类项目（同属「主题→短视频」）、剪映 AI 成片（闭源但省心）。

## 📚 与原文的核对

- 原文只给了项目地址 `github.com/AIDC-AI/Pixelle-Video`，其余信息全部由本篇补全。
- ✅ 地址有效（现重定向到 ATH-MaaS/Pixelle-Video）；Apache-2.0；★ 3.1 万；支持 Windows 整合包 / 源码 / Docker / RunningHub 多种部署；WebUI 基于 Streamlit（`uv run streamlit run web/app.py`）。
- 原文未提：三路线部署差异、需要 uv 与 ffmpeg、模型费用、中文路径问题 —— 已补全。
