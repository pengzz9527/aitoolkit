---
title: 'gemini-skills 评测：Google 官方 Gemini API 技能库——让 Claude Code 和 Codex 写出 96% 正确的 Gemini 代码'
date: 2026-12-18
tags: ['gemini-skills', 'Gemini API', 'agent skills', 'AI 编码代理', 'Claude Code', '开源工具', 'Google']
categories: ['AI 工具评测']
description: 'gemini-skills（google-gemini/gemini-skills，Apache 2.0，约 6,100 星）是 Google 官方出品的 Gemini API 技能库：把 Interactions API、Live API、视频生成、CLI 调用的最新最佳实践打包成 agent skills，装进 Claude Code、Codex、Cursor、Antigravity 后，代理生成正确 Gemini API 代码的成功率提升到 87%–96%。12 月 18 日单日 +265 星登上 GitHub Trending。'
---

# gemini-skills 评测：Google 官方 Gemini API 技能库——让 Claude Code 和 Codex 写出 96% 正确的 Gemini 代码

**gemini-skills**（google-gemini/gemini-skills）官方定位一句话：**「Skills for the Gemini API, SDK and model interactions」**——一个把 Gemini API 最新用法打包成「技能」的仓库，让任意 AI 编码代理（Claude Code、OpenAI Codex、Cursor、Antigravity、Gemini CLI）在写 Gemini 相关代码时能查到**当下**的接口和最佳实践。仓库约 **6,100 星、650 fork**（2026 年 12 月 18 日数据），Apache 2.0 许可，2026 年 2 月 6 日创建，12 月 18 日单日 **+265 星**登上 GitHub Trending 榜。

- **GitHub 仓库**：https://github.com/google-gemini/gemini-skills（约 6.1k 星）
- **许可**：Apache 2.0（可商用）
- **官网文档**：https://ai.google.dev/gemini-api/docs
- **形态**：agent skills 仓库（SKILL.md + 辅助脚本），兼容 Claude Code / Codex / Cursor / Antigravity / Gemini CLI
- **官方实测**：装上该技能后，代理生成正确 API 代码的成功率在 Gemini 3 Flash 上达到 **87%**、Gemini 3.1 Pro 上达到 **96%**

---

## 背景：模型的「知识断层」是真实的工程问题

大模型的知识冻结在训练截止日，而 API 世界每天在变：新的模型名（`gemini-nano-banana-3`、`gemini-omni-1.2-flash`）、新 SDK（`google-genai` 取代 `google-generativeai`）、废弃接口的迁移规则、最佳实践（如 thought circulation）——**模型对自己家的新东西一无所知**。Google 官方博客把这称为 knowledge gap，并给出了量化答案：加载这套技能后，代理按最佳实践生成正确 API 代码的比例升到 87%（Flash）/ 96%（3.1 Pro）。

gemini-skills 本质是一个**针对 Gemini 生态的「上下文补给站」**：不训练新模型，而是把最新文档、SDK 模式、迁移指南和辅助脚本装进代理的工作区，让它「记得住」今天的 API。

---

## 核心功能

**1. `gemini-api-dev`：主力技能，覆盖 Interactions API 全链路**

面向用官方 SDK（Python `google-genai` / TypeScript `@google/genai`）构建应用的场景，一个技能覆盖：文本生成、多轮对话、流式输出、函数调用、结构化输出、校准决策（`gemini-decision-1`）、图像生成与编辑（Nano Banana 3）、音乐生成（Lyria 4）、语音转录（`gemini-transcribe-1`）、TTS、Voice Design/Replication、托管代理、Deep Research，以及**废弃模型的护栏**（教你怎么把旧 `generateContent` 代码迁到新接口）。

**2. `gemini-api-cli`：Shell 里直接调 Gemini**

配套官方 `gemini-api` CLI 的使用技能：命令行生成文本/图像/语音/音乐/视频、文件与 YouTube 视频分析、转录、Deep Research、Antigravity 沙箱执行，支持 `--jq` / `--body` 脚本化。适合 CI、数据管线和不想写 SDK 的场景。

**3. `gemini-live-api-dev`：实时双向流应用**

基于 WebSocket 的音频/视频/文本实时流：实时转录（`gemini-transcribe-live-1`）、实时翻译（`gemini-4-live-translate`）、语音活动检测（VAD）、函数调用、会话管理。做实时语音助手、会议字幕、同声传译类应用的人直接对口。

**4. `gemini-omni-flash-api`：视频生成专项技能**

专门针对 Gemini Omni 1.2 Flash（`gemini-omni-1.2-flash`）的视频技能：视频编辑、图像/视频参考生成、首尾帧过渡、视频延展（每轮 3–15 秒，累计最长 40 秒），走 Interactions API。

**5. 全代理平台安装矩阵**

同一套技能，官方给出六条安装路径：Vercel skills CLI、Context7、Antigravity（内置 + `agy` CLI）、Claude Code 插件市场、Cursor `/add-plugin`、OpenAI Codex 插件市场——**跨厂商分发是这套仓库最反直觉也最务实的设计**：Google 的技能，装在 OpenAI 的代理里。

---

## 适用人群

