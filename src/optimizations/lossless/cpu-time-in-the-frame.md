# Lossless: CPU time in the frame

## The hottest NPC code, unrolled

What runs for every NPC row on every frame lives in bank 1, run from the
fast mirror, because bank 0 had no room to make it faster: a row that moved
is moved to its place in the sorted table in one search and one block move
—`mvn`/`mvp`—, instead of re-sorting the table or swapping one place at a
time. And hiding the 128 objects at the start of each frame is one store for
each, with no loop.

- **Saves**: scan lines of every frame, on every map.
- **Costs**: some four hundred bytes for the hiding, in whichever code bank has
  room.
- **Where**: `oam_hide` and `fit_far` in `runtime/far_npcs.s`.
- **More**: the header of `runtime/far_npcs.s`.

## The tint's tables are copied, not rebuilt

The tint's three channel tables —products and divisions— are kept in a
pristine copy, `pure`: what blends on top of the working tables, like a
picture's tint, restores them by copying it, and a character's flash
looks the tint up there instead of computing it.

- **Saves**: CPU on every frame of a flash or a tinted picture.
- **Where**: `tint_tables` and `restore_tables` in
  `runtime/character_flash.s`; `pic_palette` in `runtime/picture.s`.
- **More**: the comments of those routines.

## A character flash blends only its sixteen colours, saturated once

A flash blends the character's sixteen colours toward its own on every
frame, and only those: each of the 48 channels with the console's
multiplier and divider, looked up in the tint's `pure`, without building
blended tables for all 32 values of each channel and running the palette
through them. With the screen's saturation off neutral the colours are
saturated first, which is the expensive part, so they are saturated once
per palette and saturation and kept.

- **Saves**: CPU on every frame of a flash, and most of what one cost
  when the screen is desaturated, as the opening of A Blurred Line leaves
  it.
- **Where**: `flash_direct` and `saturated_colors` in
  `runtime/character_flash.s`.
- **More**: the comment at the top of `flash_direct`.

## An NPC off screen is discarded before its row is built

`build_oam` looks at whether a row draws anything and at its X before calling
anything for it, and the rows outside the screen go no further; the Y, with the jump's arc, is looked at first thing in `place_npc`. It
discards the same objects as `emit_object` would, so the OAM comes out the
same.

- **Saves**: CPU on every frame —on a map with many events, most rows are
  off screen—.
- **Where**: `build_oam` and `place_npc` in `runtime/oam.s`.
- **More**: the comment in `build_oam`.

## The raindrops go straight to OAM

A drop lives on a 256x256 surface stuck to the map, one byte per axis, so
each frame's step wraps by itself, and its X on screen never needs a
ninth bit: its two objects are written to OAM directly, not through the
general `emit_object`, and its state is read with long addressing, not
through the WRAM port.

- **Saves**: CPU on every frame it rains —through `emit_object`, a
  hundred and fifty drops took more than half a screen—.
- **Where**: `rain_tick` and `rain_oam` in `runtime/rain.s`.
- **More**: the comments there.

## The timer goes straight to OAM too

The timer's ten objects —five glyphs of two halves— are always on screen,
8x8, at priority 3 and the first in the frame, so nothing `emit_object`
checks for them can come out another way: they are written to OAM
directly, and the count and the small table are left where it would
have left them. The OAM comes out the same, byte for byte.

- **Saves**: CPU on every frame a timer is shown —through `emit_object`
  it cost a few frames on each stone of A Blurred Line's Lazer Teeth, and
  a timer on screen now costs them none—.
- **Where**: `timer_oam` and `timer_glyph_oam` in `runtime/timer.s`.
- **More**: the comment at the top of `timer_oam`.

## A DSP write the register already has is skipped

The music decoder keeps a copy of what it wrote to each DSP register, and
does not write again a value the register already holds.

- **Saves**: writes through the SPC700's ports, every music frame.
- **Where**: `mus_write` and `MUS_SHADOW` in `runtime/music.s`.
- **More**: [Audio](../../internals/audio.md).

## The code runs from the FastROM mirror

Reset and the interrupts arrive in bank 0 and jump at once to its mirror
at `$80`, with `MEMSEL` set, where the cartridge is read at 3.58 MHz
instead of 2.68; every `jsl` into another code bank goes to its mirror
too. Everything fetched from the ROM, starting with the instructions, goes
a third faster.

- **Saves**: CPU on everything that runs.
- **Where**: `MEMSEL` and `FAST` in `runtime/registers.s`; the `jml` in
  `runtime/boot.s`; `MIRRORS` in `rm2k-snes/cartridge/src/banks.rs`.
- **More**: [ExHiROM, 8 MB](../../internals/exhirom.md), and the comment
  on `MEMSEL`.

