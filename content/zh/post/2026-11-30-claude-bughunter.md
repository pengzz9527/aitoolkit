---
title: 'Claude-BugHunter 评测：2.8 万星的「85 技能」技能包，把 Claude Code 变成资深安全研究员'
date: 2026-11-30
tags: ['Claude-BugHunter', 'Claude Code', '安全', '漏洞挖掘', '红队', 'Bug Bounty', 'AI Agent', '开源工具']
categories: ['AI 工具评测']
description: 'Claude-BugHunter（elementalsouls，约 2.8 万星）是一个自包含的 Claude Code 技能包：85 个技能 + 16 条斜杠命令，内置 681 份已披露 HackerOne 报告提炼的攻击模式与 24 大类漏洞检测模板。装一次，Claude Code 从聊天机器人变成会走「侦察→测绘→狩猎→验证→报告」六阶段流程、且始终守住授权范围的安全研究员。'
---

# Claude-BugHunter 评测：2.8 万星的「85 技能」技能包，把 Claude Code 变成资深安全研究员

**Claude-BugHunter** 的官方定位一句话：**「一个自包含的 Claude 技能包，专攻漏洞挖掘（bug hunting）与外部红队作业。」** 它由安全研究员 ElementalSoul 开发，2026 年 11 月 27 日前后登上 GitHub Trending 榜首，单周星标增长超过 1 万。它不造新 Agent，而是往 Claude Code 的技能系统里装上一整套**经过真实授权渗透与赏金项目验证的作战手册**：85 个技能、16 条斜杠命令、681 份已披露 HackerOne 报告提炼的攻击模式，覆盖 24 类核心漏洞。装上之后，问 Claude「这是 XSS 吗」，它加载的不是泛泛而谈，而是 `hunt-xss` 技能里**具体检测模式、已验证 payload、绕过表和验证门槛**。

- **GitHub 星标**：≈28,600；单周增长 +10,805（2026-11-30）
- **GitHub 仓库**：https://github.com/elementalsouls/Claude-BugHunter
- **形态**：纯 Markdown 技能包（Agent Skills / SKILL.md 格式）+ 安装脚本 + `cbh` Python CLI
- **技能体量**：85 个技能 + 16 条斜杠命令 + 681 个披露报告模式（其中 433 个可单独溯源审计）
- **支持 harness**：Claude Code（默认）、OpenCode、OpenAI Codex CLI、Hermes Agent、Google AntiGravity
- **配套集成**：Burp Suite MCP、HackerOne MCP（可选）
- **训练验证平台**：DVWA、OWASP Juice Shop、Hacker101、testphp.vulnweb.com 等公开靶场

---

## 核心功能

### 1. 四层技能架构：从「会思考」到「能交付」

整个技能包分四层堆叠，对应一次完整渗透作业的生命周期：

| 层 | 内容 | 说明 |
|---|---|---|
| **Think**（方法论） | `bb-methodology` + `redteam-mindset` | 5 阶段非线性工作流、批判性思维框架、红队操作员纪律（与 WAPT 防御心态的区别） |
| **Hunt**（猎手） | 58 个 `hunt-*` 技能 | 从 681 份已披露 HackerOne 报告提炼：每类漏洞的检测模式、payload、绕过表、链式利用模板 |
| **Perimeter**（企业边界） | 10 个企业平台攻击矩阵 | M365/Entra、Okta、vCenter、SharePoint、SSL-VPN（Cisco/Fortinet/Citrix）、云 IAM：2024–2026 真实 CVE 链 + 凭证获取后提权 |
| **Ship**（交付） | 分诊验证 + 报告 + 证据卫生 | 7 问验证门槛、VRT 感知的定级、Out-of-Scope 申诉模板、PII 自动打码 |

### 2. 技能自动触发，无需记命令

85 个技能按主题自动加载——你只需用自然语言描述在测什么，匹配的描述触发词命中后技能即载入上下文，大技能采用**渐进式披露**（SKILL.md 保持精简，详细参考资料放在子目录、用到才加载），避免撑爆上下文。当然也提供 16 条斜杠命令（`/hunt`、`/recon`、`/triage`、`/report` 等）强制指定加载。

### 3. 范围即代码：始终守住授权边界

这是它区别于「prompt 注入一袋 payload」类工具的关键：**scope 在代码层强制执行**。`triage-validation` 的 7 问门槛会在你指向未验证的第三方资产时自动拦截，显式追问「该资产是否在范围内」「是否在该项目的可接受影响清单里」。`bugcrowd-reporting` 还内置研究员侧卫生规范（别名、账号状态复原、friendly-tester 姿态），向目标平台的反欺诈团队表明这是合法授权测试。

### 4. 六阶段工作流引擎：`/hunt` + `cbh` CLI

内置一个确定性 engagement 引擎：`recon → map & rank → hunt → validate → report`。`/hunt <target>` 一键搭好 engagement 文件夹（结构、状态、编排全自动化），`cbh` CLI 支持纯 curl 模式或 Burp 代理模式（`cbh --burp` 让所有流量在 Burp 留痕，一键进 Repeater）。

### 5. 跨 harness 一键安装

技能是标准 `SKILL.md` 格式，安装脚本一条命令分发到 5 种 harness：`--agents`（Codex/OpenCode）、`--hermes`、`--antigravity`，或 `--all` 自动探测本机已装 harness。卸载按 manifest 精准回收，不影响其他技能包。

---

## 适用人群

