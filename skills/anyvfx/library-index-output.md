# GLSL Library — Output (color, tonemap, volume, atmosphere, post, debug)

Full per-function signatures, ranges, caveats and uses for these modules. The module map, the contracts that apply across modules, and how to search and bundle functions are in `~/workspace/custom-skills/anyvfx/vendor/shader-skills/skills/shader-art-coding/references/library-index.md`.

## color

color: transfer functions, perceptual color (Oklab / OkLCh), palettes, luminance, blackbody light colors. Light, shade and mix in LINEAR color. Picked hex colors, cosine palettes and Shadertoy textures are sRGB-encoded, so decode them with srgbToLinear before lighting. Encode once at the very end with linearToSrgb.

- `vec3 srgbToLinear(vec3 c)` - Exact sRGB decode (EOTF): encoded [0,1] -> linear. *Use: decoding picked colors, palettes used as albedo, and texture samples.*
- `vec3 linearToSrgb(vec3 c)` - Exact sRGB encode (OETF): linear -> display [0,1]. Apply exactly once, after tonemapping. pow(c, 1/2.2) is visibly wrong near black (0.001 encodes to 0.013 here vs 0.043 with 2.2). *Use: final output.*
- `float luminance(vec3 c)` - Relative luminance of linear Rec.709 / sRGB color. *Use: desaturation, brightness masks, luminance-based effects.*
- `vec3 saturation(vec3 c, float s)` - Scale saturation around luminance: 0 = grey, 1 = unchanged, > 1 = more saturated. *Use: grading, fading distant objects, stylization.*
- `vec3 linearSrgbToOklab(vec3 c)` - Linear sRGB -> Oklab (L in [0,1], a/b around [-0.4, 0.4]). Matrices from Bjorn Ottosson (public domain / MIT). *Use: perceptual gradients, even-lightness palettes, hue and chroma edits.*
- `vec3 oklabToLinearSrgb(vec3 lab)` - Oklab -> linear sRGB. The result can fall outside [0,1] for saturated colors, so clamp after tonemapping. *Use: converting perceptual edits back for lighting or output.*
- `vec3 mixOklab(vec3 a, vec3 b, float t)` - Mix two linear colors in Oklab. Avoids the muddy mid-tones of RGB lerps and the hue detours of HSV. *Use: gradients, sky ramps, color transitions over time, blending materials.*
- `vec3 oklchToLinearSrgb(vec3 lch)` - OkLCh (lightness, chroma, hue in radians) -> linear sRGB. Hue sweeps keep lightness constant. L about 0.4-0.9, C about 0.05-0.2 stays mostly in gamut. *Use: harmonious palettes, rainbow ramps with even brightness, per-instance hue variation.*
- `vec3 cosinePalette(float t, vec3 a, vec3 b, vec3 c, vec3 d)` - Cosine palette a + b * cos(2 pi (c t + d)). Output is display-like (sRGB-ish), so decode it for albedo. Integer c values loop seamlessly over t in [0,1]. *Use: quick gradients, heat maps, psychedelic color cycling, per-id colors.*
- `vec3 blackbody(float kelvin)` - Approximate linear sRGB color of a blackbody at temperature kelvin (1000-15000 K), normalized to max channel 1. Uses the Krystek (1985) Planckian-locus fit -> XYZ -> sRGB. *Use: fire, embers, lava, stars, incandescent lamps, sunset light, molten metal.*
- `float braggPeakNm(float periodNm, float n, float cosIncidence)` - First-order peak wavelength for a periodic stack in air, using effective index n and layer period in nm. *Use: structural blue on butterfly wings, angle-dependent multilayer coatings.*

## tonemap

tonemap: map scene-linear HDR to display range. Every function here takes linear input (after exposure) and returns LINEAR [0,1]. Then apply linearToSrgb exactly once. Recommended chain: col *= exposure; col = tonemapAgX(col); col = linearToSrgb(col); add dither. Choosing: AgX (default) for 3D scenes, glows, fire, suns and volumes; its highlights roll off to white without hue skews. tonemapNeutral for 2D, product shots and palette-faithful work. ACES for the saturated filmic look.

