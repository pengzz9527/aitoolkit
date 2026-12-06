---
title: 'last30days 评测：7.8 万星的「AI Agent 搜索引擎」搜人而非搜编辑——Reddit/X/YouTube/Polymarket 一网打尽'
date: 2026-12-01
tags: ['last30days', 'AI Agent', '调研工具', 'Claude Code', '信息搜索', '开源工具', '内容创作', 'Polymarket']
categories: ['AI 工具评测']
description: 'last30days（mvanhorn，约 7.8 万星，MIT）是一个装进 AI Agent 的「搜人引擎」：并行检索 Reddit、X、YouTube、HN、TikTok、Polymarket 等 12 个平台的近 30 天内容，按真实点赞/投票/真金白银赔率打分，由 Agent 裁判综合成一份简报。装进 Claude Code 一条命令，零配置起步，X 与 YouTube 靠自带钥匙解锁。'
---

# last30days 评测：7.8 万星的「AI Agent 搜索引擎」搜人而非搜编辑

**last30days-skill** 的官方定位一句话：**「一个由 AI Agent 驱动的搜索引擎——搜的是人，不是编辑。」**（an AI agent-led search engine that searches people, not editors）作者 mvanhorn 把它做成一个标准 Agent Skill（SKILL.md 格式），装进 Claude Code 后，你用 `/last30days <主题>` 一条命令，它并行扫 Reddit、X、YouTube、Hacker News、TikTok、Polymarket、arXiv、Techmeme、GitHub、网页等 12 个平台近 30 天的全部内容，**按真实互动打分**——Reddit 赞、X 点赞、YouTube 播放、TikTok 互动、Polymarket 真金白银的赔率——最后由 AI 裁判综合成一份带跨源数字、动量标签和「可直接运行的追问命令」的简报。项目 2026 年 12 月 1 日登 GitHub Trending 榜首（当日 +763 星），累计约 7.8 万星，MIT 协议，无追踪、无分析，研究数据留在本机。

- **GitHub 星标**：≈78,384；当日 +763（2026-12-01，Trending #1）
- **GitHub 仓库**：https://github.com/mvanhorn/last30days-skill
- **形态**：Python 95%（3.12+）+ yt-dlp + 内置 Node.js X 客户端（Bird），SKILL.md 技能包 + 安装向导
- **支持 harness**：Claude Code（官方推荐，插件市场自动更新）、claude.ai 网页版、OpenClaw、手动安装
- **协议**：MIT，零配置起步（Reddit/HN/Polymarket/GitHub 开箱即用），X/YouTube/TikTok/arXiv/Techmeme 靠 30 秒设置向导解锁

---

## 核心功能

### 1. 跨平台「搜人」：一个 Agent 桥接 12 座围墙花园

官方把这句话说得很透：Google 聚合的是编辑，last30days 搜的是人。每个平台都是围墙花园——自己的 API、自己的 token、自己的鉴权——Google 碰不到 Reddit 评论区，ChatGPT 有 Reddit 协议但搜不了 X 和 TikTok，Gemini 有 YouTube 但没有 Reddit，Claude 原生一个都不通。而这个技能的解锁逻辑是：**你自带钥匙**（自己的 X key、浏览器会话、各平台 token），AI Agent 就能同时搜所有平台、横向打分、告诉你什么真正重要。它「不在任何单一 AI 里存在」，靠 Agent 把 12 个互不连通的 API 桥成了一次检索。

### 2. 真实互动打分：赞、点、钱，不是编辑权重

每个来源按「真实人群每天用注意力和钱包投票」的信号排序：Reddit upvotes、X likes、YouTube 观看与字幕（transcripts）、TikTok 互动量、Polymarket 赔率（真金白银 + 内部信息）。结果不是链接列表，而是 AI 裁判写成的**一份简报**：跨源数字（如「23 个 Reddit 帖、17 个 YouTube 视频、8.6 万 upvotes」）、动量标签（exploding / rising / steady），以及每条结论的来源可溯源。

### 3. 发现模式：主题还没爆的时候捞出来

`/last30days what's exploding in AI agents?` 这类开放式提问会切换为**发现模式**：引擎扫 Reddit 分类列表、HN front/best、Digg、（认证后）X，Agent 对提名做名称去重、垃圾过滤、内容价值判断，输出 5–10 个按速度（velocity）排名的主题，每个都附「可直接运行的 `/last30days "<topic>"` 追问命令」。官方案例：用它先于峰值发现新专辑、演唱会、地缘政治节点。

### 4. 领域化深挖：公司、工具、市场、行程

- **公司/行业**：主题命中公司时自动带出专利递交与招聘页；加 `--hiring-signals` 只看招聘信号（官方案例：Alphabet 30 天 -17.6% vs 标普 -3.6%，最惨单日 10-29 -12.6%，同期 Polymarket 给 Apple 年末市值第一 91% 概率）
- **工具对比**：GitHub 星标从 API 实时拉取（不是过期博客数字），输出架构/记忆/安全/适用场景对比表
- **市场/宏观**：油价、停火赔率（「12 月 31 日前停火 74%」）等 Polymarket 数据直接进简报
- **快速学一个领域**：综合社区「实际管用的做法」，直接替你写好一条生产级 prompt

---

## 适用人群

