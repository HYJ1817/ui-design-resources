# UI 设计资源

一份围绕界面设计与前端实现整理的个人资源库。目前收录 13 条资源，覆盖风格、设计系统、字体排版、图标、插画、动效、组件、交互与设计灵感；每条都记录了独特价值、维护状态、适用场景和使用边界。

仓库同时是一个 Obsidian Vault，内含 `📌 UI 资源库.base` 的 6 个视图：全部资源、按分类、活跃维护、按形态、最近收藏、开发工具与 Skill。

## 全部资源

| 资源 | 分类 | 维护状态 | 形态 | 独特价值 |
| --- | --- | --- | --- | --- |
| [StyleKit](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/StyleKit.md) | 🎨 设计风格 | 活跃 | 🌐 在线站 | 每个风格都给可复制的 Agent Prompt 和 design.md（含色板 token 职责、type scale、组件配方），是全 151 套里唯一能直接喂给编码 agent 的形态 |
| [Coss UI](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Coss%20UI.md) | 🧱 设计系统 | 活跃 | 🌐 在线站 | Cal.com 正在采用的开源设计系统：把 Base UI 的无样式可访问 primitive 做成可复制、可修改源码的组件，并把完整使用规则封装成 Agent Skill |
| [Allo 字体定制器](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Allo%20%E5%AD%97%E4%BD%93%E5%AE%9A%E5%88%B6%E5%99%A8.md) | 🔤 字体排版 | 活跃 | 🌐 在线站 | 能从多个圆润度、字重、语言字符块和 OpenType 特性里挑自己真正会用的部分，生成更小的字体文件并拿到可分享的配置链接；同一套字体可以从克制调到亲和 |
| [Helix Mono](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Helix%20Mono.md) | 🔤 字体排版 | 活跃 | 🌐 在线站 | 基于 JetBrains Mono NL 2.304 重做字形的等宽字体，2026-11 发布 v1.0，桌面 TTF 与网页 WOFF2 全套都给 |
| [IconMCP](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/IconMCP.md) | 🔣 图标 | 活跃 | 🔌 MCP | 6248 个同源图标 + outline/solid 是同一字形的两态，且带 MCP server 让 agent 按语义取图 |
| [ICOMO](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/ICOMO.md) | 🔣 图标 | 活跃 | 🌐 在线站 | 一套 48×48 几何骨架实时生成 8 种画风（圆线/方线/切缝/错位/实心/色面/立体/手写），粗细、圆角、间隙、配色、动效全可调，还有医疗介护、农业、防灾这类本地行业分类 |
| [hairline](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/hairline.md) | ✏️ 插画 | 活跃放缓 | 📦 npm 库 | 33 个等距线描图形 + /hairline-create skill，能按自家 logo 或行业隐喻画出同族的新图形 |
| [morphicons](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/morphicons.md) | 🌀 动效 | 活跃 | 📦 npm 库 | 任意两个图标（跨库、跨网格、描边↔填充）都能直接 morph 成对方，旋转/缩放由闭式 2D Procrustes 对齐解出，不需要手工配对齐或写 keyframes |
| [界面连续性动画改造 Skill](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/%E7%95%8C%E9%9D%A2%E8%BF%9E%E7%BB%AD%E6%80%A7%E5%8A%A8%E7%94%BB%E6%94%B9%E9%80%A0%20Skill.md) | 🌀 动效 | 未知 | 🛠️ Skill | 把八类共享元素与布局转场整理为可执行 Skill，用最多 10 条诊断、两道确认和逐项验收约束 AI，避免一句“更丝滑”引发全站重构 |
| [Liquid Glass UI](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Liquid%20Glass%20UI.md) | 🧩 UI 组件 | 未知 | 🌐 在线站 | 把按钮、菜单、滑块等交互控件做成实时 WebGL2 折射玻璃，并以可复制源码交付；玻璃效果与真实 DOM 内容、表单及组件行为并存 |
| [Bloub](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Bloub.md) | 🧩 UI 组件 | 活跃 | 📦 npm 库 | 给 AI agent 的有状态动画头像：6 个活动状态自动循环，10 个一次性手势，4 种材质（含可梳毛的毛绒），状态切换自带过渡，还能用纯引擎脱离 DOM 按时间采样任意帧 |
| [UI Moments · Actions](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/UI%20Moments%20%C2%B7%20Actions.md) | 🖱️ 交互设计 | 活跃 | 🌐 在线站 | 把复制、点赞、发送、下载、验证码和通知开关做成可亲手操作的六种反馈样例，能同时研究状态语义、动效与减弱动态效果时的表达，并查看对应 HTML/CSS/JS 源码 |
| [Webfolio · Ramin Nasibov](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Webfolio%20%C2%B7%20Ramin%20Nasibov.md) | 💡 设计灵感 | 活跃 | 🌐 在线站 | 11 个真实商业网站不靠静态缩略图，而是把实际页面录成视频；能同时拆到品牌语言、版式节奏与交互运动如何协同 |

## 按分类

### 🎨 设计风格

- [StyleKit](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/StyleKit.md)

