# For Claude — My Intention, Inspiration, What I Want, What Is Missing, Errors & Bugs

Owner: jayalakshmi / Paramala Kiran. He selected this repository for you. Read this fully, then HISTORY.md, CLAUDE-START-HERE.md, README-REVIEW.md, PIXEL-STAR-SKILL.md. Run every HTML file. **Go watch the Instagram reel yourself, frame by frame, before writing code.**

## 1. My intention (why this exists)
This is a romantic cinematic website dedicated to my girlfriend. Concept in my words: *“A magical garden slowly comes alive, and eventually the garden reveals the girl who means everything to me.”* Final feeling: “Somewhere in this universe, my favourite flower is you.”
It must feel like a film, not a demo. Best of the best. I judge visually on my phone. If it is not good, I will say bad — do not oversell, do not call a draft ready.
The AI girl face in the builds is ONLY a test placeholder I asked for to check everything works. My real girlfriend's photo will be swapped locally later. Never present the AI face as her, never upload her photo, preserve her identity/proportions/skin tone when her photo is used, never fake eye movement.

## 2. My inspiration
1. **Instagram reel — GO WATCH IT FRAME BY FRAME:** https://www.instagram.com/reel/DhVO0gJsu5f/ (@arpita_techai)
   Watch several loops, pause/step through it. Our earlier analysis (verify yourself, do not trust blindly): ~17–18s loop, 9:16, scene top ~65–72% + typing code-editor panel below (I later asked to REMOVE editor and text — do not re-add). Flower carpet top-down → spiral descent one gentle turn → low field skim, huge soft roses/daisies → butterfly swarm foreground, wings 10–25% of frame passing camera → vortex lift on beat ~7.48s, scene darkens indigo → petal particles gather into her face, eyes CLOSED first → hold → eyes OPEN ~14.3s (morph, not cut) → script text → loop. Audio Txmy · Solace. On-screen staged code claims 4,200 flowers / 300 butterflies / 7,857 petals / onBeat(7.48) / her.eyes.open(14.3).
   Butterflies in the reel (frame I shared): translucent glowing membranes on pure black, bright neon rim around wing edges, soft inner gradient pink/cyan/mint/violet/white-gold, tiny dark body, white-hot centre, heavy soft bloom, slight motion blur, round chubby cute wings, depth sizes — large cropped foreground, tiny background.
2. **GitHub source:** Argupta99/creative-code-reels → `floating-flower-garden` (Three.js, canvas flower atlas, heart garden Points, butterfly sprites, photo-sampled petal morph, spiral camera, UnrealBloom). The reel is an edited composite beyond the public source.
3. **Pinterest / Magnific:** retro pixel-star fantasy garden — pixel night fields, cyan daisies yellow centres, pink/purple bushes, white pixel stars, four-point sparkles, bioluminescent flowers, sakura petal burst/beam, flower bloom burst. Inspiration only, recreate procedurally.
4. **Claude Code video-director skills** (GitHub): beat table, hook first 3s, held hero shot, punch-ins, speed ramps, morph transitions, easing/stagger/overshoot, deterministic timeline, QA contact frames.

## 3. Exactly how I want the scene
Full-screen, mobile-first, pure black behind her, NO editor, NO text, NO white circle ring, ~17–18s seamless loop:
1. **Heart symbol forms completely from flowers** — visibly forms (rim first, then inner blooms), dense, no dark gaps, held briefly. Subject fills 75–85% of frame height on phone, no empty black top third, tip not under controls.
2. **Zoom/skim across different flowers** — spiral dive, species close-ups (white daisy, pink cosmos, violet star, cyan lily, golden marigold), sakura petal beam drifting through.
3. **Cute butterfly lands on a white flower** — real close-up, slow wing open-close, bloom burst, then **flies upward**.
4. **Flock rises** — depth swarm like the reel frame, foreground large/soft/cropped, background tiny, slow flap + glide, banking, no jitter.
5. **Vortex lift** — petals/flowers/butterflies swirl up on the beat, sakura burst.
6. **They form her** — *every pixel is a petal/flower*: particle portrait, each particle a tiny petal (some tiny flowers) tinted by that pixel. NOT dots, NOT a photo under a dotted grid, NO CRT scanlines over her face. Pure black background. Eyes closed first, gentle float.
7. **Eyes open** — morph, blink honestly after. **Butterflies fly AROUND her** (orbit/edges/depth), **never on or across her face**. Sparse pink petals low at edges, golden sparks. Clean ending, seamless loop/replay.
Style: retro CRT/LED pixel-star where it helps (garden), soft pink/violet/cyan/blue/gold, cinematic bloom but never destroying her facial detail. Smooth eased camera, anticipation/follow-through, speed ramp into vortex. Android performance, adaptive quality, minimal icon controls, local her-photo upload retained.

