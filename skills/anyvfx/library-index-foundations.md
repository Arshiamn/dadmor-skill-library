# GLSL Library — Foundations (common, hash, noise, pattern)

Full per-function signatures, ranges, caveats and uses for these modules. The module map, the contracts that apply across modules, and how to search and bundle functions are in `~/workspace/custom-skills/anyvfx/vendor/shader-skills/skills/shader-art-coding/references/library-index.md`.

## common

common: constants, rotation, remapping and shaping functions. Target: GLSL ES 3.00 (Shadertoy / WebGL2). Every function here is original and MIT licensed.

- `const float PI  = 3.14159265358979;`
- `const float TAU = 6.28318530717959;`
- `float saturate(float x)` / `vec3 saturate(vec3 x)` - Clamp to [0,1]. *Use: masks, weights, colors.*
- `float dot2(vec2 v)` / `float dot2(vec3 v)` - Squared length. *Use: cheap distance comparisons, SDF internals.*
- `mat2 rot2(float a)` - 2D rotation matrix. `rot2(a) * v` rotates v counter-clockwise by a radians. (cos, sin) is renormalized because GLSL ES leaves trig precision undefined: on SwiftShader and some mobile GPUs a raw cos/sin pair is far enough from unit length that rotations stop preserving distances. *Use: spinning parts, posing limbs, rotating octaves, camera roll.*
- `float remap(float x, float a, float b, float c, float d)` - Linear remap of x from [a,b] to [c,d] (unclamped). *Use: converting ranges, rescaling noise.*
- `float linearstep(float a, float b, float x)` - Linear ramp from 0 at a to 1 at b, clamped. *Use: masks whose falloff should not ease in or out.*
- `float cubicPulse(float c, float w, float x)` - Smooth bump: 1 at x == c, falling to 0 at |x - c| >= w (cubic). *Use: stripes, rings, highlights at one height, pulses in time.*
- `float expImpulse(float x, float k)` - Fast attack, exponential decay. Peaks at 1 when x == 1/k. *Use: heartbeat motion, impacts, flashes, plucked-string envelopes.*
- `float gain(float x, float k)` - Contrast curve on [0,1] that keeps 0, 0.5 and 1 fixed. k > 1 adds contrast, k < 1 flattens. *Use: tightening masks, adjusting animation easing.*
- `float parabola(float x, float k)` - 0 at x = 0 and x = 1, peak 1 at x = 0.5; k sharpens. *Use: petal width along length, leaf profiles, arches.*
- `float almostIdentity(float x, float m, float n)` - Returns x when x > m; smoothly bottoms out at n when x -> 0. Needs 2n < m. *Use: avoiding hard zero in falloffs, soft floor on thickness.*

## hash

hash: integer hashes and float wrappers for lattice ids. Naming: hashNM returns N floats from M inputs (hash12 = 1 output, 2 inputs). Outputs are in [0,1). The float wrappers hash INTEGER-VALUED inputs (cell ids, pixel coords, frame numbers). Fractional parts are dropped. That is deliberate: negative float -> uint is undefined in GLSL, and round() can return -0.0, which has different bits from 0.0. Converting through int avoids both. To hash a continuous value, scale it first. Do not use fract(sin(dot(p, k)) * 43758.5453): its result changes across GPUs and degrades at large inputs. Integer mixers are from Jarzynski and Olano, "Hash Functions for GPU Rendering" (JCGT 2020): pcg3d and pcg4d sit on that study's quality/speed frontier, and 32-bit integer math is bit-exact on every GPU, unlike sin().

