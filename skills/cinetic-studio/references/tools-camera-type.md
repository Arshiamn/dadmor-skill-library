# Camera and type tools in full

Camera poses, silhouette spacing, lettering checks and thumbnail stabilization, with worked code. Core commands are in [tools.md](tools.md).

Run commands in the film project; substitute the absolute path to this skill's `scripts` directory for `<S>` and quote paths with spaces.

## Keep the camera and event in agreement

Import `stage.py` into a project script. The camera helpers use pixels and radians. Each pose maps local coordinates into its parent. In a graphics API, apply translation, rotation, then scale to the drawing context so a point encounters the scale first. Prefer vectors or the project’s native camera for the actual drawing.

```python
import sys
sys.path.insert(0, "<S>")
import stage as st

press = st.frame(12, bpm=117, fps=60)
def camera(t):
    p = st.travel(t, .8, 1.57)
    z = st.zoom(1, 4, p)
    screen = st.arc(p, (1270,680), (1000,690), (960,540))
    return st.Pose.focus((1270,680), screen, z)

# Anchor a carried label, point or mask to the same selection.
world = camera(1.2)
tip_xy = world.point((1270,680))
handle = world.child(st.Pose(x=1260, y=672, angle=.09))
moved = camera(1.4)
local_in_new_parent = moved.inverse().child(handle)
# moved.child(local_in_new_parent) still describes the same world pose.
```

Use `Pose.match(a,b,c,d)` to map the local segment a–b to screen segment c–d for a cut. Use `track(t, [(0,0,0), (.7,550,340), (1.4,730,0)])` for a position that passes through 550 pixels at 340 pixels per second. Inspect the curve for overshoot. `arrive`, `settle`, `travel`, `zoom` and `arc` take normalized progress or explicit times as shown by their signatures.

For a contour with more points, `Pose.fit(local,screen)` finds a least-squares translation, rotation and uniform scale. Use points that correspond, in the same order. Check motion at the exchange too. A perfect position match can hide an abrupt stop.

```python
# A 300 × 122 selection becomes an illustration authored at half size.
rect = (1120, 612, 1420, 734)
tile = (0, 0, 150, 61)
cut = 1.2
def outgoing(t):
    return camera(t).corners(rect)

pose = st.Pose.fit(st.Pose().corners(tile), outgoing(cut))
local = camera(cut).inverse().child(pose)
def incoming(t):
    return camera(t).child(local).corners(tile)

gap = st.handoff(outgoing, incoming, cut)
assert gap["max_px"] < .01
print(gap["max_velocity_change"])  # pixels per frame at the fastest mismatch
```

For 3D supply the projected points from each real camera to `handoff`. Evaluate both sides at the same instant, in seconds. Use `point` and `velocity_point` to locate the offenders, indexed from zero. The estimate uses the two neighboring frames on each side. Compare the result against the local speed, acceleration and feature size. A change of direction is desirable at a bounce.

### Space moving silhouettes

The same center spacing can crowd two wide shapes and leave a hole between two narrow ones. Project every outline through the current camera. Measure the visible left and right edges in pixels. Exclude padding and soft shadows. Keep the intended sequence of subjects even if the rough paths cross.

```python
import stage as st

edges = [(180, 312), (306, 482), (616, 725)]
limits = (80, 880)
during = st.row_offsets(edges, 24, limits=limits)
rest = st.row_offsets(edges, 24, center=480, limits=limits)
blend = st.travel(31, 25, 40)
dx = [st.mix(a, b, blend) for a, b in zip(during, rest)]
placed = [(left+x, right+x) for (left, right), x in zip(edges, dx)]
assert all(b[0]-a[1] >= 24-1e-6 for a, b in zip(placed, placed[1:]))
```

Each result is a **translation in screen pixels** for the corresponding subject. Without `center`, neighbors already far enough apart can continue their own movement. The solver minimizes the sum of squared shifts under the minimum gap and optional limits. With `center` it packs the row with exact, equal gaps. Both solutions preserve the widths. Their blend in the range from zero to one keeps the minimum gap when computed for the same edges.

Compute both targets from fresh projections at each sample. Using the previous frame’s corrected positions as input creates drift. For vertical travel use top and bottom instead. A 3D renderer can unproject each corrected position at its original depth before drawing the subject and its shadow. Remeasure after any perspective change. An impossible fit raises `ValueError`. Recompose the frame or stage fewer objects. Plan intentional crossings separately with their own depth order, entry and exit.

## Keep type sharp through a camera move

For a Python vector scene, the optional `lettering.py` needs `skia-python` and `uharfbuzz`. Use a local sans TTF or OTF with the actual weight and character coverage. Shape each horizontal run as a unit. Place the resulting outline inside the same transform as its surface. For multiple scripts, bidirectional paragraphs, fallback or color fonts, use a full layout engine.

Run a type check before the first storyboard. Choose a new PNG path for each comparison.

```sh
python <S>/lettering.py --specimen type.png --text "Hi 04:25 AV gq" fonts/Regular.ttf fonts/UI.ttf
```

