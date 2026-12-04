# A panorama seen only through a band of the map

> **Snapshot from 2026-12-04**, at the-advocate `28a430d7` and the ports
> `300d21d1`, measured on each port's release build of that day. By
> Chajá, for
> [`a-panorama-seen-only-through-a-band-of-the-map`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-panorama-seen-only-through-a-band-of-the-map.md).
> The study's own builds were made with a throwaway change to Wally, on a
> branch that is not merged: see "What was hacked" at the end.

A map that shows its panorama and draws above the hero goes in **mode 1**:
the ground at 4 bits in BG1, with five palettes of fifteen colours, and the
panorama at 2 bits in BG3 —see [Mode 3 by default](../internals/mode-3.md)
and `Way::Mode1` in Wally—. It does so even when the panorama shows only
through a band of the map. Asgars Schloss, Vampires Dawn's map 28, is the
case that asked the question: its panorama, a sky, shows only above the
castle's top wall, its first twelve RM2k rows of 120, and the whole castle
goes at 4 bits for it, its 181 translucent shades dithered.

taro, on 2026-12-04:

> el panorama solo se ve en la franja superior, de izquierda a derecha
> completamente, pero de arriba a abajo unos 10 tiles. El tema sería
> detectar cosas así estáticamente.

The two generic ways the task laid out:

1. **An HDMA split**: mode 1 on the screen's lines that can show the
   panorama, mode 3 on the rest. Both formats of the ground in VRAM, and a
   colour layout both modes take.
2. **The mode by the camera**: mode 3 while no cell that shows the
   panorama is on screen, mode 1 while one is, uploading the ground again
   at each change.

## Summary

* **Seven maps of the twenty in mode 1 show their panorama through a
  band**, found statically: Vampires Dawn 28 and 128 (the sky above a
  castle and a mountain, the first twelve rows), 77, 238 and 255 (windows
  in a wall, two or three rows), A Blurred Line 3 and Zounds 65 (two rows).
  Zounds 65 has 24 colours and keeps them all in mode 1: it would win
  nothing. The other thirteen show it on every row, or nearly.
* **Mode 3 keeps far more colours.** The five of Vampires Dawn keep 54 to
  60 colours in mode 1 and 96 in mode 3; split, the mode-3 part keeps 84 if
  the band's palettes waste nothing, 76 with today's band palettes.
* **Asgars Schloss' shades go blended at 84 and 80, and dithered at
  76.** The split wins taro's case only if the band's colours are packed
  so that they waste four entries at most: the band has 20 colours, which
  need two 4-bit palettes, and today's conversion spends 28 entries on
  them.
* **Option 1 fits in VRAM on the six with something to win, but on
  Asgars Schloss only by trading**: its 8-bit ground alone is 24 KB, and
  what is left for the panorama is 338 tiles of 2 bits, against the 630
  it has today —517 of them in the rows the band can show—. The other
  five leave the panorama its 768.
* **The split costs almost nothing per frame** —one HDMA channel writing
  one register on two to five lines— and channel 6 is free on these maps.
  **What it costs is the sprites' priority**: mode 1 and mode 3 order the
  objects against the layers differently, a sprite carries one priority,
  and one that straddles the band's edge is wrong on one side of it.
* **Option 2 uploads 18 to 31 KB at every change of mode**: five or more
  frames of a blank or torn screen at the console's DMA rate, every time
  the camera crosses the band's edge. It is the hitch the task feared,
  measured, and option 1 has no such cost.

## Which maps

A pixel shows the panorama where no drawing of the lower layer covers it
and the layer above does not either: Wally's `shows`, in `layers.rs` of
`rm2k-snes/wally/`. It was read off Adeleine's images of the release
builds —`fondo`, its animated drawings and `encima`, in
`build/release/adeleine/`—, for the twenty maps the converter logs send
`mode1` (`map N: its panorama goes mode1`), over every camera position of
a 256x224 screen clamped to the map, every four pixels. None of the twenty
loops.