- `uint pcgHash(uint v)` - PCG-style 1D integer hash. *Use: seeding, per-instance randomness, building other hashes.*
- `uvec3 pcg3d(uvec3 v)` - 3D integer hash, three decorrelated outputs. *Use: 3D cell ids, voxel jitter, (pixel, frame) noise.*
- `uvec4 pcg4d(uvec4 v)` - 4D integer hash, four decorrelated outputs (0 BigCrush failures in the JCGT study). *Use: (pixel.x, pixel.y, frame, sample) streams for stochastic sampling, 4D cell ids.*
- `float uintToUnit(uint h)` / `vec2 uintToUnit(uvec2 h)` / `vec3 uintToUnit(uvec3 h)` / `vec4 uintToUnit(uvec4 h)` - Map a uint to [0,1) using the top 24 bits, so the result can never round up to 1.0.
- `float hash11(float p)` - Random float in [0,1) for an integer-valued input. *Use: per-cell randomness, stable random per instance id.* Range [0,1).
- `float hash12(vec2 p)` - Random float in [0,1) for an integer-valued 2D input. *Use: per-cell variation (color, height, rotation), sparse spots, star fields.* Range [0,1).
- `float hash13(vec3 p)` - Random float in [0,1) for an integer-valued 3D input. *Use: per-voxel randomness, per-pixel-per-frame noise via hash13(vec3(fragCoord, iFrame)).* Range [0,1).
- `vec2 hash22(vec2 p)` - Random vec2 in [0,1)^2 for an integer-valued 2D input. *Use: Voronoi feature points, 2D jitter, random gradients.* Range [0,1)^2.
- `vec3 hash33(vec3 p)` - Random vec3 in [0,1)^3 for an integer-valued 3D input. *Use: 3D Voronoi points, random colors per cell, random directions.* Range [0,1)^3.
- `vec4 hash44(vec4 p)` - Random vec4 in [0,1)^4 for an integer-valued 4D input. *Use: per-pixel, per-frame, per-sample random numbers: hash44(vec4(fragCoord, iFrame, sampleIndex)).* Range [0,1)^4.
- `vec3 hash32(vec2 p)` - Random vec3 in [0,1)^3 for an integer-valued 2D input. *Use: per-tile random color, per-cell (offset, rotation, scale) triples.* Range [0,1)^3.

## noise

noise: value, gradient and simplex noise (2D/3D, analytic derivatives), fBm, turbulence and billow, domain warping, curl flow, Voronoi, dithering. Every function here is texture-free and original. The math follows the cited articles. Ranges are approximate unless stated. Noise built on integer hashes stays stable at large coordinates until float precision runs out (|p| around 1e5). Re-center long animations with mod/fract on time.

