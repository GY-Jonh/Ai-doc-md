# 02 · Mac 效率工具五件套（合并原第 02、05 条）

> 原文第 02 条介绍了 5 款 Mac 软件：**Vorssaint、OneSwitch、System Data Unpacked、Rectangle、Recordly**；第 05 条又单独介绍了 **Vorssaint**。两条目标重复，已合并到本篇，Vorssaint 一节融合了两条原文的内容。

## ⚡ 30 秒选型

| 工具 | 一句话 | 许可 | Star（2026-12-24） | 适合谁 |
|---|---|---|---|---|
| **Vorssaint** | 菜单栏「十项全能」工具箱，模块按需启用 | GPL-3.0 | 39.8k | 喜欢一个图标解决全部小工具的人 |
| **OnlySwitch** | 菜单栏一键开关集合 | MIT | 6.1k | 只要简单开关、不要大刀阔斧改系统的人 |
| **System Data Unpacked** | 可视化拆解并清理 macOS「系统数据」 | 专有（源码可见） | 2.6k | 被「系统数据」占了几十上百 GB 的开发者 |
| **Rectangle** | 免费开源窗口分屏（快捷键/拖拽吸附） | MIT | 30.6k | 所有人，装完即用 |
| **Recordly** | 自动变焦的开源录屏+剪辑一体工具 | AGPL-3.0 | 38.8k | 做产品演示、教程视频的人 |

> 安装前置：五款都建议 **Apple Silicon Mac（M1 及以上）+ macOS 14 Sonoma 或更新**。全部支持 `brew install --cask`。

---

## 一、Vorssaint —— 一个菜单栏图标干十几个付费 App 的活

### 📌 定位与地址
- 免费、开源、**本地优先**的 macOS 菜单栏工具箱。官方口号：*"One menu bar icon doing the job of a dozen paid Mac apps. Install only what you use."*
- GitHub：https://github.com/vorssaint/vorssaint-utils ｜ 官网：https://vorssaint.com （联系邮箱 `hello@vorssaint.com`，有 Discord 社区）
- ★ 39,841 ｜ Fork 2,242 ｜ **GPL-3.0 or later**（源码 GPL；名称/图标/外观受 `TRADEMARKS.md` 保护，Fork 需换品牌）｜ 2026-07 首版后曾 3 天冲上 GitHub Trending 榜首

### 🛠 核心功能（按官方 README 分类，共 8 大类、数十项模块）
| 分类 | 代表模块 |
|---|---|
| **声音** | 按 App 调音量（可突破 100%）、按 App 指定输出设备（音乐走音箱、通话走耳机）、输出切换器、麦克风增强/一键静音 |
| **系统监控** | CPU/GPU/内存/温度/电池健康/耗电排行、**风扇控制（Beta）**、菜单栏读数、实时网速与测速、异常告警 |
| **窗口与 Dock** | 应用切换器（带预览/搜索）、**窗口分屏与记忆位置**、Dock 悬停预览、最大化不新建桌面、关闭最后窗口即退出、防误触 ⌘Q/⌘W |
| **键鼠** | 文本片段（snippet）、**平滑滚动**、鼠标加速开关、线性滚动、焦点跟随鼠标、侧键映射、中键点击、按键防抖、CapsLock 当超级键 |
| **剪贴板/文件/链接** | **剪贴板历史**（文本/图片/文件、可搜索）、定时清空、纯文本粘贴、**文件暂存架 Shelf**、Finder 快捷键（⌘X 剪切、F2 重命名）、去除链接追踪参数 |
| **日常工具** | **灵动岛**（刘海屏/模拟岛，可显示音乐、通知、日历、下载）、**AI Agent 监控**（Claude、Codex、OpenCode、GitHub Copilot、Cursor 的用量/限额/项目）、命令栏（类似 Spotlight）、快捷面板、径向菜单、临时便签、清洁模式（锁键盘擦屏幕） |
| **截图与创作** | 截图/长截图/标注/打码、**录屏（系统声+麦克风分轨，可加自动变焦）**、OCR 取字、扫码、取色器、视频压缩、图片批量转换、GIF |
| **App 管理** | 更新检查、清理缓存日志、卸载器（含残留）、**Homebrew 图形管理**、端口占用管理 |
| **能耗与显示** | 防休眠（合盖/定时/指定 App）、外接显示器亮度与音量、XDR 额外亮度、睡眠断开蓝牙 |

