# Lossy: colours

## Adeleine merges the least visible colours

A map or a System with more colours than its palettes hold has its least
visible colours merged into their nearest, by how many pixels each covers.
A lone tile with more than fifteen colours cannot fit a 4-bit palette
however many there are, so this is the only way out for it.

- **Loses**: a shade here and there, chosen where it covers the fewest
  pixels.
- **Where**: `reduce_colors` in `snes/adeleine/src/pack.rs`; what it
  decided stays in the game's patches.
- **More**: [The CGRAM split](../../internals/cgram.md).

## The message window takes its colours from every background

The message window lives in CGRAM palette 0, which in mode 3 is also the
background's, so its colours —background, frame, text, shadow, the arrow
and the cursor— come out of every map's budget, and a map that needed
those entries merges colours.

- **Loses**: on some maps, a shadow takes the shade next to it.
- **Where**: `window_colors`, counted by the screens' `window` stage, `stage::window` in `rm2k-snes-screens`;
  `cgram_reserved` in `rm2k-snes/wally/src/background/layers.rs`.
- **More**: [The window takes thirteen colors from every background](../../divergences/the-window-takes-thirteen-colors-from-every-background.md).

## A character's fifteen colours come from the poses it is seen in

A character is one object palette, fifteen colours for its whole block of the
CharSet, and games put different things in the rows of a block: El Dorado
has a raft, a dish of food, a plant and some planks in one. Who stands still counts the pose its pages
show; who turns toward the hero or leads the party, the twelve. Who is moved
by a route counts what its pages and its routes can show:

- a page that fixes the direction shows its own row, and the ones that
  commands 12 to 22 turn it to, which reach it all the same; with the graphic
  fixed too, one column;
- any other page shows every direction some page of the event faces and some
  route walks or turns it to, its own route's and those other maps' pages
  give it after jumping there;
- what is not known counts the twelve: a page that spins, a graphic given by
  command 34, a route that looks at the hero or at chance.

Until 2026-12-19 it always counted the twelve. The cartridge still carries
them: only the colours are chosen by these.

**Only where nobody pays.** Other colours share the eight palettes otherwise,
so each character is tried on its own, and keeps the new colours only if it
comes nearer to its CharSet by three units of CIE Lab, over the pixels seen,
and nobody else on the map lands farther from theirs by more than one. It is
asked of the first split: palettes joined after it, for a map's pictures or its
translucent characters, can still cost someone a shade. A
character with other colours on one map is another bank of poses in the
cartridge, which a difference nobody sees does not pay.

- **Loses**: what it lost before, over fewer colours. A route can be meant
  for another page than the one counted, and then a pose that is never seen
  still takes its share.
- **Where**: `route::poses` in `rm2k-snes-events`; `seen_poses` in
  `rm2k-snes/wally/src/moves.rs` and `poses_that_help` in its
  `sprites/split.rs`.

## An event without a palette borrows one

Every event is drawn: one that does not get its own palette takes the one
it is drawn nearest with —each pixel of the poses the map shows, times how
far its colour lands—, each missing colour going to its nearest as it
looks, in CIE Lab. Until 2026-10-17 it took the one it missed the fewest
pixels of, over all twelve poses, and the nearest was by luma, which
barely sees blue: a chest of greys on A Blurred Line's map 38 was drawn
golden. The measurements of the change are in [The palette a character is
lent](../../research/2026-10-17-the-palette-a-character-is-lent.md).

**The entries the map's palettes leave free go to the borrowers**, since
2026-12-23, on a map where nothing else may want them —a timer, the rain, the
sand, a picture, the inn's gold window—: one colour at a time, the one that
brings all of them closest to their CharSets. Whoever owns the palette does
not change.

- **Loses**: some colours of the borrowing graphic.
- **Where**: `drawable_npcs` and `fill` in `rm2k-snes/wally/src/sprites/split.rs`.
- **More**: [Every event is drawn](../../decisions/every-event-is-drawn.md),
  the principle; [A graphic that doesn't fit isn't drawn](../../decisions/a-graphic-that-doesnt-fit-isnt-drawn.md).

## Two palettes that look alike make room for a leader in a scene

A character who can lead the party, and whom a route gives an event, needs its
colours in the map's palettes: in the leaders' it is drawn in those of whoever
leads. Where the map's are taken, the pairs that lose least become one until
it has a place.

- **When**: nobody is drawn farther from its CharSet for it than what is not
  seen, a unit of Lab. Otherwise the leader stays in the leaders' palette.
- **Loses**: a shade here and there. The converter's log says which pairs.
- **Where**: `split_given` in `rm2k-snes/wally/src/sprites/split.rs`.

## The characters make room for a health in a corner

A picture a common event keeps up needs a sprite palette of its own, and where
the characters take the eight it is not drawn. For the common events a game
names in `[graphics] hud`, the pair of the characters' palettes that loses least
becomes one, as for an inn's gold window.

- **When**: the map has room for the picture's tiles, and it loses nothing but
  shades for it: no event that waits for a slot, no rain, no animation.
