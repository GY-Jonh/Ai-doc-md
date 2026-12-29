# 33 · Freepi —— 「看广告换免费 Token」的 AI 编程 CLI（free-pi-cli），免费档数据会被用于训练

## 📌 一句话定位

**Freepi**（https://freepi.ai/）是一个**用广告补贴算力**的 AI 编程代理平台：安装 CLI **`free-pi-cli`**，登录后即可在终端里用大模型写代码——**免费档 $0**含**限时无限**的 **DeepSeek V4.1 Flash**、其他模型的**每日额度**、**终端广告**与**赞助推荐**；代价是**免费档的会话会被存储并可能用于训练**。它也提供 **OpenAI / Anthropic 兼容的 Inference API**（`https://inference.freepi.ai/v1`），但 API 同样要求同意把 prompt/代码/工具输出用于广告与训练。

> ⚠️ **先说结论**：产品与域名**真实存在**（官网、`llms.txt`、`getting-started` 文档均可读），但原文的「每天 14 亿 Tokens」「deepseek v4.1flash1214 / GLM 5.3falsh」「完全免费、量大无限」**都不准确**：官方**未公布**「14 亿/天」这一额度；「无限」只适用于**限时的 DeepSeek V4.1 Flash**一条线路；免费档的核心代价是**广告 + 数据用于训练**。**涉及隐私/商业代码请谨慎**。

## 🔗 项目地址

| 类型 | 链接 |
|---|---|
| 官网 | https://freepi.ai/ |
| 机器可读说明 | https://freepi.ai/llms.txt |
| 快速上手 | https://freepi.ai/docs/getting-started.md |
| CLI 包名 | `free-pi-cli`（`npx -y free-pi-cli@latest` 或 `npm install -g free-pi-cli`） |
| 本地配置目录 | `~/.free-pi/agent` |
| Inference API | `https://inference.freepi.ai/v1`（Anthropic 兼容入口 `https://inference.freepi.ai`） |
| 易混淆的另一产品 | **Freebuff**（`npm i -g freebuff`）——名字像但**不是同一个东西** |

## ⭐ 热度与许可（核实于 2026-12-29）

- **不是 GitHub 开源项目**：无仓库、无 Star/Fork；CLI 以 npm 包形式分发（闭源/私有条款，使用受其服务条款约束）。
- **可核实来源**：官网首页、`llms.txt`、`docs/getting-started.md`（均为本次核实抓取）。
- **定价（官方页面）**：
| 档位 | 价格 | 官方口径 |
|---|---|---|
| **Free** | **$0**，不需绑卡 | **限时无限** DeepSeek V4.1 Flash；其他模型**每日额度**（具体值在 `/usage` 里看）；**终端广告**；**免费档 trace 会被存储并可能用于训练**；最多 **4** 个并行会话 |
| **Verified** | **$1/月** | **7,500 credits** |
| **Pro** | **$9/月** | **90,000 credits**，无广告 |
| **Max** | **$49/月** | **490,000 credits** |

## 🛠 核心功能与亮点

### 1️⃣ 终端 AI 编程代理（CLI）
- 一条命令启动：`npx -y free-pi-cli@latest`
- 登录方式：**GitHub / Google / 邮箱**
- 配置落在 `~/.free-pi/agent`（登录态、会话记录等）
- 免费档可 **4 个并行会话**

### 2️⃣ 可用模型（官方口径）
| 模型 | 说明 |
|---|---|
| **deepseek-v4.1-flash** | **默认模型**，在「无限」免费线路上（**限时**） |
| **GLM 5.3 Flash** | 每日额度内可用 |
| **Particle-1** | 也在无限线路上（官方列举） |
- `llms.txt` 原话：*"Unlimited free DeepSeek V4.1 Flash… Other models draw on a daily allowance"*

