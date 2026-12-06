---
title: 'Superpowers 评测：32 万星的「技能框架」让 Claude Code 先脑暴、写测试再写码——30 万星不是白来的'
date: 2026-11-29
tags: ['Superpowers', 'Claude Code', '技能框架', 'TDD', '编码 Agent', '开源工具', '方法论', 'AI Agent']
categories: ['AI 工具评测']
description: 'Superpowers（obra/Jesse Vincent，MIT，约 32.9 万星）是一套可组合的「技能 + 工作流」框架，把编码 Agent 的默认行为从「立刻写码」改成「澄清→设计→计划→执行→评审→验证」。一条命令装进 Claude Code/Codex/Cursor 等约 10 种 harness，TDD 是真强制：测试不先失败，代码会被要求删掉重写。'
---

# Superpowers 评测：32 万星的「技能框架」让 Claude Code 先脑暴、写测试再写码

**Superpowers** 的官方定位一句话：**「一套真正管用的 Agentic 技能框架 + 软件开发方法论。」** 它由 Jesse Vincent（GitHub ID: obra）与 Prime Radiant 团队开发，2025 年 10 月建库，MIT 协议免费。它不造新 Agent，而是给现有的编码 Agent（Claude Code、Codex、Cursor、Gemini CLI、Copilot CLI 等约 10 种 harness）装上一套「纪律」：把默认行为从「立刻动手写码」改成 **「澄清 → 设计 → 计划 → 执行 → 评审 → 验证」**，让 Agent 变成可复现的交付机器，而不是一锤子代码生成器。2026 年 11 月长期霸榜 GitHub Trending，星标逼近 33 万。

- **GitHub 星标**：≈329,300；29,300 forks（2026-11-29）
- **GitHub 仓库**：https://github.com/obra/superpowers
- **许可证**：MIT；主语言 Shell（技能本体是 Markdown 方法论文档 + hook 脚本）
- **核心体量**：14–15 个可组合技能 + 1 个会话启动 bootstrap（`using-superpowers`）
- **官方市场**：已上架 Anthropic 官方 Claude 插件市场（`/plugin install superpowers@claude-plugins-official`）
- **支持的 harness**：Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot CLI、OpenCode、CodeBuddy CLI、Factory Droid、Pi 等，每种需单独安装

---

## 核心功能

### 1. 技能（Skill）= 一份方法论，自动触发

Superpowers 的最小单元是技能：一个 `SKILL.md` 文件，写清楚「某类事的标准流程」。作者的原则很硬：**「你有某个技能，就*必须*用它来做这件事。」** Agent 在动手前会自动检索相关技能并加载执行，你不需要记任何命令。个人技能（`~/.config/superpowers/skills/`）可覆盖核心技能，还能用 `writing-skills` 技能按 TDD 方式给自己造新技能——框架本身可扩展。

### 2. 七阶段交付流水线：设计不批准，代码不落地

典型一次完整交付按序走七个阶段：

| 阶段 | 技能 | 干什么 |
|---|---|---|
| 1 脑暴 | `brainstorming` | 苏格拉底式提问，一次只问一个问题，产出可审阅的设计文档，**用户批准前不写一行代码** |
| 2 隔离 | `using-git-worktrees` | 开独立 worktree + 新分支，先验证测试基线干净 |
| 3 计划 | `writing-plans` | 拆成 2–5 分钟/个的任务，每个任务写明文件路径、完整代码、验证步骤 |
| 4 执行 | `subagent-driven-development` / `executing-plans` | 每个任务派一个**全新上下文**的 subagent，或当前会话内联批量执行 |
| 5 测试 | `test-driven-development` | 强制 RED-GREEN-REFACTOR：先写失败测试、看它失败、再写最小实现 |
| 6 评审 | `requesting-code-review` / `receiving-code-review` | 独立评审 subagent 做两段检查（规格符合 → 代码质量），**Critical 问题阻塞推进** |
| 7 收尾 | `finishing-a-development-branch` | 确认测试通过、分支干净，给出 merge/PR/保留/丢弃选项并清理 worktree |

配套还有 `/brainstorm`、`/write-plan`、`/execute-plan` 斜杠命令驱动整条链。

### 3. 真强制的 TDD，不是建议

这是整套框架的心脏。测试先写、必须看到它失败（失败原因要讲得清）、再写最少代码让它转绿、然后提交。官方文档明确：如果在测试之前写了实现代码，技能会要求**删掉重写**。YAGNI/DRY 被写进计划模板——任务粒度刻意压到「一个没有项目背景的初级工程师也能照做」的程度。

### 4. 多 harness 通用 + 可度量自我改进

- 安装因平台而异（Claude Code 走插件市场、Codex 走 URL 安装说明、OpenCode 走 git 插件规格），但技能本体通用；
- 官方发布说明里有「自我回归测试」：例如 v7.0.1 报告 `brainstorming` 跳过设计文档的行为从 24/24 次复现修到 3/24 才发版——把 Agent 行为当被测对象来管，这在技能库里很少见；
- 可选的可视化伴侣组件会上报粗略使用量，`SUPERPOWERS_DISABLE_TELEMETRY=1` 一键关闭。

### 5. Subagent 编排：上下文卫生是核心卖点

subagent 模式下，每个任务由一个**干净上下文窗口**的新 subagent 执行，主会话只做编排与评审——避免长会话上下文膨胀导致的质量衰减；两阶段评审也分别独立运行，防止第一段评审的偏见渗入第二段。代价是 token 成本明显更高（小任务官方自己都说 overkill）。

---

## 适用人群