### 📋 安装与使用
```bash
# Homebrew（官方推荐）
brew install --cask vorssaint

# 或去 Releases 下载 DMG，拖进「应用程序」
# 卸载
brew uninstall --cask vorssaint
# 彻底清除（含设置与权限）：仓库内
# ./Tools/uninstall.sh
```
1. 首次启动 → 进入 **设置 → Features（功能）**，可选「预设组合」或**逐个启用模块**；未启用的模块不加载、不占后台内存。
2. 按提示授予权限（屏幕录制、辅助功能、输入监控等），权限全部可选，App 会明确告知「哪个功能用哪个权限」。
3. 在面板里可**重排/隐藏分区**、切换紧凑布局、把设置导出到另一台 Mac（或放进 dotfiles）。
4. 支持十几种语言；官方构建带 Apple Developer ID 签名与公证，`brew` 升级后权限不丢。

**从源码构建**（只需 Xcode Command Line Tools）：
```bash
git clone https://github.com/vorssaint/vorssaint-utils.git
cd vorssaint-utils
./build.sh --dev            # 构建独立的 Developer 变体
./build.sh --dev --install  # 安装并启动
```

### 💻 环境要求
- **仅 Apple Silicon** Mac（M 系列）
- **macOS 14 Sonoma 或更新**

### ⚠️ 注意事项
- 某些功能依赖特定权限：如屏幕录制（预览/截图/录屏）、辅助功能（窗口、按键、静音）、输入监控（按键防抖）。
- 「麦克风静音」只是把可用静音开关全按下，官方提示**部分 App 或 Siri 仍可能收音**，不要用于涉密场景。
- 「录音/截图外链」会上传到你主动点击的临时链接服务；其余网络行为仅限更新检查、测速、Homebrew、歌词查询。
- 需要 macOS 14+ 且仅 Apple Silicon，Intel 老机器不支持。
- GPL 只覆盖源码，**保留 Vorssaint 名称与视觉的分支不被认可为官方构建**。

### 🎯 适合谁 / 学习建议
- 适合：愿意用一个图标替代 Bartender + Maccy + Rectangle + Stats + CleanMyMac 等一堆工具的人；有洁癖的「模块化」爱好者。
- 建议先只开 **3 个高频模块**（剪贴板历史 + 窗口分屏 + 音量分控）用一周，再逐步加，避免一上来满屏开关反而找不到东西。

---

## 二、OnlySwitch —— 菜单栏一键开关（原名 Only Switch）

### 📌 定位与地址
- 「全能型 macOS 菜单栏伴侣」：把隐藏桌面图标、切换深色模式、防休眠、显示隐藏文件、锁键盘等日常开关收进一个菜单栏图标，并支持 **Shortcuts、小组件、定时计划、iPhone 遥控**。
- GitHub：https://github.com/jacklandrin/OnlySwitch ｜ 官网：https://onlyswitch.click
- ★ 6,125 ｜ Fork 254 ｜ **MIT** ｜ 活跃维护中（2026-12 仍在提交）

> ⚠️ **名称易混**：本篇讲的是**开源免费**的 `OnlySwitch`。市面上另有一款同名的付费商业软件 **One Switch**（FIPLAB 出品，约 $4.99），功能定位类似但闭源。原文写「OneSwitch」，从「隐藏桌面图标／深色模式／防休眠／显示隐藏文件／锁定键盘」这些描述看，两条都可对应；**要免费开源就装 OnlySwitch**。

