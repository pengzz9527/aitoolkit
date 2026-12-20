---
title: 'Weave Router 评测：50ms 内为每个请求自动选模型——只改一个端点，LLM 成本省 40-70%'
date: 2026-12-13
tags: ['Weave Router', 'Model Router', 'LLM 成本优化', 'Claude Code', 'Codex', 'OpenAI', 'Gemini', '开源工具', 'Proxy']
categories: ['AI 工具评测']
description: 'Weave Router（weave-os，Apache 2.0，约 5.8k 星）是一个 LLM 模型路由代理：用 HMM 分类器在 50ms 内为每个 API 请求自动选择最合适的模型，兼容 Anthropic/OpenAI/Gemini 三大 API，支持流式、工具调用与视觉。托管版一条 npx 命令接入 Claude Code/Codex，也可自建；官方口径节省 40-70% 成本。'
---

# Weave Router 评测：50ms 内为每个请求自动选模型——只改一个端点，LLM 成本省 40-70%

**Weave Router**（weave-os/router）的官方定位一句话：**「Model router for agentic systems. Routes every prompt to the right model in <50ms. Cut costs 40-70% with just an endpoint change.」**——给 Agent 系统加一层「模型调度台」，每个 prompt 进来，50ms 内决定交给哪家模型厂执行，然后只改一个 Base URL 就能接入 Claude Code、Codex 等工具。仓库约 **5.8k 星、292 fork**，2026 年 4 月底创建，本周登上 GitHub Trending 总榜。

- **GitHub 仓库**：https://github.com/weave-os/router（约 5.8k 星、292 fork）
- **官网**：https://weaveos.com/products/router（含托管服务与快速上手）
- **许可**：Apache 2.0（`router-v0.2.24` 起为 Apache-2.0 release line，更早版本保留原许可）
- **形态**：Go 编写的路由代理 + HMM 策略 sidecar（Python）+ Postgres + 仪表盘，Docker 一键起；托管版开箱即用
- **协议**：同时接受 Anthropic Messages（`/v1/messages`）、OpenAI Chat Completions（`/v1/chat/completions`）、OpenAI Responses（`/v1/responses`）与 Gemini（`/v1beta/models/:action`），支持流式、工具调用、视觉
- **特色**：零改代码接入、`/force-model` 手动锁模、子 Agent 可路由到本地模型、OpenTelemetry 全链路追踪

---

## 背景：Agent 时代的成本黑洞是「模型选贵了」

写代码、跑 Agent 任务时，大多数请求根本不需要最贵的旗舰模型：一句简单补全、格式化、跑个 shell 命令解析，交给便宜模型结果一样；只有架构设计、复杂推理才值得上顶级模型。但 Claude Code、Codex 这类工具的模型选择往往是「全局固定」的——要么全程用贵模型（成本无谓膨胀），要么手动产生切换（体验割裂）。

Weave Router 的思路是在客户端和模型厂之间插一层**带策略的路由代理**：每个请求先过一遍分类器（默认是 HMM——Hidden Markov Model 隐马尔可夫模型，配合 embedding 做任务形态判断），在 50ms 内决定该交给哪家提供商的哪个模型。便宜任务走便宜模型，难任务才升级，官方给出的成本节省口径是 **40-70%**，而且对用户的唯一改动就是 Base URL + 一个 `rk_...` 路由 key，其余透明。

和「手动挑模型」相比，它的另一个价值是**可解释与可审计**：`POST /v1/route` 可以只查路由决策而不真正调模型；路由判定支持 OpenTelemetry 导出，团队能复盘「哪类任务被路由到了哪家模型、花了多少钱」。

---

## 核心功能

**1. 自动模型路由（HMM 分类器策略）**
默认策略 `hmm_embedding`：HMM 状态机 + embedding 特征判断当前这一轮（turn）属于哪类任务，从已启用的模型集合里选最合适的。路由延迟官方口径 <50ms。也可以关掉 HMM、按策略或全固定模型运行。

**2. 一条命令接入主流 Coding Agent**
`npx @weave-os/router --claude`（或 `--codex`、`--copilot`、`--opencode`、`--pi`）直接改写对应工具的配置指向路由端点；退出也简单：`npx @weave-os/router off --codex` 或 `--uninstall --codex`。Cursor 走 BYOK：设置里开 OpenAI API Key，填 `rk_...` key 并覆盖 Base URL，加一个名为 `Weave Auto` 的自定义模型即可。

**3. 托管版 + 自托管双模式**
托管版在 router.weaveos.com，装完配好 key 就完事；自托管用 Docker Compose 起 router + Postgres + 仪表盘（`http://localhost:8080/ui/`），provider key 只留在本地 `.env.local`。Apache 2.0 意味着商业使用无障碍，数据与路由策略完全自控。

**4. 手动与细粒度控制**
`/force-model`（别名 `/model`、`/fm`）把当前会话钉死在某个模型上；`npx @weave-os/router models --claude` 可逐个开关路由池里的模型；`ROUTER_SUBAGENT_MODEL` + `ROUTER_SUBAGENT_PROVIDER` 可以让 Claude Code 的 Task 子 Agent 专门走本地模型（比如 Ollama），主循环继续走付费模型——省得最狠的一刀。

**5. 观测与计费透明**
全链路 OpenTelemetry（可接 Honeycomb、Datadog、Grafana），官方文档含「会话成本指南」和路由决策导出（analytics export），每个 `rk_...` key 的使用量在仪表盘可查。

---

## 适用人群

