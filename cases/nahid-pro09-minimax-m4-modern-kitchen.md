# MiniMax M4: Modern Kitchen Explorer

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/nahid-pro09-minimax-m4-modern-kitchen

nahid_pro09 在回复里贴出完整提示词，让 MiniMax M4 用单个 HTML 和 Three.js 做一个可飞行浏览的现代厨房，可切换昼夜光照、点开意式咖啡机并显示尺寸标注。

| | |
|---|---|
| Model | [MiniMax M4](../README.md) |
| Category | [3D worlds](https://www.evalcases.com/categories/world-3d) |
| Tags | Three.js |
| Author | [@nahid_pro09](https://x.com/nahid_pro09) |
| Original post | 5.5k views · 108 likes · 5 reposts · 68 bookmarks · 9 replies (as of 2026-12-11) |

## Prompt

```text
Build a single-file, photoreal interactive 3D web app: "Modern Kitchen Explorer". One index.html, no build step, three.js r160 from a CDN with an importmap (jsdelivr). Everything must be procedural: no external models, textures, fonts or music you don't have the rights to. Output ONLY the full HTML file.

SCENE
- A bright open-plan luxury kitchen, 7.5 m wide, 9.5 m long, 3 m ceiling. Wide oak plank floor, plaster walls, solid oak ceiling beams, recessed ceiling spots.
- One whole side is a floor-to-ceiling glass wall with a thin black steel frame (8 panes) looking out onto a wooden terrace and soft green trees under a blue sky.
- Back wall: deep green cabinetry with brass handles, white veined marble worktops and backsplash, a steel range cooker with a steel-and-brass range hood, an undermount sink with a brass faucet, upper cabinets, a stainless fridge.
- Centre: a big marble island with waterfall edges (3.4 m long, 0.92 m high), 4 bar stools with round oak seats, brass legs and a footrest ring, a striped rug, a fruit bowl, cups, a cutting board, a vase of leaves, and 3 glowing glass pendant lights on cords with brass caps.
- Right wall: three oak open shelves with ceramic jars, and a framed abstract painting. A potted plant in the corner. An espresso machine on the counter (brushed steel, brass group head, two cups) that the user can click.
- Make every texture on canvas (wood planks, marble veins, plaster, sky and trees, rug). Use anisotropic filtering and mipmaps so it stays sharp. Give surfaces real roughness and small bevels so nothing looks flat or plastic.

LIGHT AND ATMOSPHERE
- A real DirectionalLight sun with soft PCF shadows (2048 map). The black window frame casts the sun patches onto the floor, so the light moves when the preset changes. Hemisphere light, window fill light, warm point lights in the pendants. Soft contact shadows under the island, stools and objects so they sit on the floor.
- Volumetric-looking light shafts: additive, depthWrite=false shader volumes from every window pane to the floor, using the same sun direction. Slow floating dust motes. Light exponential fog.
- Post-processing: EffectComposer with RenderPass, UnrealBloomPass, OutputPass. ACES filmic tone mapping. 4x MSAA on the render target. Soft vignette.
- Four lighting presets that blend smoothly over about 1.7 s: Daylight, Morning, Overcast, Evening. Each one changes the sun colour, strength and elevation, the sky/window glow, hemisphere light, fog, exposure, bloom and pendant lamp strength (evening = low orange sun and bright warm lamps).

UI (HTML/CSS overlay, crisp 1080p text, Inter font)
- Left glass panel, dark and semi-transparent: title, NAVIGATION buttons (Walk / Fly / Inspect), LIGHTING buttons (Daylight / Morning / Overcast / Evening), OVERLAYS toggle switches (Light shafts, Dust particles, Object labels, Measurements), live camera x/y/z readout and a progress bar.
- A small vertical time-of-day slider on the right edge whose knob moves with the preset.
- Floating labels that fade in when the camera approaches objects: Marble island, Floor-to-ceiling glazing, Brass pendants, Oak ceiling beams, Range hood, Espresso machine, Warm pendant glow.
- A clickable object: click the espresso machine and it pulses, steam rises, a soft halo shows, and a tooltip card says "Espresso Machine, brushed steel, 0.44 m wide".
- A Measurements overlay (SVG over the canvas): dashed wireframe boxes round the island and the counter run, dimension lines with end ticks and pill labels (3.4 m island, 0.92 m, 3.0 m ceiling, 2.9 m glazing, 7.5 m wide, 1.25 m clearance, 2.0 m counter). They fade in one by one when the toggle is switched on.

CAMERA
- Smooth drone-like fly-through using cubic Hermite interpolation on timed keyframes (position and look-at). No hard cuts. Start with a fade from black: enter at the front of the room, drift past the island, rise under the pendants and beams, look down over the island, glide along to the espresso machine, then pull back through the room. End with a fade to black. About 40 s.
- Make all state a pure function of time, window.__renderAt(t), so it can be recorded frame by frame with a fixed timestep.
- The UI buttons switch on their own in order (Fly, Morning, the Measurements toggle, Overcast, the espresso machine, then Evening), with hover and press states, but no visible mouse cursor
```

## Output

[![MiniMax M4: Modern Kitchen Explorer — watch on EvalCases](https://files.evalcases.com/cases/nahid-pro09-minimax-m4-modern-kitchen/x-image-81a60a5eb1df.jpg)](https://www.evalcases.com/cases/nahid-pro09-minimax-m4-modern-kitchen)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/nahid-pro09-minimax-m4-modern-kitchen)

---
[Original post](https://x.com/nahid_pro09/status/2129970099260109264) by @nahid_pro09 · added to EvalCases on 2026-12-09 · [View on evalcases.com](https://www.evalcases.com/cases/nahid-pro09-minimax-m4-modern-kitchen)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-minimax-m4-cases/issues/new)._
