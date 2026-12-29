# 29 · GeZi-downloader —— 八网盘加速下载器：免转存直链 + 边下边播的 Windows 下载工具

## 📌 一句话定位

**GeZi-downloader**（`huaotem-bot/GeZi-downloader`）是一款 **Windows 桌面网盘下载工具**（C# / .NET Framework 4.8 + WPF，AGPL-3.0）：支持 **8 家主流网盘**（夸克 / UC / 阿里云盘 / 迅雷云盘 / 移动云盘 / 115 网盘 / 天翼云盘 / PikPak），能解析分享链接与口令、**免转存拿直链**、最高 **2048 并发连接**、断点续传、**边下边播**，还能把直链导出成 curl / aria2c 命令。

> ⚠️ **先说重要发现**：原文给的 `github.com/huatem-bot/Gezi-downloader` 是 **拼写错误（404）**——owner 应为 **`huaotem-bot`**（多一个 o），仓库名应为 **`GeZi-downloader`**（Z 大写）。


## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub（正确） | https://github.com/huaotem-bot/GeZi-downloader |
| 原文地址（404） | ~~https://github.com/huatem-bot/Gezi-downloader~~ |
| 使用文档 | 仓库内 `使用手册.md` |
| 最新版本 | Release **v2.5.0**（2026-12-27）|
| 依赖运行时 | .NET Framework 4.8 + WebView2 Runtime（Windows 10/11 一般已内置）|

## ⭐ 热度与许可（核实于 2026-12-29）

- **Star**：**7,471** ｜ **Fork**：683 ｜ 主语言：**C#**
- **License**：**AGPL-3.0**（⚠️ 强传染性：二次分发/网络服务需开源且保留署名）
- **创建**：2026-10-04 ｜ **最后 push**：2026-12-27（活跃）
- 平台：**仅 Windows**（.NET Framework 4.8 + WPF）

## 🛠 核心功能与亮点

### 1️⃣ 支持的 8 家网盘
| 网盘 | 说明 |
|---|---|
| 夸克网盘 | 支持分享解析、**免转存直链** |
| UC 网盘 | 支持分享解析、**免转存直链** |
| 阿里云盘 | 支持解析与下载 |
| 迅雷云盘 | 支持解析与下载 |
| 移动云盘 | 支持分享解析、**免转存直链** |
| 115 网盘 | 支持分享解析、**免转存直链** |
| 天翼云盘 | 支持解析与下载 |
| PikPak | 支持解析与下载 |

### 2️⃣ 下载黑科技（原文未提）
- **分享链接/分享口令解析**：贴链接或口令，自动识别提取
- **免转存直链**：夸克 / UC / 移动 / 115 无需转存到自己网盘即可下载
- **多连接加速**：最高 **2048** 并发连接
- **断点续传** ｜ **边下边播**（视频未下完即可预览）
- **内嵌 WebView2 登录**：软件内直接登录网盘
- **多账号管理**、**深色模式**、**托盘常驻**
- **导出直链**：纯直链 / **curl** / **aria2c** 三种形式，可交给命令工具或 NAS 下载
- **二维码识别**：扫码直接解析

## 📋 安装与使用步骤

### 路线 A：直接下安装包（推荐）
1. 打开 Release 页：https://github.com/huaotem-bot/GeZi-downloader/releases
2. 下载最新 **v2.5.0** 的 Windows 安装包/压缩包
3. 首次运行请确认系统有 **.NET Framework 4.8** 与 **WebView2 Runtime**
4. 在软件内用内嵌浏览器登录网盘账号
5. 粘贴分享链接/口令 → 解析 → 选择下载或导出直链

### 路线 B：从源码构建（需要 Visual Studio）
```powershell
git clone https://github.com/huaotem-bot/GeZi-Downloader.git
cd GeZi-Downloader
# 用 Visual Studio 2022（.NET Framework 4.8 + WPF 工作负载）打开 .sln 构建
```

