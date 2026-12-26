# Maps

#### The map is not stored as a tilemap

Expanded, it would not fit in the cartridge: 1000×80 cells at two bytes
each are 156 KB, more than the whole ROM. What is stored is **RM2k's 16×16
cell**, which is the unit the game was drawn with and which repeats a lot.

```text
map 52, 1000x80 cells    expanded tilemap   160,000 B
                         block grid          40,000 B + 1,744 B of table
```

A block carries its four background cells, its four cells of the layer
above, and its passability, all together. In the whole game the maximum is
512 distinct blocks. The console finds a block's record by shifting its
number four bits in a 16-bit register, so a map can have up to 4096; before
that, the table has to fit in WRAM behind the grid, and the converter stops
on a map that does not (see below). The Longing Ribbon's wildernesses pass
1024, which was the limit until 2026-12-18.

Having passability travel in the block **erased the whole collision
table** —one byte per cell, up to 20 KB—. And it is not a shortcut: two
cells that are drawn the same could have different permissions if they came
from different ChipSet tiles, so passability goes into the key blocks are
deduplicated by, and those two separate on their own.

The block's passability byte carries the four sides, one bit each, and
**the counter**, RM2k's own `0x40` of the upper tile's passages, which the
action key reaches across (`PASS_COUNTER`, `counter_cell` in
`runtime/action_key.s`). It rides in a byte that already went to the
cartridge, so it costs no ROM, and a `TileSubstitution`, which swaps
blocks, carries the new tile's as RM2k does.

Where the hero is inside the grid isn't an index either but a **pointer
that moves with him**, one cell or one row per step. That way nothing ever
has to multiply or build a 24-bit address from scratch, which is awkward
because the grid crosses banks and the banks are not contiguous: going past
`$FFFF` leads to the next bank's `$8000`, and only `ptr_more` and
`ptr_minus` know that —and, on a grid that stays in the cartridge, that
there the next bank's `$0000` follows (see below)—.

#### The grid lives in WRAM, and the cartridge carries it compressed

Since 2026-09-26 the grid travels in the cartridge as LZ2 and is
decompressed whole when the map loads, at `$7E8000`, continuing at
`$7F8000` if it is over 32 KB (`GRID` in `runtime/far_ram.s`,
`lz2_grid` in `decompress.s`). The upper halves of two consecutive WRAM
banks have the shape of two LoROM banks, so the readers didn't change:
the pointer used to point into the cartridge, now it points into WRAM. A
battle overwrites the `$7F` half, and `back_from_battle` decompresses it
again. What reserving that RAM cost and how it is reverted:
[the grid lives in WRAM](../optimizations/lossless/the-map/the-grid-in-wram.md).

