# What a map does when its planes do not fit

> **Snapshot from 2026-12-04**, at the-advocate `f3247938` and the ports
> `8ea6b97f`, with Vampires Dawn. By Cardón, for
> [`what-a-map-does-when-its-planes-do-not-fit`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/what-a-map-does-when-its-planes-do-not-fit.md).
> The prototype was built with a throwaway change to the tools, on a
> branch that is not merged: see "What was hacked" at the end.

A map can need more planes than the console gives it: the ground, what
goes above the hero —the ChipSet's tiles marked so, and the decorative
events painted into the map—, a panorama, a fog or veil. Mode 3 has two
backgrounds and mode 1 three, at fewer colours (see [Mode 3 by
default](../internals/mode-3.md)). When they do not fit, every way out the
tools have costs something seen:

* **flattened**: what goes above the hero is drawn into BG1 with the
  ground, and each 8x8 cell it covers at least half of goes in front of
  every character, the rest behind them. Introhaus's bed (map 27) and
  Schauerwald's trees (maps 8 and 10, whose fog takes BG2) are drawn so;
* **objects**: the piece stays a sprite, in an object palette, and its
  colours come out a shade off the background's, cut along the cell's
  straight edge. taro found it worse than flattening on every map but the
  bed;
* **mode 1**: the layer above in BG2 of its own, at the cost of the
  ground's colours —Vampires Dawn's maps keep some 55 of 100-odd colours
  at 4 bits, against 96 at 8 (see [A panorama seen only through a band of
  the map](2026-12-04-a-panorama-seen-only-through-a-band.md))—;
* **the panorama baked or hidden**, or **the fog left out**.

taro's direction, on what to bring back: ideas weighed, and numbers only
where they decide —VRAM, object tiles and objects a line, CGRAM—.

> No necesitamos datos para todo, al menos no medidos.

## Summary

* **The object mask behind BG1 works, on both cores, and is the cheapest
  way out for a decorative event.** The piece is painted into BG1 below
  the hero and also kept as an object at priority 0, before the hero in
  OAM. Where the piece is opaque, the PPU gives the object pixel to the
  mask, which loses to BG1, and BG1 shows the piece in its own colours:
  the hero is hidden to the pixel, the piece never changes tone, and
  nothing is seen of the mask. On Introhaus's bed it draws what the
  objects drew, in the background's colours; bsnes and snes9x give the
  same frames to the bit. It costs nothing the decoration did not cost as
  an object.
* **For the ChipSet's own tiles above the hero the mask needs objects
  that do not exist yet**: one 8x8 mask per cell the piece covers in part,
  around each character that stands under it. At most four more slivers a
  line per character, against the 34 the console draws, and 33 to 153
  distinct shapes on the maps that have any. Feasible, and the same quirk;
  it is new runtime.
* **The fog is what flattens most.** Vampires Dawn has 36 maps whose veil
  —fog, clouds, rain's sky— takes BG2, and on 30 of them flattening puts
  more than `ABOVE_LOST_MAX` on the wrong side of the hero: Schauerwald's
  3,214 and 6,878 pixels, up to 55,585 on map 179. They go flattened
  anyway because no way puts a veil and a layer above together. **Mode 1
  under the veil** —the ground in BG1, the layer above in BG2, the veil in
  BG3 at 2 bits, the layout the `veiled` way already uses— would draw all
  of it to the pixel, at the ground's colours, under a fog that hides
  them.
* **The fog drawn without a layer** frees BG2 for free in VRAM, but its
  clouds go: an even haze or a vertical gradient (mock-up below).
* **Counting the decorations towards `ABOVE_LOST_MAX` sends one map of
  the 33 to mode 1**, 303, by two pixels. Thirteen of the 33 are veil maps,
  which have no mode 1 to go to; the rest stay under the line.

## The object mask behind BG1

### The quirk

Between objects, the console keeps at each pixel the opaque one with the
lowest OAM index, **with its own priority**, and only then compares that
priority with the backgrounds'. A low-priority object early in OAM
therefore hides a high-priority one behind it, and lets the background
through. Both cores do it:

* **bsnes**, `PPU::Object::run` in `sfc/ppu/object.cpp`: the line's tiles
  are fetched from the highest index down, and every opaque pixel
  overwrites both the colour and the priority, so the lowest index is what
  is left;