- **Bug bounty 研究员**：想系统性刷 HackerOne / Bugcrowd / Intigriti，需要方法论 + 报告模板 + 定级话术的人
- **授权渗透测试工程师**：客户项目里要规范交付物（红队报告模板支持 MD/DOCX 内嵌截图）
- **安全学习者**：配合 DVWA / Juice Shop 等靶场，把「教科书漏洞」变成「披露报告级实战」
- **企业红队 / 攻防演练团队**：外部初始访问（identity + 基础设施攻击矩阵）是最稀缺的部分
- **编码 Agent 重度用户**：顺带收获一个「如何让技能包既专业又守纪律」的优秀架构范本

一句话：**有合法授权范围、想在安全方向用 AI 提效的人**。没有授权范围就动手的人，这个工具的门槛反而是在拦你。

---

## 与同类工具对比

| 维度 | **Claude-BugHunter** | shuvonsec/claude-bug-bounty（上游） | 通用安全 LLM 助手（裸 Claude） | 传统扫描器（Nuclei/OWASP ZAP） |
|---|---|---|---|---|
| 形态 | 85 技能 + 16 命令 + 引擎 | 8 技能 + 15 命令（本包为其冻结快照+扩展） | 单轮问答 | 静态规则库 |
| 知识来源 | 681 份已披露报告（433 可溯源） | 原创方法论 | 模型预训练语料 | 厂商签名 |
| 报告/交付 | H1/Bugcrowd/Intigriti 模板 + VRT 定级 + OOS 申诉 | 基础模板 | 需自己套模板 | 原始告警 |
| 授权边界 | 代码层 scope 强制 + 7 问门槛 | 有提示 | 无 | 无 |
| 跨 harness | 5 种（含 Hermes/Codex/AntiGravity） | Claude Code | 任意 | 独立工具 |
| 成本 | 免费（MIT 系），LLM 费用自理 | 免费 | 免费 | 多为免费/开源自托管 |

定位差异：扫描器负责**广度**（规则全、跑得快），Claude-BugHunter 负责**深度与判断**（链式利用、绕过、定级话术、报告写作）。两者是互补——技能包里甚至内置了 `bb-local-toolkit` 教你在本地工具链和 LLM 之间分工。

---

## 如何使用

### 路径 A：Claude Code 插件安装（推荐）

在 Claude Code 里两行命令：

```
/plugin marketplace add elementalsouls/Claude-BugHunter
/plugin install claude-bughunter@elementalsouls
```

85 个技能以 `claude-bughunter:` 命名空间加载，后续升级只需 bump 插件版本，不往 `~/.claude/` 复制文件。

### 路径 B：安装脚本（多 harness）

```bash
git clone https://github.com/elementalsouls/Claude-BugHunter.git
cd Claude-BugHunter
# Claude Code（默认）
./scripts/install.sh
# 或一次装到所有已装 harness
./scripts/install.sh --all
```

### 一次完整作业（赏金项目）

1. **搭场**：`/hunt <目标域>`，自动生成 engagement 文件夹
2. **定范围**：读项目规则，`bug-bounty` 主技能编排 in/out of scope
3. **侦察**：`offensive-osint` + `web2-recon` 做资产测绘、子域枚举、端点梳理
4. **狩猎**：按需命中 58 个 `hunt-*` 技能，如 `hunt-ssrf`、`hunt-ato`（9 条账户接管路径）
5. **验证**：发现疑似漏洞后 `/triage`，7 问门槛 30 秒内杀掉弱结论——「提交 1 个验证扎实的 P3，胜过 3 个半生不熟的 P4」
6. **取证**：`evidence-hygiene` 先打码再截图（cookie 安全 + PII 安全是默认动作）
7. **报告**：`/report` 生成平台对应模板，CVSS 3.1/4.0 定级 + VRT 检索 + OOS 申诉段落

### 学习路径（无授权目标）

官方 README 明确给出合法练习场：DVWA、OWASP Juice Shop、Hacker101、testphp.vulnweb.com。先在这几套靶场把六阶段流程走通，再进真实赏金项目。

---

## 总结与推荐指数

**Claude-BugHunter 的真正价值不在「让 AI 会打 payload」，而在三处克制**：知识全部可溯源（433 个模式一报告一引文）、范围写进代码（门槛先于工具）、交付有纪律（先验证后写报告，默认先打码）。它把「资深安全研究员的判断力」拆成了 85 个可自动触发的技能，是目前「AI × 授权安全」赛道里完成度最高的技能包之一。

短板：技能全量在上下文压力大（靠渐进披露缓解，但仍需强模型）；企业平台攻击层偏欧美栈（M365/Okta/vCenter），国内环境需自行补充；纯 Markdown 无执行引擎，实际利用仍靠本地工具 + LLM 协同。

**推荐指数：4.5 / 5**（⭐⭐⭐⭐½）

- 安全方向重度用户：**闭眼装**，六阶段流程本身就是份好教材
- 编码 Agent 用户：**值得一看**，它的「知识可溯源 + 范围强制 + 渐进披露」架构值得抄
- 非安全方向：了解即可，不必安装

> ⚠️ 合规提醒：本工具所有能力的合法性前提是你拥有**明确书面授权**。对无授权的第三方资产发起测试在任何法域都是违法行为；工具的 scope 门槛是护栏，不是通行证。

📌 想了解更多 AI 工具与智能体推荐？浏览本站 [全部 85 款在线 AI 工具 →](/tools/)
