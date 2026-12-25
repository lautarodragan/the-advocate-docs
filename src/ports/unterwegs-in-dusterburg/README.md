# Unterwegs in Düsterburg

The English translation, 1.3, of a long RPG Maker 2000 game: 356 maps, by far
the most of any port. It is **not finished**: what it took to get here is in
the [survey of 2026-12-15](../../research/2026-12-15-unterwegs-in-dusterburg.md),
and what is left, in the tasks named
`unterwegs-in-dusterburg-…`. The MSU-1 is required, taro's choice: the game is
several times what the cartridge holds.

What the port changes in the game's own data, and why: [What the port
changes](changes.md).

## Known issues

What playing the port shows today that the original does not:

* **The game ends early.** The cartridge holds 231 of its 356 maps: the ones
  numbered below 240, but for eight that have no room in the video memory; a door to one that is not there shows a box that says so. Task:
  [`unterwegs-in-dusterburg-the-game-does-not-fit-the-cartridge`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-the-game-does-not-fit-the-cartridge.md).
* **The intro's first scene shows the three heroes and not the vampire behind
  them**, and as they slide down they come round at the top. Task:
  [`unterwegs-in-dusterburg-the-first-scene-shows-the-heroes-and-not-the-vampire`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-the-first-scene-shows-the-heroes-and-not-the-vampire.md).
* **On the credits' forest, some trees and part of the hut come in late**: more
  events are in view than there are places for.
* **A grey frame is missing around some speech, when it is at the top.** Task:
  [`a-frame-chosen-by-a-branch-is-the-message-window-only-on-the-last-of-its-sides`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-frame-chosen-by-a-branch-is-the-message-window-only-on-the-last-of-its-sides.md).
