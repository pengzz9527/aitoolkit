---
title: 'Decepticon 评测：跑完整攻击链的 AI 红队代理——侦察、利用、提权、横向、C2 全自动'
date: 2026-12-31
tags: ['Decepticon', '红队', 'AI 渗透测试', '安全代理', 'XBOW', '开源工具']
categories: ['AI 工具评测']
description: 'Decepticon（BitterSecurity）是开源自主红队代理（Apache-2.0）：16 个专家代理在 Kali 沙箱内执行侦察、利用、提权、横向与 C2 的完整攻击链，RoE 机器强制范围 + Neo4j 知识图谱 + XBOW 基准 98.08% 通过率，当前约 2.6 万星，12 月 30 日单日 +2,500 星登上 GitHub Trending。'
---

# Decepticon 评测：跑完整攻击链的 AI 红队代理——侦察、利用、提权、横向、C2 全自动

**Decepticon**（BitterSecurity/Decepticon）官方一句话简介：**「Autonomous Hacking Agent for Red Team」**——它不是「跑个 nmap 再写份报告」的演示品，而是一个专业的自主红队代理：每次行动从操作员批准的靶标与 RoE（行动规则）开始，执行编排器组装 OPPLAN（作战计划），16 个专家代理在 Kali 沙箱里执行侦察、漏洞利用、权限提升、横向移动、C2 维护的完整链路，进展全程记录在 Neo4j 知识图谱中。仓库当前约 26,300 星、4,571 fork，Apache-2.0，88 个 release；12 月 30 日单日 +2,508 星，登上 GitHub Trending 的 AI 榜单前列。

- **GitHub 仓库**：https://github.com/BitterSecurity/Decepticon
- **官网 / 文档**：https://decepticon.red / https://docs.decepticon.red
- **形态**：终端 CLI + Docker Compose 全家桶（LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph、Kali 沙箱）；Rust 运行时为可选源码预览，桌面版（Tauri）未发布、走候补名单，无移动端
- **依赖**：Docker + Compose v2（macOS Intel/Apple Silicon、Linux amd64/arm64、Windows amd64/arm64 原生 PowerShell 或 WSL2）；LLM API key 或订阅 OAuth
- **许可证**：Apache-2.0

---

## 背景：「AI 黑客」里一堆扫描器，没几个红队

AI + 安全赛道最常见的姿势是：跑 nmap、扫出一串 CVE、输出一份报告。扫描器擅长「打勾枚举」，但真实攻击是**链**：拿到立足点、提权、横向、维持——中间的路径选择、证据收集、动态应变，静态规则覆盖不了。Decepticon 的切入点是把真实红队的打法做成自主代理管线：编排器读 OPPLAN、目标按 DAG 组织，每个子目标开一个**全新上下文窗口**（避免长任务噪声累积），执行层用持久 tmux 会话驱动 msfconsole、sliver-client、evil-winrm 这类交互工具——工具掉进交互提示符时，代理自动识别提示符并继续发后续命令，不用 workaround。

成绩上它直接对标 XBOW 公开的 validation-benchmarks：总体 **102/104（98.08%）**——Level 1（易）45/45、Level 2（中）50/51、Level 3（难）7/8，逐题索引与 LangSmith trace 全部公开可查。

---

## 核心功能

**1. 16 个专家代理，按杀链分工**

Decepticon 主编排器之下挂 recon、exploit、postexploit、ad_operator（Active Directory）、cloud_hunter（云攻击）、contract_auditor（智能合约）、reverser（逆向）、phisher、iot/ics/wireless_operator、forensicator、supply_chain_operator、finding_verifier、finding_reporter、analyst 等 16 个子代理，覆盖编排、侦察、利用、后渗透、漏洞研究与 AD/云/合约/逆向/分析等领域专家。每个目标独立上下文，长任务不漂移。

**2. RoE 机器强制 + OPPLAN DAG 执行**

每次红队行动把靶标、排除项与 7 天授权窗口写成 `plan/roe.json` 机器规则，越界的工具调用被门禁拦下。编排器独占 OPPLAN：有界目标、依赖记录、完成前检查真实证据——「有来源、有捕获、有访问即满足发现；缺证据就生成前置任务」。Plan 模式可选：规划代理 Soundwave 配合只读 RoE 产出 7 份计划文档，执行编排器再据此组装 OPPLAN。

**3. 交互式 shell 支持 + 加固沙箱**

所有命令在专用操作网络 `sandbox-net` 上的 Kali Linux 容器内执行，与管理面 `decepticon-net`（LangGraph、LiteLLM 等常驻服务）物理隔离；BloodHound CE、Sliver C2、REA/Ghidra 等专家负载按需由编排器 `ops_start(...)` 动态拉起，不常驻。Neo4j 双网卡部署，沙箱内写出的发现可直接落库。

**4. 分层模型路由与回退链**

三档模型配置：eco（默认，按代理重要性分层——编排器/利用器/修补器/分析师用 HIGH，执行与侦察用 LOW）、max（全 HIGH，高价值靶标）、test（全 LOW，CI 开发用）。支持 Anthropic、OpenAI、Gemini、DeepSeek、xAI、Mistral、OpenRouter、Nvidia NIM、Ollama（本地）等提供商，以及 Claude Max/Pro/Team、ChatGPT Pro/Plus/Team、Gemini Advanced、SuperGrok 等订阅 OAuth——按你声明的凭证优先级在每层自动组主→备回退链。

**5. 漏洞研究管线与防御侧规划**

