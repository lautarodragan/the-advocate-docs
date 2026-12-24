# The status and the order screens

## What

RPG Maker 2003's pause menu can have Status and Order, and the console's has
them since 2026-12-24, in a 2003 game whose menu does. They are RPG_RT's
`Scene_Status` and `Scene_Order` at 256 pixels by 224, where RPG_RT has 320
by 240. **The status screen shows everything RPG_RT's does but the row**, in
another arrangement:

* **Three windows, not five.** The face and the names on the left, the
  points and the parameters on the right, and the equipment under both, the
  whole width: a piece's name beside its slot's takes more than half the
  screen. RPG_RT has the equipment on the right too, the points and the
  parameters in a window each, and the gold in its own.
* **The level and the gold are beside the face**, where RPG_RT has the
  battle row. There the level is the last line of its window.
* **Each name is on its label's line**, and not on the next one, so it has
  less room: thirteen letters with a font of six pixels, and nine for the
  condition, whose label is the longest. A longer one is cut, and the
  converter says which title or class.
* **The level, HP and SP take their short term** when the long one is blank,
  or does not fit before the numbers.
* **The battle row is not there**, "Frnt" or "Back": the console's battle is
  RPG Maker 2000's, which has none. For the same reason the menu leaves out
  Row, and Wait with it, which are in the task
  [`a-2003-game-s-menu-has-no-row-nor-wait`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-2003-game-s-menu-has-no-row-nor-wait.md).
* **HP and SP stop at 999**, as on the rest of the console's menu, and the
  experience of an actor at the last level is as many dashes as fit where
  its digits go, five or six; RPG_RT's are seven.
* **The title is the database's**, always: `ChangeHeroTitle` does nothing.
  No game with the screen uses it. Draft:
  [`the-status-screen-shows-the-database-s-title-after-changeherotitle`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-status-screen-shows-the-database-s-title-after-changeherotitle.md).

The order screen is RPG_RT's with its windows closer together. Both are over
black, as every screen of the menu, and not over the System's colour.

**A 2000 game can have them too**, which RPG Maker 2000 cannot: it is each
game's to ask, in its project, and none does without asking. Its status
screen has no class, which a 2000 actor does not have. See [Status and Order
in a 2000 game](../internals/the-pause-menu.md#status-and-order-in-a-2000-game).

## Why

The windows of RPG_RT's status screen are 124 and 196 pixels wide. In 256
the equipment's names do not fit beside anything —a slot's name takes 60
pixels and a piece's more than a hundred—, and across the bottom its five
lines take 96 of the 224. What is left on top is seven lines for each side:
the points and the parameters are exactly seven, and the face and four names
with their labels, seven with a name to a line. The level and the gold fill
what the face leaves beside it.

## How it applies

The geometry and the texts are `rm2k-snes/screens/src/status.rs` in
the-advocate, and the screens `runtime/status_screen.s` and
`runtime/order_screen.s`, which only a cartridge with their command carries.
The face is in objects, over the window, and changes in the same vblank as
the text when left or right goes to the next member. The tests are
`test-game/tests/test_status_and_order.py`. The task is
[`a-2003-game-s-menu-leaves-out-status-row-order-and-wait`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-2003-game-s-menu-leaves-out-status-row-order-and-wait.md).
