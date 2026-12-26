# The converter decides the VRAM split

The 64 KB can't be split any way one likes: the base of the sprite tiles
goes in steps of 16 KB, that of each background in steps of 8 KB, and that
of each tilemap in steps of 2 KB. Every map carries the message window,
which asks for 8 KB of tiles and 2 KB of tilemap of its own —the tilemap
holds two planes of ten rows, the window and the window without a frame,
and which one is seen and on which lines is said by HDMA: see
`message_place.s`—, and the tilemap of the layer above is fixed at the end.
With that there is no layout that serves every map: which one applies is
decided by the converter —along with the ready-made values of `OBSEL` and
`BG12NBA`, and since 2026-09-25 the address of the background tilemap— and
travels in the `.inc`. The ROM chooses nothing.

The window's 256 tiles are 240 for its text area, one per cell, which the
cartridge writes the letters into, and 16 for its frame and its arrow. A
System whose frame needs more —a gradient behind a frame that lets it
through— is fused until it fits, and the bank stays the same: see [A
window with a gradient is fused until it
fits](../optimizations/lossy/tiles/a-window-with-a-gradient.md). Why the background is
8-bit to begin with: [Mode 3 by default](mode-3.md).

There are six, and `vram_layout` returns **the first one that fits**, so
adding one at the end doesn't change the layout of any map that already
had one. There are six more —the five of a map that shows its panorama
and the painted map's, see below—, which `vram_layout` never returns:

```text
window         sprites 448 | window_map | bg 448 | map $5800 | above 128 | window 256
window+bg      sprites 256 | bg 480  | window_map | map $5800 | above 128 | window 256
window+sprite  sprites 512 | bg 384  | window_map | map $5800 | above 128 | window 256
window+both    sprites 384 | map $1800 | bg 480  | window_map | above 128 | window 256
window+ceiling sprites 256 | bg 544  | window_map | map $5800 | above 128 | window 256
window+above   sprites 384 | map $1800 | bg 384  | above 256 | window 256 | window_map
```

In the code they are `LAYOUT_WINDOW`, `LAYOUT_WINDOW_BG`,
`LAYOUT_WINDOW_SPRITE`, `LAYOUT_WINDOW_BOTH`, `LAYOUT_WINDOW_BG_CEILING` and
`LAYOUT_WINDOW_ABOVE`.

The details, with the addresses, are in `LAYOUT_WINDOW*` in `vram.rs` of
`rm2k-snes/mapdata/`, and `check_splits` checks that each one
respects the hardware's alignments and what the ROM assumes. The long
reasoning behind each layout stayed in the history of
`tools/port/vram.py`, where they lived until 2026-10-01.

"+sprite" is asked for by **Delcentric Factory**, the road to the
auditorium: it spends 217 background tiles and **475 sprite tiles** —26
NPCs with a CharSet are 28 slots, that is exactly 448 tiles, and on top
come the 8 glyphs of the timer and the 19 raindrops—. The 512 is not a
choice: it is the hardware's ceiling, because the name field of OAM has
nine bits and with `OBSEL`'s name select at zero the two tables are stuck
together.

"+both" is asked for by **`Sector 34 With Car`**, map 38: 476 background
tiles and 347 sprite tiles. In bytes it fit in the other three; what didn't
allow it was the background tilemap nailed at $5800, which cuts BG1's bank
at 448 tiles. It was the first layout to move it —"+above" and the
panorama ones moved it later too—: it brings it down to the 2 KB left
between the sprites and the background, and the ROM reads it
from `FAR_VRAM_MAP` when building rows and columns.

## Where the ceiling is

Enumerating every base the hardware allows —with the layer above and the
window stuck together, and the tilemap of the layer above at $7800—, the
maximum of background tiles for each sprite cap is:

```text
sprites      256   320   384   448   512
background   544   512   480   448   416
```

And it is the same with the background tilemap free or nailed at $5800:
moving it doesn't shift the ceiling. What does change is which layouts
respect the save-slot screen, which overwrites $2000..$4000 —and, like the
pause menu, $4000..$4C00 with its cursor's BG1— and counts on `load_map` to
restore it: with the tilemap at $5800, 347 sprites leave 448
for the background; moving it, 480. That is what it was moved for.

Two of the layouts are below the ceiling —"+bg" could give 544 and
"+sprite" 416—. Raising them would change the layout of the maps that
already use them.

"+bg" was asked for by **the world**, map 66: 527 background tiles and 222
sprite tiles. Instead of raising "+bg", "+ceiling" was added at the end,
which is "+bg" with the 544: the maps that were already there stay where
they were. And 544 tiles of 8bpp are 34 KB, more than the LZ2 load buffer,
so that background travels in two streams: see `lz2_backdrop` in
`runtime/decompress.s`.

The sixth, "+above", was asked for by **Sorbe Village**, map 69: 157 tiles
in the layer above, and the other five give it 128. It raises no
background or sprite ceiling: **it moves BG2's base** from $6000 to $5000,
and with that the layer above has 256 tiles and the window starts at index
256 of BG2 instead of 128. Since the window's cells carry that index baked
in, the cartridge carries two planes of the window —640 bytes each— and
`stamp_window` chooses its own by the distance between the window and
BG2's base. `vram_layout` has since also looked at the layer above; the
maps that already converted all fit in 128, so none changed layout.

## A ground that does not fit at 8 bits goes at 4

Since 2026-12-21. A map with no panorama, veil nor shades that fits none of
the six, or fits only with its ground's tiles fused, can go in **mode 1
with its ground at 4 bits**: half the bytes a tile, in **the same six
layouts**, whose background is counted in 64-byte units —an 8-bit tile or
two 4-bit ones—. So the 384 of "+sprite" and "+above" are 768 tiles, and the
480 of "+both", 960; past 512 units they would pass the 1,024 a tilemap
entry names. And past the six it has **one of its own**, with both the most
sprites the OAM names and 256 tiles for the layer above, which leaves a
ground of 704 4-bit tiles —at 8 bits, 352, too few for the maps that ask for
the other two—:

```text
ground4        sprites 512 | bg 352  | window_map | above 256 | window 256 | map $7000
```

It is `LAYOUT_GROUND4`, and no ground at 8 bits gets it. The layer above, the window and the tilemaps are where they
were, BG3 is off, and what every map loads is the same: the console only
sets the mode and puts the objects a step of priority up, as on any map in
mode 1 —`ground4_ppu` and `ground4_find` in `runtime/pano.s`, from
`ground4_maps`, the list the converter emits; a cartridge without one
assembles none of it—.

