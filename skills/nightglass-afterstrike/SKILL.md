---
name: nightglass-afterstrike
description: Nightglass Afterstrike, eleven procedural characterless attacks for Three.js and WebGL 2 with editable GLSL, synthesized stereo sound and timed hit markers. Use for game VFX, cinematic attack effects, shader effects, motion design references and dadmor video VFX ideas.
---

# Nightglass Afterstrike

Source: github.com/kevintngo/nightglass-afterstrike, MIT, Kevin Ngo. Audited 2026-12-18, no injected instructions.

Eleven attacks in two collections:
- Afterstrike III, five stages: Crownfall, Razor Noon, Slipstitch, Split Second, Afterbell. Guide docs/Afterstrike-III.md, GLSL source/iii/fx/glsl, sound source/iii/fx/synth.mjs.
- Afterstrike II, six attacks: Silk Reaver, Choir Rail, Paper Tempest, Fault Engine, Thorn Rush, Star Manta. Guide docs/Integration.md, GLSL source/fx/glsl.

Use in a game: build with npm ci and npm run build, Node 22.12+, copy dist/afterstrike-iii.mjs into a project with three@0.187.0, createPlayer(scene, {onHit}), warm, cast, update each tick, dispose on unload. Viewer: open dist/index.html offline, A plays all.

For dadmor: borrow timing, hit-marker structure, GLSL looks and synth sound design for reels and outro VFX. Brand palette navy, violet, neon green.