### 🧱 设计系统

- [Coss UI](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Coss%20UI.md)

### 🔤 字体排版

- [Allo 字体定制器](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Allo%20%E5%AD%97%E4%BD%93%E5%AE%9A%E5%88%B6%E5%99%A8.md)
- [Helix Mono](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Helix%20Mono.md)

### 🔣 图标

- [IconMCP](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/IconMCP.md)
- [ICOMO](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/ICOMO.md)

### ✏️ 插画

- [hairline](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/hairline.md)

### 🌀 动效

- [morphicons](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/morphicons.md)
- [界面连续性动画改造 Skill](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/%E7%95%8C%E9%9D%A2%E8%BF%9E%E7%BB%AD%E6%80%A7%E5%8A%A8%E7%94%BB%E6%94%B9%E9%80%A0%20Skill.md)

### 🧩 UI 组件

- [Liquid Glass UI](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Liquid%20Glass%20UI.md)
- [Bloub](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Bloub.md)

### 🖱️ 交互设计

- [UI Moments · Actions](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/UI%20Moments%20%C2%B7%20Actions.md)

### 💡 设计灵感

- [Webfolio · Ramin Nasibov](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Webfolio%20%C2%B7%20Ramin%20Nasibov.md)

## 活跃维护

以下 10 条在整理时处于活跃维护状态，可以放心尝试；接入项目时仍建议锁定版本。

- [StyleKit](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/StyleKit.md) · 设计风格
- [Coss UI](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Coss%20UI.md) · 设计系统
- [Allo 字体定制器](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Allo%20%E5%AD%97%E4%BD%93%E5%AE%9A%E5%88%B6%E5%99%A8.md) · 字体排版
- [Helix Mono](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Helix%20Mono.md) · 字体排版
- [IconMCP](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/IconMCP.md) · 图标
- [ICOMO](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/ICOMO.md) · 图标
- [morphicons](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/morphicons.md) · 动效
- [UI Moments · Actions](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/UI%20Moments%20%C2%B7%20Actions.md) · 交互设计
- [Webfolio · Ramin Nasibov](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Webfolio%20%C2%B7%20Ramin%20Nasibov.md) · 设计灵感
- [Bloub](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Bloub.md) · UI 组件

其余条目：hairline 为活跃放缓；Liquid Glass UI 与 界面连续性动画改造 Skill 的维护状态未知。

## 按形态

### 🌐 在线站

- [StyleKit](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/StyleKit.md)
- [Coss UI](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Coss%20UI.md)
- [Allo 字体定制器](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Allo%20%E5%AD%97%E4%BD%93%E5%AE%9A%E5%88%B6%E5%99%A8.md)
- [Helix Mono](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Helix%20Mono.md)
- [Liquid Glass UI](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Liquid%20Glass%20UI.md)
- [UI Moments · Actions](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/UI%20Moments%20%C2%B7%20Actions.md)
- [Webfolio · Ramin Nasibov](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Webfolio%20%C2%B7%20Ramin%20Nasibov.md)
- [ICOMO](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/ICOMO.md)

### 🔌 MCP

- [IconMCP](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/IconMCP.md)

### 📦 npm 库

- [hairline](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/hairline.md)
- [morphicons](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/morphicons.md)
- [Bloub](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Bloub.md)

### 🛠️ Skill

- [界面连续性动画改造 Skill](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/%E7%95%8C%E9%9D%A2%E8%BF%9E%E7%BB%AD%E6%80%A7%E5%8A%A8%E7%94%BB%E6%94%B9%E9%80%A0%20Skill.md)

## 最近收藏

| 收藏日期 | 资源 | 分类 |
| --- | --- | --- |
| 2026-12-29 | [Bloub](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Bloub.md) | 🧩 UI 组件 |
| 2026-12-29 | [ICOMO](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/ICOMO.md) | 🔣 图标 |
| 2026-12-11 | [Liquid Glass UI](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Liquid%20Glass%20UI.md) | 🧩 UI 组件 |
| 2026-12-06 | [界面连续性动画改造 Skill](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/%E7%95%8C%E9%9D%A2%E8%BF%9E%E7%BB%AD%E6%80%A7%E5%8A%A8%E7%94%BB%E6%94%B9%E9%80%A0%20Skill.md) | 🌀 动效 |
| 2026-11-30 | [Allo 字体定制器](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Allo%20%E5%AD%97%E4%BD%93%E5%AE%9A%E5%88%B6%E5%99%A8.md) | 🔤 字体排版 |
| 2026-11-30 | [Helix Mono](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Helix%20Mono.md) | 🔤 字体排版 |
| 2026-11-28 | [UI Moments · Actions](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/UI%20Moments%20%C2%B7%20Actions.md) | 🖱️ 交互设计 |
| 2026-11-23 | [Coss UI](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Coss%20UI.md) | 🧱 设计系统 |
| 2026-11-22 | [Webfolio · Ramin Nasibov](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Webfolio%20%C2%B7%20Ramin%20Nasibov.md) | 💡 设计灵感 |
| 2026-11-15 | [morphicons](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/morphicons.md) | 🌀 动效 |
| 2026-11-15 | [IconMCP](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/IconMCP.md) | 🔣 图标 |
| 2026-11-15 | [StyleKit](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/StyleKit.md) | 🎨 设计风格 |
| 2026-11-15 | [hairline](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/hairline.md) | ✏️ 插画 |

