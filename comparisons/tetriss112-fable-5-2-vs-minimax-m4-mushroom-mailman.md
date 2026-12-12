# Fable 5.2 vs MiniMax M4: Mushroom Mailman Pip

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/tetriss112-fable-5-2-vs-minimax-m4-mushroom-mailman

Tetriss112 (@Tetriss112) ran the same one-shot Three.js prompt on Fable 5.2 and MiniMax M4: Pip, a mushroom mail carrier you can grab, squash and throw, with a cap that flies off.

| | |
|---|---|
| Models | [Claude Fable 5.2](https://github.com/evalcases/awesome-claude-fable-5-2-cases) vs [MiniMax M4](../README.md) |
| Category | [Comparisons](https://www.evalcases.com/categories/comparison), [3D objects](https://www.evalcases.com/categories/object-3d) |
| Tags | One-shot, Three.js |
| Author | [@Tetriss112](https://x.com/Tetriss112) |
| Original post | 5.2k views · 55 likes · 4 reposts · 20 bookmarks · 10 replies (as of 2026-12-12) |

## Prompt

```text
Create a polished interactive 3D character playground in Three.js, delivered as one working index.html file. The character is called Pip, a tiny mushroom mail carrier.

Pip is a FULL-BODY character, not a floating head. Build the whole body with procedural geometry and code:
• cap: a big rounded mushroom cap, warm red-brown with soft cream spots, slightly wider than the shoulders. The cap is Pip's hat: it is a separate object that can come off.
• head/stem: a smooth cream stem under the cap with a small expressive face (two oval black eyes, rosy cheeks, a small mouth).
• uniform: a navy mail-carrier jacket with two brass buttons and a tiny envelope badge.
• satchel: a brown leather mail bag worn across the body, flap closed, with 4–5 envelopes inside.
• arms: short sleeves with mitten hands, hanging naturally.
• legs: short cream legs and small brown boots.
• proportions: the cap is about a third of the total height. Pip stands on his own feet, fully visible from the default camera.
Present him on a clean warm studio background with soft contact shadows.

The character should feel beautifully designed, expressive and fun to touch. Prioritize shape, materials, personality and satisfying interaction. Choose the exact composition and interface design yourself.

Add two body modes: Felt / Jelly.
Felt makes Pip a soft plush toy with a fabric look and visible stitching. Jelly turns his whole body, cap included, into a translucent glossy jelly creature that keeps his face and silhouette. Animate the transition between modes.

Let the user interact directly with Pip:
• grab and drag any part of him (cap, head, arms, legs, satchel), then release it to bounce and settle.
• the whole body is one soft character: stem and body squash, stretch and wobble together.
• pull his cheeks, stretch him from head to feet.
• when he is lifted, his arms and legs dangle and flail.
• he can be thrown; he tumbles, lands, and gets back up on his own.

The cap:
• a hard throw, a strong poke on the cap or a big squash knocks the cap off.
• the flying cap follows real rigid-body physics: it spins, bounces, rolls on its rim and settles on the floor. It must never sink into the floor or freeze in the air.
• without the cap Pip's top is bald and smooth; he covers it with both hands and looks embarrassed, then walks to the cap, picks it up and puts it back on.
• the user can also drag the cap back onto his head.

The letters:
• when Pip is thrown or falls hard, the satchel flap opens and envelopes fly out.
• envelopes fall like real paper: drift, flutter and rotate, then lie flat on the floor.
• the user can drag envelopes back into the satchel.

Add emotion controls: Happy / Sad / Angry / Surprised / Sleepy.
Each emotion changes the eyes, mouth and full-body language together: head tilt, shoulders, arm and leg poses (for example a little wave when happy, slumped with drooping cap when sad, stomping when angry, cap jumping up when surprised, nodding off when sleepy). Give each one a distinct, readable personality and smooth transitions.

Add a compact interaction toolbar: Grab / Squash / Stretch / Poke / Bounce / Reset.
Reset brings Pip, his cap and all envelopes back to the starting pose.

Use beautiful lighting, rounded geometry, believable materials for felt, leather, paper and jelly. Keep it running smoothly at 60 fps on a laptop.

Final check before delivering: Pip is fully visible from the default camera, the cap comes off and goes back on, envelopes fly out and can be returned, nothing passes through the floor, nothing freezes in mid-air, no body part detaches except the cap and the envelopes. Fix anything broken before finishing.
```

## Side-by-side output

[![Fable 5.2 vs MiniMax M4: Mushroom Mailman Pip — watch on EvalCases](https://files.evalcases.com/cases/tetriss112-fable-5-2-vs-minimax-m4-mushroom-mailman/x-image-0b551d40007a.jpg)](https://www.evalcases.com/cases/tetriss112-fable-5-2-vs-minimax-m4-mushroom-mailman)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/tetriss112-fable-5-2-vs-minimax-m4-mushroom-mailman)

## What the author said

> Same prompt. Same mushroom. Only one of them understood what a hat is.

---
[Original post](https://x.com/Tetriss112/status/2128919791977087071) by @Tetriss112 · added to EvalCases on 2026-12-07 · [View on evalcases.com](https://www.evalcases.com/cases/tetriss112-fable-5-2-vs-minimax-m4-mushroom-mailman)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-minimax-m4-cases/issues/new)._
