# 21 · Hypit —— 给 AI Agent 一条视频，让它克隆出整套可编辑的工作流

## 📌 一句话定位

**Hypit 给 Claude Code、Codex 等 AI Agent 一套「做视频的语言和系统」**：丢给它一条爆款视频，Agent 把这条视频**克隆成完整 workflow**——画面、字幕、B-roll、特效全部按「词」而不是按「秒」锚定，于是换上主播、产品、语言就能批量产出变体；官方口号是「1 command, 100 variants, 100M views」。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| GitHub | https://github.com/hypit-ai/hypit |
| 官网 / Demo | https://hypit.ai/ ｜ Quickstart：https://hypit.ai/quickstart/ |
| 中文 README | 仓库 `README.zh-CN.md` |
| 社区 | Discord `discord.gg/85hnyQnxpn`、Telegram `t.me/hypitai`、X `@hypitai` |
| 模型/部署合作指南 | `docs/guide/agents.md`、`docs/guide/service-partners.md` |

## ⭐ 热度与许可（核实于 2026-12-29）

- **Star**：**33,747** ｜ **Fork**：4,057 ｜ 主语言：**TypeScript**
- **License**：README 徽章写 **Apache-2.0 with conditions**，仓库 `LICENSE` 名为 **Hypit Open Source License**（GitHub API 判定 `Other / NOASSERTION`）——**不是标准 Apache-2.0**，商用前要读 LICENSE
- **创建**：2026-07-29 ｜ **最后 push**：2026-12-28（活跃）｜ 最新发布 **v0.3.8**（2026-12-07）
- **曾获 Trendshift**：当日 #1 Repository of the Day / TypeScript 日榜、周榜入榜

## 🛠 核心功能与亮点

### 1️⃣ 克隆的是 workflow，不是脚本
- 官方原话：不是只拆个脚本，而是把**画面、字幕、B-roll、特效**整套复刻成一份**可编辑、可重复运行**的合成（composition）
- 锚定方式：素材和字幕**锚定在词上**（anchored to words），所以换配音/换文案后时间轴自动跟着走

### 2️⃣ 一个 workflow 批量出变体
- 复用已有合成与素材，只重新生成「变了的部分」——官方称「One workflow, 100 variants」
- 换主播、换产品、换语言、换画幅比，都能从同一份 workflow 派生

### 3️⃣ 可插拔组件
- **换 host（主播）不动字幕**：用已安装的包、改示例，或自己写
- 模板起步 / 从零描述也可以：不一定非要从克隆开始

### 4️⃣ 100 个独特音色的 AI 人物
- README 提供「Get 100 FREE AI Avatars with unique voices」资源链接（Google Drive）——这正是原文「100 个独特音色」的出处

### 5️⃣ 典型场景（官方列出的）
- 付费投流广告：克隆 Meta 广告库里的赢家素材，换产品当天出 50 个 hook 变体
- 爆款复刻：TikTok / Reel / Short 变成模板，换主播、钩子、产品、语言、比例
- 多语言/多版本分发、口播、播客切片等

## 📋 安装与使用步骤

### 1. 安装 Skill（一次）
```bash
npx skills add hypit-ai/hypit -g
```
- 需要 **Node.js 22.15+**（开发仓库用 pnpm 10.33 / TypeScript 5.9）
- 首次使用时，你的 Agent 会检查 Hypit 可执行文件并协助准备
- 视频项目可以放在任何目录

### 2. 在 Agent 里唤起
- 在项目里启动 Claude Code / Codex 等，使用 `/hypit` 技能（README：`The /hypit skill is available to coding agents`）
- 可以直接说「复刻这条视频：`<路径/链接>`」，或「按这个主题做一条同样的结构」

