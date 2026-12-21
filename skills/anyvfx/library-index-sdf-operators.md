# GLSL Library — SDF Operators, Domain, Architecture

Full per-function signatures, ranges, caveats and uses for these modules. The module map, the contracts that apply across modules, and how to search and bundle functions are in `~/workspace/custom-skills/anyvfx/vendor/shader-skills/skills/shader-art-coding/references/library-index.md`.

## operators

operators: combine distances (booleans, smooth blends, chamfers, stairs) and reshape them (round, onion, extrude, revolve, elongate). Arguments a, b are distances already evaluated at the same point. Exactness: union (min) is exact outside but too deep inside; intersection and subtraction (max) are exact inside but underestimate outside. Smooth and decorative combinations are bounds. All stay Lipschitz <= 1, so raymarching is safe. When interior distances matter (inner-penumbra shadows, thickness, onion of a union), prefer an exact concave primitive (sdDeathStar, sdCutHollowSphere, 2D sdMoon/sdArc + extrude/revolve). Smooth unions are not associative: blend in a fixed order (torso, then limbs, then details). Smooth blend semantics in this library: k is the blend width in distance units. Shapes start blending when |a - b| < k.

- `float opUnion(float a, float b)` **bound** - Union of two shapes. *Use: combining parts.*
- `float opSubtract(float a, float b)` **bound** - Shape a with shape b cut out of it. *Use: holes, windows, carving, bites.*
- `float opIntersect(float a, float b)` **bound** - Region inside both shapes. *Use: clipping, lens shapes, trimming with half-spaces.*
- `float smin(float a, float b, float k)` **bound** - Smooth union (polynomial, C1). Blends where |a - b| < k, with a max bulge of k/4. *Use: organic joins (neck to head, limbs to torso), melting shapes, blobby forms.*
- `float smax(float a, float b, float k)` **bound** - Smooth intersection, the mirror of smin. *Use: soft clipping, rounded intersections, pillowy cuts.*
- `float smoothSubtract(float a, float b, float k)` **bound** - Smooth subtraction: a with b carved out, with filleted edges. *Use: eye sockets, nostrils, soft grooves, scooped bowls, worn edges.*
- `float sminCubic(float a, float b, float k)` **bound** - Smooth union with a C2 (cubic) transition, so specular highlights and normals have no visible seam. Blends where |a - b| < k, with a max bulge of k/6. *Use: close-up organic surfaces, glossy blends, fluids.*
- `vec2 sminBlend(float a, float b, float k)` **bound** - Smooth union that also returns the blend weight. Returns vec2(distance, weight), where weight is 1 when the result is fully a and 0 when fully b. Use the weight to mix material colors across the blend. *Use: skin-to-cloth transitions, color bleeding across blended parts, gradient-colored blobs.*
- `float opChamferUnion(float a, float b, float r)` **bound** - Union with a 45-degree chamfer of size r at the seam. *Use: machined parts, architecture, sci-fi panels, bevelled joins.*
- `float opStairsUnion(float a, float b, float r, float n)` **bound** - Union with n stair steps of total size r at the seam. *Use: terraces, stepped pyramids, ziggurats, layered rock, rice paddies.*
- `float opEngrave(float a, float b, float r)` **bound** - Engrave a groove of depth r into a, following the zero set of b. *Use: panel lines, carved text paths, seams, grout lines on a surface.*
- `float opRound(float d, float r)` **exact** - Round a shape by r. Grows it outward; shrink the inner shape by r first to keep its size. *Use: softening any primitive, pebbles from boxes, inflated look.*
- `float opOnion(float d, float t)` **exact** - Hollow shell of thickness 2t around the surface. Apply repeatedly for concentric layers. *Use: shells, pipes, rings, onion layers, outlines in 2D.*
- `float opExtrude(vec3 p, float d2, float h)` **exact** - Extrude a 2D distance d2 (evaluated at p.xy) along Z by half-length h. *Use: 3D text and logos, cookie cutters, coins from 2D shapes, extruded profiles.*
- `vec2 opRevolve(vec3 p, float o)` **exact** - Revolve around Y. Returns the 2D point to evaluate a profile at. Offset o moves the profile away from the axis. *Use: vases, bottles, chess pieces, lathe-turned objects, tori with custom profiles.*
- `vec4 opElongate(vec3 p, vec3 h)` **exact** - Elongate: stretch a shape by inserting a straight section of half-size h, keeping exact distances inside too. Returns vec4(q, w). Evaluate the original shape at q.xyz and add w:  sdSphere(e.xyz, r) + e.w  is a capsule. *Use: pills from spheres, long rounded boxes, stretched characters, stadium shapes.*

## domain

domain: transform the point BEFORE evaluating a distance (repetition, mirroring, polar sectors, folds, twist, bend). Rigid transforms (repeat, mirror, rotate, fold) keep distances exact. Twist and bend stretch space, so their results are only bounds after scaling (see each function). Repetition uses floor(x + 0.5) instead of round(): GLSL leaves round(0.5) implementation-defined, and round can return -0.0.