* **snes9x**, `DrawOBJS` in `gfx.cpp`: objects are drawn before the
  backgrounds into a depth buffer, and the first to claim a pixel keeps it
  at its own depth.

The order of the objects can be rotated by bit 7 of `OAMADDH`, which the
runtime leaves at 0 (fullsnes, "OAM Priority Rotation").

### How it is used

In mode 3, from the front: OBJ 3, BG1 high, OBJ 2, BG2 high, OBJ 1, BG1
low, OBJ 0, BG2 low. The characters go at OBJ 1 —above BG1 low, below
BG2 high, where the layer above lives when it has a layer— and the
events above the hero at OBJ 2 (`OBJ_PRIORITY` in mapdata's `objects.rs`).
On a flattened map the layer above is BG1 high, a whole 8x8 cell at a
time.

The mask:

1. the piece is painted into BG1 **low**, over the ground, as a
   decoration below the hero is;
2. the event stays a row of the table, **at OBJ 0**, with its own poses:
   its shape is its own drawing;
3. it is sorted where any event above the hero is, before the hero.

Where nobody stands under it, OBJ 0 is behind BG1 and the mask is never
seen. Where the hero is under an opaque pixel of the piece, the mask wins
the object pixel, loses to BG1, and BG1 draws the piece; where the piece
is transparent, the hero wins as always. The piece is in front of him to
the pixel, in the background's colours.

In mode 1 the runtime raises every object a step (`emit_object` in
`runtime/oam.s`), so the mask goes to OBJ 1, behind BG1 and BG2 low: the
same. On a veiled map the objects go on the subscreen with BG1 and the
same order holds there.

### What it costs

* **For a decorative event, nothing new**: the row, the OAM entry, the
  sprite tiles and the palette are the ones the event has as an object
  today; the piece's pixels go into BG1 as any decoration below the hero
  does, through the same CGRAM split check.
* **Objects a line**: the same as the object. A piece that only masks
  could skip OAM while no character is near it, which the prototype does
  not do.

### Where it breaks

* **A translucent piece**: the mask hides the hero whole where the
  piece is, and RM2k shows him at half through it. Those stay as they are
  painted today.
* **Objects after the hero in OAM**: the rain's drops and the sandstorm's
  grains are written last (`rain_oam` in `build_oam`), so under a mask
  they vanish. A drop is two pixels; it would show only on rainy maps
  with flattened pieces.
* **What is above the hero and further back in RM2k's order** goes after
  the mask and is hidden by it, which is what RM2k draws too: two events
  above the hero are drawn by Y.
* **Where BG1 is transparent under the piece** the mask's own colours
  would show. The piece is painted into BG1 with its opaque pixels, so
  this happens only if the CGRAM split drops the painting, and then the
  event is left an object at its usual priority.

### The prototype

![The hero walking down through Introhaus's bed: before, objects, mask, baked](images/2026-12-04-bed-mask.png)

A throwaway cartridge of Vampires Dawn with maps 10, 27 and 8, Valnar in
the party, and three builds of it: **before**, the tools of the day
(decorations painted into the layer above, flattened); **objects**, the
rule of `cardon-introhaus` (the opaque decorations above the hero stay
objects on such a map); and **mask**. The hero walks under the piece of
bed on map 27, left across it and down through it, and under the trees
and bushes at (14, 47) of map 10, with Select's walking through walls on
—so he blinks four ticks of every sixteen—.

* On the bed, **mask and objects hide the hero in the same pixels**, and
  the bed is drawn in the background's colours: the frame with nobody
  under it differs from the before build in 3 pixels and from the objects
  build in 27, the blanket's tone. Before, the hero's head is cut along an
  8x8 edge and a cell of the blanket goes behind him.
* On Schauerwald, crossing two decorations at (14, 47) and (14, 48),
  mask and objects are the same frames walking right, and differ in up to
  39 pixels walking up, the decorations' sprite colours; before differs
  from the mask in up to 238 pixels while the hero is under them. The
  ChipSet's own tiles around them still cut him by 8x8 in every build.
* **bsnes and snes9x** give the same frames to the bit at 15 bits on map
  27, in all three builds. On map 10 every frame of every build differs
  between them, across the whole screen: the fog's blend, not the mask.

**Not yet seen on the console**: the quirk is known from it, and the two
cores agree, but the prototype has not run on hardware.

## The ChipSet's tiles above the hero

A map's own tiles above the hero have no event to keep as a mask. The
same quirk needs objects built for them: **one 8x8 mask per cell the layer
above covers only in part**, put in OAM before the characters while one is
under it. Whole cells need none: they go to BG1 high as today, and a cell
with nothing above stays low.

Measured from each map's ChipSet and layer above, on the flattened and
veiled maps of Vampires Dawn (an upper bound: the converter draws some of
those cells into the ground when no character can reach them):

| map | cells covered in part | distinct shapes | most under a 24x32 character |
|---|---|---|---|
| 8 Schauerwald | 294 | 60 | 18 |
| 10 Schauerwald | 907 | 153 | 17 |
| 27 Introhaus | 70 | 35 | 10 |
| 91 | 2104 | 106 | 16 |
| 170 Tradan | 1374 | 114 | 16 |
| 179 | 4558 | 126 | 16 |
| 347 | 1981 | 81 | 20 |

What decides:

* **Objects a line**: a 24-pixel-wide character spans at most four 8x8
  cells, so four more slivers a line for each character under such a
  piece, of the 34 the console draws. Vampires Dawn already cuts
  characters on 58 crowded maps (its "Known issues"), so the masks would
  take their slivers only near a character, and first.
* **Object tiles**: the shapes are one bit each but go as 4-bit tiles, 32
  bytes. 150 shapes would be 4.7 KB of VRAM against the 256 to 384 sprite
  tiles a map has; uploaded on demand, the twenty around the hero are 640
  bytes, under the ~3 KB a map's vblank leaves.
* **Runtime**: a mask table per map —cell, shape— and a pass in
  `build_oam` before the hero. It is new code, and the place where the
  idea can still turn out costly.

## The other ideas

### The whole piece into objects

taro's "more into objects, not less": the whole tree, so the seam falls on
the drawing's own outline. On decorative events it is what
`cardon-introhaus` does already; it fixes the seam but not the tone, which
is what taro saw. For the ChipSet's tiles it means objects with the
piece's colours: the same tiles as masks but in colour, **and a palette**.
It breaks where the mask does not: on the 15 colours of an object palette
and on Vampires Dawn's palettes, which are full on its busy maps ("its 8
sprite palettes are taken" in the converter's log of Asgars Schloss; "the
map uses 4 sprite palettes … and they need 5 more" on Introhaus, whose
pictures are left out for it). The mask does the same work without a
palette.

### The same colours in an object palette

Reserving an object palette with the colours the piece has in the
background removes the tone. CGRAM cannot share an entry between halves,
but can repeat the colours. It costs one of the eight object palettes per
group of fifteen colours, and Vampires Dawn has none to spare on its busy
maps. Where a palette is free it is a good fix for a piece that has to be
an object anyway —one that moves, or a picture—; for a still piece the
mask makes it unnecessary.

### What the fog lets lose

Under a fog blended at half the ground's colours matter less. That makes
**mode 1 under the fog** the natural way for Schauerwald: the ground at 4
bits in BG1, the layer above in BG2 at 4 bits —its own layer, to the
pixel—, the fog in BG3 at 2 bits. It is the layout of the `veiled` way,
`panorama_veil` in [VRAM](../internals/vram.md), with BG2 holding the
layer above instead of a panorama; Schauerwald's maps are small (20x60
cells) and their flattened grounds have 37 and 69 colours. Its cost is
the one taro can judge by eye: the ground's colours, under the fog, and
the fog's at 2 bits.

