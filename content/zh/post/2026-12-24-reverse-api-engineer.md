---
title: 'Reverse API Engineer 评测：把任意网站变成带类型 API 客户端的开源工具，AI 逆向抓取 + 10 语言代码生成'
date: 2026-12-24
tags: ['Reverse API Engineer', 'API 客户端', '浏览器自动化', 'AI 代码生成', '开源工具', '数据抓取', 'Agent Skill', 'HAR 抓包']
categories: ['AI 工具评测']
description: 'Reverse API Engineer（kalil0321/reverse-api-engineer）是 MIT 协议的开源 CLI：浏览器（人工或 AI agent）访问网站，流量捕获为 HAR，再由你配置的模型生成 10 种语言的带类型 API 客户端。支持 Chrome MCP / Playwright / agent-browser 三种捕获后端与 Skill 集成，12 月 24 日登上 GitHub Trending，单日 +850 星。'
---

# Reverse API Engineer 评测：把任意网站变成带类型 API 客户端的开源工具，AI 逆向抓取 + 10 语言代码生成

**Reverse API Engineer**（rae，kalil0321 出品）官方定位一句话：**「Turn websites into APIs」**——把网站变成 API。你给它一个网站和一个目标（比如「抓取 Apple 全部招聘信息」），浏览器访问该站（你自己点，或 AI agent 自己点），工具把网络流量捕获为 HAR 文件，再由你配置的模型把流量读成一份**带类型、可直接运行的 API 客户端**（Python / JS / TS / Go / Java / C# / PHP / Ruby / C / PowerShell 十选一）。仓库 2025-12-23 创建，PyPI 已到 0.18.0、32+ release，12 月 24 日登上 GitHub Trending，**单日 +851 星**，累计约 8.9k 星。

- **GitHub 仓库**：https://github.com/kalil0321/reverse-api-engineer
- **官网**：https://reverseapi.dev
- **协议**：MIT
- **形态**：Python 3.11+ CLI（`uv tool install reverse-api-engineer`），agent 模式另需 Node.js 20.19+

---

## 背景：没有官方 API 的网站，一直是程序员的「手动挡」时代

需要程序化访问一个网站、但它没有公开 API（或公开 API 字段不全、限流严）时，传统做法是：开 DevTools → 找 XHR → 复制 cURL → 手动拼参数、补 CSRF、写分页 → 手搓客户端。这个流程对每个网站都要重复一遍，且站点一改接口就全线崩溃。Scrapy / Crawlee 这类框架假设你**已知目标结构**去写解析器；rae 的路线不同——**让 AI 从真实流量里逆推出端点、参数、鉴权方式**，直接给你生成可用的类型化客户端。配合它内置的 Agent 模式（接 Claude / Codex / Cursor / Copilot 等 SDK 驱动浏览器）和 Skill 打包（`npx skills add` 一行装进 coding agent），整条链路可以做到「说一句目标 → 客户端生成完毕」。

---

## 核心功能

**1. 三种捕获模式：人工、agent 自主、复用旧包**

| 模式 | 做什么 | 说明 |
|---|---|---|
| `manual` | 你驱动浏览器，AI 从捕获流量生成客户端 | 需要可选 `[manual]` extra + 本地 Playwright Chromium |
| `agent` | AI agent 自主驱动捕获（默认模式） | 三种后端：Chrome DevTools MCP / Playwright MCP / Vercel agent-browser CLI |
| `engineer` | 对已有 HAR 捕获重跑生成 | `engineer <run_id>`，适合换输出语言或升级提示词后重新生成 |

Chrome MCP 后端直接驱动**你真实在用的 Chrome**，已有会话、cookie、登录态全部继承——对需要登录才能看到内容的网站非常关键；Playwright 后端（`auto`）则无需任何 Chrome 配置、自带 HAR 录制。

**2. 十种语言输出，鉴权/分页/错误处理一并生成**

生成的客户端不只是 URL 拼接：cookie / bearer / CSRF token 的鉴权处理、分页辅助、错误类型、可运行的 `example_usage.*` 与自动生成的 `README.md` 都会落在 `./scripts/<名称>/` 目录。C 需要 POSIX 工具链，PowerShell 需要 pwsh 7+，其余语言开箱即用。

**3. 多 SDK 模型路由：Claude 默认，Codex / Cursor / Copilot / Hermes / Ollama 可换**

配置在 `~/.reverse-api/config.json`，`sdk` 字段支持 `claude`（默认）、`opencode`、`codex`、`cursor`、`copilot`、`hermes`、`antigravity` 等，本地 Ollama 模型也能接（只列支持工具调用且上下文 ≥64k 的模型，拒绝云端模型混入本地路径）。

**4. Agent Skill 打包，coding agent 里直接用**

`npx skills add kalil0321/reverse-api-engineer` 一条命令装进 Claude Code / Codex / Cursor / OpenCode，之后直接说「给我这个招聘页搜索接口的类型化客户端」即可。CLI 本身也提供 `--json` / `--json-stream`（NDJSON 进度流）与明确退出码，可包进 CI、cron 或 Agent SDK 循环。

