# STL Files as Game Assets: A Castle Walkaround, a Hittable Goblin, and Two Bugs That Looked Like Failures But Weren't

**Date:** 2026-08-27

## Context & Intent

The 3D-print side of this project has always produced STL files meant for a nozzle, not a game engine. This build asks a different question: can a print-oriented STL — arbitrary units, no materials, sized for a print bed, often lying in whatever orientation printed cleanest rather than however it "should" stand — become an actual usable game asset with nothing but scripted geometry processing, no manual modeling pass?

A small new demo-hosting surface was stood up specifically to host the answer: a first-person browser walkaround, built from real STL files run through a scripted Blender pipeline, with something in it you can actually fight. It's part of the same `*.boyolabstech.com` server as everything else here, added the same way any other small service on that box gets added.

Two models went through the pipeline: a castle (from an existing print) and a goblin miniature holding two swords (a separate STL, dropped in fresh for this). Both came out the other side as human-scale, walkable/fightable Three.js assets — but getting there surfaced two genuinely interesting failure modes, plus a geometry trick worth keeping.

![Spawn view: the floating title card, the converted castle, and the goblin visible in the distance to its right.](stl-game-assets-demo/screenshot-spawn-view.png)

## The Pipeline

Same shape for both models, run headless via `blender --background --python`:

