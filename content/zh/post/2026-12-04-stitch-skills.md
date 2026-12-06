---
title: 'stitch-skills 评测：Google 官方 16 个设计 Skill——让 Coding Agent 直出 UI 设计稿，还能一键转 React'
date: 2026-12-04
tags: ['stitch-skills', 'Google Stitch', 'Agent Skill', 'MCP', 'UI 设计', 'React', '开源工具', 'Coding Agent']
categories: ['AI 工具评测']
description: 'stitch-skills（Google Labs，约 1.6 万星）是一套 16 个设计 Agent Skill，配合 Google Stitch MCP 服务，让 Claude Code / Cursor / Codex 等编码 Agent 直接生成 UI 设计稿、提取设计系统、转 React / React Native 组件，一句话搭多页网站。'
---

# stitch-skills 评测：Google 官方 16 个设计 Skill——让 Coding Agent 直出 UI 设计稿

**stitch-skills** 的官方定位一句话：**「一套为 Google Stitch MCP 服务的 Agent Skill 库，遵循 Agent Skills 开放标准」**。它出自 Google Labs（google-labs-code 官方组织，核心维护者包括 Google 的 Davide Astuti 等），12 月 4 日正挂在 GitHub Trending 日榜上（累计约 1.62 万星，1.9k fork，29 位贡献者，最近提交 12 月 3 日）。装上之后，你在 Claude Code、Cursor、Codex 里说一句「给 Stitch 项目 123 的所有屏幕生成 React 组件」，Agent 就会通过 Stitch MCP 拉取设计稿、提取设计 token、按规范产出组件代码——把「设计 → 代码」这条链路塞进了你的编码 Agent 工作流。

- **GitHub 星标**：≈16,237（2026-12-04，Trending 日榜）
- **GitHub 仓库**：https://github.com/google-labs-code/stitch-skills
- **形态**：16 个 Agent Skill，打包为 3 个插件 bundle（stitch-design / stitch-build / stitch-utilities），每个 Skill 是标准 `SKILL.md + scripts + resources + examples` 结构
- **依赖**：Stitch MCP 服务（`https://stitch.googleapis.com/mcp`）+ Stitch API Key
- **支持宿主**：Antigravity、Gemini CLI、Claude Code、Codex、Cursor、GitHub Copilot、OpenCode
- **语言**：TypeScript 60% / JavaScript 30% / Python 5%，Apache-2.0 许可（LICENSE）

---

## 背景：Stitch 是什么

Google Stitch（stitch.withgoogle.com）是 Google Labs 推出的 AI 设计工具：文字或图片描述 → 可编辑的 UI 设计稿，支持多屏项目、设计系统（主题、字体、组件）。stitch-skills 就是给 Stitch 配的一箱「AI 手脚」——让编码 Agent 能读写 Stitch 项目，而不只是人手动在网页上点。

---

## 核心功能

### 1. 16 个 Skill，覆盖「设计 → 代码 → 资产」全链路

三个 bundle 分工明确：

- **stitch-design（6 个）**：`generate-design`（文字/图片生成新屏幕、出 3 种变体、改色改布局）、`code-to-design`（把现有前端代码变成 Stitch 设计稿，自动链式调用「提取静态 HTML → 提取设计系统 → 上传 Stitch」三步）、`manage-design-system`（上传 DESIGN.md 并应用到所有屏幕）、`extract-design-md`（扫 `/src` 提取设计系统）、`extract-static-html`（把运行中的 Web 应用抓成自包含静态 HTML 快照）、`upload-to-stitch`（本地图/mockup/HTML 上传进 Stitch 项目）。
- **stitch-build（5 个）**：`react-components`（Stitch 屏幕 → React 组件系统，带自动校验和设计 token 一致性检查）、`react-native`（设计稿 → 生产级 RN 组件，含 StyleSheet 与平台适配）、`react-vite-dashboard`（Stitch 屏幕 → React + Vite + TanStack Query 仪表盘）、`shadcn-ui`（shadcn/ui 组件集成专家指导）、`remotion`（用 Remotion 把 Stitch 项目生成带转场和镜头推拉的讲解视频）。
- **stitch-utilities（5 个）**：`stitch-loop`（一句话生成完整多页网站，自动校验）、`design-md` / `taste-design`（分析项目生成 DESIGN.md，后者强制「高级感、反平庸」UI 标准）、`site-md`（把项目简报综合成 SITE.md 项目宪法）、`enhance-prompt`（把「做个设置页」这类模糊想法改写成 Stitch 优化过的 UI 提示词）。

