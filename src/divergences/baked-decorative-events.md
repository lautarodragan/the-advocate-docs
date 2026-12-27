# Baked decorative events

## What

With `[graphics] decorative_events = true`, an event that is only a drawing
—one page, with no commands or conditions, with a CharSet or a ChipSet
tile, with no movement of its own and that **nobody names**— is painted
into the map and **stops being an event**: it has no row, no slot and no
page in the table. Below the hero or with him it goes into the background;
above him, into the layer above, over the ChipSet's tiles above, which is
the order RM2k draws them in. What changes with respect to RM2k:

* **The animation's rhythm is the ChipSet water's, not the event's speed.**
  RM2k runs it through the cycle 0, 1, 2, 1 at the pace of `move_speed`;
  here it is the `water` family, which changes every `WATER_FRAMES`. The
  cycle is the same; the step is not.
* **They all start on the first column.** In RM2k each event starts on
  the middle one —the page's `character_pattern` counts only for a fixed
  graphic or one that spins—; here frame 0 of the family is column 0 for
  all of them.
* **A translucency that does not fit blended is dithered.** Blending each
  frame of the event with what is behind it adds extra colors to the
  background —the river in Weg, 100—; if that costs the ground more than
  `GROUND_LOST_MAX` pixels of its own colors, the translucent ones switch
  to the dither pattern (`five_of_eight`) the sprites already use, and if
  even then it does not fit, those events remain objects. That is for the
  ones below the hero or with him; the ones above him are shades, next.
