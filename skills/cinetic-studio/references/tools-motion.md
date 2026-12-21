# Motion choreography tools in full

Word/image exchange, type on a moving edge, and contour/material/imprint examples. Core commands are in [tools.md](tools.md).

Run commands in the film project; substitute the absolute path to this skill's `scripts` directory for `<S>` and quote paths with spaces.

## Choreograph a line and a change of shape

For a launch, start with [the shot method](launch.md). The optional [motion functions](../scripts/motion.py) handle exact positions on screen. They have no built-in visual style. Put `<S>` on `sys.path` as in the examples. The type example expects a verified regular sans font. The outline example uses NumPy only.

### Exchange a word and an image at native scale

This example makes physical room for a printed image in a short line. It holds a common baseline, centers the visible group using the true ink, exchanges the middle item at frame 90 and lets the outer words release. It returns positions across the whole shutter. Replace the words and timing with the chosen material. Draw a real prepared image or animation into the returned rectangle after the cut. For a different aspect ratio, compute the height from the source width.

```python
import sys
sys.path.insert(0, "<S>")
import lettering as lt
import motion

face = "fonts/Regular.ttf"
words = [lt.shape(face, x).place(66, 0, 562) for x in ("Print", "this", "again")]
old_w = words[1].ink[2] - words[1].ink[0]


def print_exchange(canvas, paint, seconds, frame):
    switch = motion.exchange(seconds * 60, (76, 90, 108), old_w, 202, clearance=14, latch=frame)
    slots = motion.row([words[0], switch.width, words[2]], 960, gap=21, safe=(192, 1728))
    for k in (0, 2):
        canvas.save()
        canvas.translate(slots[k].dx, 0)
        canvas.drawPath(words[k].path, paint)
        canvas.restore()
    middle = slots[1].center
    if not switch.new:
        canvas.save()
        canvas.translate(middle - words[1].anchor()[0], 0)
        canvas.drawPath(words[1].path, paint)
        canvas.restore()
        return None
    y = 540 + 13 * (1 - switch.resolve)
    return middle - 101, y - 73, middle + 101, y + 73
```

Run the width test on every frame, including the widest anticipatory gap. Clip only within the intended parent. For a translating subject, write its true projected width into the layout at each subframe. The layout accepts an array of different gaps. For right-to-left copy, pass already shaped runs in visual order. Keep connected scripts and ligatures together. Design the entire line in its target language.

### Let a line of type travel with the material

Suppose a strip of paper feeds through a scanner. The printed name follows the paper until the ink separates. During the bend, keep a word rigid and derive its position from the actual curved edge. The distance is in output pixels. A short physical span responds to small turns. A span near the word width lets a whole word bank gently. Shape first, then move the ink with a single pose. This preserves kerning, connected letters and the thickness of the strokes.

```python
import sys
sys.path.insert(0, "<S>")
import numpy as np
import lettering as lt
import motion
from stage import Pose

face = "fonts/Regular.ttf"
x = np.linspace(80, 1840, 481)
edge = motion.Polyline(np.column_stack((x, 560 + 69 * np.sin(x / 343))))
run = lt.shape(face, "Paper").place(62, 0, 0)
anchor = run.anchor(0.5, 1)
width = run.ink[2] - run.ink[0]


def on_paper(progress):
    px, py, theta = edge.pose(330 + progress * 1060, width, offset=-20)
    return Pose.focus(anchor, (px, py), angle=theta)


# Test projected ink against a fixed scanner control throughout the movement.
times = np.linspace(0, 1, 481)
bounds = [on_paper(float(t)).corners(run.ink) for t in times]
control = Pose().corners((1034, 702, 1196, 780))
gaps = motion.quad_gap(bounds, control)
tightest = int(gaps.argmin())
assert gaps[tightest] > 12, (times[tightest], gaps[tightest])
```

Draw with the pose translation and angle in radians. A positive offset points down for a left-to-right horizontal path. `edge.at(s)` returns the point alone. `edge.pose(s, footprint)` also accepts arrays of distances. An open path rejects travel beyond its end. For a wheel or a continuous loop, pass `closed=True` and let distance continue through the seam. Use `np.unwrap` before interpolating a series of returned angles.

`quad_gap` checks convex projected bounds in perimeter order. Zero means contact, a negative gap means overlap and a positive value is the nearest distance. Sample the full shutter where movement is fast. Include the outer stroke, bevel or shadow when it matters. Test the interval around the tightest pose again at higher density. Keep intentional crossings explicit, with the right occlusion order. The gap describes the bounds. A counter or other transparent opening still needs an ink-level check.