- `vec3 tonemapAgX(vec3 c)` - AgX: log encoding plus a sigmoid inside an inset/outset gamut. Mid-grey 0.18 maps to about 0.5 display. Minimal implementation after Troy Sobotka's AgX and Benjamin Wrensch's polynomial fit (both MIT). *Use: default tonemapper for 3D, emissive glows, fire, neon, skies, clouds.*
- `vec3 tonemapAgXPunchy(vec3 c)` - AgX with the "punchy" look (more contrast and saturation) for stylized art. *Use: stylized 3D, saturated sunsets, toy-like renders.*
- `vec3 tonemapNeutral(vec3 c)` - Khronos PBR Neutral: leaves [0, ~0.76] almost untouched and compresses only highlights, preserving hue. *Use: 2D art, palette-faithful scenes, product renders, UI glow.*
- `vec3 tonemapACES(vec3 c)` - Stephen Hill's ACES fit (RRT + ODT, sRGB primaries). Contrasty and saturated; blues drift purple when very bright. Darker than AgX at the same exposure: multiply the input by about 1.6 to compensate. *Use: the classic "filmic game" look.*
- `vec3 tonemapReinhard(vec3 c, float white)` - Extended Reinhard on luminance: maps `white` to 1 and preserves hue. Simple and predictable. *Use: quick previews, soft low-contrast looks.*

## volume

volume: participating media (fog, smoke, clouds, haze). mu = dot(rd, l): the cosine between the view ray and the direction TOWARD the light, so forward scattering peaks when looking at the light. Integration follows Hillaire (Frostbite, SIGGRAPH 2015/2016); cloud tricks follow Schneider (Horizon Zero Dawn, 2015).

- `float phaseIsotropic()` - Isotropic phase function (scatters equally in all directions). *Use: dusty fog, thick smoke interiors.*
- `float phaseRayleigh(float mu)` - Rayleigh phase function. *Use: sky scattering by air molecules (blue sky).*
- `float phaseHG(float mu, float g)` - Henyey-Greenstein phase function. g in (-1, 1): > 0 forward (silver linings), < 0 backward. *Use: clouds (g ~ 0.6-0.85), fog glow around lights, underwater light shafts.*
- `float phaseDualHG(float mu, float gF, float gB, float w)` - Two-lobe Henyey-Greenstein: a forward lobe gF and a backward lobe gB, mixed by w (weight of the forward lobe). Keeps the silver lining while clouds lit from behind the camera still show detail. *Use: clouds, smoke lit from varying angles.*
- `float phaseCornetteShanks(float mu, float g)` - Cornette-Shanks phase (a better-normalized Mie approximation). g = 0.8 for atmospheric haze. *Use: sun halo in hazy skies, aerosols.*
- `float beerPowder(float d)` - Beer-Powder lighting term for clouds: 2 e^-d (1 - e^-2d), where d is optical depth toward the sun. Darkens cloud edges that face the light like powdered sugar. Not energy-conserving; use it on the direct term only. *Use: cumulus clouds, puffy smoke.*
- `void volumeStep(inout vec3 radiance, inout vec3 transmittance, vec3 sigmaT, vec3 inScatter, float ds)` - One energy-conserving step of volume integration. sigmaT is extinction per unit length (RGB for tinted media), inScatter is in-scattered radiance at this point (including sigmaS, phase and light), ds is step length. Accumulates into radiance and transmittance. Stable for dense media, unlike radiance += T * S * ds. *Use: any raymarched volume: clouds, smoke, fog, fire, nebulae.*
- `float distanceFog(float t, float density)` - Distance fog amount (0 = clear, 1 = fully fogged) for distance t. *Use: depth cueing, haze, underwater murk.*
- `float heightFog(vec3 ro, vec3 rd, float t, float a, float b)` - Analytic height fog for density a * exp(-b * y) along the ray segment [0, t]. Thick near the ground, thin above. Returns the fog amount in [0,1]. *Use: valley mist, ground fog, layered haze in landscapes.*

## atmosphere

atmosphere: skies and sun. simpleSky is a cheap artistic gradient. atmosphereSky is physically based single scattering (Rayleigh + Mie + ozone) with constants from Hillaire, "A Scalable and Production Ready Sky and Atmosphere Rendering Technique" (EGSR 2020). Distances are in kilometers to avoid float cancellation.

