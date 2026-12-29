# 04 · Freefall —— 「说话，它就动手」的 Mac 语音 + 屏幕 Agent

## 📌 一句话定位

一个开源的 macOS **语音+屏幕操作智能体**：按住快捷键说话，它一边看你屏幕一边理解指令，调用任意大模型（OpenAI / Anthropic / Gemini / OpenRouter / 本地 Ollama 等）规划步骤，然后**真的帮你点鼠标、敲键盘**。官方自称 *"The #1 open-source alternative to OpenAI Skydive. Talk, it clicks."*

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/walidboulanouar/freefall |
| 官网 / 一键安装页 | https://walidboulanouar.github.io/freefall ｜ 备用域名 freefall.run |
| 下载（唯一官方渠道） | https://github.com/walidboulanouar/freefall/releases （附 `SHA256SUMS`） |
| 防钓鱼提示 | 官方提醒：README 的副本可能指向假的仓库/站点，**只认上面两个下载来源**，并校验 SHA-256 |

## ⭐ 热度与许可（核实于 2026-12-24）

- **Star**：41,705（约 4.17 万，原文说「才出来几天」，现已爆火）｜**Fork**：6,972
- **License**：**MIT**
- **当前版本**：**v0.3.0**（2026-12-17），同日发布 Mac / Windows / Linux 三端
- **语言/栈**：Swift（菜单栏 App）+ Python（brain，需要 Python 3.11+ 或 uv）
- **社区动态**：更新极快，命令行参数与界面仍在变；Homebrew cask **尚未发布**（官方说明）

## 🛠 核心功能与亮点

**交互形态**
- 菜单栏 App，**按住说话**（默认 `⌃Space`，多键盘布局的 Mac 上默认 `⌃⇧Space`，因为该组合被系统占用切输入法），松开即执行
- 屏幕上的「伴生浮层」会显示**它准备在哪里动手**
- 四种输入模式：
  - **Dry-run（演练）**：只规划、标出落点，不点击
  - **Background（默认）**：在后台操作，你的鼠标不被抢走
  - **Drive（驾驶）**：接管鼠标键盘直接操作
  - **Guide（引导）**：只解释、指点和画圈，永不动手

**模型与架构**
- **任意模型**：用 `vendor:model` 字符串选择供应方（OpenAI、Anthropic、Gemini、OpenRouter、Ollama、LM Studio、vLLM 或任何 OpenAI 兼容服务）；**也能直接用你已登录的 ChatGPT 计划（经 Codex CLI）而不填 API Key**
- **双模型分工**：大模型负责规划（Planner），快速**决策模型**（Decision）负责「这是不是在跟我说话 / 这步完成没 / 这动作危险吗 / 计划过期没」等短问题，省 token、降延迟
- **即时命令零模型调用**：如 "scroll down"、"next tab"、"zoom in"、"press cmd+t"、"click"、"type hello"、"open Safari" 以及滚动后的 "again / a little more"，约 1 毫秒执行，不花钱
- **Live 模式（预览）**：常驻语音+屏幕实时会话（Gemini Live 默认 / OpenAI Realtime 可配），边听边看边动手
- **MCP Server**：`freefall mcp` 让 Claude Code / Codex / Cursor 等**其他 Agent 也能看屏幕、发指令、起任务**，共用同一套安全闸
- **Brain Server**：`freefall serve` 在本地 WebSocket（默认 `ws://127.0.0.1:8765/v1/session`）跑规划器+决策模型+安全闸，Mac App 把画面与音频流给它
- **本地语音识别可选**：`--stt whisper-local` 走本机 whisper.cpp，音频不出本机（会关闭 Live 模式）
- **Per-app 备注**：最多 10 个 App、每个 5 条备注，只在目标 App 在前台时随请求发送（存放在 `~/.freefall/app-notes.json`）

**安全设计**
- **安全闸**：发送、删除、付款、输入密码前**必须你确认**
- **连按两次 Esc 立刻急停**；碰鼠标/键盘可暂停当前请求
- 命令行默认是 dry-run，要加 `--live` 才会真动手
- API Key 存在**登录钥匙串**，只作为环境变量交给本地 brain 进程，不写文件、不写日志、不走网络
- **Private 模式**：只采集你选定的 App，窗口外的画面打码；**密码框内容永不读取**

