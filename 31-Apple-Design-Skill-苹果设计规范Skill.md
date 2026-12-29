# 31 · Apple Design Skill —— 把 123 页苹果 HIG 塞进 Agent：让 AI 按苹果规范评审与修正界面

## 📌 一句话定位

**apple-design-skill**（`dickwu/apple-design-skill`）是一个给 AI 编程 Agent 用的**设计规范 Skill**：它把 **123 页 Apple Human Interface Guidelines**（直取自 developer.apple.com）连同 **57 个 Components 页面**打包成可检索规则，附带 token 表、**对比度计算脚本** `scripts/contrast.mjs`、代码审计（code-audit）与改进（improvement）两种模式。让 Agent 不再凭感觉说「改高级点」，而是按苹果规范给出**可计算的数值修正**。

> ⚠️ **认准 owner**：GitHub 上同名/近名仓库很多，本条核实的是 **`dickwu/apple-design-skill`**（README 称 *"against 123 HIG pages pulled straight from developer.apple.com"*，★10,101）。**非 Apple 官方项目**（仓库有 `NOTICE.md` 声明与 Apple 无关联）。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/dickwu/apple-design-skill |
| 官网/演示站 | https://apple-design-skill.lifefarmer.ca |
| 规范来源 | Apple HIG：https://developer.apple.com/design/human-interface-guidelines/ （123 页，逐页抓取） |
| 技能本体 | `SKILL.md`、`references/`（HIG + Components 规则）、`scripts/contrast.mjs`、`NOTICE.md` |
| 安装来源 | skills.sh 生态（`npx skills add dickwu/apple-design-skill`） |

## ⭐ 热度与许可（核实于 2026-12-29）

- **Star**：**10,101** ｜ **Fork**：744 ｜ 主语言：**JavaScript**
- **License**：**MIT** ✅（⚠️ 仓库同时声明 **MIT 不适用于 Apple 的指南原文**——原文版权归 Apple，见 `NOTICE.md`）
- **创建**：2026-02-27 ｜ **最后 push**：2026-12-23（活跃）
- **非 Apple 官方**，独立开发者项目

## 🛠 核心功能与亮点

### 1️⃣ 规范库（确实内置 123 页 HIG）
- **123 页 HIG** 从 developer.apple.com 抓取整理，覆盖**排版、颜色、深色模式、布局、材料、动效、可访问性**等
- 另有 **57 个 Components 页面**（按钮、列表、导航、表单…）
- README 原句：*"against 123 HIG pages pulled straight from developer.apple.com"* → **原文「123 页」属实**

### 2️⃣ 覆盖平台与框架
- **框架**：Flutter、React Native、Tauri、Electron、**SwiftUI / UIKit / AppKit**
- **平台特性**：含 **iPhone Duo 双屏** 等新形态，以及 Web 端构建路线
- 不止苹果原生：Web/跨端项目也能用同一套规则做校验

### 3️⃣ 可计算的工程化能力
| 能力 | 说明 |
|---|---|
| **Token 表** | 颜色/间距/字阶等设计 token 对照，便于 Agent 直接改代码里的数值 |
| **对比度检查** | `scripts/contrast.mjs` —— 可直接算 WCAG 对比度，不是「看着像」 |
| **Code Audit 模式** | 审现有代码/界面，列出违反 HIG 的具体位置与数值 |
| **Improvement 模式** | 按 HIG 规则直接改，给出修改前后对比 |
| **Eval prompts** | 仓库内置评测用例，验证 Skill 是否被正确触发与遵守 |

### 4️⃣ 触发方式
- 在支持 Skill 的 Agent 里输入 **`/apple-design`** 即可调用（或按 README 的触发词）

## 📋 安装与使用步骤

### 路线 A：skills CLI（最通用）
```bash
npx skills add dickwu/apple-design-skill
```
可选参数（README 列出）：
```bash
npx skills add dickwu/apple-design-skill --list          # 先看清单
npx skills add dickwu/apple-design-skill -a claude-code  # 指定装到 Claude Code
npx skills add dickwu/apple-design-skill -a cursor       # Cursor
npx skills add dickwu/apple-design-skill -a codex        # Codex
npx skills add dickwu/apple-design-skill -g              # 全局
npx skills update apple-design                            # 后续更新
```

### 路线 B：Codex / Claude Code 插件市场
```text
# Codex
/plugin marketplace add dickwu/apple-design-skill
/plugin install apple-design@apple-design-skill
```
```text
# Claude Code
/plugin marketplace add dickwu/apple-design-skill
/plugin install apple-design@apple-design-skill
```

### 路线 C：手动克隆（Claude Code）
```bash
mkdir -p ~/.claude/skills
git clone https://github.com/dickwu/apple-design-skill ~/.claude/skills/apple-design
```
- Codex 也可用 submodule 方式引用（README 提到 `.design-rules` 目录用法）

### 使用
1. 在 Agent 里输入 `/apple-design`（或按 README 的触发句）
2. 让它 **audit** 你的界面/代码：列出违反项（字号、对比度、间距、命中区）
3. 选 improvement 模式让它直接改
4. 对改完的界面再跑一次 `scripts/contrast.mjs` 验证数值

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| Agent | 支持 Skills 的 Agent：**Claude Code / Codex / Cursor** 等（任何能读 `SKILL.md` 的 Agent 都能用） |
| 运行时 | **Node.js**（`npx skills` 安装、`scripts/contrast.mjs` 脚本） |
| 网络 | 首次安装需能访问 npm / GitHub；HIG 规则已内置，日常使用不需联网 |
| 操作系统 | macOS / Windows / Linux 均可 |
| 模型 | 原文称「支持 DeepSeek、豆包、GLM 等主流 Agent」——**Skill 本身是 Markdown + 脚本，任何能读文件的模型都能用**，但强推理模型审计质量更好；这些具体模型组合未见官方 README 逐一认证 |

