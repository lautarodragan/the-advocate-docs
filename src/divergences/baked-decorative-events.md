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
* **A translucency that does not fit blended takes the map's own
  colors.** Blending each frame of the event with what is behind it adds
  extra colors to the background —the river in Weg, 100—; if that costs
  the ground more than `GROUND_LOST_MAX` pixels of its own colors, each
  pixel of the blend is drawn with the nearest color, in Lab, its palette
  already has —any of the layer's at 8 bits—. That brings no color, but at
  4 bits the palettes are packed again with each conversion, and a tile
  that takes a color of its palette it did not use can make the packing
  lose more of the ground: then each pixel takes the nearest of the colors
  its own 8x8 tile already draws, which asks nothing new of any palette.
  The shade is coarser than RM2k's —a few steps instead of a smooth
  blend— but it has no checker. Only if neither fits do the translucent
  ones switch to the dither pattern (`five_of_eight`) the sprites already
  use, and if even then it does not fit, those events remain objects.
* **A translucent one above the hero is under the characters.** RM2k
  draws a shadow or a beam of light above the hero over him too; here it is
  blended —or drawn with the map's colors, or dithered— into what each
  layer draws on its cell, so the ground and the ChipSet's tiles above
  come out shaded and a character walking through it does not. In a map
  whose background goes at 4 bits —one with a panorama, in mode 1— the
  plain blend is not tried: five palettes of fifteen do not take its
  shades.
* **A translucent one above the hero with commands keeps them.** A shadow
  that is also a door —two on Asgars Schloss, map 28 of Vampires Dawn—
  has its looks painted like any other's and stays an event with no
  graphics and no row, its page in the table, triggered as an invisible
  one is. Only a translucent one, which as an object RM2k's translucency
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
* **Not all of them.** On the hero's layer only the ones whose drawing does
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

On 2026-12-07, at the-advocate `2517c560`: the 179 the RAM leaves out had
reached the painter without their translucency, and were painted opaque,
black over the castle's walls. With it, and with the shades drawn with
each tile's own colors, the 207 decorations fit whole, the two shadows
that are doors among them, under the 121,401 pixels of the ground the
map loses without them.

## When it stops being enough

A background with its palette full —Uruya, map 165, with 8— does not take a
single color more without losing its own, and its decorative events remain
objects. Uruya and Iranis (167) do not take even the shadows drawn with
their tiles' own colors: on 2026-12-07 21 of 43 and 37 of 60 remain
objects, drawn opaque over the hero.

## How to reproduce it

`[graphics] decorative_events = true` in the project's `advocate.toml`,
which reaches Wally's map stage —`stage::map` in `wally`— as
`"decorative": true` in the map's request.

## As an optimization

What it saves, and where it lives in the code: [Decorative events become background](../optimizations/lossy/events.md#decorative-events-become-background), in Optimizations.
