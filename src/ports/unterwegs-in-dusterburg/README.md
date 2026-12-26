# Unterwegs in Düsterburg

*Unterwegs in Düsterburg*, by Ingmar Hahnemann, in its English translation,
1.3: a long RPG Maker 2000 game, 356 maps, by far the most of any port. Its
own credits thank *Vampires Dawn*, another of [the ports](../vampires-dawn/README.md),
among the games it took material from. It is **not finished**: what it took to get here is in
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

* **Eight maps are not there**, of 356: 175, 178, 205, 216, 217, 220, 221 and
  298 have no room in the console's video memory. A door
  to one shows a box that says so. Task:
  [`unterwegs-in-dusterburg-fifteen-maps-do-not-fit-vram`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-fifteen-maps-do-not-fit-vram.md).
* **In the towns some trees, a gate and some lit windows are missing**, by day
  and by night. Each has several hundred events, up to four times what the
  console's memory holds, so what is only a drawing is painted into the map, as
  much as goes in: the most repeated first. Some of the ground is drawn with the
  tiles most like its own, and a few people wear others' colours.
* **On Klipping, map 200, the sea is black by day and most trees are missing**:
  its ground leaves neither much room. Task:
  [`klipping-still-misses-most-of-its-trees`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/klipping-still-misses-most-of-its-trees.md).
* **On the credits' forest, a few events still come in late**, and a white stone
  is brown: more events are in view than there are places and palettes for.
* **On the credits, the treetops are cut on the lines of the text** while the
  camera moves. Task:
  [`unterwegs-in-dusterburg-the-credits-trees-are-cut-on-the-lines-of-the-text`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-the-credits-trees-are-cut-on-the-lines-of-the-text.md).
* **A grey frame is missing around some speech, when it is at the top.** Task:
  [`a-frame-chosen-by-a-branch-is-the-message-window-only-on-the-last-of-its-sides`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-frame-chosen-by-a-branch-is-the-message-window-only-on-the-last-of-its-sides.md).
