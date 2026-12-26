# Lossless: characters and sprites

## Poses are uploaded on the fly

One pose per character lives in VRAM; the poses of each one that
changes pose live in the cartridge —the ones some map can show, see
below—, and the current one goes up by DMA in vblank, as FF5 does. Still
characters share a slot per (CharSet, index, pose). An RM2k character is 192 object tiles with every pose resident,
and the PPU addresses 512.

- **Saves**: VRAM.
- **Costs**: DMA in vblank, with a cap per frame; when the queue is full
  an NPC waits, never the hero.
- **Where**: `vram_queue`, `vram_queue_hero` and `vram_drain` in
  `runtime/load_graphics.s`.
- **More**: [Poses are uploaded on the fly](characters-and-sprites/poses-on-the-fly.md).

## A pose goes up without its empty tiles

A pose is stored as a 16-bit mask of the 8x8 tiles that draw something,
and only those tiles. The slot remembers which of its tiles may hold
something, and the upload zeroes only those the old pose drew and the new
one does not.

- **Saves**: ROM —the padding of a 24x32 character in a 32x32 object, and
  the air above its head—; and fewer bytes per walking step in vblank.
- **Costs**: one word of bank 0's RAM per 32x32 block of the sprite bank.
- **Where**: `vram_drain` in `runtime/load_graphics.s`; `pose_record` in
  `rm2k-snes/mapdata/`.
