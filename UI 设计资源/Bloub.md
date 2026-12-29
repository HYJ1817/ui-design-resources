---
tags:
  - 组件
  - 动画
  - npm
  - WebGL2
  - AI-Agent
独特价值: "给 AI agent 的有状态动画头像：6 个活动状态自动循环，10 个一次性手势，4 种材质（含可梳毛的毛绒），状态切换自带过渡，还能用纯引擎脱离 DOM 按时间采样任意帧"
维护状态: "活跃"
---

# Bloub

> 给 AI agent 用的动画头像。选一个形状、颜色、材质和表情，把 state 接到 agent 的当前活动上，头像就会用呼吸、抬头、扫视、说话脉冲来表现它在听、在想、在说。

- **站点**：https://bloub.meowsora.com/
- **文档**：https://bloub.meowsora.com/docs/ ｜ 中文版：https://bloub.meowsora.com/zh/docs/
- **Playground**：https://bloub.meowsora.com/playground/
- **仓库**：https://github.com/meowsora/bloub
- **包**：`@meowsora/bloub-core`（原生）、`@meowsora/bloub-react`、`@meowsora/bloub-vue`、`@meowsora/bloub-svelte`、`@meowsora/bloub-solid`
- **版本**：3.0.1（2026-12-28），MIT
- **渲染**：WebGL 2 canvas
- **框架要求**：React ^19、Vue ^3.5.2、Svelte ^5.56.4、Solid ^2.0 与 `@solidjs/web` ^2.0

## 它到底给什么

- **14 个形状**：circle、triangle、diamond、squircle、capsule、hexagon、pebble、cloud、droplet、ghost、spark、pentagon、octopus、flower
- **11 个颜色预设**：ink、brown、red、orange、amber、green、turquoise、blue、purple、pink、gray，也可传 hex；ink 会随主题从黑翻白
- **4 种材质**：flat（纯色）、plush（毛绒，纤维随尺寸变化，可拖动梳毛、按压留坑）、sticker（白色模切边、移动反光和卷角）、matrix（深色点阵屏，小眼睛会融进连续形状）
- **9 个表情**：natural、focus、curious、unsure、smile、surprise、concern、firm、drowsy；每个表情的静息眼神不同，手势时长也随表情变
- **6 个状态**：idle 7.6s（呼吸、眨眼、张望，唯一支持指针跟随）、listen 4.8s（前倾）、think 5.6s（先抬头再带动身体）、work 3.2s（扫视行）、speak 5.2s（随音量脉冲）、sleep 4.4s（闭眼、忽略手势）
- **10 个手势**：nod 0.62s、shake 0.96s、tilt 1.08s、glance 0.74s、startle 0.7s、hop 0.86s、laugh 1.05s、wink 0.48s、peek 1.46s、stretch 1.96s；glance、peek、shake 可指定 left 或 right
- **视线**：view 预设 auto、center、up、side，或传自定义 yaw、pitch、roll；follow 打开后 idle 状态眼睛跟随指针
- **语音联动**：speak 状态接受 level 0–1 驱动脉冲；speech 传音频时间、重音时间戳和 ended，头像会在重音处点头，跟着播放位置和倍速走
- **自定义**：defineShape、defineColor、defineExpression、defineState、defineAction、defineMaterial 六个 helper，可以只替换其中一项
- **纯引擎**：createEngine 不依赖 DOM 和 WebGL，用自备时钟 sample(now, size) 取任意帧；expressionAt 按显示尺寸预先做光学修正，小尺寸下眼睛不会太细
- **渲染状态**：onRenderStatus 报告 ready、lost、unavailable、error；onMaterialError 报告材质失败

## 应用场景

### 1. AI 聊天与 Agent 面板里的助手头像

把 state 接到 agent 的活动：思考时 think，生成时 work，听语音时 listen，说话时 speak。比三个点 loading 更能让人知道它现在在做什么，而且状态切换自带过渡，不用手写动画。

