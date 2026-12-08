# MiniMax M4 一次生成可交互 3D 磁带机 KASET TP-01

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/minimax-m4-kaset-tp-01-tape

作者用 MiniMax M4 一次生成纯 HTML 单文件，做出可交互的 3D 便携磁带机，不依赖外部图片、字体或模型。

| | |
|---|---|
| Model | [MiniMax M4](../README.md) |
| Category | [3D objects](https://www.evalcases.com/categories/object-3d) |
| Tags | One-shot, WebGL / WebGPU |
| Author | [@op7418](https://x.com/op7418) |
| Original post | 40k views · 265 likes · 27 reposts · 46 replies (as of 2026-12-07) |

## Prompt

```text
做一个独立的 HTML 文件，用原生 WebGL2 和手写 GLSL ES 3.00 渲染一台可交互的 3D 磁带随身听。

【硬性约束】
- 只有一个 .html 文件，零依赖：不用 Three.js 或任何库，不加载任何外部图片、字体、模型、CDN。
- 所有几何体在 JavaScript 里程序化生成，所有贴图和屏幕内容在着色器里程序化绘制。
- 双击文件即可在最新版 Chrome 里运行，控制台不能有报错，在普通笔记本上保持 60fps。

【物体设计】
- 一台 1980 年代风格的便携磁带机，设计语言参考 Dieter Rams / Teenage Engineering：克制、几何感强、细节精确。
- 机身是带倒角的圆角矩形板状体，哑光奶白色塑料外壳，配一处橙色点缀色。
- 正面有一扇半透明的磁带仓盖，能看到里面的磁带：两个卷轴、齿孔、磁带在两个卷轴上的厚度不同。
- 机身侧面有一排实体按键（播放、停止、快进、倒带、弹出），顶部有一个带刻度的金属音量旋钮。
- 正面有一小块单色点阵屏，显示曲目编号、播放时间和一条跳动的电平条。
- 机身上有丝印小字标签（品牌名、型号、STEREO、DOLBY NR 等），用 Canvas 2D 光栅化成一张纹理即可。

【渲染】
- 逐像素 PBR 风格着色：塑料、拉丝金属、半透明仓盖三种材质要有明显区别。
- 程序化生成的摄影棚环境光（柔光箱反射），不使用环境贴图文件。
- 屏幕内容在片元着色器里用有符号距离场逐像素绘制，带轻微的像素格栅和辉光。
- 地面有柔和的接触阴影，背景是带细网格线的浅色设计稿风格。

【交互】
- 鼠标拖拽旋转机身，滚轮缩放，带惯性和阻尼；松手后缓慢回正到一个好看的默认角度。
- 用射线拾取实现点击：按键点下去有下沉动画，音量旋钮可以拖动旋转。
- 按播放后两个卷轴开始转动，转速随磁带厚度变化（一边变厚一边变薄），屏幕计时开始走，电平条跳动。
- 快进和倒带时卷轴明显加速；弹出时仓盖带阻尼弹开，可以看到磁带升起。
- 用 Web Audio API 合成按键的机械咔哒声和一段简单的循环旋律，播放时带轻微的磁带底噪和抖晃。
```

## Output

[![MiniMax M4 一次生成可交互 3D 磁带机 KASET TP-01 — play on EvalCases](https://files.evalcases.com/cases/minimax-m4-kaset-tp-01-tape/x-image-70a88fd5113c.jpg)](https://www.evalcases.com/cases/minimax-m4-kaset-tp-01-tape)

▶ [Watch on EvalCases](https://www.evalcases.com/cases/minimax-m4-kaset-tp-01-tape) · [Video file](https://files.evalcases.com/cases/minimax-m4-kaset-tp-01-tape/x-video-0cbf85d3b95d.mp4)

---
[Original post](https://x.com/op7418/status/2128547768339996894) by @op7418 · added to EvalCases on 2026-12-04 · [View on evalcases.com](https://www.evalcases.com/cases/minimax-m4-kaset-tp-01-tape)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-minimax-m4-cases/issues/new)._