Rows follow the terminal list. Blue indicates a sans signal, orange calls for visual inspection. A face marked x is omitted from the sheet, the command exits nonzero and `shape` raises. The check uses the embedded family, [OS/2 family class](https://learn.microsoft.com/en-us/typography/opentype/spec/ibmfc) and [PANOSE](https://learn.microsoft.com/en-us/openspecs/office_file_formats/ms-doc/6063ca18-7f12-41bf-9e6b-eaaecdc315a0). Font metadata can be wrong or incomplete. Inspect every sample, especially roman capitals, punctuation, the number one and any substitution in code or UI. Repeat with the actual copy. Record family, file, license, selected axes and visual decision. Check the final pixels in other renderers too.

**New copy.** To place a short caption over a clean part of the frame, use a measured regular face. `size` is the nominal size at a 1080 px short edge. `y` is the vertical center as a fraction of height. The helper centers the visible outline horizontally, checks for a single line and preserves 10% horizontal and 9% vertical margins. Shorten text that fails to fit. Rebuild a wide composition for portrait.

```python
from lettering import shape, caption, font_report

placed = caption("fonts/Regular.ttf", "Take two", size=62, y=.55)
assert placed.fits((192, 97, 1728, 983))

def measured_label(file, text, baseline=540):
    # A variable face may support this weight. Static versions need the real cut.
    axes = {tag: (lo, hi) for tag, lo, _, hi in font_report(file).axes}
    setting = {}
    if "wght" in axes and axes["wght"][0] <= 450 <= axes["wght"][1]:
        setting = {"wght": 450}
    line = shape(file, text, axes=setting)
    return line.place(44, 960, baseline, align=.5)
```

For a variable face `font_report(file).axes` lists the tag, minimum, default and maximum. The axis values apply to both the HarfBuzz layout and the Skia outlines. Unavailable tags and values outside the supported range fail early. The report's `weight` and `width` give the OS/2 classes. Check a static file for the desired weight. The caption helper uses regular-to-medium settings and also samples the capital H if present. Some faces need manual verification. Inspect the result at real size.

**Native text.** Use the product's exact type metrics for its own controls. To extract a shaped word without losing the spacing, use `placed.select("word")` or iterate `placed.clusters`. Each piece exposes its positioned path, text, bounds, baseline, source index and measured outlines. [Visual effects and type](type-and-vfx.md) includes a pinned move through two editor views and a local reveal made with `st.reveal_mask`.

```python
import skia as sk
from lettering import shape

# A changing value keeps the same baseline and right edge every time.
def count(canvas, text, file):
    line = shape(file, text, features={"tnum": True})
    label = line.place(70, 1260, 568, align=1)
    assert label.fits((640, 450, 1290, 620), inset=12), (text, label.ink)
    canvas.drawPath(label.path, sk.Paint(Color=0xff121212, AntiAlias=True))
```

`line.width(size)` includes advances and spaces. `placed.ink` measures the actual curves. The box is left, top, right, bottom before any outer camera move. Check all values and kern-critical pairs in advance. Verify that the font implements tabular digits, then confirm the result by eye. A long label that fails at a legible size needs a better shot. Avoid shrinking an entire UI to rescue one line.

Check the moving camera as well as static text. Pass a function that projects the same local points at each time. This example uses the earlier camera, in seconds, and a label that should stay visible for the full move.

```python
box = (1120, 612, 1420, 734)
def witnesses(t):
    return camera(t).corners(box)

def exposures(t):
    n = st.sample_count(witnesses, t, fps=60, shutter=.42, spacing=2)
    return min(n, 32)  # Check the sample spacing on every capped section.

for i in range(48, 96):
    x, y, X, Y = camera(i/60).bounds(box)
    assert min(x, y, 1920-X, 1080-Y) >= 24, (i, x, y, X, Y)
```

Use `placed.ink` for text bounds. Keep first, last and nearest-edge frames for inspection. Pass `samples=exposures` to the renderer. Include the fastest visible part of each object. At a new shot use `cut=True` in the estimate and give that frame to `render` in `cuts`. Check the result at real speed.

At a speed of 125 pixels per frame, a .36 shutter exposes 45 pixels of travel. Six samples put copies of a stem 7.5 pixels apart. Twenty-three keep them under two pixels apart. Increase samples only around the fastest frames, or reduce exposure and check the new motion at speed. For fine features, test `spacing=1`. Keep a direct cut out of any velocity estimate.

### Stabilize moving thumbnails

When a detailed image shrinks on a tilted surface, some raster paths skip the expected mip filtering. Check the decoded detail against a small reference rendered at higher resolution and reduced by area. If rails, small type or highlights shimmer, try `raster_passes`. It picks adjacent cached resolutions and blends them as the screen size changes. It returns up to two `(width, height, opacity)` draws in the order required for source-over. The opacity of the two layers together equals the requested opacity.

Measure the two projected midlines in **output pixels**. Source images must be opaque. The example uses Skia and a caller-supplied `area(w, h)` that returns a resized Skia image. Cache those exact sizes per artwork. Generate each one with an area filter from the original, such as `cv2.resize(rgb, (w, h), interpolation=cv2.INTER_AREA)` when using OpenCV.

```python
import math
import skia as sk
import stage as st

def tilt_art(canvas, source_size, area, box, opacity=1.0):
    left, top, right, bottom = box
    cx, cy = (left + right) / 2, (top + bottom) / 2
    pts = canvas.getTotalMatrix().mapPoints(
        [(left, cy), (right, cy), (cx, top), (cx, bottom)]
    )
    def length(a, b):
        return math.hypot(a.x() - b.x(), a.y() - b.y())
    size = length(pts[0], pts[1]), length(pts[2], pts[3])
    dest = sk.Rect.MakeLTRB(*box)
    sampling = sk.SamplingOptions(sk.FilterMode.kLinear)
    for w, h, alpha in st.raster_passes(source_size, size, opacity):
        brush = sk.Paint()
        brush.setAlphaf(alpha)
        canvas.drawImageRect(area(w, h), dest, sampling, brush)
```

Keep the same bounds for both draws. Apply an antialiased edge or rounded clip once to the finished group. For transparent sources, interpolate the two premultiplied samples in one shader and composite once. For a steep angle, use GPU derivatives and anisotropic filtering across the surface. Keep controls, live text and pointers separate and draw them at final resolution.