### 🛠 核心功能
- **内置开关（官方状态）**：隐藏桌面、深色模式、屏保、Night Shift、自动隐藏 Dock、AirPods、蓝牙、Xcode 缓存清理、自动隐藏菜单栏、显示隐藏文件、电台、**保持唤醒**、Spotify/Apple Music、**屏幕测试与清洁（锁定键盘）**、功能键切换、降低屏幕亮度、隐藏窗口、顶部贴纸、**Only Agent（AI Agent）**、桌面宠物、**刘海隐藏（Hide notch，有已知问题）**、低电量模式、Finder 路径栏、**麦克风静音**、启动台小图标、番茄钟、显示扩展名、显示用户资源库、静音、清空剪贴板、清空废纸篓、Dock 显示最近应用、隐藏菜单栏图标（部分完成）、弹出光盘、原彩显示、键盘背光、自然滚动、**Tailscale**、**Dock 预览（需辅助功能+屏幕录制）** 等 40+ 项
- **可选标签页**：Authenticator（验证器）、**Sound Mixer（按 App 音量 + 10 段均衡器）**、Brightness（外接显示器亮度）、Browser、**Screenshots & Record（截图/录屏历史）**、System Monitor、**Codex Usage / Claude Usage**、Xcode Cleaner 等
- **快捷指令 & 定时**：可导入 macOS Shortcuts 并绑定热键；**Schedules** 支持按间隔/指定时间执行开关、按钮、Shortcuts
- **桌面小组件**（macOS Sonoma+ 的 Only Widget）、**桌面宠物**、**OnlyRemote**（App Store 上的 iPhone/iPad 遥控端）
- 支持 **macOS 26 Tahoe** 新特性适配（仓库徽章标注 Platform: Tahoe）

### 📋 安装与使用
```bash
brew install only-switch
# 或官网/Releases 下载 DMG
```
1. 启动后若菜单栏没图标：**系统设置 → 菜单栏 → 打开 OnlySwitch**
2. 打开设置，**增删/排序开关**、配置热键、开启 Sound Mixer / System Monitor 等可选标签
3. 可用「Only Widget」把常用开关放到桌面/通知中心
4. iPhone 遥控：装 App Store 的 **OnlyRemote**，在 OnlySwitch 设置里打开 iOS Remote

### 💻 环境要求
- macOS（支持到 macOS 26 Tahoe；部分开关需 macOS 14.4+，如均衡器）
- 个别功能需辅助功能/屏幕录制权限（Dock 预览、Sound Mixer 部分能力、窗口控制）
- 注意：**≤ v2.5.6 自动更新已失效**，老版本请手动升级或改用 Homebrew

### ⚠️ 注意事项
- `Hide notch`（隐藏刘海）**有已知问题**，`Hide Menu Bar Icons`、`Hide Windows`、`Top Sticker` 处于部分完成状态。
- `Low power mode` 需要初始授权；`Tailscale` 需先装官方客户端。
- 与 Vorssaint 功能高度重叠（分屏、音量、剪贴板、Dock 预览），**不建议两个同时全开**，权限和按键容易打架。

### 🎯 适合谁
只需要「点一下就切换」的轻量用户、不想配置复杂模块的人、喜欢用 Shortcuts 自动化的人。

---

## 三、System Data Unpacked —— 把 macOS「系统数据」拆开给你看

### 📌 定位与地址
- 一个窗口/菜单栏 Mac App，把 Finder 里说不清的「系统数据」按类别摊开：**先测量、再由你逐项决定删不删**（探针只测量，删除才动文件）。
- GitHub：https://github.com/Jarvis322/macos-sysdata ｜ 官网：https://macos-sysdata.yigitech.dev
- ★ 2,586 ｜ Fork 106 ｜ Swift ｜ 原名 `SysDataMenu`，**现更名 System Data Unpacked（简称 Unpacked）**；bundle ID、Homebrew cask 名（`sysdata`）保持不变

