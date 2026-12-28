---
name: retro-pixel-star-garden
description: Build step-by-step retro pixel-star fantasy garden elements (3D flowers first, then butterflies, then garden) in Three.js, based on floating-flower-garden and Pinterest glowing pixel-flower references. Never disturb the approved magical-garden-portrait build.
---

# Retro Pixel-Star Fantasy Garden

## Rules
- The approved `magical-garden-portrait` artifact is frozen: do not edit it unless jayalakshmi explicitly says so. New work goes in separate step artifacts.
- APPROVED ASSETS ARE REUSED EXACTLY, NEVER RECREATED: when combining, import/copy the exact approved flower, butterfly and petal-asset code/modules/parameters from their builds. Recreating similar-looking versions is a failure — he approved those specific assets. Only camera, timeline, sequencing and transitions are new in a combined scene.
- Build step by step: Step 1 flowers, Step 2 butterflies, Step 3 garden/world, Step 4 combine. Get his judgement at each step before moving on.
- Style: retro CRT / LED dot-matrix / pixel-star, moonlit fantasy, soft pink, violet, cyan, blue, golden highlights on near-black blue-green. No cheap neon, no cartoon faces, no static-image backgrounds.

## Reference patterns (Pinterest/image search, 2026-12-27)
- Pixel-art night fields: large cyan daisies with yellow centres, pink/purple flowering bushes, white pixel stars, four-point sparkles, dark blue-violet sky, silhouetted trees.
- Enchanted pixel gardens: winding path, dense multicolour blooms (pink/blue/yellow/orange/white), warm hanging lanterns, glowing butterflies/fireflies.
- Glowing fantasy flowers: bioluminescent blooms on dark forest, blue/cyan dominant with pink/gold accents, sparkles around petals.
- Reel reference: white daisy heart rim, dense multicolour small flowers inside, butterflies above, dark green ground.

## Flower construction (Step 1)
- Real 3D, not sprites: each flower = curved petal meshes (CPU-shaped once, cupped + recurved), layered rings opening with staggered easing (outer/inner order per species), golden centre disc/sphere with pixel-dot texture, stem (tapered tube/cylinder, slight bend), 1-2 leaves.
- Species set: white daisy (many narrow petals, gold centre), pink cosmos (8 broad petals), violet pansy/star flower (5-6 pointed petals), cyan bluebell/lily (6 recurved tepals), golden marigold (dense layered petals), tiny star-flower ground cover.
- Pixel-star treatment: fragment shader quantises colour into LED steps, adds pixel grid sparkle/highlights on petals, fresnel rim glow, subtle scanline-friendly dithering; restrained UnrealBloom so petals stay readable.
- Animation: bloom timeline (bud -> swell -> petals unfold per layer with tiny overshoot -> breathing), wind sway in vertex shader (phase per instance), fairy-light twinkle on centres.
- Scale path: hero flowers as individual meshes for close-up; field version via InstancedMesh per species/part (one draw call per part), per-instance colour/phase attributes, bloom wave by distance. Adaptive counts for Android, capped pixel ratio.
- Controls for judgement: replay bloom, wind slider, pixel-size slider, glow slider, species selector / turntable, close-up + field views, touch orbit.

## Particle assets (separate, do not combine until he says)
- Sakura Petal Burst: instanced curved sakura petals (notched tip) exploding outward with drag/gravity/flutter rotation, plus square pixel sparks and golden pollen points.
- Sakura Petal Beam: seamless drifting petal stream/texture — petals loop in a flowing ribbon/beam with wrap-around so it tiles in time, gentle sine sway.
- Flower Bloom Burst: glowing pink + golden flower-shaped particles (tiny 5-petal sprites/meshes) bursting in rings with sparkle trails.
- Match Step 1/2 palette and CRT/LED shader; standalone dark stage, no flowers/butterflies/garden in the asset lab. Inspiration from Pinterest/Magnific references only — recreate procedurally, never copy their assets.

## Master-editor scene direction (learned from Claude Code video-director skills on GitHub)
- Direct like a trailer editor: hook in first 3s, beat-by-beat timing table, one hero/money shot held, punch-ins and push-ins, speed ramps (slow at emotional beats, fast on transitions), match/morph transitions instead of hard cuts, J/L-style overlaps (next element's particles start before camera leaves previous shot).
- Shot grammar: WHO/WHERE/ACTION/CAMERA/MOOD/PACING per shot; wide establishing -> close-up detail -> hero subject -> reveal -> held final composition.
- Animation principles: easing, staggering, overshoot, anticipation, follow-through; deterministic timeline as pure function of time so replay is identical; editable timeline data (shot start/end, camera keyframes) separate from rendering code.
- QA like a render check: contact-sheet frames at each shot boundary, no black/frozen frames, text safe zones, mobile 9:16 reframing, loop/replay seam clean.

## Combined film shot list (approved assets)
1. Heart forming: dark, pixel stars, white daisy rim draws the heart outline, multicolour flowers bloom inside until heart complete.
2. Zoom to flowers: camera push-in/dive across different species close-ups (cosmos, violet, cyan lily, marigold), petal beam drifting through.
3. White flower + butterfly: land on hero white daisy, slow wing open-close, sakura burst sparkle, then take off upward, camera follows.
4. Ascent: many butterflies + flowers + petals rise/swirl upward (petal beam + bloom bursts), forming streams.
5. Her: particles/petals/flowers gather into pure-pixel portrait of AI test girl (labelled placeholder; replaceable with real photo), blink/gaze, flower ring, final line held.

## Later steps
- Butterflies: two-wing curved meshes flapping around body axis (not sprite scale), pixel-dot wing shader, flight paths with banking, landing on flowers.
- Garden: heart layout, gazebo, waterfall, bridge, pond reflection, fireflies, petals, moon — only after flowers + butterflies are approved.
