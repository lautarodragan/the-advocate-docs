# The shrunk battle animation

## What

A battle animation on the map is drawn **at its size where the map has the
sprite tiles for its biggest drawing and that drawing is no more than two
rows of them, and shrunk whole, keeping its proportions, where not**; and
without transparency: a console
object is either opaque or not there. RM2k draws it at its size on every
map, with each cell's alpha.

Each frame is composed at RM2k's size, cropped to what it draws and cut
into 32x32 and 8x8 objects, whose tiles are packed in **rows of blocks**:
64 tiles, 2 KB, what one vblank uploads. A map has a *room*: the row of
blocks in its sprite bank and the rows past the bank that nothing else
draws from, up to its layout's sprite tiles —and, in a layout whose bank
is the whole first name table, the rows of the second one that fall in
what the ground leaves of its piece: see
[VRAM](../internals/vram.md)—, and the entries of its palette, fifteen
unless it shares one. The cartridge carries a
*version* of an animation for each room of the maps that show it: at 100 %
where its biggest drawing fits the room, and at the largest percent that
fits where it does not. The percent is searched, not chosen.

**Smooth unless the game says whole**, since 2026-12-23: one row of blocks
goes up a vblank and RM2k's frame is two of the console's, so a drawing of
three rows or more shows late, and the next is skipped or goes over it half
up. By default an animation is drawn for no more than two rows, even on a
map with rows for its size: what is that big are explosions and lightning,
where the frames matter more (taro's). An animation that has to line up
with its map is listed in the game's `advocate.toml`,
`[graphics] whole_battle_animations = [numbers]`, and takes every row its
map has, late frames and all.

**And on time**, since 2026-12-24. A row's tiles travel in LZ2, and building
one takes the console up to two thirds of a turn: an animation whose every
frame is a new drawing of two rows builds one on every turn, and with a busy
map or a flash besides, each turn took two frames and the animation lasted
twice RM2k's. One listed in `[graphics] uncompressed_battle_animations =
[numbers]` travels as it goes up, and its turn builds nothing: two to three
times the ROM, so the game says which.

An animation shown `global` is a version of its own: one with `screen` scope
shown once loses what is past the edge of a screen centred on it, which it
could not show, and a `global` one shows it from the next point of the grid.

Until 2026-12-23 every animation was shrunk into one 64x64 box, the same
for the whole cartridge; taro had accepted that price on 2026-09-12 and
asked for it back on 2026-12-23
([`abl-the-battle-animations-on-the-map-whole-and-at-their-size`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/abl-the-battle-animations-on-the-map-whole-and-at-their-size.md)).

Where it is decided: the module documentation of
`rm2k-snes/images/src/animation.rs` and
`rm2k-snes/convert/src/animations.rs` in the-advocate, `animation_rooms`
in `rm2k-snes/mapdata/src/record.rs`, and `runtime/battle_animation.s`.

## What is still lost

* **Size, on a map with few rows.** The converter's log says each map's
  rows and each animation's percent for them.
* **A cell's transparency.** The cells are composed with their alpha and
  the result is rounded: a pixel is drawn from half its alpha. A cell that
  fades out disappears once it passes the halfway point, and an animation
  whose cells are all half transparent is not drawn
  ([`abl-a-battle-animation-all-half-transparent-is-not-drawn`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/abl-a-battle-animation-all-half-transparent-is-not-drawn.md)).
* **Frames, for an animation listed as whole whose drawings take three
  rows of blocks or more.** One row goes up a vblank and a frame lasts
  two, so such a drawing shows late and the next may be skipped; the
  animation's clock, with its sounds and flashes, does not wait.
* **A clean change between two drawings that share more than one row of
  blocks.** A drawing goes up around the one on the screen and the two
  change in one frame as long as at most one of its rows goes over it:
  between two of two rows, on a map with three. With fewer, or between
  bigger ones, the rows change a frame apart and for that long the screen
  has the upper part of one and the lower of the other, never less than a
  drawing
  ([`a-battle-animation-s-drawing-of-three-rows-shows-late`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-battle-animation-s-drawing-of-three-rows-shows-late.md)).
* **The screen's tint and flash do not reach it**: the first as in RM2k,
  the second because its palette is above the characters'.

A target with no graphic and a `global` animation —the drawing at each
point of a 320x160 grid fixed to the map— are drawn since 2026-12-23.

## Measured

On 2026-12-23, A Blurred Line, with the-advocate `97f3466a`: of the 42
animations its maps show, 29 are at 100 % on every map that shows them;
three are at 100 % except on the maps with one row —3, 78 and 82, at 74,
85 and 47 % there—; five are shrunk wherever they show —62 at 47 to 95 %,
79 at 69 %, 35 at 52 %, 96 at 99 %, 148 at 42 %—; four are not drawn,
on a map without a palette for them; and one is all half transparent. In
the 64x64 box 78 was at 36 %, 62 at 17 % and 82 at 12 %. Their data in the
cartridge went from 58 KB to 352 KB.

With the-advocate's change of the same night that gave the second name
table and the shared palette: maps 3 and 105 went from one and two rows to
five and six, so 78, 79, 82 and 62 fit at 100 % there; the four that were
not drawn, on map 157, are, with thirteen colours; and map 2 keeps its one
row, with 78, 3 and 62 at 85, 74 and 47 %. And smooth, which is how they
are built: 79 at 99 %, 82 and 81 at 72 %, 62 at 70 %, 91 at 86 %, 72 at
84 %, 96 at 65 %, 93 at 53 %, 35 at 38 % and 148 at 31 %; no frame of
theirs is skipped.

How long they last, on 2026-12-24, in console frames, with the-advocate
`0d9f5064`: 82 on map 311, 57 where RPG_RT's lasts 56 and it was 87; 81 on
map 215, 51 where RPG_RT's lasts 50 and it was 96. Uncompressed, 82's
version goes from 28 to 74 KB and 81's from 37 to 81.

## When it stops being enough

A map that fills all eight sprite palettes with its characters and the
inn's gold window: there the animation has no palette, and the converter
says so and does not draw it. See
[Seven palettes on a map with animations](seven-palettes-on-a-map-with-animations.md).
And a map whose sprite tiles and whose ground's are both full, like the
first of A Blurred Line's opening:
[`abl-the-opening-s-maps-have-one-row-for-the-battle-animations`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/abl-the-opening-s-maps-have-one-row-for-the-battle-animations.md).

## As an optimization

What it saves, and where it lives in the code: [Battle animations on the map, shrunk where the map has no room](../optimizations/lossy/pictures-and-animations.md#battle-animations-on-the-map-shrunk-where-the-map-has-no-room), in Optimizations.
