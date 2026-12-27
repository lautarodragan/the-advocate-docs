# A full sprite cache makes the furthest wait

## What

RM2k draws every character on screen. The console has a fixed number of
sprite slots in VRAM, and on the maps where not even taking turns fits,
the slots are a cache: whoever comes on screen asks for one (see
[The VRAM split](../internals/vram.md#when-not-even-taking-turns-is-enough-a-slot-cache)).
When more characters are on screen than the cache has slots, some of them
**are not drawn**: they wait, whole, until a slot is theirs. Their events
still run, block and trigger; only the picture is missing.

## Who waits

**The furthest from the hero.** The hero has a slot of its own and never
waits. Among the rest:

* **Distance is Manhattan, in cells**: the sum of the horizontal and the
  vertical distance between the character's position and the hero's, in
  pixels, divided by 16. It is two subtractions and an addition on the
  65816, and on a screen of 16x14 cells it orders the crowd the way the
  eye does well enough; Chebyshev would need a comparison more and ties
  much more often.
* **Ties go to the lower event number**, the one placed first in the
  editor: a rule anyone can redo by reading the map.
* **A slot that several characters draw goes last**: still characters
  showing the same pose, or twins animating together —the fire of a pyre—,
  share one slot, and taking it away hides all of them for one nearer
  character. Such a slot is taken only when every slot is shared.
* **It does not flicker**: a waiting character takes a slot only from one
  at least two cells further away than itself (`CACHE_MARGIN`), and one
  slot changes hands per frame. Two characters at about the same distance
  do not trade places on every step the hero takes.

What it does **not** look at: which characters the running message is
about. Nothing on the console knows which events a message's page names
—a page says "Mayor:" in its text, not by event—, so a character spoken
about but far from the hero still waits.

Until 2026-12-08 whoever `build_oam` reached last waited: the order of the
table, by layer and screen line. On Vampires Dawn's Shannar the doors of a
house, at the top of the screen, came last, and came and went as the hero
walked past; at the execution, the crowd by the scaffold vanished while
the Mayor talked. Tasks:
[`vampires-dawn-a-house-s-doors-come-and-go`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-a-house-s-doors-come-and-go.md),
[`vampires-dawn-the-execution-s-crowd-vanishes-under-a-message`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-the-execution-s-crowd-vanishes-under-a-message.md).

## Measured

On 2026-12-08, on Vampires Dawn:

* **Shannar (map 15), switch 34 on, walking row 10 back and forth**: the
  right door of the blue-roofed house was missing on 68 frames of the
  walk, from 9 to 6 cells away from the hero; with this rule, on none,
  and the one waiting is a villager further off.
* **The execution (map 57)**, sampled every third frame through the whole
  scene: the samples where someone waited two cells or more nearer than
  someone drawn went from 946 of 1170 to 11, the frames a slot was being
  handed over; the characters drawn, from 6.8 to 7.5 on average.
* **Cost**, `just profile` in the ports over 120 ticks: map 57 by the
  scaffold, where the cache is full on every frame, from 1.083 to 1.100
  frames a tick; maps 15 and 150, unchanged. The slots are measured only
  when the answer can change —after a handover, when the hero changes
  cell, and every eighth tick for those that walk—.

## What makes room first

Still events that stand side by side and fit in one object share it, and its
slot: see
[Still events side by side in one slot](../internals/vram.md#still-events-side-by-side-in-one-slot).
Then the layout: a map with a panorama of its own gives it fewer tiles, if they
go to the sprites. And then the still events that are only a drawing are painted
into the ground, for what it costs it: see [Baked decorative
events](baked-decorative-events.md). Each only if the map as a whole shows more.
Nobody waits who would not have, and fewer do.

## How to reproduce it

The test game's map 73, "Throng" in the hub, puts more onlookers on screen
than its cache has slots; `tests/test_throng.py` in the-advocate checks
that the doorkeeper by the hero is drawn, that nobody drawn is two cells
further than someone waiting, and that the same ones stay drawn. In the
ports, `tests/test_vampires_dawn_shannar_doors.py` walks Shannar's row 10.

## While a title borrows its slots

A place title the map's bank has no room for borrows the cache's last
slots while it shows (see [the VRAM
split](../internals/vram.md#a-title-the-bank-has-no-room-for-borrows-the-caches-slots)):
for those seconds the cache has fewer slots, and **more of the furthest
wait**, by the same rule. On Vampires Dawn's map 239 the title of
Klennar takes six of seventeen slots on arrival: the villagers furthest from the
hero are not drawn until it is erased. RM2k draws everyone and the title
too; without this the title was not drawn at all (taro chose it, the (b)
of
[`a-title-the-vram-cannot-hold-is-not-drawn`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-title-the-vram-cannot-hold-is-not-drawn.md)).

## When it stops being enough

A scene whose subject stands far from the hero on a crowded screen: there
the subject waits. And a scene whose camera is not on the hero —panned
away, or the hero hidden—: distance is still measured from the hero's
cell, so the ones drawn are those nearest a point off the picture. At
Vampires Dawn's execution, while the townsfolk shout, a villager at the
foot of the scaffold waits so that one by the houses, three cells nearer
the unseen hero, is drawn. Knowing who a message is about would need the converter
to tag it per page; it is not done.
