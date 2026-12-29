# 08 · 一人视频生产工作流 —— 从逐字稿到 Remotion 成片（方法论 + 工具链）

> 原第 08 条不是某个工具，而是一套**实操流程**（原文是某视频的操作步骤总结）。本篇保留 6 步骨架，补齐每一步的**具体工具、命令与参考参数**，可直接照着跑。

## 📌 一句话定位

用「**人定方向 + AI 干体力活**」的方式批量生产带旁白、字幕、音效的解说视频：
**自己写逐字稿 → 给脚本标素材 → 做透明底小动画 → 开源 TTS 克隆配音 + Whisper 打时间戳 → 让 Agent 用 Remotion 渲染 → 免费音效库攒素材**。

核心心法（原文强调）：**经验类内容别让 AI 代写**，AI 只做校验、执行与拼接；体感好不好取决于你的脚本与素材。

## 🔗 全流程涉及的项目地址

| 环节 | 工具 | 地址 | 热度/许可（2026-12-24） |
|---|---|---|---|
| 成片渲染 | **Remotion**（用 React 写视频） | https://github.com/remotion-dev/remotion | ★ 81.2k，自定义许可（个人免费，公司商用需购买 Company License） |
| 配音（克隆） | **GPT-SoVITS** | https://github.com/RVC-Boss/GPT-SoVITS | MIT，1 分钟语料即可少样本克隆 |
| 配音（多语言/设计） | **VoxCPM2** | https://github.com/OpenBMB/VoxCPM | ★ 44.6k，Apache-2.0 |
| 配音（零样本/情感） | **IndexTTS-2.5** | https://github.com/index-tts/index-tts | ★ 25.6k，支持中/英/日/西/阿，细粒度情感控制 |
| 配音转字幕 | **Whisper**（或 faster-whisper / WhisperX） | https://github.com/openai/whisper | ★ 115.4k，MIT |
| 音效素材 | Mixkit | https://mixkit.co/free-sound-effects/ | 免费可商用（遵守其许可） |
| 音效素材 | Pixabay | https://pixabay.com/sound-effects/ | 免费可商用（Pixabay License） |
| 音效素材 | Freesound | https://freesound.org | CC 许可混杂，逐条看署名要求 |

> 原文写的「Miski」应为 **Mixkit**（拼写误差）。

## 🛠 六个步骤拆解

### 步骤 1｜写脚本（逐字稿）
- **自己写**旁白要念的每一句话；同时整理画面要展示的**提示词/说明**（以便后面 Agent 生成素材、做分镜）
- 结构建议：0–3 秒钩子 → 问题 → 3 个要点/故事 → 结论 + 行动号召
- AI 只用来**校验**：错别字、口语化、术语、逻辑跳跃；**不要让 AI 代写经验类内容**
- 产出物：一份 Markdown 脚本，每段带 `[镜头]`、`[画面提示词]`、`[时长预估]`

### 步骤 2｜标素材（降低返工）
- 在脚本对应段落**下方注明要用的素材文件名**（`demo-homepage.png`、`record-01.mp4`）
- 目的：避免 Agent「用错图、用错录屏」，改一处不用全片重查
- 大量截图/录屏可以**丢给 Agent 帮你归档命名**，但最后**必须自己抽查确认**
- 建议建立固定目录：
```text
project/
├── script.md
├── assets/
│   ├── images/      # 图片素材（按脚本段落编号：s01-hook.png）
│   ├── clips/       # 录屏/实拍
│   ├── animations/  # 透明底小动画（alpha webm/mov）
│   └── sfx/         # 自己攒的音效库
└── audio/           # 配音与 srt
```

### 步骤 3｜做小动画素材（透明底）
流程（原文）：
1. 平时攒一些静态图片
2. 让 AI 把它们变成**绿幕图**（背景纯绿）
3. 丢给**视觉/视频模型**（如支持图生视频的模型）生成动作
4. 在剪辑软件（剪映 / DaVinci / After Effects / Premiere）里**抠像**并导出带 **Alpha 通道**的素材（`.mov` ProRes 4444，或 `.webm` VP9 with alpha）
- 用法：作为「动作贴纸」叠在 Remotion 生成的版面上
- 参数建议：绿幕用 `#00FF00`，抠像时去除溢色（spill）；导出帧率与主项目一致（24/30fps）