**A cell is one byte in a map with at most 256 blocks**, and two in the
others, since 2026-10-17. Most maps have that few —305 of A Blurred Line's
313 that day—, and narrow is not kept for the maps that need it: every map
that can goes narrow, so the suite plays that path on every map and not on
one. The record says it in the fourth byte of the grid's pointer
(`M_GRID_NARROW`), which a pointer does not use; `enter_map` turns it into
`cell_bytes` and `cell_mask`, and whoever reads a cell masks it with the
second and whoever steps over the grid steps the first. The 64 KB then hold
65,536 cells less what lives behind the grid, instead of 32,768 less half
of it: Zounds' dream, 200x200, is 40,000 bytes. Which maps go narrow and
the limits: `cell_bytes` in `materials.rs` of `rm2k-snes/mapdata/`. It is
decided after Wally converts the map, because it needs its blocks: see
[the converter's stages](the-converters-stages.md#6-the-grid-in-wram).

#### A grid too big for WRAM stays in the cartridge

**A map whose grid fits in WRAM neither way keeps it in the cartridge**,
raw, since 2026-11-29: Vampires Dawn's world, 300x300 and more than 256
blocks, is 180,000 bytes. One byte a cell if it has at most 256 blocks, as
in WRAM; its two `map_cells` streams are empty, so what lives behind the
grid starts at `$7F8000`, and bit 1 of the record's `M_GRID_NARROW` says
where the grid is (`Map::grid_in_rom` in `request.rs`). It goes as one
block of more than a bank, which the packing starts at a whole bank and
continues into the next ones: **in the cartridge the grid is linear**,
`$FFFF` followed by the next bank's `$0000`, not two upper halves. The
grid is never written —a `TileSubstitution` is a pair applied after the
read—, so reading it from the cartridge loses nothing; the one writer, an
event drawn into the background, the converter refuses on such a map.

What changes in the ROM is what builds or moves the pointer: `ptr_more`,
`ptr_minus` and `ptr_more_far` skip the lower half only on a WRAM grid,
`window_start` starts at the map's `grid_base`, and `cell_ptr` and
`wrap_ptr`, whose sixteen-bit offset fits 64 KB, go to `grid_ptr`, which
computes it in 24 bits (`runtime/rom_grid.s`). **Only a cartridge with
such a map assembles any of it** —`rom_grids` in the `.inc`—: every other
cartridge comes out byte for byte as before. A map is left out only when
its block table does not fit in WRAM even with no grid in front of it, with
a warning and a `map-left-out` in `degradations.json`, whose
[report](pipeline.md#a-map-left-out-says-why-and-what-can-be-done) says by how
much the blocks pass, and a teleport to it is the box that says the map is
missing. Two cells with the same tile below and the same above are one block.

The same happens with the tiles of the background, of the layer above, of
the sprites, and with the drawings of the ChipSet animation: they travel as
LZ2, are decompressed to `$7F0000` and uploaded with the same DMA as
before. The animation drawings stay at `$7F6000` for as long as the map
lasts, because they are uploaded every time the clock changes. How each
block is split into streams and with which WRAM limits: `materials.rs` in
`rm2k-snes/mapdata/`; the format and the compressor:
`snes/lz2/`, which the emission uses as a library.

And since 2026-10-01, **the block table, its passability and the event
bytecode**: the CPU reads them while the game is played, so they are not
uploaded to VRAM but live in WRAM **right behind the grid**, in the `$7F`
half. The blocks travel as a third stream stuck to the two of the grid, and
the bytecode in one of its own, which the `map_code` table names;
`lz2_grid` decompresses each where the previous one ended, and they come
back with it after a battle. Since 2026-11-16 **the event page table** goes
last, right behind the bytecode, as the second stream of the bytecode's
block, and the record's `pages` points there (`pages_in_wram` in
`record.rs`). What happens to a page that keeps running in
another map: see [Events](events.md). The address is not computed by the
ROM: the converter puts it in the map's record (`map_ram_pointers` in
`record.rs`), and the test below checks that it matches where things ended
up. The converter stops if a map doesn't fit: what the grid takes of `$7F`
plus what goes behind it can't exceed its 32 KB. The bytecode and the page
table are the exceptions: a map whose code does not fit keeps it in the
cartridge (see [Events](events.md)), and its page table with it, whose
pointers are then labels the linker sets; and a page table that does not
fit behind the bytecode stays in the cartridge on its own.

What is left in VRAM and WRAM after loading is compared by
`tests/rpgmaker/test_decompressed_load.py` in the ABL port against what
the converter leaves uncompressed in ABL's `build/<cartridge>/crudos/`.

#### What goes in the layer above

A tile RM2k draws above the hero —a lower tile with the "above" or wall
bit, an upper tile with "above"— goes to the layer above, BG2, so the hero
and the events walk behind it. **Unless no character can ever be drawn
under it**: since 2026-11-02 the tiles above the hero of a cell no sprite
can cover are drawn into the background, over the cell's own tiles below,
as RM2k stacks them. The map looks the same, pixel for pixel; what changes
is that the window without a background, which takes BG2 on its lines,
no longer blacks those cells out —see [The window without a background
does not cover the characters](../divergences/the-window-without-a-background-does-not-cover-the-characters.md)—,
and that BG2 carries less.

**Only over nothing**: a cell goes below only if what shows through its
tile above is black or the panorama's hole —a cave's ceiling, a wall
drawn only on top—. There the background's new cell is the tile above
alone, so there are as many as the layer above had, and as many blocks.
Over something drawn —a roof's edge over grass— every pair would be a
cell of its own, 8-bit, and on 2026-11-02 that took A Blurred Line past
its cartridge. It is also where it shows: over nothing the window leaves
the cell black, over grass it leaves grass.