The whole ladder below —the slots taking turns, the cache, the animation's
row— is walked again at 4 bits, where the ground takes less of it. One that
fits so and fitted no layout at 8 goes so; one that fitted by fusing goes so
only if the project lists it, and never because of the numbers its log
gives: see [Which fused maps go at 4 bits is the
project's](../decisions/which-fused-maps-go-at-4-bits-is-the-projects.md).
Not on a map that swaps its ChipSet, whose drawings have to go at one depth
and are converted one by one. How its palettes are split:
[CGRAM](cgram.md#a-ground-at-4-bits-splits-the-seven-palettes-with-the-layer-above).
See `four_bits` in `rm2k-snes/wally/src/map.rs` and `ground` in
`rm2k-snes/wally/src/background/mode1.rs`, in the-advocate.

## When no layout is enough: the still ones take turns

The ceiling above is the hardware's, and **Distant Paradise**, map 108,
goes over it: 462 background tiles —only "+bg", "+both" and "+ceiling"
serve it— and 42 sprite slots, 696 tiles, against the 24 the best one
leaves. Almost all of that is still poses —fifteen neighbors facing three
or four ways—, and on screen there are never more than half.

So in a map that fits in no layout, and **only there**, the still ones that
are never on screen together share a slot even if they show different
poses, and the ROM uploads the pose of the one that comes on screen. Who
takes turns with whom is decided by `wally` —`plan_sharing` in its
`map.rs`, with the coloring of `share` in its `sprites` module—, the table
is emitted by `share_table` in `rm2k-snes-mapdata`, and what the ROM does
is in `runtime/shared_poses.s`. Map 108 ends up with 22 slots, 376
tiles, and fits in "+both". The other maps convert as always: `wally`
first tries without turns and only if that doesn't fit converts again with
them. What it tries after that, in which order, and what each step loses:
[the converter's stages](the-converters-stages.md#5-each-map-wally).

## When not even taking turns is enough: a slot cache

**ParadiseFarmland**, ABL's map 127, doesn't fit even that way: the
celebration puts twenty-nine people on one screen, sixteen of whom the
scene makes jump and spin, and the map asks for 41 slots against the 32
the best layout gives. Taking turns doesn't help, because the still ones
are all together.

So in a map that doesn't fit even with turns, and **only there**, nobody
has a slot: whoever comes on screen asks for one, the ROM uploads their
pose, and a slot that has gone two frames without being drawn can be taken
by someone else. The still ones that show the same pose share theirs, as
always; the one that walks has its own while it is seen, and so does a
still one that animates, which its twins —the same look at the same speed—
ask for too. A still one that routes only turn —no step, no jump, no
graphic— stays still: the cache names all twelve poses of its
character among the still ones, sorted, so a turn only moves the key its
row asks for (`still_turn`), and the cartridge carries only the facings
it can turn to —the rest of the twelve point at one of those: see
[the poses some map can show](../optimizations/lossless/characters-and-sprites.md#the-cartridge-carries-only-the-poses-some-map-can-show)—;
Zounds' map 96 has fifty-six floor switches
that turn when pressed, and until 2026-11-02 each wanted a slot of its
own. **It names at most 128 still poses**, since a byte says what a slot
holds and its other half are the events with a slot of their own
(`STILLS_MAX`), and all twelve of a character a route turns count: a map whose
still events ask for more has no cache at all, however few are seen at once.
`wally` decides it
—`Mode::Cache` in its `map.rs`, with the count in `sprites::cache`—, and
gives the cache all the blocks that fit in the best layout for its
background, after the extras; the table is emitted by `cache_table` in `rm2k-snes-mapdata`,
and what the ROM does is in `runtime/cache_slots.s`. Map 127 ends up
with the hero, the spin slot and 29 in the cache, and the raindrops where
the thirty-second block would go: 512 tiles, in "+sprite".

When more come on screen than the cache has slots, **the furthest from the
hero wait**, whole. Each `build_oam` pass notes the nearest one that
waited and, when the slots are measured, how near each slot's nearest
row is —a slot several rows draw marked as shared—; at the end of the pass
`cache_claim` reserves the furthest slot that is at least `CACHE_MARGIN`
cells further than that one, shared slots last, and in the next pass the
row drawing it waits and the nearer one takes it. One slot a pass, so
`build_oam_settled` runs passes until no claim is left, as it does for the
queue. The slots are measured only after a pass where someone waited, and
of those only after a handover, when the hero changes cell or every eighth
tick: a crowd full on every frame does not pay for it on every frame. The
rule and why: [A full sprite cache makes the furthest wait](../divergences/a-full-sprite-cache-makes-the-furthest-wait.md).

### Still events side by side in one slot

A 24x32 pose goes in the middle of a 32x32 object. A piece of a tree cut for
one cell draws sixteen of those pixels across, so two pieces in neighbouring
cells are exactly one object. In a map with a cache where somebody waits for a
slot, or where more events are drawn than the table has rows, `wally` converts
it once more with the ones side by side joined, and keeps that if fewer wait
or are missing and nothing else is lost (`joining_stills` in its `map.rs`).

`joined.rs` says which go together: neighbours in the order RM2k stacks them,
on the same layer and the same row, with nobody else between, as many as their
drawn columns fit in 32 pixels. An object has one palette, and the split may
have given two pieces of a tree two, since it goes by character and looks at
its twelve poses: they go together in one of theirs if they are drawn in it no
further from the game's colours than each was in its own, and otherwise
apart. Only events with one
look that is always there and that nothing moves, turns, animates, dresses,
flashes nor erases: nothing at run time ever touches such a row, so the row of
the first one carries a pose made for all of them, and an X past its cell, in
the cartridge, and the runtime knows nothing of it. The others have no row,
like an event whose page draws nothing: they run, block and trigger.

The rows it frees go first to the events the table left out (`with_room`):
those as still as the ones that go together and whose character already has a
palette on the map, since the palettes are split as if they were not there and
nobody's colours change for them.

It can also ask for more slots than it saves: pieces that repeat share a slot
already, and joined with different neighbours they no longer do. That is why it
is converted both ways and compared.

## The map comes back whole

A battle, a big picture, a custom menu and the pause menu's screens take the
sprites' VRAM, and the bank that comes back from the cartridge has every
character as its page draws it when the map loads. RM2k draws everyone in
every frame, so everything the characters showed goes up **before the screen
comes back on**: at the end of the tick that brought the map back, with the
forced blank that `load_sprite` and the tiles needed still on, since only
`flush_video` writes the brightness. The main loop's `build_oam_of_tick` sees
it in `rows_owed`, which `npc_poses_forget` marks, and a battle's return goes
through `build_oam_settled` by itself; both end in `poses_back`, in
`runtime/oam.s`, which uploads:

- **what each slot of a cache held**. `cache_load` keeps who has each slot
  when it is the same map that comes back, and `cache_back` uploads their
  poses again. Filled from nothing, a crowd with more rows than slots would be
  settled a slot a pass of `build_oam`, in the dark, and could come back with
  others drawn than before. A row that moved meanwhile gets its slot as on a
  map's first frame: the first pass measures;
- **the pose of each row that walks**, and of who is turned to the hero
  —`row_owed`—, and the column of each still one that steps in place;
- **what was left of a common event's set of small pictures**, which is not
  drawn until it is all up.

It costs the uploads, a pass of `build_oam` in a map with a cache, and no
waiting: the tick is the same one.

## The timer and the raindrops

The timer's glyphs and the raindrops are a strip two tiles tall at the end
of the sprite bank —eleven glyphs and three greys across—, read by tile
number as 8x8 objects. Since 2026-10-17 the strip goes into **the columns
the last row of blocks leaves free**, when it is partly taken and they are
enough, and only otherwise starts a new row (`strip_base` in Wally's
`sprites/extras.rs`). Until then it always started one, and in a map with a
cache —which gets as many slots as fit after the extras— the rain cost up
to four: Vampires Dawn's 51 went from 30 to 26 when its rain came back.
Now it costs a slot only where the slots would fill the last row exactly.

The sandstorm's grains go there too, on the maps it can blow on: four
tiles in a 2x2 square, one per colour, in the two rows of the timer's or
the drops' strip when they leave two columns —after the timer's eleven
glyphs, at column 11— or in a strip of their own (`sand_grains` in Wally's
`sprites/extras.rs`). Their colours go new and in a row in a sprite
palette, because the runtime writes them again after the tint without the
sandstorm's overlay: see [What the sandstorm does not
model](../divergences/what-the-sandstorm-does-not-model.md).

What is seen at once in map 127 can't be counted by the converter: the
celebration and the dance that follows are never together, but by where
the events start they add up to 33 on one screen, and `wally` warns about
it. The console does know, because a row that isn't drawn asks for
nothing: in the celebration they are 26. The measurement of the whole game,
and which aids were tried, in the task [`sprite-slot-cache`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/sprite-slot-cache.md) in
the-advocate-work.

## An event drawn with a tile goes as 8x8 objects

An event whose graphic is one of the ChipSet's tiles is a 16x16 picture on
its cell. Drawn as a character it was a 32x32 object, three quarters of it
transparent: four slivers on each of its lines where two do, a row's pieces
reaching up into the row above, and a slot of the bank —of the cache, in a
crowded map— like a person. The Longing Ribbon's gates, map 7, are
twenty-four of them, twelve tiles twice each: a line of the open gate asked
for 56 slivers of the 34 the PPU draws, and whole pieces waited for a slot.

So **on a map that needs it** such an event is drawn as **up to four 8x8
objects**, one per quarter of its tile that draws something, and **takes no
slot**: each
tile some of them show —a *look*— has its four 8x8 tiles **once** in the
bank, a 2x2 square, shared by every event that shows it. The looks go
**last of the extras**, after the timer, the drops, the pictures and the
battle animation's row: in the columns the last row of blocks leaves free,
both pairs of its rows, if the bank ends with blocks, and otherwise in rows
of blocks of their own (`spare_squares` in Wally's `sprites/extras.rs`).
Where the squares are not enough, a look that draws only its left half goes
in the odd column the drops leave beside them (`spare_columns`). A map
without them keeps its bank as it was. Which events: those whose every page
draws an opaque tile with a palette, that no route gives another graphic,
that do not turn toward the hero nor animate in another one's slot, and that
are not a mask or baked into the map (Wally's `tiled.rs`). They keep their
palette, and their row is a still one's: it walks, jumps, flashes and
changes look with its page. Its tile byte is the look, and bit 7 of its
attributes —the vertical flip, which no character uses— says it is one;
`tiled_rows.s` draws it from the map's `tiled_data` (`tiled.rs` in
rm2k-snes-mapdata). OBSEL is not touched: the small size is already 8x8 for
the timer, the arrow, the bush and the rain.

**Which maps need it** Wally finds by converting the map with them as 32x32
objects first (`convert` in its `map.rs`): if a line with one of them would
take more than the PPU's 34 slivers, the hero's four among them; if events
could wait for a slot of the cache; or if it fits no layout. Then it is
converted again with the small ones. The others keep one object an event,
because four cost the CPU more: ten such events took Zounds' map 96 past a
tick per frame. `converter.log` says which way each map went, and why.

What it costs is **objects**: a tile is up to four of the 128 where it was
one. Map 7's characters ask for 104 at most with both gates in view, at any
camera; `tests/objects_per_line.py`, in the ports, counts it for every map.

## The rain is in front, and gives way

An object's place in the OAM is two things at once: how far in front it is,
and whether it is left out when the 128 fill. RM2k draws the weather over
the events, but a full screen should lose drops and not pieces of somebody.
So `rain_oam` writes the drops **after** every character, in the entries
they left, and tells the PPU that the first drop is the object in front of
all: its priority rotation, OAMADD's bit 15, with `OAM_FIRST`, which
`push_oam` leaves there after the upload. From object 127 the PPU goes on
with 0, the characters. While the timer, the message's arrow, the counter, a
picture or a battle animation is drawn —RM2k has them over the weather, and
they are the first in the table— there is no rotation and the drops go
behind everything. Another screen that uploads its own objects writes a
plain address, and `oam_hide` puts `OAM_FIRST` back to zero.

## The small pictures go at the end of the sprite bank

The `ShowPicture` pictures that go in sprites are part of the map's sprite
bank: Wally puts their tiles after the characters', the timer's and the
raindrops', from a row of blocks on —or first, on a map whose bands of
BG2 would end past its reach; see below—, and they are uploaded with the
map, so showing one uploads only its palette. The converter cuts each picture into
**32x32 objects**, four to a row of blocks of the name grid, and since
2026-10-16 a block with four of its sixteen 8x8 cells drawn or fewer goes as
**8x8 objects** instead, whose tiles fill what the last row of blocks leaves
to its right and then go after it; and **the same pixels take their tiles
once** —the same file under two numbers, a zero that ten digits share—.
Each object of a picture says its tile and its size in the map's
`picture_data`: see `picture_tables` in rm2k-snes-mapdata and `pic_draw` in
`runtime/picture_far.s`, in the-advocate. A map whose pictures do not fit any
layout is converted again without them; since 2026-10-19 the ones it shows
**over a black screen** go to the big pictures' layer instead —see
below—. Since 2026-12-08 a map whose background is fused anyway tries its
pictures beside the same fusion before dropping them, and one with place
titles —pictures that go as a band of BG2, see below— beside other
pictures tries **its titles alone** before none: the title goes last
(taro's, in the task
[`a-title-the-vram-cannot-hold-is-not-drawn`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-title-the-vram-cannot-hold-is-not-drawn.md)). Dropping any picture but titles, round by round, is still
[`a-map-s-small-pictures-go-in-all-or-none`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-map-s-small-pictures-go-in-all-or-none.md). Since 2026-10-20 a thin block —up to eight cells in no more than
two of its rows, not two whole rows side by side— goes as 8x8 objects too:
a 32x32 costs four of the line's 34 slivers on each of its lines, drawn or
not. See `as_cells` in `pictures.rs` of rm2k-snes-convert.

### Pictures that are never up together take turns in the same tiles

Since 2026-12-23, a map whose pictures do not all fit is tried once more with
each one **uploaded when it is shown**, over the tiles of another that is never
on the screen with it: The Longing Ribbon's credits, four cards one after
another over a road that leaves room for one. The bank only reserves the
tiles; each picture has a place of its own there, a row of the name grid or
more, and two that can be up at once never overlap (`in_turns` and `places` in
`pictures.rs` of rm2k-snes-convert). Nor does a 32x32 object of any start where
it would wrap over its name table of 256 tiles; since that depends on where the
bank leaves the pictures, each has a place for each of the four rows of blocks
of a table they can start at, and the bank reserves what the worst takes. Their palettes take turns too, since
showing a picture writes its own, so each keeps its fifteen colours where all
of them at once would share. It is taken only if the map loses nothing for it
(`with_turns` in Wally's `map.rs`), and last: a picture in the bank is there on
the frame it is shown, and one that goes up is there a few vblanks later.

**Which ones are never up together is read from the commands**
(`together.rs` in rm2k-snes-convert), and what is not known counts as
together. Every page is walked with its branches, loops, labels and calls,
starting from what the other pages leave up; a parallel page's pictures are
together with everything; and a page of another map that jumps to this one
is walked from its jump on. A picture is up while the console draws it: at
transparency 76 or more it is not, though the game never erases it, once the
commands have waited for as long as its fade takes. And one that another
replaces on the spot is together with it until a tenth of a second passes, or
a face that changes in the middle of a conversation would blink. A
`CallEvent` by variables, or one that calls itself, leaves the map as it was.

On the console (`runtime/picture_turns.s`, assembled only in a cartridge with
such pictures) a picture shown at a transparency that is drawn, or moved to
one, takes its tiles, and whoever had any of them is **away**: not drawn, and
not writing its palette, until a move brings it back. So if the converter were
ever wrong a picture would be missing, and never drawn with another's tiles.
After what reloads the bank, a battle or the menu, the ones that are up go up
again at once, with the screen off. Pictures that can be up with a big
one do not take turns: nothing is uploaded under its layer. Nor do those of a
map with a band of BG2.

A map still draws all its pictures or none. Its project can name the ones it
goes without, so that the others fit: `[graphics] left_out_pictures`, a list
of names by map.

### After a jump, the pictures are the map's the page is on

A page that jumps goes on there, and what it shows is looked up in **that**
map's table: the scan counts it among that map's pictures and not the page's own
map's —after its own, which go in alone if all of them do not fit—, and the
compiler changes tables at the jump (`Pictures::land` in rm2k-snes-events). A
big picture is the cartridge's, the same on every map, and goes as the map of
the page that shows it judged it, by the page's commands; unless the map it is
shown on has it in its sprite bank, as its veil or drawn into it. Until 2026-12-23 the table was the one of the map the page left, and a
small picture shown after a jump was whichever the new map had under that
index, or none. Not followed: a jump to a place kept in variables, and a map
that carries a copy of a common event with pictures.

## The common events' small pictures go up when shown

A common event compiled without a map —an automatic one with the bodies it
calls, a parallel one— has no sprite bank of its own, so its small pictures
are **the cartridge's, in sets**: what one common event shows with every
body it calls, cut once as a map's pictures are, from tile 0 and palette 0.
The cartridge carries each set's tiles once; its pictures have entries in a
table every map shares, after the maps' own in `picture_data`, which the
bytecode names with bit 7 of the image set. When one of them is shown, the
console **uploads its set past the loaded map's bank** —after its message
arrow's and its gold window's tiles, at the next row of blocks if the set has
a 32x32 object and right there if it is of 8x8 ones alone—, a few blocks per vblank out of the poses' budget, and draws its pictures once it
is all there; their palettes go under the map's pictures' and the arrow's,
from the top. One set at a time: showing another's takes down the pictures
of the one that was. The pause menu's full screens, a battle and a big
picture reload the map's bank, and the set goes up again after them.

A set's slots are counted from the top for that set alone, so one RM2k
number may be a different slot in each set that shows it. **An
`ErasePicture` in a common event reaches the number in every set**: its
own set's with `OP_PICTURE_ERASE`, and each other's with
`OP_PICTURE_ERASE_SET`, slot and set. That opcode takes the slot down only
if what is up in it is that set's. A body that shows nothing is in no set,
and that is what lets it erase what the others showed: Zounds' common
event 39 closes the notebook this way. A `MovePicture` still moves only
its own set's pictures.

**A set is only for a common event that can run.** One that nothing that
runs calls, and whose switch nothing turns on —no command, no route, no item
something gives, no switch skill, no enemy's action, and not another common
event that cannot run either— has none, and the converter's log names it: A
Blurred Line's common event 11, a menu whose switch only an item nobody
gives turns on, carried 192 tiles until 2026-12-18. `rm2k_rules::switches`
answers it, and errs toward turning on: every branch is taken, every troop
is met, and a switch or an item a variable picks is any. The debug screen,
which writes any switch, does not count. And **two sets with the same
pictures are one**: an automatic common event and a parallel one that pastes
what it calls.

**Whether a set fits is each map's**, judged for the set alone —the
emission measures its tiles against what the map's layout leaves past all
that, and its palettes against what the characters and the pictures
leave— and kept as a bit per set in `picture_common_maps`: a picture whose
set does not fit the loaded map is not shown, as a map's own that does not
fit its bank. The converter's log says on how many maps each set fits, and
a set that fits on none carries no tiles. The cartridge carries a set once,
so it goes in one number of palettes for every map: the one that fits on the
most of them (`common_ways` in rm2k-snes-mapdata). And a map's own pictures
leave it the palettes it needs, if they can be drawn in fewer.

**The ones a game's project names go first**: `[graphics] hud` in its
`advocate.toml` lists the common events whose pictures the player has to read
all the time, a health in a corner. No rule tells one from any other picture a
parallel common event keeps up, and it costs characters colours, so it is the
project's word (taro's, 2026-12-23: Ib's rose). For those:

* **Every map keeps their palette**, two of its characters' becoming one if it
  has none left: see [The characters make room for a health in a
  corner](../optimizations/lossy/colours.md#the-characters-make-room-for-a-health-in-a-corner).
  They go before the message's arrow, and before what the map did not draw for
  want of a palette, which the freed one does not let in. They go before
  the pictures of the common events the map runs a copy of, too, where both do
  not fit: a map has a copy of each that can run there, and most never do.
* **One picture at a time**, when a single number shows them all, since a
  number holds one: the set reserves the tiles of the largest, each picture's
  own go up when it is shown, and its colours are its own. It is off the
  screen for the frame its tiles take to go up.
* **In 8x8 objects**, if they are no more than 32: Ib's rose reserves the
  tiles it draws and not a row of 64.
* **Not where they cannot be up**: on the maps no page takes their common
  event's switch to —`switch_reach` in `scan.rs`, which errs by too many—, nor
  on the ones `[graphics] hud_never_in` lists, nobody pays.

See `common_pictures` in
rm2k-snes-convert, `picture_common_section` in rm2k-snes-mapdata and
`runtime/picture_common.s`, in the-advocate.

## The message arrow goes past the sprite bank

A window without its background draws the arrow of a message waiting for a
key as two 8x8 objects —see [The window without a background does not
cover the characters](../divergences/the-window-without-a-background-does-not-cover-the-characters.md#the-arrow-as-objects)—,
and their two tiles are **the first two past the sprite bank**, when the
layout's sprite tiles still reach them. Everything the console writes into
the bank —the slots, the cache's, the battle animation's row, a picture's
8x8 objects— is inside its length, so nobody else touches them; they take
nothing from the bank either, and a map whose bank fills its layout keeps
the arrow in the window's cells. The console copies the window's own arrow
tiles there after the window appears, in the first vblank with room for
them: `arrow_obj` in rm2k-snes-mapdata and `arrow_obj_load` in
`runtime/message_arrow.s`, in the-advocate.

**An inn's gold window goes right after them**, since 2026-10-19: its 44
8x8 tiles —88x32—, when the layout's sprite tiles reach them too, which
bit 14 of the map's `arrow_objs` word says. The console uploads them a row
per line the message composer uploads, the two middle rows with the
party's gold composed into them; a map without the room opens its inn
without the window, and the build says so. See [What the inn's gold window
does not model](../divergences/what-the-inn-s-gold-window-does-not-model.md)
and `runtime/gold_window.s`, in the-advocate.

**A battle animation's other rows are the last past the bank**, since
2026-12-23: besides the row of blocks in the bank, a map that shows
animations has for them every whole row of blocks from the top of its
layout's sprite tiles down to what the arrow, the gold window and the
largest set of a common event's pictures that fits the map take past the
bank —those keep what they had—. How many, and from which row of blocks,
is `anim_battle_room`, four bytes a map —how many rows, a bit for each row
of blocks that is one, and which of the cartridge's rooms it is—;
`animation_rooms` in rm2k-snes-mapdata counts it, and the converter carries
each animation for the rooms of the maps that show it.

**And, in a layout of 256 sprite tiles, the sprites' second name table**,
since 2026-12-23: there the bank is the whole first table, so past it
there is nothing. An object's tile has nine bits, and `OBSEL` says where
the second 256 are: at 4, 8, 12 or 16 KB from the first, which in those
layouts is inside the ground's piece. Nothing of the map is numbered past
tile 255 there, so what the ground does not fill of its piece —after its
own tiles and those of its largest variant— is free, and the rows of
blocks of the second table that fall whole inside it are the animation's:
block rows 4 to 7, which the console finds through the name select in
`M_OBSEL_VALUE`. `second_table` in rm2k-snes-mapdata picks the select that
leaves the most rows, and none on a map with a veil, a painted panorama or
no animation. A big picture puts its tiles in the same stretch: while one
is on the screen an animation on such a map is not drawn.

The console uploads a drawing a row a vblank, first into the rows the
drawing on the screen does not use, and shows it with the last one: while
no more than one row goes over the drawing shown, that one goes last and
the two change in one frame —`runtime/battle_animation.s`, in
the-advocate—. For two drawings of two rows that takes three, so **a map
whose layout leaves fewer gets another that has them**, since 2026-12-24,
if its ground and its upper layer fit there: the first layout it fits in
is chosen before anyone counts these rows, and may keep for the ground
tiles the map does not use. `roomier_layout` in rm2k-snes-mapdata; only a
layout with no fewer sprite tiles, and not for a map with a panorama,
shades or a picture shown as a band of BG2. The converter's log says which
maps moved. See
[The shrunk battle animation](../divergences/the-shrunk-battle-animation.md).

## A big picture doesn't use the layout

A `ShowPicture` picture that covers the screen goes in BG1, in mode 1, with
the map hidden —[big pictures in mode
1](../decisions/large-pictures-in-mode-1.md)—, and **takes the same
place in every layout**: its 4bpp tiles from word 0 up to $3FFF —the
1024 a tilemap entry can name—, over the sprites and the map tiles, and its
tilemap at $4000: two screens, one under the other for a picture taller
than the screen, or side by side, the second empty but for the edges a
wave brings in —which is what lets the layer scroll sideways a whole
screen, for a picture that slides—. The window tilemap falls in that range in "window"
($1C00) and in three of the panorama ones ($1800), so while the picture
lasts it moves to $4800, which in none of them belongs to anything used
meanwhile —in some they are map or panorama tiles, which are reloaded—;
the window's tiles are from $5000 upwards in all of them, and so are
BG2's but in "panorama" and the veil's, whose base is the panorama's
first tile, at $4000. BG2 stays on for the window, and the layer above it
is emptied: every entry names BG2's tile 0, blank in every layout but
those two, where it is the first sixteen entries of the picture's
tilemap. There the entries name a tile at $4C00 instead —past the
window's moved tilemap, in the panorama's first stretch—, which the load
empties; until 2026-12-04 a picture that reached the screen's top left
and did not cover it drew a field of short dashes around it, Vampires
Dawn's Alaine on map 17. What it overwrites is restored, when it is
erased, by the same load as returning from a battle: see
`runtime/big_picture.s`.

**Showing one is one black frame**, since 2026-12-22, if its DMAs fit in a
vblank and the frame after it, which those of the usual size do. What only
needs the CPU goes before, with the screen on: its tilemap decompressed, its
palette built. The screen goes off at the first line of a vblank. And one that
takes the place of another does not put the window's tilemap, its HDMA's
table nor the empty layer above in place again: `BIG_SET` says they are
there, and whatever loads the map's VRAM under a picture —a battle, the slot
screen, another ChipSet— clears it, through `anim_buf_clear`. One that needs
the sprites moved or uploaded again takes a frame or more besides.

Since it is the same on every map, **nothing of it is a map's**, and two
things follow from that, both since 2026-10-19:

* **A common event without a map shows it.** An automatic or parallel
  common event is compiled once, without a map, and runs on whatever map
  its switch is turned on in; without a map it has no sprite bank, so its
  small pictures go up when shown —see [The common events' small pictures
  go up when shown](#the-common-events-small-pictures-go-up-when-shown)—,
  and its big ones are here: the converter
  makes their layers after every map's and the event compiler compiles
  those bodies with them —`common_pictures` in rm2k-snes-events—. The Book
  of Three's map item is one. **Only a common event whose big pictures
  are all under one number**: the layer holds one, and each it shows
  takes the screen off to load, so a body that stacks several —Desert
  Nightmare's picture menus, redrawn at every key— stays without them, as
  the converter's log says; but one whose backdrop stays still under the
  rest is drawn as [one picture with pieces over
  it](#one-with-pieces-over-it). **And only one that can run**, as with the
  small ones' sets: A Blurred Line carried six big pictures, a whole data
  bank, until 2026-12-18, for a menu only common events nobody calls open.
  One the debug screen starts all the same runs and shows nothing. And they
  take what the maps leave of the
  table, which a byte names: 255, `$FF` being none.
* **A small picture can go here when it is shown over black.** A map
  whose pictures do not fit any layout loses them; but if its page tints
  the screen black —red, green and blue at 0— before showing one, placed
  by a constant and with the screen, the converter carries it as a big
  picture: the layer hides the map and its characters, which over black
  are not seen, and its transparency darkens, which over black is exact.
  The rule only looks at the tint in the picture's own page. See
  `over_black` in `pictures.rs` of rm2k-snes-convert. The Book of Three's
  ending is one: its credits and quotes on maps 69 and 72.

### One over a map's panorama keeps the small pictures

Since 2026-10-20, a big picture with holes —a quarter of it transparent or
more— shown still —by a constant, with the screen, at its size, opaque,
untoned, never moved— on a map of one RM2k screen whose panorama does not
scroll is drawn **over that panorama** when the cartridge is built: the
layer is what RM2k shows there, its holes filled. Such a layer does not
slide —the panorama is part of it— and lets the small pictures under its
number be seen over it, which RM2k shows through its holes: bit 5 of its
`BG1SC` byte, `BIG_LOWER_SEEN`. See `still_over` in `pictures.rs` of
rm2k-snes-convert. Zounds' skill screen, map 190, is one: a frame that
clips the skill list, cut out of the panorama, and the list, the selector
and the face over it.

### One that leaves the sprite bank alone keeps the small pictures

A big picture of **768 tiles or fewer** without a zoom texture **keeps the
small pictures over it** —since 2026-10-20 one over a panorama of 512 or
fewer did; since 2026-12-14, any—: the sprites stay on the main screen and
the OAM carries only the pictures —`pic_oam` leaves `build_oam` with
nothing of the map's to walk—, since the characters are the map's and stay
hidden like it; and of the pictures, only those of a higher number than
the layer's, which RM2k draws over it —`pic_covered`, from the number each
small picture's entry carries—. The entry says it with bit 7 of its
`BG1SC` byte, `BIG_KEEPS`, and where its tiles go:

* **Up to 512 tiles**, from word `$2000` to its tilemap at `$4000`, past
  the 512 object tiles OAM names. The map's sprite bank is whole, and its
  pictures were uploaded with it.
* **From 513 to 768**, with bit 6, `BIG_LOW`, from word `$1000`, past the
  first 256 object tiles. Before its tiles go up, with the screen off, the
  map's pictures are **moved down** to object tile 0, over the
  characters' —which are not drawn while it is up—: the 256 tiles from the
  map's first picture's, rounded down to a row of sixteen so a 32x32
  object stays whole, go from VRAM to the load buffer and back, and the
  pictures are drawn from there, `BIG_SHIFT` tiles lower. An object past
  those 256 is not drawn. On a map with none of its own, it is the common
  events' sets' that are moved. Desert Nightmare's town maps, some 700
  tiles each, draw their cursor this way.

What the layer leaves of the sprite bank is `big_keep`'s, when it loads:
the map's as it was, if no layer was up; the pictures moved, after one of
513 to 768 tiles, which any layer that keeps them draws from there until
the map comes back; nothing, after one that took it —one that does not keep them, or one
with a texture—, and then the one that keeps them **uploads the map's
sprite bank again** from the cartridge, as `load_sprite` does: Desert
Nightmare's menu puts its town maps up over its burning face, a layer that
takes them. The common events' set goes up again only out of the layer
—`vram_drain` does not run under it—, and its pictures are not drawn until
then. See `keep_objects` in `pictures.rs` of rm2k-snes-convert, and
`big_load`, `big_keep`, `big_reload_sprites` and `big_move_pictures` in
`runtime/big_picture.s`. A full-screen photo, of 769 tiles or more, still
takes them all: Vampires Dawn's level-up screen, The Way's menus, Desert
Nightmare's burning face.

### One with pieces over it

A menu drawn with pictures is a backdrop and, over it, a picture for each
thing it lists: several big and small ones up together, where the layer
holds one. Since 2026-12-18 **they go up in the backdrop's own layer**, if
they stay still: the converter takes the common event's pictures apart when
the cartridge is built.

* **What is always over the backdrop is drawn into it**: the ones shown
  right after it, with nothing in between, and alone under their numbers.
* **The rest are pieces**, by number. A piece is the cells its number
  covers, whole, with what the backdrop has there under it, so every piece
  of a number takes the place of the one before and leaves nothing of it.
* **A number has a palette and a run of tiles**, as many as its largest
  piece, past the backdrop's; and the backdrop is converted in the
  palettes left of the layer's seven. With so few, what does not fit is
  lost by Lab's distance and not by luma's, as in the other big pictures:
  Ib's leave two, and by luma a portrait's skin came out light blue.
* **Two numbers cannot share a cell**, and scaled to the console's screen
  two that RM2k has side by side can come to: those are moved to the
  8-pixel grid, along the side it takes and no more, less than a cell.

The console puts the backdrop up as any big picture and then each piece,
with `OP_BIG_PIECE`: its tiles past the backdrop's, its colours into the
layer's palettes, which the vblank uploads whole, and its cells into the
tilemap. It goes in the same black, since a page shows them all in one
tick. Nothing is kept of them: the backdrop erased takes the layer down, and
the map comes back as after any big picture.

**Which common events**: an automatic or a parallel one whose big pictures
would not be shown otherwise —not one copied into the maps, whose copies
show them—, with one backdrop, opaque over the whole
screen and under the lowest number, and the others at a constant place of
the screen each, at their size, opaque, untoned and never moved; and only if
nothing in the game erases one of them while the backdrop stays, since the
cells under a piece are not put back. They have to fit too: at most six
numbers, the backdrop's tiles and the largest piece of each within the
layer's 1,024. The converter's log says, of each one it does not take, which
of these it was. Ib's menus are the ones that asked for it: see [what it
took to fit them](../research/2026-12-18-ib-s-menu-of-pictures.md). The
rule is `pieces.rs` in rm2k-snes-convert, how they share the layer out
`pieces.rs` in rm2k-snes-images, and the console's part `big_piece` in
`runtime/big_picture.s`.

### Past the ends of the layer there is nothing

The layer's tilemap goes round: 32 rows of cells, 256 lines, or 64 for a
picture taller than the screen. A `MovePicture` scrolls it any distance, and
until 2026-12-26 what left at one end came in at the other: a picture as
tall as the screen that slid down out of it showed again at the top past 32
lines. Now **the rows in VRAM follow the scroll**: they are the canvas's
—the screen and the picture, as the converter drew them— from `BIG_TOP` on,
canvas row `r` in tilemap row `r` modulo 32, or 64. When the scroll nears an
end of them, the next row goes up in the vblank over the one that left at
the other: the canvas's own, or a blank one past its ends.

A row is 64 bytes of tilemap, 128 with what a wave brings in past the sides,
and its tiles are in VRAM already, so nothing else of the layer changes: the
small pictures stay over it, and it slides and waves. The rows come from the
tilemap itself, which stays decompressed in WRAM while the picture is up
—`BIG_MAP`, where the ChipSet animation's drawings are on the map—. At most
four go up in a vblank, 32 lines of scroll a frame; **a move that outruns
that**, a jump mostly, takes the screen off for a frame and brings them all.
See `runtime/big_picture_rows.s`.

### One taller than the layer is fed row by row

The layer holds 64 rows of cells and 1024 tiles, and a picture is drawn
whole into it wherever that is enough. One a `MovePicture` takes up or down
whose canvas —the screen where it is shown, and all of it above or below—
fits neither, credits that go by for a minute, is kept whole all the same,
since 2026-12-23, and **the console uploads it as it scrolls**.

The layer is then one screen of tilemap, 32 rows, which wraps: canvas row
`r` lives in tilemap row `r` modulo 32, and **owns the 32 tiles of that
number** —tiles `32 * (r % 32)` to `32 * (r % 32) + 31`—, which are all the
tiles a row of 32 cells can need. So where a row goes depends only on its
number: nothing is allocated, no tile is shared between two rows, and the
row that leaves the screen is overwritten by the one 32 further on. What it
costs is that a tile repeated down the picture is in the cartridge once per
row that uses it.

The cartridge carries a table with a far pointer per row —null for one that
draws nothing— and, for each that draws, a record: how many tiles, its 32
tilemap entries, already naming the row's own tiles, and the tiles. The
converter cuts them in `fed_rows`, in `background.rs` of rm2k-snes-images,
and `big_fed_section` in rm2k-snes-mapdata writes them. They are never in
the `.msu`: a row goes up inside a vblank.

The console follows the scroll as with any other —[past the ends of the
layer there is nothing](#past-the-ends-of-the-layer-there-is-nothing)—, but
a row brings its tiles too, so it uploads two a vblank at most
—`big_fed_row` in `runtime/big_picture_rows.s`—; a
row outside the canvas, or one that draws nothing, is blanked. The screen
shows 29 of the 32, so the scroll can go two rows ahead of the upload, 16
lines a frame. **A move that outruns that, or one that jumps**, takes the
screen off and loads the 32 rows around where it lands, as showing the
picture does.

Such a layer has every tile taken by some row, so the small pictures do not
stay over it, it has no second screen to slide sideways into, and no
texture to zoom with. All of that is assembled only into a cartridge that
has one.

## A big picture with zoom uses the other half

Mode 7 owns words `$0000` to `$3FFF` —its 128x128 map in the low bytes and
its 256 tiles in the high ones— and can't be moved. So a big picture that a
`MovePicture` of its map enlarges or shrinks, and which therefore carries a
mode 7 texture there —on the maps that show it still it goes without one,
as any other—, is shown still **in the upper half**: its tiles from `$4000` —up
to 960— and its tilemap, one 32x32 screen, at `$7C00`. While it is still,
the texture is uploaded to the lower half one piece per vblank, over the
sprites and the map tiles, which aren't visible. That overwrites the window
and BG2's tiles, which were up there in every layout: with mode 7 on
screen the upper half is left free and the window goes back there, also in
pieces. Erasing it restores everything with the same load as returning
from a battle, which overwrites the same words. See
`runtime/big_picture_zoom.s`.

## A map that shows its panorama uses one of its own

Since 2026-10-05, the maps whose panorama Wally gives a layer of its own
—see `Way` in `background/panorama.rs`—. There are eight, and a map takes
the first one of its mode where its background, its sprites and its
panorama fit: Wally converts the panorama with the tiles left by the first
one that is enough for the background and for what goes above the hero. Where
events wait for a slot of the [cache](#when-not-even-taking-turns-is-enough-a-slot-cache)
it tries the layouts with the most sprite tiles first, and keeps that if the
map shows more of its events than the panorama loses: map 37 of Unterwegs in
Düsterburg goes in `panorama_m1_above`, with sixteen slots where it had eight.

```text
panorama                 sprites 384 | map $1800 | bg 256 | panorama 256 | window 256 | window_map | panorama 320 | its tilemap $7800
panorama_m1              sprites 256 | map $1000 | window_map | bg 512 at 4 bits | panorama 768 at 2 bits | its tilemap $5800 | above 128 | window 256
panorama_bg              sprites 384 | map $1800 | bg 384 | panorama 256 | window 256 | window_map | panorama 64 | its tilemap $7800
panorama_bg_sprite       sprites 256 | map $1000 | window_map | bg 384 | panorama 256 | window 256 | panorama 128 | its tilemap $7800
panorama_bg_ceiling      sprites 256 | map $1000 | window_map | bg 448 | window 256 | panorama 256 | its tilemap $7800
panorama_veil            sprites 256 | map $1000 | veil map $1800 | bg at 4 bits + veil at 2 bits, 16 KB | panorama 256 | window 256 | panorama 320 | window_map | its tilemap $7800
panorama_m1_veil         sprites 256 | map $1000 | veil map $1800 | bg 128 at 4 bits | veil 1024 at 2 bits | above 256 | window 256 | window_map | its tilemap $7800
panorama_m1_above        sprites 384 | its tilemap $1800 | bg 384 at 4 bits | panorama 640 at 2 bits | window_map | above 256 | window 256 | map $7000
```

In the code they are `LAYOUT_PANORAMA_MODE3`, `LAYOUT_PANORAMA_MODE1`,
`LAYOUT_PANORAMA_MODE3_BG`, `LAYOUT_PANORAMA_MODE3_BG_SPRITE`,
`LAYOUT_PANORAMA_MODE3_BG_CEILING`, `LAYOUT_PANORAMA_VEIL`,
`LAYOUT_PANORAMA_MODE1_VEIL` and `LAYOUT_PANORAMA_MODE1_ABOVE`.

**Which way a map's panorama goes** is chosen before its sprites are weighed:
the first way that converts, in the order `convert_ways` in Wally's
`layers.rs` gives. A map left out for its sprites may have had more room
another way, and a project can ask for one:

```toml
[maps.panorama_ways]
205 = "black"
```

`baked` draws the panorama into the ground, for one that does not move
against the map; `mode3` gives it the layer above the hero, for a map that
draws nothing there; `flattened` gives it that layer and draws what goes above
the hero into the ground; `mode1` is the ground at 4 bits and the panorama at
2, in a layer of its own; `painted` is for a map that is its panorama, and
`black` does not draw it, and leaves the map the layouts of one without a
panorama. A way that cannot go stops the build, and says why.

**The fifth moves BG2's base**, which is at `$5000`, inside the
background tiles: BG2's first 128 belong to the background, and nobody in
BG2 names them —the window is at 128, as in "window", and the panorama
after it—. That is why `load_above` uploads nothing to BG2's base in a map
with the panorama in mode 3.

**A veil is a panorama here**, since 2026-11-28: a translucent picture
over the whole screen, which a map with no panorama of its own shows in
BG2, flattened, in these same layouts and with the same record —bit 3 of
its flags—; only its scroll is not the camera's but the picture's. See
[What a veil does not model](../divergences/what-a-veil-does-not-model.md)
and `runtime/veil.s` in the-advocate.

**A veil over a panorama of the map's own has the sixth**, since
2026-12-01, which is mode 1 and the only one of its mode, 5 in the code:
the panorama in BG2 at 4 bits as in mode 3, around the window at 256; the
map flattened at 4 bits in BG1; and the veil at 2 bits in BG3, with a
tilemap of its own that holds it whole —a veil is 512 wide at most, and is
not a ring—, or, of one bigger, the part the screen ever shows, since
2026-12-11: see [Enlarged past BG3's
tilemap](../divergences/what-a-veil-does-not-model.md#enlarged-past-bg3s-tilemap).

**The map's tiles and the veil's share 16 KB with no fixed boundary**,
since 2026-12-02: `$2000` to `$3FFF` in words, where BG1 and BG3 both
have their base. The map's 4-bit tiles go first, and the veil's 2-bit ones
right after them, numbered from there up to 1023, the last BG3's ten bits
reach: a map of *n* 64-byte units leaves the veil 1024 − 4*n* tiles. Wally
converts the map first and the veil in what it leaves; the veil's record
in `veil3_table` carries the VRAM word its tiles go to, which `veil3_load`
uploads them at. `VeilPieces` in `vram.rs` is the split, and
`check_splits` asks what the hardware does: the region is BG1's tiles
piece, BG3's base in a step of `$1000` words and not past the region's
start, its last tile 1023 at most, and its tilemap in a step of `$400`;
the map's tiles go in units of 32 words, so the veil always starts on a
2-bit tile. Until that day the boundary was fixed at 96 map tiles and 832
of the veil's, numbered 192 to 1023, and Vampires Dawn's peak (136) missed
it by two tiles —the task
[`vampires-dawn-map-136-misses-the-veil-layout-by-two-tiles`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-map-136-misses-the-veil-layout-by-two-tiles.md)—.

Not a word of VRAM is left: the bank the screens over the map overwrite,
`$2000` to `$4FFF`, is BG1's tiles, the veil's and the panorama's first
stretch, all of which come back with `load_map` and `load_above`
—`pano_load` and `veil3_load`—; the window and the four tilemaps are
outside it. The map's record is a mode-3 panorama's with bit 5 of its
flags, and BG3SC and BG34NBA its veil's; the veil's tiles and tilemap are
`veil3_table`'s. Which maps get it, and what they lose, in [What a veil
does not model](../divergences/what-a-veil-does-not-model.md); the layout
byte by byte, measured against Vampires Dawn's five mountains, in the task
[`a-veil-over-a-scrolling-panorama-in-mode-1`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-veil-over-a-scrolling-panorama-in-mode-1.md).

**A veil over mode 1 has the seventh, and only it**, since 2026-12-05:
a veil's map with no panorama of its own that its project lists in
`[graphics] veil_over_mode1`, which goes in mode 1 instead of flattened
—`UnderTheVeil::Mode1` in Wally's `request.rs`—. The veil is the map's
mode-1 panorama: BG3 at 2 bits, 1024 tiles from `$3000`, the colour it
draws most on the backdrop as any mode-1 panorama's. The layer above goes
in BG2 at 4 bits, 256 tiles from `$5000`, BG2's base moved as in
`window_above`, with the window at 256 as everywhere; and the ground in
BG1 at 4 bits, in the 128 units that leaves. Only such a map is given
it, and such a map no other of mode 1: a map that today goes another way
would fit in it and change. The record is mode 1's with the veil's bit
and bit 6. Which maps, and what they lose, in [What a veil does not
model](../divergences/what-a-veil-does-not-model.md#over-mode-1-by-the-projects-choice).

**A crowded map in mode 1 has the eighth**, since 2026-12-24: 384 sprite
tiles and 256 in the layer above, where the second gives 256 and 128, for a
quarter less of ground and a sixth less of panorama. Unterwegs in Düsterburg's
Wolfswald asked for it, the forest its intro ends in: 170 units of ground, 166
upper tiles, 566 of panorama and more events in view than slots. It is tried
after the second, so a map that fits there stays. Its panorama's tiles start
at `$3800`, halfway through one of BG3's steps, so they are numbered from 256
of the base at `$3000`: `bg3_base` in `vram.rs`.

**In mode 3 the panorama is BG2**, so it has to fit, together with the
window, in what BG2's ten bits reach from its base: it goes before and
after the window, and the window stays at index 256 —128 in the last
one—, from `$5000` upwards,
where a big picture doesn't overwrite it. Its tilemap is that of the layer
above, which the map doesn't use. **In mode 1 it is BG3**, with its own
base and tilemap, and the background goes at 4 bits: its `tiles` is
counted in 64-byte units, like the 8-bit one, so its 256 are 512 tiles.

In both, the panorama tiles that fall after BG1's come back with
`load_above` —`pano_load`— just as BG1 does with `load_map`, so the screens
can overwrite them. The details, in `LAYOUT_PANORAMA_MODE*` in `vram.rs`.

## A map with shades has two of its own

Since 2026-12-07, a map whose translucent decorations above the hero go
in BG3 —its **shades**, `Decoration::shade` in Wally, blended over the
map by the colour math: see `runtime/shade.s` in the-advocate and [Baked
decorative events](../divergences/baked-decorative-events.md)—. It goes
in mode 1: the ground at 4 bits in BG1, the layer above at 4 bits in BG2
from `$5000` as in `panorama_m1_veil`, the window at 256 as everywhere,
and the shades at 2 bits in BG3, right after the ground's tiles.

```text
shade                    sprites 256 | map $1000 | shade map $1800 | bg 352 at 4 bits | shade 128 at 2 bits | above 256 | window 256 | window_map | its tilemap $7800
shade_sprite             sprites 384 | map $1800 | bg 352 at 4 bits | above 128 | shade map $5800 | window 256 | window_map | shade 128 at 2 bits | its tilemap $7800
```

`LAYOUT_SHADE` and `LAYOUT_SHADE_SPRITE` in `vram.rs`, with their
`ShadePieces`; a map with shades gets the first of the two it fits
—`shade_layout`—, and no other map gets either. BG3's base is `$4000`
in the first, the shades tiles 384 to 511 right after the ground's, and
`$6000` in the second, the shades tiles 640 to 767 between the window's
tilemap and the layer above's: there the ground keeps its 352 units,
since the screens over the map write BG1's bank up to `$4C00` in every
layout, and the sprites' third 128 come out of the layer above. **BG3's tilemap is the window's**, 64x32 and at a multiple of
2048 words as the ground's, since `build_column` and `build_row` build
its strips with the ground's and `shade_push` finds a strip's slot in it
by a mask; the cells come from each block, eight bytes more per block in
WRAM behind its passability. The shades' tiles and BG3's tilemap fall
outside BG1's bank, which the screens over the map overwrite; a battle,
which overwrites `$4000` upwards, takes them, and `load_above` and
`fill_window` put them back —`shade_load`, `shade_clear`—.

### A `ChangePBG` to another picture swaps it in the same tiles

Since 2026-10-19, the pictures a map's own pages name with `ChangePBG`
—and, since 2026-12-18, the ones the pages that jump to it name there, see
below— travel with it, if its panorama goes on a layer of its own —mode 3,
flattened or mode 1—: each one converted for the same layout and **in the
same VRAM tiles**, so the layout is the first that holds the biggest of
them. In mode 3 they also share **the same colour-memory entries**: each
goes in as many palettes as it needs, all of them from the first of the
most any takes, and the background stops before that. A map that has no
panorama of its own and names some —Zounds' `DownLoad Room`— gets the layer
too, and starts with none, as RM2k shows it.

The cartridge carries one `pano_table` record per picture, one after the
other, each with its tiles, its tilemap and its colours —see `panorama.rs`
in rm2k-snes-mapdata—, and `OP_PANORAMA` carries which one. `pano_image`
uploads it —its tiles, its colours, the backdrop in mode 1 and the whole
ring of its tilemap— and the tint goes over its colours with the map's.
Since 2026-11-16 the tiles are an LZ2 stream decompressed into
`LZ2_BUFFER`, which with the map up holds the bytecode of a page carried
from another map and the battle animation's frames: `pano_image` rebuilds
both afterwards, as coming back from a screen does.

**With the screen black** —the fade's black ticks— it all goes up at once
in forced blank. **With the screen on** —an autostart's swap, which RM2k
runs only once the fade-in is over— the screen stays on: `pano_live` does
the work that is RAM only first —the ring's 32 rows into `LZ2_BUFFER`, its
tiles decompressed after them— while the screen keeps showing the frame
before, and then takes the panorama's layer off the main screen and
uploads it a piece at a time in the vblanks, since a picture's tiles and
ring are up to 28 KB and a vblank takes about 6. The new tiles go over
the old ones, so the layer is off while they change: the backdrop shows
through for those frames. Measured on Zounds' map 31 on 2026-11-17: four
vblanks with the layer off, the main loop held about thirteen frames,
where until then the screen went black for ten.

What does not fit leaves the map as before: if with all its pictures the
background does not fit the layout, the map goes with its own alone, and a
picture that does not convert is left out. The `ChangePBG`s to those keep
the picture there is, as `panorama-not-changed` in the degradations, and
the converter log says why, map by map. A map whose panorama is never seen
—the layer behind the hero covers it everywhere— loses nothing by that, and
its `ChangePBG`s are not listed. A painted map swaps its
painting in another way, see [below](#a-changepbg-on-a-painted-map-sends-the-cells-that-change).

**A `ChangePBG` after a `Teleport` to another map is that map's**, where
the page goes on: Ib's doors jump and then say which of its pictures the
room has by now, and The Frozen World's encounters name the fight's
backdrop. Wally reads one map, so the converter gathers over the
cartridge's maps what each is asked for by the pages that jump to it
—`landed.rs` in rm2k-snes-convert— and hands it over with the map's
request; those pictures go after the ones its own pages name, and the
compiler numbers them in the destination's list, which its atlas of maps
has. Only where every way to the command went through the jump —`Landed` in
rm2k-snes-events—: past the end of a branch that jumped, or past a label,
the page may be on its own map, where the same number is another picture.
Nor in a parallel page, which does not go on on the other side, nor in a
common event's shared body. Those keep the picture there is; until
2026-12-18 all of them did. **With the screen on**, such a picture waits for
the next tick's pages, and one they ask for goes in its place —`pano_ask`,
only in a cartridge with one—: the destination's own parallel page may ask
for another every frame, as The Frozen World's battle does a tick after the
encounter names its own, and each one going up holds the game.

**A map whose pictures are drawn into its panorama** —see [Pictures drawn
into the map](../divergences/pictures-drawn-into-the-map.md)— has them drawn
into each of the others too since 2026-12-17, with the same cells in front
of the hero: until then it kept its own. Less the ones the page took down on
its way to the `ChangePBG`, erased and not shown again: Sunset Over
Imdahl's tutorial, map 60, takes the roofs, the lights and the shadows off
before it shows the sketch the map was drawn from, and puts the roofs back
over the flat green. And with the ones the page put up under the number of
another, since 2026-12-18, instead of that one: Desert Nightmare's dream,
map 34, opens under a dark mask, and asks twice for one same room, with a
light under its door and with the door open. So a picture goes once for each
set of them it is asked for with —`Extra::without` and `Extra::instead` in
Wally—, and the compiler picks the record by what the page did with the
pictures on the way —`Up` in rm2k-rules, `Carried` in rm2k-snes-events—.
Nothing a branch decides is taken for granted: a picture a branch changed
is the map's own after it, and so is every one at the start of a loop and
at a label, which are reached from further on too. The map's own panorama always has them all: what the
page shows again after it, the conversion already did.

## A painted map keeps only what the screen shows

Since 2026-10-11, a map whose panorama *is* the map —fixed to it, with
nothing of the ChipSet over it, as almost every map of Sunset Over Imdahl—
can go **painted**, if its project asks for it with `[graphics]
painted_maps`: `Way::Painted` in Wally. The whole map is one picture, and it
goes in BG1, in mode 1, at 4 bits, **one tile per 8x8 cell, with no
grouping**. A square of 640x480 has 4,800 cells and almost all are
different, more than any layout holds, so VRAM holds only the ones the
screen can show:

```text
WINDOW_PAINTED   sprites 256 | slots 990 + blank, BG1 | map $5000 | window_map $5800 | (free) | above 128 | window 256
```

The screen is 256x224, so with the scroll halfway through a cell it shows
33 columns and 29 rows. Cell (x, y) lives in slot `(y mod 30) + 30 * (x mod
33)`: no two cells on screen share one, and a column of the map is one run
of slots, so a column goes up in one DMA, or two if it laps; a row is 33
DMAs of 32 bytes. The tilemap is the map's moving window, as in any map: `build_column` and
`build_row` build it, and `paint_column` and `paint_row` write over what
goes to BG1 with the painting's palette and priority and the slot by where
the cell is.

The row more —30 and not 29— is what keeps the vblank short. A column that
comes into view goes over the one that just left, in the same vblank; a
row is uploaded **ahead**, eleven tiles a frame, into the spare row on the
side the camera last went, before it is seen. With 29 rows, a row and a
column in the same vblank ended it at line 262; with the spare one, at 251.
If the camera gets there first, or turns back while the row that left is
half overwritten, what is missing goes in that frame. See
`runtime/painted.s`, and `paint_table` in `panorama.rs` of
`rm2k-snes-mapdata`.

**The cartridge carries each distinct cell of a map once**, and the map a
word per cell, column by column: the cell's number. A painting a game
builds out of tiles repeats —sand, walls, a floor—: Desert Nightmare's 93
painted maps have 126,756 cells and 43,935 distinct within their map. A
drawn picture does not: Sunset Over Imdahl's 60 have 107,280 and 93,671,
and there the word a cell costs more than the repeats save on its most
detailed maps, but less over the game. The cells go in pieces of 1,024,
32 KB, which never cross a bank, so number `n` is cell `n & 1023` of the
map's first piece plus `n >> 10` (`paint_pieces`). Not shared across maps:
it would have saved Desert Nightmare 2,366 cells more, and Sunset's maps
have 90,746 distinct cells together, more than a word numbers. Cells that
are another one flipped are not looked for either: they were 0.6%. Since
2026-11-20; until then each map carried every cell of itself, 32 bytes a
cell.

A row's tiles go up one DMA each from where their cells are, as before. A
column's cells are not one run of the cartridge any more, so they are
**gathered before the vblank**: in the tick, a DMA a cell from the pieces
into WRAM through the WRAM port, behind the queue in the grid's bank
(`PAINT_COL`; that is why `PAINT_ROOM`, what of that half a painted map's
grid may take, is `$7700`). In the vblank the column is still one run, one
DMA or two: the vblank does what it did, and what the cells stored once
cost is the tick's time, outside it.

There is no cache of cells in VRAM —slots holding a distinct cell and the
tilemap pointing at them—: it would only save uploads where the screen
repeats, and a painting that does not —Desert Nightmare's map 171 has 990
distinct cells in its worst window of 990— needs all the slots anyway.

### A `ChangePBG` on a painted map sends the cells that change

Since 2026-12-17 a painted map carries the other paintings its pages name
too; until then it kept its first, and Sunset Over Imdahl's doors never
opened. **They are converted together, in the same seven palettes and each
cell in the same one in all of them** —`painted` in Wally's
`background/painted.rs`—, so what a swap changes is the tiles of the cells
that are not the same: no colour memory, no tilemap, no priority. It costs
each painting a few colours; measured on Sunset's three maps and Desert
Nightmare's two, they keep between 3 fewer and 3 more than alone.

In the cartridge, the paintings of a map number their cells in the same
pieces, so one more costs its new cells and a word a cell —a door, 4 KB; a
whole field, 37—, and there is a `paint_table` record for each, one after
the other as `pano_table`'s, with the list of the stretches of a column that
change, each with which paintings have the same cells there, so that a swap
between two skips what only a third changes. `PANO_IMG` says which one is shown, and is in the saved game. Only a
cartridge with such a map assembles any of it: `paint_swaps`.

**It goes up with the screen on and the game running.** All the slots are
31 KB, five vblanks of nothing else. `paint_swap` only changes the record,
which the columns and rows that come in read from then on, and
`paint_refresh`, at the end of each tick's `paint_tick`, queues the
stretches in view, from where the last swap's were, in what the columns and
the row leave of four poses' worth of vblank —none while a line of a box
goes up—. A door goes up in two frames; a screen where every cell changes,
in some fifteen, from left to right, half one painting and half the other on
the way, where RM2k changes it from one frame to the next. Map 34's grass
moves in the wind by three paintings that take turns every 18 frames for as
long as one is there, and they fit. With the screen black it all goes up at
once, in forced blank.

What goes in front of the hero is the painting itself: the cells the
pictures cover whole go to BG1's priority 1; the ones they cover in part go
in BG2 at priority 1, the painting's own cell with only the covered pixels,
in the layer above's 128 tiles; the edges that do not fit, by whole cells,
and so do the ones that are not the same in every painting of a map that
swaps them, since BG2 stays as it is on a swap.
BG1 is hidden under the message window, as in a flattened map. A window
**without its background** cannot hide it —what is under it has to be
seen— and in mode 1 BG2 never goes in front of BG1 priority 1, so on the
lines it draws on BG1 and BG2 trade places: BG1 shows the window's tilemap with BG2's
tile base, and BG2 the painting with BG1's, by HDMA on the two masks'
channels, which such a window does not use —6 writes `BG1SC`, 3
`BG12NBA`— and channel 2 writing BG1's scroll. The letters, priority 1,
go in front of the painting's cells in front of the hero. See
`msg_swap_build` in `runtime/message_place.s`; until 2026-10-16 those
cells covered the letters, and GateStreet's messages came out with a glyph
or two.

### The still pieces, painted in

Since 2026-11-19 a project can also ask, map by map, for the events that
stand on the painting to be painted into it: `[graphics] painted_events`,
`true` or a list of maps, as `baked_events`. A game drawn as a painting
builds its buildings out of events —a wall, a roof, a window, each a
CharSet's pose in a cell, a hundred on a town of Desert Nightmare—, and as
objects they took the slots, the lines and half the speed. On such a map,
if its panorama is fixed to it, no ChipSet tile animates on it and its
substitutions need no cells of their own, Wally —`pieces.rs`— paints into
the panorama, in RM2k's order, the ChipSet's lower layer, the pieces below
and with the hero, the layer above and the pieces above him; the map's
layers are left empty, so it is one picture and goes painted (or baked into
the background, if it is one screen and nothing goes in front).

A piece is an event whose every page draws the same CharSet pose on the
same layer, that nothing moves, flashes, animates in place or turns toward
the hero, whose first page asks for nothing and that nothing erases: a
`CallEvent` counts by what it reaches —the common event, the page it
calls, and theirs—, so a page that calls the message box keeps its piece.
The event keeps its pages —they run, block and trigger— and draws no
object; one with nothing but its looks stops being an event, as a
decorative one does, and its wall goes to the map's passability.

**What goes in front of the hero** is what RM2k draws over a character:
a piece above him whole; of a piece on his layer, what it draws past its
cell onto a cell above it, or to its left on its row, where someone can
stand; and the layer above, except on the cells no character can ever
cover. It goes in front the way the pictures' does, above.

**The RAM's trim runs first and does not lose them**: on a map with more
events than the console's RAM holds, the pieces with nothing but their
looks are the first left out, after what loses nothing —`Loss::Painted` in
`trim.rs` of the converter—, and Wally paints them from the whole map. The
cartridge's degradations name only the ones it did not paint. Why the trim
has to be told, and what painting costs the other budgets: [the
converter's stages](the-converters-stages.md#the-pairs-known-to-compete).

What is lost: a character beside a piece, on its row, is drawn under the
piece's top half where RM2k draws the one to the right over it; what goes
in front does so by whole 8x8 cells and the edge tiles there is room for;
and each map painted costs the cartridge its distinct cells and a word a
cell (the `.msu` takes what loads with a map instead, in a game that
requires it: see [the `.msu`](the-msu-file.md#what-does-not-fit-in-the-rom)).

**Only a cartridge with a painted map assembles any of this**: without
`paint_table` in its `.inc`, `painted.s` and its calls are empty, and the
ROM comes out byte for byte as before.

## A message's face uses the window's own cells

Since 2026-10-15, a box's face —`ChangeFaceGraphic`'s, 48x48— takes **no
VRAM beyond the window's**: it is drawn into the text area's cells it
covers, six by six —cells 1 to 6 of rows 1 to 6 on the left, 23 to 28 on
the right, where RM2k puts it—, which the text does not use because it
starts past the face. The composer copies the face's tiles into the line's
buffer after priming its background, as it composes a letter, and the line
goes up as always; the 36 cells' tilemap words say palette 1 —the map's least
seen one, where the game draws its own frames— while a face is
up, rewritten when the side changes over the vblanks of the box's first
lines —one side per vblank, next to the line's own upload, and the line
starts earlier in the vblank when its vblank carries a side, so that both
fit (`LINE_LATEST_FACE` in `runtime/messages.s`)—. A box that takes a
window kept up with another face blanks its lines with no face, clearing
the old side's cells row by row with them, and then puts the new face's 36
tiles straight from the ROM —or from the WRAM one read from the `.msu` is kept
in— into the text area's and its side's cells in
palette 1, in one vblank (`face_swap_begin` and `msg_face_put`).
Its colours are in [the CGRAM split](cgram.md#a-messages-face-borrows-palette-1-on-the-windows-lines).
Each face the game names is in ROM once —or in the `.msu`, in a game that needs
it: see [What does not fit in the
ROM](the-msu-file.md#what-does-not-fit-in-the-rom)—, drawn by `faces.rs` in
`rm2k-snes-screens`, and the runtime side is `runtime/message_face.s`. What
it does not model is in [What faces do not
model](../divergences/what-faces-do-not-model.md).

## The menu's and the slot screen's faces go up when shown

The pause menu, the actor choice and the slot screen share one bank of
tiles, 448 4bpp tiles from the slot screen's base up to its tilemap
(`SLOT_TILES_MAX` in `rm2k-snes-screens`'s `layout.rs`): their text, the
glyphs the numbers are written with, and the names each screen composes
when it opens. **The faces are not in it**, since 2026-12-14: each screen
uploads the ones it shows when it opens, with the screen off, each to a
**face slot** —36 tiles and a BG2 palette— and points the face's cells at
it (`face_show` in `runtime/slots.s`). The slots sit at the bank's top,
slot 0 the highest, so a slot is in the same place on every screen and
the names composed from below stop at the lowest slot a screen has:

* the pause menu and the actor choice have **four**, one per party row,
  in palettes 2 to 5, and their names stop under them
  (`MENU_FACES_FLOOR`);
* the slot screen has **as many as its text and its leaders' names leave
  room for**, one per different face and up to seven —palettes 2 to 7,
  and 1, which only the menu's disabled commands use—: the converter
  measures it, says it in its report (`face slots: 4 on the menu and N on
  the slot screen`) and picks the bank's order that gives it most. The
  four saves show up to twelve faces, and a face shown twice takes one
  slot: a slot holds a face, not an actor, so two actors with the same
  picture share it. When the saves show more different faces than the
  slot screen has slots, the ones past them show without a face
  (`slot-faces-short` in `degradations.json`, said whenever the game has
  more different faces than slots).

Each face is in ROM once, its palette and its tiles in one block that
does not cross a bank (`face_art_*`, with `actor_face` naming each
actor's). The faces a `ChangeActorFace` can give are among them, since
2026-12-14: the face a screen shows is the one the actor carries
—`actor_face_now` for the menu and the actor choice, `actor_face_saved`
for the slot screen, which reads it from the save, in
`runtime/actor_faces.s`—, and `actor_face_art` names each such face's
block. Until then the bank held one face for every actor who could
ever join, and when the faces and the text did not fit the converter left
the last actors' out: Vampires Dawn lost its story's Valnar, the boy and
Alaine, and Dooms 2 its two Junes (the task
[`vampires-dawn-two-faces-are-missing-from-the-menu`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-two-faces-are-missing-from-the-menu.md)).

## A ShowWindow uses the message window's bank

Since 2026-11-20, RPG Maker 2000 PLUS's `ShowWindow` —see
[its decision](../decisions/show-window.md)— takes **no VRAM beyond the
message window's** either, and so fits on every map. While no message is
open its windows own the window's 32x32 tilemap and its 240 text tiles:

- **The tiles**: a window's text is a run of the text tiles, two rows of
  cells per line, each line after the ones before it. The run is chosen
  each time its text is composed: one the screen does not show and no
  other window up takes, so that the old text stays until the new one is
  whole. Each window id of the game also has a fixed run —the compiler's
  `windows.rs` numbers them, the most one window of that id takes—, which
  is what guarantees the windows up together fit, and where a window goes
  when no other run is free. The last text tile,
  239, holds the System's background for the cells no text covers; in a
  cartridge where a System tiles a pattern under its windows, the last
  sixteen, 224 to 239, hold the pattern's cells, chosen by the screen
  cell's row and column, each mod 4, and a line's text is composed over
  the same cells where it falls. The
  frame's cells are the message window's own, from its framed plane.
- **The tilemap**: the screen from the first cell row a window covers to
  the last is composed whole in WRAM —the layer above's tilemap entries,
  read out of VRAM, and every window over them in the order of its id—
  and goes to the window's tilemap from its row 20 on, wrapping; after
  the first time, only the rows a change touched are read, composed and
  put up, together with the HDMA's tables, in one vblank. A span of
  twelve rows or fewer leaves the message's two planes, rows 0 to 19, as
  they are; a taller one writes over them, and they are put back before a
  message shows. HDMA points BG2 at it on the span's lines, with the
  camera on the rest, as it does for a message; and over a big picture,
  which moves the window's tilemap, at the window's tilemap where the big
  picture put it. The windows with a lower id than the big picture up are
  left out of it: the picture covers them.

A message that opens takes the windows off the screen —its line writes
their tiles— and they are drawn again, text and all, when it closes. The
runtime side is `runtime/show_window.s`.

## A picture too wide for the objects is a band of BG2

Since 2026-12-08 a small picture that takes more than 18 of a line's 34
slivers goes, when it can, as **a band of BG2** —see [its
decision](../decisions/a-picture-too-wide-for-the-objects-is-a-band-of-bg2.md)—,
and it takes **no VRAM the objects did not**:

- **The tiles** are the map's sprite bank's, at the end of it with the
  other pictures', as for the objects: the converter cuts the picture on
  the screen's 8-pixel grid into 8x8 cells there —the same pixels take
  their tiles once— instead of 32x32 blocks. BG2 reaches them past its
  base, which wraps at 32K words: with BG2 at `$6000`, as in the window
  layouts, every sprite tile, from BG2's tile 512; at `$5000`, the first
  256. Wally does not take a fit whose band ends past that
  —`bands_reached` in its `map.rs`—, and **puts the pictures first** in
  the bank before giving up: at tile 64, the row of blocks after the
  hero's block 0, with the characters past the first row moved after them
  —`first_if_unreached` and `slot_block` there; taro's, in the task
  [`tranak-shannar-and-the-ice-forest-titles-are-still-not-shown`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/tranak-shannar-and-the-ice-forest-titles-are-still-not-shown.md)—.
  Only on a map whose bands end past the reach at the end: the rest keep
  their bank as it was. Vampires Dawn's Tranak, map 126, fit its title
  alone only at tile 192 of a "+above" layout; first, it goes at 64. A
  layout that still leaves a band's tile out of reach stops the
  conversion.
- **The palette** is the first background one past the map's: at 8 bits,
  past its colours; on a map with shades, whose ground is at 4 bits, past
  its palettes, which repeat colours of one another. If the layer above's
  leave none there, palette 0, the window's, if the window leaves it all
  fifteen colours; never on a map with shades, whose 2-bit BG3 takes
  CGRAM's first 32 colours in mode 1. **A map with none goes in without
  its pictures**, with the same warning as when they fit no layout: Wally
  asks once it has converted the map —`bands_coloured` in its `map.rs`—.
  See `band_palette` in its `bands.rs`.
- **The tilemap** is rows 20 and up of the message window's, past the
  message's two planes, as ShowWindow's: a band inks twelve rows or
  fewer. Its rows are the layer above's tilemap rows under it, read out
  of VRAM with the camera at rest, with the picture's cells put over
  them, a row at a time, each up in its vblank; HDMA points BG2 at them
  on the band's lines, with a scroll of its own, `hdma_ofs_band`. While
  the camera moves they are the cells alone.

A message's window and the band use different rows of the same tilemap,
so a box whose lines miss the band's leaves it up, and its HDMA tables
cut the map's stretch around it; a box over its lines, or one whose
palette the band borrowed, takes it off until it closes. A game with
`ShowWindow` gets no band: both take the same rows. The runtime side is
`runtime/band.s`.

### A title the bank has no room for borrows the cache's slots

Since 2026-12-08, on a map with a slot cache whose bank has no room for its
titles even alone, **the titles borrow the cache's last slots while one
shows**: as many as their tiles fill, sixteen to a slot, and never all of
them. The converter cuts their tiles into those slots' 4x4s
—`pictures::lend` in rm2k-snes-convert—, and the cartridge carries them
apart from the bank, per slot a pose as `vram_drain`'s queue uploads one,
in `picture_lent`; the band's entry says how many slots and which tiles.
Which slots is the converter's to choose, since a row asks for any by
its key: the lowest in the bank that BG2 reaches, put last in the cache's
table. And only if the map has a background palette for the band (see
above): otherwise the titles stay out. Shown, the cache counts that many
fewer —`cache_lend` in `runtime/band.s`—, so the rows that held them ask
again and the furthest from the hero wait; the tiles go up a few slots a
frame through the queue, and the band shows once they are up. Erased, the
cache has them back —`cache_unlend`—. A battle, the menu or a big picture
reloads the bank, and `lend_reload` borrows and uploads again. Vampires
Dawn's Klennar title goes so: on map 239 it borrows six of seventeen slots
for the seconds it shows. What waits meanwhile:
[A full sprite cache makes the furthest wait](../divergences/a-full-sprite-cache-makes-the-furthest-wait.md#while-a-title-borrows-its-slots).
The task:
[`a-title-the-vram-cannot-hold-is-not-drawn`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-title-the-vram-cannot-hold-is-not-drawn.md).

## Battle doesn't use the layout

A battle overwrites the whole VRAM and `back_from_battle` restores it:

```text
word 0 .. $1FFF       the text, in BG2: 255 pairs of 4bpp tiles
$2000 .. $37FF        the windows, 8bpp tiles of BG1 (192 fit), and after
                      them the two faces a page's message can have
$3800 .. $3BFF        BG1's tilemap: the scene and the windows
$3C00 ..              the text tilemap, `SLOT_MAP`
$4000 .. $7FFF        the scene, 512 tiles of 8bpp
```

**The scene and the windows are the same layer**, BG1 in mode 3: the scene
takes the first sixteen rows of the tilemap, and the windows below —and the
description one, which covers the top four while a list is open— go in the
rows that are left, with tiles numbered from the scene's base, which wrap
around to `$2000` (768 onwards). Their colors are the last battler palette,
entry 240 onwards, and that is why a troop shows seven distinct battlers at
most. See `battle.rs` in `rm2k-snes-screens` and `ba_win_tick` in
`runtime/battle_scene.s`.

**A message's face is thirty-six objects of 8x8**, since 2026-12-18, the
only ones the battle has, with 4bpp tiles: a face is 1,152 bytes, the room of
eighteen of the windows' tiles. There are **two places**, right after the
windows', so the next box's face goes up —384 bytes a vblank, three of them,
only in a vblank with room left— while the screen shows the one before, and
the two change in the vblank the text does: the face is OAM, 144 bytes, and
which colours the HDMA reads. How many tiles the windows take is the
System's —`BA_WIN_TILES` in the cartridge's data—; one that left less than
the two places' 36 would have the faces at the end of the text's pairs
instead, which would be 219 —`BA_FACE_PAIRS` in `runtime/battle_face.s`—.
Measured with eight enemies of seven drawings, in snes9x and bsnes: the
vblank that changes the face and the ones that bring the next end by line
251 of the 261.

**Mode 1 in the bottom strip was ruled out, without writing it.** It asks
for a BG1 palette between 0 and 7, and in battle they are all taken: 0 and
1 are the text's and 2 to 7 are the 96 colors of the backdrop, which are
still on screen while the strip is drawn. In 8bpp a pixel is its CGRAM
entry, and the last battler palette is spare. With mode 3 there is no need
to change the mode or the bases by HDMA: the only thing that goes by HDMA,
channel 5, is BG1's horizontal scroll per strip, so that the screen shake
moves the scene and not the windows.

**The text has 255 pairs**, from word 0 to `$1FFF`. From the morning of
2026-10-04 until that afternoon they were 447, up to the scene's tilemap,
because the skill list over the scene, with the party and the commands
below, used up the 191 that `SLOT_VRAM` left, and later the 255 with
`letter_spacing` 2. With the windows in the strip the battle writes much
less —the description and five lines— and the converter warns against the
255. Word 0 is the transparent tile of the scene and the blank pair of the
text at the same time: see `battle_bank_upload` in
`runtime/screen_bank.s`.

## The items and equipment screens take the map's VRAM too

They are text over the System's windows, from the pause menu's bank
(`SLOT_VRAM`, `$2000`); since 2026-10-18 their text also takes the pairs
from `$4000`:

```text
$2000 .. ITEM_BORDER_VRAM    the bank's blank tiles, then pairs of the text, 4bpp
ITEM_BORDER_VRAM .. $37FF    the windows' tiles, 8bpp, BG1
$3800 ..                     BG1's tilemap, the windows
$3C00 ..                     the text tilemap, `SLOT_MAP`
$4000 .. $57FF               more pairs of the text: up to the 448th
```

**Both stretches are one pool**: the text layer hands out pairs by number,
and a number past the windows is just a tile further from BG2's base —a
pair is two tiles, and 448 pairs are 896 tiles, below the 1024 a tilemap
entry names—. With the bank alone, some 180 pairs, a step that scrolled
the list could not hold what the screen showed and what it was going to
show at once, and the tilemap switched halfway: see
[the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/scrolling-a-list-shows-the-last-row-repeated-for-a-moment.md).
What it overwrites —the map's tiles and sprites— comes back the way a
custom menu's does: `CM_DIRTY`, and `big_back_far` when the pause menu
closes, which is the only way out of these two screens. See `items_pool`
in `runtime/screen_bank.s`.

**The converter counts both stretches**, since 2026-11-02: what the
busiest item list asks —the ten widest names, at 99, and the widest
description— is measured against the pairs below the windows plus the
192 from `$4000`, and the item and equipment windows are redrawn with
fewer tiles only for what does not fit in those 192. Until that day it
counted the bank alone: it warned that A Blurred Line's list did not fit
when it did, and redrew Zounds' windows for nothing. The cartridge checks
the two agree: the converter emits `ITEM_TEXT_MORE`, and `screen_bank.s`
asserts it is what `items_pool` gives.

## The debug screen is 512 wide

The debug screen START opens —see [the pause
menu](the-pause-menu.md#the-debug-screen)— is the only one in mode 5,
where a tilemap word is a cell 16 pixels wide, tiles N and N + 1 side by
side:

```text
$0000 .. $3FFF        the upper half's text: quads 1 to 255, 4bpp, BG1 —four
                      tiles each, the top two and the bottom two of a
                      16-pixel column—; quad 0 is the blank one
$4000 .. $6FFF        the lower half's: quads 257 to 447, and 256 the blank
$7000 .. $77FF        the windows' tiles, 2bpp, two per cell, BG2
$7800 .. $7BFF        BG2's tilemap, the windows
$7C00 .. $7FFF        BG1's tilemap, the text
```

**A tilemap word names 1024 tiles**, 255 quads and the blank one, and
since 2026-11-01 that is not enough: the screen writes with a font of its
own, wider than the games', and a step between two dense pages of The
Book of Three asked one pool of 255 for more —measured, with
`test_debug_screen_room.py` in the ports—. So **an HDMA moves BG1's tiles
at line 112**, from word 0 to `$4000`, and the screen's upper half and
lower half are each 1024 tiles of their own: the text layer keeps a pool
of quads per half, and a row takes, gives back and shares only in its
own. A half is five lines of the list, and what it can ask for at once is
those and a sixth one changing; a line inks 30 columns at most, so each
pool holds 180, whatever the names —an `.assert` in
`runtime/text_layer.s`—. Before, with the game's font at half width, the
one pool was 223 quads, from word 0 up to the windows' tilemap.

A step that changes the list composes it a few rows per frame, and the
rows composed so far show and the others keep what they said until their
turn —see `tl_split` and `tl_step`—. The text layer composes a row into a
stage twice as wide as its usual one, which is not in far RAM but in
`LZ2_BUFFER`, `$7F0000`: the screen decompresses nothing while it is open,
and the map that comes back reloads it. The rest of that buffer, up to
`$7F8000`, holds what the screen reads from the `.msu` —its windows, a
page's names and a cache of its letters: see [the `.msu`
file](the-msu-file.md#the-debug-screen)—. See `tl_hires` and what follows it
in `runtime/text_layer.s`, and `dbg_upload` and `dbg_hdma` in
`runtime/debug_screen.s`, in the-advocate.

## The title screen doesn't use the layout

While the title is shown there is no map loaded, so its addresses are
fixed, and leaving it goes through `enter_map`, which loads everything
again:

```text
word 0 .. $43FF       the picture's tiles, in BG1
$4400 .. $47FF        the menu's tilemap, in BG2
$5000 ..              the menu's tiles, 4bpp
$7C00 .. $7FFF        the picture's tilemap, SCREEN_MAP
```

**The picture goes at 8bpp in mode 3 when it fits**, with all of CGRAM
but the menu's sixteen colours: 544 tiles below the menu's tilemap, and
a picture with more distinct cells than that doesn't fit. **If it
doesn't, it goes at 4bpp in mode 1**, with the same layout: a tile is
sixteen words, so even a screen where every cell is distinct —896, plus
the blank tile— ends at `$3810`, and this path always fits. Its colours
are the layer of a big `ShowPicture`: Adeleine chooses seven palettes,
1 to 7, because palette 0 is the menu's, which in mode 1 BG2 shares with
BG1; what it loses is in the build's `adeleine/title.png`. The converter
tells `title.s` with `TITLE_BPP`, and only a cartridge with a 4bpp title
assembles the line that puts mode 1: see `title_upload` in
`runtime/title.s` and `compressed_4bpp` in `fullscreen.rs` of
`rm2k-snes-convert`.