### 步骤 4｜配音 + SRT 时间戳
**A. 选一个 TTS 克隆音色（本地部署）**

| 方案 | 特点 | 适合 |
|---|---|---|
| GPT-SoVITS | 1 分钟语料即可训练，生态成熟（WebUI 整合包多） | 中文为主，想训练固定音色 |
| VoxCPM2 | 多语言、音色设计 | 多语言/需要设计声音 |
| IndexTTS-2.5 | 零样本克隆、情感控制、中英日西阿 | 要求情绪起伏的解说 |

**B. 生成配音**
```bash
# 以 GPT-SoVITS 为例（整合包启动）
# 1) 上传参考音频 → 切片 → 降噪 → ASR 校对文本 → 训练 SoVITS/GPT 模型
# 2) 推理：输入逐字稿 → 生成 wav（batch 模式可整篇生成）
# 3) 语速/停顿调整：用生成的音频在剪辑或 ffmpeg 里做 atempo
```
**C. 配音转 SRT 时间戳（本地 Whisper）**
```bash
# 安装（任选）
pip install -U openai-whisper
# 或更快：pip install faster-whisper
# 或带词级对齐：pip install whisperx

# 生成带时间戳的字幕
whisper audio/voice.wav --language zh --model large-v3 \
        --output_format srt --output_dir audio/ \
        --word_timestamps True

# （可选）用术语表校正：让 Agent 读 script.md 对照 srt，
# 只改错别字与专业术语，不改时间戳；改完可用 ffmpeg/sed 回填
```
- 生成时**让 Agent 参考脚本校正专业术语**（ASR 对专有名词容易错）
- 字幕可再做断句：每行 ≤ 16 个汉字、显示时长 ≥ 1.2 秒

### 步骤 5｜让 Agent 跑 Remotion 成片
**先打 1–2 分钟样片确认风格，再铺完整条**（原文重点：别一上来就怼 16 分钟长片）。

```bash
# 新建 Remotion 项目（Node 18+）
npx create-video@latest
cd my-video
npm install
npm run studio     # 打开 Remotion Studio 预览

# 目录约定（建议）
# public/audio/voice.wav      → 用 staticFile('audio/voice.wav') 引用
# public/audio/voice.srt      → 字幕
# src/scenes/*.tsx            → 每个镜头一个组件
```
给 Agent 的指令模板：
```text
你是一名 Remotion 视频工程师。请基于以下输入完成成片：
- 脚本：script.md（每段已标注镜头、画面提示词、素材文件名）
- 素材：assets/ 下对应文件（见脚本标注）
- 音频：audio/voice.wav，字幕：audio/voice.srt
- 规格：1920x1080，30fps；先只渲染 s01–s03 约 90 秒样片
要求：
1. 每个镜头一个 <Sequence>，时长严格按 srt 时间戳
2. 字幕用 <Subtitle> 组件逐句上屏，样式统一
3. 音效从 assets/sfx/ 选择并放在时间轴对应位置（提前 4 帧入）
4. 不要改动 srt 文本与时间戳；不要使用未列出的素材
5. 完成后执行 npx remotion render src/index.ts Main out/sample.mp4 --frames=0-2700
```
渲染要点：
- `npx remotion render <入口> <组合ID> out.mp4 --concurrency=4`（按 CPU 核数调）
- 长片先 `--frames=起始-结束` 出样片，确认后整条渲染
- 渲染慢可考虑 Remotion Lambda / 云渲染（按量付费）

### 步骤 6｜音效与配乐
- **AI 合成音效成本高、效果一般**（原文结论），优先用免费可商用库：**Mixkit / Pixabay / Freesound**（注意 Freesound 逐条 CC 许可）
- 自己建「常用音效库」：转场 whoosh、点击 click、叮 success、警报 alert、环境底噪 loop……统一重命名并记录来源与许可
```text
assets/sfx/
├── whoosh-01.mp3        # mixkit, 免费可商用
├── click-soft.wav       # pixabay
├── success-ding.mp3     # mixkit
└── LICENSES.md          # 每个文件记来源 URL + 许可
```
- BGM 建议音量 -18 ~ -22 LUFS，旁白 -14 ~ -16 LUFS；旁白出现时 ducking（压低 -8 dB）

## 💻 系统与环境要求

