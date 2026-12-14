# What the debug screen does not model

## What

The debug screen —see [The pause menu and its
options](../internals/the-pause-menu.md#the-debug-screen)— is RPG_RT
2000's F9 screen, and differs from it in:

* **How it is reached**: START on the map, and not F9, which the console
  does not have —see [The debug screen opens on
  START](the-debug-screen-opens-on-start.md); until 2026-12-11 it was the
  pause menu's last option—. RPG_RT opens it only in a test play; here it
  is in any cartridge built with `[debug] debug_screen`, **and only with
  the MSU-1**: its font and names travel in the `.msu` —see [the `.msu`
  file](../internals/the-msu-file.md#the-debug-screen)—, so without it
  START does nothing.
* **A variable is changed by steps**: left and right by one, L and R by ten.
  RPG_RT opens a number input over the list, a sign and seven digits.
* **A variable is sixteen bits**, as everywhere in the port —see [Variables
  saturate at sixteen bits](variables-saturate-at-16-bits.md)—: a step past
  32767 or -32768 stays there.
* **A variable the cartridge does not keep shows a grey `-`** and does not
  change: the cartridge gives a slot only to the variables a page of its
  maps names, and nothing would read the others. RPG_RT shows every one.
  The same with a switch past the cartridge's table —the highest the game
  names—, which shows a grey `[OFF]`.
* **It is 512 pixels wide**, the console's high-resolution mode, so that
  the names fit, and **with a font of its own**, not the game's: drawn for
  that mode's pixel so a CRT does not blur it away —since 2026-11-01—.
  The windows keep their look but, in that mode, only three colours a
  cell, which a System with more pays. A name is cut only past what the
  list's window holds —none of the nine ports' is—, and a letter the
  screen's font does not have goes as its plain stand-in or a `?`: it
  draws the accented letters of Spanish, German and French.
* **The list takes about half a second** to show after a step that
  changes it whole: the screens' text layer composes it a few rows per
  frame, and the rows composed so far show and the others keep what they
  said until their turn —never blank:
  until 2026-10-20 they went blank, ranges included; see
  [the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-debug-screen-redraws-and-goes-wide.md)—.
  The ranges beside the list are not composed again. RPG_RT redraws it
  at once. And a page flip waits for the text on screen to be whole before
  it starts, because it reads the new page's names from the `.msu`.
* **L and R jump between sections** in the ranges —the switches' first
  page, the variables', the state's—: a game may have many pages of
  each, and left and right flip one at a time. easyrpg-player's
  `Scene_Debug` reads only left and right there —taro's, 2026-12-13, [the
  task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-debug-screen-s-l-and-r-step-ten-ranges-not-a-section.md)—.
* **Its sounds** —RPG_RT's cursor, decision and cancel— are not played.
* **It has one page RPG_RT does not**, the last: switches that force off
  the tint, the timer and the weather the game keeps across maps —see
  [The state's switches](../internals/the-pause-menu.md#the-states-switches)—,
  the PPU's counts, and two actions: `Save now`, which saves wherever the
  game stands, even where it forbids saving —see [Saving from the
  screen](../internals/the-pause-menu.md#saving-from-the-screen)—, and
  `Open menu`, which opens the pause menu even where the game closes it
  —see [The pause menu from the
  screen](../internals/the-pause-menu.md#the-pause-menu-from-the-screen)—.
  easyrpg-player's debug scene has a `Save` and an `Open Menu` too.

## Why

It is a tool for whoever ports a game, not part of the game: what it has to
do is change the state, and do it the way RPG_RT does —the change takes
effect when the map comes back—. A number input is a second screen for what
a few presses do.
