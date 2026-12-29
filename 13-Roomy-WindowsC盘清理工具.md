# 13 · Roomy —— 把 Windows C 盘清理说人话的开源工具

## 📌 一句话定位

**"Your C: drive is full. Let's fix that."** 用**大白话**告诉你 C 盘到底被什么吃掉了，然后**一键清理安全项**；比系统自带磁盘清理和普通「清临时文件」工具挖得更深（GPU 着色器缓存、各类 App 缓存、Windows 更新残留、Steam 里吃灰的游戏、休眠文件…）。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/krezio/roomy |
| 官网 / 在线演示 | https://roomy.krezio.xyz （含使用指南 Guides） |
| 下载 | Releases：`Roomy-Setup.exe`；也上架 **Microsoft Store**（apps.microsoft.com/detail/9P983BK0XVMC） |
| 作者 | krezio |

## ⭐ 热度与许可（核实于 2026-12-24）

- **Star**：**2,235** ｜ **Fork**：102 ｜ 主语言：**C#**（Windows 原生）
- **License**：**MIT** ✅
- **平台**：只支持 **Windows 10 / 11**
- **创建时间**：2026-11-12（很新的项目，README 与更新都很活跃）
- ⚠️ **原文勘误**：原文说「认准 MIT 许可证、**80k stars** 的那个仓库」——**Star 数说法有误**，MIT 确实对，但正确仓库是 `krezio/roomy`，目前约 **2.2k 星**（不是 80k）。别在 GitHub 搜到同名项目（如 `muni-town/roomy` 是聊天室、`tesselode/roomy` 是游戏引擎、`kndnsow/Roomy` 是鱼缸控制器）就下错了。

## 🛠 核心功能与亮点

### 能扫到并清理的东西（官方「What it finds」）
| 类别 | 内容 | 默认 |
|---|---|---|
| ♻️ Windows 更新残留 | Windows Update leftovers、Delivery Optimization、Windows 临时文件（**需管理员**） | ✅ 安全（默认勾选） |
| 🧩 App 缓存 | Discord、Spotify、VS Code、Slack、Teams、**npm、pip、Yarn、NuGet**，以及游戏启动器（Steam、Epic、Battle.net、EA app、Ubisoft Connect、Riot Client、GOG Galaxy） | ✅ 安全 |
| 🌐 浏览器缓存 | Chrome、Edge、Brave、Vivaldi、Firefox、Opera | ✅ 安全 |
| 🕒 临时/杂项 | 超过 1 天的临时文件、崩溃转储、错误报告、**回收站** | ✅ 安全 |
| 🎨 **GPU 着色器缓存** | NVIDIA、AMD、Intel、DirectX、Steam | 安全，但**默认不勾选** |
| 📦 旧安装包 & 大体积未动过的下载 | 由你决定 | 自选 |
| 🎮 **Steam 吃灰游戏** | 超过 2 个月没玩的（**通过 Steam 卸载**，不直接删文件） | 自选 |
| 🪟 `Windows.old` | 打开 Windows 自己的清理工具处理 | 自选 |
| 🗂️ **已卸载 App 的残留 AppData** | ≥ 50 MB 且 ≥ 3 个月未动 | 自选 |
| 💤 **休眠文件** | 常见 6–16 GB（通过 Windows 关闭休眠，可在设置里再开回） | 自选 |

### 其他
- **Space map（空间地图）**：像树一样一层层点进 C 盘每个文件夹，看最大的文件在哪
- **用大白话解释每一项是什么**（"See what's eating your space in plain English"）
- **后台检查可选、默认关闭**（Settings → 齿轮图标）
- 右下角标题栏齿轮进设置；下载页把安全项**默认勾好**，危险项留给你判断

## 📋 安装与使用步骤

### 安装（三选一）
```powershell
# 方式 A：GitHub Releases 直接下载安装包
#   https://github.com/krezio/roomy/releases/latest/download/Roomy-Setup.exe

# 方式 B：Microsoft Store 搜索 Roomy 安装（自动更新、更省心）

# 方式 C：克隆源码自行构建（C# / .NET，以仓库说明为准）
git clone https://github.com/krezio/roomy.git
```
> 若用 **winget**，可在商店/`winget search roomy` 里确认后再装。