## 📋 安装与使用步骤

### 方式一：一行命令（推荐，先校验 SHA-256，无需 sudo）
```bash
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
# 校验通过后安装 Freefall.app 并自动清掉 quarantine，直接可开
# 想先看脚本再执行：先 curl -fsSL <url> -o install.sh，读一遍再 sh install.sh
```

### 方式二：DMG 手动安装
1. Releases 下载 `Freefall-macOS.dmg` → 拖进「应用程序」
2. **首次打开会被系统拦截**（尚未用 Apple Developer ID 签名）：
   **系统设置 → 隐私与安全性 → 「仍要打开」**（macOS 14 也可右键 App → 打开）。只需一次。
3. 也可核对 `SHA256SUMS` 后自己执行 `xattr` 清除隔离属性

### 首次配置（按引导）
1. 引导页先让你体验一次 **dry run**：对 "scroll down" 这类即时命令做规划，不调模型、不要权限、不抓屏、不出网
2. **授予三项权限**：
   - **屏幕录制 / 屏幕与系统音频录制**
   - **辅助功能（Accessibility）**（macOS 27.3 之后该页改叫 *System & App Protection Override*）
   - **麦克风**（部分机器还需要 **输入监控 Input Monitoring**，仅在系统拒绝监听 tap 时）
   > ⚠️ 开完「屏幕录制」后必须 **退出并重开 Freefall** 才生效（macOS 只对新启动进程应用该权限）
3. **选模型并粘贴 Key**（存登录钥匙串）；没 Key 可选 **Demo**（脚本化模型，不联网），或选 **Local**（本机 Ollama）
4. 再跑一次 **dry-run**：在真实屏幕上规划，浮层标出会点的位置，**不点击**
5. 确认无误后切到 **Background** 或 **Drive** 正式使用

### 方式三：从源码（需要 Xcode Command Line Tools + Python 3.11+ 或 uv）
```bash
xcode-select --install        # 只需 CLT，不用装 Xcode
git clone https://github.com/walidboulanouar/freefall.git
cd freefall
make app                      # 或 make brain-only（不构建 App）
# 手动方式：
# python3 -m venv .venv && source .venv/bin/activate
# pip install -e ".[dev]"      # 要麦克风再加 ,voice → ".[dev,voice]"
make doctor                   # 体检：权限、Key（仅名称）、模型可用性、待修项
make demo                     # 脚本化 dry-run，无需 Key
```
> 频繁重编译请用 **`make app-stable`**：首次会创建自签名身份并固定签名，之后重新构建不会让已授予的权限失效（每次 ad-hoc 签名都会变，权限会悄悄失效）。

### 命令行（headless）
```bash
export OPENROUTER_API_KEY=...
freefall run --dry-run --text "search for Jev in the browser"
# 确认无误后去掉 --dry-run 或加 --live
# 体检：
freefall doctor --ping --ping-spec gemini:YOUR_MODEL_ID
```
日志：`~/Library/Logs/Freefall/brain.log`；就绪状态文件 `readiness.json`（不含 Key 和文本）。

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| 系统 | **macOS 14 或更高**；**仅 Apple Silicon（M 系列）**，**不支持 Intel Mac** |
| Windows / Linux | **预览版**：Windows MSI（未签名）、Linux x64 AppImage（`chmod +x` 后运行；安装脚本会放到 `~/.local/bin/freefall`） |
| Python | 从源码运行需 **Python 3.11+** 或 `uv`；Xcode Command Line Tools |
| 模型 | 任一支持的服务商 Key，或本机 Ollama/LM Studio/vLLM，或已登录的 ChatGPT（Codex CLI） |
| 硬件 | 无独显要求；屏幕流+语音会持续占用少量网络与 CPU |
| 离线演示 | `freefall brain --provider fake:demo --decider local` + `freefall client --fake --mode dry-run --text hi` |

## 🎯 适用场景与目标用户

