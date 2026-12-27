---
tags:
  - 设计系统
  - 组件
  - 开发辅助
  - 在线
独特价值: "Cal.com 正在采用的开源设计系统：把 Base UI 的无样式可访问 primitive 做成可复制、可修改源码的组件，并把完整使用规则封装成 Agent Skill"
维护状态: "活跃"
---

# coss ui

> Cal.com 团队开源的 React 设计系统。它不像传统 npm UI 库把黑盒组件塞进 `node_modules`，而是通过 shadcn CLI 把**源码**写进你的项目：底层是 Base UI，样式是 Tailwind CSS v4，组件代码归你自己改。它还给 AI agent 准备了同一份「正确使用说明书」。

- **文档**：https://coss.com/ui/docs
- **仓库**：https://github.com/cosscom/ui
- **定位**：Cal.com 的官方设计系统，面向现代、偏高信息密度的 React 产品
- **技术底座**：React + Tailwind CSS v4 + Base UI；TypeScript，MIT
- **规模**：53 个基础组件 / primitive，另有 Chat UI、Particles、Hooks 等层次
- **安装形态**：shadcn registry / copy-paste，不是传统「import 一个全家桶 npm 包」
- **AI 接入**：`npx skills add cosscom/ui`，也提供 `llms.txt` 与每页 Copy Markdown

## 它到底是什么：三层，而不是一堆 Button

| 层 | Coss 的叫法 | 解决什么 |
| --- | --- | --- |
| 1 | **Primitives** | Button、Dialog、Select、Tabs 这一类低层可访问组件；Base UI 处理焦点、键盘导航、ARIA 等难部分 |
| 2 | **Particles** | 多个 primitive 组装好的真实模式，例如认证表单、表格、日期选择器；带些意见，但仍可拆 |
| 3 | **Atoms** | 接入 API / 服务的「智能 particle」；不只管本地 UI 状态，而是把常见流程的行为也接好 |

这套分层的判断很实用：只缺一个按钮就拿 Primitive；缺一段完整业务界面才找 Particle；需要某个服务流程才考虑 Atom。不要上来就拿一个大组件硬塞进不合适的页面。

## 安装与所有权

前提是已有 **React + Tailwind CSS v4** 项目。

```bash
# 新项目：一次写入全部 UI、neutral 色彩、sidebar variables、基础样式，默认配 Inter + Geist Mono
npx shadcn@latest init @coss/style

# 既有项目：写入基础 UI primitives
npx shadcn@latest add @coss/ui

# 只想引入完整主题
npx shadcn@latest add @coss/style

# 安装 agent skill，让编码 agent 自动识别 Coss 规则
npx skills add cosscom/ui
```

它遵循 shadcn 的 copy-paste ethos：CLI 将文件和依赖放到项目里，之后你拥有代码。想改按钮圆角、Dialog 的 overlay、Table 的密度，就改本地文件；不会受一个远端包的设计决定牵着走。

但「拥有源码」不代表「没有维护成本」：你改过的组件，以后要吃上游更新，就要自己看 changelog、处理 diff。这是自由的价格，不是 bug。

## 它比 shadcn / Radix 多的那一层

- **不是 Radix 的换皮**：Coss 从 Base UI primitive 起步；Base UI 已经负责无障碍、focus management 与 keyboard interaction，Coss 在上面给出生产级的视觉与组合规则。
- **不是又造一个 shadcn**：shadcn 的分发模式被保留，但目标是 Cal.com / coss.com 这种真实生产产品的高密度界面，提供更多常用 variant、表单和复杂模式。
- **CSS variables 兼容 shadcn 习惯**：token 在 `globals.css`，可改成自己的设计系统；要注意 Next.js starter 常见的 `--font-geist-sans` 与 Coss 期望的 `--font-sans` 命名不一致，直接装后先核对字体变量。
- **有迁移路径**：文档专门写了 Radix UI 的等价迁移和 API 对照，适合旧项目逐步替换，而不是必须重写。

## 应用场景

### 1. 做工具型 SaaS、后台、开发者产品的「骨架」

这是它最对味的场景。Coss 的默认语言是中性、克制、密度偏高的生产界面：表单、日历、数据表、命令面板、组合输入框、OTP、日期选择、Toast、Popover 这些都在一套 token 和交互语义下。

适合排期、预约、团队协作、分析后台、开发工具、B2B 管理端。它能避免那种「页面上每个组件都很好看，拼在一起却像三个 UI 库」的局面。

但若你做的是儿童、潮流电商、强情绪消费产品，它的默认中性密度可能太像管理后台。那时借它的可访问结构可以，视觉层要重做，别把 Cal.com 的气质连带复制进去。