- `vec3 simpleSky(vec3 rd, vec3 sunDir)` - Cheap analytic sky: horizon-to-zenith gradient, darker ground below the horizon, sun glow lobes. Returns linear radiance (roughly 0-2; the glow can exceed 1 near the sun). *Use: quick backgrounds, reflections, fog color, stylized daylight.*
- `vec3 sunDisk(vec3 rd, vec3 sunDir, float angularRadius, float pixelAngle)` - Sun disk with antialiased edge and limb darkening (Neckel 1996). angularRadius in radians (the real sun is 0.00476; art often uses 3-10x). pixelAngle is the angular size of a pixel (about 2 / (iResolution.y * focal)). Returns a 0..1 shape tinted by limb darkening; multiply by a bright sun color (10-50). *Use: suns, moons (use a different tint), bright stars in skies.*
- `const float ATMOSPHERE_GROUND_KM = 6360.0;`
- `const float ATMOSPHERE_TOP_KM = 6460.0;`
- `vec3 atmosphereDensity(float h)` - Densities (rayleigh, mie, ozone) at altitude h km above the ground. *Use: custom atmosphere marches (aerial perspective, planet views).*
- `vec3 atmosphereExtinction(vec3 density)` - Extinction per km for the given densities. *Use: transmittance through air for sun color and aerial perspective.*
- `vec3 atmosphereSky(vec3 rd, vec3 sunDir, float viewHeightKm, float sunIntensity)` - Physically based sky radiance along rd for a viewer viewHeightKm above the ground, with single scattering (16 view steps x 8 light steps). sunIntensity about 20. Sunsets come out somewhat dark because multiple scattering is ignored; add a small ambient term if needed. *Use: realistic skies, sunsets, aerial perspective colors, planet-from-space views.*
- `float lunarDiskLight(vec2 xy, vec3 lightDirection)` - Lambertian light on the visible hemisphere of a projected disk. xy are in disk radii; +z faces the viewer. *Use: lunar phases, rotating terminators, distant moons and planets.*

## post

post: antialiasing helpers, supersampling offsets, lens effects, grain and dithering, all single-pass. Order of a finished frame: (per AA sample) exposure, vignette, grain -> tonemap -> average samples -> linearToSrgb -> dither. See `~/workspace/custom-skills/anyvfx/vendor/shader-skills/skills/shader-art-coding/references/rendering-pipeline.md`.

- `float fillAA(float d)` / `float fillAA(float d, float px)` - Antialiased fill of a 2D SDF: 1 inside, 0 outside, box-filtered across one pixel. Uses screen derivatives, so call it outside non-uniform branches and loops. For a fixed pixel size use fillAA(d, px). *Use: 2D shapes, icons, text-like strokes, UI, masks with crisp edges.*
- `float strokeAA(float d, float hw, float px)` - Antialiased stroke of half-width hw around the zero line of a 2D SDF. *Use: outlines, line art, rings, wireframes, contour lines.*
- `vec2 aaOffset(int i)` - Subpixel offset in [-0.5, 0.5)^2 for sample i of a supersampling loop (R2 low-discrepancy sequence). Better coverage than a regular grid for any sample count. *Use: AA loops: for (int i = 0; i < N; i++) { vec2 o = aaOffset(i); ... mainColor(fragCoord + o) }.*
- `float vignette(vec2 uv, float focal)` - Natural (cos^4) vignette for a pinhole camera: uv is the screen point, focal the camera focal length. Wider lenses vignette more. Multiply HDR color before tonemapping. *Use: photographic falloff, framing, cinematic looks.*
- `vec3 filmGrain(vec3 col, float amount, float n)` - Signal-dependent film grain: noise grows with sqrt(intensity), as photon noise does. n should be zero-mean noise (e.g. hash13(vec3(fragCoord, iFrame)) * 2 - 1). Apply in linear HDR before tonemapping. *Use: filmic texture, hiding banding, analog looks.*
- `vec3 ditherTPDF(vec2 fragCoord, int frame)` - Triangular-PDF dither of +-1 LSB for 8-bit output. Add AFTER linearToSrgb, right before writing fragColor. *Use: removing banding in skies, fog, vignettes and dark gradients.*

## debug

debug: visualize intermediate fields. The pack's DEBUG_MODE convention: 0 final render | 1 distance field / contours | 2 normals | 3 material ids 4 step count / depth | 5 masks / density | 6 lighting terms Declare it as   #define DEBUG_MODE 0   at the top of the shader. Shadertoy has no custom uniforms.

- `vec3 debugDistance(float d)` - Distance field as contour bands: warm outside, cool inside, white zero line. Bands are 0.1 units apart. *Use: checking SDF scale, smoothness, wrong signs, bad blends (kinked or bunched contours).*
- `vec3 debugNormal(vec3 n)` - Normal as RGB. *Use: spotting seams, flipped normals, noisy normals.*
- `vec3 debugIdColor(float id)` - Distinct color per integer id. *Use: material ids, cell ids, instance ids.*
- `vec3 debugHeat(float t)` - Heat ramp for a value in [0,1]: black, blue, magenta, orange, yellow, white. *Use: step counts (steps / maxSteps), depth, cost, any scalar mask.*
