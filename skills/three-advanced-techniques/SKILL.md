---
name: three-advanced-techniques
description: "Production-ready advanced three.js rendering techniques (WebGPU/TSL): Fast GTAO ambient occlusion, area-light shadows, fast bloom, motion blur, screen-space reflections, TAAU upscaling, precomputed lighting, and noodle/worm/reaction-diffusion simulations. Use when a three.js scene needs a higher-end look than stock materials and lights give, or when adding a simulation. Installs from npm, not from a repo clone."
---

# Three Advanced Techniques

A small npm library of production-ready advanced rendering techniques for three.js, built on `WebGPURenderer` and TSL (Three.js Shading Language). Each technique is a drop-in node for the WebGPU render pipeline. MIT licensed, v0.3.0 (verified on npm 2026-12-07). Demos and per-technique docs: https://three-advanced-techniques.com

## Install

```bash
npm install three three-advanced-techniques
```

Import one technique at a time:

```js
import { xeGTAO } from 'three-advanced-techniques'
```

Use it with three.js `WebGPURenderer`. This is a **WebGPU-only** library — it does not work with the classic `WebGLRenderer`. The dadmor site currently renders with WebGL (R3F + `preserveDrawingBuffer` hero canvas), so these techniques apply to a new WebGPU scene or a future WebGPU migration, not to the existing WebGL hero canvas.

## Techniques

### Rendering

| Technique | What it does | Import | When to use it |
|---|---|---|---|
| **Fast GTAO** (ambient occlusion) | Ground-truth-style AO that grounds objects and adds depth in crevices | `xeGTAO` / `XeGTAONode` | Any realistic scene; the single biggest realism jump for a product/architecture shot |
| **Area Light Shadows** | Soft shadows from rectangular area lights (with LTC) | `RectAreaLightShadow`, `rectAreaLTC` | Studio/product lighting, soft window light, neon panels |
| **Fast Bloom** | Glow around bright emissive areas, without the halo artifacts of naive bloom | `BloomNode` | Neon, emissive lion eyes, glowing dots, light strips |
| **Environment Lighting** | Image-based lighting via irradiance probes / sliced PMREM | `IrradianceProbeColumn`, `SlicedPMREMGenerator` | Grounding a model in a real environment, reflective materials |
| **Motion Blur** | Camera/object motion blur without visual artifacts | `MotionBlurNode` | Fast camera moves, spinning objects, cinematic feel |
| **Precomputed Lighting** | Baked AO / radiosity / self-shadow transfer for static scenes | `ContactOcclusion`, `PrecomputedAmbientOcclusion`, `PrecomputedRadiosity`, `SelfShadowRadianceTransfer`, `SelfShadowVisibilityMasks` | Static scenes where runtime cost must stay low; bake once, render cheap |
| **Screen-Space Reflections (SSR)** | Real reflections on floors, glass, metal | `SSRNode` | Wet floors, glass, polished surfaces |
| **TAAU** | Temporal anti-aliasing + upscaling (render low, display sharp) | `TAAUNode` | Performance: render at a lower resolution and upscale cleanly |

### Simulations

| Simulation | What it does | Import |
|---|---|---|
| **Noodles** | Soft-body noodle/strands simulation | `NoodleSimulation` |
| **Worms** | Worm-like soft-body motion | `WormSimulation` |
| **Reaction Diffusion** | Gray-Scott-style pattern formation on a surface | `ReactionDiffusionSimulation2D` |

## How to apply (three.js / R3F)

1. Confirm the scene uses `WebGPURenderer` (plain three) or R3F's WebGPU path. If the scene is WebGL, these techniques do not apply — use the `threejs-postprocessing` skill instead.
2. Pick ONE technique for the biggest win first (usually GTAO or bloom). Add it, measure frame time, then add more.
3. Read that technique's usage on https://three-advanced-techniques.com before wiring it in; each has its own setup and quality knobs.
4. Keep the dadmor constraints: the hero canvas stays WebGL with `preserveDrawingBuffer` (owner order). Do not convert the existing hero to WebGPU without the owner's explicit go-ahead.

## Limits

- WebGPU-only. Requires a browser with WebGPU; provide a WebGL fallback or a static image for browsers without it.
- v0.3.0, very new (created 2026-11-17, 29 stars). The API may change; pin the version in `package.json`.
- The repo was not cloned here (large, slow over the proxy). The technique list above is verified from the published npm package (v0.3.0) and the repo's public README. For the full examples and per-technique READMEs, see https://github.com/marcofugaro/three-advanced-techniques or install the npm package and read its `examples/` folder.

## See also

- `threejs-postprocessing` — the WebGL equivalent (EffectComposer, built-in renderer effects).
- `threejs-shaders` — custom ShaderMaterial / TSL node materials.
- `threejs-performance` — measuring frame cost before and after adding a technique.