- **Loses**: some colours of the characters in those two palettes, each drawn
  with the nearest. The converter's log says which.
- **Where**: `convert` and `HudKept` in `rm2k-snes/wally/src/map.rs`, and
  `join_two` in `sprites/split.rs`.
- **More**: [The common events' small pictures go up when
  shown](../../internals/vram.md#the-common-events-small-pictures-go-up-when-shown).

## The timer borrows a character's palette

The timer has no palette of its own: its digits go into the palette of
any character that leaves them room. Having one cost an
undrawn event on ABL's map 2 —the middle cell of the door Core breaks—.

**Where no palette has room for all their colours, the digits are drawn in
fewer**, since 2026-12-23: as many as the first palette with room takes,
merging each time the one that shows least, down to `[graphics]
timer_min_colors` in the game's `advocate.toml`. Without the key it is 4: a
shadow and three shades, with which digits that fade from one colour to
another still do. RM2k's stock System draws them with eleven; digits with
fewer colours than the minimum keep them all.

Only where not even the fewest fit is room for those made by lowering a
character —the one that moves the fewest pixels,
never a leader, and only in a palette with a single character—, which with
4 keeps eleven or more. Until 2026-12-23 it made room for all of the
digits' colours, and was left with three to six. If not
even that is enough —every palette full, and each shared or lent—, the
timer is **lent** a palette, as an event is: the one whose nearest colours
change the digits the least, each glyph colour drawn with its nearest, and
the converter says which in a warning. It only stops if all eight palettes
are the leaders'.

Since the palette belongs to a character, the tint cannot skip it whole:
`upload_timer_pal` uploads untinted only the digits' entries, and only
while they are visible.

- **Loses**: the colours the character shares with the digits go untinted
  while the timer is visible; the digits' shades, or, when lent, their exact colours.
- **Where**: the end of `drawable_npcs` in
  `rm2k-snes/wally/src/sprites/split.rs`, `timer_looks` and `timer_digits` in
  `rm2k-snes/wally/src/sprites/extras.rs`; `upload_timer_pal` in
  `runtime/tint.s`.
- **More**: [The timer and its neighbor share colors](../../divergences/the-timer-and-its-neighbor-share-colors.md);
  the idea of reserving a palette only while the timer runs, in the task
  [`timer-palette`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/timer-palette.md).

## The raindrops are lent a palette

The drops are three greys, a 4x16 streak each, and they go into the first
sprite palette with room for the three —never a leader's, which the
console overwrites, nor the timer's, which is uploaded untinted—, or a new
one. With no room anywhere they are **lent** one, as the timer is: each
palette takes in the greys it has room for, the farthest from what it has
first, and the one whose nearest colours are then closest to the rest
wins; what it still lacks is drawn with its nearest, and the converter
says so with `rain-colors-lent`. Nobody loses a colour for it.

Until 2026-10-17 such a map drew no rain: 47 of Vampires Dawn's, whose
rain is a parallel common event that can run on any map, and 32 of A
Blurred Line's, Paradise among them. taro's word that day is that the rain
is not given up. Near is measured in CIE Lab, as an event's lending is,
so a grey goes to a grey: most end up a step or two away, and where the
palette has a single grey the three shades are that one —Paradise, A
Blurred Line's 108, draws its drops in `[8, 8, 8]`—.

Every map of a game that sets rain anywhere carries the drops, even where
it never rains, so a map can lend them a palette for a rain nobody sees.
Since 2026-11-28 that does not leave out a character a route dresses:
the lent drops count against it only where some page can make it rain,
and there only when a drop is drawn farther than a CIE76 difference of 10
from its grey. A Blurred Line's factory, map 83, draws the Agency
Captain that way, its drops `[6, 6, 7]` drawn `[6, 6, 6]` —taro's choice,
over the captain missing or the pump's red light—.

- **Loses**: the drops' exact greys, on the maps that lend, and on some
  their three shades.
- **Where**: `rain_drops` and `lend_to_rain` in
  `rm2k-snes/wally/src/sprites/extras.rs`.
- **More**: the task [`rain-drops-cost-a-cache-its-slots`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/rain-drops-cost-a-cache-its-slots.md).

## A panorama at 2 bits shares its colours out knowing of the backdrop

A panorama in BG3 has four palettes of three colours, and the colour it
draws most on the screen's backdrop, which shows wherever a cell draws
nothing: **a fourth colour in every cell**. Since 2026-12-20 the palettes
are chosen knowing it: a colour nearer to the backdrop than to its
palette's three becomes it, and no entry is spent near it. Until then only
the backdrop's exact pixels got it, and a lilac one step away went to a
green or a white, whole cells at a time. Its colours are compared in CIE
Lab and not by luma, which barely sees blue: by luma a golden bridge came
out white.

Over the seventeen such panoramas of the thirteen games, seen from afar
and judged in CIEDE2000, a measure neither chooses by, the mean error went
from 2.42 to 2.22 with the backdrop, and to 2.00 in Lab; Oklab gave 2.16.

- **Loses**: what twelve colours and the backdrop cannot hold. A small
  thing of one shade can go whole: the test game's moon lost its shadow,
  the task
  [`a-small-thing-of-one-shade-can-be-lost-whole`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-small-thing-of-one-shade-can-be-lost-whole.md).
- **Where**: `reduce_colors_over` in `snes/adeleine/src/pack.rs`, asked by
  `two_bit_palettes` in `rm2k-snes/wally/src/background/panorama.rs`.
- **More**: the task
  [`a-panorama-s-cells-do-not-know-the-backdrop-is-theirs-too`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-panorama-s-cells-do-not-know-the-backdrop-is-theirs-too.md),
  with the pictures of both.

## A painted panorama at 2 bits is dithered in checkers

With its palettes chosen, a painting in BG3 is drawn mixing two of its
cell's four colours by position, Bayer's 8x8 matrix, so that a sky that
falls between two of them is a fine grain and not a flat block. Since
2026-12-20, and **on unless the project says otherwise**: `[graphics]
panorama_dither = false` turns it off. It was chosen on two televisions,
in composite, where the signal and the tube blend the grain; on an
emulator without a filter the grain is seen.

- **Only a painting**: a panorama of up to 24 colours at 15 bits is drawn
  by hand and left flat. The pixel art among the thirteen games' has from
  6 to 17, the paintings from 31 up.
- **Only near colours**: two that are more than 30 of CIE Lab apart are
  not mixed, since their specks are seen one by one.
- **The colours first, the tiles after**: the palettes are chosen over
  the whole picture and every cell is drawn, and only then the tiles that
  are missed least are taken out, until what is left is what the map has
  room for. A cell whose tile goes is drawn with another of its palette
  that looks like it from a step back —each square of two by two pixels by
  its mean light, in CIE Lab—, turned if that is nearer. Until 2026-12-20
  the cells were grouped before their colours were chosen, as any other
  panorama's still are, and the texture that flattened was lost.
- **Loses**: the bands, for a grain, and nothing at run time.
- **Does not mend**: the border between two cells of different palettes,
  which is what shows most now. The grain only mixes what the cell's own
  palette has.
- **Where**: `is_a_painting` and `painting` in
  `rm2k-snes/wally/src/background/panorama.rs`; `thin_tiles` in
  `snes/adeleine/src/thin.rs` and `FARTHEST_PAIR` in its `dither.rs`.
- **More**: the task
  [`big-pictures-and-panoramas-could-be-dithered`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/big-pictures-and-panoramas-could-be-dithered.md),
  and what was tried against that border,
  [`a-palette-could-reach-the-next-cell-s-colour`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-palette-could-reach-the-next-cell-s-colour.md).

## A veil at 2 bits can be dithered

A veil in BG3 —a fog over mode 1, or over a panorama of the map's own—
keeps three colours a cell, some thirteen in all, so its gradients come
out in flat bands with a hard edge. A project can ask for it **dithered**
between the colours its palettes keep, `[graphics] veil_dither`:
`"ordered"`, Bayer's 8x8 matrix, or `"diffused"`, Floyd and Steinberg's
error diffusion; `"off"`, the default, sends each colour to the nearest
one kept. Either way each pixel is drawn with one of the pair of palette
colours its own falls between, inside its 8x8 cell and never across its
edge, so the same cell dithers the same and the veil keeps to the cells
the grouping chose —across the edges, Vampires Dawn's fog had 1452
distinct cells where BG3 names 1024—. The veil still blends at half as
any veil does: the grain is in its texture, not a checkerboard faking the
translucency. Nothing changes at run time.

- **Loses**: the bands, for a grain, and a few per cent more of the
  veil's tiles, inside the region its layout already reserves; where two
  neighbouring cells got different palettes the grain changes at their
  edge.
- **Where**: `dither_tile` in `snes/adeleine/src/dither.rs`, called by
  `dithered_palettes` in `rm2k-snes/wally/src/background/panorama.rs`.
- **More**: the task
  [`vampires-dawn-the-fog-at-2-bits-dithered`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-the-fog-at-2-bits-dithered.md),
  with the measurements and the captures of both ways.

## Seven palettes on a map with battle animations

The battle animation's box needs a sprite palette to itself, so on maps
that show animations the characters share seven.

- **Loses**: a merged colour or two in those maps' characters.
- **Where**: `palette_cap` in `rm2k-snes/wally/src/map.rs`.
- **More**: [Seven palettes on a map with animations](../../divergences/seven-palettes-on-a-map-with-animations.md).

## The screen flash changes every other frame

A screen flash is a CGRAM transform of the map's three palettes, and
running all of them does not fit in a frame with everything else, so it
takes two: the background and the layer above on one frame, the sprites
and the upload on the next. What is seen changes every other frame.

- **Loses**: half the steps of the fade, which RM2k draws every frame.
- **Saves**: the frames a flash would lose.
- **Where**: `flash_tick` in `runtime/screen_flash.s`.
- **More**: the header of `runtime/screen_flash.s`;
  [The flash does not reach pictures](../../divergences/the-flash-does-not-reach-pictures.md).
