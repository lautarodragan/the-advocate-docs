# Tiles changed past the thirty-second

## What

`TileSubstitution` takes effect on 32 of the map's blocks at once. With that
many changed, **one more stays as it was**: it is drawn, and walked, as the
map has it. RM2k has no limit.

What counts is the 16x16 block, both layers together: an RM2k tile is as many
blocks as it has combinations with the other layer, and a block changed
again, or back, takes no more room.

## Why

The console does not rewrite the map: it keeps a table of which block is
drawn in place of which, and looks each cell up in it while there is
something in it (`cell_replaced` in `runtime/map_window.s`). The lookup walks
the table, so a long one costs on every cell that scrolls in.

## How it looks today

No game ported reaches it. Of those measured, the most is Unterwegs in
Düsterburg's, 22 on one map; until 2026-12-19 the table held 16 and such a
map stopped the build. The converter warns of a map that can get there
—`tiles-not-changed` in `degradations.json`— and the size is `SUB_MAX`, in
`runtime/low_ram.s` and in rm2k-snes-convert.
