---
tags:
  - 风格
  - 提示词
  - 设计系统
  - 在线
独特价值: "每个风格都给可复制的 Agent Prompt 和 design.md（含色板 token 职责、type scale、组件配方），是全 151 套里唯一能直接喂给编码 agent 的形态"
维护状态: "活跃"
---

# StyleKit

> 151 种网页与 UI 设计风格的「规则书」：每个风格不只给你配色，还给可复制的 AI 提示词、design.md 文档、Tailwind 约束和组件配方——专门用来喂给 ChatGPT / Claude / Cursor / v0，治 AI 生成的那种廉价感。

- **风格库**：https://www.stylekit.top/zh/styles
- **仓库**：https://github.com/AnxForever/stylekit （TypeScript，MIT，830★，2026-11 仍在活跃推送）
- **版本**：v0.18.0
- **规模**：151 种 = 133 视觉风格 + 18 布局模式
- **维护**：AnxForever，全站中文

## 站点地图（别只逛 styles）

| 路径 | 内容 |
| --- | --- |
| `/zh/styles` | 风格库，按场景 / 标签 / 类型筛选 |
| `/zh/animations` | 动效库 |
| `/zh/templates` | 整站模板 |
| `/zh/resources` | 资源库 |
| `/zh/recipes` | 配方（具体场景的搭法） |
| `/zh/kit` | Kit Builder 工具箱：跨类型收风格/动效/字体，导出设计包 ZIP |
| `/zh/collections` | 主题合集 |
| `/zh/prompt-sites` | 提示词站对比 |
| `/zh/learn` `/zh/guide` | 前端基础与使用指南 |

场景分类共 9 个：SaaS / B2B、Dashboard、后台管理、作品集、博客内容、编辑杂志、文档知识库、电商零售、品牌营销、创意表达。

## 单个风格页给什么（以 Apple 风格为例）

1. **定位**：一句话气质 + 适合场景 + 设计重点 + 注意事项（「大量留白，让内容呼吸」「禁止使用过多颜色」）
2. **配色方案**：Primary / Secondary / Accent ×4，每个色给 hex + token 名 + 职责说明（这个色用在哪、一屏最多几处）
3. **Typography**：字体栈（含系统替代）、字重、字号、行高、字距，以及完整 type scale 表（display / heading-lg / heading / subheading / body … 每级的 token）
4. **Spacing & Layout**：间距刻度、栅格
5. **Components**：按钮、卡片、输入框的具体构造规则
6. **Agent Prompt Guide**：可复制的实现提示词
7. **design.md**：一份完整设计文档，支持预览 / 复制 / 下载，站点明说「直接交给 Claude Code 或 Codex」
8. **Showcase**：实时预览的整页效果，先看再抄

## 应用场景

下面几条偏「默认起点」，不是规范——做刻意的混搭风、复古拼贴，或者品牌本身语言冲突时，这些建议都可以推翻。

### 1. 给 AI 定视觉基调（最值钱的用法）

AI 写前端翻车从来不是能力问题，是没约束：默认紫蓝渐变、默认 `rounded-2xl`、默认三栏卡片的 SaaS 味模板。StyleKit 解决的是这一层——选一个风格，把 design.md 或那段 Agent Prompt 塞进 `CLAUDE.md` / `AGENTS.md` / 项目根目录的 `design.md`，之后每一轮生成都被这套 token 和规则钳住。

提示词里要显式锁死的东西：色板与职责、字号阶梯、圆角数值、阴影配方、允许的动效时长与曲线。少了这几项，agent 会自己发明一套。

### 2. 新项目选视觉方向（15 分钟出结论）

按场景筛，比刷 Dribbble / Mobbin 强的地方是它按「你这站是什么」分类，不是按好看程度：

- 做 B2B 工具 → Corporate Clean、Dashboard 类、Notion Style
- 做作品集 → Minimalist Flat、Editorial、Neo-Brutalist
- 做品牌营销页 → Modern Gradient、Bauhaus、Art Deco、Memphis
- 做文档站 → Notion Style、Apple Style 的留白比例
- 做小众调性 → Vaporwave、Y2K、Pixel Art、Retro Vintage

先在这 9 个场景里锁 2 个候选，再去 Showcase 看整页，最后才动手。顺序反了就会做成「我觉得这个卡片好看」的拼贴。

### 3. 设计 token 落地

每套风格都带 token 名，可以直接对成 CSS 变量 / Tailwind theme / Figma variables。对比着看十几套之后，你会对「一屏允许几个强调色」「标题字号该是正文的几倍」「圆角用几个档位」形成肌肉记忆——这比记住某个具体色值有用得多。

### 4. Kit Builder 做「主风格 + 点缀」

`/zh/kit` 是它的组合层：边逛边点「+ Kit」收集风格、动效、字体，工作台按类型分组、每项可写备注，一键导出设计包 ZIP，里面有

- 多风格智能合成的**单份** AI 提示词（主风格 + 点缀，不是把几套拼在一起）
- 统一设计规范
- 每风格一份 Figma tokens + Tailwind 预设
- 动效代码、字体引入片段

一个项目只用一套风格常常太素，这套机制是「怎么加一点第二语言又不脏」的正解。

### 5. 当验收清单用

组件配方写得很具体（按钮几种状态、卡片内边距、输入框圆角），做完页面逐项对一遍，能抓出八成「说不上哪儿怪」的问题。它给的是规范，不是可 `npm i` 的组件库——这点别搞混。

### 6. 中文语境下的排版判断

全站中文，讲的是中文正文该 15px 还是 16px、行高 1.7 还是 1.5、字距什么时候要负值。做中文产品时，这一层比看英文站准得多。

## 什么时候别用它

- **直接照抄整页**：151 套被看过很多遍，抄出来就是模板味，抄 token 和规则，别抄版式
- **一页混三种以上风格**：它的 Kit Builder 也只建议主 + 点缀两种语言
- **当组件库**：没有安装包，没有 API，是规范与提示词
- **需要原创品牌识别**：先有自己的 logo / 视觉母题，再来借它的约束收边

## 落地清单

1. 先定场景（这站是干什么的），再筛风格，最后看 Showcase
2. 抄 token 不抄页面：色板、字号阶梯、间距刻度、圆角档位
3. 一份提示词只挂一个主风格，点缀最多一个
4. 把 design.md 落到仓库里（`CLAUDE.md` / `AGENTS.md` 引用它），别只存在浏览器书签里
5. 交付前用 Components 配方逐项对一遍状态

## 备注

- 站内自述 151，GitHub 描述写 149，数字会随版本飘，以站内为准
- 有「支持维护」的赞助入口，基础库本身 MIT 开源免费
- 首页常驻更新日志，风格和功能推得挺勤，值得隔一阵回来看 v 号
