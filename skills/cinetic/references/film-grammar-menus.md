# Film grammar menus: composition tags, openings, ground changes, spectacle, lockups

Detail for [film-grammar.md](film-grammar.md). Open when tagging beats, or picking an opening, a ground-change turn, the spectacle or a lockup.

## Composition tags

| Tag | What is in the frame | Typical use |
|---|---|---|
| `full-ui` | the product's UI as one component, large, camera 1.2-1.6x; one edge may leave the frame while the camera follows it | the core action |
| `macro` | one detail at 3-6x: a caret, a button, a number, a row | the moment of the action |
| `giant-type` | 1-3 words at 20-40 % of the frame height, alone; only a lone word of 280 px or more may crop, on one side | promise, claim, the result of a turn already shown |
| `type-on-surface` | words laid on an object or plane in perspective (a block's face, a floor, a card) | hooks, chapter titles |
| `ground` | one object or picture fills the frame, by any carrier (older beat sheets call it `flood`) | a join between places |
| `statement` | a line that must land: alone on a flat ground, over a calm area of a picture, or beside its object | a claim that answers what was just shown (the turn itself is an event, [story](film-grammar.md#story)) |
| `split` | two grounds or two states side by side (before / after, input / output) | proof, comparison |
| `quantity` | many of a thing (twenty documents, a hundred runs), by any spectacle in the menu (older beat sheets call it `wall`) | "all of it", scale |
| `panels` | a gutterless grid of 2-4 panels, each on its own clock (`motion/camera.md` 6.6) | the product doing several things at once |
| `object` | one hero object large, lit, turning (a device, a mark, a glass solid, a block) | reveal, climax |
| `surface` | the product's artefact landing inside another product (a message in a chat, a row in a tracker) | integrations |
| `stack` | a depth ladder or pile, tilted, nothing set over it | the problem (too much), history |
| `picture` | a photograph the user supplied or the product's own picture content, by the bar in [imagery](motion/imagery.md#house-rules) | the content the product acts on, the user's own world |

## Openings

Frame 0 is never empty and already moving; the story decides what is there (the hero, the cost already visible, the story's object, the first words, the mark in a sting). The opening shows one thing first, designed with care and held long enough to read, then a second, then more (escalation in film-grammar.md). Pick one:

- **The hero and the cost:** the person or object we follow with the cost already visible (a phone at 18:40 with 63
  unread, a bin lid's tally, a queue counter), in the product's UI or a designed object; a photograph only by the bar in
  [imagery](motion/imagery.md#house-rules), never a stock picture with a card laid on it.
- **Macro pull-back:** one detail at 3-6x pulls back in log space to the whole product (`motion/camera.md` 5.5). Only when
  that detail is the story.
- **Cut-on stack:** the category line in cut-on words, re-laid out to two lines (`motion/text.md` 1.1).
- **Hot question:** a short question builds word by word in born tint and re-centres (`motion/text.md` 1.2, 2.1).
- **Fast list hook:** one word per full-bleed still, 12-18 f each, hard cuts on hits (`motion/imagery.md` 8.1).
- **Drop-in:** the product's object falls into frame and lands with weight (`motion/turns.md` 5.1, `motion/camera.md` 7.3).
- **Four clocks:** panels of the product working, each on its own loop (`motion/camera.md` 6.6).
- **Giant cropped word:** one word at 40-60 % of the frame height pans through (`motion/text.md` 8.2).
- **Point to object:** a dot is born and becomes the first object (`motion/entrances.md` 1.3, `motion/turns.md` 5.8).
- **Blueprint:** the product's UI draws on as construction lines and fills (`motion/entrances.md` 1.9).

## Ground-change turns

Turns that change the whole frame at once (the rules are under Ground changes in film-grammar.md):

- **Dive** into an object whose inside is the new place (`DiveInto`; `motion/turns.md` 2.3).
- **Iris or grow** from the object the action happened on, ending with every corner covered (`GrowIris`;
  `motion/turns.md` 3).
- **The subject stays, the place changes:** a large subject (the card, the phone, the sentence) holds its spot while the
  new place assembles under it (`motion/turns.md` 9.1).
- **Movement through the cut** (`WhipGate`, `Shove`), or a **material bridge** in the film's own texture (`DotReveal`).
- **Flood from an object** (`Flood` in [kit.md](kit.md)): once in a film at most, and only when it covers the frame.

## Spectacle by claim

Pick by what the product claims:

| The product claims | Spectacle | What the shot is |
|---|---|---|
| quantity ("all of it", "every PR") | a wall, pulled back from | many real items, about 40 in view at the widest, one event crossing them (`motion/cards-ui.md` wall) |
| speed, automation | cascade | one action ripples through 20-40 objects in a chain, 4 f apart at first and accelerating, the camera riding the front (`motion/camera.md` 8.1) |
| variety ("anything you ask") | accelerating montage | 10-16 full-bleed examples on hard cuts at 7, 7, 5, 5, 4, 3, 3 f, each in a different composition (`motion/camera.md` 8.2) |
| works everywhere | object-lock swap | the artefact fixed at frame centre while 5-7 host worlds swap behind it at 4-6 f each (`motion/cards-ui.md` object-lock swap) |
| reach, in the world | scale-out finale | the product on 4-6 real surfaces, each shot a pull-back to 0.42-0.83 (`motion/camera.md` 3.3) |
| transformation | morph chain | one element becomes 5-8 things in a row with no cut (`motion/turns.md` 5.8) |
| a model, an engine | hero object in light | a lit 3D object, a beam splitting, or a tunnel of replicas the camera flies through (`motion/camera.md` 8.3) |
| places, pictures | imagery in type | letters as windows, the picture inside changing every 4-8 f (`motion/text.md` 7.1) |
| precision | the dive to the detail | three hard-cut steps (x4, x16, x64) down to the one digit, pixel or line it got right (`motion/camera.md` 8.4) |
| a platform with pillars | hub and dive | three objects visited by dives, snapping back to the hub between them (`motion/turns.md` 10) |
| a bold claim | type spectacle | a marquee pair or a giant type pan crossing the frame, the product held between the lines (`motion/text.md` 8.1-8.2) |

## Lockup ways

Pick the way that suits the signature:

1. **Glyph birth in light:** one glyph every 3 f, each born glowing and cooling to the ink (`motion/text.md` 10).
2. **Trim-path draw:** the mark draws itself while flying in large and blurred, then keeps shrinking (`motion/entrances.md` 5.4).
3. **Quarter-spin:** a hard cut mid-spin; the mark un-rotates from 60-84 deg, settles, creeps 5 % (`motion/entrances.md` 5.1).
4. **Swell and stop:** a hard cut to the ground; the wordmark swells to 1.22x on a long settle under one sheen; the music
   drops out for 0.7 s before the last kick (`motion/text.md` 10).
5. **Scale-jump to tiny:** the claim giant and cropped, then a hard cut to the same words small under the mark
   (`motion/text.md` 10).
6. **Bookend:** the opening device plays again, reversed or completed, and leaves the mark (film-grammar.md section 3.6).
7. **Out of a dive or a letter:** the camera snaps out of the object it went into, and that object is the mark
   (`motion/turns.md` 2.5).
8. **Gathered from the film's pieces:** only when the pieces are the signature device (its tiles, its handles, its strokes),
   never a wall that just had a wave (`motion/entrances.md` 5.3, 5.6).
9. **The closing line becomes the mark:** a letter or a word of the claim travels into the mark while the rest of the
   line leaves (`useGlyphBox` in [kit.md](kit.md) finds where it sits); never its punctuation. Not after a dive to a
   giant figure and the accent filling the frame, since that whole chain in every film is a tell ([taste.md](taste.md) 30).
10. **The mark over the payoff:** the mark settles small on the story's last image (the product's result, a designed
    scene, or a picture that passed the bar in [imagery](motion/imagery.md#house-rules)), which keeps moving; the mark
    stands on the image itself, never on a plate or card over it.
