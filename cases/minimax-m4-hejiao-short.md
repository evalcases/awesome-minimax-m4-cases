# MiniMax M4 实验短片《合焦》

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/minimax-m4-hejiao-short

作者用 MiniMax M4 按一条长提示词生成约 90 秒实验动画《合焦》，画面套在书法风格的相机取景器里，有水墨与对焦框。

| | |
|---|---|
| Model | [MiniMax M4](../README.md) |
| Category | [Animation & video](https://www.evalcases.com/categories/animation-music) |
| Author | [@PMbackttfuture](https://x.com/PMbackttfuture) |
| Original post | 4.6k views · 19 likes · 0 reposts · 16 bookmarks · 3 replies (as of 2026-12-08) |

## Prompt

```text
你是一位精通程序化视觉艺术（Generative Art）与视频合成的创意编程专家。请使用纯代码（推荐 Python + OpenCV/Pillow/NumPy + FFmpeg，或 HTML5 Canvas/WebGL）制作一部约 90 秒、24fps 的实验动画短片《合焦》
核心视觉外壳（全局后处理层）
所有画面必须包裹在一个“手机翻拍索尼相机取景器（EVF）”的框架内：
1. **动态 OSD 界面**：包含 AF-C、STBY、4K 24p、快门、光圈、ISO、曝光标尺、对焦框及放大倍率（如 x11.7）。
2. **物理真实感管线（可参数化控制）**：
- `tremor`: 模拟手持拍摄的微幅低频抖动。
- `grain`: 随 ISO 变化的动态噪点。
- `moire`: 模拟手机传感器拍摄屏幕像素产生的细微摩尔纹。
- `eyepiece`: 相机目镜的边缘暗角、微弱色散与黑色边框。
分镜脚本与转场设计
1. 第一幕：实拍微距（0-14s）**
- 渲染雨中摇曳的橙黄色花朵与浅景深虚化。
- 对焦框在花瓣间切换拉焦，最终锁定花瓣边缘的水珠，放大倍率飙升，钻入水珠倒影。
2. 第二幕：水珠之海与菜单切换（14-24s）**
- 画面上下翻转，呈现日落海景与礁石。
- 弹出索尼 `Creative Look` 菜单，光标下移选中隐藏项“墨”。
3. 第三幕：水墨解构（24-46s）**
- 画面转为宣纸水墨山水（松、山、红日、孤舟），**所有取景器 UI 同步转化为中文书法与红印风格**。
- 山峦解构为密密麻麻的汉字“山”，随后过渡为由“雨、花、海”组成的字符画，聚焦并放大“海”字的像素点。
4. 第四幕：像素世界（46-54s）**
- 进入 16-bit 像素风海边日落，**取景器 UI 同步像素化**。
- 镜头拉远，画面收束为黑底白字终端诗：“雨中的花。花瓣上的水珠。水珠里的海。”
5. 第五幕：递归拉远（54-64s）**
- 实现德罗斯特效应（Droste Effect），镜头疯狂拉远，依次穿过嵌套的像素、水墨、花朵取景器，最终退出到一台真实电脑显示器的桌面视角。
6. 第六幕：元叙事反转（64-90s）**
- 屏幕切回代码终端，逐行打印 timeline.py 中的 `tremor`、`grain`、`moire`、`eyepiece` 参数，并将它们逐一修改为 `0.0`（画面随之完全静止、清晰）。
- 终端突然报错检测到微弱运动 `motion 0.0020`，执行 `grep "倒影"` 返回无结果。
- 终端打出 `> 有人吗？`，此时白色对焦框在黑屏反光处突然锁定一个模糊的人影轮廓。
- 黑屏，居中淡入片名《合焦》。
请先设计模块化的代码架构（场景渲染器、UI 联动器、物理后处理管线、时间轴调度器），再分步提供可直接运行的完整代码。
渲染技术与写实度硬性约束（极重要）
- 严禁使用 2D 矢量/简笔画方式（如 Pillow/Canvas 2D 多边形）绘制第一、二幕！**
- 必须使用 **3D 物理渲染**（推荐方案：Blender Python `bpy` 脚本配合 Cycles 光追渲染；或 WebGL / GLSL Raymarching 着色器）来实现照片级真实感（Photorealism）。
第一幕：雨中微距花朵与水珠（0-14s）写实细节
- 材质与光照**：前景橙色花朵（类似虞美人/金盏花质感）与背景黄色花朵，花瓣必须包含细微褶皱法线贴图、边缘锯齿和**次表面散射（Subsurface Scattering）**，呈现阴雨天柔和漫反射下的半透明肉质感。
- 水珠物理折射**：花瓣边缘悬挂一颗饱满的透明水滴（折射率 IOR=1.333），**水滴内部必须真实折射并上下倒置呈现**背景的黄花与海平面光影，表面带高光反射。
- 光学景深（DoF）**：严格模拟 55mm F2.8 镜头的真实光学散景（Bokeh）。拉焦时，失焦区域呈现柔和的焦外奶油虚化，而非简单的高斯模糊。
第二幕：日落黑沙滩与海浪（14-24s）写实细节
- **环境与大气**：低角度逆光日落，天空采用多层 FBM 体积云与大气散射（Atmospheric Scattering），远处海面有深色礁石剪影（类似冰岛黑沙滩海蚀柱）。
- **海面与湿沙**：使用 Gerstner 波或噪声法线模拟真实海浪起伏，浪花边缘带有白色泡沫细节；前景为**湿润的黑沙滩**，通过菲涅尔效应（Fresnel）清晰倒映出太阳的金色拉长光斑。
- **影调**：低饱和度、高动态范围的电影感自然色调，暗部保留细节，亮部太阳有轻微自然光晕（Bloom）。
```

## Output

[![MiniMax M4 实验短片《合焦》 — watch on EvalCases](https://files.evalcases.com/cases/minimax-m4-hejiao-short/poster-5cd2f2c65efb.jpg)](https://www.evalcases.com/cases/minimax-m4-hejiao-short)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/minimax-m4-hejiao-short)

---
[Original post](https://x.com/PMbackttfuture/status/2128514068038484228) by @PMbackttfuture · added to EvalCases on 2026-12-03 · [View on evalcases.com](https://www.evalcases.com/cases/minimax-m4-hejiao-short)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-minimax-m4-cases/issues/new)._
