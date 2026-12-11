---
title: 'Context Mode 评测：99% 工具输出不进上下文——沙箱执行 + SQLite FTS5 搜索，免费本地零遥测'
date: 2026-12-11
tags: ['Context Mode', 'Coding Agent', '上下文管理', 'MCP', 'Claude Code', 'Codex', 'Gemini CLI', '开源工具', 'Token 优化']
categories: ['AI 工具评测']
description: 'Context Mode（mksglu，Elastic License 2.0，约 35.9k 星）是免费本地的 Coding Agent 插件：把工具输出拦在上下文窗口之外，沙箱执行 + SQLite FTS5 全文检索，上下文字节量最多省 99%。一套装 11 个 Agent，零遥测，Claude Code 两条命令即可上手。'
---

# Context Mode 评测：99% 工具输出不进上下文——沙箱执行 + SQLite FTS5 搜索，免费本地零遥测

**Context Mode**（mksglu/context-mode）的官方定位一句话：**「A free, local plugin that keeps tool output out of your coding agent's context window」**——把 Coding Agent 的工具输出挡在上下文窗口外面。它通过 MCP server + hooks 拦截大输出，在本地沙箱里执行，用 SQLite FTS5 做全文索引，上下文里最多只留 2,048 字节的「状态块」，官方实测节省最高 **99.8%**。仓库约 **35.9k 星、2.5k fork**，2026 年 12 月 10 日刚发 v2.2.12（254 个 release、4,918 个提交、119 位贡献者），12 月 11 日当天仍在合并代码，并长期挂着 GitHub Trending。

- **GitHub 仓库**：https://github.com/mksglu/context-mode（约 35.9k 星、2.5k fork，主维护者 Mert Köseoğlu）
- **官网**：https://contextmode.ai/（含安装指引与原理图）
- **社区**：Discord（discord.gg/DCN9jUgN5v，维护者本人在群里）
- **许可**：Elastic License 2.0（ELv2，源码开放、个人免费，非 OSI 认证开源）
- **版本**：v2.2.12（2026-12-10），发布节奏极快
- **形态**：本地插件 / MCP server，JavaScript 为主，装完即可离线使用，零遥测

---

## 背景：Coding Agent 最大的隐性成本是「上下文爆炸」

用 Claude Code、Codex 这类工具做过重活的人都知道一个现象：Agent 一跑长任务就「变笨」。根因不在模型，而在**工具输出**：一次 `gh issue list --json` 可能灌进 180KB，一次 `biome lint` 灌进 288KB，一次 `git log --stat` 灌进 164KB——这些原始 JSON/日志绝大多数字节对回答毫无帮助，却实实在在地占满上下文窗口、稀释关键信息、按 token 计费，最终逼得 Agent 提前压缩（compact）掉真正重要的对话历史。

市面上的解法分两类：一是**原生 auto-compact**（把上下文摘要成几行，有损、不可查）；二是**压缩层**（如本站 8 月评过的 Headroom，有损压缩 + 可逆检索）。Context Mode 走的是第三条路：**不压缩、不摘要，直接不让原始数据进上下文**——拦截大输出，让 Agent 写一段短脚本在沙箱里处理，只有脚本 `print` 出来的结果（通常几百字节）进入上下文；原始输出存进本地 SQLite FTS5 索引，需要时全文检索。等发生 compact 之后，最多 2,048 字节的「状态块」把检索句柄交还给 Agent，下一轮继续按需取数。

官方基准（在 Claude Code 2.1.312 上实测，附复现步骤）：

| 场景 | 原始输出 | 进入上下文 | 节省 |
| --- | --- | --- | --- |
| 列出 40 个 issue（gh CLI） | 182,943 B | 850 B | 99.5% |
| 列出 25 个 PR 含检查（gh CLI） | 195,471 B | 776 B | 99.6% |
| 跑 1,106 个测试（Vitest） | 62,909 B | 429 B | 99.3% |
| lint 整个源码目录（Biome） | 288,523 B | 577 B | 99.8% |
| 读 300 个 commit（git log --stat） | 164,385 B | 268 B | 99.8% |
| 读容器日志（docker logs） | 60,374 B | 587 B | 99.0% |

---

## 核心功能

### 1. 输出拦截 + 沙箱执行（Code Mode，立身之本）

PreToolUse hook 识别「大读取/大输出」时直接拦下，让 Agent 改写一个短脚本，由 MCP server 在**本地沙箱**里执行。只有脚本打印的内容进入上下文——「Agent 写代码代替读数据」的 Code Mode 思路。跑完 1,106 个测试只回 429 字节，而不是 63KB 的逐条 verbose 输出。

### 2. SQLite FTS5 全文检索，原始数据不丢

被拦下来的原始输出全部索引进本地 SQLite（FTS5 全文检索引擎），Agent 随时可以 `ctx_search` 按关键词找回来——**比 compact 摘要可查、比压缩层无损**，且完全本地，装完即可离线使用。

### 3. 一套装 11 个 Agent，生态通吃

Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI、Qwen Code、VS Code（Copilot）、ZCode 等 11 个 Coding Agent 各有对应插件/扩展分发渠道（GitHub marketplace 或 npm），Cursor、Kiro、Antigravity、Zed 等也有适配。同一个引擎、同一份 SQLite 索引，Agent 之间互不隔离。

