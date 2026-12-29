# 19 · esp-labs / esp32.fans —— 把 ESP32-S3 入门做成「浏览器里先玩通、再烧真板」的开源教程

## 📌 一句话定位

一套面向 **ESP32-S3** 的开源动手教程：网页端（**esp-labs-web**）用 **32 个实验 + 实时模拟器 + 3D 开发板 + 引脚图 + 逐行讲固件的代码阅读器**把「接线 → 烧录 → 看现象 → 读代码」串起来，配套固件仓库 **esp-labs** 里每个实验都是独立的 PlatformIO 工程。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| 教程站（原文所给域名） | https://esp32.fans/ （本机网络访问被重置，见下方说明） |
| 在线教程（仓库 README 给的正式地址） | https://esp-labs-web.vercel.app |
| 仓库主页（GitHub homepage） | https://ionloft.com/esp-labs |
| 网页教程仓库 | https://github.com/agharsallah/esp-labs-web |
| 固件仓库 | https://github.com/agharsallah/esp-labs |
| 作者 | agharsallah（GitHub） |

> **关于 esp32.fans**：2026-12-29 在本机直接访问返回连接重置（Cloudflare 侧），无法抓到页面正文；搜索引擎快照标题为「Labs · ESP32 Fans」，描述「A free, open guide to the ESP32-S3: hands-on labs you wire and flash on a real DevKitC-1, simulators to try without a board, a 3D board and pinout…」，与 `esp-labs-web` 仓库内容一致。仓库 README 里给出的官方入口是 `esp-labs-web.vercel.app`，仓库 homepage 指向 `ionloft.com/esp-labs`——**认准 agharsallah 的这两个仓库**，域名打不开时走上面的在线地址。

## ⭐ 热度与许可（核实于 2026-12-29）

| 仓库 | Star | Fork | License | 主语言 | 创建 / 最后 push |
|---|---:|---:|---|---|---|
| `agharsallah/esp-labs-web` | **1,444** | 226 | **MIT** ✅ | TypeScript (React 19 / Vite) | 2026-10-21 / 2026-12-21 |
| `agharsallah/esp-labs` | **101** | 30 | **MIT** ✅ | C++ (PlatformIO) | 2026-10-21 / 2026-10-30 |

- 网页端 README 标注：32 个 hands-on labs、3D 板卡（ESP32-S3 DevKitC-1）、实时引脚图、11–12 种界面语言（仓库徽章写 12 含 RTL，描述写 11）。

## 🛠 核心功能与亮点

### 1️⃣ 每个实验「先在浏览器里跑通」
- 每课一页：目标 → 占用的引脚（实时引脚图高亮）→ 接线 → 烧录命令 → 打勾步骤 → **模拟器**
- 在模拟串口监视器里输入命令（如 `blink`、`sos`、`level`），模拟固件会像真板子一样回应，没买板子也能先学

### 2️⃣ 代码阅读器（不劝退新手）
- **Read the code**：读取 `esp-labs` 固件真实源码（构建时同步）
- **Tour**：几行一组带你猜下一步；**Story**：按程序运行顺序从 `setup()` 走到每次调用；**Explore**：点哪行解释哪行
- 新 C++ 词汇每次 3 个，「phrasebook」会记住你学过的词

### 3️⃣ 固件仓库 esp-labs
- 每个实验是**独立 PlatformIO 工程**，覆盖显示、Wi-Fi、RFID/NFC、蓝牙 LE 等主题
- 共享套件库（kit libraries）、主机端测试（host tests）与配套 App

### 4️⃣ 其他
- 3D 开发板模型（部件逐个点亮）、可读版芯片数据手册、bench log（实验记录）
- 完全前端静态应用，可部署到 Vercel

## 📋 安装与使用步骤

### 路线 A：直接在线学（零安装）
1. 打开 https://esp-labs-web.vercel.app （或等 esp32.fans 恢复后用它）
2. 从实验地图挑一课 → 看接线与引脚 → 在模拟器里敲命令 → 完成后勾步骤
3. 卡住就点 **Read the code / Tour / Explore** 对照固件源码

