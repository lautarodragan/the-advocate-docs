# Where Shannar and Asgars Schloss spend their frames (2026-12-06)

> **Measured on 2026-12-06** by Cardón, on Vampires Dawn's `release`
> built from the-advocate-ports `bbfb62b3` with the tools of the-advocate
> `ecc54b43`, with `decorative_events = false` so that the setting's own
> cost does not mix in; one experiment adds a one-line change to the event
> compiler on top of that commit, never to be merged. It is a snapshot: the
> numbers are from that day and this file is not updated. How they were
> obtained is at the end, in "How it was measured". The task is
> [`vampires-dawn-klennar-and-asgars-schloss-lag`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-klennar-and-asgars-schloss-lag.md).

taro saw two places run slowly: Shannar, map 15, the town Asgar walks
into after the intro, and the garden of Asgars Schloss, map 28, while it
rains. Klennar, maps 6 and 9, which the task was first named after, barely
lags. This page says where each frame goes there, routine by routine.

## Summary

* **The lag is a step, not a slope.** A tick of the main loop has one
  frame; one whose work is 1.01 frames costs two, the whole second one
  waiting for the vblank. So a map runs at full speed, at half or at a
  third, and a cut is worth what it takes off **the ticks that pass a
  frame**, not on average.
* **Asgars Schloss in the rain is common event 14, `Regen`.** With switch
  34 on and variable 5 outside 1–4 —56 of the 60 values it draws every
  game hour— it runs to its end every frame and writes a random number to
  variable 7, which asks for a refresh of the map's pages every frame. A
  refresh costs **1.34–1.39 frames on map 28** and 1.28 on Shannar, so
  the map goes from 1.00 frames per tick to 2.91. No page condition of the
  game looks at variable 7: easyrpg does not refresh for it at all, and
  our common events ask for a refresh on every variable write because they
  are compiled without a map. **With that write not asking for it, map 28
  in Regen's state runs at 1.00 frames per tick**, measured.
* **The refresh itself does more than RM2k's** on a big map: it re-hides,
  one linear search each, rows that were already hidden (0.34–0.37 frames
  on 28); it walks every page and every event even when a handful can
  change; and on Shannar every villager left without a walking slot asks
  for one again on every refresh (0.29).
* **Shannar is slow on its own**, without Regen: 1.32 frames of work per
  tick near its center, every tick past one frame, so **2.0 frames per
  tick**. It is 47 villagers walking at random —8 get a slot and walk—
  and some 100 rows: drawing them costs 0.78 frames (`build_oam`),
  walking them 0.38 (`move_events`). No single routine is the cause; the
  largest cuts are the wrap fold that runs on a map that does not loop
  (0.15) and the step decision, two linear passes over the rows per step
  (0.18). It needs about 0.35 frames off to run at full speed.
* **Strong rain on 28** —75 drops, which the game uses when variable 5 is
  3— costs 0.44 frames: 1.08 frames of work, 1.95 frames per tick. The
  weak rain Regen sets is 15 drops and 0.09 frames, and does not lag on
  its own. The panorama costs 0.013–0.015 frames: it is not to blame, as
  taro suspected.

## The numbers

300 ticks per case on Mesen2's core, the hero standing still unless said.
"Work" is the lines of a tick outside `wait_vblank` and outside the pump
at its end (see "How it was measured"), in frames.

| where | frames per tick | work, mean | work, p90 | ticks past a frame |
|---|---|---|---|---|
| 28, no rain | 1.00 | 0.63 | 0.67 | 0 of 299 |
| 28, Regen's weak rain alone (15 drops) | 1.00 | 0.72 | 0.76 | 0 |
| 28, raining, Regen waiting (variable 5 = 1) | 1.02 | 0.73 | 0.76 | 3 |
| 28, strong rain (75 drops), no Regen | 1.95 | 1.08 | 1.15 | 286 |
| 28, Regen's heavy state | 2.91 | 2.17 | 2.27 | 286 |
| 28, a refresh asked on every tick | 2.99 | 2.04 | 2.08 | 299 |
| 28, Regen's heavy state, variable 7 not refreshing | **1.00** | 0.81 | 0.85 | 0 |
| 15 at (17,10), no rain | 2.01 | 1.32 | 1.58 | 299 |
| 15 at (41,31), no rain | 1.38 | 1.01 | 1.28 | 112 |
| 15 at (17,10), raining, Regen waiting | 2.02 | 1.22 | 1.40 | 299 |
| 15 at (17,10), Regen's heavy state | 2.99 | 2.55 | 2.79 | 299 |
| 15 at (17,10), a refresh on every tick | 3.05 | 2.60 | 2.87 | 299 |
| 15 at (17,10), Regen's heavy state, variable 7 not refreshing | 2.01 | 1.30 | 1.45 | 299 |
| 150 at (17,10), no rain | 2.01 | 1.29 | 1.55 | 299 |

