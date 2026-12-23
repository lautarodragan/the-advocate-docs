# The debug screen opens on START

## What

RPG_RT opens its debug screen —`Scene_Debug`, only in a test play— with
F9, on any frame of the map. A port's debug build —[The debug
build](../internals/the-pause-menu.md#the-debug-build)— opens it **with
START, from the map**, and START does nothing
else there; the pause menu stays on B, where it always was. It is
`dbg_keys` in `runtime/debug_screen.s`, in the-advocate. What the screen
itself does, and how it differs from RPG_RT's, is in [The pause
menu](../internals/the-pause-menu.md#the-debug-screen) and [What the debug
screen does not model](what-the-debug-screen-does-not-model.md).

Until 2026-12-11 it was the pause menu's last row, Debug. taro, playing
The Way, which closes the pause menu and opens a menu of its own on B,
found no way into it (translated):

> That also leaves us an interesting question: how can we open the debug
> menu in games that do not allow access to the normal menu... maybe with
> START?

And then, in English:

> Let’s use START exclusively in debug builds to open de debug menu. The
> normal menu can still be accessed by pressing B. This solves it for both
> games with and without custom menues.

## Why

The console has no F9, and START was the one button nothing read on the
map: RM2k's `KeyInputProc` reaches B, A, the arrows and Shift, which is
Select, X is A's autofire, L and R the hero's speed, and Select may also be
phasing —[Phasing is a
toggle on Select](phasing-is-a-toggle-on-select.md)—. So no game loses a
key it could read. A row of the pause menu depended on the game letting the
menu open, which `ChangeMainMenuAccess` and a game's own menu take away; a
button on the map does not.

The pause menu lost the row: one way in is enough, and the menu of a
debugging cartridge is now the same as a clean delivery's, without the two
seeks of the `.msu` each time it was drawn —[the `.msu`
file](../internals/the-msu-file.md#the-debug-screen)—.

## When it opens

START notes the request, and the screen opens on the first frame **the
hero is between two steps**, as the pause menu waits for the step to end,
so the map comes back with him on a cell. Like RPG_RT's F9 —easyrpg's
`Scene_Map::UpdateSceneCalling`—, and unlike the pause menu:

* **whatever the menu's permission**;
* **over a move route**, the hero's included —Sunset over Imdahl walks him
  on one that never ends—;
* **over a page running**: the map comes back as it does from a custom
  menu a page opened, with `big_back_far`.

It does not open, and the request is dropped:

* **with a box up or being composed**: the screen's text layer is the
  box's. RPG_RT opens it over a message too;
* **over a big picture**: the map would come back under it, as the pause
  menu's would;
* **without the MSU-1, or with another build's `.msu`**: the screen's
  font and names travel only there.

## How to reproduce it

In the test game's `debug` cartridge, at the camp, map 33, the night
watch closes the menu: B does nothing and START opens the screen.
`test_start_opens_it_where_the_menu_is_closed`, in the test game's
`tests/test_debug_screen.py` in the-advocate, does it on both cores; the
ports' `tests/test_debug_screen_room.py` opens it with START on the first
map of every port. See [the
task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-debug-screen-cannot-be-opened-where-the-menu-is-closed.md).