1. Import the raw STL.
2. Weld duplicate vertices (STL duplicates a vertex per triangle touching it — nothing shares topology until this runs) and recalculate normals.
3. Decimate in two passes — a lossless "planar" pass first (collapses coplanar triangles a slicer over-triangulated for no visual reason), then a ratio-based collapse pass for the real triangle-count budget. The castle went from 678k to ~110k triangles; the goblin from 644k to ~196k (kept a higher ratio than the castle since he's seen in melee range, where faceting is much more obvious than it is on distant masonry).
4. Auto-smooth shade.
5. Measure the real bounding box and rescale/recenter so the model sits on the ground at a plausible human-relative size — the source file's units are never trustworthy, since they're whatever the original CAD/slicer tool used.
6. Export as GLB with Draco compression.

The goblin needed two extra steps the castle didn't, covered below.

## Deep Dive: Trusting a Render, Not an Assumption, About Orientation

3D-print STLs are oriented for the print bed, not for display — the goblin's raw file turned out to be lying flat on its back, arms and swords splayed out, front face pointing straight up. Nothing about the file's metadata says this; the only way to actually know was to render it. Three cheap orthographic probes (front/side/top, using Blender's own bounding box to frame the camera automatically) made it immediately obvious, and the "top" view — camera looking straight down at what was actually his face-up front — was enough to work out the exact correction: a 90-degree rotation about the model's local X axis. That correction was then verified with a second pair of renders *before* being trusted inside the real conversion script, rather than assumed correct from the math alone.

The lesson generalizes past this one model: for any asset whose source orientation isn't guaranteed, a cheap render-and-look pass before committing a transform is worth the two minutes it costs, versus debugging a wrong rotation baked deep into a pipeline you already moved past.

## Deep Dive: Coloring a Mesh That Has No Material Data, Using Only Its Geometry

An STL carries zero material or color information — the raw import is uniform grey. The castle's stonework reads fine that way, but the goblin needed his swords to look like metal against skin, and the two swords turned out to be welded to his hands as one single connected mesh (checked by asking Blender to split by loose geometry islands — it found exactly one), so there was no "separate object" signal available to assign different materials by.

First attempt: bake Blender's "Dirty Vertex Color" — a per-vertex convexity/curvature measure normally used for cheap fake ambient occlusion — and threshold it into a metal/skin split. Result: 98% of the model classified as metal. The problem is what curvature actually measures — it lights up *edges and points*, not broad flat surfaces, so a sword's wide flat face (which is what most of a sword actually is) never reads as anything but smooth, same as skin.

What worked instead: local **thickness**, measured directly. For every face, cast a ray from its center inward along its own normal and measure the distance to the opposite side of the mesh. A blade cross-section is thin across its *entire* face; an arm or torso is thick across its entire face. That's a real, physically meaningful, scale-invariant property of the geometry itself — rank all faces by measured thickness, take the thinnest slice by percentile (tuned against rendered previews, landing at the thinnest 28%), and the swords, spike tips, claws, and rivets separate out cleanly into their own material slot without touching a single vertex group by hand. Worth being honest about the limit: a sword's flat blade *face* is still geometrically about as thick as the model's rigidity needed it to be, so full blade coverage would need real segmentation, not a thickness heuristic — this gets the edges, tips, and small details, not the entire blade.

![The goblin up close in-engine: green skin, grey/metal spikes, teeth, claws, and rivets from the thickness-split materials.](stl-game-assets-demo/screenshot-goblin-closeup.png)

## Deep Dive: Two Bugs That Looked Identical From the Outside ("I Don't See It") But Weren't the Same Bug

A floating 3D title card ("Boyo Labs presents...") got added as a billboard sprite — always faces the camera, unlike a flat ground-painted version of the same text that would go edge-on and vanish the moment you walked around it. First report back: "I don't see it anywhere." Two different real bugs produced that exact same sentence, back to back:

1. **A camera-math bug, not a rendering bug.** The sprite's first position sat close enough to spawn that its center landed at roughly 36 degrees above the camera's forward direction — and the camera's vertical field of view is 70 degrees, half-angle 35. The sprite was rendering correctly the entire time; it was just sitting a little over one degree past the top edge of the visible frustum. Moving it farther out (dropping that same physical height to about 18 degrees from center) fixed it — the fix was arithmetic, not a rendering change.
2. **A caching bug, right after.** Confirming the FOV fix with a fresh headless-browser screenshot proved it was live and correct — and the very next report was still "still nothing." The served JS carries a several-hour browser/edge cache lifetime, and the second report was simply a stale cached copy from before the fix. Confirmed by fetching straight from origin and rendering in a completely clean browser context side by side with what the live report described.

Both symptoms were verbally identical and had nothing to do with each other. Neither was diagnosable by staring at the code alone — one needed the actual FOV numbers worked out, the other needed a cache-bypassing fetch to rule out "the fix shipped but isn't what you're looking at."

## Deep Dive: Reimplementing Mouse-Look for a Platform That Has No Mouse

Adding mobile support meant confronting an assumption baked into the pointer-lock control library being used for mouse-look: it rotates the camera *only* in response to real browser `mousemove` events fired while the pointer is actually locked. Touch input never fires those events, and iOS Safari doesn't support the Pointer Lock API at all regardless. The library doesn't error or warn about this — under touch, its look-rotation code path simply never runs, silently.

The fix was reimplementing that exact rotation math by hand (same YXZ-order Euler angle, same pitch clamp) driven by touch-drag deltas instead of mouse movement deltas, plus a virtual joystick (spawns wherever a thumb first lands on the left half of the screen, standard mobile-FPS convention) for movement, and a dedicated on-screen attack button for combat — since there's no cursor position on a touchscreen to raycast a "click on him" attack from, that path instead checks proximity plus a forward-facing cone, a deliberately more forgiving hit test than the desktop raycast.

## Findings

- **"I don't see it" is a symptom, not a diagnosis** — it can mean the fix never shipped, shipped but sits outside the camera frustum by a fraction of a degree, or shipped correctly but is being served from a stale cache. All three look identical from the user's chair; distinguishing them needs different verification for each (math check, fresh clean-context render, direct-from-origin fetch), not just "look at it again."
- **A geometric property only counts as a good classification signal if it's the right shape of measurement for the thing you're trying to separate.** Curvature measures edges and points; a sword's defining property is being thin across its *whole face*, which curvature never sees. Local thickness (a ray cast to the opposite surface) does, because it's actually measuring the property in question rather than a correlated one.
- **A control library's silent assumptions are still assumptions.** "Only reacts to real mousemove under an active pointer lock" is a completely reasonable design for its intended platform and produces zero errors, zero warnings, and a control scheme that simply never does anything, the moment that platform's precondition isn't met.
- **Never trust a print-oriented STL's apparent orientation — render it first.** Two minutes of orthographic probes beats debugging a wrong rotation several steps later in a pipeline you've already moved past.

---

*Questions or feedback on this one? dave@boyolabstech.com.*