### 4. compact 后 2,048 字节状态块，长任务不掉链子

会话发生压缩后，Context Mode 只交回一个 ≤2,048 B 的状态块（句柄 + 检索方式），Agent 不靠记忆、靠检索继续干活——这是它宣称「上下文字节量省 99%」仍能保持答案准确性的关键机制。

### 5. 零遥测 + 自带体检与统计

- 零遥测、全本地，提示词与代码不出机器；
- `/ctx-stats`（ctx_stats skill）：跑完任务看一眼节省报告，直观验证省了多少；
- `/ctx-doctor`：一键体检，排查 hook/索引/沙箱问题，报告直接贴 Discord 求助。

---

## 适用人群

- **重度使用 Claude Code / Codex 做长任务的开发者**：跑大型 lint、全量测试、批量 git 分析时上下文最先爆炸，Context Mode 收益最大；
- **多 Agent 混用的人**：同一份本地索引跨 11 个 Agent 共享，切工具不用重建；
- **成本敏感用户**：上下文省 99%，按 token 计费的 API 账单直接跟着降；
- **隐私敏感场景（内网/企业）**：全本地、零遥测、可离线，代码与日志不出本机；
- **不适合**：只是轻中度使用（单次会话工具输出不大）的，原生 compact 够用，装它边际收益小；用**不支持 hook 机制**的自研 Agent 框架的，需要自己实现拦截层，直接装不上。

---

## 与同类工具对比

| 方案 | 机制 | 数据完整性 | 可检索 | 本地离线 | 成本 | 最适合 |
| --- | --- | --- | --- | --- | --- | --- |
| **Context Mode** | 拦截 + 沙箱 + SQLite FTS5 | 无损（原始全存） | 全文检索 | ✅ | 免费（ELv2） | 长任务 Agent 防上下文爆炸 |
| Headroom（本站 08-26 已评） | 有损压缩 + 可逆检索（CCR） | 有损（可回查原文） | 按需取原文 | ✅ | 免费开源 | 全类型输入压缩，含 RAG/日志 |
| 原生 auto-compact | 摘要压缩对话历史 | 有损（摘要后找不回） | ❌ | — | 内置 | 轻中度使用、不想装插件 |
| claude-mem（本站 10-06 已评） | 跨会话记忆 | 记忆向 | 记忆检索 | ✅ | 免费 | 跨会话记住项目上下文 |

一句话定位：**Headroom 管「压进去」，compact 管「摘要掉」，Context Mode 管「别进来」**——它是「让 Agent 靠检索而非记忆读大输出」这条路线上目前最完整的免费方案。短板也清楚：ELv2 非 OSI 开源（不能拿去做托管服务），基准数据来自项目自身、缺独立验证，Code Mode 的效果依赖 Agent 写脚本的能力（模型越弱，脚本质量越飘）。

---

## 如何使用：具体步骤

**1. Claude Code 安装（两条命令）**

```bash
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode
```

**2. 其他 Agent 安装**

- Codex：`codex plugin marketplace upgrade context-mode`（npm 渠道含一次 hook 信任步骤）；
- VS Code（Copilot）：走 npm，升级用 `context-mode upgrade`；
- Qwen Code：`qwen extensions update context-mode`；ZCode：`zcode plugins update context-mode@context-mode`；
- Pi / OMP / OpenCode / Gemini CLI / Kiro / Cursor / Antigravity / Zed：走 GitHub 渠道分发，官网 contextmode.ai 有逐 Agent 安装指引。

**3. 跑一个真实任务验证**

给 Agent 派一个会产生大输出的活（如「把仓库里 40 个 open issue 按标签分组统计」），正常对话，观察工具调用走的是 `ctx_execute` 而不是直接 Read/跑命令。

**4. 看节省报告**

```text
/ctx-stats
```

直接读出本次会话拦截了多少字节、进了多少字节、省了多少——官方建议「跑完自己读一遍报告」。

**5. 排障**

遇到问题先跑 `/ctx-doctor`，把完整报告贴到 Discord（维护者在群里），比盲查高效得多。

---

## 总结：推荐指数

**推荐指数：4.5 / 5** ⭐⭐⭐⭐½

Context Mode 解决的是 Coding Agent 时代最痛、也最没人认真解决的问题之一：**大输出把上下文吃爆，Agent 变笨 + 账单变贵**。它的答案很聪明——不压缩、不摘要，直接拦截 + 沙箱执行 + FTS5 检索，原始数据无损可查，compact 后 2,048 字节状态块兜底。35.9k 星、11 个 Agent 通吃、零遥测全本地、维护者日更，工程完成度在这个细分赛道里属于第一梯队。

扣的 0.5 分给三点：ELv2 许可（Elastic License 2.0）不是 OSI 开源，企业内网托管分发场景需法务过目；官方 99% 节省数据来自自家基准，缺第三方独立验证；Code Mode 把「读数据」转成「写脚本」，弱模型上脚本质量不稳，收益会打折。但就「免费、本地、两条命令装进 Claude Code 就省 99% 上下文」这个核心价值而言，**它是目前 coding agent 生态里最值得装的免费插件之一**——和 Headroom 互补：轻装上阵选它，全链路压缩选 Headroom，两个一起装也不冲突。

📌 想了解更多 AI 工具与智能体推荐？浏览本站 [全部 85 款在线 AI 工具 →](/tools/)
