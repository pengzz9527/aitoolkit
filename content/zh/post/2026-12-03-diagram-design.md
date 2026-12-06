---
title: 'diagram-design 评测：7.8 万星的「编辑级」画图 Skill——一句话生成 54 种图，设计师看了不骂人'
date: 2026-12-03
tags: ['diagram-design', 'Agent Skill', 'Claude Code', '架构图', '可视化', '开源工具', 'Mermaid', '技术文档']
categories: ['AI 工具评测']
description: 'diagram-design（cathrynlavery，约 7.8 万星，MIT）是一个装进 Claude Code / Codex / Cursor 的画图技能：一句话需求，Agent 按 54 种图型规范画出自包含 HTML + SVG，双击即开，还能提取你网站的配色字体做品牌适配。导入 Mermaid / draw.io / Excalidraw，拒绝「Mermaid 味」，零构建步骤。'
---

# diagram-design 评测：7.8 万星的「编辑级」画图 Skill——一句话生成 54 种图

**diagram-design** 的官方定位一句话：**「编辑级图表设计，让你的设计师不骂人」（Editorial diagrams your designer won't hate.）**作者 Cathryn Lavery 把它做成一个标准 Agent Skill（SKILL.md 格式），装进 Claude Code、Codex、GitHub Copilot、Cursor、Qoder、Pi 后，你说一句「画一下我们的部署流程」，Agent 从 **54 种图型**里挑出最合适的一种，按布局/密度规则画出**自包含的 HTML + SVG 文件**——双击就能打开，无构建、无阴影、无「Mermaid 味」。项目 2026 年 8 月曾登 GitHub Trending 榜首，12 月 3 日再次冲上日榜（当日 +809 星，累计约 7.8 万），MIT 协议，附官网 diagramdesign.dev。

- **GitHub 星标**：≈78,061；当日 +809（2026-12-03，Trending 日榜）
- **GitHub 仓库**：https://github.com/cathrynlavery/diagram-design
- **形态**：Agent Skill 包（SKILL.md + 54 个图型参考文档 references/type-*.md），输出为单个 HTML + 内嵌 SVG 文件
- **支持 harness**：Claude Code、Codex、GitHub Copilot、Cursor、Factory Droid、Qoder、Pi
- **协议**：MIT，0 构建步骤

---

## 核心功能

### 1. 54 种图型，每种都有独立参考文档

这是它和「让 AI 随便画」的本质区别。SKILL.md 内置一张**选型表**：按你要表达的内容选图型——带编号阶段和图标的流程用 **Steps**、时间轴事件用 **Timeline**、Git 分支/hotfix 用 **Git graph**、双轴定位用 **Quadrant**、闭环反馈用 **Loop**、拆解/爆炸视图用 **Exploded axonometric**、瀑布预算桥接用 **Waterfall**、鱼骨根因分析用 **Fishbone**、依赖关系（含 fan-in 和环）用 **Dependency graph**、需求-设计-测试追溯用 **Requirement traceability**……共 54 种，每种一份 `type-*.md` 参考文档，写明布局、密度、留白规则。Agent 是先做**语义匹配**（你要表达什么），再做**视觉选型**（用哪种图），而不是上来就套一个框框加箭头。

### 2. 自包含 HTML + SVG：一个文件，零依赖

输出是**单个 HTML 文件、内嵌 SVG**：浏览器直接打开、可以直接进文档、可以截图进 PPT，不需要安装任何 viewer，不需要 JS 运行时（纯 SVG）。对比 Mermaid 需要 JS 库渲染、draw.io 需要打开那个大编辑器——这个文件可以像文章一样被 git 管理和 diff。

### 3. 品牌适配：一分钟把图调成「你家的」

官网原话是「brand-matched to your own site in about a minute」。技能支持**样式 token**机制：Agent 可以从你的网站提取主色、字体、留白习惯（一个 accent 色为主），让画出来的图和你的品牌一致——「5 layers · 1 accent」是其官方示例的密度哲学：信息分层但色彩克制。

### 4. 导入既有图：Mermaid / draw.io / Excalidraw

不让你从零画起。支持把你现有的 Mermaid 代码、draw.io 文件、Excalidraw 画板**导入**，Agent 重排成编辑级布局——相当于把「草图」升级成「成品」，存量文档也能受益。

### 5. 内置反模式清单：专门防「AI 画的丑」

SKILL.md 里有一份 **Universal Anti-patterns** 表，把 AI 画图的常见丑点写成硬规则：箭头标签不加遮罩矩形（文字会「透」过线）、圆角禁止用 `rounded-2xl`（最大 6–10px 或不用）、阴影一律禁用……README 直接写「No shadows. No Mermaid slop.」——它是**针对 AI 出图缺陷逐条打补丁**的设计，而不是泛泛的「画好看点」。

---

## 适用人群