**And only if the map loses nothing for it.** The tiles move to the
background with their colours, and a background that was full would pay
for them elsewhere —merging colours, or fusing cells to fit its layout—:
on 2026-11-02 that was 36 of Vampires Dawn's maps. So Wally converts the
map both ways and keeps the lowered one only if its panorama goes the same
way, neither layer merges more colours and no more cells are fused
(`lowering_costs` in `map.rs`); if not, the log says why they stay above.

**A project asks for it**, with `[graphics] unreachable_above_below =
true` in its `advocate.toml`: what goes below moves from the 4-bit layer
above to the 8-bit background, a few more bytes per map, and a cartridge
with no bank left —A Blurred Line's release, that day— does not take them.
Without the key the converter sends Wally no `reach` and every tile above
the hero goes above, as before.

**Which cells** is RM2k's question, and rm2k-rules answers it,
`reach::covered` in the-advocate: a character's 24x32 frame on cell (x, y)
covers 4 px of x−1 and x+1 and all of y−1, so the cells to keep above are
those beside or above a cell where some character can be, at some moment.
Where a character can be is a fixed point over everything that can move
one on the map: the hero walks every cell passable from some side from
wherever he arrives; an event walks wherever its movement type takes it;
and every move route that can run there —a page's own, a `MoveEvent` of a
page, of a common event or of a test page— is walked from every cell its
character can be on, through walls if it turns that on, jumping where it
jumps —a jump lands on a cell passable from some side, and rises a row
more—. A page that starts by the action key or a touch walks the hero from
beside its event, which is what keeps a door that walks him through a wall
from walking him through every wall. An autostart page that asks for
nothing, under pages that ask only for switches nothing on the map turns
off, and that takes him off the map before it ends, walks him from where
he arrives; and if it turns on for good every switch of a page above it
—no command of the whole game turns them off— it runs once, so from where
he first arrives, and not from a place a recall puts him on later: A
Blurred Line's Hover-Tram trip.

**Where the hero arrives** only the whole cartridge knows: the converter
gathers it once (`reach.rs` in rm2k-snes-convert) —the game's start, every
`Teleport`, teleport and escape target into the map, the vehicles— and
sends it in each map's Wally request as `reach`, with the switches some
command of the game can turn off, which say whether a scene runs once.
Wally's background half
draws the cells (`layers::below` and `lower_cells`); the characters half
knows nothing of it.

**What cannot be proved stays above**, and some things put a character
anywhere, which keeps the whole map above: a `ChangeEventLocation` by
variables, a route that leaves walking through walls on for someone who
then walks on his own, an airship. A cell with a tile a `TileSubstitution`
names stays above too, because its block is swapped by tile. **The one
thing taken on trust** is a `RecallToLocation` to a place the game works
out —ABL recalls the hero's cell five rows up—: it is taken to be a cell
one can step on, of any map, or, when the variable that holds the recall's
map is only ever set to numbers, of those maps. Test pages count as the
game's here: in A Blurred Line a test case that divided that variable sent
the hero, for the converter, to every map, and taking it out drew still
events into the background of maps the case never visited —see
[`abl-the-moved-tests-cases-leave-its-maps`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/abl-the-moved-tests-cases-leave-its-maps.md)—.