### 使用建议
- 读仓库 `使用手册.md` 了解各网盘的登录方式与注意事项
- 想交给 NAS/下载机：用「导出直链 → aria2c」

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| 系统 | **仅 Windows**（WPF，.NET Framework 4.8）|
| 运行时 | .NET Framework 4.8、WebView2 Runtime |
| 账号 | 各网盘账号（软件内通过 WebView2 登录） |
| 网络 | 能访问对应网盘接口 |
| 其他平台 | macOS / Linux 不可用（原文只给了 GitHub 地址，没说明平台） |

## 🎯 适用场景与目标用户

- **经常下网盘资源**（夸克/UC/115 等）但被限速的用户
- **不想转存**就想直接下分享文件的人（免转存直链）
- **想把直链丢给 aria2c / NAS** 的播主、资源整理者
- **想边下边看**视频的用户
- **非 Windows 用户**：⚠️ 不适用

## ⚠️ 注意事项与限制

1. **原文仓库地址拼错**：`huatem-bot/Gezi-downloader` 404；正确是 **`huaotem-bot/GeZi-downloader`**，认准 owner。
2. **仅 Windows**：基于 .NET Framework 4.8 + WPF，Mac / Linux / 手机都用不了。
3. **AGPL-3.0**：如果你基于它改二次分发或做网络服务，必须开源并署名。
4. **非「AI 视频」赛道**：它只是下载工具，原文也没展开说明用途；归到「配套工具/资源获取」更合适（见 17 号 Animation Handbook 那种工具类目）。
5. **网盘条款风险**：解析分享链接、免转存直链等行为可能违反部分网盘用户协议；高并发（2048 连接）容易被风控限流，建议适度使用，**下载内容版权请自行确认**。
6. **需登录有效账号**：软件本身不破解账号，登录态失效需重新在 WebView2 中登录。
7. **更新快**：2026-10-04 创建、2026-12-27 已到 v2.5.0，网盘接口变动可能导致某平台短期失效，以最新 Release 为准。

## 📖 学习建议与进阶方向

1. **第一天**：下最新 Release 安装包，登录 1 个网盘，解析一条分享链接，试「免转存直链 + 下载」。
2. **第二天**：对比直接下载与「导出 aria2c 直链」的速度；试断点续传与边下边播。
3. **第三天**：读 `使用手册.md`，了解各平台局限（哪些支持免转存、哪些只能转存），配置多账号。
4. **延伸**：
   - 下载完想做视频拆解/复刻：**23 号 rea-video**、**21 号 Hypit**
   - 下载素材后做二次剪辑：**09 号 OpenMontage**、**26 号 video-shotcraft**
   - 想做本地 AI 视频但缺素材模型：**24 号 FreeVideo**、**27 号 Tela**
   - 想获取更多工具类文档：**02 号 Mac 效率工具**、**13 号 Roomy**、**12 号 GitHub 周报四工具**

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| 「GitHub 地址是 github.com/huatem-bot/Gezi-downloader」 | ❌ **拼写错误（404）**；正确仓库是 **`huaotem-bot/GeZi-downloader`**（owner 为 `huaotem-bot`，仓库名 `GeZi-downloader`）|
| 「直接搜仓库名 Gezi-downloader 也能找到」 | ✅ GitHub 搜 `GeZi-downloader` 可命中；★7,471、Fork 683、AGPL-3.0 |
| （原文只说它是下载器） | ✅ 补全：支持 **8 家网盘**（夸克/UC/阿里云盘/迅雷云盘/移动云盘/115 网盘/天翼云盘/PikPak），支持分享口令解析、**免转存直链**（夸克/UC/移动/115）、最高 **2048 连接**、断点续传、**边下边播**、WebView2 内嵌登录、多账号、深色模式、托盘常驻、导出直链（curl/aria2c）、二维码识别 |
| （原文未提平台/许可） | ✅ 补全：**仅 Windows**（.NET Framework 4.8 + WPF），**AGPL-3.0**，最新 **v2.5.0**（2026-12-27），仓库 2026-10-04 创建 |