| game | map | RM2k rows that show it | screens with none | screen lines that need it, mean / most |
|---|---|---|---|---|
| Vampires Dawn | 28 Asgars Schloss | 0-11 of 120 | 89 % | 11 / 189 |
| Vampires Dawn | 128 Oberflaeche | 0-11 of 80 | 87 % | 9 / 187 |
| Vampires Dawn | 77 Thronsaal | 3-5 of 35 | 72 % | 6 / 26 |
| Vampires Dawn | 238 Teil1 | 3-5 of 35 | 72 % | 6 / 26 |
| Vampires Dawn | 255 Haus1 | 2-3 of 20 | 44 % | 7 / 15 |
| A Blurred Line | 3 Emitter Room | 39-40 of 75 | 90 % | 3 / 28 |
| Zounds | 65 Izquierda | 2-3 of 35 | 81 % | 4 / 28 |
| Vampires Dawn | 90 | 0-26 of 40 | 21 % | 119 / 224 |
| Vampires Dawn | 89, 457 | all 60 | 48 % | 114 / 224 |
| A Blurred Line | 6, 32, 105, 255 | all, or 21 of 30 | 0-23 % | 120-221 / 224 |
| Frozen World | 131, 140 | all | 0 % | 202-224 / 224 |
| Vampires Dawn | 359, 361, 363, 365 | all 30 | 0 % | 166 / 224 |

"Screen lines" counts the lines on which some pixel of the panorama is on
screen at that camera, which is what a split would put in mode 1. The band
maps show it through whole RM2k rows the camera brings in and out, so the
split falls on a row's edge, and on a map like 77 the band has mode 3 above
and below it: two splits.

Vampires Dawn 90 shows it on two thirds of its rows, and the rest of the
table on all of them: a split would win little there, and option 2 nothing
—a screen without the panorama is rare—.

The six `veiled` maps of Vampires Dawn are mode 1 for their veil, which
covers the whole screen: not a band. The 67 `flattened` ones already go in
mode 3.

## What mode 3 wins

Vampires Dawn's five were converted again, in a cartridge of their own,
with `[maps.panorama_ways]` forcing them `black` —mode 3, the panorama
never shown—, and then with a Wally that gives the 8-bit ground fewer
entries: 12 fewer are BG3's three colours in its four palettes, the
panorama's in a split; 20 fewer, that and the 8 entries today's band
palettes repeat in Asgars Schloss; 16, in between. Colours kept on the
ground, of its distinct ones:

| map | mode 1 today | mode 3 | split, 84 entries | 80 | 76 |
|---|---|---|---|---|---|
| 28 | 54 of 122 | 96 of 121 | 84 of 121 | 80 of 121 | 76 of 122 |
| 77 | 58 of 111 | 96 of 111 | 84 of 111 | 80 of 111 | 76 of 111 |
| 128 | 55 of 98 | 96 of 99 | 84 of 99 | 80 of 99 | 76 of 99 |
| 238 | 60 of 107 | 96 of 107 | 84 of 107 | 80 of 107 | 76 of 107 |
| 255 | 54 of 168 | 96 of 168 | 84 of 168 | 80 of 168 | 76 of 168 |

Mode 1's "kept" is fifteen colours a palette, chosen per tile, with merges
on top: the same colour can sit in two palettes, so 54 kept colours look
worse than 54 of 96.

**Asgars Schloss' 181 translucent shades are dithered in mode 1 without
trying**: a 4-bit ground goes dithered straight away —`four_bits` in
`map.rs` of Wally, which says why—. In mode 3 they are blended at 96
entries and at 84; at 76 the converter's note comes back, "the
translucent decorative events are dithered". At 80 they are blended:
**the band's palettes can waste four entries at most** for taro's case to
come out as asked.

## Option 1: the HDMA split

### What changes on screen, and what does not

Only `BGMODE` changes line by line, if the layout is chosen for it:

* **BG2 is the same in both modes**: 4 bits, the layer above and the
  window, with the same base, tilemap and palettes.
* **BG3 exists only in mode 1**: in mode 3 its registers are ignored, so
  the panorama's tiles, tilemap and scroll can stay as they are.