### ⚠️ 许可（重要勘误）
- **不是开源软件**。仓库 `LICENSE` 写明：*Copyright (c) 2026 Yigit Can Polat. All rights reserved. This software and its source code are proprietary.*
- 允许：**阅读源码**、**在自己的机器上构建并自用**、提交 Issue/PR。
- 不允许：复用、再分发。原文称「开源工具」不准确 —— 它是**源码可见（source-available）、免费自用**。

### 🛠 核心功能
- **三级安全标注 + 颜色**：**Safe（可重生，自动生成）** / **Review（有成本，如模拟器运行时、旧安装包）** / **Manual（需你判断）**
- **目标清理量**：点「Select safe」后可输入目标（5 / 10 / 20 / 50 / 100 GB），按「先 Safe 最大项 → 不够才动 Review」的顺序勾选
- **自动清理（可选，默认关）**：每周删除 Safe 项；**Safe 项可先移入废纸篓**；Review 项支持 **30 天撤销**
- 附加：桌面**小组件**（系统数据大小 / 可用空间 / 可释放量）、**快捷指令**（Free Safe Items、Get System Data Size）、菜单栏常驻、每天自动扫描一次
- **能扫到的类别**（官方 README 列表节选）：
  - **Time Machine 本地快照**（`tmutil`）（Safe）
  - **iOS 模拟器**：各设备缓存、不可用设备、可擦除设备、运行时镜像（Safe/Review/Manual）
  - **Xcode**：DerivedData、DeviceSupport、预览设备、缓存、Archives、非活跃 Xcode.app 副本
  - **包管理器**：brew、npm、pnpm、yarn、pip、uv、CocoaPods、Gradle、Cargo、SwiftPM、Go、Cypress、Playwright，甚至整个 Homebrew 前缀
  - **开发工具数据**：nvm/rustup/pyenv/rbenv/SDKMAN 工具链、conda、Maven、Bun、Deno、VS Code 与 Cursor 扩展、Docker CLI、OrbStack、Lima、Colima
  - **日志与诊断**：统一日志库（`log erase`）、崩溃报告、ASL、`~/Library/Logs`
  - 以及「装了但已卸载的 App 的残留」（例如残留的 node_modules）

### 📋 安装与使用
```bash
# Homebrew（需要 Full Disk Access 才能看全）
brew install --cask Jarvis322/tap/sysdata

# 已从 DMG 装过、想交给 Homebrew 接管：
brew install --cask --adopt Jarvis322/tap/sysdata

# 卸载（--zap 一并清设置）
brew uninstall --zap --cask sysdata
```
1. 首次启动授予 **完全磁盘访问权限（Full Disk Access）**：系统设置 → 隐私与安全性 → 完全磁盘访问 → 添加 Unpacked
2. 启动即扫描（之后每天一次）→ 看环形图：Safe / Review / Manual / Other / 可用空间
3. 点 **Select safe** 或设置目标容量 → **Delete N items**；或直接点「一键释放 Safe 项」
4. 想更稳：在设置里打开「Safe 项先移到废纸篓」，留撤销窗口

### 💻 环境要求
- **macOS 14+**
- 真实磁盘空间（删除类功能**不要**在开启内存盘/特殊挂载上试）
- 无特权助手、无后台 launch daemon（官方声明）
- 现有配置/权限可平滑从旧版 SysDataMenu 继承

### ⚠️ 注意事项
- **权限较大**：能删 Xcode/模拟器/包管理器缓存，误删会导致重新下载（例如重建 DerivedData 会变慢）。
- **模拟器运行时、Xcode Archives、Xcode.app 副本** 属于 Review/Manual，删前确认。
- 系统 dyld 缓存即使 root 也删不掉（已被 macOS 保护），App 只作提示。
- 不要把它当「磁盘修复工具」；它不做内存驱逐，也不改 APFS 快照策略（除 tmutil 删除本地快照）。
- 因为不是开源许可，**不要把它打进公司镜像分发**；想自用只能自己 `build`。