- `vec2 quinticFade(vec2 f)` / `vec3 quinticFade(vec3 f)` - Quintic fade 6t^5 - 15t^4 + 10t^3: C2-continuous interpolation weights for lattice noise. *Use: custom lattice noises, smooth cell interpolation.*
- `vec2 quinticFadeDeriv(vec2 f)` / `vec3 quinticFadeDeriv(vec3 f)` - Derivative of quinticFade: 30 t^2 (t - 1)^2. *Use: analytic noise derivatives.*
- `vec3 valueNoiseD(vec2 p)` - 2D value noise with analytic derivatives. Returns vec3(value, d/dx, d/dy). *Use: terrain base layers, cheap clouds, anything needing normals without finite differences.* Range value in [0,1].
- `float valueNoise(vec2 p)` / `float valueNoise(vec3 p)` - 2D value noise. *Use: soft blotches, low-frequency color variation.* Range [0,1].
- `vec2 latticeGradient(vec2 cell)` - Unit gradient for a 2D lattice point.
- `vec3 gradientNoiseD(vec2 p)` / `vec4 gradientNoiseD(vec3 p)` - 2D gradient (Perlin-style) noise with analytic derivatives. Returns vec3(value, d/dx, d/dy). Gradient noise has less grid-aligned blockiness than value noise. Prefer it for fBm. *Use: fBm, terrain with analytic normals, curl flow, marble and wood distortions.* Range value in about [-0.7,0.7].
- `float gradientNoise(vec2 p)` / `float gradientNoise(vec3 p)` - 2D gradient noise. *Use: general-purpose smooth noise.* Range about [-0.7,0.7].
- `vec3 simplexNoiseD(vec2 p, float rotation)` / `vec3 simplexNoiseD(vec2 p)` - 2D simplex noise with analytic gradient. Returns vec3(value, d/dx, d/dy). Sums three radial kernels (0.5 - r^2)^4 on a triangular lattice instead of blending four square-cell corners, so it has fewer axis-aligned artifacts than gradientNoise. rotation (radians) spins every lattice gradient: animating it gives flow noise that churns in place instead of sliding (Perlin and Neyret 2001). Scaled so |value| <= 1 exactly. *Use: flowing water and lava (animate rotation), ripples with analytic normals, isotropic fBm, swirling fields.* Range value in [-1,1].
- `float simplexNoise(vec2 p)` - 2D simplex noise. *Use: isotropic smooth noise, fBm layers without grid alignment.* Range [-1,1].
- `float latticeGradDot(vec3 cell, vec3 corner, vec3 f)` - Dot product of a hashed 3D gradient with the offset to its lattice corner.
- `const int FBM_MAX_OCTAVES = 12;`
- `float fbm(vec2 p, int octaves, float lacunarity, float persistence)` / `float fbm(vec2 p, int octaves)` / `float fbm(vec3 p, int octaves, float lacunarity, float persistence)` - Fractional Brownian motion over 2D gradient noise. Each octave is rotated to hide lattice alignment. persistence 0.5 is the classic look (H = 1). Lower is smoother, higher is rougher. *Use: clouds, terrain, dirt, roughness breakup, warping input.* Range about [-1,1].
- `float fbmLod(vec2 p, int octaves, float footprint)` - Screen-filtered 2D fBm with the same spectrum as fbm(p, octaves). Pass the pixel width in input lattice cells. Each octave fades between 4 and 2 pixels per cell. Unresolved bands contribute their mean (zero). *Use: distant rock grain, mineral strata, terrain snow masks, moving procedural materials.*
- `float erodedFbm(vec2 p, int octaves)` - Terrain fBm where each octave is damped by the accumulated slope, so detail settles in valleys and steep slopes stay smooth. This gives an eroded look without simulation. *Use: mountains, dunes, rocky ground.* Range about [-0.5,1].
- `float ridgedFbm(vec2 p, int octaves)` - Ridged multifractal: inverted |noise| creates sharp crests; each octave is weighted by the previous one, so detail gathers along ridges. *Use: mountain ridges, lightning-like veins, canyons, eroded rock, alien landscapes.* Range about [0,1].
- `float turbulence(vec2 p, int octaves)` / `float turbulence(vec3 p, int octaves)` - Perlin's turbulence: fBm of |noise|. The absolute value folds every zero crossing into a sharp crease, at every scale. *Use: fire, marble veins (sin(x + k * turbulence)), smoke wisps, electric glow, lava cracks, wind-torn clouds.* Range [0,1].
- `float billowFbm(vec2 p, int octaves)` / `float billowFbm(vec3 p, int octaves)` - Billowy multifractal: |noise| per octave makes puffy rounded lobes split by sharp creases (the inverse of ridgedFbm). Each octave is weighted by the previous one, so detail gathers on the lobes while the creases stay clean. *Use: cumulus and cauliflower tops, puffy smoke, foam clumps, rock piles, cotton, popcorn-like bumps.* Range [0,1].
- `float warpedFbm(vec2 p, float strength, int octaves, out vec2 q, out vec2 r)` - Two-level domain warp f(p + s*r), r = fbm(p + s*q), q = fbm(p). Writes the intermediate warp vectors so they can drive color. Cost is 5 fBm calls. *Use: marble, smoke, agate, alien skies, painterly backgrounds.* Range about [-1,1].
- `vec2 curlNoise(vec2 p)` / `vec3 curlNoise(vec3 p)` - Divergence-free 2D flow field: the curl of scalar gradient noise. Particles advected by it swirl without bunching up. *Use: smoke advection, flowing paint, hair/fur flow direction, wind.*
- `vec4 voronoi(vec2 p, float jitter)` - Cellular (Worley/Voronoi) noise. Returns vec4(F1, F2, nearestCell.xy). F1 = distance to nearest feature point, F2 = second nearest. nearestCell is integer-valued, so hash it for per-cell randomness. jitter in [0,1] (0 = regular grid). Searches 3x3 cells. F2 can be slightly off at jitter 1. *Use: cells, scales, stones, cracked mud (F2-F1), caustics, foam, sparkles.* Range F1 in [0, ~1.2].
- `vec3 voronoiBorder(vec2 p, float jitter)` - Exact distance to Voronoi cell borders, found in two passes: nearest point, then nearest bisector. Returns vec3(borderDistance, vectorToNearestPoint). Unlike F2-F1, the border distance is a true distance, so lines have constant width. *Use: cell walls, stained glass leading, cracked earth, giraffe and leaf-vein patterns, crackle glaze.*
- `float smoothVoronoi(vec2 p, float k)` - Smooth Voronoi: a soft-min of distances to feature points. Cells become blobs with no creases. k controls smoothness (large = sharper; around 8-32). Searches 5x5 cells so low k has no seams. *Use: organic cell clusters, bubbles, lumpy surfaces, skin pores.*
- `float hybridTerrainHeight(vec2 p, int octaves)` - Bounded hybrid terrain recipe: broad gradient fBm, warped ridged detail and cellular breakup. This is an artistic composition, not Musgrave's named hybrid-multifractal algorithm. Coordinates are warped before all three fields are sampled; octaves is clamped to [1, FBM_MAX_OCTAVES]. *Use: game heightmaps, rocky islands, biome elevation masks, alien terrain.* Range [0,1].
- `float interleavedGradientNoise(vec2 pixel)` / `float interleavedGradientNoise(vec2 pixel, int frame)` - Interleaved gradient noise: cheap per-pixel noise whose 3x3 neighborhoods are nearly stratified. Not a hash. pixel must be integer pixel coordinates (floor(fragCoord)). The frame overload animates it for accumulation and TAA. *Use: removing banding before 8-bit output, jittering ray start offsets, stochastic transparency.* Range [0,1).
- `float r2Dither(vec2 pixel)` - R2 low-discrepancy dither mask (plastic-constant sequence), folded by a triangle wave for an even spread. *Use: ordered dithering without textures, posterized and retro looks, sample offsets.* Range [0,1).