每个 Skill 目录里除了 `SKILL.md`（Agent 的「任务手册」），还有**可执行脚本**（做校验和网络调用）、**resources**（检查清单与风格指南）和**examples**（语法正确的金标准参考）——不是纯提示词，而是带强制器的工具包。

### 2. 遵循 Agent Skills 开放标准，跨 7 种宿主

所有 Skill 遵循 agentskills.io 的开放标准，一套包兼容 Antigravity、Gemini CLI、Claude Code、Codex、Cursor、GitHub Copilot、OpenCode。安装路径也给了官方对照表：`npx skills`（最通用）、`npx plugins`（按宿主 target 安装）、各宿主原生插件市场，甚至 OpenCode 手动拷贝的路径都写了。

### 3. 一键安装：让 Agent 自己装

最省事的方式是把一段官方 prompt 丢给 Agent：「Install all Stitch Design Skills from ... for this coding agent (globally)……」Agent 会读 README、按你的平台选安装方式、再帮你检查 Stitch MCP 是否配好、缺什么补什么。Google 官方项目把这个 onboarding 体验做成了产品的一部分。

### 4. 设计系统是一等公民

`DESIGN.md`（提取）→ `manage-design-system`（上传并应用到屏幕）→ `taste-design`（强制高级感标准）→ `react-components`（生成代码时做 token 一致性校验），形成闭环。设计 token 不是「建议遵守」，而是有脚本校验的硬约束。

### 5. 代码 ↔ 设计双向同步

不只是设计→代码。`code-to-design` 能把你现有的 React/Vue 前端反向变成 Stitch 设计稿（静态 HTML 提取 + 设计系统提取 + 上传三步链式完成），`react-components` 还支持「Sync the app to the last updates of the Stitch project」——设计稿改了，代码跟着同步。

---

## 适用人群

- **前端工程师 / 独立开发者**：一个人包设计，把 Stitch 当「AI 设计师」，把 stitch-skills 当「设计稿自动进代码」的传送带
- **Claude Code / Cursor / Codex 重度用户**：多装一个官方设计外挂，提示词里多一句「用 stitch-loop 做个官网」
- **没有设计团队的小公司**：`site-md` + `generate-design` + `react-components` 三连，从项目宪法到可部署 React 应用
- **移动端开发者**：`react-native` skill 直接出带 StyleSheet 和生产级结构的 RN 代码，不是「看着像」那种
- **内容 / 演示团队**：`remotion` skill 把 Stitch 项目直接生成产品讲解视频，配发布会或文档都行

一句话：**所有「设计稿和代码来回搬运」成本太高、想用 AI 把两头都接上的人**。

---

## 与同类工具对比

| 维度 | **stitch-skills** | v0 / Lovable / Bolt（AI 应用生成 SaaS） | Figma + 手动 | 普通设计类 Skill（如 diagram-design） |
|---|---|---|---|---|
| 形态 | Agent Skill 包 + Stitch MCP | 闭源 SaaS 网页产品 | 设计工具 + 人工切图 | 本地 Skill，无外部服务依赖 |
| 设计→代码 | 官方 React / RN / Vite 组件，带 token 校验 | 生成整站代码，黑盒 | 手动，最贵 | 不做 UI 应用，做文档配图 |
| 设计系统 | DESIGN.md 提取/上传/应用/强制校验 | 弱或没有 | 手工维护 | 无 |
| 双向同步 | 代码↔设计稿双向 | 单向生成 | 手动 | 无 |
| 隐私/自主 | 开源（Apache-2.0），技能逻辑可读可改 | 闭源、数据上云 | 本地文件 | 完全本地 |
| 依赖 | 需要 Stitch API Key + MCP | SaaS 订阅/额度 | 无 | 无 |
| 多页网站 | stitch-loop 一句话 | 也支持 | 手动画 N 屏 | 不支持 |

定位差异：v0/Bolt 系是「替你做整个应用」的黑盒 SaaS；stitch-skills 是「把你的设计工具 Stitch 接进你的编码 Agent」的开源胶水层——设计稿留在 Stitch（可编辑、可协作），代码留在你的仓库，中间那层搬运工是 Agent 自动跑的。它卡的位置是**「设计系统与编码 Agent 之间的双向同步」**。

---

## 如何使用

