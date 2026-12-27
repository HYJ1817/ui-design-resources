---
tags:
  - 插画
  - 动效
  - 组件
  - npm
独特价值: "33 个等距线描图形 + /hairline-create skill，能按自家 logo 或行业隐喻画出同族的新图形"
维护状态: "活跃放缓"
---

# hairline

> 33 个等距（isometric）线描图形，跟着指针动一下的那种。纯 SVG、零依赖、ESM，React 和原生 DOM 都能用。

- **图库**：https://hairline.lucasmarkes.com/figures
- **主页**：https://hairline.lucasmarkes.com/
- **版本**：0.5.1，作者 Lucas Marques，MIT
- **包名**：`@lucasmarkes/hairline`

## 安装

```sh
npm i @lucasmarkes/hairline
# 走 shadcn 的话
npx shadcn@latest add https://hairline.lucasmarkes.com/r/hairline.json
```

## 用法

```tsx
// React：每个图形是一个 <div>，接受五个统一参数 + 任意 div 属性，ref 也能透传
import { Terrain, Phone, Laptop, Terminal, Vault } from "@lucasmarkes/hairline/react";

<Terrain size={220} />
```

原生：同名小写函数（`terrain()`、`phone()`…），直接返回 DOM 节点，不依赖任何框架。

## 备注

- npm 上 6 个版本全集中在 2026-10-01 ~ 10-14 发完，之后没有新发布；0.x 早期个人项目，写进正式项目前先在 lockfile 里锁版本，并留意 API 是否会改

## 分架

| 架位 | 数量 | 图形 |
| --- | --- | --- |
| Interfaces | 1 | Exploded |
| Data | 3 | Terrain、Phosphor、Riffle |
| Machines | 3 | Slow、Turntable、Elevator |
| Devices | 3 | Keyboard、Phone、Laptop |
| Coding | 6 | Terminal、Cabinet、Branches、Format、Rebuild、Stack |
| Security | 3 | Vault、Lockers、Padlock |
| Connectivity | 6 | Patch、Dish、Router、Hub、Relay、Settle |
| Empty | 8 | Loupe、Sieve、Rail、Plug、Query、Drawer、Basket、Plot |
| Marks | 3 | 用 skill 照公司标识画的（Vercel 等） |

## 重点在它带的那把刀

自带 `/hairline-create` skill——33 个只是示范，真正值钱的是「按你家的 logo / 你的隐喻画一个出来」。Marks 那三个就是照着企业标识画的成品。

API 全文在 https://hairline.lucasmarkes.com/llms.txt ，要写代码直接把这份喂给 agent 就行。

## 应用场景

下面的尺寸和数量是**经验区间**，不是规范。这套图形最吃「留白比例」——判断标准始终是它有没有抢过标题的重量，而不是某个具体像素。

### 1. 落地页首屏的「衬图」

最省力的位置：标题右边或下面一片留白里放一个等距线描，中空、通透，不会跟文案抢注意力。毛玻璃卡片、渐变插画那套已经腻了，线描是现在最不容易翻车的方向。

尺寸没有标准值，粗略的舒服区间是：桌面端 240–320，移动端 160–220。超过这个量级它就从「配图」变成「装饰画」，页面反而显空——但如果是满屏留白的极简站，放大反而是对的。

### 2. 能力卡片 / 产品模块图

它的分架本来就是按产品语义切的，直接对号入座：

- 开发工具、CI/CD、命令行产品 → Coding 那 6 个（Terminal、Branches、Rebuild、Stack 尤其准）
- 跨端、设备同步 → Devices（Keyboard、Phone、Laptop）
- 存储、权限、密钥 → Security（Vault、Lockers、Padlock）
- 网络、节点、同步协议 → Connectivity（Router、Hub、Relay、Patch）
- 数据管道、可视化 → Data（Terrain 是等高线式的信息地形，Phosphor/Riffle 是数据流动）

一个模块图 + 一个 40 字说明，比堆三个功能点更像产品。

### 3. 空状态与失败页

`Empty` 那一整架 8 个就是为这个准备的：Loupe（搜不到）、Query（查无结果）、Basket（购物车空）、Drawer（没有归档）、Plot（还没有数据）、Sieve（筛完是空的）、Plug（没连上）、Rail（没内容轨道）。

空状态的稳妥写法是「一个线描 + 一句人话 + 一个主按钮」，不要插画风的大图，那会把「还没开始」渲染成「出事了」。

### 4. 文档、教程、Changelog 的配图

截图会过时，线描不会。写技术文档时每个章节放一个，读者对「这一段讲什么」有空间记忆。而且 MIT + 零依赖，扔进 mdbook / VitePress 里不增加任何负担。

### 5. 用 `/hairline-create` 画自己的隐喻

这是它跟普通插画库的分水岭。你有自己的一套业务黑话——比如「合成菌群」「根际」「发酵罐」——库里的 33 个覆盖不到，但 skill 能按你给的隐喻画：

> 画一个等距线描的锥形瓶，瓶里是分层培养物，有一条虚线表示取样路径，线条粗细和 Terrain 一致

产出的图形和现成那 33 个同族，风格不打架。这条路径对做垂直行业产品的人最值钱。

### 6. 描边动画与微交互

线描天然适合 `stroke-dashoffset` 的手绘入场：滚动到视口时线自己「画出来」，一两秒，成本极低，观感比 fade-in 高级一档。等距图形尤其适合缓慢旋转（Turntable 那类本来就是转的），做成循环几乎看不出接缝。

## 和 IconMCP 怎么分工

一套页面里两种语言，别让它们互相串味：

- **hairline 管「是什么」**：模块、能力、空状态、章节插图——面积大、一眼扫过、允许慢
- **IconMCP 管「点哪里」**：按钮、Tab、开关、列表项——面积小、需要精确辨认、必须一瞬间

比例上大致一个线描配十个小图标，页面就有呼吸也有秩序。这个 1:10 是经验值，做信息密集的后台可以更悬殊（甚至完全不用线描），做品牌站可以更接近 1:3。

## 什么时候别用它

- **需要情绪的地方**：它冷静、理性、几乎无表情。做消费级、儿童、情感类产品会显得像工程文档
- **小尺寸**：一般到 64px 以下，等距线描的细节就开始糊成灰块，这个尺寸该换小图标；但只当纹理/背景用的话，更小也成立
- **同一视野里堆太多**：等距线描气质强，同一屏两三个以上会互相抢；长页面按区块分散则不限，只要不同时进入视野
- **品牌吉祥物 / 角色**：它给你的是物件，不是人格

## 落地清单（默认起点，按项目改）

1. 颜色走 `currentColor`，深色模式靠外层，不要改 SVG 内部
2. 同一页面统一尺寸档位（比如都取 240），别每处随手一个值
3. 一屏最多一个「主角级」图形，其余降级或省略
4. 配合 `IntersectionObserver` 做描边入场，别用无限循环转圈
5. 要新图形先用 skill 生成，别去别的库借——风格断层比缺图更难看