- **内容创作者 / 博主 / 播客**：写东西前的选题调研。官方用户原话：「我以前每篇文章都要手动开标签页翻 Reddit 和 X，每次 90 分钟，这个技能直接把那步删了。」
- **开发者 / 技术选型**：选工具、定架构前，看近 30 天社区真实吐槽与实测，而不是看厂商博客
- **投资者 / 交易者**：Polymarket 真钱赔率 + 股价 30 天走势 + 招聘信号，是少数把「市场情绪」量化进简报的工具
- **AI Agent 重度用户**：Claude Code / OpenClaw 用户顺手装一个「调研外挂」，零配置就能跑
- **竞争情报 / 市场研究**：一个主题跨 12 源的全景扫描，比单平台爬虫快一个量级

一句话：**所有「做决策前需要知道最近 30 天真实的人在讨论什么」的人**。

---

## 与同类工具对比

| 维度 | **last30days** | Google / 传统搜索 | Firecrawl（见本站 11-25 评测） | Perplexity / ChatGPT 搜索 |
|---|---|---|---|---|
| 检索对象 | 12 平台的近 30 天 UGC + 预测市场 | 全 web 编辑内容 | 目标 URL 的页面/站点 | 单模型 + 单一搜索合作源 |
| 打分依据 | 点赞/播放/upvotes + Polymarket 真钱 | 编辑权重（PageRank 系） | 无（纯抓取） | 模型相关性 |
| 输出 | Agent 综合简报 + 可运行追问 | 链接列表 | 干净 Markdown / JSON | 答案 + 引用 |
| 围墙花园 | BYOK 桥接（自带 key/会话） | 碰不到评论区 | 能抓但逐站适配 | 各只连一家 |
| 时效窗口 | 固定近 30 天 | 不限 | 不限 | 不限 |
| 成本 | 免费（MIT），LLM 费用自理 | 免费 | 免费自托管 / 云 API | 免费 / 订阅 |

定位差异：Firecrawl 解决「Agent 怎么拿到网页」，Perplexity 解决「怎么回答」，last30days 解决的是**「最近 30 天，真实的人到底在卷什么」**——把互动信号和市场赔率变成可比较的分数。它与爬虫类工具不冲突：简报里的每个数字都可回溯到具体帖子/视频，需要原文时再交给 Firecrawl。

---

## 如何使用

### 第一步：安装（Claude Code，推荐）

```
/plugin marketplace add mvanhorn/last30days-skill
/plugin install last30days
```

加 `-g` 全局安装（跨项目可用）；不加则项目级。运行时需要 Python 3.12+（yt-dlp 处理 YouTube）与 Node.js（内置 X 客户端），Claude Code 插件走市场自动更新。claude.ai 网页版、OpenClaw、手动 clone 三种替代安装方式见 README（官方提供 14 种语言版 README，含简体中文）。

### 第二步：零配置先跑通

Reddit、HN、Polymarket、GitHub 开箱即用。直接执行：

```
/last30days OpenClaw
```

30 秒内拿到跨源简报。跑一次后设置向导会提示解锁 X、YouTube、TikTok、arXiv、Techmeme（填入自己的 key / 浏览器会话）。

### 第三步：发现 + 深挖两段式工作流

1. **发现**：`/last30days what's exploding in <领域>?` → 5–10 个 velocity 排名主题，每个带动量标签和现成的追问命令
2. **深挖**：对最热的主题运行 `/last30days <topic>` → 完整简报（来源计数、关键数据、结论）
3. **定制**：公司主题加 `--hiring-signals` 只看招聘信号；市场主题关注 Polymarket 赔率段落

### 注意事项

- X / YouTube / TikTok 属自带钥匙模式：无 key 时这三源缺席，简报自动降级但不报错
- 抓取类数据源受 API 限流与平台条款约束（X 的 Bird 客户端、TikTok 的 ScrapeCreators API），重度使用注意配额；合规敏感场景请先核对各平台 ToS
- 互动分数 ≠ 事实：赞多的是「吵得响的」，不是「对的」，简报应作为**信号过滤器**而非结论来源

---

## 总结与推荐指数

**last30days 的价值不在「又一个搜索」，而在三处设计**：一是把 12 座围墙花园用 BYOK + Agent 桥成了一次检索（任何单一 AI 都做不到）；二是打分锚在真实互动与真钱赔率上，把「热度」变成可比较的数字；三是输出是 Agent 综合简报 + 可运行的下一跳命令，形成「发现→深挖→再追问」的闭环调研工作流。对内容创作和技术选型场景，它是目前「社区信号雷达」里完成度最高的开源方案。

短板：信号源偏西方（Reddit/HN/X/YouTube/Polymarket），中文主题几乎无信号——研究国内话题时它基本失声；X/TikTok 依赖自带钥匙与第三方客户端，条款灰区与限流是长期风险；互动打分天然偏向「吵得响」，需要读者自己保留证伪能力。

**推荐指数：4.5 / 5**（⭐⭐⭐⭐½）

- 内容创作者 / 调研员 / 投资者：**闭眼装**，90 分钟的手翻工作流直接消失
- AI Agent 用户：**值得装**，零配置起步、MIT 无追踪，试错成本极低
- 中文主题研究者：了解即可，信号源不匹配，可等社区扩展中文平台后再评估

> ⚠️ 合规提醒：X / YouTube / TikTok 的自动抓取依赖第三方客户端与自带鉴权，平台 ToS 与限流策略随时可能变化；商业场景使用前请核对各平台条款与数据使用许可。

📌 想了解更多 AI 工具与智能体推荐？浏览本站 [全部 85 款在线 AI 工具 →](/tools/)