- **Claude Code / Codex / Cursor 重度用户**：想让 Agent「有章法」——先问清楚、先写测试、被人（或 Agent）评审再交付；
- **带人团队的技术负责人**：把「设计文档 + 小任务计划 + 强制评审」沉淀为可执行技能，比写 SOP 文档有效得多；
- **内部工具 / 业务系统开发者**：Medium 上真实案例（逾期费工具）显示，独立评审 Agent 在一个小项目里抓出 3 个真实 bug（Excel UTF-8 CSV 拒绝、空行中断、NaN 金额崩溃）；
- **想学「Agent 技能工程」的人**：15 个技能全是可读 Markdown，是研究「harness + skills + 方法论」范式的最佳教材；
- **不适合的**：单行小修改、demo 式一次性任务——流程开销大于收益；没有 git 仓库（至少 1 个 commit）的项目也直接起不来。

---

## 与同类工具对比

| 方案 | 定位 | Superpowers 的差异 |
|---|---|---|
| **GSD Core** | 项目管理视角：72 命令 + 36 Agent，`/gsd-*` 显式驱动，状态写 `.planning/` 磁盘 | Superpowers 管**工程纪律**（技能自动触发），GSD 管**项目节奏**；社区已验证两者可拼（GSD 执行器注入 Superpowers 的 TDD 技能） |
| **Claude Code 内置 Skills** | 官方轻量技能机制，靠用户自己写 | Superpowers 是「官方技能机制 + 一套被验证过的方法论 + 自动触发 bootstrap」的打包成品，开箱即纪律 |
| **obra/superpowers vs 直接手写 CLAUDE.md 规则** | 手动 prompt 约束 | 技能按需加载不常驻上下文，且带自我回归测试；手写规则靠自觉，无验证机制 |
| **LangChain / LangGraph** | 应用开发框架（写代码调 Agent） | 完全不同赛道：Superpowers 是**给现成编码 Agent 装方法论**，不写框架代码 |
| **Aider / Cline** | 交互式结对编程工具 | 它们是人驱动改代码；Superpowers 是「让 Agent 按工程流程自主交付」，可叠加在任何 harness 上 |

一句话定位：它不造 Agent，它管 Agent 的**行为纪律**——「harness 管执行、技能管方法、评审管质量」是当前 30 万+ 星社区投票出来的架构共识。

---

## 如何使用

### 第一步：安装（以 Claude Code 为例）

```bash
# 官方市场（推荐）
/plugin install superpowers@claude-plugins-official

# 或 Superpowers 自有市场
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

装完会自动初始化 `~/.config/superpowers/`（git 管理你的个人技能库）并注入 SessionStart hook。用 Codex 的用户把仓库里 `.codex/INSTALL.md` 的 URL 丢给 Codex 即可；OpenCode 用 `superpowers@git+https://github.com/obra/superpowers.git` 插件规格。**多 harness 使用需各自安装一次。**

### 第二步：验证安装

```bash
/help
# 应看到：
# /brainstorm - 交互式设计细化
# /write-plan - 编写实现计划
# /execute-plan - 批量执行计划
```

### 第三步：跑一个真实任务

```text
# 直接说人话，技能自动触发：
「给这个应用加团队邀请功能」
# Agent 会先读项目文件与近期 commit，然后一个问题一个问题地追问
# → 产出设计文档 → 你批准 → 自动开 worktree → 拆 2-5 分钟小任务
# → 每任务新 subagent 执行 + TDD + 两段评审 → 收尾选项
```

小任务可跳过 subagent 走内联 `executing-plans`（省 token）；涉及资金/客户数据走 subagent 模式（更稳）。

### 第四步：进阶

```bash
mkdir -p ~/.config/superpowers/skills/my-skill   # 写个人技能，同名可覆盖核心技能
export SUPERPOWERS_DISABLE_TELEMETRY=1            # 关闭可选遥测
```

---

## 总结

Superpowers 是 2026 年「Agent harness 化」浪潮里最硬的证据：不造模型、不造 Agent，只把**方法论**（脑暴→计划→TDD→评审→收尾）做成 15 个可组合技能加一个启动 bootstrap，装进约 10 种现成编码工具，32.9 万星说明市场认这条路线。真实案例里它抓出的 bug（Excel UTF-8 CSV、空行中断、NaN 金额）都发生在「会漏钱」的路径上，独立评审 Agent 的价值立得住。官方还拿自我回归测试管 Agent 行为，这在同类技能库里独一份。MIT 免费、一行命令安装，上车成本极低。

**扣分点：**

- **小任务流程过重**：一行修改也要走脑暴 + 计划，官方自己也承认 overkill；
- **Subagent 模式费 token**：全新 subagent + 两段评审成本显著高于长会话内联；
- **前置条件**：git 仓库且至少 1 个 commit，否则流程起不来；
- **强模型依赖**：方法论上限受底层模型能力限制，弱模型照做也照错；
- **多 harness 要重复安装**：每个编码工具单独装一次，且更新节奏各自为政。

**推荐指数：⭐⭐⭐⭐☆（4/5）**

- **Claude Code / Codex 日常用户** → 内部工具、客户数据类任务直接上，4.5/5；
- **团队技术负责人** → 把工程纪律变成可执行资产，4.5/5；
- **研究 Agent 方法论的人** → 技能全是可读 Markdown，4/5；
- **只做小改动/一次性 demo 的人** → 3/5，流程开销大于收益，内联模式够用。

📌 想了解更多 AI 工具与智能体推荐？浏览本站 [全部 85 款在线 AI 工具 →](/tools/)
