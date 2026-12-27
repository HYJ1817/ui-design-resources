---
tags:
  - 动效
  - 组件
  - npm
  - 开发辅助
独特价值: "任意两个图标（跨库、跨网格、描边↔填充）都能直接 morph 成对方，旋转/缩放由闭式 2D Procrustes 对齐解出，不需要手工配对齐或写 keyframes"
维护状态: "活跃"
---

# morphicons

> 让任意一个 SVG 图标变成另一个，带弹簧物理。菜单变叉、太阳变月亮、描边变填充，跨图标库也成立，零依赖。

- **站点 / Playground**：https://www.morphicons.com/
- **文档**：https://www.morphicons.com/docs ｜ LLM 全文版：https://www.morphicons.com/llms-full.txt
- **仓库**：https://github.com/guillermolg00/morphicons
- **包名**：`morphicons`，最新 v2.0.2（2026-10-24），MIT
- **体积**：框架绑定 gzip 约 10 KB，运行时依赖 0；核心仓库描述写 ~7 KB
- **绑定**：React / Vue / Svelte 5 / React Native / Astro / Web Component / 原生 DOM

## 它解决的是什么

两个图标的绕不过去的问题：`path` 的节点数、起点、方向完全不同，直接插值就是一团乱麻。业界做法一般是手工挑一对「形状对得上」的图标，或者干脆淡入淡出糊过去。

morphicons 的做法是**解数学**：把两个形状之间最优的旋转、缩放、平移用闭式解（2D Procrustes 对齐）算出来，在旋转下能重合的图形就真的转过去，填充图标按填充形状处理。所以「Lucide 的菜单」能平滑变成「Tabler 的叉」——跨库、跨网格都行，靠的是 `fitIcon` 把描边图标重新映射到 24 网格。

图标被当作**数据**吃进去，不是组件：Lucide 的 `IconNode` 格式，或者一个 `d` 字符串。这条很关键，决定了它不用为每个图标库写适配层。

## API 速览

```tsx
import { MorphIcon } from "morphicons/react";
import { Menu, X } from "lucide"; // 注意：数据包，不是 lucide-react 的组件

<MorphIcon icon={open ? X : Menu} />
```

- **三种模式**：非受控（给 `icon`）、受控（`from` / `to` / `progress`）、命令式（`morphTo` / `set`）
- **参数**：`size`、`color`、`strokeWidth`、`absoluteStrokeWidth`、`label`、`spring`（`snappy` 默认 / `smooth` / `bouncy` / 自定义 `{stiffness, damping}`）、`reducedMotion`（默认 `never`，可设 `user`）
- **工具**：`fitIcon(icon, viewBox)` 跨网格重映射、`svgToIcon(markup)` 把 SVG 字符串/Iconify body 转成图标数据
- **原生**：`createMorph(pathEl, icon, opts)` 返回 `morphTo` / `set` / `seek` / `destroy`；所有实例共享**同一个** `requestAnimationFrame`
- **填充图标**：首次使用时按需拉一个 ~5.4 KB gzip 的 region 块，或用 `toRegion()` 在构建期预计算、`setRegionLoader()` 打包进主 bundle

## 应用场景

### 1. 展开 / 收起类开关（最正的用法）

菜单 ↔ 叉、加号 ↔ 减号、播放 ↔ 暂停、展开 ↔ 折叠。这类交互的本质是**同一个控件换了状态**，用两个图标交叉淡入淡出会让人觉得「换了东西」，用形变才是在说「它变了」。

参数：频繁点击的控件用 `snappy`（默认），一次性的引导动画用 `bouncy`，页面级的大图标用 `smooth`。开关类控件别用 `bouncy`——弹两下会显得不严肃。

### 2. 亮 / 暗主题切换

太阳 ↔ 月亮的形变是这类库里最讨巧的一对，视觉叙事完整。建议配 300–400ms 的 `smooth`，跟主题色过渡同时开始但稍长一点结束。

### 3. Tab 与分段控件的选中态

图标位置不动、只变形，配 `layout` 动画做指示条滑动，整套过渡会看起来像一个东西在移动，而不是三个东西在切换。

### 4. 状态反馈：收藏、下载、付款成功

- 空心星 ↔ 实心星（描边 ↔ 填充，正好是它的强项）
- 下载箭头 ↔ 对勾
- 加购 ↔ 已加入

关键是**同一对**图标反复使用，形成肌肉记忆；每次换一对，用户就认不出来了。

### 5. 图标库迁移期的过渡

旧版用 Lucide，新版换 Tabler，期间两套并存很丑。它的跨库 morph 能让「同一功能的新旧图标」平滑过渡，至少在动效层抹平断层。

### 6. 营销页的小惊喜

hover 时让一个图形长成另一个（Showcase 里有 mask / canvas 适配器的例子）。适合用在作品集、产品首页的某个角落，**一处就够**。

## 坑与前提

- **图标必须是数据**：`lucide` 而不是 `lucide-react`。组件库只导出组件时，要么换数据包，要么用 `svgToIcon` 把导出的 SVG 转回来
- **跨库要挑形近的**：morph 不等于万能变形，节点结构差太远的两个形状（比如一个齿轮 → 一个房子）中途会扭曲得难看。挑「轮廓拓扑接近」的一对
- **填充图标有额外载荷**：默认按需拉 5.4 KB 的 region chunk，首帧会慢一拍；长期用 `toRegion()` 在构建期算好
- **无障碍要跟上**：`reducedMotion: "user"` 尊重系统「减弱动态效果」，同时配套 `aria-expanded` 之类的状态，别让动效替代语义
- **同屏数量**：共享 rAF 已经很省，但十几个图标同时 morph 仍然会掉帧，一次让 1–3 个动就够
- **别用它替代交互反馈**：形状变化传达的是「状态翻转」，不是「已保存」

## 什么时候别用

- 只是 hover 变色 / 变大小——CSS 就够，引库是杀鸡用牛刀
- 图标语义本来就不同（比如导航里的不同入口），强行 morph 会让人误以为它们是一类东西
- 需要严格 60fps 的列表滚动里做装饰性动效

## 落地清单

1. 先列「状态对」，每对写清语义（开/关、亮/暗、收/藏），不为好看而配
2. 统一 spring 档位：开关类 `snappy`、主题切换 `smooth`、引导 `bouncy`
3. 全局设 `reducedMotion: "user"`
4. 图标从数据包引，别从组件包引
5. 同屏同时动的图标不超过 3 个
6. 用 `label` 或 `aria-expanded` 保证语义不依赖动效

## 和另外两个的分工

- **IconMCP** 供形体：6248 个同源图标，outline / solid 两态
- **hairline** 供「是什么」：大面积的等距线描插图
- **morphicons** 供「怎么变」：状态之间的那一下运动

三者叠起来正好是一条完整的图形语言链路：静态形体 → 场景插画 → 转换动效。morphicons 的描边↔填充能力，恰好对上 IconMCP 那套同字形的两态——想要「选中时从线变实」，这里是最省事的一条路。

## 备注

- 三个月从 0 涨到 3192 星，仓库 2026-11-14 还有推送，v2.0.2 发布于 2026-10-24，属于快速迭代期，用前锁版本
- 站点写「with a framework binding 10 KB」，仓库描述写「~7 KB gzip」，差的是绑定层，注意按你用的框架估体积
- 作者 guillermolg，MIT，demo 图标版权归各自作者，商用前看一眼 credits