Walking does not change the picture: on 15 and 150, walking back and
forth across the town, 1.87–1.92 frames per tick, and 1.00 on 28;
scrolling the map costs 0.01–0.03.

Klennar, for comparison, in Regen's heavy state: map 6 at 1.96 frames
per tick and map 9 at 1.53 (1.95–1.97 and 1.06–1.23 measured before on
snes9x and bsnes); with variable 7 not refreshing, 1.20 and 1.19. On map
6 a parallel page, `EV0003`, sets medium rain every frame and Regen sets
weak rain every frame, so the weather changes twice a frame and
`weather_set` starts the rain over each time (0.075 frames).

## The refresh, routine by routine

Inclusive frames per refresh, with a refresh asked on every tick and
nothing else running:

| | map 28 (328 events, 385 pages) | map 15 (104 events, 128 pages) |
|---|---|---|
| the whole refresh, `page_routes` | 1.40 | 1.28 |
| `pick_pages`: which page wins | 0.67 | 0.48 |
| — its walk over every page, `pick_with_filter`'s own | 0.33 | 0.26 |
| — `read_page_head`, the 14 bytes a page's conditions need | 0.26 (89 calls) | 0.22 (78) |
| — `conditions_ok` | 0.14 (67) | 0.09 (49) |
| `apply_pages`: each event with its page | 0.73 | 0.79 |
| — its walk over every event, its own | 0.19 | 0.20 |
| — `hide_npc` of rows already hidden | 0.37 (10 calls) | 0.11 (2) |
| — `read_page`, the whole page, changed or not | 0.12 (22) | 0.16 (29) |
| — `walk_may_take`, a walker asking for a slot | — | 0.15 (21) |
| — `event_slot`, which slot an event has | 0.01 (19) | 0.14 (29) |

**What RM2k does** —`Game_Map::Refresh` in easyrpg-player—: for each
event, `Game_Event::RefreshPage` walks its pages **from the last** and
stops at the first whose conditions hold; if it is the page it already
had, it returns. That is one conditions check per page in the worst case
and nothing else for an event that did not change. Ours is the same
idea in two passes —pick, then apply—, and its cost is spread:

* **Most of it is the 65816 walking every page and every event**: about a
  line per event on map 28. The pick already skips, by one byte, the pages
  of events that have neither their own route nor a graphic that follows
  the page nor an autostart; it still steps over all 385 to find the 89.
  The apply steps over all 328 events to find the 22 with a winner.
* **Where it does more than RM2k**:
  * an event whose page draws something and that has no page now, or that
    was erased, is hidden again **on every refresh**, and hiding looks for
    its row with `event_npc`, a linear search over the rows: 9.5 lines
    each on 28. RM2k does nothing for an event whose page did not change.
  * an event whose page did not change still has its whole page read
    (`read_page`, 24 bytes) and its slot looked for.
  * a villager walking by a type that did not get a slot asks for one
    again on every refresh (`walk_may_take` counts the free slots over
    the whole table), and then looks for its own (`event_slot`): on
    Shannar, 21 such calls a refresh.
* **And it is asked for more often than RM2k's**: easyrpg's
  `SetNeedRefreshForVarChange` asks the loaded map's cache, which holds
  the variables its page conditions look at, and only a write to one of
  those refreshes. The converter does the same for a map's pages, but a
  common event is compiled without a map (`refresh` in
  `rm2k-snes/events/src/compile.rs` in the-advocate), so every variable
  write in a common event asks for it. That is Regen's variable 7.

`group_refresh`, the posed groups', and `compar_owe` cost under 0.01.

## Shannar on its own

Inclusive frames per tick at (17,10), no rain, no Regen:

| | frames |
|---|---|
| `build_oam`, drawing | 0.78 |
| — `place_npc`, 55 rows placed | 0.43 |
| —— `cache_want`, the slot cache for the villagers' poses (33 calls) | 0.14 |
| —— `emit_object` (34 calls) | 0.13 |
| — `build_oam`'s own walk over the rows | 0.21 |
| — `wrap_fold_x` and `wrap_fold_y`, on a map that does not loop (159 calls) | 0.15 |
| `move_events`, walking | 0.38 |
| — `ev_route_frame`, the 8 walkers | 0.23 |
| —— `cell_allowed`, deciding a step (1.1 a tick, 43 lines each) | 0.18 |
| ——— `pass_with_event`, twice per step, over the rows | 0.10 |
| ——— `cell_blocked` | 0.06 |
| —— `refresh_npc` | 0.12 |
| `map_events` (the common parallels) | 0.05 |
| `flush_video` | 0.04 |

