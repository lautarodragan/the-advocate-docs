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

## Known issues

What playing the port shows today that the original does not. It is kept
current: whoever fixes one removes its line in the same change. The work
behind each one is a draft or a task in the tasks repository.

* **The mist is missing on ForestRun**: the original lays a translucent
  mist over the dream forest, and the port shows the forest and its sky
  without it. Draft:
  [`the-way-the-mist-on-forestrun-has-no-layer`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-way-the-mist-on-forestrun-has-no-layer.md).
* **The mist is missing on the bridge, E1Map6 to E1Map8**: the original
  lays a pale, tinted mist over the whole map, and the port shows the
  bridge without it. Draft:
  [`the-way-the-mist-on-maps-36-to-38-is-fixed-to-the-map`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-way-the-mist-on-maps-36-to-38-is-fixed-to-the-map.md).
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
* **Bands across E1Map1 while walking**: rows 8 px tall of the river's
  blue cross the grass, or rows of the map show shifted, where the camera
  just uncovered them, and stay until it goes over them again. Seen on
  Mesen2, likely on the console too, not on snes9x: the river's ripples
  fill a vblank with their poses and the panorama's new row goes up after
  it ends. Draft:
  [`a-vblank-s-poses-can-push-a-panorama-strip-past-it`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-vblank-s-poses-can-push-a-panorama-strip-past-it.md).

## Its own files

**The main menu is a choice, not the original's pictures** (2026-12-11).
The game opens its own menu with B —RM2k's cancel, read by common event
134— and builds it of five `ShowPicture`s around the screen, picked with
the arrows. On 52 of its 53 maps their tiles did not fit in the map's
sprites, and the menu opened unseen. The port redoes common event 135,
`CHOICE MAIN MENU`, as RM2k's own `ShowChoice` —"Auras / Notches /
Stats"—, which is the message window and fits on every map; each option
calls the screen its arrow called. Blade Arts and Links are not in it:
in Episode 1 they only beep, their pictures tinted red, and a choice
holds four options. The same on every map, as The Frozen World's B menu,
taro's choice. It lives in `the-way/patches/manual/commonevents/0135.json`
of the-advocate-ports: see [A port's own common events, in the
dump](../../internals/pipeline.md#a-ports-own-common-events-in-the-dump).
The task:
[`the-way-its-main-menu-is-not-drawn-on-52-maps`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-way-its-main-menu-is-not-drawn-on-52-maps.md).
What it would take to draw the original's pictures instead, by giving
them the map's sprites while the menu is open: [Room for a menu of
pictures](../../research/2026-12-11-room-for-a-menu-of-pictures.md).

## The game

53 maps, in English, with 19 MIDI songs and its own System graphic,
`WaySystem`. It ships a `Harmony.dll`. 68 of its images are in RM2k's
`.xyz` format, which the tools do not read: the port carries them as PNG,
converted once with EasyRPG's `xyz2png`, in its `patches/manual/`. Its
biggest map, 47, is 170 by 142 cells with 372 events.

The start map is the tree's, a black screen with no ChipSet graphic where
the difficulty is chosen. The intro after it plays on parallel pages
across ten maps, and the player first walks on E1Map1. The boot test plays
through those maps before it looks for control (`PARALLEL_INTRO` in the
ports' `tests/test_boot.py`).
