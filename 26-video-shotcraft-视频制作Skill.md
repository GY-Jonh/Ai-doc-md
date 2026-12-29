# 26 · video-shotcraft —— 让 Claude Code / Codex 用「镜头配方卡 + Remotion」拍电影感产品片

## 📌 一句话定位

一个给 **Claude Code / Codex** 用的 AI 视频 Skill：你说「给我的产品做条宣传片」，Agent 抓取你的真实页面 → 从 **124 张镜头配方卡（共 150 个镜头）** 里挑镜头 → 分镜 → 用 **Remotion** 写动画 → 卡音乐节拍 → 加音效 → 逐帧质检 → 交付**可继续编辑的 MP4 + Remotion 工程 + Browser 里的 Motion Workbench 剪辑台 + 可选的剪映草稿**。它**不是视频生成模型**，每一帧都是代码从你的截图和文案画出来的。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/Vincentwei1021/video-shotcraft |
| 在线画廊（150 个镜头预览） | https://vincentwei1021.github.io/video-shotcraft/ |
| 社区作品 Showcase | https://vincentwei1021.github.io/video-shotcraft/showcase.html |
| 中文文档 | 仓库 `README_CN.md`（另有繁中/日/俄/土/阿语） |
| 技能本体 | `SKILL.md`、`references/shots/<分类>/<卡片名>.md`、`workbench/`、`jianying-export/` |
| 姊妹项目 | `Vincentwei1021/video-talkcraft`（口播解说：逐词配音同步） |
| 社区镜像/衍生 | `JohnChow90/video-shotcraft`（第三方 fork，称 157 张卡） |

## ⭐ 热度与许可（核实于 2026-12-29）

- **Star**：**29,662** ｜ **Fork**：2,712 ｜ 主语言：**TypeScript**
- **License**：**Apache-2.0** ✅
- **创建**：2026-07-19 ｜ **最后 push**：2026-12-24（活跃）｜ 发布 tag：`showcase-media`（2026-09-01）
- 曾登 Trendshift

## 🛠 核心功能与亮点

### 1️⃣ 镜头配方卡库（124 卡 / 150 镜头 / 10 类）
- 卡片存在 `references/shots/<分类>/<卡名>.md`，并带 Remotion 实现与**在线动效预览**
- 可直接点名要镜头：「Use the deck-deal-flyin and row-embed shot cards to present this feature」
- 分类举例：Transitions（19 镜头）、UI Entrance（22 镜头）等

### 2️⃣ 完整流水线
```
产品 → 抓取真实页面 → 用镜头卡分镜 → Remotion 动画 → 卡点与音效设计 → 渲染与逐帧 QA → MP4 / Motion Workbench / 剪映草稿
```
- **卡点**：内置 BGM 节拍分析与 beat-sync 方法论（`references/music-beat-sync.md`），可用 `uv` 跑一次性 Python 脚本
- **音效**：`references/sound-design.md`、`sfx-sourcing.md`（Freesound 搜索/下载/署名）
- **质检**：逐帧检查，交付 1920×1080 / 30fps / h264 带音乐与音效的 MP4

### 3️⃣ 交付四件套
| 交付物 | 说明 |
|---|---|
| 成片 MP4 | 1920×1080、30 fps、h264，带音乐与音效设计 |
| Remotion 工程 | 全部源码，每个镜头是 React 组件，可改 |
| **Motion Workbench** | 交付后在浏览器打开类剪映编辑器（`node workbench/scripts/open.mjs <project>`）：分镜头/转场/字幕/音效轨，可拖入 150 个库镜头、改时长、换镜头再导出，预览与渲染逐帧一致 |
| 剪映（CapCut CN）草稿 | 可选：每镜头片段、原生字幕轨、独立 SFX/BGM 轨（在剪映专业版 11.2 macOS 验证；Windows 未测） |

### 4️⃣ 已有镜头库之外的组件
- 可复用 Remotion 组件：2.5D 页面摄像机、字幕、闪切（flash cuts）、数字滚动
- 官方画廊可搜索、筛选并复制**卡片名**

## 📋 安装与使用步骤

### 路线 A：一句话让 Agent 装
```text
Install this skill for me: https://github.com/Vincentwei1021/video-shotcraft
```

### 路线 B：skills CLI
```bash
npx skills add Vincentwei1021/video-shotcraft
```