## 🎯 适用场景与目标用户

- **网页/报表界面发灰发乱**：引入该 Skill 做设计校验（原文行动指南第 1 条）
- **深色模式对比度不达标**：重点查小字号对比度（原文建议深色模式 ≥ 7:1）
- **想让 AI 按数值优化**而不是凭感觉「改高级」（原文行动指南第 3 条）
- **跨端应用**：Flutter / RN / Tauri / Electron 项目需要苹果味的设计规范
- **iOS/macOS 原生开发**：SwiftUI / UIKit / AppKit 直接对照 HIG
- **不适用**：想快速生成整套视觉稿/插画（它是规范审计，不是设计生成器）

## ⚠️ 注意事项与限制

1. **同名仓库多，认准 `dickwu/apple-design-skill`**：这条原文未给仓库地址，只给了主题；社区存在多个类似「Apple Design Skill」，Star 与内容差异很大。
2. **许可范围要分清**：**代码 MIT**，但 **Apple HIG 原文本版权属 Apple**，仓库用 `NOTICE.md` 做了说明；不要把抓取的 HIG 内容当自有素材再分发。
3. **「3.03:1 → 7.97:1」未在 README 找到**：原文这条属于**社区/作者演示案例**，仓库 README 没有写这组具体数字。对比度可以自己用 `scripts/contrast.mjs` 复现验证。
4. **非 Apple 官方**：独立项目，与 Apple 无关联；HIG 更新后需等仓库同步（看它更新频繁，2026-12-23 仍有 push）。
5. **「支持 DeepSeek/豆包/GLM」是泛化说法**：Skill 本质是 Markdown + 脚本，**任何 Agent 都能装**；但不同模型的注意力与工具调用能力差异会直接影响审计准确度，官方 README 未逐一点名这些模型。
6. **审计 ≠ 审美**：它擅长对比度、字阶、间距、命中区等**可量化规则**；品牌气质、创意方向仍需人来判断（原文也说「把判断留给人」）。
7. **HIG 会变**：苹果每年更新 HIG 与组件，规则库需要跟着更新（`npx skills update apple-design`）。

## 📖 学习建议与进阶方向

1. **第一天**：装好 Skill，拿一个现有页面让 Agent 做 **audit**，看它列出的违规项清单（对比度/字号/间距）。
2. **第二天**：跑 `node scripts/contrast.mjs` 算几个关键文字/背景组合，亲手验证「深色模式 ≥ 7:1」的标准；再让 Agent 出 improvement 改动。
3. **第三天**：读 `NOTICE.md` 与 `SKILL.md` 结构，把团队自己的设计 token 接到它给的规范表上，做「项目专属规则」。
4. **延伸**：
   - **网页动画与动效规范**：**17 号 Animation Handbook**
   - **设计导向的视频/UI 演示片**：**18 号 Cinetic**、**26 号 video-shotcraft**（产品片镜头卡）
   - **动效拆解与重制**：**03 号 OpenMotion**
   - **UI 审美参考**：**16 号 frame-atlas**（AI 视频审美画风图鉴）
   - **硬件/电路设计平台（同为规范类）**：**32 号 Tinkercad**

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| 「Apple Design Skill 开源项目，给 AI Agent 装上苹果设计规范，一键提升网页界面质感」 | ✅ 存在，认准 **`dickwu/apple-design-skill`**（★10,101、Fork 744） |
| 「采用 MIT 协议开源，可自由使用和修改」 | ✅ 代码 **MIT**；⚠️ 但仓库声明 **Apple 指南原文本不适用 MIT**（见 `NOTICE.md`），且项目非 Apple 官方 |
| 「内置 123 页苹果官方《人机界面指南》，涵盖排版、颜色、深色模式等」 | ✅ **123 页属实**（README："against 123 HIG pages pulled straight from developer.apple.com"），另含 **57 个 Components 页**；覆盖排版/颜色/深色模式/可访问性等 |
| 「支持 DeepSeek、豆包、GLM 等主流 AI Agent 按需调用」 | ⚠️ Skill 本体是 Markdown + 脚本，**任何 Agent 都能装**（官方给的是 Claude Code / Codex / Cursor 安装方式）；「DeepSeek/豆包/GLM」未见官方逐一认证 |
| 「实测暗黑报表界面修正对比度硬伤，如 3.03:1 提升至 7.97:1，重构后信息层级更清晰」 | ⚠️ **未在 README 找到该组数字**，属社区/作者演示案例；仓库确有 `scripts/contrast.mjs` 可自算对比度，深色模式 ≥ 7:1 的建议与原文一致 |
| 「重点查小字号对比度，深色模式建议达到 7:1」 | ✅ 与 HIG/WCAG 的「7:1（AAA）」口径一致，属于可执行建议 |
| （原文未提） | ✅ 补全：创建 2026-02-27、最后 push 2026-12-23；支持 Flutter/React Native/Tauri/Electron/SwiftUI/UIKit/AppKit；含 iPhone Duo 双屏、Web 构建路线、token 表、code-audit 与 improvement 模式、eval prompts；安装 `npx skills add dickwu/apple-design-skill` 或 plugin marketplace |