### 🎯 适合谁
iOS/macOS 开发者、前端/后端开发者（npm/pnpm/Docker 缓存大户）、128/256GB 小硬盘用户。

---

## 四、Rectangle —— 免费开源窗口分屏

### 📌 定位与地址
- macOS 免费开源的窗口移动/缩放工具，用快捷键和拖拽吸附把窗口排成半屏、1/3、2/3、四分屏、居中、最大化。
- GitHub：https://github.com/rxhanson/Rectangle ｜ 官网：https://rectangleapp.com
- ★ 30,555 ｜ Fork 1,080 ｜ **MIT**（基于已停止维护的 Spectacle）｜ 活跃维护（2026-12 仍有提交）

### 🛠 核心功能
- **快捷键布局**：左/右半屏、上/下半屏、左上/右上/左下/右下四分之一、左 1/3、中 1/3、右 1/3、左 2/3、右 2/3、居中、最大化、几乎全屏、更小/更大
- **拖拽吸附**：拖窗口到屏幕边缘、角落即吸附到对应布局
- **窗口移动**：跨显示器移动、还原上一个位置
- 全部功能**免费**；作者另有付费的 **Rectangle Pro**（自定义布局、分屏组、增强 Snap 等，约 $9.99），两者可并存但**不建议同开**
- 可自定义快捷键、启动时自动运行、菜单栏图标、排除某些 App

### 📋 安装与使用
```bash
brew install --cask rectangle
# 或去官网/GitHub Releases 下 DMG
```
1. 首次启动按提示授予 **辅助功能（Accessibility）** 权限
2. 打开偏好设置 → 勾选要启用的布局快捷键（例如 `⌃⌥←` 左半屏、`⌃⌥→` 右半屏）
3. 拖窗口到屏幕左/右边缘可吸附；不想要吸附可在设置中关闭
4. 若用中文输入法/第三方键盘，注意快捷键冲突

### 💻 环境要求
- macOS 10.15+ 均可运行（实际支持以 Release 说明为准）；Intel 与 Apple Silicon 通用
- 必须授予「辅助功能」权限

### ⚠️ 注意事项
- 官方版**兼容 macOS 15 Sequoia 的原生窗口平铺**，但系统自带平铺功能有限，Rectangle 仍更灵活；如装了 Sequoia，记得在系统设置里关掉重复的拖拽平铺，避免「双吸附」。
- 只负责「摆放」，**不提供虚拟桌面、不提供窗口分组**（那是 Rectangle Pro / Moom / Raycast 等的能力）。
- 全屏 Space 内的窗口无法被 Rectangle 调整（macOS 限制），改用「最大化（不新建 Space）」。
- 与 Vorssaint「窗口布局」、macOS 自带平铺同时启用会互相抢快捷键，只留一个。

### 🎯 适合谁
所有多窗口用户；外接显示器、需要固定三联屏/四宫格工作流的人；不想为 Moom 付费的人。

---

## 五、Recordly —— 自动变焦的开源录屏 + 剪辑

### 📌 定位与地址
- 「录制 → 自动加特效 → 导出」一体的开源录屏工具，主打**自动变焦、平滑光标、摄像头(人脸跟踪)叠加、自动字幕**，面向产品演示、教程、UI 走查。
- GitHub：https://github.com/webadderallorg/Recordly ｜ 官网：https://recordly.dev
- ★ 38,837 ｜ Fork 3,239 ｜ TypeScript ｜ **AGPL-3.0** ｜ 2026-03 创建，迭代很快（当前大版本 2.x，历史版本可见 v1.4.0 等）

