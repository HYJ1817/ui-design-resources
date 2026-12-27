---
tags:
  - 组件
  - 在线
  - React
  - WebGL2
独特价值: "把按钮、菜单、滑块等交互控件做成实时 WebGL2 折射玻璃，并以可复制源码交付；玻璃效果与真实 DOM 内容、表单及组件行为并存"
维护状态: "未知"
---

# Liquid Glass UI

> 面向 React 的液态玻璃交互组件集：以 WebGL2 绘制折射玻璃和弹簧形变，DOM 仍承载文字与交互；组件源码可复制到自己的项目中。

- **文档与在线演示**：<https://liquidglass.onemorethink.dev/docs>
- **安装说明**：<https://liquidglass.onemorethink.dev/docs/installation>
- **仓库**：<https://github.com/bilalgursen/liquid-glass>
- **许可证**：MIT（仓库明确标注；使用前仍应核对当前版本 LICENSE）
- **技术形态**：React 组件 + WebGL2；不是传统 npm 全家桶，主要通过 shadcn registry 或复制源码接入
- **文档标注前提**：React 19、Tailwind CSS v4、`@/` 指向源码目录的 import alias
- **检查日期**：2026-12-11

## 它提供什么

每个控件围绕一种主要动作设计，效果不只是静态 blur：玻璃边缘会折射背后的内容，按钮、选择态或拖动把手会随交互产生形变。DOM 仍是自己的页面内容，因此路由、布局和样式体系可以继续使用。

| 交互类别 | 代表组件 | 适合解决的问题 |
| --- | --- | --- |
| 操作与反馈 | `GlassButton`、`GlassActionButton`、`GlassButtonGroup`、`GlassSlideToConfirm` | 主要操作、异步状态、工具栏和需要用户明确确认的动作 |
| 选择与输入 | `GlassTabs`、`GlassSelect`、`GlassSearch`、`GlassInput`、`RangeSlider`、`Switch`、`Checkbox`、`GlassDateReel` | 导航切换、过滤、表单与日期时间输入 |
| 浮层与内容容器 | `GlassCard`、`GlassBadge`、`GlassPopover`、`GlassDropdownMenu`、`GlassMenu`、`GlassDialog`、`GlassAccordion`、`GlassToaster` | 卡片、状态标记、菜单、弹窗、折叠内容和通知 |
| 页面级动效 | `sweepPage` | 操作完成后在前后页面间做整页转场 |

仓库还提供 `GlassLens`、`GlassPopup` 等可用于自定义控件的部分。以各组件当前文档页为准，组件清单和 API 可能继续变化。

## 安装与接入

通过 shadcn registry 安装：

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/liquid-glass.json
```

也可以从仓库复制 `src/components/liquid-glass/` 到项目的 `components/liquid-glass/`。它不走“安装一个统一 npm 包、全部从远端更新”的模式；源码进入项目后由项目自行维护。

```tsx
import { GlassButton } from '@/components/liquid-glass'

export function Hero() {
  return (
    <GlassButton material="tinted" className="bg-sky-500 text-white">
      Get started
    </GlassButton>
  )
}
```

Next.js 组件文件已标注 `"use client"`，文档称可从 Server Component 正常导入。改造前先检查现有 Tailwind 版本、别名和组件 API，按需安装，不要一次性全量引入。

> [!warning] 核对组件级依赖
> 安装页概述为“不需要额外依赖”，但仓库 README 又为部分组件列出 `@ui-sdk/core`、`@ui-sdk/react` 依赖。应以准备安装的具体组件页面、registry 条目和项目构建结果为准，不能把“整体安装简单”理解成每个组件都零依赖。

## 应用场景

### 1. 移动端 Web 的关键操作控件

将玻璃效果放在播放、发送、确认等少数高频动作上，页面其他区域保持清晰、稳定。这样玻璃能形成视觉焦点，而不至于压住内容。若 WebView 的 WebGL2、滚动或触控表现不稳定，应切回普通 CSS 控件，不要让装饰成为操作门槛。

### 2. 有明确状态变化的表单与菜单

Tabs、Select、Switch、Search、Popover 等组件适合把“当前选择、展开位置、输入反馈”做得更有连续感。先确认键盘操作、焦点管理、ARIA 和表单值行为满足项目要求；若项目已有稳定组件体系，优先只替换视觉层或单个边界清晰的控件。

### 3. 需要谨慎确认的高影响动作

`GlassSlideToConfirm` 可以用于删除、发送或发布前的明确确认，但滑动本身不能取代权限校验、二次确认策略或后端幂等。误触成本低、用户需要快速连续操作的场景，滑动反而可能增加操作负担。

### 4. 短时、低频的页面转场

`sweepPage` 可用于任务完成、步骤切换等有语义的节点。若页面频繁导航、用户需要快速扫读，整页转场会拖慢感知速度；同时提供尊重系统减少动态效果偏好的路径。

## 什么时候别用

- **不是 React 19 + Tailwind v4 项目**：官方安装前提不匹配时，不要假设直接复制即可运行。
- **把它当原生 iOS Liquid Glass**：这是 Web 技术实现，不能替代 UIKit/SwiftUI 原生材质 API，也不能直接给原生 App 换皮。
- **整页、所有控件都加玻璃**：高密度玻璃会降低层级和文字可读性；把效果留给有语义的焦点与状态变化。
- **目标环境无法稳定使用 WebGL2**：文档说明不支持 WebGL2 或首帧前会显示 CSS 外观，但这不代表所有设备上的视觉一致性、功耗和帧率都已被保证。应在真实目标设备上测试并准备普通 CSS 降级。
- **无障碍与表单行为未经验证**：漂亮的折射效果不等于焦点、键盘、屏幕阅读器、验证错误和触控反馈都正确。
- **不愿维护复制到项目里的源码**：上游更新不会自动替换本地文件；需要自己追踪变更并处理冲突。

## 落地清单

1. 先做一个单独页面或单个控件 PoC，确认 WebGL2 在目标浏览器/WebView 可用。
2. 对照当前组件页和 registry，核实该组件所需依赖、props、键盘行为与安装命令。
3. 保留清晰的 CSS 基础外观；测试 WebGL2 不可用、首帧未完成、减少动态效果等路径。
4. 在真机上检查滚动叠层、触控、帧率、发热与耗电；这些必须由目标设备实测，不能只凭桌面演示推断。
5. 验收文字对比度、焦点可见、键盘导航、表单提交和错误反馈；对高影响动作另测误触与取消路径。
6. 控制玻璃组件数量，使用项目自己的背景、色彩与间距，不照搬演示页。
7. 记录复制的上游版本或 commit，并在升级时逐项比对本地改动。

## 备注

- 文档介绍称效果由 WebGL2 绘制；多数组件共享页面中的绘制机制，Slider、Switch、Checkbox 等文档另提到各自 renderer。页面同时称动画静止时会停止渲染循环、减少动态效果时弹簧静止；这些是项目说明，性能与无障碍表现仍须在实际目标环境复测。
- 仓库 README 标注 MIT，并称源码可直接复制；注意其与安装页的依赖说明存在需要按组件核对的口径差异，见上方提示。
- 本次确认了介绍、安装页和仓库 README；没有完成逐个组件的 API/依赖审计，也未在具体项目或真机运行，因此维护状态记为“未知”，不对性能或生产适用性作背书。
