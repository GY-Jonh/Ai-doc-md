# 17 · Animation Handbook —— 176 种网页动画的「可播放参考手册」

## 📌 一句话定位

一个**免费、免注册的网页动画图鉴**：176 种网页动效每个都**现场播放**，能调速度/方向等简单参数，然后**一键复制一段写给 AI 助手的提示词**，让 AI 帮你把这段动效做到自己的网站上；不想用 AI 也能看它的 `README.md` 亲手实现（原理 + 关键数值 + 生产坑）。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| 在线手册（直接用） | https://matinmonshizadeh.github.io/animation-handbook/ |
| GitHub 仓库 | https://github.com/matinmonshizadeh/animation-handbook |
| Famous effects（名站效果拆解） | https://matinmonshizadeh.github.io/animation-handbook/famous/ |
| 讨论区 | https://github.com/matinmonshizadeh/animation-handbook/discussions |
| 更新日志 | `CHANGELOG.md` ｜ 贡献指南：`CONTRIBUTING.md` ｜ 给 AI 的完整规范：`CLAUDE.md` |
| 作者 | Matin Monshizadeh（意大利博洛尼亚，视觉/图形方向） |

## ⭐ 热度与许可（核实于 2026-12-24）

- **Star**：**251** ｜ **Fork**：20 ｜ 主语言：**HTML** ｜ Open Issues：1
- **License**：**MIT** ✅（页面字体 Schibsted Grotesk 为 **SIL OFL 1.1**，见 `assets/fonts/OFL.txt`）
- **创建时间**：2026-05-19 ｜ **最后 push**：2026-12-22（**持续更新中**，正在爬 Trendshift 榜）
- **零依赖**：仓库自带徽章 `techniques-176`、`dependencies-0`、`build-none`

## 🛠 核心功能与亮点

### 176 种技法，7 大类（官方目录实测）

| # | 分类 | 数量 | 讲什么 | 代表技法 |
|:--:|---|---:|---|---|
| 01 | **Scroll-Based** | 27 | 跟着滚动位置走：视差、吸顶、scrub、吸附、滚动叙事 | Parallax Scrolling、Stacking Cards（卡片叠放）、Pin / Scrub、Scrollytelling、Horizontal Scroll、Counter Animation |
| 02 | **Entrance & Exit** | 15 | 元素进出场：淡入淡出、滑入、揭示、翻转、文字错峰 | Fade In/Out、Slide Up Reveal、Clip-Path Reveal、Split Text Reveal、Blur In、Flip In、Shatter Effect |
| 03 | **Page Transitions** | 17 | 页面/路由切换：交叉淡化、共享元素、变形、Portal、View Transitions API | View Transitions API、Shared Element、Morph、Crossfade、Zoom、Flash/Light Leak |
| 04 | **Micro-Interactions** | 44 | 交互反馈：悬停、点击、聚焦、开关、拖拽…（**数量最多**） | Hover State、Click/Tap Ripple、Focus Ring、Button Press Scale、Magnetic Button、Toggle/Switch |
| 05 | **Text & Typography** | 19 | 文字动效 | Kinetic Typography、Typewriter、Scramble/Glitch Text、Variable Font Morph、Text Clip-Path、Marquee/Ticker |
| 06 | **3D & Advanced** | 28 | 3D / Canvas / WebGL / 物理 | 3D Model Orbit、Scroll-Driven 3D Rotation、Parallax 3D Tilt、Canvas Particle、Fluid Simulation、GPGPU Particle、Ray Marching、Cloth Simulation、Depth-Map Photo、Liquid Glass |
| 07 | **Ambient & Background** | 26 | 低干扰循环背景 | Animated Gradient、Mesh Gradient、Aurora、Grain Overlay、Scanline、Starfield、Matrix Rain、Synthwave Grid、Ken Burns、Fireworks、Lightning |

### 每个技法页都有什么
- **现场播放**：打开就是活的，不是视频/GIF
- **简单参数**：速度、方向、强度等，多数页面可调；**复制的 prompt 会带上你选的设置**
- **Copy prompt**：一段纯文字描述（不是代码），贴给 AI 助手即可复刻；首页卡片也有 Copy prompt 按钮
- **See inside**：显示动效由哪些部分组成（辅助线、隐藏层、被可视化的数值）
- **Compare**：并排显示「去掉关键创意」的版本，让你一眼看懂这个技法的核心
- 每个 `README.md`：讲原理、关键数值、生产注意点（"for anyone who wants to build it by hand"）