### 3️⃣ Inference API（可接自己的工具）
- Base URL：`https://inference.freepi.ai/v1`
- 兼容 **OpenAI Chat Completions / Responses** 与 **Anthropic Messages**
- ⚠️ 使用 API 需先**同意**：prompt、代码、工具输出会被**存储并用于广告与模型训练**

### 4️⃣ 商业化设计（要看清的机制）
- **免费档显示终端广告**
- 结果里可能插入**Sponsored（赞助）工具推荐**
- 这就是它「免费」的来源：**用广告收入补贴推理成本，用数据训练回收价值**

## 📋 安装与使用步骤

### 路线 A：直接跑（推荐先试）
```bash
npx -y free-pi-cli@latest
```

### 路线 B：全局安装
```bash
npm install -g free-pi-cli
free-pi          # 或包提供的可执行名，按 docs/getting-started 提示
```

### 首次启动流程
1. 要求 **Node.js 版本**：**≥ 22.15**（在 Node「Current」线需 **≥ 23.8**）
2. 启动后选择登录：**GitHub / Google / 邮箱**
3. **阅读并同意**同意页（写明：广告 + 数据可用于训练）
4. 进入交互界面，用默认 `deepseek-v4.1-flash` 开始写代码
5. 想看剩余每日额度：查阅 `/usage`（官方说每日额度在 usage 页面显示，**不在文档里写死数字**）

### 用 API（可选）
```bash
# 以 OpenAI 兼容方式调用（示例）
curl https://inference.freepi.ai/v1/chat/completions \
  -H "Authorization: Bearer <你的 key>" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"hi"}]}'
```
> key 获取与具体字段以官网 docs 为准；注意调用前需同意数据条款。

## 💻 系统与环境要求

| 项 | 要求 |
|---|---|
| 运行时 | **Node.js ≥ 22.15**（Current 线需 ≥ 23.8） |
| 系统 | macOS / Linux / Windows（只要 Node 能跑） |
| 账号 | 需 GitHub / Google / 邮箱三者之一登录 |
| 网络 | 必须联网（云端推理 + 广告投放 + 拉取模型列表） |
| 本地硬件 | 无要求（不吃本地显卡） |
| 数据 | 免费档会话数据会被存储并可能用于训练 |

## 🎯 适用场景与目标用户

- **想白嫖大模型写代码**、且**不介意广告与数据被训练**的个人学习/玩具项目
- **无法刷卡/没有海外支付**的新手：$0 起步，先试再说
- **想拿个 OpenAI/Anthropic 兼容端点做小实验**：$1/月起有 credits
- **公司代码 / 私有仓库 / 客户数据**：⚠️ **不建议**用免费档（数据会入训练）
- **想要稳定不限量的生产环境**：不适合，选正式付费 API 或本地模型

## ⚠️ 注意事项与限制

1. **原文「每天 14 亿 Tokens」查不到官方出处**：官方**没有公布**「14 亿/天」这一数字；免费额度是「**限时无限 DeepSeek V4.1 Flash** + 其他模型**每日额度**（在 `/usage` 显示）」。请勿按「每天 14 亿」做规划。
2. **模型名原文写错**：「deepseek v4.1flash1214」「GLM 5.3falsh」——官方写法是 **DeepSeek V4.1 Flash**（默认）与 **GLM 5.3 Flash**（另有 Particle-1）；模型列表可能随时更新。
3. **「看广告就能完全免费、量大无限」只对一条线路成立**：只有 DeepSeek V4.1 Flash（及官方列举的无限线路）是**限时无限**；其他模型吃每日额度；付费档才有 credits、去广告（$1/$9/$49）。
4. **隐私代价是核心风险（最重要）**：免费档 **trace 会被存储并可能用于训练**；Inference API 明确要求同意 **prompt / 代码 / 工具输出**用于广告与训练。**别把公司代码、密钥、客户数据、私密文档丢进去**。
5. **广告与赞助推荐会进你的工作流**：免费档有终端广告，结果里可能带 Sponsored 工具推荐——这不是「纯工具」，要能接受商业介入。
6. **不是开源项目、无仓库可查**：属于商业 SaaS/CLI，条款与模型会变；「实测速度超快」是原文主观感受，官方未公布基准。
7. **别和 Freebuff 搞混**：`npm i -g freebuff` 是另一款产品；原文未提，网络上常被混着讲。
8. **可信度提示**：原文（`ai文档.md`「##33」）明显带短视频营销话术（#AI编程 #免费编程 等标签、夸张数字），核实后请按「**可尝鲜、勿托付敏感数据**」对待。
9. **可达性不稳定**：本次核实中官网内容（首页、`llms.txt`、`docs/getting-started.md`）已读到，但复测时本机 curl 访问 `freepi.ai` 超时（`www.freepi.ai` 返回 301 跳转到 `freepi.ai`，服务在 Vercel 上）；若你打不开，换网络/代理再试。