### 🛠 核心功能
- **自动变焦（Auto Zoom）**：本地分析录像，自动识别「需要放大的时刻」，在时间轴上生成变焦点；可手动改时机/焦点、增删
- **平滑光标**：光标轨迹平滑化 + 点击特效，让观众看清你在点哪
- **摄像头叠加**：录屏+摄像头+麦克风一次录完，摄像头画面支持人脸跟踪裁切
- **自动字幕**：本地模型生成语音字幕，时间对齐，可在编辑器里改
- **编辑器**：Scene 设置、缩略/裁剪、变焦时间轴、字幕修正、背景库
- **导出与分享**：MP4（最高 4K）或 GIF 存本地；也可「Publish」生成带评论的分享链接
- 平台：macOS、Windows、Linux（实验性 x64 AppImage）

### 📋 安装与使用
1. 官网 https://recordly.dev/downloads 下载安装包（或 GitHub Releases），macOS 用 DMG 拖入应用程序
2. 首次启动授予 **屏幕录制**（macOS 需在「隐私与安全性」里允许）+ **麦克风**，摄像头按需
3. 选择录制区域（屏幕/窗口/区域）→ 可选开摄像头与麦克风 → 开始录制
4. 结束录制后自动进入编辑：预览自动变焦 → 调整时间轴 → 生成/校正字幕
5. **Publish → 选 MP4/GIF 保存到本地**（不上传）；要反馈链接则选生成链接并开启评论

### 💻 环境要求（官方 FAQ）
| 平台 | 要求 |
|---|---|
| macOS | **macOS 14 及以上**，Apple Silicon 与 Intel 均可 |
| Windows | 64 位 **Windows 10 (build 19041+) / Windows 11** |
| Linux | 实验性 **x64 AppImage** |

### ⚠️ 授权与注意事项（容易踩坑）
- **代码是 AGPLv3；「免费」仅限个人用途**。官方 FAQ 明确：**用官方 2.0 App 做商业项目（客户交付）需要订阅 Plus**；但如果你**从源码自行构建**，AGPLv3 允许商业使用而无需 Plus。
- 商用前务必看清 https://recordly.dev/terms。
- 自动变焦/字幕依赖本地模型，**首次使用会下载模型**；长视频分析耗时。
- 与 Screen Studio（付费约 $89 买断/月付）、OBS（免费但无自动变焦）、Focusee 相比：Recordly 胜在「自动变焦 + 开源 + 跨平台」，稳定性与生态不如 Screen Studio。
- 录屏前建议先录 10 秒测试，确认光标、系统声音、摄像头画面都正常。

### 🎯 适合谁 / 学习建议
- 做 SaaS 产品演示、技术教程、B 站/YouTube 讲解视频的独立开发者与知识博主。
- 学习路径：先用"原始录制 → 自动变焦 → 导出"跑通，再学手动改变焦点与字幕；想商用又不想订阅，就研究如何从源码构建（需 Node/Electron 构建链）。

---

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| Vorssaint 集成 70 多个功能、模块化不占后台、支持灵动岛/分音量/剪贴板 | ✅ 官方 README 分 8 类、数十项模块；「70+」属宣传口径，第三方实测统计约 52 个模块 |
| OneSwitch | ⚠️ 开源那款叫 **OnlySwitch**（MIT，6.1k★）；另有同名付费软件 One Switch（FIPLAB） |
| System Data Unpacked「开源」 | ❌ 源码可见但**专有许可**，仅限自读/自用构建 |
| Rectangle 免费开源 | ✅ MIT，30.6k★，基于 Spectacle |
| Recordly 免费开源、自动变焦、双轨录音、导出 MP4/GIF | ✅ 均属实；补充：**AGPL-3.0，官方 App 商业用途需 Plus，自行构建可商用** |
| 系统要求 macOS 14+ | ✅ Vorssaint / Recordly 明确要求 macOS 14+；System Data Unpacked 要求 macOS 14+；Rectangle 更宽松 |