## 4. Approved assets — reuse EXACTLY, never recreate
I approved these step by step; recreating similar versions already made me angry once. Import/copy exact modules/code/parameters; only camera, timeline, sequencing, transitions, compositing are new. If an exact module is inaccessible, STOP and report — do not silently recreate.
- `assets/01-flowers-step1.html` — Step 1 flowers, APPROVED amazing, frozen
- `assets/03-sakura-petal-assets.html` — sakura Burst/Beam/Bloom, APPROVED excellent
- `assets/05-cute-glow-butterflies-APPROVED.html` — cute butterflies, APPROVED 2026-12-28
- `assets/04-magical-garden-portrait.html` — first portrait build, APPROVED amazing, do not disturb
- `assets/02-butterflies-step2.html` — earlier butterflies (superseded by cute ones for the scene)
- `final/index.html` — current good final, do not disturb; new work separate until I approve

## 5. What we are missing / errors & bugs (verify each frame by frame)
1. **Scene v2 (`final/02-scene-v2-bad.html`) judged BAD by me.** Diagnose it yourself; do not trust its builder's claims. One audit said mobile heart cropped/sparse with empty interior; builder claimed that was mid-forming. Settle it with captures at 390×758/844.
2. Full-screen recomposition failure in earlier cut: removing editor only pulled camera back (frameK up to 1.62×) → empty black top ~35% mobile, heart low, tip under controls.
3. Mobile density halved (0.55×: rim ~94/inner ~275/meadow ~121 vs desktop 170/500/220) then field stretched 1.55×/2.6× → gaps enlarged, white rim dominates, Y-shaped notch/tip.
4. Heart never visibly formed: uBloom started 0.84, effectively fully open at frame one.
5. Portrait read as photo under dotted grid: overlapping points (size spacing×1.3) + CRT overlay 0.45 + elliptical white flower ring (ring since removed) + cropped butterflies intruding at face height + confetti below + face small/dark.
6. Pacing: 22s vs reel 17–18s; form done 12.8s, eyes open 16.5s, long static hold, hard seek(0) loop restart.
7. White-daisy landing had no real close-up; hero butterfly too small in wide frame.
8. Earlier butterflies not cute enough: too solid/sharp/pointed/detailed vs reel's translucent round rim-glow membranes. Cute v2 approved, but hero outline cleaner/more symmetrical than reel's blurry membranes.
9. Animation corrections needed: constant/fast flap, jitter, sharp turns, weak easing, camera/composition not recomposed per layout, ending clutter.
10. Unverified paths: ending frame capture, eyes-open moment, photo upload, sliders, real-device FPS (tests used software WebGL). Capture opening, forming, complete heart, skim, landing, takeoff, swarm, vortex, forming her, eyes closed, eyes open/ending, loop point — mobile + desktop — before claiming anything.
11. Leftover chrome: progress bar, always-visible controls overlapping subject, unused font request.

## 6. What I want from you, Claude
1. Watch the reel frame by frame; write your beat table (timestamps, camera, layout, transitions, colours, butterfly size/count feel, vortex, portrait, eyes, loop).
2. Run all HTML files; compare each asset and both finals against the reel and §3, frame by frame, mobile first.
3. Tell me honestly: what is good, what is bad, exact timestamps/frames, root causes in code.
4. Build the corrected scene in a NEW file reusing exact approved modules, satisfying §3. Do not disturb approved/good builds.
5. Verify with captured frames at every beat; report remaining gaps plainly. Satisfy me — you know what I want now.