## pattern

pattern: tilings and antialiased procedural patterns. The filtered versions integrate the pattern over the pixel footprint (box filter), so floors and stripes stay clean in the distance with no supersampling. Filtering math follows https://iquilezles.org/articles/checkerfiltering/ and /filterableprocedurals/.

- `vec2 triangleWave(vec2 x)` - Triangle wave, the integral of a square wave. Building block for box-filtered patterns. *Use: writing new filtered patterns.*
- `float filteredChecker(vec2 p, vec2 w)` - Box-filtered checkerboard with unit squares: 0 or 1 up close, fading to 0.5 where squares are smaller than a pixel. Compute the footprint before any branching: w = fwidth(p) (or max(abs(dFdx(p)), abs(dFdy(p)))). *Use: floors, chessboards, test patterns, racing flags, tablecloths.* Range [0,1].
- `float filteredGrid(vec2 p, vec2 w, float n)` - Box-filtered grid lines (unit cells, line width = 1/n of a cell). Returns 1 on lines, 0 inside cells. *Use: blueprints, graph paper, tiles with grout, sci-fi floors, synthwave grids.* Range [0,1].
- `float filteredStripes(float x, float w)` - Box-filtered stripes along x with period 1 and duty cycle 0.5. Returns 0..1. *Use: awnings, candy, zebra (warp x first), barcodes, road markings.* Range [0,1].
- `vec4 hexGrid(vec2 p)` - Hexagonal tiling with unit spacing between neighboring centers. Neighbors sit left/right, so hexes are pointy-top. Returns vec4(local offset from the hex center, integer-valued hex id). *Use: honeycomb, scales, tiles, game boards, hex pixelation.*
- `float hexEdgeDistance(vec2 local)` - Distance from a hexGrid local coordinate to its hexagon's edge (0.5 at the center, 0 on the edge). *Use: hex borders, bevels, edge wear on tiles.*
- `float truchetArcs(vec2 p, float w)` - Truchet tiling of quarter-circle arcs, randomly flipped per cell. Returns signed distance to arcs of half-width w. *Use: maze-like ornaments, pipes, Celtic-style weaves, procedural circuitry.*
- `mat3 triangleTileWeights(vec2 p)` - Equilateral triangle containing p (unit edge). Each column holds integer lattice ID in xy, barycentric weight in z. *Use: stable per-vertex seeds for stochastic tiling of rock, leather, plaster or brushed metal.*
