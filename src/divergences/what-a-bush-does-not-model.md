# What a bush does not model

## What

A terrain's `bush_depth` draws the lower part of a character standing on it
at half its opacity: in RM2k —easyrpg's `Sprite_Character::Draw`—
`GetHeight() / (4 - depth)` rows from the feet, 10 of 32 at depth 1, 16 at
depth 2 and all 32 at depth 3, from the cell the character is on, which
changes as its step begins. The console does it with its colour math —see
`bush_oam` and `bush_blend` in `runtime/terrain_steps.s`, in
the-advocate—, and not all of it:

* **Only the hero.** An event standing in a bush is drawn whole.
* **It is done in one of two ways, by the map.** The colour math blends
  every object in palettes 4 to 7 at once. On a map whose characters fit in
  0 to 3, the hero's lower rows go again as 8x8 objects in front of it, over
  the same tiles, in a palette of 4 to 7 that holds a copy of the hero's. On
  any other they are blended **by their place on the screen**, since
  2026-12-24: the PPU's window 2 is the rectangle of the feet, and inside it
  the main screen shows the map without the objects and the subscreen the
  map with them, half and half. Where nobody is, both are the same.
* **By place, whoever else is there would be blended too.** So the
  rectangle leaves out the columns another character's frame takes: beside
  someone, 8 of the hero's 24 at that side are opaque, most of them empty;
  and right above someone, whose head covers the feet, all of them. The
  frame counts whole, drawn or not. The rain's drops and the sand's grains
  that cross the feet are blended with them.
* **Not by place on a map with shades, or whose own translucent events are
  blended, nor while a veil is up**: they have the colour math. There the
  feet stay opaque, and the converter says it, map by map: `bush-not-drawn`
  in `degradations.json`. The one there is among the ports is Vampires Dawn's
  world map, while its clouds are up.
* **Nor while a picture is up or a battle animation drawn**; and the
  palette of 4 to 7 the objects take is one the timer, the rain or the
  window's objects do not use. With all four taken, opaque.
* **Depth 1 is 8 rows, not 10, with the objects**: they repeat the hero's
  tiles a whole tile row at a time, and 32 / 3 is not a tile boundary. By
  place, it is 10.
* **What shows through is the map's layers**, the subscreen, as for a
  half-transparent picture: an event behind the hero's feet does not.

## Why

The colour math is the console's only way to draw half of an opacity, and
it is per layer: for the objects, palettes 4 to 7, all of them. By place it
takes the PPU's window 2 and an HDMA channel to say on which lines, the
seventh, which a message window leaves free: with one up, the other six are
taken —see `registers.s`—. Everyone else who wants the window, the channel or
the colour math wins, and the feet are opaque meanwhile:

* a shadow (`shadow.s`) and a hole in the black (`screen_hole.s`), which take
  the same window and channel;
* a `ShowWindow`'s windows and a picture's band, which take the masks that say
  where the window counts;
* a veil that is up and a translucent picture, which take the colour math.

The objects are kept where they are enough because they blend nobody else.

## How it applies

What the objects cost, counted from the code: four or eight more 8x8 objects
with the hero in a bush —none at depth 3, which only changes the hero's
palette—, no VRAM, one sprite palette and a 32-byte DMA to it in each
vblank, and the terrain of the hero's cell looked up once per frame.

By place, no object, palette nor VRAM: 18 bytes of low RAM, the HDMA's table
written in each vblank and the look at every object's place. Measured with
the ports' profiler on The Book of Three's map 56, on 2026-12-24: 0.018 of a
frame more standing in the water, 0.004 on the same map out of it.

See
[`terrains-encounter-rates-and-bushes`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/terrains-encounter-rates-and-bushes.md)
and
[`a-bush-on-a-map-with-more-than-four-character-palettes`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-bush-on-a-map-with-more-than-four-character-palettes.md).
