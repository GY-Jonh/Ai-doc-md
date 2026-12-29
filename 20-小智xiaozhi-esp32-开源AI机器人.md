# 20 · 小智 xiaozhi-esp32 —— 一块 ESP32 自己烧出来的开源 AI 硬件

## 📌 一句话定位

小智 AI 的**官方开源 ESP32 硬件端参考实现 + 通信协议规范**：设备端负责离线唤醒、录音与回声消除（AEC）、Opus 编解码、屏幕表情、按需拍照与本地外设 MCP；云端（默认 [xiaozhi.me](https://xiaozhi.me) 或自建）负责语音/视觉理解、大模型生成与外部工具编排——智能玩具、桌面陪伴机器人、智能家居、穿戴设备都能用它做。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/78/xiaozhi-esp32 |
| 云平台（默认接入） | https://xiaozhi.me （个人注册可免费用 Qwen 实时模型） |
| 文档 | https://docs.xiaozhi.me/zh/ （选板、刷固件、协议、音频与 AEC） |
| 仓库内关键文档 | `README_zh.md`、`docs/mqtt-udp_zh.md`（生产默认）、`docs/websocket_zh.md`（开发调试）、`docs/ota_zh.md`、`docs/mcp-usage_zh.md`、`docs/mcp-protocol_zh.md` |
| 生态仓库 | `78/xiaozhi-sf32`（思澈蓝牙芯片）、`78/xiaozhi-assets-generator`（自定义资源）、`QuecPython/solution-xiaozhiAI`（移远） |

## ⭐ 热度与许可（核实于 2026-12-29）

- **Star**：**35,296**（原文写 30.7k，已过期）｜ **Fork**：8,693 ｜ 主语言：**C++**
- **License**：**MIT** ✅
- **创建**：2024-08-31 ｜ **最后 push**：2026-12-28（非常活跃）
- **最新 Release**：**v2.6.1**（2026-12-24）

## 🛠 核心功能与亮点

### 1️⃣ 硬件端能力（本仓库）
- **离线语音唤醒**：基于 ESP-SR，支持自定义唤醒词
- **声纹识别**：基于 3D Speaker 识别当前说话人身份
- **实时全双工语音**：音频采集 + 设备端 AEC + Opus 编解码（需硬件支持 AEC，见 `main/audio/README.md`）
- **屏幕表情 / 按需拍照上传**：带屏板型可显示表情，摄像头可按需拍照送给视觉理解
- **设备端 MCP**：本地控制音量、灯光、电机/舵机、GPIO，也能通过云端 MCP 控制智能家居、PC 桌面、知识搜索、邮件等
- **联网与配网**：默认 MQTT + UDP 加密音频流（生产）/ WebSocket（开发）；支持 Wi-Fi 热点与 BluFi 配网
- **界面语言**：当前 README 写 **41 种**（原文 39 种），语音提示优先本地资源、缺失回退英文

### 2️⃣ 芯片与板型
- 官方 README 列出的芯片平台：**ESP32、ESP32-C3、ESP32-C5、ESP32-C6、ESP32-S3、ESP32-S31、ESP32-P4**（7 个，原文写 6 个）
- 仓库贴出照片的板卡包括：**立创·实战派 ESP32-S3、乐鑫 ESP32-S3-BOX-3、微雪 ESP32-S3-Touch-AMOLED-1.8** 等；完整板型与固件变体清单见 `docs.xiaozhi.me/zh/hardware/supported-boards.html` 与 Releases 预编译清单
- 跨平台客户端：思澈 SiFli、移远 QuecPython、Linux、Android 等

### 3️⃣ 云边协同
- 云端提供实时对话、情绪化人设、**声音复刻**、长期记忆、知识库与视觉理解
- 设备默认连 xiaozhi.me 官方服务；也可按公开协议接自建服务端

## 📋 安装与使用步骤

### 路线 A：零开发环境体验（推荐新手）——直接刷固件
1. 打开 https://docs.xiaozhi.me/zh/firmware/flashing.html 看新手烧录教程
2. 按板型和屏幕规格在 https://docs.xiaozhi.me/zh/firmware/downloads.html 找预编译固件（或 Releases 最新清单）
3. 烧录后设备连 xiaozhi.me，**注册个人账号即可免费用 Qwen 实时模型**（README 明确写明）

### 路线 B：本地编译烧录（深度定制）
```bash
git clone https://github.com/78/xiaozhi-esp32.git
cd xiaozhi-esp32
# 1) 安装 ESP-IDF v6.0.1+，强烈推荐 release/v6.1 分支（不是 v6.1 发布 tag）
# 2) 在 ESP-IDF 目录导出环境后：
idf.py set-target esp32s3      # 按你的板子换 target
idf.py menuconfig              # 选板型 / 屏幕 / 语言
idf.py build flash monitor
```
> 版本要求：项目现要求 **ESP-IDF v6.0.1 或以上**，推荐 `release/v6.1`，**不再支持 ESP-IDF 5.x**；ESP32-S31 变体需要 IDF 6.1+。切换 SDK 后执行 `git submodule update --init --recursive`、重新 `export.sh`，并在项目里 `idf.py fullclean` 再编。

### 路线 C：接入自己的服务器
按 `docs/mqtt-udp_zh.md`（生产默认）与 `docs/websocket_zh.md`（开发调试）实现协议，设备可改用自建后端。

### 路线 D：自定义唤醒词 / 字体 / 表情 / 背景
使用 `78/xiaozhi-assets-generator` 生成资源，按 `docs/custom-assets.md` 处理 `assets` 分区与合包烧录。

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| 硬件 | 任一受支持的 ESP32 系列板卡（带屏/摄像头/AEC 的板型体验更完整） |
| 开发环境 | **ESP-IDF ≥ v6.0.1**（推荐 `release/v6.1`），Python/CMake/工具链随 ESP-IDF 安装 |
| 网络 | 2.4GHz Wi-Fi；设备需能访问 xiaozhi.me 或你的自建服务端 |
| 账号 | 用官方云需注册 xiaozhi.me（免费额度看官方说明） |

## 🎯 适用场景与目标用户

- **AI 硬件爱好者**：想做自己的语音陪伴机器人、会说话的毛绒玩具、桌面小助手
- **创客/教师**：开源协议 + 多板型 + 活跃更新，适合课程与竞赛
- **产品原型验证**：想快速验证「语音 + 视觉 + MCP 控制」硬件交互
- **纯软件开发者**：可只看协议文档，做自建服务端或客户端

## ⚠️ 注意事项与限制

1. **先选板再动手**：官方反复强调「没选板先看选板指南」，不同板型屏幕/音频/AEC 差异大，刷错固件最常见。
2. **ESP-IDF 版本坑**：必须 ≥ 6.0.1，推荐 `release/v6.1` 分支；**不要用 `v6.1` 发布 tag**（#2344：ESP32-C3 上 Wi-Fi 初始化失败报告）。
3. **免费云模型是限时/限条款福利**：README 说个人注册可免费用 Qwen 实时模型，具体额度与策略以 xiaozhi.me 为准；商用/高并发需自建服务端。
4. **原文数字有出入**：Star 30.7k→**3.53 万**；界面语言 39→**41**；芯片平台 6→**7**（新增 ESP32-S31）；「138 种板型 / 171 个固件变体」在本次核实的 README 中未见原数字，请以 docs 与 Releases 清单为准。
5. **原文「实物照片非渲染图」**：仓库确实贴出立创·实战派、乐鑫 BOX-3、微雪 AMOLED 等照片；原文提到的 M5Stack、低价机器狗未在 README 首屏出现，需自行在仓库/文档中确认。
6. **合规与安全**：设备端 MCP 能控制 GPIO/电机/家电，接入云端工具前请评估权限与网络安全。

## 📖 学习建议与进阶方向

1. **第一天**：不装环境，直接按烧录教程刷预编译固件到一块 ESP32-S3，连上 xiaozhi.me 对话一次。
2. **第二天**：用 assets-generator 改唤醒词/字体/表情，理解 OTA 与 assets 分区。
3. **第三天**：本地编译一次（release/v6.1），读 `docs/mcp-usage_zh.md`，用 MCP 控制一个 LED 或舵机。
4. **进阶**：
   - 自建后端：按 MQTT+UDP/WebSocket 协议实现服务端，替换 xiaozhi.me
   - 做硬件产品化：看 **19 号 esp-labs** 补 ESP32-S3 基础，看 **32 号 Tinkercad** 做外壳/电路入门
   - 接入自家 Agent 能力：对照 MCP 生态设计「语音 → 工具调用」链路

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| 「小智 xiaozhi-esp32，GitHub 30.7k Stars，MIT 许可」 | ⚠️/✅ 仓库 `78/xiaozhi-esp32` 属实、**MIT**；Star 已是 **35,296**（2026-12-29），v2.6.1（2026-12-24） |
| 「138 种板型、171 个固件变体，支持 ESP32/C3/C5/C6/S3/P4 六大芯片平台」 | ⚠️ README 当前列 **7 个**平台（多出 **ESP32-S31**）；板型/变体数量未在 README 直接列出（以 docs 与 Releases 清单为准） |
| 「离线语音唤醒、自定义唤醒词、声纹识别、摄像头视觉输入、39 种界面语言」 | ✅ 前三项与摄像头均属实；界面语言当前为 **41 种** |
| 「集成 Qwen/DeepSeek，通过 xiaozhi.me 注册可免费用 Qwen 实时模型」 | ✅ README 写明默认接 xiaozhi.me、个人注册可免费用 Qwen 实时模型；具体模型列表以平台为准 |
| 「支持 MCP 协议，多终端控制；提供免开发环境刷固件」 | ✅ 设备端 + 云端双侧 MCP；docs.xiaozhi.me 提供免环境烧录教程与预编译固件 |
| 「ESP-IDF ≥ v6.0.1（推荐 v6.1）工具链」 | ✅ 属实，且明确不再支持 5.x |
| 「新手可从 M5Stack CoreS3 或立创实战派 S3 入手」 | ⚠️ 立创·实战派 S3 在仓库板卡列表中；M5Stack 未见 README 首屏列出，选板以官方选板指南为准 |
