# Unterwegs in Düsterburg

The English translation, 1.3, of a long RPG Maker 2000 game: 356 maps, by far
the most of any port. It is **not finished**: what it took to get here is in
the [survey of 2026-12-15](../../research/2026-12-15-unterwegs-in-dusterburg.md),
and what is left, in the tasks named
`unterwegs-in-dusterburg-…`. The MSU-1 is required, taro's choice: the game is
several times what the cartridge holds. And it is the one that keeps its
characters' poses in the `.msu` too, read into memory with each map: [The poses,
in WRAM](../../internals/the-msu-file.md#the-poses-in-wram).

What the port changes in the game's own data, and why: [What the port
changes](changes.md).

## Known issues

What playing the port shows today that the original does not:

* **Eleven maps are not there**, of 356: 175, 178, 205, 216, 217, 220, 221, 298,
  312, 313 and 314 have no room in the console's video memory. A door
  to one shows a box that says so. Task:
  [`unterwegs-in-dusterburg-fifteen-maps-do-not-fit-vram`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-fifteen-maps-do-not-fit-vram.md).
* **On Klipping, map 200, the sea is black, most trees are missing and some
  people wear others' colours.** Its ground, which passes what a tilemap entry
  names, leaves the panorama no room, and its 503 events are four times what
  the console's memory holds. The ground itself has some tiles drawn as the
  ones most like them: a door's dark, the foot of the well.
* **The intro's first scene shows the three heroes and not the vampire behind
  them**, and as they slide down they come round at the top. Task:
  [`unterwegs-in-dusterburg-the-first-scene-shows-the-heroes-and-not-the-vampire`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-the-first-scene-shows-the-heroes-and-not-the-vampire.md).
* **On the credits' forest, some trees and part of the hut come in late**: more
  events are in view than there are places for.
* **A grey frame is missing around some speech, when it is at the top.** Task:
  [`a-frame-chosen-by-a-branch-is-the-message-window-only-on-the-last-of-its-sides`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-frame-chosen-by-a-branch-is-the-message-window-only-on-the-last-of-its-sides.md).
