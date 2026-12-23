# Lossy: pictures and animations

## Battle animations on the map, shrunk where the map has no room

A battle animation on the map is drawn at its size where the map's sprite
tiles hold its biggest drawing, and shrunk, whole and keeping its
proportions, where they do not; and without alpha: an object is opaque or
not there. If the palette they need is the only thing that does not fit,
the map is built without them.

- **Loses**: a big animation looks smaller on a map with few rows of
  sprite tiles left; a fading cell disappears at once; a drawing of three
  rows of blocks or more shows late.
- **Where**: `convert` in `rm2k-snes/images/src/animation.rs`, and
  `animation_rooms` in `rm2k-snes/mapdata/src/record.rs`.
- **More**: [The shrunk battle animation](../../divergences/the-shrunk-battle-animation.md),
  [Seven palettes on a map with animations](../../divergences/seven-palettes-on-a-map-with-animations.md).

## Pictures in sprites: scaled, fifteen colours

A small `ShowPicture` picture goes in sprites, in fifteen colours, and one
tied to the screen is scaled from RM2k's 320x240 to the console's 256x224.
With palettes enough each picture keeps its best fifteen, merging what shows
the least —its pixels times how far they go, so an eye keeps its blue—, and
two share a palette only if their colours fit in it as they are. Where the
map's characters leave fewer, which pictures share and which fifteen colours
each palette has are chosen over all of the map's pictures together, for as
many palettes as there are, down to one.

- **Loses**: gradients band; the scaling; transparency in three steps; and
  on a map with few palettes left, colours of every picture: it is the
  `pictures-share-colors` of `degradations.json`.
- **Where**: `rm2k-snes/images/src/show_picture.rs` and `together.rs`;
  `reduce_drawings` in `snes/adeleine/src/pack.rs`; `picture_way` in
  `rm2k-snes/wally/src/map.rs`; `runtime/picture.s`.
- **More**: [What pictures as sprites do not model](../../divergences/what-pictures-as-sprites-do-not-model.md).

## Big pictures in mode 1, 105 colours

A picture that covers the screen goes in BG1 at 4 bits, in seven palettes
of fifteen that Adeleine distributes per 8x8 cell.

- **Loses**: gradients in photos.
- **Where**: `rm2k-snes/images/src/fullscreen.rs`; `runtime/big_picture.s`.
- **More**: [What large pictures do not model](../../divergences/what-large-pictures-do-not-model.md),
  [Large pictures in mode 1](../../decisions/large-pictures-in-mode-1.md).

## Pieces over a big picture, a palette a number

A common event that draws a backdrop with other pictures over it goes up
whole in that one layer: each number over it takes one of the seven
palettes, and the backdrop keeps the rest.

- **Loses**: colours —a piece has fifteen with the part of the backdrop in
  its cells, and Ib's menus leave their backdrop and portrait thirty—; and
  up to four pixels of place, for pieces that would share a cell.
- **Where**: `rm2k-snes/images/src/pieces.rs`, `rm2k-snes/convert/src/pieces.rs`;
  `runtime/big_picture.s`.
- **More**: [One with pieces over it](../../internals/vram.md#one-with-pieces-over-it).

## The zoom in mode 7, with a 255-tile texture

A big picture that a `MovePicture` scales does the zoom in mode 7, whose
texture holds 256 tiles: each place in the picture shows the closest of
them. Still, it is shown at full resolution in mode 1.

- **Loses**: during the zoom, noisy photos show pieces of other tiles, and
  the grain flickers as it shrinks.
- **Where**: `runtime/big_picture_zoom.s`; `rm2k-snes/images/`.
- **More**: [What large pictures do not model](../../divergences/what-large-pictures-do-not-model.md).

## The title at 16 colours a tile when it does not fit

If the title's picture does not fit in VRAM next to the menu at 8 bits, it
goes at 4 bits in mode 1, in seven palettes Adeleine chooses for it, where
it always fits.

- **Loses**: colours of the title picture.
- **Where**: `compressed_4bpp` in `rm2k-snes/convert/src/fullscreen.rs`;
  `title_upload` in `runtime/title.s`.
- **More**: [The VRAM split](../../internals/vram.md#the-title-screen-doesnt-use-the-layout).

## Light battle backdrops in the ROM

The ROM carries the backdrops at half size and 4 bits, 16 colours, which
the console doubles; the `.msu` carries them whole, at 8 bits.

- **Loses**: without MSU-1, the backdrops' resolution and colours.
- **Where**: `scene.rs` in `rm2k-snes-convert`.
- **More**: [The `.msu` file](../../internals/the-msu-file.md).