### 3. 模型从哪来
- **Hypit 本身免费用**；你的编程 Agent 与模型服务各自计费
- 官方推荐托管模型服务 **HypiHub**；也可自带 API 或本地模型——告诉 Agent 服务名和 API 文档，让它配好连接

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| Runtime | **Node.js 22.15+** |
| Agent | Claude Code、Codex 等支持 Skill 的编程 Agent |
| 模型/素材服务 | 自备：HypiHub（官方推荐）或自有 API / 本地模型；视频/图像/语音模型产生费用 |
| 系统 | 以仓库 Quickstart 为准（官方示例提到并发无头 Chromium 渲染） |

## 🎯 适用场景与目标用户

- **信息流广告 / 带货投手**：一套结构批量测钩子、测产品、测语言
- **AI 口播 / 播客切片 / 多语言版本**：换主播与语言即可出片
- **做二创参考的创作者**：拆解爆款结构再自己填内容
- **想系统化做短视频的团队**：把「爆款结构」沉淀成可复用 workflow

## ⚠️ 注意事项与限制

1. **「免费」只指 Hypit 本体**：模型调用、素材生成、托管服务（HypiHub 等）都另算钱；原文「完全免费」要打个引号。
2. **许可不是纯 Apache-2.0**：仓库是自定义的 Hypit Open Source License（带条件），商用/二次分发前务必读 `LICENSE`。
3. **别直接搬运别人成片**：原文博主提醒「拿来作二创参考可以，别直接搬运」——这既是版权问题，也是平台算法会判重的问题；请只复刻结构与节奏，替换素材与文案。
4. **输出归属**：README 说「你创建的成品归你」，但第三方模型和服务有自己的条款。
5. **仍处早期版本**（v0.3.x，更新极快）：命令、接口、目录结构可能变，以仓库最新说明为准。
6. **原文说的「插件开源免费、不按人头/渲染次数收费、无水印」**：README 未见按人头/次数收费的设计，输出归你；但这条属原文/宣传口径，未逐项核实。

## 📖 学习建议与进阶方向

1. **第一天**：装好 Skill，拿一条 15–30 秒竖屏视频试克隆，看 Agent 输出的 workflow 长什么样。
2. **第二天**：在同一个 workflow 里只换主播和文案，理解「锚定在词上」比锚定在秒上省多少事。
3. **第三天**：自己写一个 host 组件，或用模板从零做一条。
4. **延伸对比**：
   - **23 号 rea-video**：偏「拆解一个视频是怎么拍的/怎么做的，输出 VIDEO.md 报告」，Hypit 偏「直接复刻成可跑 workflow」——一个重分析、一个重生产，可组合用
   - **09 号 OpenMontage**：从调研到成片的开源全流水线（含「拉片复刻」理念，但范围更大）
   - **26 号 video-shotcraft**：用 Remotion + 镜头配方卡做「可编辑的产品宣传片」
   - **24 号 FreeVideo / 27 号 Tela**：不想付 API 费时的本地生成方案
   - **30 号 板野马戏提示词**：给复刻出来的镜头加「高速动作运镜」的写词方法

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| 开源项目叫 **Hypit**，丢参考视频进去自动克隆整套可编辑工作流（画面、字幕、B-roll、特效） | ✅ 仓库 `hypit-ai/hypit`，官方描述「Clone any viral video with AI agents…footage, captions, B-roll and effects, all anchored to words instead of seconds」 |
| 「提供 100 个独特音色的 AI 人物」 | ✅ README 有「Get 100 FREE AI Avatars with unique voices」资源链接 |
| 「一个 workflow 能跑 100 个变体」 | ✅ 官方口号「1 command, 100 variants」，功能列表「One workflow, 100 variants」 |
| 「插件开源免费，不按人头或渲染次数收费、无水印」 | ⚠️ Hypit 本体免费（模型服务另付）；协议是 **Hypit Open Source License**（Apache-2.0 with conditions），不是标准开源协议；水印/收费细则以 LICENSE 与官网为准 |
| 「博主提醒别直接搬运」 | ✅ 与版权/重复内容风险一致，本文保留该提醒 |
| （原文未给链接/数据） | ✅ 补全：`github.com/hypit-ai/hypit`，★33,747，v0.3.8，Node 22.15+，安装 `npx skills add hypit-ai/hypit -g` |
