# Swartz App 配色候选

记录日期：2026-11-27。Swartz App 已采用 T0-03「Red and Lively」作为浅色外壳配色。T0、T1 保留原候选顺序，便于对照。

试验对象是 Swartz App。按 T0 顺序逐项应用到真实 App 界面，再试 T1；保持布局、字体和内容稳定，通过界面效果比较。每次完成一组，等待用户反馈后再切换下一组。官网不属于本次试验范围。

## 来源

- V：[Visme — 50 Gorgeous Color Schemes From Award-Winning Websites](https://visme.co/blog/website-color-schemes/)。
- D：[Design Shack — 60+ Best Website Color Schemes for 2025](https://designshack.net/articles/trends/best-website-color-schemes/)。

编号保留用户引用时的文章序号；以标题和来源共同定位，避免不同文章的重复编号造成混淆。

## T0

| 试验编号 | 原文编号 | 标题 | 来源 | 状态 |
| --- | --- | --- | --- | --- |
| T0-01 | 31 | Bright Pink and Pastels | V | 首轮试配，待用户评价 |
| T0-02 | 24 | Clean and Modern | V | 已试，保留作对照 |
| T0-03 | 13 | Red and Lively | V | 已采用 App 外壳，hover 和其他组件配色待调 |
| T0-04 | 31 | Pittori di Cinema | D | 待试 |

## T1

| 试验编号 | 原文编号 | 标题 | 来源 | 状态 |
| --- | --- | --- | --- | --- |
| T1-01 | 43 | Sheerlink by RTX | D | 待试 |
| T1-02 | 38 | Cowboy Bike | D | 待试 |
| T1-03 | 36 | Jean-Baptiste Kaloya Portfolio | D | 待试 |
| T1-04 | 26 | Youthful and Fun | V | 待试 |
| T1-05 | 6 | Mechanical and Floaty | V | 待试 |
| T1-06 | 8 | Gradient Pop | V | 待试 |
| T1-07 | 14 | Artsy and Creative | V | 待试 |
| T1-08 | 18 | Texturized and Dynamic | V | 待试 |
| T1-09 | 20 | Vivid and Sharp | V | 待试 |

## T0-01：Bright Pink and Pastels

[原图（含色号）](https://visme.co/blog/wp-content/uploads/2016/09/website31.jpg)。色号已从原图核对。

| 原图颜色 | App 首轮分配 |
| --- | --- |
| `#A1C3D1` | 交互悬停底色 |
| `#B39BC8` | 侧边栏及部分边界 |
| `#F0EBF4` | 主内容区、弹出面板 |
| `#F172A1` | 选中项、按钮悬停 |
| `#E64398` | 顶栏、主导航栏、主要操作 |

正文使用补充的深色 `#221727`，并为辅助文字、边框及卡片补充同方向色阶。这些是 App 的实现适配，不是原图列出的色号。

首轮修改入口：`app/src/app/design-tokens.css` 的浅色语义令牌。深色模式尚未应用此候选。是否保留及下一轮调整，以用户对真实 App 的评价为准。

## T0-02 · Clean and Modern

在资料库展开两级导航时，书本图标标出当前模块，列表里的「All books」标出当前视图。参考 Slack 桌面主题的用色方式，让两个位置可以同时辨认。[Slack 四套主题对照图](https://slack.design/wp-content/uploads/sites/8/2023/10/image-11.png) · [Visme 原色卡](https://visme.co/blog/wp-content/uploads/2016/09/website24.jpg)

| 组件 | Swartz 浅色模式实配 |
| --- | --- |
| 顶栏、左侧图标栏 | 深青 `#205957` 连成外框，普通图标用浅青 `#DEF2F1` |
| 一级导航当前模块 | 较亮的青色 `#337673` 衬白色实心图标 |
| 二级导航 | 列表底 `#DEF2F1`，当前行 `#2B7A78` 配近白文字 `#FEFFFF` |
| 内容区、输入框与发送 | 内容底 `#FEFFFF`，正文 `#17252A`，白色输入框，可用发送按钮 `#2B7A78` |

浏览器实测覆盖资料库空状态和两级导航。后续配色沿用这一页比较，长列表效果待验证。

## T0-03 · Red and Lively

顶栏和左侧图标栏共用酒红色 `#5D001E`，一级导航用亮粉色 `#EE4C7C` 标出当前模块。二级列表以暖灰色 `#E3E2DF` 为底，当前行使用覆盆子红 `#9A1750` 配白字。此轮采用范围为 App 外壳。悬停态（hover）和其他组件的配色留待下一轮调整。[配色原图](https://visme.co/blog/wp-content/uploads/2016/09/website13.jpg) · [实现提交](https://github.com/lilhammerfun/swartz/commit/9e34d89)
