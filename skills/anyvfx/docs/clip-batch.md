# The clip batch: 256 keyframe prompts

Every row in the detail files below is one request to Seedream 5.5 Edit, built from the template in
[`CLIPS.md`](CLIPS.md): the ability's name and action sentence, and the setting, style and camera it was staged
with. Read back from the author's fal request history. No media is stored here. To rebuild a prompt, take its row
from the detail file and put it into that template; `CLIPS.md` also records the endpoint, image settings and how
the keyframes became clips.

## Shape of the batch

16 categories of 16 abilities. The staging values come from fixed lists, so they repeat by design: 16 settings,
each used 16 times (once in every category); 8 styles, each used 32 times; 4 cameras, each used 64 times (four
in every category). All 256 ability names and action sentences are distinct. The full lists of settings, styles
and cameras are in [`CLIPS.md`](CLIPS.md); which combination each ability got is in the detail files.

## Index by category

Find the ability here, then open its detail file for the action sentence and staging.

- **Alchemy and status** ([`clip-batch-alchemy-to-space.md`](clip-batch-alchemy-to-space.md)): Adhesive Foam, Antidote Drop, Bleed Mark, Confusion Swirl, Corrosion Front, Dispel Dust, Growth Surge, Haste, Oil Slick, Petrify, Shrink Ray, Silence Field, Sleep Mist, Slow Hex, Tar Snare, Volatile Flask.
- **Tech and energy** ([`clip-batch-alchemy-to-space.md`](clip-batch-alchemy-to-space.md)): Circuit Cascade, Digital Phase, Drone Intercept, EMP Wash, Grav Anchor, Holo Glitch, Ion Recoil, Laser Lattice, Magnetic Sweep, Nanite Repair, Overheat Purge, Plasma Vent, Pulse Turret, Rail Discharge, Shield Recharge, Tractor Cone.
- **Light and restoration** ([`clip-batch-alchemy-to-space.md`](clip-batch-alchemy-to-space.md)): Aurora Veil, Beacon Lift, Blessing Rain, Cleanse Sweep, Guiding Fireflies, Halo Guard, Lightwell, Mercy Thread, Prismatic Ward, Purity Burst, Radiant Link, Respite Shell, Revive Spiral, Sanctuary Tiles, Sun Spear, Sunspot.
- **Space and time** ([`clip-batch-alchemy-to-space.md`](clip-batch-alchemy-to-space.md)): Clockwave, Comet Sling, Gravity Flip, Orbit Lock, Parallax Rift, Phase Door, Pocket Collapse, Recall Beacon, Rewind Field, Singularity Lens, Slow Bubble, Starfall Map, Stasis Box, Tidal Stretch, Time Skip, Wormhole Toss.
- **Shadow and spirit** ([`clip-batch-shadow-to-earth.md`](clip-batch-shadow-to-earth.md)): Curse Bite, Eclipse Bite, Fear Wave, Ghost Step, Grave Chill, Haunt Mark, Lantern Recall, Night Bind, Shade Dive, Soul Exchange, Soul Tether, Spectral Double, Spirit Bell, Spirit Flock, Void Scar, Wraith Pass.
- **Arcane geometry** ([`clip-batch-shadow-to-earth.md`](clip-batch-shadow-to-earth.md)): Arcane Staple, Counterspell, Fractal Bloom, Glyph Volley, Hex Fold, Lens Cast, Mana Overflow, Mana Siphon, Mirror Counter, Prism Split, Rune Relay, Sigil Stamp, Spell Unwind, Spiral Seal, Tessellate, Ward Inversion.
- **Sound and rhythm** ([`clip-batch-shadow-to-earth.md`](clip-batch-shadow-to-earth.md)): Bass Drop, Beat Parry, Chord Bloom, Crescendo, Drum Roll, Echo Chamber, Final Rest, Harmonic Lift, Mute Strike, Pulse Train, Resonant Shatter, Reverb Tail, Sonic Drill, Syncopation, Treble Cut, Tuning Fork.
- **Earth and growth** ([`clip-batch-shadow-to-earth.md`](clip-batch-shadow-to-earth.md)): Basalt Knuckles, Briar Gate, Crystal Rampart, Fungal Relay, Geode Break, Gravel Shot, Healing Canopy, Landslide Wake, Leaf Decoy, Mud Lock, Obsidian Fan, Root Uppercut, Sand Sink, Seed Barrage, Spore Puff, Thorn Lattice.
- **Stealth and traps** ([`clip-batch-stealth-to-frost.md`](clip-batch-stealth-to-frost.md)): Ambush Signal, Chime Alarm, Cloak Shimmer, Decoy Footfalls, Decoy Shatter, Flash Trap, Footprint Erase, Ink Cloud, Laser Trip, Pit Reveal, Poison Vent, Repulse Pad, Rune Snare, Smoke Screen, Tripwire Spark, Web Catch.
- **Storm and wind** ([`clip-batch-stealth-to-frost.md`](clip-batch-stealth-to-frost.md)): Arc Ladder, Ball Lightning, Capacitor Leap, Crosswind, Downburst, Dust Devil, Forked Return, Gust Relay, Sheet Flash, Slipstream, Sonic Crack, Static Trap, Storm Cage, Thunder Roll, Updraft Pad, Vacuum Blade.
- **Boss telegraphs** ([`clip-batch-stealth-to-frost.md`](clip-batch-stealth-to-frost.md)): Checker Burst, Clock Hands, Closing Corridor, Delayed Echo, Donut Hazard, Expanding Safe Zone, Falling Grid, Line Cleave, Mine Chain, Outward Knock, Spiral Hazard, Spread Markers, Stack Marker, Sweeping Sector, Tether Break, Wave Gap.
- **Frost and tide** ([`clip-batch-stealth-to-frost.md`](clip-batch-stealth-to-frost.md)): Brine Prison, Bubble Ward, Foam Step, Freeze Frame, Glacier Plow, Hail Stitch, Ice Bridge Cast, Icicle Drop, Pressure Geyser, Rain Needle, Rime Snare, Riptide Hook, Sleet Curtain, Snow Blind, Tsunami Lip, Undertow.
- **Movement and traversal** ([`clip-batch-movement-to-blade.md`](clip-batch-movement-to-blade.md)): Air Dash, Burrow Rush, Double Jump, Glide Turn, Grapple Snap, Jet Hop, Landing Roll, Phase Sprint, Portal Step, Rope Swing, Sand Surf, Slide Brake, Vault Wake, Wall Kick, Water Run, Zipline Boost.
- **Firecraft** ([`clip-batch-movement-to-blade.md`](clip-batch-movement-to-blade.md)): Ash Cyclone, Backdraft, Candle Volley, Cinder Whip, Coal Bloom, Ember Mine, Firebrand Mark, Firewheel, Flare Mortar, Flashover, Furnace Vent, Kiln Breath, Molten Lash, Phoenix Wake, Smoke Ignition, Wildfire Fork.
- **Impact arts** ([`clip-batch-movement-to-blade.md`](clip-batch-movement-to-blade.md)): Anvil Drop, Armor Dent, Counterweight, Fault Step, Final Knockback, Hammer Rebound, Heel Stamp, Knuckle Roll, Palm Bell, Pressure Cork, Quake Ladder, Rubble Clap, Shoulder Rush, Stagger Hit, Uppercut Lift, Wall Bounce.
- **Blade arts** ([`clip-batch-movement-to-blade.md`](clip-batch-movement-to-blade.md)): Aftercut, Blade Catch, Drawcut, Falling Guillotine, Finisher Flourish, Guard Sweep, Halfstep Lunge, Needle Flurry, Orbit Cutter, Petal Barrage, Reverse Grip, Ricochet Edge, Rising Split, Scissor Feint, Spiral Riposte, Twin Fang.

## Detail Files

Each file holds four categories (64 rows) as tables of Ability, Action, Setting, Style and Camera. Open the one
whose categories cover the ability you need, with `muse.read`.

- `~/workspace/custom-skills/anyvfx/docs/clip-batch-alchemy-to-space.md` — the 64 prompts for alchemy and status, tech and energy, light and restoration, space and time; open it when you need one of those abilities' action sentence or staging.
- `~/workspace/custom-skills/anyvfx/docs/clip-batch-shadow-to-earth.md` — the 64 prompts for shadow and spirit, arcane geometry, sound and rhythm, earth and growth; open it when you need one of those abilities' action sentence or staging.
- `~/workspace/custom-skills/anyvfx/docs/clip-batch-stealth-to-frost.md` — the 64 prompts for stealth and traps, storm and wind, boss telegraphs, frost and tide; open it when you need one of those abilities' action sentence or staging.
- `~/workspace/custom-skills/anyvfx/docs/clip-batch-movement-to-blade.md` — the 64 prompts for movement and traversal, firecraft, impact arts, blade arts; open it when you need one of those abilities' action sentence or staging.