### 使用
1. 启动 Roomy → 首次扫描（普通权限可扫大部分；**Windows 临时文件/更新残留需要管理员**，需要时点「以管理员身份重启」）
2. 查看扫描结果，**默认已勾选「安全」类别**，逐项读大白话说明
3. 需要更激进清理时再手动勾选 GPU 着色器缓存 / 旧安装包 / 残留 AppData 等
4. 点清理 → 完成；想深入找大文件用 **Space map**
5. 进设置（齿轮）按需开启后台检查

## 💻 系统与环境要求

- **Windows 10 / 11**（x64）
- 部分清理项需要**管理员权限**（Windows 临时文件、Windows Update 残留、关闭休眠）
- 磁盘占用小（原生 C# 应用）；扫描时会有短时 I/O 与 CPU 占用
- 无网络依赖（除下载安装与可选更新检查）

## 🎯 适用场景与目标用户

- C 盘红了、系统提示空间不足的普通 Windows 用户
- **开发者**：npm/pip/Yarn/NuGet 缓存、VS Code 缓存、崩溃转储、Docker 之外的一堆构建垃圾
- **游戏玩家**：Steam/Epic 等启动器缓存、着色器缓存、吃灰游戏
- 不想装国产「全家桶管家」但又想清理干净的人
- 需要**看得懂每项在删什么**的人（大白话说明 + 分类）

## ⚠️ 注意事项与限制

1. **只支持 Windows**：macOS / Linux 用户请用 02 号文档里的 **System Data Unpacked**（macOS 系统数据清理）。
2. **管理员权限 = 更大风险**：可以删到 Windows Update 残留、休眠文件等；**删前看清说明**，尤其是 `Windows.old`（＝放弃回滚到旧版 Windows 的能力）。
3. **Steam 游戏「卸载」不可逆**（存档可能在云端也可能在本地），确认后再操作。
4. **GPU 着色器缓存默认不勾选**：删了会短暂让游戏/应用首次启动变慢（会重新生成）。
5. **休眠文件**：关闭后会失去「休眠」（合盖/断电恢复现场），但可随时在设置里重新打开；睡眠不受影响。
6. **不要让清理工具代替备份**：清理前重要资料先备份；不要在系统盘做不可逆操作前直接点「全选」。
7. **Star 数别认错**：原文「80k stars」是错的，认 `krezio/roomy`。
8. **项目很新**（2026-11 创建）：界面与功能仍在快速迭代，以 Releases 最新说明为准；它**不做注册表清理**（这是好事，避免删坏系统），也**不卸载系统组件**。

## 📖 学习建议与进阶方向

1. **第一天**：用 Microsoft Store 或 Releases 装好 → 先只清「安全」项 → 看释放了多少。
2. **第二天**：用 **Space map** 找到 C 盘真正的空间大户（通常是 `npm-cache`、Docker、Steam、微信/QQ 文件、用户目录下的下载）。
3. **进阶**：
   - 把「自动清理」写成 Windows 计划任务（配合 PowerShell 清 `npm cache clean --force`、`pip cache purge` 等）
   - 了解 Windows 存储感知（Storage Sense）与 `Dism /Online /Cleanup-Image /StartComponentCleanup`（清理 WinSxS 组件存储，Roomy 不做，可配合用）
   - 对照阅读源码（C#，MIT）：看它如何安全地判断「哪个缓存可以删、哪个要保留」
   - 区分工具定位：Roomy（深度缓存可视化清理，MIT 开源）vs CCleaner/BleachBit（更广、更激进）vs Windows 自带存储感知（保守但安全）

## 📚 与原文的核对

| 原文 | 核实 |
|---|---|
| 免费开源的 C 盘清理项目 | ✅ MIT，开源，免费 |
| GitHub 直接搜「Roomy」能找到 | ✅ 但是**同名仓库不少**，认 `krezio/roomy` |
| 下载页有 Windows 10/11 安装包 | ✅ Releases `Roomy-Setup.exe`，且上了 Microsoft Store |
| MIT 许可证、**80k stars** | MIT ✅；**2.2k stars** ❌（原文「80k」有误） |
| 原文未提 | C# 编写、需管理员权限的部分、休眠文件/Windows.old/Steam 卸载等高风险项、Space map —— 已补全 |
