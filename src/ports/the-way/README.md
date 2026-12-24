# The Way

*The Way*, Episode 1, by Lun Calsari (Luke Wacholtz): an RPG Maker 2000
freeware game, version 2.0, last updated in 2006. Brought into the ports on
2026-12-10, at taro's request, as `the-way/` in the-advocate-ports, without
MSU-1 tracks of its own. Task:
[`the-way-ported`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-way-ported.md).

Its license, as its installer carries it:

> Redistributions of any form whatsoever must retain the following
> information: All intellectual properties pertaining to the storyline,
> characters, and locations of The Way are the property of Luke Wacholtz.
> The Way is freeware and may be freely distributed.

What the port changes in the game itself is in [What the port
changes](changes.md).

## Known issues

What playing the port shows today that the original does not. It is kept
current: whoever fixes one removes its line in the same change. The work
behind each one is a draft or a task in the tasks repository.

* **The mist is missing on ForestRun**: the original lays a translucent
  mist over the dream forest, and the port shows the forest and its sky
  without it. Draft:
  [`the-way-the-mist-on-forestrun-has-no-layer`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-way-the-mist-on-forestrun-has-no-layer.md).
* **The opening's logo and the title are over black**: "Crestfallen
  Studios" comes up over a black screen where the original's is white,
  and on the intro's hill, when "The Way" comes up, the hill and the sky
  behind it go for a second and a half, and come back when it goes. Both
  are large pictures, which the console draws over black, one at a time.
  Draft:
  [`the-way-the-logo-and-the-title-are-shown-over-black`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-way-the-logo-and-the-title-are-shown-over-black.md).
* **The screens the main menu opens draw nothing**, on every map: the
  sword notches, the auras and the stats are full-screen pictures with
  panels and numbers over them, more than the console holds at once.
  Picking one leaves the map on screen while its keys work, until B. The
  same pictures are missing from the notch item tutorial, the fourth
  chest of E1Map14. Draft:
  [`the-way-its-menu-s-screens-are-not-drawn`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-way-its-menu-s-screens-are-not-drawn.md).
* **The biggest map leaves events out**: E1Map14 has 372 events and the
  console holds 120, so 194 are not there, some of them walls. Draft:
  [`the-way-map-47-leaves-194-events-out`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-way-map-47-leaves-194-events-out.md).

## The game

53 maps, in English, with 19 MIDI songs and its own System graphic,
`WaySystem`. It ships a `Harmony.dll`. 68 of its images are in RM2k's
`.xyz` format, which `advocate import` writes into its `data/` as PNG. Its
biggest map, 47, is 170 by 142 cells with 372 events.

The start map is the tree's, a black screen with no ChipSet graphic where
the difficulty is chosen. The intro after it plays on parallel pages
across ten maps, and the player first walks on E1Map1. The boot test plays
through those maps before it looks for control (`PARALLEL_INTRO` in the
ports' `tests/test_boot.py`).