* **BG1 has one base and one tilemap** if the band's rows name 4-bit tiles
  and the rest 8-bit ones. A tilemap entry's tile number counts in tiles of
  the layer's depth from its base, so 8-bit tiles 0 to *k*−1 take what 4-bit
  tiles 0 to 2*k*−1 would, and the band's 4-bit tiles are numbered from 2*k*
  up. The band's blocks become blocks of their own in the map's block
  table, with those numbers and their palette bits, which mode 3 ignores; the
  grid names them on the band's rows. The ROM builds rows and columns as it
  does today.

The 8-bit tiles needed are those of the rows outside the band, and the
4-bit ones those of the band's rows. Counted on the two conversions, 8x8
cells with their mirrors counted once:

| map | 8-bit tiles outside the band | 4-bit tiles in the band | BG1, KB |
|---|---|---|---|
| VD 28 | 385 | 21 | 24.7 |
| VD 128 | 256 | 62 | 17.9 |
| VD 77 | 187 | 33 | 12.7 |
| VD 238 | 183 | 33 | 12.5 |
| VD 255 | 172 | 45 | 12.2 |
| ABL 3 | 254 | 2 | 15.9 |

(ABL 3's are counted on its mode-1 conversion: there is no mode-3 one.)

### VRAM

What a map in mode 1 carries today besides BG1 stays: 256 sprite tiles
(8 KB), BG1's tilemap (4 KB), the window's tilemap (2 KB), the layer
above's 128 tiles and the window's 256 (12 KB), the layer above's tilemap
(4 KB), and BG3's tilemap, a 64x32 ring (4 KB): 34 KB. **That leaves 30 KB
for BG1's tiles and the panorama's**, with the alignments: a background's
tiles base goes in steps of 8 KB and reaches 1024 tiles of its depth from
there, a tilemap in steps of 2 KB.

One layout that serves them all, in words, with the same pieces as today's
`LAYOUT_PANORAMA_MODE1` but BG3's tilemap and the window's swapped:

```text
sprites     $0000   8 KB  256 4bpp tiles             OBJ base at 0
map         $1000   4 KB  BG1's tilemap
pano map    $1800   4 KB  BG3's tilemap, the 64x32 ring
tiles       $2000         BG1's base: the 8-bit ground, then the band's 4-bit tiles
panorama    after them, from $4000 at the earliest, up to $5BFF   <- BG3's base, $4000
window_map  $5C00   2 KB
above       $6000   4 KB  128 tiles                  <- BG2's base
window      $6800   8 KB  256 tiles
(the upper tilemap at $7800)
```

The panorama gets what BG1 leaves of `$2000`-`$5BFF`, and never less than
`$4000`-`$5BFF`, 896 tiles of 2 bits:

* **VD 77, 238, 255 and ABL 3**: BG1 ends before `$4000`, and the
  panorama has its 768 tiles of today's layout. **VD 128**: BG1 ends at
  `$43E0`, which leaves 772. They fit as they are.
* **VD 28**: BG1 ends at `$5170`, which leaves the panorama **338 tiles**.
  Today it is 630 tiles of 1196 distinct, in 768; the band shows at most
  189 lines of it, within its first 192 rows of 240: 517 tiles at
  today's grain. **It fits only with the sky grouped to two thirds of the
  tiles it would show**, or the ground fused —Adeleine's `fuse`, which
  merges alike tiles— by as many 64-byte tiles as the panorama is to get
  back, two of its tiles each.

The big picture's window tilemap at `$4800` falls on ground or panorama
tiles here, as in other layouts: they come back with the map's load after
it.

### CGRAM

The 128 entries of the lower half:

* entry 0, the backdrop, and the window's palette, 1 to 15;
* entries 16 to 31, BG3's palettes 4 to 7: the panorama's twelve colours,
  and four entries —its transparent ones, 16, 20, 24 and 28— the 8-bit
  ground can use;
* the layer above's palettes from the top, as today (one, on all five);
* the band's 4-bit palettes, among the rest;
* the 8-bit ground, on every entry not taken above —an 8-bit pixel is its
  entry, so it can use the band palettes' colours as its own and fill their
  free slots—.

That is 84 entries for the ground, if the band's colours are all colours
the ground uses too and no colour repeats across the band's palettes. On
the five maps 14 to 24 of the band's 15 to 28 colours are the ground's,
and the band palettes of today's conversion spend 15 to 32 entries; Asgars
Schloss' band has 20 colours in 28 entries, so a split that took them as
they are would leave the ground 76. A split converter would have to build
the band's palettes out of the ground's colours, in as few entries as it
can.

The sprites keep the upper half: nothing changes there.

### The sprites' priority

Mode 3 orders, from the front: objects 3, BG1 1, objects 2, BG2 1, objects
1, BG1 0, objects 0, BG2 0. Mode 1: objects 3, BG1 1, BG2 1, objects 2,
BG1 0, BG2 0, objects 1, BG3 1, objects 0, BG3 0. So the runtime raises
every object a step in mode 1 —`oam.s`, "In mode 1 … the map's layers are
a step above where mode 3 puts them"—: the hero at 1 in mode 3 is at 2 in
mode 1.

**A sprite carries one priority for the whole frame**, and the split
changes the order in the middle of it. A sprite wholly on one side of the
band's edge takes that side's; one that straddles it is wrong on one side:

* with mode 3's, its part in the band is behind BG1 0, the ground: cut off
  along the edge;
* with mode 1's, its part below the edge is in front of BG2 1, the layer
  above: drawn over roofs and arches there.

The second is the lesser: it only shows where the layer above draws on the
rows just under the band. On Asgars Schloss that is 802 of the 25,600
pixels of row 12, the top wall's battlements; on 128, 909 of 20,480. A
character standing on the row right under the band —the top wall's
walkway on 28— has its head in the band.

### What it costs per frame

* **One HDMA channel**, writing `BGMODE` ($2105), one byte, on the lines
  where the mode changes: a table of two to five entries, rebuilt in the
  vblank when the camera moves vertically. The hardware takes 8 master
  cycles a line from the CPU while the channel runs, plus 18 on lines no
  other channel already pays them on, and a few more on the lines it
  writes: some 6,000 a frame at worst, under 2 % of the ~357,000, and
  less when the table ends after the band's last edge. Building the table
  is about a hundred CPU cycles.
* **The channel is free.** On the map, 1 to 3 are the message window's, 4
  the big picture's wave and the veil's, 5 a face's palette, 6 the mask on
  BG1 —only in a flattened or a painted map, never in one in mode 1—, and
  7 and 0 are general DMA every vblank (`registers.s`). Channel 6 it is.
* **The objects' priority per sprite**, by which side of the edge it is
  on: a comparison per object in `oam.s`.
* **ROM**: the band's 4-bit tiles (21 to 62, 0.7 to 2 KB) and its blocks a
  second time. Nothing else is new: the panorama is already carried.

What it would have to stop for: the screens over the map, which `stz
HDMAEN` and draw in mode 3 already; a big picture, which takes BG1 and the
mode; a veil, which is mode 1 over the whole screen and is not on these
maps. And the ChipSet's animation uploads its runs of tiles in one format:
a family that animates both in the band and out of it would carry two
runs.

## Option 2: the mode by the camera

Mode 3 while no cell that shows the panorama is on screen. It needs no
layout for both formats, but at each crossing the ground goes up again in
the other format, with the PPU's colours and BG1's tilemap, because the
same words hold one or the other:

| map | to mode 3 | to mode 1 |
|---|---|---|
| VD 28 | 24.6 KB of 8-bit tiles, 4 KB of tilemap, 0.5 KB of colours: 29 KB | 12.7 KB of 4-bit tiles, 10 KB of panorama, 8 KB of tilemaps, 0.5 KB: 31 KB |
| VD 128 | 17 KB + 4.5: 22 KB | 8.6 + 11.3 + 8.5: 28 KB |
| VD 77 | 13 KB + 4.5: 18 KB | 6.6 + 11.9 + 8.5: 27 KB |

A vblank moves 6 KB at most by DMA, with nothing else in it; the map's
vblank, with the poses, the OAM and the palette, leaves some 3 KB —the
zoomed big picture's `BIG_M7_CHUNK`, 3072, is what was measured to fit
there—. So **a change of mode is 5 frames with the screen blanked, or ten
of torn tiles**, and there is no room to upload the other format beside the
one on screen: that would be option 1's layout. It would happen every time
the camera crosses the band's edge, which on Asgars Schloss is walking up
to the top wall and back. The ROM would carry both grounds: 12.7 KB more for
28 before compression.

## Not a split: the windows, baked

On 77, 238 and 255 the panorama shows through windows, 298 to 846 pixels
of the map. Drawing it into them, still —`Way::Baked`, which today only a
panorama that does not move against the map gets— would put those maps in
mode 3 with no runtime change at all. Forced, it does not fit: "baked, the
background spends 820 tiles and the most it can get is 544" on 77, the
first one tried. Baked draws the panorama under every pixel the lower
layer leaves open, and on 77 that is 95,530 pixels, all but the 298 seen
under the layer above. Baked only where it is seen, the rest of those pixels
filled with anything, it might fit: that was not measured, and it would
freeze the sky in the windows, which RM2k scrolls against the map.

## What comes out of it

* **The split is worth it for Asgars Schloss only if it is built whole**:
  band palettes made out of the ground's colours, wasting four entries at
  most, and the sky grouped into 338 tiles. Then its shades are blended,
  its ground keeps 80 colours instead of 54, and Oberflaeche and the three
  maps with windows keep 80 to 84 instead of 54 to 60. What it costs is a
  converter that splits the blocks and the colours, a layout, a channel,
  and sprites cut or drawn over a roof along the band's edge. The draft
  [`an-hdma-split-for-a-panorama-seen-through-a-band`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/an-hdma-split-for-a-panorama-seen-through-a-band.md)
  has it.
* **Option 2 is not**: the hitch is five frames or more at each crossing,
  and the maps where it would happen are the same ones.

## What the split would look like

The captures are in the delivery folder `2026-12-04-panorama-band`. They
were not taken from a split: no runtime or converter for it was written.
Each is three pictures of the same spot: the release cartridge in mode
1; the five maps forced to mode 3 with 80 entries, in a cartridge of
their own; and the first one's lines where the band is on screen pasted
over the second's, which is what the split would draw if the panorama
kept its tiles. On Asgars Schloss it would not keep them all: see "VRAM".

What shows: the shade by the east tower, dithered in mode 1 and blended in
mode 3 —the reason for the question—; and the sky and the castle meeting at the top wall with no seam, since both modes
draw the same layer above and the same window.

## What was hacked

All of it on `chaja-panorama-band`, in the-advocate and in the ports, never
to be merged:

* the ports: a cartridge `band` in Vampires Dawn's `advocate.toml`, with
  maps 28, 77, 128, 238 and 255, and `[maps.panorama_ways]` sending the
  five `black`;
* Wally: `convert_with_cut`, `convert_with` with fewer entries for the
  8-bit ground, which `Way::Black` called with 12, 20 and 16, one build
  each. The cut leaves the entries unused, at the end of the ground's: the
  ROM it builds is consistent, only poorer;
* the split's captures, mocked up by pasting lines of two captures, as
  "What the split would look like" says.

## How it was measured

* **Which maps**: a script over Adeleine's images —`fondo` and its
  drawings, `encima`— of each port's `build/release/adeleine/`: a shown
  pixel is index 0 in every lower drawing and a multiple of 16 in the
  upper one, as `shows` reads alpha; cameras every four pixels over the
  map's 256x224 positions.
* **The tiles**: distinct 8x8 cells of `fondo`, a cell and its three
  mirrors counted once, on the release conversion (4 bits) and on the
  `black` one (8 bits). Counted whole they match the converter's "unique
  tiles" (385 and 386 for 28's 8 bits; 397 4-bit tiles, its 199 64-byte
  units). The animated drawings are not counted: they go up over the same
  tiles.
* **The colours**: the converter's log line "*n* distinct colors, *k* in
  CGRAM of *m* available" of each build, and its "dithered" note.
* **The rest** —layouts, channels, priorities— is read from
  `rm2k-snes/mapdata/src/vram.rs`, `runtime/registers.s`, `runtime/pano.s`,
  `runtime/vblank.s` and `runtime/oam.s` at `28a430d7`.
