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

What keeps the port from being played today. It is kept current: whoever
fixes one removes its line in the same change.

* **It does not build.** Its start map, the black screen where the
  difficulty is chosen, uses a chipset with no graphic, and two more maps
  turn on a panorama with no name; RM2k draws nothing for either, and the
  tools stop. Draft:
  [`an-empty-chipset-or-panorama-name-stops-the-build`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/an-empty-chipset-or-panorama-name-stops-the-build.md).
* **Its opening stops the build too**: its logos are shown at 1% zoom and
  grow from a point, and a picture smaller than a pixel on the console is
  taken as an error. Draft:
  [`a-picture-zoomed-under-a-pixel-stops-the-build`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-picture-zoomed-under-a-pixel-stops-the-build.md).

## The game

53 maps, in English, with 19 MIDI songs and its own System graphic,
`WaySystem`. It ships a `Harmony.dll`. 68 of its images are in RM2k's
`.xyz` format, which the tools do not read: the port carries them as PNG,
converted once with EasyRPG's `xyz2png`, in its `patches/manual/`. Its
biggest map, 47, is 170 by 142 cells with 372 events.

What fits and what compiles, measured with the six maps the two drafts
stop left out, is in the task's log: it is a floor until the game builds
whole.