### 第一步：拿 Stitch API Key

打开 https://stitch.withgoogle.com → **Settings → API Keys** 创建 key（也支持 OAuth / Google Cloud 认证，见官方 MCP 文档）。

### 第二步：给 Agent 配 Stitch MCP

以 Claude Code 为例：

```
claude mcp add --transport http stitch https://stitch.googleapis.com/mcp \
  --header "X-Goog-Api-Key: YOUR_STITCH_API_KEY" \
  --scope user
```

Cursor 则在 `~/.cursor/mcp.json`（或项目级，用 `${env:STITCH_API_KEY}` 避免把 key 提交进 git）：

```
{
  "mcpServers": {
    "stitch": {
      "url": "https://stitch.googleapis.com/mcp",
      "headers": { "X-Goog-Api-Key": "${env:STITCH_API_KEY}" }
    }
  }
}
```

Codex（`~/.codex/config.toml`）、Antigravity（`~/.gemini/config/mcp_config.json`）、OpenCode（`opencode.json`）的写法 README 里都有对照模板。

### 第三步：安装 skills

```
# 一条命令装全部 16 个 skill，自动检测你装了哪些宿主
npx skills add google-labs-code/stitch-skills --skill '*'

# 指定宿主、装到全局
npx skills add google-labs-code/stitch-skills --skill '*' -a cursor -g

# 或用 plugins CLI 按宿主装 bundle
npx plugins add google-labs-code/stitch-skills --target codex
```

或者最省事：把官方那段「Install all Stitch Design Skills...」prompt 直接丢给 Agent，让它自己装、自己查 MCP 配没配好。

### 第四步：一句话开跑

```
用 stitch-loop 做一个 5 页的作品集网站
```

```
把 /path/to/dashboard 的前端代码上传到 Stitch 项目 'Dashboard-Migration-2026'
```

```
把 Stitch 项目 projects/123 的所有屏幕转成 React 组件，并同步设计 token
```

Agent 会自动编排：`code-to-design` 内部链式调 `extract-static-html` → `extract-design-md` → `upload-to-stitch`，产出前还会跑 skill 里附带的校验脚本。

### 注意事项

- **Skill 之间有依赖**：选择性安装时（`--skill` 指定子集）要把被链式调用的依赖一起装上，官方 README 有对照说明
- **OpenCode 用户**：16 个 skill 里 8 个用 `stitch::…` 命名，OpenCode 要求小写 kebab-case 且与目录名一致，需要手动改名（README 有专门一节）
- **API key 别进 git**：README 反复强调 key 放全局配置或环境变量，项目级配置用 `${env:STITCH_API_KEY}` 语法
- Stitch 是 Google 的云服务：设计项目存在 Stitch 那边，介意数据出域的团队先评估

---

## 总结与推荐指数

**stitch-skills 的价值在「官方」二字**：它是 Google Labs 亲自维护的 skill 库，维护节奏很密（12 月 3 日还在修 MCP 工具调用与字体枚举），且严格遵循 Agent Skills 开放标准——这意味着它不是某个第三方博主的提示词合集，而是有工程化校验脚本、有金标准示例、跨 7 种宿主的正式产品。对前端和独立开发者，「Stitch 设计稿 ↔ 本地代码双向同步 + DESIGN.md 强制 token 一致性」这条链路是目前完成度最高的开源方案。

短板：强依赖 Stitch 云服务（要 API Key、项目存云端），本地完全离线用不了；`stitch::…` 命名在部分宿主需要手动适配；设计稿质量上限仍受 Stitch 本身生成能力约束，skill 解决的是「搬运和一致性」，不是「审美」本身。

**推荐指数：4.0 / 5**（⭐⭐⭐⭐）

- 前端 / 移动端开发者、独立开发者：**强烈推荐**，设计稿进代码的双向链路省掉整块人工
- Claude Code / Cursor 重度用户：**值得装**，Apache-2.0 零成本，多页网站一句话出
- 要求数据不出域 / 纯本地工作流的团队：了解即可，Stitch 云服务是硬依赖

> ⚠️ 提示：Stitch API Key 有调用额度与权限管理，团队使用建议走 Google Cloud 项目级配额；把 skill 用于生产代码前，先跑一遍它自带的校验脚本（scripts/ 目录），别跳过。

📌 想了解更多 AI 工具与智能体推荐？浏览本站 [全部 85 款在线 AI 工具 →](/tools/)