- **正在用 Gemini API 做产品的开发者**：Python/TS SDK 写多轮对话、结构化输出、Deep Research，技能里的迁移护栏和废弃模型处理能直接省掉踩坑时间
- **AI 编码代理重度用户**：你让 Claude Code/Codex 写 Gemini 代码却总被旧 API 坑——装一条技能把成功率从「凭记忆」拉到 87%–96%
- **实时音视频应用开发者**：Live API 的 WebSocket 双向流、VAD、实时转写/翻译是这套技能里最稀缺的上下文，官方文档之外的完整技能覆盖
- **视频生成玩家**：Omni 1.2 Flash 的首尾帧过渡、视频延展等玩法有专门技能描述
- **不太适合**：完全不碰 Gemini 生态（只用 OpenAI/Anthropic/DeepSeek）的团队——这是垂直技能库，不是通用工程方法论；另外仓库 README 明确写了「非 Google 官方支持产品、不在漏洞奖励计划范围内」，生产环境重度依赖前建议自己锁定版本做回归

---

## 与同类工具对比

| 维度 | gemini-skills | Context7 | 通用工程技能库（如 mattpocock/skills） | 裸读官方文档 + MCP |
|---|---|---|---|---|
| 定位 | Gemini 生态专属 API 技能 | 通用库文档检索 | 软件工程方法论 | 文档即源码 |
| 厂商 | Google（google-gemini 官方 org） | Upstash 社区 | 个人/社区 | 文档方自带 |
| 覆盖面 | Gemini 全产品线（API/CLI/Live/视频） | 任意 npm/文档生态 | 通用工程实践 | 看文档完整度 |
| 跨代理分发 | 官方六平台安装矩阵 | npx 通用 | 通用 | MCP 需逐个配 |
| 量化收益 | 官方评测 87%/96% 正确率 | 未单独量化 | 无 | 依赖代理检索质量 |

结论：gemini-skills 与 Context7 不互斥——前者是**领域技能**（写 Gemini 代码的整套上下文），后者是**文档检索**（任意库的最新文档）。与通用工程技能库比，它是「专精派」：只要你碰 Gemini API，它的命中率就远高于通用技能。相比裸读文档，它把「查文档」这个动作内化进了代理的工作流。

---

## 如何使用

**第一步：按你的代理选安装姿势（任选其一）**

```bash
# 1. Vercel skills CLI（最通用）
npx skills add google-gemini/gemini-skills --list
npx skills add google-gemini/gemini-skills --skill gemini-api-dev

# 2. Claude Code
/plugin marketplace add google-gemini/gemini-skills
/plugin install gemini-skills@gemini-skills

# 3. OpenAI Codex
codex plugin marketplace add https://github.com/google-gemini/gemini-skills
codex plugin add gemini-skills@gemini-skills

# 4. Cursor
/add-plugin google-gemini/gemini-skills

# 5. Antigravity
agy plugin install https://github.com/google-gemini/gemini-skills

# 6. Context7
npx ctx7 skills install /google-gemini/gemini-skills gemini-api-dev
```

**第二步：装到项目根目录（推荐）**

官方 FAQ 提示：若代理忽略了全局（`--global`）安装的技能，改在项目根目录安装即可。建议每个 Gemini 项目装 `gemini-api-dev`，实时应用加 `gemini-live-api-dev`，做视频再加 `gemini-omni-flash-api`。

**第三步：直接对话验证**

```text
「帮我用 google-genai（Python）写一个多轮对话服务：
 系统提示约束为 JSON 结构化输出，支持流式，
 并处理旧版 generateContent 代码的迁移」
# 代理引用技能中的模式生成代码，对照官方最佳实践检查
```

**第四步：Shell 场景**

```bash
# 装了 gemini-api-cli 技能后，让代理生成命令行调用：
gemini-api chat "总结这个 YouTube 视频" --video https://youtu.be/xxx
```

**注意**：技能本身免费开源，但调用 Gemini API 需要自己的密钥（AI Studio / 云版），模型调用按 Google 定价计费；`vertex-ai-api-dev` 技能已迁移至 google/skills 仓库，沿用旧路径的人需要改引用。

---

## 总结：把「Google 的文档」装进「全行业的代理」

gemini-skills 最聪明的设计有两个：一是**用官方评测数字（87%/96%）把「技能有用」从口号变成可验证指标**，这在 skills 生态里很少见；二是**分发矩阵覆盖到 OpenAI Codex 和 Cursor**——Google 的 API 知识，通过最顺手的代理入口送达所有开发者，这是「API 生态战」而非「工具战」的思路。

短板也清楚：它是**垂直技能库**，不碰 Gemini 生态的人没有需求；「非官方支持 + 不在漏洞奖励计划」的免责声明意味着它跟随 API 快速演进，脚本化重度使用需自行锁版本；6,100 星也说明它刚起步，技能条目目前 4 个，深度（而非广度）是后续看点。

如果你正在用 AI 编码代理写 Gemini 代码却被旧 API 反复坑，`npx skills add google-gemini/gemini-skills --skill gemini-api-dev` 是本周值得花 30 秒试的一条命令。

**推荐指数：★★★★☆（4.5/5.0）**

- Google 官方出品、Apache 2.0 免费、官方量化收益（正确率 87%/96%）、六平台安装矩阵、覆盖 API/CLI/Live/视频四条产品线
- 扣 0.5 星：仅限 Gemini 生态、非官方支持产品、API 快速演进需锁版本、当前技能条目较少
- **最佳姿势**：Claude Code/Codex 项目里装 `gemini-api-dev` + 实时应用加 `gemini-live-api-dev`；CI 场景用 `gemini-api-cli` 技能写 shell 调用

*本文基于 2026 年 12 月 18 日的公开信息（GitHub 仓库 README、Google 开发者博客、ai.google.dev 官方文档与 GitHub Trending 榜单）撰写；星标数与模型/技能命名以仓库实时状态为准。*

📌 想了解更多 AI 工具与智能体推荐？浏览本站 [全部 85 款在线 AI 工具 →](/tools/)
