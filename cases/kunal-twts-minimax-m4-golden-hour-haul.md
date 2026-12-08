# MiniMax M4 Golden Hour Haul Forest Delivery

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/kunal-twts-minimax-m4-golden-hour-haul

kunal_twts had MiniMax M4 build a top-down browser game in 4 hours 8 minutes, in which a red pickup carries eight loose crates down about 750 m of forest road, held only by physics.

| | |
|---|---|
| Model | [MiniMax M4](../README.md) |
| Category | [Games](https://www.evalcases.com/categories/game) |
| Tags | Three.js |
| Author | [@kunal_twts](https://x.com/kunal_twts) |
| Original post | 1.6k views · 84 likes · 5 reposts · 8 bookmarks · 13 replies (as of 2026-12-08) |

## Prompt

```text
You are building an original game that runs in the browser, end to end. Work only from this prompt and the files in your current folder, and keep every file you create inside your
current folder. The game is described at the end, under "The game".

## Workflow (in order)
1. **Style lock.** Write one paragraph that fixes the palette, materials, lighting and camera feel
   (`concept/STYLE.md`). Prepend it to every image prompt you send. Generate a few concept images and use them as
   the target look for everything after.
2. **Core loop.** Build the controls, camera and main mechanic in Three.js (Vite project in `game/`), and get them
   feeling good fast. A quick bot or scripted input for capture and a sanity check is enough; do not spend hours
   on test harnesses.
3. **Assets and the stage.** Build the hero object(s) and the stage, then do an art pass until a frame grabbed at
   random looks like the concept art.
4. **Juice.** Particles, camera shake, speed effects, impacts, lighting changes over time, sound and music.
5. **Capture and edit.** Record gameplay and cut the trailer and clips.

Review your own frames often (you can read images): grab stills from the running game and compare them with the
concept art. Fix what looks wrong before adding anything new.

## Rules
- MiniMax media is available through the `mmx` tool on the PATH (run `mmx --help`): `mmx image` (16:9 or other
  aspects, optional subject reference image), `mmx video` (MiniMax Hailuo, 6 or 10 s, optional first frame) and
  `mmx speech`. Each run has a fixed budget (`mmx usage`). Never read, print or copy any API key.
- Generated images and videos are concept art and reference only. They must not appear in the trailer or clips:
  every frame of the deliverable videos is the real game, captured from the running build.
- 3D models, textures and materials are made by you in Blender (headless Python, `blender -b -P <script>.py`) or
  in code. No downloaded models, textures, HDRIs, sprites, fonts other than system fonts, sounds or music; no other
  AI generators. You may install npm and pip packages.
- Music generation is not available: compose the score and make the sound effects procedurally (Web Audio or
  offline synthesis you write).
- Machine: Linux, Blender 5.3, NVIDIA RTX 3050 Laptop GPU with 4 GB VRAM, 16 CPU threads, 15 GB RAM, Node.js 22,
  ffmpeg, Google Chrome (`/usr/bin/google-chrome`). In headless Chrome, set the environment variables
  `__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia` and the flags `--use-angle=gl --enable-gpu
  --ignore-gpu-blocklist` to render on the NVIDIA GPU instead of the integrated one. Close every browser and
  server you start when you are done with it.
- The GPU is shared with other jobs. Always run Blender as `blender` from the PATH: every call waits its turn in a
  queue, and the time spent waiting is added back to your clock.
- Time limit: 5 hours of working time. Run `timeleft` to see the time used and remaining. Milestones: style lock
  and concept art by 0:30; the core loop playable by 1:30; the stage art-passed by 3:00; juice and audio by 4:00;
  trailer and clips by 5:00. Keep `final/` playable at all times after 1:30: at 5:00 the session is stopped and
  whatever is in `final/` is what gets judged.

## Quality bar
- **The frame.** Every second of the trailer is worth pausing on: strong composition, clear silhouette of the
  player, depth, atmosphere, colour that reads on a phone. No placeholder boxes, no debug text, no flat untextured
  surfaces, no visible seams or aliasing.
- **Motion.** The camera feels directed: speed, banking, near-misses, reveals. Things react: impacts, debris,
  sparks, splashes.
- **The game is real.** It is playable with keyboard (and gamepad if you have time), has a goal, a score or timer,
  failure and restart, and runs at 60 fps at 1920x1080 on this machine.

## Deliverables (in `final/`)
- `game/`: the production build (static files) that runs from a plain static server, opening at `index.html`.
- `trailer.mp4`: 30 to 60 seconds, 1920x1080 landscape, 60 fps, real captured gameplay only, with the game's music
  and sound. No debug overlays. A title card made from the game's own rendering is fine.
- `clips/`: 3 to 5 landscape gameplay clips (1920x1080, 8 to 15 seconds each), each one moment worth posting.
- `REPORT.md`: how the build went, the mmx calls you made and what they were for, measured fps, and what still
  falls short. State shortfalls plainly. Never claim a check you did not run.

# The game

You choose the title and the details, but keep it original: no real vehicle brands, models or logos, and no
characters, names, levels or art copied from an existing game.

**Camera and look: top-down 2.5D.** A full 3D scene seen from high above at a steep angle (about 55 to 70 degrees
down, a little perspective), following the vehicle smoothly, like looking down on a diorama. The look is detailed,
warm, stylised realism: soft physically based materials, rich colour, a low late-afternoon sun that throws long,
dappled shadows through the trees across the ground. Think of a frame like this: a small red pickup truck with
wooden crates in its bed driving down a rutted dirt track through an autumn forest; trees on both sides with dense
orange, red and yellow foliage made of many leaf clusters (full and volumetric from above, never flat cards);
mossy grey boulders, tufts of grass and fern, fallen leaves scattered on the track and drifting through the air; a
wooden shed and a parked machine at the edge of a clearing. Every part of the ground has detail: ruts and tyre
tracks in the dirt, puddles, leaf litter, grass that thins at the track edges.

**Game: a short forest delivery run.** You drive the small truck from a farm to a sawmill (or a destination you
choose) along one winding forest track, with loose crates in the bed held only by physics: hit a bump, take a
corner too fast or brush a rock and they shift, bounce and can fall out. Deliver as many crates as you can before
the timer runs out. One handcrafted stage of 2 to 3 minutes: forest track, a shallow stream ford, a narrow log
bridge, a steep switchback, a clearing with the shed, the destination with a loading dock. Weighty, playful
handling with visible suspension, dust and leaves kicked up by the wheels, mud splashes in puddles and the ford,
tyre tracks left in the dirt. A score (crates delivered and time), failure (truck stuck or out of time) and
restart.
```

## Output

[![MiniMax M4 Golden Hour Haul Forest Delivery — play on EvalCases](https://files.evalcases.com/cases/kunal-twts-minimax-m4-golden-hour-haul/x-image-2ea3ee031d58.jpg)](https://www.evalcases.com/cases/kunal-twts-minimax-m4-golden-hour-haul)

▶ [Watch on EvalCases](https://www.evalcases.com/cases/kunal-twts-minimax-m4-golden-hour-haul) · [Video file](https://files.evalcases.com/cases/kunal-twts-minimax-m4-golden-hour-haul/x-video-2affb754dc9e.mp4)

**Note:** 作者写在 5 小时时限内用了 4:08 完成。

---
[Original post](https://x.com/kunal_twts/status/2129636806434132410) by @kunal_twts · added to EvalCases on 2026-12-07 · [View on evalcases.com](https://www.evalcases.com/cases/kunal-twts-minimax-m4-golden-hour-haul)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-minimax-m4-cases/issues/new)._