### Change a printed shape into an opening

Pin real points on the outgoing contour to corresponding points on the next one. Use the same coordinates on each side of the edit, including any parent transforms. Set one to four important landmarks by their **vertex indices**. The first pair establishes a seam. The paths close automatically. A repeated last vertex matching the first is ignored.

```python
import numpy as np
import motion

label = [(760,466),(1160,466),(1160,614),(760,614)]
opening = [(817,415),(1082,415),(1136,469),(1136,665),(817,665)]
edge = motion.contour(label, opening, pins=[(0,0),(1,1),(2,3),(3,4)], spacing=4)
arrival = 2.4 + (edge.start[:, 0] - 760) / 400 * .08


def opening_at(t):
    phases = motion.sweep(t, arrival, duration=.27, attack=.36)
    return edge.at(phases)


for t in np.linspace(2, 2.55, 60):
    assert motion.area(opening_at(t)) > 0
assert np.allclose(opening_at(2.6)[list(edge.pins)], np.array(opening)[[0,1,3,4]])
```

The algorithm pairs normalized arc lengths between landmarks, keeping the vertices of each source at the endpoints. Winding is aligned automatically. An outline with holes needs a separate loop for each counter and the right fill rule. Inspect the intermediate poses. Signed area alone cannot detect self-intersections. Reposition pins, stage a covered cut or use a true solid if the intermediate form folds incorrectly. A scanned or animated material needs its own space. The outline can clip that space without stretching its contents.

### Lead with the change in material

Use actual field values, for example distance from a physically moving edge or the order in which ink reaches the surface. Precompute them outside the render loop where possible. Return coverage and an optional narrow response that disappears at both endpoints. Keep both confined to the actual subject.

```python
import motion
import numpy as np

def reveal_print(arrival_map, paper_mask, t):
    fill, front = motion.ridge(arrival_map, t, softness=1.5, band=2.2)
    return fill * paper_mask, front * paper_mask

y, x = np.indices((96, 160), dtype=np.float32)
order = np.hypot(x - 58, y - 45)
mask = (y >= 7) & (y < 89)
ink, wet_edge = reveal_print(order, mask, .52)
assert not wet_edge[0].any()
offset = motion.center_mark([(12, 5, 96, 89), (112, 16, 375, 77)], frame=(1920,1080))
```

Use floating-point masks in [0,1]. The field, softness and band width share units. For a hard cellular arrival, [stage.reveal_mask](../scripts/stage.py) applies an ordered reveal over the cells of an existing mask. Use the moving band only for a material consequence. A generic bright outline is rarely necessary. For the final signature, pass tight visible bounds to `center_mark`. Apply its returned translation to the group exactly once. Set the settled position at the last clear pose and keep it through the closing hold.

### Let the tip leave the mark

One frame of fast motion can move the tool dozens of pixels. Stamping once per frame leaves gaps. Animating a separate wipe can put the ink ahead of the tool. Use `motion.imprint` to solve when the moving tip first touches each sample. Feed the same path to the tool and the mask. For a flexing bristle, record its end after deformation. If the page moves, work in coordinates attached to the page and project the result with it.

```python
import motion

# Absolute frame, x, y and contact radius, with one list per bristle or stroke.
tips = [
    [(56, 703, 488, 2), (60, 785, 453, 8), (67, 972, 486, 0)],
    [(56, 701, 501, 1), (60, 782, 469, 3), (66, 944, 492, 0)],
]
paper = motion.imprint(tips, (300, 80), origin=(690, 435), samples=2)
ink, glint = paper.at(60.25, develop=.4, wet=3)
assert ink.shape == glint.shape == (80, 300)
assert ink.any() and glint.any() and not ink[:, -70:].any()
assert not paper.at(72, develop=.4, wet=3)[1].any()
```

Bake once. Sample `at` with the actual fractional exposure time. Coverage rises over `develop`. The second mask decays over `wet` after that. Both use the time units of the input. Mix the pigment with the first mask and let the second affect surface roughness or reflected light. The second mask already includes coverage.

Positions and radius interpolate linearly. Sample curves more densely at bends. Split the list on every lift and make a separate imprint for a new coat. Every pass over an existing mark within one imprint keeps the earliest contact. Use a tight crop. At two samples per axis the cached times alone take about 63 MiB for a full 1080p surface.

