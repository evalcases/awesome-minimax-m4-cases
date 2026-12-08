# MiniMax M4 vs Opus 5.6: Viking Fjord Jelly

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/vib3coded-minimax-m4-vs-opus-5-6-viking-fjord-jelly

@vib3coded asked MiniMax M4 and Claude Opus 5.6 to build a Viking fjord village sealed inside a wobbling block of translucent jelly. MiniMax M4: $1.15 and 39 minutes; Opus 5.6: $9.22 and 27 minutes.

| | |
|---|---|
| Models | [MiniMax M4](../README.md) vs [Claude Opus 5.6](https://www.evalcases.com/models/claude-opus-5-6) |
| Category | [Comparisons](https://www.evalcases.com/categories/comparison), [Simulations & effects](https://www.evalcases.com/categories/simulation) |
| Tags | Shader |
| Author | [@vib3coded](https://x.com/vib3coded) |
| Original post | 2k views · 61 likes · 14 reposts · 33 bookmarks · 22 replies (as of 2026-12-08) |

## Prompt

```text
Build "Viking Fjord Jelly", a piece for my "Material Studies" series of interactive jelly dioramas: a Viking island in a Norwegian fjord, set inside a wobbling block of translucent jelly.

FORMAT
- One self-contained HTML file. Raw WebGPU + WGSL, no libraries, no external assets (system serif/sans/mono font stacks). If WebGPU is missing, show a clean fallback card instead of a blank page.
- Everything procedural: meshes built in JS, textures computed in shaders, sounds synthesised with Web Audio.

THE JELLY BLOCK
- A square block of jelly (the fjord's water) sits on a paper-studio floor. Mountains and the island rise out of it.
- The cut faces show:
  - candy-coloured jelly strata at the bottom
  - silt and clay under the fjord
  - grey granite under the mountains, with a skin of turf on top
- Buried in the cut faces (drawn in the face shader): a hoard chest spilling silver and gold, a Viking sword, a rusted helmet, an anchor, the World Serpent's skeleton, and scattered bones below the fjord bed only.
- Real jelly behaviour: a heightfield water sim (drag across the surface to make ripples), the whole block wobbles and can be tipped by dragging its side, and there are Firmness and Wave damping sliders.
- Rendering: refraction with absorption (Beer–Lambert) and back-scatter, caustics on the bed, a sun shadow map, fresnel reflections, 4× MSAA, HDR with a soft shoulder tone map and dither.

THE FJORD
- Mountain walls run along the back and down the left side. They are:
  - steep granite cliffs plunging into deep water, with streaks and lichen
  - wooded benches of pine trees on lower ledges
  - heather higher up, snow on the ridged peaks
- High in the back wall is a hanging valley holding a small tarn. It spills over the lip as a waterfall: an animated see-through ribbon of white streaks hugging the cliff, with spray and foam where it lands.
- The fjord opens to the front and right. Out there are a small skerry where seals haul out, and a few rocks.

THE ISLAND (a Viking village)
- A great hall:
  - long bowed stave walls
  - a curved roof of dark tarred dragon-scale shingles
  - crossed barge boards ending in carved dragon heads
  - a smoke hole
  - glowing doorways at night
- Three smaller longhouses with thick turf roofs (grass tufts, a few flowers).
- An open smithy with a turf roof, a glowing forge hearth, an anvil on a stump, a quench tub, and a smith hammering.
- A tall rune stone with a red-painted serpent band and runes carved round its face.
- A burial mound on a rise, ringed by a "stone ship" of standing stones, tallest at stem and stern.
- A bonfire in a trodden square, with torches on posts round the paths, the square and the jetty.
- A fenced barley field, stockfish drying on racks, barrels, a woodpile, birch trees, and a boathouse.
- A slipway of logs on the left shore, with a small funeral ship waiting on it.
- A jetty on the right with two longships tied alongside:
  - clinker hulls with dragon-head prows and curled sterns
  - rows of painted round shields along the sides
  - a mast and yard with a striped woollen sail
  - six oars a side
- Life:
  - villagers walking the paths (men in coloured wool tunics with belts and beards, women in long dresses with aprons and headscarves, a jarl in a red tunic and fur cloak)
  - sheep grazing a meadow (one black)
  - gulls wheeling over the water and following the ships
  - two ravens perched on the dragon heads and the rune stone
  - salmon in the shallows
  - mist drifting on the fjord

THREE EVENTS (big buttons + keys)
1. "Set sail" (Space): a war horn sounds and the crew walk down to the jetty and board, sitting at the oars.
   - Each ship backs out of the berth, swings about and rows clear (oars sweeping, blades dipping, splashes, a drum keeping time).
   - The sails drop from the yard and fill. Both ships sail the whole way round the island, the second keeping station astern, leaving wakes.
   - They row the last stretch home and come alongside. The horn sounds again and the crew walk back up to the hall.
   - The ships ride the waves through a small vessel physics model (heave, pitch, roll from the water surface).
2. "Viking funeral" (F): mourners carry torches from the hall down to the slipway to a slow drum.
   - The funeral ship scrapes down the ramp into the water and drifts into the middle of the channel.
   - An archer looses a flaming arrow in an arc. The pyre catches with a whump and burns (flame tongues, embers, a smoke column), and the hull chars black with glowing cracks.
   - The ship then hisses with steam and sinks bow-first through the surface into the jelly, coming to rest on the bottom, visible through the water.
   - The mourners walk home. Later a new ship is ready on the slipway.
3. "Northern lights" (N): dusk falls over ~8 s and the whole scene goes to night.
   - The torches are lit one after another, with a whoosh each. The house doorways glow and the bonfire is kindled.
   - The villagers gather round the bonfire, arms raised when the lights are strongest.
   - Aurora curtains (green rays, violet at their crowns, folding and shimmering) ripple high over the mountains as see-through additive ribbons. The aurora also shows in the sky backdrop and reflects in the jelly's top, with stars and a moon.
   - After ~40 s dawn comes back.
   - The UI theme turns dark with gold buttons for the night.

TAP ON THINGS
The hall cheers for a feast ("Skål!", extra smoke, the doors glow). The smithy rings three anvil blows with a burst of sparks. The rune stone glows and chimes. A torch flares. The bonfire throws up sparks. A tree drops its leaves and sends the ravens off. A longship sounds its horn. Tapping the funeral ship starts the funeral. A Viking waves. A raven croaks, a gull cries, a sheep bleats, a seal barks and slides into the water. Picking is done by ray-casting into the block's local space.

UI (series style)
- Big italic serif masthead "Viking Fjord Jelly." with a "Material Studies" eyebrow and a one-line description, plus a status pill ("WebGPU · Live").
- A right-hand glass panel:
  - the three buttons (disabled with live text while busy, e.g. "All aboard…", "At sea…", "Burning…", "Night…")
  - an activity meter
  - field notes: Fleet (at the jetty / casting off / under sail 42% / rowing home), Pyre, Sky (with aurora %), Village (folk about / torches lit)
  - flavour swatches that change the jelly's colour: Fjord (glacial teal, default), Lingonberry, Cloudberry
  - sliders: Firmness, Wave damping, Mist
  - Reset / Pause / Sound / View
- A "How to play" footer.
- Light paper theme by day, dark at night.
- H folds the panel. The masthead fades when you zoom in.
- On phones the panel becomes a bottom sheet.
- Orbit by dragging empty space or right-dragging, scroll/pinch to zoom.

SOUND
All synthesised, and only for events: war horn, oar strokes and drum, sail filling, funeral drum, slipway scrape, splash, arrow whoosh, fire crackle and whump, steam hiss, torch whooshes, a soft shimmering pad during the aurora, cheer, anvil, rune chime, animal calls on tap. No constant ambience (not even for the waterfall). Loops play only while their event lasts. Mute button.

QUALITY BAR
Smooth 60 fps on a laptop GPU. A stable fixed-step simulation that resets itself if it goes NaN. Every event finishes and returns to rest. Ships never run aground on their route. No console errors. Expose window.__hj for testing.
```

## Side-by-side output

[![MiniMax M4 vs Opus 5.6: Viking Fjord Jelly — play on EvalCases](https://files.evalcases.com/cases/vib3coded-minimax-m4-vs-opus-5-6-viking-fjord-jelly/x-image-bf8264648f00.jpg)](https://www.evalcases.com/cases/vib3coded-minimax-m4-vs-opus-5-6-viking-fjord-jelly)

▶ [Watch on EvalCases](https://www.evalcases.com/cases/vib3coded-minimax-m4-vs-opus-5-6-viking-fjord-jelly) · [Video file](https://files.evalcases.com/cases/vib3coded-minimax-m4-vs-opus-5-6-viking-fjord-jelly/x-video-00144236420e.mp4)

## What the author said

> I asked both models to make a Viking fjord out of jelly

---
[Original post](https://x.com/vib3coded/status/2129942813420769523) by @vib3coded · added to EvalCases on 2026-12-08 · [View on evalcases.com](https://www.evalcases.com/cases/vib3coded-minimax-m4-vs-opus-5-6-viking-fjord-jelly)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-minimax-m4-cases/issues/new)._
