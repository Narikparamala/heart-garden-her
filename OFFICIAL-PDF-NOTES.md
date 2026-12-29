# Official PDF — Floating Flower Garden (@arpita_techai)

Owner supplied the official PDF from the Instagram reel maker on 2026-12-29. 5 pages, author @arpita_techai: cover, how-to-run/customise, then full `index.html` source (225 lines). Same code as Argupta99/creative-code-reels `floating-flower-garden`. PDF itself is not in this repo (binary); owner has it. Credit/tag @arpita_techai if posting derivatives.

## Exact official parameters
- FLOWERS 3500 inside heart, MEADOW 2500 outside, RIM 420 white border flowers size 0.5
- HEART_SIZE 5, BLINK_SPEED 3, BUTTERFLIES 70, SPIRAL_TIME 7s, PHOTO_PETALS 5000
- Colours: #ff4f8b #ffb03a #b45cff #4f8bff #ff7ad9 #fff2c4, rim #ffffff
- Scene bg #02030a, FogExp2 0.035, ACES tone mapping, bloom strength 0.45 radius 0.4 threshold 0.75, pixelRatio cap 2
- Ground circle r60 #030805, 3000 stars, moon circle r4 at (30,28,-90)

## How it really works (the secrets)
1. **Flowers are GPU Points, not meshes.** Canvas 2×2 atlas of 4 white flower shapes (5/12/8/6 petals, golden centre), tinted per-point. One BufferGeometry: position + color + aDat(size, atlasCell, randomSeed, rimFlag).
2. **Fairy blink shader:** hash(slot) switches each flower on/off at random moments; rim flowers instead pulse smoothly 0.9+0.15sin — rim always readable, interior twinkles. Meadow dimmed 0.6. Point size capped 70.
3. **Heart:** parametric heart curve, point-in-polygon rejection sampling for interior, ring meadow outside.
4. **Butterflies are additive Sprites** (canvas ellipse wings, dark body), 70, orbit r 1–6, height 1.3–2.5, flap = scale.x 0.35+0.65|sin(T·f)|, f 12–20 — fast flutter, always above flowers.
5. **Photo portrait:** image drawn 120px wide, 5000 random samples, dark pixels skipped (brightness<0.08 → black background disappears), each petal starts random in garden (aFrom), shader staggers by seed, lifts +4y, mixes w² into picture position, sine wave ripple z. Petal point size 0.1+brightness·0.06 capped 40, brightness ×0.8. Same flower atlas texture — every pixel IS a flower.
6. **Camera:** 7s spiral, ease 1-(1-k)^2.2, one full turn, radius 10→1, height 35.2→1.2; then 3s smoothstep rise to (0,4,12) facing picture; then OrbitControls.

## What this teaches us / where we went wrong
- Simplicity wins: one Points system + atlas + blink hash = dense magical field, cheap on mobile. Our 3D-mesh field halved density on mobile and stretched → sparse gaps.
- Rim always-on + interior blink = heart readable every frame.
- Portrait works because dark pixels are skipped and petals are flower sprites tinted by pixel — not a grid/photo texture. Random sampling (not grid) avoids dotted-mesh look.
- Official code has NO editor, text, vortex beat, eyes-open, landing, sakura, cute butterflies — those are reel editing / our additions. Reel staged counts (4200/300/7857) differ from official (3500+420+2500 / 70 / 5000).
- Use official technique as the base layer (density, blink, atlas, sampling, camera easing), then layer approved cute butterflies + sakura + our beats on top, reusing approved assets exactly.