- 想体验「语音指挥电脑」的 AI 尝鲜者、效率极客
- 重复性 GUI 操作（填表、按固定步骤点某个内部系统、批量点击）的重度用户
- 隐私敏感又想用 Agent：可切 **whisper-local** 本地 STT + **Ollama** 本地模型 + **Private 模式**（只抓单个 App）
- 开发者：用 `freefall mcp` 让 Claude Code 等 Agent 获得「看屏幕/操控电脑」的能力，或用 CLI 写自动化脚本
- 播客/演示：Live 模式边讲边操作

## ⚠️ 注意事项与限制

1. **安全边界要想清楚**：Agent 会真的操作你的电脑。首次务必用 **Dry-run** 跑通，确认落点；敏感操作（付款、删除、改密码）它虽会确认，但**不要让它长时间无人值守**。记住 **连按两次 Esc 急停**。
2. **未签名**：首次打开需手动放行；公司 MDM 管控的 Mac 可能不让打开。
3. **权限必须给到 Freefall 本体**：把屏幕录制/辅助功能/麦克风给 Terminal、iTerm、Cursor 或 VS Code 对 `Freefall.app` **无效**（只有用命令行 `freefall run` 时才需要给终端）。
4. **重编译会导致权限失效**：用 `make app-stable` 固定签名；切换安装方式（ad-hoc → 稳定签名）要再授一遍权限。
5. **云端数据流向**：开启时会把**屏幕画面帧 + 语音**发给你选定的模型服务商（OpenAI/Anthropic/Gemini 等）；Live 模式更会持续流麦克风。**涉密屏幕/密码界面请用 Private 模式并避免 Live**。
6. **有费用**：屏幕流按帧调用大模型，token 消耗不低；先用即时命令（不花钱）+ dry-run。
7. **项目早期**：Homebrew 未发布、接口和界面变动快、Intel Mac 不支持、Windows/Linux 仅预览。以 Releases 与仓库最新说明为准。
8. 用一键脚本前建议先审视脚本内容（`curl | sh` 通用风险）；官方也要求比对 `SHA256SUMS`。

## 📖 学习建议与进阶方向

1. **第一天**：装好 → Demo 模式 → 只用**即时命令**（scroll down / open Safari / press cmd+t）熟悉模式切换。
2. **第二天**：接入一个便宜快速的模型（Gemini Flash / OpenRouter 小模型）→ 用 Dry-run 观察「规划 → 决策」过程 → 再试 Background 模式。
3. **进阶**：
   - 调 `freefall.toml`：切换 Planner/Decision 模型、`--stt whisper-local`、per-app notes（给某 App 固定操作规范）
   - 通过 **MCP** 把 Freefall 接进 Claude Code/Codex，做「Agent 助手 + 屏幕执行器」组合
   - 自己跑 `freefall serve`（换端口/远程 brain），看懂 Local WebSocket 协议与安全闸实现
   - 对比：OpenAI Computer Use / Gemini Computer Use 类云端 agent（闭源、按次收费）、Apple 自带「语音控制」（只能听固定命令、不懂语义）；Freefall 的差异是**本地编排 + 可换任意模型 + 开源可审计**。

## 📚 与原文的核对

- 原文：M1+ / macOS 14+、Windows 与 Linux 仅预览 ✅（原文写「Apple Silicon 的 Mac（M1 及以上），macOS 14 或更高」，官方明确 **Intel 不支持**）
- 原文：一行命令 `curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh` ✅（原文说会先校验 SHA-256 再装，正确）
- 原文：首次被拦 → 隐私与安全性 → 「仍要打开」 ✅
- 原文：三项权限 屏幕录制、辅助功能、输入监控 → 官方主列是 **屏幕录制、辅助功能、麦克风**（输入监控仅在其中一种情况下需要）；「开完屏幕录制要退出重开」✅ 原文正确
- 原文：模型 + API Key 存钥匙串、有 Demo 模式、可先 Dry-run、再切后台/驾驶模式 ✅ 全部正确；补充了 **Guide 模式、Live 模式、MCP、CLI、Private 模式**
- 原文：项目才出来几天 → 现 **4.17 万星、v0.3.0、MIT**，仍属早期高速迭代项目