### 其他两个入口
- **Famous effects**：收集知名网站上的经典效果，每个都给**可运行的复刻版** + 大白话说明 + 对应的手册技法 + 自己动手的 prompt（**与那些网站无关联**）
- **按页面位置找**：首页可按 Buttons / Text / Images & cards / Backgrounds / Menus & forms / Loading & alerts / Page intros / Scrolling / Page changes 筛选
- **自然语言搜索**：直接输入「cards pile up when I scroll」，边打字边匹配，命中项直接在搜索框下播放

### 设计原则（官方明说，很值得学）
1. **One technique, one folder**：一个 HTML 文件包含该动效的 HTML+CSS+JS，配一个 README；**无构建、无框架、无外部依赖**（连 CDN 都没有）
2. **Show, then explain**：演示是主产物，README 只是辅助
3. **Technique over tool**：GSAP / Framer Motion / Three.js 只在「生产备注」里提到，**从不作为条目标题**——教的招式，不是某个库
4. **Plain words, not code**：用大白话讲清楚，给 prompt 而不是硬塞代码（代码仍在源码与 README 里）
5. **Works for everyone**：手机触屏、键盘（跟随指针的效果可用方向键移动）、**尊重 `prefers-reduced-motion`**

## 📋 安装与使用步骤

### 路线 A：在线用（零门槛）
1. 打开 https://matinmonshizadeh.github.io/animation-handbook/
2. 搜索框用自然语言描述你想要的效果（如「cards pile up when I scroll」），或按页面部位筛选
3. 点开卡片看大图播放 → 调设置（速度/方向等）→ 点 **See inside / Compare** 弄懂原理
4. 点 **Copy prompt** → 贴给 AI 助手（Claude / Cursor / Qoder 等）让它集成进你的项目

### 路线 B：本地运行（离线 / 想改源码）
```bash
git clone https://github.com/matinmonshizadeh/animation-handbook.git
cd animation-handbook
python3 -m http.server 8000 --bind 127.0.0.1
# 浏览器打开 http://127.0.0.1:8000/
```
> - 不启服务器也能直接打开任意页面的 `index.html`：**动效全部能跑、页面间链接也能跳**
> - 只有一件事需要本地服务器：**首页卡片的 Copy prompt 按钮**在 `file://` 下会变成 **"Open to copy"**（点了跳到该动效页的 prompt 处再复制）
> - macOS/Linux 上若无 `python`，用 `python3`

### 路线 C：看/改单个技法源码
```
animations/<分类目录>/<技法slug>/
├── index.html     # 该动效的全部代码（标记 + 样式 + 脚本）
└── README.md      # 原理、关键数值、生产坑
```
想看某个效果的实现，直接读它的 `index.html`；想加自己的，按 `CONTRIBUTING.md` 的编写规范来。

### 路线 D：给 Claude / Cursor 当「规范素材」
仓库根目录的 `CLAUDE.md` 是写给 AI 编码助手的完整规格，可让 Agent 照它的格式帮你新增/改造一个技法。

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| 浏览器 | 当前版本的 **Chrome / Edge / Firefox / Safari** |
| 本地运行 | 只需 `git` + 任意静态服务器（Python 自带即可）；**无 Node、无 npm、无构建** |
| 设备 | 桌面与手机均可；触屏与键盘皆可操作；支持 `prefers-reduced-motion` |
| 3D 能力 | 少数页面用 WebGL（见下方降级表），其余是纯 CSS / Canvas |

**浏览器特性降级（官方列得清清楚楚）**
- **WebGL**：06 类中 **8 页**用 WebGL —— 3D Model Orbit、Depth-Map Photo、Fluid Simulation、GPGPU Particle System、Image Distortion on Hover、Ray Marching/SDF、Volumetric Smoke、WebGL Shader Animation。不支持时 Depth-Map Photo 退化为 2D canvas 分层移动，其余 7 页显示提示文字；**GPGPU 需要 WebGL 2 + 浮点颜色缓冲**
- **View Transitions API**：浏览器没有时，该页退回简单交叉淡化
- **CSS scroll-driven animations**：只有 Stacking Cards 用了它，缺失时有小脚本顶替
- **`backdrop-filter`（毛玻璃）**：Glassmorphism Animated、Liquid Glass、Scrollspy Navigation、7 个 Ambient 演示及所有动效页的顶栏都基于它；不支持时仅失去模糊（保留半透明底色）
- **Liquid Glass 的边缘折射**：只有桌面/Android 的 Chromium 系（Chrome、Edge 等）有，其他地方是普通毛玻璃

## 🎯 适用场景与目标用户