## LZ2 decompressed with block moves

The decompressor does almost every LZ2 command with an `mvn`: a literal
from the stream, a repeat from the output onto the output, and a fill as
an `mvn` of the output onto itself shifted by one. Its body is written
once per output bank, because `mvn` carries its banks inside the
instruction, and the literal's `mvn`, whose source bank changes, is built
in RAM.

- **Saves**: the frames a map load and the return from a battle spend
  decompressing.
- **Where**: `lz2_grid` and `lz2_backdrop` in `runtime/decompress.s`;
  `LZ2_TRAMPOLINE_LIT` in `runtime/far_ram.s`.
- **More**: the header of `runtime/decompress.s`.

## A battle animation's rows uploaded from the cartridge

The rows of a battle animation listed in `[graphics]
uncompressed_battle_animations` travel as they go up, and the vblank uploads
them straight from the cartridge. In LZ2, a row is decompressed, its tiles
put in their place and the ones of the row before erased, all in the turn.

- **Saves**: 70 to 250 of the turn's 262 lines, on every turn of an
  animation that changes two rows a frame; and costs two to three times the
  ROM of the rows in LZ2.
- **Where**: `anim_row_next` and `anim_drawing_dma` in
  `runtime/battle_animation.s`; `row_as_it_goes_up` in
  `rm2k-snes/mapdata/src/emit.rs`.
- **More**: [The shrunk battle animation](../../divergences/the-shrunk-battle-animation.md).

## One vblank budget, counted in poses

Everything uploaded to VRAM in the vblank takes from the same budget,
counted in poses: a tint or a flash, a line of the message window, a map
strip, a step of the ChipSet animation, a battle animation frame and a
painted map's slots subtract what they weigh, and the poses get what is
left. A pose that does not fit waits for the next vblank; the hero's goes
first.

- **Saves**: what would otherwise be lost —a DMA that lands outside the
  vblank writes nothing—, at the price of a character's pose arriving a
  frame later.
- **Where**: `flush_video` in `runtime/vblank.s`; `vq_cap` in
  `runtime/low_ram.s`; `anim_flush` in `runtime/chipset_animation.s`;
  `paint_flush` in `runtime/painted.s`; `vram_drain` in
  `runtime/load_graphics.s`.
- **More**: the comments in `flush_video`.

## The tint is a table per channel