The wrap fold is the one cost with nothing behind it: `wrap_fold_x` and
`wrap_fold_y` are called for every row and look at `WRAP_ON` inside, so a
map that does not loop pays the long call and the stack for a value that
comes back as it went. The rest is real work: 34 villagers on screen out
of 47.

## Strong rain on 28

`rain_oam` costs 0.32 frames and `rain_tick` 0.12 with 75 drops, about
a line and a half per drop; with Regen's 15 drops, 0.06 and 0.02. Each drop is two objects, and each object pays the
shade, the screen test, the tile, four stores and the high table's two
bits one at a time (`store_high` every fourth). The high-table bits of
a drop are always zero and its two tiles differ only by a row; the
drops' updates are three read-modify-writes of long addresses.
That is where a cut would come from.

## What can be cut

Each cost that can be cut is a task, with its gain and where it breaks:

| cost | gain | task |
|---|---|---|
| a common event's write to a variable no page looks at refreshes the pages | 28 in Regen's state from 2.91 to 1.00 frames per tick, measured | [`a-common-event-s-variable-write-refreshes-pages-no-one-looks-at`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-common-event-s-variable-write-refreshes-pages-no-one-looks-at.md) |
| the refresh walks every page to choose | part of 0.48–0.67 a refresh | [`a-refresh-costs-frames-on-maps-of-many-pages`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-refresh-costs-frames-on-maps-of-many-pages.md), already a task |
| the refresh hides again rows already hidden | up to 0.34–0.37 a refresh on 28, 0.10 on 15 | [`a-refresh-hides-again-rows-that-are-already-hidden`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-refresh-hides-again-rows-that-are-already-hidden.md) |
| walkers without a slot ask for one on every refresh | up to 0.29 a refresh on 15 and 150 | [`walkers-without-a-slot-ask-for-one-on-every-refresh`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/walkers-without-a-slot-ask-for-one-on-every-refresh.md) |
| the wrap fold on maps that do not loop | about 0.12 a tick on 15, 0.08 on 28 | [`the-wrap-fold-runs-on-maps-that-do-not-loop`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-wrap-fold-runs-on-maps-that-do-not-loop.md) |
| a walker's step searches the rows twice | about 0.1 a tick on 15 | [`a-walker-s-step-searches-the-rows-twice`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-walker-s-step-searches-the-rows-twice.md) |
| the rain's line and a half per drop | a third to a half of 0.44 with strong rain | [`the-rain-costs-a-line-and-a-half-per-drop`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-rain-costs-a-line-and-a-half-per-drop.md) |

Asgars Schloss needs the first alone. Shannar needs about 0.35 frames off
its 1.32 to run at full speed, and only the sum of the wrap fold, the
step and a part of the drawing gets there; the drawing's cost —34
villagers on screen, `cache_want` and `emit_object` for each— is real
work, with no single cut found.

## How it was measured

A throwaway script in the scratchpad, not a tool: a sampling profiler on
Mesen2's core —the shim's `mesen2_watch` and `mesen2_hits`, in the tools'
generic harness—. Every byte of the cartridge's five code segments is
watched, so the core notes every instruction with its frame and its
scanline; each scanline that passes between two instructions is charged to
the first one's routine, which is a sample at about 15.7 kHz. A shadow call
stack gives the inclusive times: a `jsr` or `jsl` pushes its target, a
return pops only when it lands right after a call —an `rts` to a pushed
address is a dispatch—, the IRQ and the NMI push and their `rti` pops, and
the stack starts over on every `wait_vblank`.

Each case is a new game passed to its first control, the switches and
variables written, a teleport like a door, 120 ticks to settle and 300
measured. "Regen's heavy state" is switch 34 on and variable 5 at 0;
"Regen waiting", variable 5 at 1. "A refresh on every tick" writes
`refresh` from the harness on every tick, with switch 34 off. The rain
without Regen writes the weather's five bytes as `weather_set` leaves
them. The new game's switches decide which pages are active: Shannar at
the point of the story taro played may have other pages.

The pump: `count_lost` ends every tick with `package_idle_l`, which
streams the package's waiting sound effects from the `.msu` until
`PUMP_LINE` and never past it, so it fills the end of a tick that had
time left and is not counted as work. In Regen's heavy state it is busy
every tick, because Regen plays `Rain1` every frame.

The experiment: the-advocate `ecc54b43` with `refresh` in the event
compiler answering no for variable 7 when there is no map, built the
same way. It is the measured gain of not refreshing for a variable no page
looks at; the fix itself is not that line.

The frames per tick on Mesen2 are not snes9x's or bsnes's: the same
states measured there earlier gave 2.84–2.95 for map 28 in Regen's state
and 1.45–1.50 for the strong rain, against 2.91 and 1.95 here. A state
near the edge of a frame falls on either side depending on the core.