### 路线 B：本地跑网页教程
```bash
git clone https://github.com/agharsallah/esp-labs-web.git
cd esp-labs-web
pnpm install     # 仓库要求 Node 24.14+ 与 pnpm
pnpm dev         # 本地开发服务器
```

### 路线 C：拿固件刷真板
```bash
git clone https://github.com/agharsallah/esp-labs.git
# 每个实验是独立 PlatformIO 工程：用 VS Code + PlatformIO 打开对应实验目录后编译烧录
```

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| 在线学习 | 任意现代浏览器；无需开发板和开发环境 |
| 本地跑教程站 | **Node 24.14+**、**pnpm** |
| 亲手接线烧录 | ESP32-S3 DevKitC-1（或兼容 S3 板）+ 对应外设；PlatformIO、USB 线 |
| 固件 | 各实验独立 PlatformIO 工程（Arduino/ESP-IDF 框架以工程配置为准） |

## 🎯 适用场景与目标用户

- **嵌入式/AI 硬件新手**：想低成本摸 ESP32-S3 又怕烧坏板子
- **教育/社团教学**：每课自带模拟器和代码讲解，可当课堂材料
- **做 AI 硬件的人**：先补 ESP32 基础，再去看 **20 号小智 xiaozhi-esp32** 这类完整项目
- **完全不做硬件**：可跳过——本条与 AI 视频主线基本无关

## ⚠️ 注意事项与限制

1. **只覆盖 ESP32-S3**：不是全系列 ESP32 教程；其他芯片（C3/S3/C6 等）请找对应资料。
2. **域名可达性未确认**：原文给的 `esp32.fans` 在本次核实中访问被重置，别把它当成唯一入口；认准 `agharsallah/esp-labs-web` 与 `esp-labs-web.vercel.app`。
3. **模拟器不等于真硬件**：时序、电平、外设兼容性仍以真板为准；部分实验需要额外电子元件才能做。
4. **两个仓库别混淆**：`esp-labs-web` 是教程站（React），`esp-labs` 是固件（C++/PlatformIO）；只 clone 一个是跑不完整的。
5. **更新频率不同**：网页端 12 月仍在更新，固件仓库 10 月底后未动，实验数量/内容可能不同步。
6. **原文只给了域名和一句话**：具体实验数量、语言数等均以仓库 README 为准（本机打不开官网，未能核对官网措辞）。

## 📖 学习建议与进阶方向

1. **先不改代码**：在模拟器里把前 5 个实验敲通，建立「引脚 → 命令 → 现象」的直觉。
2. **再读固件**：用代码阅读器的 Tour 模式跟一遍 `setup()`/`loop()`，把 C++ 常见词过一遍。
3. **然后上真板**：买一块 ESP32-S3 DevKitC-1，从点灯、串口、Wi-Fi 三个实验开始烧录。
4. **延伸**：
   - 想做完整 AI 硬件产品：**20 号小智 xiaozhi-esp32**（离线唤醒、声纹、MCP、云边协同）
   - 想做电路/3D 设计入门：**32 号 Tinkercad**（浏览器里的 3D 建模与电路仿真）
   - 想理解「Skill 化教程」怎么让 Agent 当老师：对照 **17 号 Animation Handbook** 的 Copy prompt 思路

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| 「网站是 esp32.fans」 | ⚠️ 本机访问连接被重置，未能打开；搜索快照标题与 `agharsallah/esp-labs-web` 一致；仓库官方在线地址为 `esp-labs-web.vercel.app` |
| 「代码开源在 GitHub 上，搜 esp-labs 就能找到对应仓库」 | ✅ 存在 `agharsallah/esp-labs`（固件，★101，MIT）与 `agharsallah/esp-labs-web`（教程站，★1,444，MIT）；注意 GitHub 上有多个叫 ESP32-LABs 的无关仓库，**认准 agharsallah** |
| （原文未给内容规模） | ✅ 补全：网页端 32 个实验、实时模拟器、3D 开发板、引脚图、代码阅读器、11–12 种语言 |