- **重度 Coding Agent 用户**：Claude Code / Codex / Cursor 天天跑，月账单可观，想保留旗舰模型能力但砍掉 40%+ 无谓开销的开发者
- **自建 Agent 应用的小团队**：不想给每种任务手写模型选择逻辑，一个端点搞定「该便宜的便宜、该强的强」
- **数据敏感型企业**：需要自托管 + BYOK（bring your own key），推理流量只走自己的 provider key，路由层本地可控
- **不太适合**：每月模型开销只有几美元的人（收益不抵折腾）；对输出风格有强一致性要求、不希望模型中途切换的团队（虽然可以 `/force-model`，但那等于放弃了自动路由）

---

## 与同类工具对比

| 维度 | Weave Router | OpenRouter | LiteLLM Proxy | RouteLLM（Berkeley） |
|---|---|---|---|---|
| 定位 | 自动策略路由 + 成本优化 | 统一 API 聚合多家模型 | 代理网关：负载均衡/限流/密钥管理 | 学术型双档路由（便宜 vs 昂贵） |
| 模型选择 | HMM 分类器按轮自动选 | 用户每次手动指定 | 规则/权重/fallback，不主动「挑」 | 二分类路由（两档） |
| 成本节省口径 | 官方 40-70% | 靠手动选便宜模型 | 靠 fallback 与限流 | 论文口径（任务级省钱） |
| 接入方式 | 改 Base URL + 路由 key | 改 Base URL + API key | 代理 + 客户端配置 | 需自行集成 |
| Coding Agent 适配 | Claude Code/Codex/Copilot/Cursor 一键装 | 手工配 provider | 手工配 | 手工集成 |
| 自托管 | Docker Compose，Apache 2.0 | 仅托管 | 开源可自托管 | 开源 |
| 可观测 | OTel + 会话成本报表 | 内置用量统计 | 支持 | 无 |

结论：Weave Router 的独特性在于**「自动 + 透明 + 可自托管」**的组合——OpenRouter 是「菜单」，LiteLLM 是「网关」，RouteLLM 是「论文」，Weave Router 是「调度台」。代价是策略核心（托管版 HMM 的在线学习）不在自托管包里，自托管 HMM 是「frozen version」，托管体验仍是官方推荐的最优解。

---

## 如何使用

**方式一：托管版（推荐，5 分钟）**

```bash
# 需要 Node 18+
npx @weave-os/router --claude    # 或 --codex / --copilot / --opencode / --pi
```

按提示配置即可从 Weave 仪表盘（app.weaveos.com → Settings → API keys）获取路由 key。安装器会改写对应工具的配置；想切回原 provider：`npx @weave-os/router off --claude`。

**方式二：自托管（Docker + Go）**

```bash
git clone https://github.com/weave-os/router.git
cd router
echo 'OPENROUTER_API_KEY=sk-or-v1-...' >> .env.local          # 换成你用的 provider key
echo 'ROUTER_ADMIN_PASSWORD=换成强密码' >> .env.local
make full-setup
```

起完在 `http://localhost:8080`（API）和 `http://localhost:8080/ui/`（仪表盘），终端会打印 `rk_...` 路由 key。把 `--local` 加到安装命令里即可让本地工具指向自建 router：

```bash
npx @weave-os/router --codex --local
```

**验证路由**（不真正调模型，只看决策）：

```bash
curl http://localhost:8080/v1/route -X POST \
  -H 'Authorization: Bearer rk_...' -H 'Content-Type: application/json' \
  -d '{"prompt":"给这段代码加类型注解"}'
```

**子 Agent 走本地模型**（`.env.local`）：

```
ROUTER_SUBAGENT_MODEL=qwen3:14b
ROUTER_SUBAGENT_PROVIDER=openai
OPENROUTER_BASE_URL=http://localhost:11434/v1   # 指向本地 Ollama
```

---

## 总结：给 Agent 账单装上「自动挡」

Weave Router 解决的是一个 2026 年 Agent 重度用户绕不开的问题：**旗舰模型贵，但 90% 的轮次其实用不上旗舰**。它把「选模型」从人工决策变成 50ms 的自动调度，接入成本（改一个端点）几乎为零，Apache 2.0 + 自托管让企业也能用，OTel 和会话成本报表则让省下来的钱可度量、可复盘。

短板同样明确：托管体验仍是官方主推，自托管 HMM 是冻结版；`weave-auto` 自动模式意味着「模型在变」，对输出一致性极敏感的场景要习惯用 `/force-model` 兜底；另外它本质是代理，多了一跳基础设施（虽然官方承诺 <50ms），高并发生产环境需要自己压测。

综合下来，如果你每天跑 Claude Code/Codex 超过两小时，或者团队在用多套 LLM 端点做 Agent 应用，它值得花半小时接入看看——省下的 40-70% 基本是净赚。

**推荐指数：★★★★☆（4.0/5.0）**

- 成本优化效果与接入简易度是亮点，趋势榜热度真实（本周 GitHub Trending 总榜）
- 扣 1 星：自托管策略为冻结版、自动路由对输出一致性是双刃剑、多一跳代理需自担运维
- **适合先试托管版**：跑一周看仪表盘上的会话成本，用数据决定是否长期上车

*本文基于 2026 年 12 月 13 日的公开信息（README、官网、GitHub 仓库）撰写；路由节省比例与延迟为官方口径，实际效果以你的任务分布为准。*

📌 想了解更多 AI 工具与智能体推荐？浏览本站 [全部 85 款在线 AI 工具 →](/tools/)
