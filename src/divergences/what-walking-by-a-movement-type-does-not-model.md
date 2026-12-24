# What walking by a movement type does not model

## What

A page whose movement type is random, vertical, horizontal, toward the hero
or away from him —RM2k's `MoveType_random` to `MoveType_away`— walks on its
own since 2026-10-14: the compiler gives it a route of a single command the
ROM repeats, and each time the event has stood still long enough the ROM
decides one step the way `Game_Event::UpdateSelfMovement` does. See
`runtime/walk_by_type.s` and `route::own` in the compiler, in the-advocate,
and [`events.md`](../internals/events.md).

What differs from RM2k:

* **The draws are not RM2k's.** The probabilities are —of ten draws, three
  straight on, two to each side, one back and two standing still; the wait
  after a random step, three to six fifths of a step's—, but they come from
  a xorshift of the walkers' own, seeded at reset, and not from RM2k's
  generator: a random walk is random, not the same walk. Its own and not
  the map's, which is `ControlVars`'s, so that a page's random numbers do
  not depend on how many walkers the map has.
* **"On screen" is the console's screen.** Toward and away look at the
  hero only while the event is on screen or within two cells of it, and off
  it they walk at random. The screen is 256 by 224 and not RM2k's 320 by
  240, so the same walker gives up on the hero a little closer.
* **The first step after the page arrives** comes after a turn's wait, as
  in a page's own route, and not after a step's.
* **The pause of a random walker** stands still a random part of a freshly
  drawn wait, not of the one left by its last step: the same distribution.
* **Frequency 1 waits 255 frames after a step**, not 256: the
  ROM's wait is a byte. So does a page's own route that goes down to 1,
  since 2026-12-23; a `MoveEvent` that does is still rejected. A page that
  walks by a type at 1 —Sunset over Imdahl's ravens— walks a frame early
  rather than stand still. Its random waits, three to six fifths of that,
  are held at 255 too.
* **Twelve route slots, and four kept for forced routes.** A walker by type
  takes one of the ROM's twelve route slots, which are also those of the
  pages' own routes and of `MoveEvent`. It only takes one while at least
  four others are free —the page that sends the most events walking at once
  in ABL moves four—, so on a map with more walkers than eight the rest
  stand at their cell. The four can go one by one: a forced route's slot,
  once the route ends, may be a walker's next. Since 2026-12-23 a walker
  gives its slot to a route that finds none —one out of sight first, and one
  between two steps before one in the middle of a step, which ends it at
  once— and stands where it is until it finds another. Before, the route was
  lost: in The Longing Ribbon's cave, map 31, the bats had all twelve and the
  chest the story needs never fell. An own route that is not by a type
  gives its slot to nobody, unless it is the one below. See
  [Finished routes give up their slot](finished-routes-give-up-their-slot.md).
* **On such a map, the ones in sight walk.** The eight go to the first
  eight walkers in the map's order when it loads, wherever they are. Since
  2026-12-07, while all eight are taken, the ROM looks at a few events a
  frame, in turns, and a walker in sight —on screen or within two cells of
  it— with no slot takes one: a slot whose route ended first, and if none,
  that of a walker out of sight that stands between two steps; since
  2026-12-19, if they are all in the middle of one, the first of them
  stands for a frame when its step ends, which at frequency 8 it never did.
  The one out
  of sight stays where it was, facing where it faced, until it comes into
  sight and takes a slot back. RM2k walks them all, so a walker met again
  is found where it was left, not where its walk would have taken it. More
  than eight in sight at once still leaves the rest standing. See
  `walk_rotate` in `runtime/walk_by_type.s`, in the-advocate.
* **A route that stays on its cell lends its slot as a walker's.** Since
  2026-12-24, a page's own route that repeats and only turns, waits and
  changes graphic —a flower that opens and closes, a dancer in place— gives
  its slot to one in sight and to a forced route, and starts from its first
  command when its event gets another. It takes any of the twelve that is
  free. With more than twelve in sight the rest stand still, where RM2k moves
  them all. See `route::lends` in `rm2k-snes-events`.
* **Routes in step go all or none.** Of those same routes, the ones with the
  same commands at the same frequency turn on the same frame. If more than
  twelve are on one screen none is walked, and the build says so
  (`own-route-out-of-step`): The Longing Ribbon's map 103 draws two dancers
  with forty events, and a third of them dancing would be a figure cut in
  two. They stand still. See `route::out_of_step`.
* **A walker that takes a slot goes at its page's speed.** The speed a forced
  route left is the slot's, and goes with it. RM2k keeps it until the next
  page, as the console does for who keeps its slot.

## Measured

In A Blurred Line `release` carries pacers only: Marcy in the mayor's house
(70), the cook in the deli (73), the one in Yun Town (67) and two in Sector
34 (38). Against the original with Wine, Marcy goes from one end of her row
to the other and back in about two and a half seconds; the port takes 166
frames, the same. Until 2026-11-30 A Blurred Line's
`tests/abl/test_walkers.py` walked the pacers and the stop while a page
runs; it left with the maps no playthrough reaches, and no test looks at
either today. The test game's `test_flight.py`, in the-advocate, looks at
the walkers in sight taking a slot, and the ports' `tests/test_walkers.py`
walks The Book of Three's random animals and Vampires Dawn's figures that
flee.

The maps that have more walkers than slots: Tasgarde Mainframe in ABL
(285), which the cartridge does not carry, with 27 skeletons that run at
the hero; and nine of Vampires Dawn, up to 56 on Limm (141). Until
2026-12-07 the ones that found no slot stood still in sight too: on
Shannar Hinrichtung (57) the nine villagers that flee from Asgar once he
is found out, behind eighteen vampires and four animals far from the
square. The test game's flight (map 72, `tests/test_flight.py`) has three
that flee in sight behind ten wanderers out of it.

## When it stops being enough

When more than eight walkers are in sight at once: the window of the
screen holds up to fourteen of them on some of Vampires Dawn's maps
—Shannar, Limm, Shannar Hinrichtung—, and the ones past eight stand until
another walks out of sight or its route ends. And when a scene sends one
of them walking with `MoveEvent` on a map whose slots are all taken: the
route is lost, as always.