### 路线 C：使用
在 Claude Code / Codex 里直接说「make a promo for my product」，或指定镜头卡名；交付后开 Workbench 继续剪：
```bash
node workbench/scripts/open.mjs <project>
```

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| Runtime | **Node.js + npm**（Remotion 渲染、模板与 Workbench） |
| 逐帧抓页面 | `puppeteer`（抓取脚本按需自动安装） |
| 节拍分析 | `uv`（仅 BGM 节拍分析用一次性的 Python 脚本） |
| 浏览器 | Remotion 首次渲染会自动下载 headless Chrome |
| 浏览器版本 | 官方在 macOS 测试；Linux 可用但见下方坑 |

**Linux 无头渲染三坑（官方 README 明说）**：低核机器并发上不去（`--concurrency` 最大 2）、新版 Chrome 移除旧 headless 模式、若 `remotion.media` 被墙则自动 headless-shell 下载失败（大陆常见，需自行解决网络/代理或预装）。

## 🎯 适用场景与目标用户

- **做产品/功能宣传片**：SaaS、App、开源项目的官网级产品片，要求品牌一致、可改
- **前端/设计师**：交付给老板的是可拖入剪映/改代码的成片，不是黑盒
- **口播解说**：姊妹项目 `video-talkcraft` 做逐词配音同步
- **想找镜头灵感的人**：150 个可在线播放的镜头预览本身就是分镜库

## ⚠️ 注意事项与限制

1. **原文提到的 workbuddy 与它无关**：video-shotcraft 是 Vincentwei1021 的 Claude Code / Codex Skill，不依赖 WorkBuddy（国内教程里常见二者被一起提及，属另一款产品）。
2. **不是「视频生成模型」**：不出 AI 画面/不生成配音，画面来自你的**真实页面截图与文案**；要 AI 生成素材请配合 **24 号 FreeVideo / 28 号 infinite-creation** 等。
3. **国内网络坑**：Remotion 首次要下 headless Chrome；`remotion.media` 不通时需预装 Chromium 或配代理。
4. **剪映导出仍在打磨**：macOS 剪映专业版 11.2 验证过，Windows 官方标「未测试」。
5. **同名 fork 注意**：市面上有 `JohnChow90/video-shotcraft` 等衍生版（称 157 卡），认准 **Vincentwei1021** 主仓；旧教程里「2.2K Star」是早期快照，现为 **2.97 万**。
6. **商用条款分开看**：代码 Apache-2.0；Freesound 音效需按各自许可署名/商用规则；剪映草稿兼容性随版本变化。

## 📖 学习建议与进阶方向

1. **第一天**：逛在线 Gallery，收藏 5 张你想要的镜头卡名；跑一条 15 秒产品片，看交付四件套。
2. **第二天**：开 Motion Workbench 自己拖镜头、改时长、换 BGM；再导一次剪映草稿体验二次剪辑。
3. **第三天**：读一张卡片对应的 `references/shots/...md` 与 Remotion 实现，学着改参数/加自己的镜头卡。
4. **延伸**：
   - 想要**代码动效 + 成片源码 + 逐词对配音**：**18 号 Cinetic**
   - 想要**无镜头库、只讲原则与质检**：**25 号 video-director**
   - 想要**用 HTML 写视频、20+ 模板**：**07 号 html-video**
   - 想要**复刻爆款结构**：**21 号 Hypit**、**23 号 rea-video**
   - 想要**整条 Agent 制片流水线**：**09 号 OpenMontage**

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| 「视频里介绍的是 video-shotcraft，没提到 workbuddy」 | ✅ 项目是 `Vincentwei1021/video-shotcraft`（Claude Code / Codex Skill），与 WorkBuddy 无直接绑定 |
| 「在 GitHub 找到对应仓库」 | ✅ 主仓 `Vincentwei1021/video-shotcraft`，**Apache-2.0**，★29,662，Fork 2,712；另有多个同名 fork，认准 owner |
| 「按 README 指引把 skill 添加到 Codex 或 Claude 的插件目录即可」 | ✅ 最直接是 `npx skills add Vincentwei1021/video-shotcraft`，或在 Agent 里说「Install this skill for me: <仓库地址>」；也支持 skill 目录安装 |
| （原文未说明用途与规模） | ✅ 补全：Remotion 代码渲染产品宣传片，**124 张镜头卡 / 150 个镜头 / 10 类**，含卡点、音效、逐帧 QA、Motion Workbench 编辑器、剪映草稿导出、姊妹项目 video-talkcraft |