| 环节 | 要求 |
|---|---|
| 脚本/素材 | 任意文本编辑器；素材管理用 Finder/Everything |
| 小动画 | 能图生视频的模型（云端或本地）+ 剪辑软件（剪映免费版即可抠像导出 Alpha） |
| TTS | **GPT-SoVITS / IndexTTS**：推荐 NVIDIA 显卡 8GB+（CPU 也能跑但慢）；VoxCPM2 / IndexTTS-2.5 官方提供整合包 |
| Whisper | 有 GPU 用 `large-v3` 快；只有 CPU 用 `faster-whisper` 的 `small/medium` 或 `distil` 模型 |
| Remotion | Node.js 18+；Chromium（Remotion 自带下载）；ffmpeg（Remotion 内置部分能力，系统装一份更稳） |
| 硬件 | 16GB 内存起步，渲染吃 CPU；4K 输出建议 32GB |
| 磁盘 | 素材 + 渲染缓存，建议预留 50GB 以上 |

## 🎯 适用场景与目标用户

- **单人/小团队知识博主**：每周更新长视频，想流程化、可复用
- **技术教程/产品讲解**：需要精确控制画面与文案（比「一句话生成」更可控）
- **不想露脸、想统一音色与人设**的创作者
- 会一点代码/愿意用 AI 编程 Agent 的人（Remotion 是 React 组件）

## ⚠️ 注意事项与限制

1. **不要全托给 AI**：原文明确「经验类内容别让 AI 代写，体感会很差」；脚本是你的核心竞争力。
2. **别一上来做长片**：先 1–2 分钟样片定风格、定字幕样式、定音效密度，再铺全片；否则返工成本极高。
3. **素材标注是防返工的关键**：Agent 最大的错误来源是「拿错图、用错录屏」，脚本里写清文件名。
4. **TTS 与版权**：克隆他人音色需获得授权；商用请确认所选模型/权重的许可（如 VoiceStudio 默认 OmniVoice 权重限非商用，见 11 号文档）。
5. **Remotion 商用许可**：个人/小团队免费；**公司使用需购买 Company License**（以 remotion.pro 条款为准）。
6. **字幕时间戳别让 AI 乱改**：ASR 出来的 srt 只做文本校正，时间戳必须保留，否则音画不同步。
7. **小动画的 Alpha 通道**：mp4 不支持透明，必须导出 `.mov(ProRes 4444)` 或 `.webm(VP9 alpha)`，Remotion 里才叠得上去。
8. **素材许可**：Freesound 每个文件许可不同（CC0/CC-BY/CC-BY-NC），商用前逐条确认并记录。
9. **渲染耗时**：16 分钟 1080p 视频在普通笔记本上可能渲染数小时，先估算再排期。

## 📖 学习建议与进阶方向

1. **最小闭环（1 天）**：30 秒脚本 → 一句 TTS → Whisper 出 srt → Remotion 三个镜头 → 出 MP4。
2. **第二周**：建立自己的素材命名规范与音效库；把 Agent 提示词固化成模板（或做成自己的 Skill，参考 06 号）。
3. **进阶**：
   - 学 Remotion 的 `Sequence` / `interpolate` / `spring` / `<Audio>` / `<Img>` 等核心 API；把常用版式封装成组件库
   - 用 **OpenMontage（09 号）** 或 **html-video（07 号）** 替代/补充 Remotion 环节，比较渲染速度与可控度
   - 字幕自动断句 + 关键词高亮（读 srt 词级时间戳）
   - 多语言版本：同一 Remotion 工程换 audio + srt 即可批量出多语种
   - 把「脚本→素材→配音→字幕→渲染」串成一条 `make` 或 Agent 工作流，实现「改一行脚本，重出一条片」

## 📚 与原文的核对

- 6 步流程与原文一致：写脚本 / 标素材 / 做小动画 / 配音+SRT / Remotion 成片 / 音效库 ✅
- 「GPT-SoVITS、VoxCPM2、IndexTTS-2.5」均真实存在（VoxCPM2 在 OpenBMB/VoxCPM，IndexTTS-2.5 在 index-tts/index-tts）✅
- 「Miski」→ 应为 **Mixkit**（原文拼写有误）
- 原文未提：Remotion 商用许可、Alpha 通道导出格式、Whisper 具体命令、素材许可差异 —— 已补全