## 📖 学习建议与进阶方向

1. **第一天**：`npx -y free-pi-cli@latest`，登录并读完同意页，用默认 DeepSeek V4.1 Flash 跑一个公开/玩具项目，看 `/usage` 的真实额度。
2. **第二天**：对比「免费档（广告+训练）」与「$1 Verified」的差别，决定是否付费；把个人项目与公司项目**严格分开**。
3. **第三天**：如果要接自己的工具，试 Inference API 的 OpenAI/Anthropic 兼容端点，但先在**非敏感数据**上验证。
4. **延伸（更可控的替代方向）**：
   - **本地/自托管写代码 Agent**：**25 号 video-director**（Claude Code Skill）、**26 号 video-shotcraft**
   - **本地免费跑视频/图像模型**（不吃云端 Token）：**24 号 FreeVideo**、**27 号 Tela**、**28 号 infinite-creation**
   - **设计规范类 Skill（自带规则，不消耗云额度）**：**31 号 Apple Design Skill**
   - **本目录主入口**：**00-总目录与去重说明**

## 📚 与原文的核对

| 原文说法 | 核实结果 |
|---|---|
| 「Freepi 每天免费送你 14 亿 Tokens」 | ❌ **未找到官方口径**：官网/`llms.txt` 未公布「14 亿/天」；实际是「**限时无限** DeepSeek V4.1 Flash + 其他模型**每日额度**（在 `/usage` 查看）」 |
| 「支持最新 deepseek v4.1flash1214、GLM 5.3falsh 等国产模型」 | ⚠️ 名称有误；官方写法 **DeepSeek V4.1 Flash**（默认、限时无限线路）、**GLM 5.3 Flash**、**Particle-1** |
| 「看广告就能完全免费、量大无限」 | ⚠️ 部分成立：免费档 $0、有**终端广告**与**赞助推荐**，但「无限」只限 **DeepSeek V4.1 Flash 限时线路**；其他模型有每日额度；$1/$9/$49 档为 credits 制并去广告 |
| 「实测速度超快」 | ⚠️ 主观感受，官方未公布基准；不作核实结论 |
| （原文未提） | ✅ 补全：CLI 为 npm 包 **`free-pi-cli`**，`npx -y free-pi-cli@latest`，需 **Node ≥ 22.15**（Current ≥ 23.8）；GitHub/Google/邮箱登录；配置在 `~/.free-pi/agent`；免费档**数据会被存储并可能用于训练**；Inference API 兼容 OpenAI/Anthropic 但同样要求同意数据用于广告与训练；官网 freepi.ai、`llms.txt`、`docs/getting-started.md` |
| （原文未提风险） | ✅ 补全：**疑似营销内容/推广话术**，使用前先读同意页；**不要输入公司代码/密钥/客户数据**；免费档最多 4 并行会话 |
| （可达性） | ⚠️ 官网内容已读到；复测时本机访问 `freepi.ai` 超时，`www.freepi.ai` 301 跳转至前者（Vercel），属网络/可达性问题，不是站点不存在 |
