# What the port changes

What this port changes in *A Blurred Line* itself: its maps, its events and
its images. Where the console shows or does something in another way than RPG
Maker 2000 with the game as it is, is in the
[divergences](../../divergences/README.md), not here.

The list is git's: bringing the game back over `abl/data/` with `just dump`
leaves these edits, and nothing else, in the diff. An edit gets its entry here
in the same change.

## Bugs of the game, fixed

### One Talan before the vidcast

**Where:** Talan Stats, map 44, event 4, at the end of its page.

**It was:** the Talan who talks there is an event, with nobody drawn as the
hero, a cell below. The page put Talan back in the party for the next map while
the screen was still going dark, so there were two of him until it was black.

**It is:** the screen goes black first, then the party changes, and the next
map fades in as it did. Two commands more: `EraseScreen` before the party's
change and `ShowScreen` after the `Teleport`.

**Why:** taro saw it playing, and RPG Maker's own player shows it too.

![The fade before the vidcast, three times brighter: two Talans in the original, one in the port](changes/two-talans.png)

### The guard follows Talan down to the planks

**Where:** Mountain Path, map 105, event 6.

**It was:** the event picks how the Agency guard chases Talan by the row he is
on, with a switch for the road and another for the planks below it, and never
turned either off. The road's was on from the first moment, so the guard always
chased as if Talan were on the road.

**It is:** each switch turns the other off, with a command more in each branch.

**Why:** taro asked for it after reading the event. It was measured first that
the original does the same: see [The chasing guard follows Talan's
row](decisions/the-chasing-guard-follows-talans-row.md).

## Drawn in another way

### Core's blood is red

**Where:** Emitter Room, map 3, on the floor under Core and in the earlier
scene.

**It was:** a salmon splash of the RTP's, which came out brown on the console.

**It is:** the same splash in the reds of the pool Core lies in. The map has a
ChipSet of its own for it, 56, `ChipSet1_3`.

**Why:** taro asked for blood of blood's colour: see [Core's blood is
red](decisions/core-s-blood-is-red.md).

![The splash in the original, salmon, and in the port, red](changes/blood.png)

### The Hover Tram on the terrace is part of the map

**Where:** Sector 27 Warehouse, map 32.

**It was:** a picture, `hovertram2` at 65 %, shown over the map on the way out
to the terrace.

**It is:** the same picture at 56 %, drawn into tiles of the map, which cover
who walks under them as the picture did. The map has a ChipSet of its own, 55,
`ChipSet1_32`: the game's without what this map never draws, and with the tram.
The event at (38, 28) no longer shows the picture.

**Why:** the picture stays there as long as the terrace is seen, so it can be
map; as tiles it costs none of what a picture does. At 65 % it asked for more
tiles than there were over the characters.

![The terrace in the original and in the port, whose tram is smaller](changes/tram.png)

## Drawn the same, for less

These look as they did. What changes is what they cost the console.

### The Hover-Tram's passengers

**Where:** Hover-Tram, map 13.

**It was:** 27 passengers, each an event, in two rows.

**It is:** the 21 no command moves are tiles of the map, in a ChipSet of its
own, 57, `BLchp1_13`, and their events are gone. The six the scene moves are
still events.

**Why:** the console draws only so many characters on one line, and those
further right were cut or missing. What it costs, a few pixels where two
people touch and some of the evening's colours in the windows: see [The
Hover-Tram's crowd is part of the
map](decisions/the-hover-tram-s-crowd-is-part-of-the-map.md).

### The Auditorium's audience

**Where:** Auditorium, map 18.

**It was:** 31 events that only sit and look at the stage.

**It is:** tiles of the map, in a ChipSet of its own, 54,
`sd3_castle_inside_2_18`, and their events are gone.

**Why:** the map used every colour palette there is for characters, and some
people were not drawn. As tiles the audience is always under the characters,
where RPG Maker sorts them by row. It is not seen, because the scene never lets
the player walk; it is the first thing to look at if that changes.

## Added

### The Debug Room

**Where:** map 1000, which the game does not have. Only the build for playing
and testing carries it, and "Begin the Story" lands there; a public one starts
where the game does.

**What it is:** a room with a door to each key point of the game and a person
per companion, who choose the branch the doors apply. What each door sets is
said in the comments of its event.

**Why:** to try a point of the game without playing up to it.

## Changed once, and the game's again

* **Lazer Teeth HQ**, map 11, had its stones' minigame redesigned until
  2026-10-20: the engine caught up, and the game's own map plays well. An empty
  ChipSet, 53, is left in the database, since RPG Maker's player does not open
  a list with holes.
* **Maps 36, 64, 66, 107 and 108** each ended the game where the cartridge
  ended, until what is behind their doors went in, the last on 2026-10-14.
* **Dr. Vago's House**, map 81, and **Escape Lashe City - LV1**, map 49, had a
  message in place of a picture until pictures had room, on 2026-10-01 and
  2026-10-02.