- **More**: [Poses are uploaded on the fly](characters-and-sprites/poses-on-the-fly.md#and-a-pose-goes-up-without-its-empty-tiles).

## The cartridge carries only the poses some map can show

Of a character that changes pose, the cartridge carries the poses some map
can show, and not always the twelve. A still event that only turns —toward
the hero, or by a route on a map with a slot cache— shows the four facings
of its page's column: a turn changes the direction and keeps the frame,
and the console builds the turned pose the same way. One that animates
standing still shows the three frames of its row; the hero, one that
walks and a graphic of move route command 34, all twelve. Since
2026-11-17.

The pose table keeps twelve pointers per character, so the console does
not know: the pointer of a pose no map shows aims at one that is there.
And the build checks it from the other side: it reads from each map's
tables every pose the console can ask for —the rows, the pages, the
leaders, the shared slots, the cache's still poses— and stops if its bank
left one out.

- **Saves**: ROM: mostly the eight poses of each character that only turns
  toward the hero.
- **Where**: `map_poses` and `pose_facings` in
  `rm2k-snes/wally/src/sprites/npc.rs`, `cartridge_poses` in its `map.rs`;
  `poses`, `stand_in` and `requested` in `rm2k-snes/mapdata/src/record.rs`.
- **More**: the task, [`poses-only-when-an-event-can-show-them`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/poses-only-when-an-event-can-show-them.md),
  with what it saves in each game.

## Distant still characters take turns on one slot

On a map that fits in no VRAM layout, and only there, still characters
that no camera position shows together share a slot even with different
poses, and the pose of the one that comes on screen is uploaded.

- **Saves**: sprite VRAM on the maps that would not fit otherwise.
- **Where**: `plan_sharing` in `rm2k-snes/wally/src/map.rs`, `share_table`
  in `rm2k-snes/mapdata/`, `runtime/shared_poses.s`.
- **More**: [The VRAM split](../../internals/vram.md#when-no-layout-is-enough-the-still-ones-take-turns).

## The sprite slots as a cache

On a map that does not fit even with turns, and only there, nobody owns a
slot: whoever comes on screen asks for one, and a slot not drawn for two
frames goes to the next. The exception: if the cache is full, the
furthest from the hero wait without being drawn until a slot is theirs
([A full sprite cache makes the furthest wait](../../divergences/a-full-sprite-cache-makes-the-furthest-wait.md)).

- **Saves**: sprite VRAM on crowded scenes.
- **Where**: `Mode::Cache` in `rm2k-snes/wally/src/map.rs`, `cache_table`
  in `rm2k-snes/mapdata/`, `runtime/cache_slots.s`.
- **More**: [The VRAM split](../../internals/vram.md#when-not-even-taking-turns-is-enough-a-slot-cache).

## In a cache, still events side by side share an object

Some games build what is bigger than a character out of events: a CharSet cut
in pieces of sixteen pixels, one per cell, each in the middle of its 24x32
pose. The console's object is 32x32, so each piece was a slot half empty. Where
events wait for a slot, or are more than the console's table of rows, those
that stand on one row with nobody between and whose drawings fit in an
object's width go in one: the first one's row draws them all, and the others
keep their event with no row. What is seen is the same, pixel by pixel.

- **Saves**: slots of the cache, rows and objects of the OAM —a tree of eight
  pieces takes four of each—, and the time of placing them. It costs the
  runtime nothing: the row stands some pixels to the right of its cell, which
  is a number in the cartridge.
- **Where**: `rm2k-snes/wally/src/joined.rs`, and `joining_stills` in its
  `map.rs`.
- **More**: [The VRAM split](../../internals/vram.md#still-events-side-by-side-in-one-slot).

## In a cache, the still ones that routes only turn stay still

A still event whose routes only turn it —a face, a turn, a wait, a switch,
a sound; no step, no jump, no graphic— and whose pages draw a CharSet that
stands is not taken as one that walks on a map with a slot cache: it asks
for the still pose it shows, which its twins share, and a turn moves it to
another still pose of the same character. The cache names only the ones a
turn can show, as far apart in its list as in the character, which is what a
turn counts on; what is between them goes to others. Zounds' map 96 has fifty-six floor switches that each turn
themselves when pressed: they wanted a slot each from a cache of 28, and
now two poses serve all of them.

- **Saves**: slots of the cache —on that map, the ones the switches and a
  chest waited for, never drawn—.
- **Where**: `turners` in `rm2k-snes/wally/src/moves.rs`, `route_turns`
  in `rm2k-snes/events/src/pages.rs`, `still_turn` in
  `runtime/cache_slots.s`.
- **More**: [The VRAM split](../../internals/vram.md#when-not-even-taking-turns-is-enough-a-slot-cache).

## The possible leaders share one CGRAM slot

Only one leads at a time, so giving each possible leader a palette of
its own would keep it taken by someone who is not on screen: they share
one, and the console uploads the colours of whoever leads. The exception
is a leader who is also an NPC on that map —Kersh on ABL's maps 1 and 6,
Talan on 3—, who gets their own, because both rows are in use at once.
Their own **while one is left for the other events**: Dooms 2's first map
shows every candidate of its character choice as an event, and they would
take all eight. The ones past that share a palette of the map like any
event, and their row of the actor table carries that palette's colours, so
the console's upload when they lead repaints nothing.

- **Saves**: sprite palettes.
- **Where**: `drawable_npcs` in `rm2k-snes/wally/src/sprites/split.rs`.
- **More**: [The possible leaders are an approximation](../../decisions/the-possible-leaders-are-an-approximation.md),
  who counts as one.

## The graphics only the hero shows go in the leaders' slot

A graphic only the hero ever shows is drawn like a possible leader: in
the leaders' CGRAM slot, with colours of its own that the console uploads
when the hero takes it. Since 2026-10-11. "Only the hero" means no move
route gives it to an event: the graphics of `ChangeSpriteAssociation`, and
those of move route command 34 on the hero; the event compiler's scan says
which graphics a route gives an event (`graphics_on_events`), and the
converter hands the rest to Wally as `hero_graphics`. One that an event of
the map also draws as a page graphic is left out: that one needs its
colours in the map's palette.

Before, they were split among each map's eight sprite palettes like any
other graphic of command 34, and two things came out of that, measured on
Vampires Dawn on 2026-10-11: the cartridge carried **a pose bank per map**
for each of them —a pose bank is the twelve poses as one map quantized
them—, and they were seen with the wrong colours in most maps. In the
leaders' slot the bank is the same in every map, and they take no palette
from the map. On that day's emission request of Vampires Dawn: 1,498 pose
banks to 1,163, and the maps with some graphic drawn with someone else's
palette from 365 to 77.

**Where every leader is an event of the map too there is no such slot** —a
leader an event draws has a palette of the map's—, and until 2026-12-23 the
hero's graphics went back among the map's there, last. Now, if with that
nobody of the map is drawn farther from its own colours by what is seen
—one unit of CIE Lab, the mean of its pixels—, nobody is left out and no
palette more is taken:

- each goes **beside the colours of a leader that leaves it room**: the
  console uploads that leader's colours again and the graphic's after them,
  so the event does not change. The Frozen World's battle, map 1, has a
  wizard of five colours and its cursor, the hero, drawn as one of fourteen
  plates of three to nine;
- and the ones that fit beside none share **a slot of their own**. The
  Longing Ribbon's girl is drawn by an event on most of its maps, and her
  nightgown and the other things she turns into took up to three palettes, or
  were lent one.

- **Saves**: ROM —a pose bank for the whole cartridge instead of one per
  map— and sprite palettes in every map; and the graphic is seen with its
  own colours.
- **Where**: `own`, `beside` and `Looks` in Wally's split, and the colours of every graphic of command
  34 that ends in a leaders' palette; `hero_colors` and `route_graphic` in
  `rm2k-snes/mapdata/`; `route_gfx_colors`, `hero_poses_of_graphic` in
  `runtime/party.s`, and `graphic_hero`, which runs `apply_tint`.
- **More**: [Move route command 34 on the hero](../../decisions/move-route-command-34-on-the-hero.md).

## A page that can never show takes nothing

RM2k shows the last page whose conditions hold, so a page under a later one
with no condition is hidden for good: its commands run only called from
another page, and what it draws only the editor shows. Since 2026-12-23 it
looks like the page that hides it: an event whose live pages draw nothing has
no row, and no palette, slot or pose bank is taken for a graphic nobody can
see. The Frozen World's battle keeps each blow of a monster's in an event
marked with a plate, under a blank page: eight plates in line for the sprite
palettes before the cursor's.

The palettes go first come first served, so leaving a graphic out moves
everybody behind it. One that a route gives somebody keeps the turn of its
hidden page; and on a map where somebody would still be drawn farther from
their colours, by more than a unit of CIE Lab, all of them keep their place.

- **Saves**: rows of the events' table, slots, sprite palettes and pose
  banks.
- **Where**: `looks_of` in `rm2k/rules/src/event.rs`; `Ask::hidden` in
  Wally's split; `events` in
  `rm2k-snes/wally/src/events.rs` and `decorated` in
  `rm2k-snes/convert/src/game.rs`, which read it.

## Finished routes give up their slot

The ROM has twelve slots for event routes. When none is free, the first
one whose route has finished goes to the event that asks: the cap is
twelve moving at once, not twelve on the whole map.

- **Saves**: bank 0 RAM, which is full.
- **Where**: `reclaim_slot` in `runtime/event_pages.s`.
- **More**: [Finished routes give up their slot](../../divergences/finished-routes-give-up-their-slot.md).

## Battle animations: one copy for each room, not for each map

A battle animation on the map is converted once for each *room* —how
many rows of blocks of sprite tiles a map has for it—, not once for each
map: the maps with the same room share its drawings in the cartridge, and
a room is carried only if a map that shows the animation has it. Frames
that draw the same share one drawing. What a small room costs in fidelity
is in
[Lossy](../lossy/pictures-and-animations.md#battle-animations-on-the-map-shrunk-where-the-map-has-no-room).

- **Saves**: ROM —one copy of each animation's drawings for each room, not
  one per map—.
- **Where**: `rm2k-snes/convert/src/animations.rs`.
- **More**: [The shrunk battle animation](../../divergences/the-shrunk-battle-animation.md).

## A battle animation's frame: without its empty tiles, one at a time

Each frame of a battle animation is stored as the list of the box's tiles
that draw something, in LZ2, and is decompressed when it is due, not the
whole animation when it starts. The box's 2 KB buffer is kept at zero but
for the last frame's tiles, so building the next one clears those and
copies the new ones, unrolled; the vblank uploads the 2 KB whole.

- **Saves**: ROM —the frames are mostly transparency—, the frames a
  whole animation would stop the map for while it decompresses, and CPU
  per frame built.
- **Where**: `frame_without_gaps` in `rm2k-snes/mapdata/src/emit.rs`;
  `anim_frame_build` and `anim_buf_clear` in
  `runtime/battle_animation_frames.s`. The round trip of a frame is
  `an_animation_frame_comes_back_whole_without_its_gaps`, in that crate,
  and every frame the ROM builds is held against a golden per animation
  by `tests/rpgmaker/test_animation_frames.py` in the ABL port.
- **More**: the header of `runtime/battle_animation_frames.s`.

## Still events that animate are walked only when a column changes

The still events that run through their walk cycle take their column from
the game tick, so the rows are walked only on the tick where the soonest
of them changes column, or when something else wrote one of their poses;
the frames in between cost a subtraction.

- **Saves**: CPU on maps with many of them.
- **Where**: `animate_still` and `still_touched` in
  `runtime/animated_stills.s`.
- **More**: the header of `runtime/animated_stills.s`.

## The timer and the raindrops fill the last row's free columns

The timer's glyphs and the raindrops are a strip two tiles tall in the
sprite bank, and it goes into the columns the last row of blocks leaves
free when they are enough, instead of starting a row of its own.

- **Saves**: sprite VRAM —on a map with a slot cache, slots—.
- **Where**: `strip_base` in `rm2k-snes/wally/src/sprites/extras.rs`.
- **More**: [The VRAM split](../../internals/vram.md#the-timer-and-the-raindrops).

## A small picture: its sparse blocks in 8x8, its repeated tiles once

A `ShowPicture` picture in sprites is cut into 32x32 objects, but a block
with four of its sixteen 8x8 cells drawn or fewer goes as 8x8 objects
whose tiles fill what the last row of blocks leaves free, and the same
pixels take their tiles once, whether in one picture or in two. Since
2026-10-20 a thin block —up to eight cells in at most two of its rows, not
two whole rows side by side— goes as cells too: it saves its tiles, and the
slivers a 32x32 costs on the lines where it draws nothing.

On a map where a title would hide it —see [What large pictures do not
model](../../divergences/what-large-pictures-do-not-model.md)—, every
picture is cut besides on the grid where it falls best, the fewest tiles
for all of them together, instead of from its corner: Desert Nightmare's
five titles on map 9 take 308 tiles and not 384, of the 320 there are.

- **Saves**: sprite VRAM.
- **Where**: `Bank::cut`, `as_cells` and `fit_grids` in
  `rm2k-snes/convert/src/pictures.rs`; `picture_tables` in
  `rm2k-snes/mapdata/src/emit.rs`; `pic_draw` in `runtime/picture_far.s`.
- **More**: [The VRAM split](../../internals/vram.md#the-small-pictures-go-at-the-end-of-the-sprite-bank).