## 开发工具与 Skill

| 资源 | 形态 | 独特价值 | 标签 |
| --- | --- | --- | --- |
| [Coss UI](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Coss%20UI.md) | 🌐 在线站 | Cal.com 正在采用的开源设计系统：把 Base UI 的无样式可访问 primitive 做成可复制、可修改源码的组件，并把完整使用规则封装成 Agent Skill | 设计系统、组件、开发辅助、在线 |
| [IconMCP](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/IconMCP.md) | 🔌 MCP | 6248 个同源图标 + outline/solid 是同一字形的两态，且带 MCP server 让 agent 按语义取图 | 图标、MCP、开发辅助、在线 |
| [hairline](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/hairline.md) | 📦 npm 库 | 33 个等距线描图形 + /hairline-create skill，能按自家 logo 或行业隐喻画出同族的新图形 | 插画、动效、组件、npm |
| [morphicons](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/morphicons.md) | 📦 npm 库 | 任意两个图标（跨库、跨网格、描边↔填充）都能直接 morph 成对方，旋转/缩放由闭式 2D Procrustes 对齐解出，不需要手工配对齐或写 keyframes | 动效、组件、npm、开发辅助 |
| [Bloub](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Bloub.md) | 📦 npm 库 | 给 AI agent 的有状态动画头像：6 个活动状态自动循环，10 个一次性手势，4 种材质（含可梳毛的毛绒），状态切换自带过渡，还能用纯引擎脱离 DOM 按时间采样任意帧 | 组件、动画、npm、WebGL2、AI-Agent |
| [界面连续性动画改造 Skill](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/%E7%95%8C%E9%9D%A2%E8%BF%9E%E7%BB%AD%E6%80%A7%E5%8A%A8%E7%94%BB%E6%94%B9%E9%80%A0%20Skill.md) | 🛠️ Skill | 把八类共享元素与布局转场整理为可执行 Skill，用最多 10 条诊断、两道确认和逐项验收约束 AI，避免一句“更丝滑”引发全站重构 | 动效、开发辅助、Skill |

## 怎么用

完整流程见 [设计工作流](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/%E8%AE%BE%E8%AE%A1%E5%B7%A5%E4%BD%9C%E6%B5%81.md)。

- 新建页面：从 [Webfolio · Ramin Nasibov](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Webfolio%20%C2%B7%20Ramin%20Nasibov.md) 选案例，用 [StyleKit](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/StyleKit.md) 定视觉方向，再用 [Allo 字体定制器](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Allo%20%E5%AD%97%E4%BD%93%E5%AE%9A%E5%88%B6%E5%99%A8.md) 与 [Helix Mono](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Helix%20Mono.md) 试字体。
- 给空页面补内容：用 [IconMCP](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/IconMCP.md) 选图标，面向日本市场或想统一调整画风时用 [ICOMO](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/ICOMO.md)，用 [hairline](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/hairline.md) 补插画，用 [Coss UI](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/Coss%20UI.md) 定控件规则。
- 改一个交互：用 [UI Moments · Actions](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/UI%20Moments%20%C2%B7%20Actions.md) 理清状态，用 [morphicons](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/morphicons.md) 处理图标形变，用 [界面连续性动画改造 Skill](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/%E7%95%8C%E9%9D%A2%E8%BF%9E%E7%BB%AD%E6%80%A7%E5%8A%A8%E7%94%BB%E6%94%B9%E9%80%A0%20Skill.md) 管转场与验收。

## 在 Obsidian 里打开

```sh
git clone https://github.com/HYJ1817/ui-design-resources.git
```

用 Obsidian 将仓库根目录作为 Vault 打开，进入 `UI 设计资源/📌 UI 资源库.base`。Base 提供全部资源、按分类、活跃维护、按形态、最近收藏、开发工具与 Skill 六个视图。

## 分类与字段

分类按标签首次匹配，顺序为风格、设计系统、排版、图标、插画、动效、组件、交互、开发辅助、设计灵感。形态按 Skill、MCP、npm、在线的顺序取第一项。维护状态只取四个值：活跃、活跃放缓、停滞、未知。完整规则见 [_分类与字段说明](UI%20%E8%AE%BE%E8%AE%A1%E8%B5%84%E6%BA%90/_%E5%88%86%E7%B1%BB%E4%B8%8E%E5%AD%97%E6%AE%B5%E8%AF%B4%E6%98%8E.md)。

## 仓库结构

```text
README.md
UI 设计资源/
  13 条资源笔记
  _分类与字段说明.md
  设计工作流.md
  📌 UI 资源库.base
附件/Skills/ui-continuity-animation/SKILL.md
```

## 授权

本仓库整理的是链接、观察与使用建议。外部工具、字体、图标、组件与文章的授权归原作者，具体以各条目和原始站点为准。