- `float domRepeatId(float p, float s)` / `vec2 domRepeatId(vec2 p, vec2 s)` / `vec3 domRepeatId(vec3 p, vec3 s)` - Cell index for repetition with period s (integer-valued; use with hash functions). *Use: per-instance variation: hash12(domRepeatId(p.xz, s)).*
- `float domRepeat(float p, float s)` / `vec2 domRepeat(vec2 p, vec2 s)` / `vec3 domRepeat(vec3 p, vec3 s)` - Infinite repetition with period s. Returns the local coordinate centered in its cell. Exact only while each instance stays inside its own cell. For instances that vary per cell or overhang, evaluate the 2 or 3 neighboring cells too (see `~/workspace/custom-skills/anyvfx/vendor/shader-skills/skills/shader-art-coding/references/sdf-library-guide.md`). *Use: forests, columns, tiles, crowds, star fields, city blocks.*
- `vec2 domRepeatLimited(vec2 p, vec2 s, vec2 lim)` / `vec3 domRepeatLimited(vec3 p, vec3 s, vec3 lim)` - Repetition limited to cells -lim..+lim on each axis (2*lim + 1 copies). *Use: rows of windows, fence posts, a finite grid of buttons, colonnades.*
- `vec2 domRepeatMirror(vec2 p, vec2 s)` - Mirrored repetition: every other cell is flipped, so shapes touching the cell border join seamlessly. *Use: tiled ornaments, symmetric wallpaper, seamless pipes and rails.*
- `vec2 domPolar(vec2 p, float n)` - Polar repetition into n sectors around the origin. Returns the point rotated into the sector centered on +X. Single evaluation: exact for shapes symmetric about their sector's center line. For asymmetric or per-sector-varying shapes, evaluate this sector and its neighbor and take the min (see `~/workspace/custom-skills/anyvfx/vendor/shader-skills/skills/shader-art-coding/references/sdf-library-guide.md`). *Use: petals, spokes, gears, clock marks, radial ornaments, columns around a tower.*
- `float domPolarId(vec2 p, float n)` - Sector index in [0, n) for domPolar. *Use: varying each petal, spoke or column.*
- `vec2 domPolarPair(vec2 p, float n)` - Neighbor-checked polar repetition: ids (in [0, n)) of the sector holding p and of the adjacent sector p leans toward. Evaluate the shape in both with domPolarSector and take the min. Use it when sectors vary (per-id length, tilt, color) or are asymmetric. It covers shapes of similar size that stay inside their own sector; a shape that reaches across its neighbor needs a wider search. *Use: varied petals, tilted fan blades, gear teeth of mixed sizes, uneven clock marks, radial crowds.*
- `vec2 domPolarSector(vec2 p, float id, float n)` - Rotate p into the frame of polar sector id (its center line on +X). domPolarSector(p, domPolarId(p, n), n) equals domPolar(p, n). *Use: the second half of domPolarPair: evaluate a sector's shape by id.*
- `vec3 domFold(vec3 p, vec3 n)` - Fold space across the plane through the origin with unit normal n. Points behind the plane are reflected. *Use: kaleidoscopes, symmetric creatures, KIFS fractals, mirrored architecture.*
- `vec3 domTwist(vec3 p, float k)` - Twist around Y: rotate XZ by k * y. Divide the resulting distance by L = a/2 + sqrt(1 + a*a/4), a = k * R, where R is the shape's max distance from the Y axis. Without that, the march overshoots. *Use: twisted columns, drills, licorice, DNA-like spirals, towels.*
- `vec3 domBend(vec3 p, float k)` - Bend in XY: rotate XY by k * x. Divide the resulting distance by about 1 + k * R (R = max |p.xy| of the shape). *Use: bent beams, arches from boxes, bananas, curved horns.*

## architecture

architecture: stable building parameters and filtered facade fields. These are massing/material helpers, not a mesh generator or a full shape-grammar engine. Keep the generated footprint inside its parcel.

- `vec4 buildingProfile(vec2 parcel, vec2 heightRange, vec2 halfWidthRange)` - Stable building profile: vec4(height, half-width, half-depth, roof style 0/1/2) from an integer parcel ID. Height and half-width ranges are ordered, positive world-space values. The same ID always gives the same profile. *Use: city blocks, towers, deterministic chunk generation, architectural massing.*
- `float facadeWindowMask(vec2 uv, vec2 fill, vec2 footprint)` - Box-filtered rectangular windows centered on integer facade coordinates. fill is the opening fraction per cell in [0,1]; footprint is the pixel's width/height in cell units. At large footprints it converges to fill.x*fill.y. *Use: distant city facades, office windows, floor bands, architectural grids without moire.* Range [0,1].