The converter's log says, map by map, `N cells draw their tiles above the
hero below`. What it does not follow is variables: Zounds' map 96 keeps
its whole ceiling above because a statue there is pushed through walls
only when its own coordinates, copied to two variables, say so.

#### The grid changes under the events drawn into it

A still event that changes pose can be drawn into the background instead
of as an object, in a game that asks for it —see [Still events drawn into
the background](../divergences/still-events-drawn-into-the-background.md)—.
Its cell gets one block per pose, built as the substitutions' are, in
rows drawn below the map and cut off once the blocks exist; the grid
starts with the pose its row starts with. **The grid is written while
the map runs**: when the row's page or a route's turn changes the pose,
`posed_row` in `runtime/posed.s` of the-advocate puts the pose's block in
the event's cell of the grid, through the WRAM port, and the cell's four
tilemap words in two runs —its top row and its bottom row, joined with the
cells beside it— that go up by DMA in the next vblank, if the window
holds the cell. The runs live at the top of `$7F`'s upper half, in
`GRID_TOP` —see [The WRAM map](wram.md)—. The strips read the grid, so a
cell the window builds later comes out right; a battle, which overwrites
the grid and the runs, gets each cell written again and the runs emptied
before the window is rebuilt (`posed_sync`).

One that is drawn past its cell —a person, whose head is on the cell
above— has only what falls inside its cell in each pose's block; what
falls on the cells around it is the same in every pose, so it is drawn
into those cells' own blocks once, and the console never writes them:
see `spill` in `posed.rs` of Wally.

The record the console reads, map by map: `posed.rs` in
rm2k-snes-mapdata. The row is still a row of the table: the priority bits
of its attributes say 3 —no character's object has it—, its palette bits
which of its characters it shows, and its tile byte its number in the
record.

Still events that come and go together, each drawn past its cell, are
drawn in as a **group** —`group.rs` in Wally—: every cell any of them
draws on gets one block with all of them, built in the same rows below the
map after the posed events' cells, and the grid starts with the map's own
blocks, without them. Their rows leave the table; one of them, the
leader, has its page record say its graphic follows the page, so
`pick_by_ev` notes its active page on every refresh though it has no row.
`group_apply_l` in `runtime/posed.s` compares that with what each
group's cells show and, when they differ, writes every cell of the group
into the grid through the WRAM port: on entering the map, after
`page_routes` and before the window is filled (`group_enter`); after a
refresh in `map_events` (`group_refresh`), which also asks `sub_bulk`
for the window again, as a `TileSubstitution` does, at the end of the
same tick; and back from a battle (`group_sync`), next to `posed_sync`.
The record, `group_table` in `posed.rs` of rm2k-snes-mapdata, has each
group's leader and each cell's place in the grid, with its block with the
group and without it.

#### A map with another ChipSet

`ChangeMapTileset` draws and walks the same cells with another ChipSet,
and since 2026-11-23 the console does it for the ChipSets a map's own pages
ask for —what it does not model: [What `ChangeMapTileset` does not
model](../divergences/what-changemaptileset-does-not-model.md)—. The
converter asks Wally for the map once more with each (`variants.rs` in
rm2k-snes-convert), and **numbers the blocks by all the conversions at
once**: a cell's block is the tuple of the blocks it got from each, so
every ChipSet's block table has the map's size and the grid is the same.

Each ChipSet is then a **variant**: a whole record of `map_table` behind
the maps', a copy of the map's with its tiles, colours, layer above,
animation, terrain and grid-with-block-table pointing to its own blocks,
and an `anim_table` entry in the same place (`variant_data` in
`record.rs` of rm2k-snes-mapdata). `runtime/tileset.s` swaps one in by
pointing `map_ofs` at its record —so the strips, the animation and the
loads after a menu or a battle follow it— and decompressing its block
table alone over the map's, behind the grid, from `tileset_table`; if
either the one going out or the one coming in draws otherwise than the
map, it uploads the drawing too, with the screen off for the tick. A
ChipSet with the map's picture and animation brings only its passability
and terrain, and nothing goes to VRAM. `enter_map` points `map_ofs` back
at the map's own record.

#### A map for each side of a switch

A game's towns can be two maps in all but their cells: by night, a page
that runs as the map loads puts up another ChipSet and another panorama, and
every tree has a page for it, under the night's switch. A variant of the ones
above does not do —it takes no panorama, no `TileSubstitution` and no event
drawn otherwise—, and an event of two pages is no single drawing, so nothing
paints it into the map.

If the switch never changes with the map up, the cartridge can carry it
**twice, whole**, since 2026-12-26, and a project says which:

```toml
[[maps.by_switch]]
switch = 3001
maps = [200, 312, 314]
```

`by_switch.rs` in rm2k-snes-convert does it to the game's dump, before any
stage reads it. The map in its place is the one with the switch off, and the
one with it on goes last, with a number of its own past the game's. On each,
a page that asks for the switch loses the condition or goes, and so do the
ones under a page without conditions, which RM2k never picks; the arm of a
branch on the switch that is not taken is emptied; and the ChipSet and the
panorama put up as the map loads, before anything that takes time, are the
map's own. Every `Teleport` to it, of a map or a common event, becomes a branch
on the switch with one to each. So for every stage they are two maps like any
other, each with its colours, its depth, its layout and its events painted into
it, whatever follows the teleports from map to map sees both, and the runtime
knows nothing: only the table of RM2k ids has the same number for both.

**What it costs** is the second map: what of it can travel in the `.msu`
does, in a game that has it there. The music is one package for both, with what
either plays.

**What is checked**, and stops the build saying which event does it: that no
page of the map, no common event, no item and no skill changes the switch; that
no page changes it after jumping there; and that none goes on after the jump
with a `ShowPicture` or a `ChangePBG`, which are numbered in the map's own
tables. If one of the two does not fit the console, the map is tried whole, as
if it had not been asked for, with a warning. What it does not do: a
`RecallToLocation` to a place memorized there goes to the side with the switch
off, and the build says so if the game has one.

#### A map that loops

A map with RM2k's `scroll_type` loops on that axis —a torus: the hero,
the events and the camera go across its edge to the other side—, and since
2026-10-19 the console does it too, in `runtime/wrap.s` of the-advocate.
What RM2k does and which maps of the ports use it:
[Maps that wrap around](../research/2026-10-19-maps-that-wrap.md).

**The record says which axes** in the fourth byte of its last pointer, the
ChipSet animation's (`M_WRAP`: bit 0 across, bit 1 down), as the grid's
says whether it is narrow; the converter decides it (`wrap_axes` in
`emit.rs` of rm2k-snes-convert). An axis does not loop on a map narrower
than 20 cells across or 15 down, nor on a painted map —none of the ports'
is either—, and such a map says `map-does-not-wrap` in
`degradations.json`.

**The camera becomes a continuous view.** The window keeps cell (x, y) in
slot (x mod 64, y mod 32), and a map's width is not a multiple of 64, so a
camera that jumped by a lap at the seam would move every slot with it. On a
looping axis `camera_x` —what the window and the scroll registers follow—
moves by the change of the camera on the map, the short way round, and is
kept between 2048 and 10240 by jumps of 4096, a multiple of the window,
with `win_col` moved the same. Whatever subtracts the camera from a
position —the characters in OAM, the battle animation over one, the
message that dodges the hero, the walkers' "in sight"— folds the result
into one lap of the map around the screen. That is also why a looping axis
needs 20 cells by 15: a lap wider than the screen by a character on each
side never shows one on both sides, so RM2k's clones are not needed.

**The strips read the map modulo its size**: on a looping map
`build_column` and `build_row` are `wrap.s`'s, which compute the map's
column of a window column from the view and point into the grid again at
the seam. The pointer that moves with the hero is computed again when his
step crosses a seam —his straight step across goes through `cell_allowed`,
as his diagonal does—, and so is the one a step checks for an event.

**All of it is assembled only into a cartridge with a map that loops**, in
`FAR3`, called with `jsl` from hooks in bank 0, and a cartridge without one
—A Blurred Line's, The Book of Three's— comes out byte for byte as before.
The hooks that do the whole of a routine return from it without a branch
of their own, which is what bank 0 can afford: `RTS0` in `wrap.s` takes the
`jsl`'s three bytes off and jumps to an `rts` in bank 0. The other way,
`CALL0` calls a bank 0 routine that ends in `rts` by pushing where that
`rts` goes —an `rtl` in bank 0— and where the `rtl` comes back to, and
jumping. Both are plain `jml`s, and Goombario follows both paths. `CALL0`
was born here and lives in `runtime/registers.s` since 2026-11-17, when
the screens and the reset's init used it to leave bank 0.

What it does not do, because no map of the ports needs it: clones of a
character on both sides of a seam, the panorama's rule on a looping axis, a
jump across a seam, the action key and an event's bump on the hero across a
seam, and the order of the characters across a horizontal seam.