### A fog without a layer

An even fog is a fixed colour blended at half (`COLDATA` and
`CGADSUB`), or a gradient with HDMA on `COLDATA`: no tiles, no tilemap,
and BG2 free for the layer above, in mode 3. What is lost is the clouds'
texture, which RM2k's fog has: in the mock-up, left today, middle the
average colour, right a gradient of each line's average.

![Schauerwald's fog: today, a fixed colour, a gradient](images/2026-12-04-fog-mockup.png)

### Introhaus's panorama baked

Introhaus's panorama shows only through two windows, and taro did not
notice it while playing; it takes BG2. Baked —drawn into the map as the
camera's first position shows it—, BG2 goes to the layer above and the
bed, with everything else above the hero, is drawn as in mode 3. What is
lost is the parallax through the windows. **It fits**: forced `baked` in
the prototype's cartridge, map 27 converts and draws the bed over the hero
as the mask and the objects do, in the background's colours, on both
cores (the last row of the picture in "The prototype"). Chajá measured that baking
did not fit VRAM on maps 77, 238 and 255, whose windows are wider. It is
one map's choice and costs something taro did not see; with the mask, the
bed does not need it.

### Counting the decorations towards `ABOVE_LOST_MAX`

Today the way is chosen without the decorations (`map.rs`), and they are
painted afterwards; counted, a map that crosses 1024 pixels on the wrong
side of the hero would go in mode 1, where the layer above is BG2.

The prototype's Wally says, for each of the 33 maps, what flattening puts
on the wrong side of the hero with its opaque decorations above him
painted into the layer above, and without; the difference, added to the
converter's own count of the release build:

| | maps | |
|---|---|---|
| over 1024 counted, and could go mode 1 | 1 | 303: 903 + 123 = 1,026 |
| a veil in BG2: no mode 1 for a veil | 13 | 10, 91, 133, 162, 166, 170, 181, 268, 270, 319, 320, 347, 395 |
| already `veiled`, mode 1 | 1 | 136 |
| under the line, counted | 18 | the rest: the most 318, 940 |

The decorations add 9 to 1,428 pixels a map: on a map without a veil
they are a few cells, and the line is drawn at four. The question it was
meant to answer —does mode 1 draw these maps better— is the colours of
mode 1, for one map. What crosses the line by thousands is the veil
maps', which the next table counts.

### The maps a veil flattens

A veil in BG2 leaves the layer above no layer: such a map goes flattened
whatever it loses, since mode 1 puts the panorama —here the veil— in BG3
behind everything. Of Vampires Dawn's 36, these lose more than
`ABOVE_LOST_MAX` (the converter's count, release build):

| pixels on the wrong side of the hero | maps |
|---|---|
| over 10,000 | 91, 166, 179, 181, 347, 372, 373, 395 |
| 2,000 to 10,000 | 1, 8, 10, 62, 133, 161, 170, 247, 319, 381, 384, 456 |
| 1,024 to 2,000 | 184, 266, 267, 268, 269, 270, 352, 380, 383, 385 |

Mode 1 under the veil holds the ground alone in BG1 —fewer tiles than the
flattened map the `veiled` way puts there—, and the layer above in BG2's
576 tiles of 4 bits, where the `veiled` way puts its panorama. Their
flattened grounds have 144 to 485 distinct 8x8 cells and 28 to 96
colours, counted on Adeleine's images; whether each fits next to its veil
is the converter's to say.

## The proposal

In order:

1. **The mask, for the decorative events above the hero on a flattened
   or veiled map** —the 33 maps of `cardon-introhaus`—, instead of
   leaving them objects. It draws what objects draw, in the background's
   colours, and costs what the object already costs; the bed is fixed by
   it. Converter only: Wally paints, mapdata gives OBJ priority 0. Left
   out: the translucent ones, as today.
2. **Mode 1 under the veil**, for the maps a veil flattens: 30 of
   Vampires Dawn's, Schauerwald among them, with the most to gain on the
   screen —55,000 pixels on 179 and 181—. What it costs is the ground's
   colours under the fog, which is taro's to judge: a prototype on 8, 10
   and 179 first.
3. **Masks for the ChipSet's tiles above the hero**, once 1 and 2 are in,
   for what is left: the flattened maps without a veil lose at most 1,024
   pixels each by the converter's own line. It is new runtime; worth it
   only if what is left is seen.
4. Not proposed: counting the decorations (one map, by two pixels); the
   fog without a layer (it loses the clouds, for what 2 does without
   losing them); the whole piece or a reserved palette (the mask does it
   without a palette); Introhaus's panorama baked (the mask fixes the
   bed; it stays available as a map's choice).

## What was hacked

* **the-advocate, `cardon-planes`** (from `f3247938`, with the
  `cardon-introhaus` rule merged in): Wally paints the opaque decorations
  above the hero on a flattened or veiled map into the lower layer and
  keeps them as rows with a `mask` flag, which the answer, the converter
  and mapdata carry to `npc_bytes` as OBJ priority 0. And a note per map
  with what flattening would put on the wrong side of the hero with them
  painted above.
* **the ports, `cardon-planes`**: Vampires Dawn's `planes` cartridge.

Neither is to be merged.