**5. Collector 模式：不止生成客户端，还能直接出数据**

第四种模式 `collector` 让 agent 用 web 搜索 + 抓取直接收集结构化数据并导出 JSON/CSV——对「只要结果不要客户端」的场景省掉中间步骤。

---

## 适用人群

- **数据工程师 / 爬虫开发者**：目标站无公开 API（或 API 不够用），需要程序化访问其 JSON 接口，且不想手工翻 DevTools；
- **自动化 / 运维工程师**：需要把 SaaS 后台、内部系统、电商/招聘/行情页包成可调用接口；
- **coding agent 重度用户**：通过 Skill 集成让 agent 在编码任务中自动补「缺的那块数据」，支持 JSON 流输出可挂 CI；
- **合规敏感团队**：HAR 捕获 + 生成代码全部落本地文件，流程可审计（但第三方站点仍需自行评估 ToS 与速率限制）。

不太适合：目标站有完整官方 API 或 SDK 的情况——官方接口永远优先；以及强 bot 检测、需要复杂人机验证的站点，捕获阶段可能被挡（官方 caveats 明确列出这一点）。

---

## 与同类工具对比

- **vs 手工 DevTools + cURL + Scrapy**：手工流程每个网站重来一遍且脆；rae 把「发现端点 + 生成客户端」自动化，HAR 可直接复用（engineer 模式），站点改版后重跑捕获即可再生成。
- **vs browser-use / Playwright MCP**：这些是浏览器操作基元（agent 点鼠标）；rae 是把操作产生的**流量**转成可复用代码的管线层，两者可叠加（rae 本身就复用它们做捕获后端）。
- **vs Scrapling（本站 11-06 评测）**：Scrapling 是反反爬的 HTML 抓取/解析库，面向「抓页面」；rae 面向「推导出页面背后 API 的类型化客户端」，一个出 HTML 结果，一个出可维护代码资产。
- **vs OpenAPI 客户端生成器（openapi-generator 等）**：后者需要官方规范文件；rae 在没有规范的网站上工作，代价是生成的类型不如官方规范精确，且站点改版即需重捕获。

---

## 如何使用

以 Linux / macOS 为例（Windows 64 位同理；Intel macOS 与 32 位 Windows 已被官方弃装）：

1. **安装**：`uv tool install reverse-api-engineer`（或 `pip install reverse-api-engineer`）；agent 模式需要 Node.js 20.19+。manual 模式另装 `uv tool install "reverse-api-engineer[manual]" && playwright install chromium`；
2. **人工捕获**：运行 `reverse-api-engineer`，输入目标（如 `fetch all apple jobs from their careers page`）与起始 URL，浏览器打开后手动操作，关闭即完成——客户端落到 `./scripts/apple_jobs_api/`（api_client.py + README + example）；
3. **agent 自主捕获**：`reverse-api-engineer agent -p "你的目标" -u "起始URL" --dry-run` 先校验配置（API key、浏览器、Chrome 远端调试端口），通过后正式运行；默认 chrome-mcp 后端要求 Chrome 146+ 在 `chrome://inspect/#remote-debugging` 开启自动连接。运行通常要几分钟，可用 `--json-stream > rae-run.ndjson &` 挂后台跑；
4. **装进 coding agent**：`npx skills add kalil0321/reverse-api-engineer`，之后在 Claude Code / Codex / Cursor 里直接用自然语言驱动；
5. **复用与再生**：`engineer <run_id>` 对历史 HAR 重新生成（换语言/换模型）；chrome-mcp 运行不存 HAR，需要重跑 `agent`；
6. **收尾检查**：生成代码会在本地执行，运行前过一遍代码与鉴权实现；捕获到的 cookie/token 会过期，长期任务需重新捕获。

---

## 总结

rae 把「逆向一个没有 API 的网站」这件事从**手工苦力活**变成了**一条管线**：捕获（人工或 agent）、HAR 资产化、AI 生成十种语言的类型化客户端、Skill 集成进 coding agent——链路完整且全本地留痕，MIT 协议可商用。弱点同样清楚：项目很年轻（一年 32 个 release，版本号还在 0.x），生成质量强依赖所配模型；对强 bot 检测站无能为力；对第三方站点使用生成的客户端前，ToS / 速率 / 法律风险需要自己评估（HAR 里可能带你的登录凭证，注意保管）。

**推荐指数：⭐⭐⭐⭐（4/5）**——对「目标站无公开 API、又想要可维护代码资产」的团队是当下最顺手的工具，agent 模式 + Skill 的完成度超过多数同期项目；扣一星给 0.x 成熟度与第三方站点的合规不确定性。

📌 想了解更多 AI 工具与智能体推荐？浏览本站 [全部 85 款在线 AI 工具 →](/tools/)