前提是产品能跑 WebGL 2，也接受一个画布头像的加载成本。界面极简、低端设备多，或者只需要静态标识时，用 SVG 图标更稳。

### 2. 语音对话与通话界面

speak 状态用 level 驱动脉冲，speech 传音频时间和重音时间戳，点头跟着音频走，支持倍速和跳转。还能在句子边界切 expression，比如前半句 concern、后半句 smile。

这是它跟普通 Lottie 头像拉开差距的地方：动作和音频时间轴是绑定的，不用自己排动画。不接语音时，单给 level 也能用。

### 3. 多 Agent 工作台与角色区分

每个 agent 一套 shape、color、material，比如 cloud 加 blue 是主助手，ghost 加 purple 加 sticker 是审核 agent，octopus 加 orange 加 plush 是轻松型助手。材质在首次使用时才加载，首屏只加载 flat，多个头像各自跑时钟。

### 4. 品牌吉祥物、空状态与营销彩蛋

defineShape 可以把轮廓换成品牌形状，defineMaterial 做自己的质感；wink、hop、stretch 适合放在按钮点击、加载完成或 404 页。sticker 材质自带白边和卷角，适合贴纸风格的营销页。

### 5. 桌面宠物与悬浮挂件

follow 打开后，idle 状态下眼睛跟着指针走，再配合 play("glance")、play("peek") 做小动作。适合挂在页面角落的常驻助手。

### 6. 脱离页面的动效采样

createEngine 用任意时钟采样帧数据：body 是 512 个半径的轮廓，eyes 是投影后的点和矩阵。它能在没有 DOM 和 WebGL 的环境里跑，可以用来生成静帧、海报、测试基准，或者自己接 Canvas 2D 和其他渲染器。

## 什么时候别用它

- **没有 WebGL 2 或低端设备**：播放器要求 WebGL 2，不可用时只有 unavailable 回调，没有内置降级图，要自己准备静态头像
- **只要静态头像或图标**：静态用 SVG 更轻，它的价值在状态和动效
- **旧框架版本**：React 19、Vue 3.5.2、Svelte 5.56.4、Solid 2.0 起步，老项目接不进来
- **要稳定的 API**：2026-12-15 建仓库，一周内从 3.0.0-rc.1 发到 3.0.1，接口还在快速变
- **依赖 canvas 和 WebGL 2**：挂载需要浏览器环境，首屏要留占位
- **要写实 3D 或复杂角色**：它是扁平、贴纸、点阵这类图形化风格，不是 3D 角色系统

## 落地清单（默认起点，按项目改）

1. 只装一个框架包，锁死 3.0.1，升级前看 release notes
2. 把 agent 状态映射到 state：idle、listen、think、work、speak、sleep，避免在 think 和 idle 之间频繁抖动
3. 只对 idle 开 follow，其他状态跟指针没有意义
4. 语音用 level 加 speech.accents，别自己用定时器塞手势
5. 监听 onRenderStatus，unavailable 或 error 时换成静态头像或隐藏
6. 一次只触发一个手势，play 会打断上一个；wink 保留当前视线，glance、peek、shake 记得传方向
7. 自定义先用 defineShape 或 defineMaterial 单项替换，确认效果再叠加
8. plush 要梳毛得传 `{ type: "plush", brush: true }`，默认 brush 是 false

## 备注

- 截至 2026-12-29：仓库 448 星、29 fork，2026-12-15 创建，最后推送 2026-12-28；npm 3.0.1 发布于 2026-12-28；MIT；主要贡献者 meow2149（165 次提交），另有 jeremy-prt、NorbertBodziony 等
- 版本号从 3.0.0-rc 起跳，新包没有 1.x 和 2.x 历史
- 文档有官方中文版，API 参考列出每个包的运行时导出和 TypeScript 类型
- flat 在主包里，plush、sticker、matrix 首次使用时才加载
- 默认值：shape circle、color ink、material flat、expression natural、state idle、size 320、theme light