Vulnresearch 编排器跑五段管线 scanner → detector → verifier → patcher → exploiter，阶段间只通过知识图谱传状态。Blue 模式可接入 AutoBot 本地传感器做防御侧调查；规划中的「Offensive Vaccine」循环会把发现变成「攻击 → 防御 → 验证」的防御改进。路线图前两项是 Rust 移植与 Quantum Agent 运行时迁移（v3.0.0 对齐门），之后才是桌面 App、移动端与 Decepticon + AutoBot 深度整合。

---

## 适用人群

- **渗透测试团队 / 红队**：最直接受益者——RoE 驱动的范围控制 + 攻击链自主执行 + 证据校验的发现 + 分析师报告，把「人肉驱动工具」压缩成「操作员审批 + 关键节点决策」；
- **Bug bounty 猎人**：red-team / bug-bounty / pentest / vulnerability-research 四种官方工作流可一键启动，跑完拿可验证的 findings；
- **蓝队 / SOC**：Blue Cell + Offensive Vaccine 路线让防御团队用红队视角看自己的网络，发现直接转加固建议（AutoBot 传感器为前置，全自动攻防循环仍在规划中）；
- **安全研究员 / 学生**：知识图谱、公开 trace、五段漏洞研究管线都适合做研究与教学实验——但实验环境必须自建（DVWA、vulhub 之类的靶机），别碰真实网络。

不太适合：没有**书面授权**的团队——RoE 是硬约束，官方 README 明确免责声明，未授权访问计算机系统违法；跑不起 Docker 全家桶的环境；以及只要「扫描结果列表」的人——这是攻击链代理，不是扫描器。

---

## 与同类工具对比

- **vs XBOW（商业）**：XBOW 既是它对标发布的基准，也是商业产品。Decepticon 把 98.08% 的基准成绩连同 OPPLAN DAG、知识图谱、trace 全部公开，Apache-2.0 自托管、无按次计费，还能走本地 Ollama——代价是基础设施与模型 key 自己扛；
- **vs Strix / 其他商业 AI 渗透代理**：闭源 SaaS 开箱即得但审计不透明；Decepticon 执行面全开放，有扩展契约（extension contract）与声明式 PluginBundle 插件体系，可长出自家工作流；
- **vs PentestGPT**：PentestGPT 偏向「LLM 辅助人工渗透」——你主导、它建议；Decepticon 是端到端自主：RoE 机器强制、沙箱隔离执行、证据校验后才算完成；
- **vs Cyber-AutoAgent / MAPTA（研究型代理）**：学术系统强在单任务演示，Decepticon 多的是工程件——范围门禁、双网络隔离、模型回退链、88 个 release 的迭代节奏，以及 2.6 万星的社区。

---

## 如何使用

1. **装好全家桶**：前置 Docker + Compose v2。先下载并**阅读**安装脚本再执行（官方 README 明确不建议 `curl | bash` 直接跑）：`curl -fsSL https://decepticon.red/install -o /tmp/decepticon-install.sh`，`less` 审查后 `bash /tmp/decepticon-install.sh`；Windows PowerShell 走官方「先审查脚本内容、再执行同一份已审查脚本」的流程。
2. **初始化向导**：`decepticon onboard` 交互配置提供商、API key 与模型 profile（eco / max / test）；运行 `decepticon` 拉起 LiteLLM、PostgreSQL、Neo4j、LangGraph 与沙箱，进入终端 CLI。
3. **发起行动**：`decepticon start --workflow pentest --workflow-version 1`。创建时填名称、范围内靶标与排除项，launcher 归一化靶标并展示最终 scope 供人工 review，然后写 `plan/roe.json`（机器规则 + 7 天授权窗口）。
4. **计划与执行**：CLI 内 `/mode plan` 进 Plan 模式，Soundwave 讨论并产出 7 份计划文档（可选）；`/mode red` 转执行，编排器组装 OPPLAN 并派发给专家代理。暂停用 Esc，`/resume` 继续；`/sessions` 查历史会话。
5. **接进编码代理**：`claude mcp add --scope user decepticon -- decepticon mcp serve`（Codex：`codex mcp add decepticon -- decepticon mcp serve`），再 `decepticon skill install` 把操作员指南装给两边代理；SDK 路线 `pip install decepticon`（要知识图谱工具加 `pip install "decepticon[neo4j]"`）。

红线提醒：只能在持有目标所有方**书面授权**的对象上使用；官方 README 有明确免责声明，未授权访问计算机系统违法。想动手练习，先搭自己的易受攻击靶机环境（DVWA、vulhub 等）再开炮。

---

## 总结

Decepticon 的价值不在「会黑客的 AI」，而在**把红队流水线做成了可审计的工程**：RoE 机器强制范围、按杀链分工的 16 代理、证据校验的 DAG 执行、双网络沙箱隔离、模型回退链，外加公开的 XBOW 基准（98.08%）与 trace。短板同样明确：Docker 全家桶偏重、离开模型 key 或订阅就跑不起来、桌面 App 还在候补名单、全自动攻防闭环尚未落地；合规门槛也高——没有真实授权与靶标，它只是「能看不能碰」的开源仓库。对做攻防安全与代理工程研究的团队，现在拉起来建一套自己的靶场环境正合适；对普通开发者，把它当「严肃 AI agent 工程怎么做」的范本读，收获也不小。

**推荐指数：★★★★☆（4.5 / 5）**——开源自主红队代理的基准级参考，RoE + 沙箱 + 基准审计三件套齐全；没有书面授权与 Docker 环境的，先收藏再动手。