- **独立开发者 / 小团队**：没设计师，但文档、README、发布说明里要有像样的架构图和流程图
- **技术写作者 / 布道师（DevRel）**：写教程、深度文章时的「一图胜千言」配图，产出即成品，省掉 Figma 往返
- **用 AI 写文档重度用户**：Claude Code / Cursor 用户顺手装一个「画图外挂」，prompt 里多说一句「用 diagram-design 画个部署图」就行
- **产品经理 / 架构师**：象限图、鱼骨图、用户旅程图、故事地图这类非代码向图表也有专门图型，不局限于技术架构
- **有存量 Mermaid / draw.io 文档的团队**：批量导入重排，低成本把「草稿级」文档升级

一句话：**所有「文档里要配图，但既不想请设计师也不想忍受 Mermaid 味」的人**。

---

## 与同类工具对比

| 维度 | **diagram-design** | Mermaid | excalidraw-diagram-skill / 手绘风 skill | draw.io / Excalidraw（手动） |
|---|---|---|---|---|
| 输出形态 | 自包含 HTML + SVG，双击即开 | JS 渲染的 SVG，需运行环境 | SVG（常需再导出） | 专有格式 / 需打开编辑器 |
| 图型数量 | 54 种，每种有独立规则文档 | 十几种基础类型 | 取决于 skill | 几百种图形 |
| 品牌适配 | 样式 token，1 分钟对齐你的站 | 主题有限 | 手绘风固定 | 手动改 |
| 存量导入 | Mermaid / draw.io / Excalidraw | 自身即源码 | 无 | 手动 |
| 审美控制 | 反模式清单硬约束 | 默认「程序员味」 | 手绘风（另一路审美） | 看手 |
| 使用方式 | 一句话 prompt，Agent 代劳 | 手写代码 | prompt + 生成 | 手动拖拽 |

定位差异：Mermaid 解决「图能写进代码库」，excalidraw skill 解决「图要有人情味」，draw.io 解决「手动自由画」。diagram-design 卡的位置是**「编辑级成品感 + Agent 一句话驱动 + 自包含文件」**——它的卖点不是图型最多，而是每种图型都有布局/密度/反模式规则，画出来接近设计师手稿的水平。

---

## 如何使用

### 第一步：安装（任选一种）

```
# 一条命令，所有 skills 宿主通用
npx skills add cathrynlavery/diagram-design

# Codex 插件市场
codex plugin marketplace add cathrynlavery/diagram-design
codex plugin add diagram-design@diagram-design

# GitHub Copilot 插件市场
copilot plugin marketplace add cathrynlavery/diagram-design
copilot plugin install diagram-design@diagram-design

# Pi / Qoder
pi install https://github.com/cathrynlavery/diagram-design
git clone https://github.com/cathrynlavery/diagram-design.git
qoder plugins install ./diagram-design
```

Claude Code 走 skills 目录安装后重启会话即可。

### 第二步：一句话出图

在你的 Agent 会话里直接说需求：

```
用 diagram-design 画一下我们的部署流程（CI → 预览环境 → 金丝雀 → 全量）
```

Agent 会：匹配语义（带阶段的方法 → Steps / Timeline）→ 选图型 → 按该图型参考文档的布局密度规则生成 → 输出一个 `.html` 文件。浏览器打开就是成品，截图进文档或直接嵌入。

### 第三步：品牌适配（可选）

把你的网站主题（主色、字体、accent）告诉 Agent，或让它读取你站点的样式，后续出图自动对齐——官方示例是「5 层结构 · 1 个 accent 色」。

### 注意事项

- 输出质量依赖你用的 Agent 能力上限：同一 skill，Claude Code / Codex 出图与弱模型出图差异明显
- 54 种图型有明确适用范围，别用「Quadrant」画时序图——选型表就是干这个的，照表走
- 自包含 HTML 进 git 仓库体积会累积，建议只提交 SVG 或定期清理历史版本

---

## 总结与推荐指数

**diagram-design 的价值不在「AI 能画图」，而在把「画得美」规则化**：54 种图型 × 每种的布局/密度参考文档 × 一份针对 AI 出图缺陷的反模式清单，把审美变成了可执行的 prompt 约束——这是它 7.8 万星、两次冲上日榜的原因。对没有设计师的独立开发者和写技术内容的人来说，「一句话 → 双击即开的成品图 → 品牌色对齐」这条链路目前完成度最高。

短板：图型虽多但仍是「文档配图」定位，做不了交互看板；自包含 HTML 不适合直接进 PDF/幻灯片（需截图或导 SVG）；品牌适配是「提取主色字体」级别，不是完整设计系统。

**推荐指数：4.5 / 5**（⭐⭐⭐⭐½）

- 技术写作者 / 独立开发者 / DevRel：**闭眼装**，文档配图从「丑但能用」直接跳到「成品」
- Claude Code / Cursor 重度用户：**值得装**，MIT 零成本，一句话多一张好图
- 需要交互图表 / 数据看板的团队：了解即可，这是「静态编辑级配图」工具，不是 BI 方案

> ⚠️ 提示：输出为单文件 HTML + SVG，嵌入博客/公众号建议导出 PNG/SVG 再使用；导入第三方 draw.io 文件时注意文件内可能包含的外部链接与字体依赖。

📌 想了解更多 AI 工具与智能体推荐？浏览本站 [全部 85 款在线 AI 工具 →](/tools/)