### 2. 想让 AI agent 写 UI，但又不想让它瞎猜

这正是 Coss 和普通组件库的分水岭。它有 `SKILL.md`、按需加载的组件指引、registry 索引、Particle 案例、每页 Markdown 复制和 `llms.txt`。装完：

```bash
npx skills add cosscom/ui
```

agent 知道的不只是 `Button` 有几个 prop，还包括组件组合方式、迁移规则、常见坑和设计约定。比如让它「做一个团队成员筛选面板」时，它能更大概率先组合 Field / Combobox / Popover / Table，而不是手搓一堆无语义 div。

前提依旧要写清你的业务和视觉规则；Skill 解决的是组件正确性与一致性，不会自动替你做产品决策。

### 3. 从 shadcn 或 Radix 项目渐进迁移

已用 shadcn 的项目通常不缺 copy-paste 习惯，缺的是一套更完整的生产模式；已用 Radix 的项目则可能缺视觉层。Coss 文档对 Radix 提供迁移说明，并且 Base UI primitive 会在样式组件旁 re-export：默认样式够用时用 Coss 组件，要彻底换组合方式时下沉到底层 primitive。

正确做法是从一个边界明确的模块开始——例如 Settings、成员管理或日期选择——先跑通 token、焦点、键盘与测试，再扩大范围。不要为了换库把成熟产品全局推倒。

### 4. 设计系统的「可运行参考」

即使不安装，它也值得当作设计系统标本：去看 Field / Fieldset / Group 如何处理表单层级，Input Group 如何管理输入与附属操作，Table / Pagination 如何管理密度，Empty / Skeleton / Spinner 如何把等待和空状态统一。

你能迁走的是：token 如何命名、组件边界如何切、状态为何要统一；不是 Coss 的具体圆角、灰阶或 Inter 字体。将这些规则转写进自己的 `design.md`，才会形成自己的系统。

### 5. 团队共享 UI 而又拒绝「巨型黑盒包」

在 monorepo 里可以把已写入的 Coss 组件放进共享 UI package，由各 app import；Base UI 保持在一处，不用每个应用都各装一套。适合多个内部工具共用 UI 语言，又希望每次定制都有源代码可查的团队。

## 什么时候别用

- **不是 React / Tailwind v4**：Coss 当前前提就是这套栈，Vue / Svelte 或纯静态站不要硬接
- **想要装包即用、永远自动升级**：它是拷源码到本地的 registry 模式；追版本需要自己处理修改与冲突
- **项目视觉已高度定制**：先评估 Base UI primitive 能否直接当底座；整套 Coss 样式再覆盖，往往比从基础开始更累
- **只需要一个按钮或 Modal**：为一个 primitive 引一整个体系太重；优先用项目现有的组件或更小的基础库
- **把「Agent Skill」当质量保证**：skill 让 agent 少犯 API 与一致性错误，不能替代无障碍验收、交互测试和真实用户判断

## 落地清单（默认路径，按项目改）

1. 先确认 React + Tailwind v4，检查现有 `globals.css` 与字体 token 会不会撞名
2. 新项目优先 `init @coss/style`；已有项目先选一个模块试装 `add @coss/ui`
3. 让 agent 参与时同时安装 skill，并在项目 `design.md` 再补你的业务色、密度与品牌约束
4. 先验键盘导航、focus、Dialog / Menu 的 Escape 与焦点归还，再谈视觉微调
5. 改过本地组件就标注来源与改动原因；每次上游更新先读 Changelog 再决定是否合并
6. 把组件当作自己设计系统的起点，不把 Coss 的默认审美误当作「现代 UI 的唯一答案」

## 和现有资源库怎么分工

- **StyleKit**：先定义项目的视觉方向、tokens 与 Agent 约束
- **Coss UI**：把工具型产品的组件与可访问交互真正落进代码
- **IconMCP / morphicons**：在 Coss 的组件结构上补图标与状态转换；不要让动效盖过表单和任务流
- **Webfolio**：参考真实行业页面如何安排品牌和内容；Coss 更适合产品内部的可操作界面

## 备注

- 仓库 `cosscom/ui`：MIT、TypeScript，约 10.9k ★ / 575 forks；最近推送为 **2026-11-19**，故标记「活跃」。官方 Changelog 最新可见条目为 2026-10-20，更新涉及 registry 依赖与迁移提示，说明它确实在处理组件演进，不只是堆文档。
- 官方自述它会逐步被 Cal.com 采用；这意味着它有真实生产使用的方向，但不等于每个组件都已被大规模生产验证。引入前仍要按自己场景测。
- 这里的 COSS 是 Commercial Open Source Software 的项目理念；组件仓库本身许可证是 MIT。