- **前端开发者**：找「这个交互该叫什么、怎么实现」的灵感库与速查表
- **用 AI 写页面的人**：不想学写动画，只要**能复制的 prompt** → 贴给 AI 就能落地
- **设计师 / 产品**：做原型前先看「有哪些招式」，并可用 Compare 讲清「为什么加这个动效」
- **教学 / 带新人**：每一个技法一个独立 HTML，适合当课堂例子
- **做 AI 视频/网页混剪的人**：配合 07 html-video / 03 OpenMotion，页面动效可作为录屏或 HTML 画面素材

## ⚠️ 注意事项与限制

1. **它教技法，不卖库**：默认只给 prompt + 原生实现；想上生产（复杂时间线、编排、ScrollTrigger）通常还要接 **GSAP / Framer Motion / Three.js**，手册的 README 里会点明。
2. **AI 复刻要验收**：Copy prompt 给你的是文字描述，不同 AI 助手写出来的代码质量参差；务必在真机检查性能、`prefers-reduced-motion`、触屏与键盘可达性。
3. **WebGL 页有硬件门槛**：GPGPU 粒子、Ray Marching、Volumetric Smoke 在低端机/无 GPU 环境会卡或直接显示提示。
4. **部分效果在 Chromium 才完整**：Liquid Glass 的折射、部分 `backdrop-filter` 表现；跨浏览器上线前要逐条降级。
5. **Famous effects 的边界**：官方声明「与这些网站及其所有者无关联」，它是**自己的可运行复刻**，不是抄源码；别拿它去宣称你有权使用对方的设计/品牌。
6. **`file://` 下 Copy prompt 有坑**：必须起本地服务器（或点页面里的 Open to copy 绕一下）。
7. **字体许可分开看**：代码 MIT，页面字体 Schibsted Grotesk 是 SIL OFL 1.1（随仓库 `assets/fonts/OFL.txt`）。
8. **项目仍在更新**（2026-12-22 仍在 push）：技法总数/分类数会变，以官网当前数字为准。

## 📖 学习建议与进阶方向

1. **第一天**：只想查一个效果时用**自然语言搜索**；把 5 个你最想放到自己站上的效果收藏起来，逐个 Copy prompt 试跑。
2. **第二天**：打开每条的 **See inside + Compare**，然后**自己手写一遍**（不看代码）——这时你才算真学会。
3. **第三天**：读一个 WebGL 页（如 Depth-Map Photo 或 3D Model Orbit）的 `index.html`，对比「AI 写的」与「作者写的」差距。
4. **进阶**：
   - 读根目录 `CLAUDE.md`/`CONTRIBUTING.md`，**提交一个自己的新技法**（一文件夹=一页 HTML+README）—— 最好的练手
   - 把几个手册技法整理成**你自己的 Skill/规范**（参考 16 号 frame-atlas 的打包方法），让 AI 统一产出符合你项目风格的动效
   - 对照学习官方 skill `gsap-scrolltrigger` / `gsap-core` 等，把手册里的「技法」映射到「库 API」
   - 上生产时关注：`transform`/`opacity` 优先、避免 layout thrashing、`will-change` 慎用、`prefers-reduced-motion`、移动端 `passive` 事件
   - 与中国工具链结合：把手册里的动效提示词改写进 07 `html-video` 的 HTML 模板里，做「会动的网页视频」

## 📚 与原文的核对

| 原文 | 核实 |
|---|---|
| 官网 `matinmonshizadeh.github.io/animation-handbook` | ✅ 可访问，标题 Animation Handbook |
| 开源仓库 `github.com/matinmonshizadeh/animation-handbook` | ✅ 存在，**MIT**，★ 251、Fork 20，2026-05-19 创建、2026-12-22 仍在更新 |
| 「直接搜名字也能找到」 | ✅ 但名字较通用（GitHub 上另有多个 animation-handbook），**认准 `matinmonshizadeh` 这个 owner** |
| （原文未给规模） | ✅ 补全：**176 种技法 / 7 大类**（27+15+17+44+19+28+26），纯 HTML/CSS/JS、无构建、无依赖、无 CDN |
| （原文未提许可与许可细节） | ✅ 补全：代码 MIT，页面字体 SIL OFL 1.1 |
| （原文未提 AI 用法细节） | ✅ 补全：首页自然语言搜索、Copy prompt（带你的设置）、See inside / Compare、Famous effects、本地 `python3 -m http.server` 运行、`file://` 下 Copy prompt 的注意点、WebGL/View Transitions 降级表 |
