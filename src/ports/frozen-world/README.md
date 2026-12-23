# The Frozen World

It can be finished. On 2026-12-23 it was played from New Game to the
credits and back to the title, by the pad and the maps' own doors, beside
EasyRPG Player: the same milestones, but for what chance decides. The heroes
were made stronger than the game's, so how hard its fights are at their own
numbers was not tried, nor was the optional part of Selmina. The walk is
`tests/test_frozen_world_played.py` in the ports, in parts; what was
compared, in the task
[`frozen-world-and-lisa-played-against-the-original`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/frozen-world-and-lisa-played-against-the-original.md).

## Known issues

What playing the port shows today that the original does not. It is kept
current: whoever fixes one removes its line in the same change. The work
behind each one is a draft or a task in the tasks repository, named here
as text.

* **In a fight the music starts after a pause, and most of the battle
  screen's sound effects are silent.** Map 1 ("Battle Screen") is in the
  cartridge since 2026-10-15, but its music does not fit in the sound
  chip's memory: each of its six battle themes is uploaded when the fight
  starts it, with the picture frozen for about a second, and 40 of its 56
  sound effects —`Holy1`, `Flame7`, `Recovery3`… `Buzzer2`— are left out and
  do not play there (the build's `degradations.json`, 2026-12-23). Task:
  [`frozen-world-map-1-audio-package-does-not-fit-in-aram`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/frozen-world-map-1-audio-package-does-not-fit-in-aram.md).
* **In a fight, some plates come out in other colours**: picked in the
  command grid, the Fire plate shows on the battle screen with its flame
  grey instead of orange (seen in an emulator, 2026-10-19), and the build
  says twelve more plates are drawn there with another graphic's colours,
  on the cursor and on the battle's own events. Draft:
  [`frozen-world-plates-in-the-battle-are-drawn-with-other-colours`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/frozen-world-plates-in-the-battle-are-drawn-with-other-colours.md).
* **Part of two screens is off the picture until one walks toward it**: the
  console shows 256 pixels of the original's 320, so the command grid's
  fifth plate and its stamina gauge, and the party's faces in the Use menu,
  are out of sight on arriving. The cursor walks there and the screen
  follows.

## Its own files

**The B menu is a window of the console's own** (2026-12-21). The game
builds it of three `ShowPicture`s, one per lit row, and on some twenty maps
their tiles do not fit in the map's sprites: B opened the menu and nothing
was drawn. The port keeps the game's common event 15, `BringUpMenu`, and
puts a `@window` comment in front of each picture —[ShowWindow: a window in
a picture's place](../../decisions/show-window.md)—: the console draws a
window of the game's System, 112x64 in the middle of the screen, with
"Equip Plates / Item Management / Party Stats" and the System's cursor on
the row, on every map. The event's own key loop, sounds and jumps are the
game's; a variable it did not use, 212, holds the row for the cursor.
RPG_RT skips the comments and shows the pictures, the game's own. What
differs from the picture: the row is marked with the System's cursor, an
arrow in this game, and not with a lit bar, the letters are the console's
font, and the window's background is one colour, as the other windows'
here, and not a gradient. The edit and its why are in the port's
`data/README.md`; the task:
[`frozen-world-the-original-b-menu-with-today-s-tools`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/frozen-world-the-original-b-menu-with-today-s-tools.md).

From 2026-10-19 until then it was RM2k's own `ShowChoice`, the message
window the screen's width
([the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/frozen-world-the-b-menu-is-blind-on-the-maps-without-room.md)),
and before that, for some hours, three pictures the port drew at the
console's resolution, shown unscaled with `[graphics] console_pictures`.

## What it leaves out (2026-10-11)

Two maps, and the project now takes every map of the game:

- **1**: "a page makes the hero flash, and actor 11 is drawn with
  rangedmelee[0], which an NPC of the map also uses. On the console they
  share a palette and both would flash". Since 2026-10-15 it is in: the
  flash became a warning, its code stays in the cartridge, and its audio
  package —six songs and forty-one sound effects— is relieved instead of
  stopping the build (see "Known issues", above).
- **2**: "a stream of map_code is 38179 bytes and 19968 fit in WRAM".
  Since 2026-10-15 it is in: a map whose code does not fit in WRAM keeps
  it in the cartridge.

The cap on the maps (`below`), which the survey set because the sample
directory went past 255, is gone: that limit degrades now. Since later
on 2026-10-11 it builds with its own System, `thunter`: its gradient is
fused where the banks don't hold it —[A window with a gradient is fused
until it fits](../../optimizations/lossy/tiles/a-window-with-a-gradient.md)—.
Since 2026-10-12 `thunter`'s windows are drawn over the average colour of
its gradient —[The windows' background is the project's, by System](../../decisions/the-windows-background-is-the-projects-by-system.md)—, until the runtime draws the gradient, and none of
its screens is fused any more.

## As of 2026-10-10

> Measured again on 2026-10-10 ([Other games, measured again](../../research/2026-10-10-other-games-measured-again.md),
> with the tools of the-advocate `1afe6457` and the ports at `951471f`),
> without fixing anything. What follows the next heading is the snapshot
> of 2026-10-06, kept as it was.

- **The cartridge builds** with A Blurred Line's System; with its own,
  "the window needs 266 tiles of 256", as on 2026-10-06. It starts without
  a title screen: the title doesn't fit in VRAM, and that only warns.
- **It only needs maps 1 and 2 out**: map 2's code is 38,179 bytes and
  19,968 fit in WRAM; map 1 asks for 1.8 MB of code alone, and with the
  others, its hero flash shares a palette with an NPC. The committed
  project still leaves out 69 and 84 too, which build now.
- **Each map**, next to the start map: 153 of 155.
- **The pages that compile**: 3,819 of 3,891 on the maps (3,554 on
  2026-10-05), 88 of 100 common events, 0 of 80 troop pages —each troop's
  default page, with no condition and no command, which RM2k never runs: the
  game has no troop script, and since 2026-12-15 `just culprits` counts them
  as "never run" instead of refused—. What is left:
  messages, `ChangeMapTileset`, `ShowChoice`, and switches past 1,024.

## As of 2026-10-06

> **A snapshot as of 2026-10-06.** What the survey of 2026-10-05 found
> ([Other games: the survey](../../research/2026-10-05-other-games.md),
> measured on `24e0223e` of the-advocate) and what the tasks that followed it
> changed up to 2026-10-06. It doesn't describe the port after that date.

The project is `frozen-world/` in the-advocate-ports, without MSU-1 and
without tests (see [Ports](../README.md)).

## The game

155 maps, in English, with 73 MIDI themes and no `Harmony.dll`. It uses
500 variables and 1,500 switches. No DynRPG, no custom fonts, an RM2k
database.

## What the survey found (2026-10-05)

- **Crutches**: its own System reduced to 12 colors, because it doesn't
  fit the window's palette, in a copy of the game; and no title screen,
  because its title —a photographic picture, 800 unique tiles at 8bpp—
  doesn't fit in VRAM next to the menu.
- **Each map alone**: 151 of the 155 build a cartridge; the window doesn't
  fit in 2, the map's code doesn't fit in WRAM in 1, and `ROUTE_GFX_MAX`
  cuts 1.
- **The cartridge**: starting on map 7, 130 of the 155; out are those with
  id 135 or more, and 1, 2, 69 and 84: with more maps the sample directory
  goes over 255 entries (`SRCN` is one byte).
- **Boot**: of the maps that build alone, 126 of 151 would need more than
  the 44 frames of `BOOT_FRAMES` if they were the starting map.
- **The pages that compile**: 3,554 of 3,891 on the maps, 88 of 100 common
  events, 0 of 80 troop pages. Almost everything that doesn't compile is
  `\N[n]` (an actor's name) in the messages, 696 boxes; also
  `ChangeMapTileset` (8 pages) and `InputNumber` with a variable.
- **Next to the original**: the beginning is the same, frame by frame,
  except for the color of the text (the reduced System); without a title
  screen it goes straight into the wizard's scene. With the survey's four
  recommended fixes, it is one of the three that would have a playable
  cartridge without crutches.

## What changed after it (to 2026-10-06)

- **`\N[n]` in the messages**: the actor's name from the database is baked
  into the text when no `ChangeHeroName` can change it. Rebuilt, Frozen
  World gets past the black screen and shows the DARK WIZARD. (Task
  [`n-n-in-messages`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/n-n-in-messages.md).)
- **The window with more than 15 colors**: Adeleine reduces it, 16 colors
  down to 15, but then the message window asks for 266 tiles of 256, and
  its System has 17 colors in the 8bpp windows of the text screens. (Task
  [`window-with-more-than-15-colors`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/window-with-more-than-15-colors.md).)
- **Choosing another System from the project**: built with the original
  game and `system = "ablskin.png"` (A Blurred Line's System), it starts.
  (Task [`choose-another-system-from-the-project`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/choose-another-system-from-the-project.md).)
- **The title that doesn't fit**: the converter starts without a title
  screen, with a warning, instead of stopping; it builds without
  `--no-title`. (Task [`degrade-instead-of-failing`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/degrade-instead-of-failing.md).)
- **Decorative events as background**: 117 candidates, measured without
  looking at the drawing. (Task [`decorative-events-into-the-background`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/decorative-events-into-the-background.md).)

The tasks named here are in `tasks/testing/` in the-advocate-work.