The screen tint scales each channel the same way for every colour, so it
is computed for the 32 values a channel can take, one table per channel,
and each colour is looked up; the saturation, which needs the whole
colour, goes [in tables of its own](#the-tints-saturation-is-two-lookups-and-a-distance),
and only when the tint asks for it.

- **Saves**: CPU —32 computations per channel instead of one per colour—.
- **Where**: `channel_table`, `tint_palette` and `apply_tint` in
  `runtime/tint.s`.
- **More**: the comments of those routines.

## The tint's saturation is two lookups and a distance

A tint's saturation moves a colour's three channels toward its gray or
away from it, which worked out colour by colour is nine products and three
divisions. The gray is the sum of two lookups instead, one per byte of the
colour, in tables solved for so that it is exact on all 32,768 colours. And
what a channel becomes depends only on how far it is from the gray, so one
table of 63 distances, rebuilt when the tint changes, serves the three
channels of every colour. A colour equal to the one before it takes its
result.

- **Saves**: about four fifths of a saturated tint's time: LISA: The
  First's fade into its map 3 went from 1.56 frames a tick to one.
- **Where**: `sat_tables` and `tint_colors_saturated` in
  `runtime/tint_saturated.s`; `light.rs` in `rm2k-snes/mapdata/`.
- **More**: the header of both files, and the task,
  [the fade into map 3](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/lisa-the-first-the-fade-into-map-3-runs-at-two-thirds-of-the-speed.md).

## The tint's tables are walked, and go straight to the shadow

Each entry of a channel's table is `j * value / 100`, so it is walked from
the one before it with a remainder instead of multiplied and divided; and
with neutral saturation the colours are written straight into the shadow
of CGRAM, without building them apart and copying them after. A fade does
both every other frame.

- **Saves**: CPU on every step of a fade, and on every tint: about half
  the tables' time and a third of the colours'.
- **Where**: `channel_table`, `tint_palette` and `neutral_colors` in
  `runtime/tint.s`.
- **More**: the comments there, and
  [A tint fade moves every other frame](../../divergences/a-tint-fade-moves-every-other-frame.md).

## The screen flash walks its table

A flash moves every channel toward its colour by a fraction that only
depends on the distance, which goes down by one to the target and up by
one after it, so the products are walked along a row of a table instead
of computing an index for each entry.

- **Saves**: CPU on every frame of a flash.
- **Where**: `one_flash_table` in `runtime/screen_flash.s`.
- **More**: the comment on `one_flash_table`.

## A moving event's row and its slot are remembered

A move route slot remembers the row of its event in the NPC table, and
trusts it while it still belongs to that event; a parallel page's state
remembers its event's route slot; and the search for a slot stops at the
highest one used since the map loaded.

- **Saves**: CPU —searches that ran for every moving event and every
  parallel page, on every frame—.
- **Where**: `slot_npc` in `runtime/far_npcs.s`; `PAIR_SLOT` in
  `runtime/far_ram.s`; `route_ev_cap` in `runtime/low_ram.s`.
- **More**: the comments there.

## A row that did not move keeps its place

An event that walks spends part of its ticks standing on its cell, between a
step and the next. If its row already says where it stands, only its pose is
looked at: its position is not written again, nor its place in the sorted
table looked for.

- **Saves**: CPU on every frame, for each walker between steps.
- **Where**: `refresh_npc` in `runtime/npcs.s`.
- **More**: the comment there.

## A character that keeps its slot of the cache is told so at once

On a map whose sprite slots are a cache, every character on screen asks on
every frame for the slot that holds its pose, and nearly always it is the one
it had. That answer has a way of its own, which notes nothing for whoever
would have to look for another slot.

- **Saves**: CPU on every frame of those maps, over half of what asking cost
  for each character on screen.
- **Where**: `runtime/cache_quick.s`, before `cache_want` in
  `runtime/cache_slots.s`.
- **More**: its header.

## A route that ended costs only the question

An event a `MoveEvent` moved keeps its route slot for as long as the map
lasts: it is where the speed, the frequency and the flags the route left
live, which RM2k keeps after a route. Once the route is over, with no step,
jump or wait in progress, the walk cycle settled and the row already showing
its pose, the slot's work is skipped. It is asked on every tick and not
noted, since a page, another route, a turn toward the hero or the end of a
battle can all give a character at rest something to do.

- **Saves**: CPU on every frame of a map whose scene moved many events —two
  thirds of what their slots took—. On The Longing Ribbon's South Face, whose
  scene closes two gates with eleven routes, that was what the rain needed.
- **Where**: `slot_rests` in `runtime/far_npcs.s`; `slot_frame` in
  `runtime/event_routes.s`.
- **More**: the comment on `slot_rests`.

## The events' passability is looked at only when some row imposes it

When the map loads, one pass says whether any event row carries
passability bits of its own —an event drawn with a tile—, and if none
does, the collision does not walk the rows to ask. If one event does, it is
asked whether that one stands there. And if several do, the rows are walked
from the last one, four at a time and asking first for the event's column, up
to the first of a higher layer: the table is sorted by layer, and only a tile
below the hero imposes.

- **Saves**: CPU on every step that asks for passability, twice a step.
- **Where**: `pass_look`, `pass_near` and `pass_with_event` in
  `runtime/hero.s`.
- **More**: the comments on them.

## Who stands on a cell is looked for eight events a turn

A step asks who stands on the cell it goes to, and so does every frame the
hero is held against something. Both walk the positions of all the map's
events, a hundred and twenty at most, in one loop unrolled by eight that
holds the x it looks for in the accumulator and looks at the y only where the
x is the same.

- **Saves**: CPU on every step and every bump, more than half of the walk.
- **Where**: `ev_on_cell` in `runtime/ev_on_cell.s`, for `cell_blocked` and
  `action_in_cell`.
- **More**: the header of the routine.

## An event drawn with tiles, across the edge of the screen

An event drawn with a ChipSet tile is four 8x8 objects. The four were already
written at once with the tile whole on screen; now the ones a tile lacks and
the half past the top or the bottom are left out once for the tile, and what
is left goes straight to OAM too. Only at the sides of the screen, or with the
OAM about to fill up, is each one asked where it is.

- **Saves**: CPU on every frame of a map with rows of such events.
- **Where**: `tiled_npc` in `runtime/tiled_rows.s`.
- **More**: the comments there.

## The NPC table is copied to RAM when the map loads

Of the map's tables, the NPC one is the only one copied to bank 0's RAM
instead of read through a pointer: `build_oam` reads it with an index at
several offsets, and that is one instruction per field instead of three.

- **Saves**: CPU on every frame.
- **Costs**: a copy per map load —a loop, not a DMA—, and bank 0's RAM.
- **Where**: `npc_buf` in `runtime/low_ram.s`; `load_npcs` in
  `runtime/load_graphics.s`.
- **More**: the comment on `npc_buf`.

## A picture's palette, only when its tone really changed

A picture whose tone moves over some frames rebuilds its palette only on
the frames the step changes the tone, not on every frame of the ramp.

- **Saves**: CPU —products and divisions for the same colours—.
- **Where**: `pic_ramp_step` in `runtime/picture_far.s`.
- **More**: the comment on `pic_ramp_step`.

## The timer counts seconds

The timer keeps seconds and the frames left in the second, not frames,
and its four digits are worked out when the second changes, so nothing
divides by 60 every frame.

- **Saves**: CPU on every frame the timer runs.
- **Where**: `timer_tick` and `timer_digits` in `runtime/timer.s`;
  `timer_sec` and `timer_sub` in `runtime/low_ram.s`.
- **More**: the comment on `timer_sec`.

## The pictures' loops walk only the slots in use

The loops that walk the picture slots every frame —their ramps, their
objects, their translucency— stop one past the highest slot shown since
the map was entered, and a flag says whether some palette waits for the
vblank, so the upload does not walk the palettes to find none.

- **Saves**: CPU on every frame, on every map, including the ones that
  show one picture or none.
- **Where**: `pic_last` and `pic_dirty` in `runtime/picture.s`, set by
  `pic_show` and `pic_clear` and read by `pic_tick` and `pic_oam` in
  `runtime/picture_far.s` and `pic_blend` and `pic_flush` in
  `runtime/picture.s`.
- **More**: the comment on `pic_last`.

## A zoom's texture goes up while the picture stands still

A big picture that a `MovePicture` zooms is shown still in VRAM's upper
half, and its mode 7 texture goes up into the lower half a piece per
vblank meanwhile, so switching to mode 7 when the zoom starts costs no
frame; once mode 7 is on screen, what the window needs goes back to the
upper half the same way. Only a zoom that comes before the texture is up
sends the rest with the screen off.

- **Saves**: frames —the black ones a texture uploaded at once would
  cost—.
- **Where**: `big_m7_piece`, `big_m7_vblank` and `big_m7_texture_now` in
  `runtime/big_picture_zoom.s`.
- **More**: the header of `runtime/big_picture_zoom.s`; [The VRAM
  split](../../internals/vram.md#a-big-picture-with-zoom-uses-the-other-half).

## A fade rewrites only the volumes that changed

On each frame of a `FadeOutBGM` the music's voice volumes are scaled
again, but each is compared with what the previous frame's level gave and
written only if it differs: a long fade moves each volume once every so
many frames.

- **Saves**: writes through the SPC700's ports, each with its wait, on
  every frame of a fade.
- **Where**: `voices_refresh` and `volume_refresh` in `runtime/music.s`.
- **More**: the comment on `voices_refresh`.

## In mode 7, the music multiplies by a table of squares

The music scales its volumes with the PPU's multiplier, which in mode 7 is
the matrix being drawn; while a big picture zooms it multiplies by hand
instead, as two lookups in a table of quarter squares,
`m × f = q(m + f) − q(|f − m|)`, because a loop of shifts and adds took
longer than the music has before the vblank.

- **Saves**: CPU in `irq_music` during a zoom.
- **Costs**: ROM for the table, in a far bank.
- **Where**: `mpym` and `quarter_squares` in `runtime/music.s`.
- **More**: the comment on `mpym`.

## A page that returns to nobody does not call bank 1

Every page's end goes through `op_done`, a parallel page's once a frame, and
it looks at the call depth itself instead of always calling `call_leave` in
bank 1 with a `jsl`: the page that returns to nobody, which is almost all of
them, pays seven cycles.

- **Saves**: CPU —with the `jsl` on every end, A Blurred Line's race lost
  fifty frames in a thousand—.
- **Where**: `op_done` in `runtime/interpreter.s`.

## The title image is decompressed while the boot waits

The boot waits a fixed number of frames, `BOOT_FRAMES`, and the title image
is decompressed to WRAM before that wait instead of when the title is
shown; `title_upload` only uploads it.

- **Saves**: frames of black before the title —about nine—.
- **Where**: the boot in `runtime/boot.s`; `title_upload` in `runtime/title.s`.

## The window's scroll goes by indirect HDMA

While a message is up, BG2's scroll changes by stretch —the camera on the
map's, the window's own on its—, and a window without a background splits
into up to six entries. So the channel is indirect: each entry points at
one of two four-byte blocks, the camera's or the window's, and the vblank
writes the camera once and not once per stretch; the window's is written
when it appears.

- **Saves**: CPU in the vblank while a message is up.
- **Where**: `build_hdma` in `runtime/messages.s`; `run_emit` in
  `runtime/message_place.s`; `flush_video` in `runtime/vblank.s`.
- **More**: [The window without a background does not cover the
  characters](../../divergences/the-window-without-a-background-does-not-cover-the-characters.md).
