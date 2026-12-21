# GLSL Library — Scene (raymarch, intersect, relativity, camera, shading, water)

Full per-function signatures, ranges, caveats and uses for these modules. The module map, the contracts that apply across modules, and how to search and bundle functions are in `~/workspace/custom-skills/anyvfx/vendor/shader-skills/skills/shader-art-coding/references/library-index.md`.

## raymarch

raymarch: sphere tracing, normals, soft shadows and ambient occlusion for SDF scenes. SCENE CONTRACT: your shader defines   vec2 map(vec3 p)   returning vec2(distance, materialId). Packing the material into a vec2 avoids structs (WebGL forbids ?: on structs) and works with every helper here. Loops start at ZERO, a zero the compiler cannot prove. That stops it inlining map() into every loop, which keeps compile times sane and avoids WebGL compiler crashes on large scenes.

- `#define ZERO (min(iFrame, 0))`
- `const int RAYMARCH_MAX_STEPS = 256;`
- `vec3 raymarch(vec3 ro, vec3 rd, float tmin, float tmax, float stepScale)` - Sphere-trace from ro along unit rd between tmin and tmax. Returns vec3(t, materialId, stepCount). t is -1 on a miss. The hit threshold grows with t (about one pixel's footprint), so distant surfaces don't burn steps. stepScale is 1 for exact or bound fields. Use < 1 (e.g. 0.6) when map() has Lipschitz > 1 (displacement, warps, twist). *Use: every SDF raymarcher.*
- `vec3 calcNormal(vec3 p, float eps)` - Surface normal from 4 tetrahedral samples (cheaper than 6 central differences, and still centered). eps should scale with distance, e.g. 0.0005 * t: that filters distant detail and avoids sparkling. *Use: shading any SDF hit.*
- `float softShadow(vec3 ro, vec3 rd, float tmin, float tmax, float k)` - Soft shadow toward a light along unit rd. k controls sharpness (k is about 1 / light angular size: 8 soft, 32 hard). Uses the "closest approach between samples" estimate, which removes banding from sharp-cornered occluders. Returns 0 (full shadow) .. 1 (lit). *Use: sun shadows, contact shadows, penumbrae.*
- `float calcAO(vec3 p, vec3 n, float scale)` - Ambient occlusion from 5 distance samples along the normal. Compares the expected distance with the actual one. scale is the sampling reach in scene units (about 0.12 for a unit-sized object). Returns 0 (occluded) .. 1 (open). *Use: crevices, contact darkening, grounding objects on floors.*
- `float sdfThickness(vec3 p, vec3 n, float maxDepth)` - Thickness behind a surface point, estimated by sampling the SDF inside along -n (an "inverse AO"). Returns 0 (thin, light passes through) .. 1 (thick). maxDepth is the deepest sample in scene units. *Use: translucency, subsurface tint, wax and jade, glowing thin edges.*

## intersect

intersect: analytic ray-primitive intersections. Rays are ro + t * rd with unit rd. Use them for bounding volumes (clip the raymarch range to where the scene can be), exact floors and water planes, glass spheres and eyeballs, and cheap reflections. Formulas follow https://iquilezles.org/articles/intersectors/.

- `float iPlane(vec3 ro, vec3 rd, vec3 n, float h)` - Ray vs plane dot(p, n) + h = 0 (unit n). Returns t, which is negative when the plane is behind the ray or parallel to it. *Use: floors, water, mirrors, clipping marches to a ground plane.*
- `vec2 iSphere(vec3 ro, vec3 rd, vec3 c, float r)` - Ray vs sphere centered at c with radius r. Returns vec2(tNear, tFar), or vec2(-1) on a miss. Uses the precision-friendly form that measures from the closest point on the ray. *Use: bounding spheres, glass balls, eyeballs, planets, bubbles.*
- `vec2 iBox(vec3 ro, vec3 rd, vec3 b)` - Ray vs axis-aligned box centered at the origin with half-extents b (slab method). Returns vec2(tNear, tFar), or vec2(-1) on a miss. Works when the ray starts inside (tNear < 0 < tFar). *Use: bounding boxes for raymarching, glass cubes, rooms.*
- `vec2 iEllipsoid(vec3 ro, vec3 rd, vec3 radii)` - Ray interval for an axis-aligned ellipsoid at the origin with positive radii. Returns (-1,-1) on a miss. *Use: transparent sea creatures, squashable bubbles, bounded volume integration with a known optical path.*

## relativity

relativity: null rays in a Schwarzschild orbital plane, in units of the Schwarzschild radius.

- `vec2 nullOrbitRate(vec2 state)` - Derivative of (u, du/dphi), where u = Schwarzschild radius / ray radius. phi is the orbital angle in radians. *Use: light bending around a spherical nonrotating black hole, photon sphere diagnostics.*
- `vec2 nullOrbitStep(vec2 state, float angle)` - Advance a null geodesic by a fixed orbital angle with fourth-order Runge-Kutta. *Use: thin accretion disk crossings, black hole capture cones, critical orbit tests.*

## camera

camera: look-at frames, primary rays, field of view, thin-lens depth of field. Convention: uv = (2.0 * fragCoord - iResolution.xy) / iResolution.y, so uv.y spans [-1, 1] and aspect is kept.

- `mat3 cameraMatrix(vec3 ro, vec3 ta, float roll)` - Camera-to-world matrix looking from ro toward ta, with roll in radians. Columns are (right, up, forward). *Use: every 3D shader.*
- `float fovToFocal(float fovDegrees)` - Focal length (the z of the view-space ray) for a vertical field of view in degrees. *Use: matching a reference photo, wide (90) vs telephoto (20) framing.*
- `vec3 cameraRay(mat3 cam, vec2 uv, float focal)` - Primary ray direction for screen point uv. focal is about 1.5-2.5 for natural framing (see fovToFocal). *Use: every 3D shader.*
- `void thinLensRay(mat3 cam, vec2 uv, float focal, float aperture, float focusDist, vec2 xi, inout vec3 ro, out vec3 rd)` - Thin-lens depth of field. Moves the ray origin over a lens disk of radius aperture, and re-aims it so that points at distance focusDist stay sharp. xi is a pair of uniform random numbers in [0,1) (e.g. hash22 of the pixel and frame). Average many samples (AA loop or multipass accumulation). *Use: macro shots, product renders, cinematic focus pulls, bokeh.*
- `void orthoRay(mat3 cam, vec2 uv, float size, inout vec3 ro, out vec3 rd)` - Orthographic ray: parallel rays from a plane of half-height `size` centered on ro. *Use: isometric scenes, technical illustrations, flat diorama looks.*
- `float projectedErrorPx(float worldError, float depth, float focal, float imageHeight)` - Project a world-space transverse error into pixels at positive camera-space depth, with vertical FOV focal length. *Use: cluster refinement thresholds, selecting vegetation detail, silhouette error budgets.*

## shading

shading: BRDF terms and practical lighting models. Vectors are unit length: n = normal, v = toward the viewer (-rd), l = toward the light. Units are "artist units" with pi folded in: a light of color C lights a white Lambert surface facing it to C. Every function here returns radiance per unit light color, already including NoL. Physically based terms follow Filament (https://google.github.io/filament/Filament.md.html).

- `vec3 fresnelSchlick(float u, vec3 f0)` - Schlick Fresnel. u is VoH for lights and NoV for environment reflections and rims. f0 = 0.04 for dielectrics (plastic, skin, stone, water ~0.02); for metals f0 = base color. *Use: reflections that strengthen at grazing angles, rim brightening, water and glass.*
- `float distributionGGX(float NoH, float alpha)` - GGX / Trowbridge-Reitz normal distribution. alpha = roughness^2. *Use: specular highlight shape (inside specularGGX).*
- `float visibilitySmithGGX(float NoV, float NoL, float alpha)` - Height-correlated Smith visibility. Already contains the 1 / (4 NoL NoV) term. *Use: specular shadowing-masking (inside specularGGX).*
- `vec3 specularGGX(vec3 n, vec3 v, vec3 l, float roughness, vec3 f0)` - Microfacet specular for one light: pi * D * V * F * NoL (artist units). roughness is perceptual, in [0,1]. *Use: glossy plastic, metal, wet surfaces, car paint, ceramics.*
- `vec3 shadePBR(vec3 n, vec3 v, vec3 l, vec3 albedo, float roughness, float metallic)` - Complete metallic-roughness shading for one light (diffuse + specular, NoL included, artist units). Multiply by light color and shadow. Keep albedo around 0.05-0.7 (linear); brighten lights, not albedo. *Use: hero objects, product renders, anything that needs believable materials.*
- `vec3 envBRDFApprox(vec3 f0, float NoV, float roughness)` - Split-sum environment specular without a lookup texture (Karis 2014, after Lazarov). Multiply by the sky or environment color in the reflection direction. *Use: sky reflections on glossy surfaces, ambient specular.*
- `float wrapDiffuse(vec3 n, vec3 l, float w)` - Energy-conserving wrap diffuse: light wraps past the terminator by w (0 = Lambert, 0.5 = soft). *Use: skin, foliage, cloth, soft stylized shading, fur.*
- `vec3 hemisphereLight(vec3 n, vec3 skyColor, vec3 groundColor)` - Hemisphere light: sky color from above blended to ground color from below. *Use: ambient fill, outdoor sky light, studio fill.*
- `float translucency(vec3 n, vec3 v, vec3 l, float distortion, float power, float thickness)` - Fast translucency (Barre-Brisebois and Bouchard 2011): light passing through thin parts, seen from the back. distortion bends the light along the normal (0.2-0.5). thickness is 0 (thin) .. 1 (thick); see sdfThickness. *Use: leaves, ears, wax, jade, marble, backlit petals, jellyfish.*
- `float rimLight(vec3 n, vec3 v, float power)` - Rim light from the viewing angle: strongest at silhouettes. *Use: character separation from background, fresnel-like glow, stylized outlines.*
- `float diffusePatchWeight(vec3 point, vec3 normal, vec3 center, vec3 patchNormal, float area)` - Approximate diffuse form factor from a small, oriented patch to a surface point. Both normals point out of their surfaces. Area is in squared world units. The finite area softens near-field error. *Use: room color bleeding, emissive wall tiles, diffuse bounce from a coarse surface cache.*

## water

water: finite-depth wave dispersion, analytic wave derivatives, exact dielectric Fresnel and RGB attenuation. Units must agree: wavelength/depth/path in meters, gravity in m/s^2, extinction in 1/m. No textures or scene state.

- `float waterDispersion(float k, float depth, float gravity)` - Angular frequency sqrt(g*k*tanh(k*depth)) for finite-depth gravity waves. Nonpositive inputs are clamped. *Use: shallow coasts, ocean swell, lake waves with depth-dependent speed.* Range nonnegative.
- `vec4 waterWaveD(vec2 xz, float time, vec2 direction, float wavelength, float amplitude, float depth, float footprint)` - One sinusoidal wave: vec4(height, dh/dx, dh/dz, Laplacian). Direction is normalized internally; zero uses +X. wavelength > 0, amplitude in meters. footprint filters waves below 2-6 pixels; derivatives hold it constant. *Use: analytic water normals, layered swell/chop, curvature foam, finite-depth lake and coastal waves.*
- `float fresnelDielectric(float cosIncident, float etaIncident, float etaTransmitted)` - Exact unpolarized dielectric Fresnel for a positive incident cosine and positive refractive indices. Returns 1 for total internal reflection. Caller chooses etaIncident/etaTransmitted for the ray's side. *Use: air-water interfaces (1.0,1.333), underwater views (1.333,1.0), glass.* Range [0,1].
- `vec3 beerTransmittance(vec3 extinction, float pathLength)` - Beer-Lambert RGB transmittance exp(-extinction*pathLength). Negative extinction/path is clamped to zero. Use the refracted optical path, not vertical water depth. Attenuation alone does not add scattered light. *Use: depth-colored water, underwater visibility, tinted glass, homogeneous fog.* Range [0,1].
- `float currentBend(float heightFraction, float amplitude, float phase)` - Displace a rooted blade along the horizontal current, with zero offset and slope at its base. heightFraction is zero at the root and one at the tip. Amplitude uses world units; phase uses radians. *Use: kelp forests, sea grass, wind moving through reeds.*
- `float causticLace(vec2 p, float time, float footprint)` - Procedural caustic filaments on a receiving surface. Footprint is measured in input pattern units. *Use: rippled sand, submerged timbers, shallow pools, shafts meeting the floor.*