* **A translucent one above the hero is a shade, in BG3, under the
  characters.** RM2k draws a shadow or a beam of light above the hero at
  62 % —opacity 159 of 255— over everything, the hero included. Here the
  map goes in mode 1 —the ground at 4 bits in BG1, the layer above in BG2—
  and the shades alone at 2 bits in BG3, which the console's colour math
  adds to the map and halves, as a veil with holes: 50 % over the ground,
  the layer above and the backdrop, and nothing over the characters, the
  hero or anyone (taro's, 2026-12-04 and 2026-12-07). What it costs: the
  ground goes at 4 bits, five palettes of fifteen, and a map that does
  not fit loses colours; the one colour math is the shades', so the
  translucent pictures and the hero's feet in a bush are opaque there, as
  under a veil. **A map that cannot have that layer does not draw them
  at all** —not in one or two colours, not dithered, not as a black bar,
  which is what painting them into the map gave, and taro found them
  unplayable—: one with a panorama or a veil, which take BG3; one that
  loops or swaps ChipSets, whose strips the runtime builds elsewhere; and
  one whose ground, sprites or layer above fit no layout for shades. The
  converter says so with `shades-left-out`. See `runtime/shade.s` in
  the-advocate, and the layouts in [the VRAM split](../internals/vram.md#a-map-with-shades-has-two-of-its-own).
* **A translucent one above the hero with commands keeps them.** A shadow
  that is also a door —two on Asgars Schloss, map 28 of Vampires Dawn—
  has its looks drawn like any other shade's —or not drawn, on a map that
  cannot have them— and stays an event with no graphics and no row, its
  page in the table, triggered as an invisible one is. Only a translucent one, which as an object RM2k's translucency
  would be lost on anyway; not one on the hero's layer, whose row is what
  blocks; and none whose commands erase it, call another event or name it.
* **Above the hero on a map whose layer above shares BG1, a mask.** A map
  whose panorama goes flattened or veiled draws its layer above into BG1
  with the ground, in front of the characters or behind them a whole 8x8
  cell at a time. There an opaque decoration above the hero is painted
  into the background **below** him and also kept as an event, at object
  priority 0 and before the hero in the object table: between objects the
  console keeps, at each pixel, the opaque one with the lowest index with
  its own priority, so where the piece is opaque the mask takes the
  hero's pixel and loses it to BG1, which draws the piece. The hero goes
  under it to the pixel, as in RM2k, and the piece keeps the background's
  colours. What it costs is what the event cost as an object —its row,
  its object, its sprite tiles—, but no palette: its colours are never
  seen, so it borrows any. What differs: the rain's drops and the
  sandstorm's grains, which go after the hero in the object table,
  vanish under a piece; one past the rows the table has left, or on a
  map whose pictures stop fitting the sprite tiles with the masks, is
  painted into the layer above as before, flattened. Vampires Dawn's
  Introhaus (map 27) and Tradan (170) are such maps.
* **A decorative event on the lower layer always stays under the objects**,
  also under an object on its same layer that is higher up on screen; RM2k
  sorts them by y.
* **One the console's RAM left out is painted at a cost.** An event in the
  table that is not painted is a sprite, and nothing is lost; one left out is
  drawn by nobody. So, since 2026-12-26, to paint those the map may lose as many
  pixels as they draw, to the colour or the tile most like theirs —a ground that
  was fused already is fused further, if some layout holds the layer above with
  them—, and if not all go in, the most repeated drawings do. And one on the hero's layer that
  sticks out of its cell goes in two: the rows of its cell in the background and
  the ones above in the layer above, under the ChipSet's tiles there, so the
  hero goes behind its top and before its foot; standing beside it, his head goes under the four pixels it takes of
  the next cell.
* **So is one that may wait for a slot, for what it does not show.** An object
  is not always seen: a map with a cache of slots draws the nearest to the
  middle of the screen and the rest wait, and past the console's table one has
  no row. Since 2026-12-26 such a map is converted once more, where painting
  may cost what it lets be seen. Both are counted by how far each pixel is from
  its own colour: one not seen shows the ground, and one of the ground whose
  colour was merged, the nearest that stayed. What an event that waits loses is
  that of its pixels, by the share of the places the camera can be, of those
  with it on screen, where it has no slot; and it is counted for the whole map,
  since the slot a painted one leaves goes to somebody else. What is painted
  over the hero loses the lines a box without its background takes while the
  camera moves —see [the window without a
  background](the-window-without-a-background-does-not-cover-the-characters.md)—,
  which an object does not. As many are painted as leave the least lost, the
  ones on the hero's layer that stick out of their cell in two; and it goes only
  if the map loses nothing else. See `waits.rs` in `rm2k-snes/wally`.
* **Not all of them.** On the hero's layer, of the ones in the table, only the ones whose drawing does
  not stick out of its cell: one that sticks out would be drawn behind a
  hero standing on the cell below, who covers it in RM2k. Above the hero,
  not one that animates: the layer above has no animation. And a ChipSet
  tile below the hero only if its passage is the one its cell already has,
  or the tile is drawn above the hero: RM2k lets such an event lend its
  cell its tile's passage, and the map's passability does not change. A
  page that is not the only one —a tree top that a switch turns into
  something else— is a state and not a drawing: it remains an object.
* **The ones the console's RAM leaves out are painted too.** A map with
  more events than `EV_MAX` leaves out the decorative ones first —see
  [Events that do not fit in the RAM](events-that-do-not-fit-in-the-ram.md)—,
  and they are painted from the whole map; if not all the decorations
  fit, those go first, since unpainted they are not drawn at all.
* **Blocking moves to the grid.** One on the hero's layer closes its cell in
  the map's passability; it is no longer an event that blocks but a closed
  cell, so nothing in the game changes it either.

## Measured

Weg, map 95 of Vampires Dawn, with the water made of 183+24 translucent
`water1` events: 188 become background, 59 remain objects (the ones EV0016
moves, the waterfalls with turning, the ones on the upper layer and the ones
with conditions). Sprite tiles: 4096 before, 960 after; background tiles,
327 before and 394 after, 107 of them in the water's run.

Asgars Schloss, map 28 of Vampires Dawn, 100x120 with a panorama, with
328 events —175 translucent shadows and 13 tree and tower tops above the
hero, as ChipSet tiles—: on 2026-12-04, at the-advocate `3267f2b6`, the
RAM left out 179 of them, which lost their looks, and the table did not
draw some of the rest —two-page tree tops among them—. With the
decorations painted, the RAM leaves out the same 179, all of them
painted, and the table draws every event left; 19 translucent ones stay
objects, drawn opaque, where 46 did: the ones that are not decorations.
The shadows go dithered: the map's background is at 4 bits.

On 2026-12-07, at the-advocate `2517c560`, the shadows were drawn with each
tile's own colours, and taro found them unplayable. Since the shades went
to BG3 the castle draws none: it swaps ChipSets, and its panorama, the
valley, is BG3.

The same day, at the-advocate `5a029b61`, of Vampires Dawn's 17 maps with
shades 15 have them in BG3, blended; Asgars Schloss and Asdion (166),
whose veil is BG3, draw none. Their grounds pay for the 4 bits: Shannar
(15) had its 96 entries of CGRAM and gets 52 of 75, with 278 colours
merged where it had 43; on all 15 the ground keeps 42 to 58 entries. The
cartridge's tightest bank, bank 1, stays as it was; the shades' code takes
306 bytes of bank 0 —the walk of the grid for BG3's strips— and 613 of a
far bank, and their variables 405 bytes of far RAM.

## When it stops being enough

A background with its palette full —Uruya, map 165, with 8— does not take a
single color more without losing its own, and its decorative events below
the hero remain objects.

## How to reproduce it

`[graphics] decorative_events = true` in the project's `advocate.toml` —or
a list of maps—,
which reaches Wally's map stage —`stage::map` in `wally`— as
`"decorative": true` in the map's request.

## As an optimization

What it saves, and where it lives in the code: [Decorative events become background](../optimizations/lossy/events.md#decorative-events-become-background), in Optimizations.
