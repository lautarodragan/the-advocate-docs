# The test game

> **A progress page, kept up to date.** Born on 2026-10-15 with the test
> game's skeleton (Calandria), when phase 2 of
> [the research](../research/2026-10-02-the-test-game.md) started. Whoever
> moves a test into the test game, or adds to it what a test needs, updates
> **Where it stands**. The task is
> [`the-test-game-its-skeleton`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-test-game-its-skeleton.md).

The engine's ROM tests —the ones that build a cartridge, run it in an
emulator and compare what it draws— live in A Blurred Line's suite, because
until now there was no other game to run them on: most of them test what
RPG Maker 2000 does, using that game as a stage. That ties the tools to a
game that is not ours to publish, and a tool change is only verified by
running another repository's suite. The test game is a game of our own,
in the-advocate, with free assets, for those tests to come back to.

It is here, under progress and not under internals, because what matters
about it is how far it has got: it grows a test at a time, and each one
that moves out of A Blurred Line changes this page.

## Where it stands

**The skeleton**, 2026-10-15: one map, the hero and one NPC, and its first
tests.

* **The game** is `test-game/` in the-advocate: a Ditto exact dump written
  by hand —liblcf's names, enums by name, defaults left out— and each map's
  tile layers as a **sketch**, a grid of characters with a legend of the
  tiles each one stands for. `rm2k-sketch`, a new tool in `rm2k/`, makes a
  sketch into the dump's `.tiles`; `ditto pack` —`advocate export` since 2026-11-27— makes the RM2k files, which
  open in the editor; and the cartridge is built from them like a port's,
  with the installed tools.
* **The assets** are EasyRPG's RTP, unchanged: the Exterior ChipSet (Jason
  Perry, CC0), the People1 CharSet (VictorSena, CC BY 4.0) and the System
  (andwhyisit, CC BY 4.0). Its `AUTHORS.md` carries each one's line, and a
  test of the tools fails if a picture has none. The System is the RTP's
  because nothing can be drawn in a window without one, and the console's
  limits on it are the converter's to meet: it merges what does not fit and
  says so in the build.
* **The cartridge** is built with no RTP —an empty `--rtp-dir`— and, until
  2026-11-29, without a title screen, and the SoundFont comes in `SOUNDFONT` like for the audio
  tests: once the game has music, its samples go into the cartridge, so it
  has to be a free one.
* **The test**, `test_meadow.py`: the cartridge boots on the meadow, the
  hero walks up to the elder, A starts his page and his message is
  composed; two goldens, the map and the message, in snes9x and in bsnes.
  The harness was a small one of its own and the core driver a copy of A
  Blurred Line's, until the harness's generic part came over on
  2026-11-22: see below.
* **The cases**: until 2026-11-22, `test-game/cases/`, one JSON per test
  page, like a port's, which the harness chose by the case variable before
  the first game frame, the way A Blurred Line's does. Since then they are
  the game's own: see "Playable by hand" below.
* **What moved out of A Blurred Line**: switches past 1023, on 2026-10-15
  —`test_switches_past_1023.py`: a page conditioned on 1100, a
  `ControlSwitches` and a branch on it, and the page not running before
  its switch is on—. In A Blurred Line it needed a fork of its map 348,
  since that game names no switch past 1008, and the cartridge taro plays
  carried it; here the meadow carries the event, invisible. The task is
  [`switches-past-1023-tested-in-the-test-game`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/switches-past-1023-tested-in-the-test-game.md).
* **What was born here, on 2026-10-15**: the faces of the message window
  —`test_faces.py`, the case `faces`: Actor1's face from the RTP on the
  left, on the right and mirrored, kept over a box with no command, changed,
  and cleared; five goldens—. None of the three games that show faces has a
  page that does all of it, and A Blurred Line shows none. The task is
  [`draw-the-faces`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/draw-the-faces.md).
* **And on 2026-10-16, the first picture**: the lantern, map 5, where a
  parallel event lays `Picture/Night` —a near-black mask with a cone of
  light, ours, drawn by a script— over the map at transparency 35, fixed
  to it, the way Desert Nightmare lights its interiors; the project has
  `[graphics] map_pictures`, so it is drawn into the map, its layer above
  included —`test_map_picture.py`, the case `lantern`: in the dark, and
  under the lantern with the camera scrolled; two goldens—. A Blurred
  Line has the knob off, and Sunset Over Imdahl's maps are paintings, so
  the ChipSet side of the rule runs only here. The task is
  [`pictures-that-go-over-the-map-outside-sunset`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/pictures-that-go-over-the-map-outside-sunset.md).
* **And on 2026-11-16, the vblank's budget**: the terrace, map 9, a slab of
  grass in a night sky of ours, `Panorama/Stars`, that scrolls on its own,
  with walkers under a transparent box in the middle of the screen
  —`test_terrace.py`, the case `terrace`—: a stress case of A Blurred
  Line's map 1 that there would have moved the text block and the goldens.
  It asks, on a second cartridge built with the vblank's probe, on which
  line each of the box's lines goes up and that none waits two vblanks;
  on bsnes's accurate PPU with the display-access audit, that nothing
  reaches the screen while it is drawn; and two goldens. The first of the
  engine's timing tests that lives here. The task is
  [`the-test-game-a-transparent-box-over-a-scrolling-panorama`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-test-game-a-transparent-box-over-a-scrolling-panorama.md).
  The same day the scene went on in the rain, which that map has on too:
  an event at the hero's side starts it, strong, when talked to, and four
  boxes more are measured the same way under it, with two goldens more
  —[`the-test-game-s-terrace-in-the-rain`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-test-game-s-terrace-in-the-rain.md)—.

**And on 2026-11-22, the end of phase 2**: the harness's generic part and
the first ten tests. What runs a cartridge in a libretro core and asks it
questions knows no game —the driver and the cores' patches, the cartridge
as the builder answers for it, the tick clock, the goldens at 15 bits,
RPG Maker's rules, the engine's numbers—, and it is one Python package
now, `rm2k_snes_harness` in `rm2k-snes/harness/` of the-advocate, beside
the runtime whose symbols it reads. The test game uses it as it is, and
its stopgap harness and its copy of the driver are gone; A Blurred Line's
harness, and the ports' other games, take it from where `just install`
links it, beside the `bin/` of the tools they run —the checkout the tools
were installed from, like the runtime; until 2026-11-25 they asked
`rm2k-snes-project --harness`— and keep on top of it what is theirs: that game's
title screen, its menus, its battles, its walkthrough. Then ten of its M1
files moved: the variables, `ConditionalBranch`, the labels, the chained
teleports, a door to the same map, the hero's speed, `KeyInputProc`,
`StoreTerrainID`, the action key on the hero's own cell and the tilemap's
window against the camera, with their cases rewritten on this game's maps
and run in snes9x and in bsnes, where that game ran them in snes9x alone.
What their maps gave them is built here: the lookout's dispatcher, a
terrain for each of the showcase's first four tiles, the doors —two rooms
of one map crossed by teleports to itself— and the patchwork, stripes no
two neighbouring rows draw alike. They ask the RAM, not the screen, so no
goldens came with them. The task is
[`the-test-game-takes-the-harness-and-the-first-ten-tests`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-test-game-takes-the-harness-and-the-first-ten-tests.md).

**And the same day, what no test looked at**: `EraseEvent`'s three
runtime paths —the erased event's row hidden and its route let go, its
pages never met, a parallel page cut where it erases its own event— were
checked only by playing Desert Nightmare. The erasure, map 14, has a
statue on the hero's layer and a walking pacer with a parallel page, both
erasing themselves, and `test_erase_event.py` asks the screen whether
they are still drawn —their cells against the same grass three cells
over—, and the RAM whether the hero walks through, whether the pacer
still walks and whether what follows the erase ran; and what A Blurred
Line's test asks of an invisible event —the foreground page goes on, the
other pages do not start, a load of the map brings it back—, with a jump
to the same map that does not. Each path was seen red broken. The task is
[`eraseevent-no-test-looks-at-what-is-seen`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/eraseevent-no-test-looks-at-what-is-seen.md).

**And on the same day, playable by hand**: taro asked for a build where
everything the tests reach can be reached by playing, and then that the
tests play it too —"mocking is a code smell"—. The meadow is the hub: a
signpost, the guide, teleports to every map; a board right below where the
hero starts, the tester, runs every case from `ShowChoice` menus, with the
hero where the harness had them at boot; an item, the Way Home, brings the
hero back from anywhere. The cases moved from `cases/` to `tester/`, and
`hub.toml` says the menus, which `tests/hub.py` writes into the meadow. The
tests boot and walk to the signpost or the board, and keep a shortcut only
where playing cannot get there, which each says on its line. `just
deliver` leaves the build for taro. The hub is on the meadow and not on a
map of its own because the converter puts test pages on the map the
cartridge boots on, and half the cases run against the meadow's events.
The task is
[`the-test-game-playable-by-hand`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-test-game-playable-by-hand.md).

**And on the same day, a battle animation's flash**: in A Blurred Line
the rock that hits the Lazer Teeth's computer flashed Talan, because the
computer was drawn into the background and its flash fell on the hero's
palette. The anvil, map 15, has two still events drawn with a ChipSet
tile —a crate that would be drawn into the background and a slab that
would be baked into the layer above, if nothing flashed them— and a
battle animation that only flashes, played by the crate on
itself and on the slab by a lever; `test_animation_flash.py` asks the
screen that each flashes and the hero does not. The task is
[`abl-the-rock-s-hit-flashes-talan-instead-of-the-computer`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/abl-the-rock-s-hit-flashes-talan-instead-of-the-computer.md).

**And on 2026-11-27, the maps as `.tiles` and no sketch**: the forest,
map 17, 30x22 of 2x2 trees, a pond and a path, was written straight as
Ditto's `.tiles`, the numbers computed by a throwaway script from a plan
of the cells. What it showed is that the hard part of a map is not its
format but its autotiles, each cell's variant chosen from its eight
neighbours, and a sketch's legend never chose them. So the other sixteen
maps' sketches became the `.tiles` `rm2k-sketch` made of them, byte for
byte, each under the comment that says what its map is for, and the tool
went. A command that recalculates the autotiles of a `.tiles` is
[`advocate-reset-autotiles`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/advocate-reset-autotiles.md);
this one is
[`rm2k-sketch-becomes-a-library`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/rm2k-sketch-becomes-a-library.md).
And the same day Ditto's binary went: `just game` writes the RM2k files
with `advocate export` and brings them back into `build/data/` with
`advocate import`, which checks the round trip itself, as a port's `just
dump` does
—[`ditto-becomes-advocate-import`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ditto-becomes-advocate-import.md)—.

**And on 2026-11-29, the heaviest vblank**: the grove, map 43, a pond of
animated water under a canopy of crowns, where six boxes without their
window go over the crowns, carried in the window's cells, under a sepia
tint —`test_grove.py`, the case `grove`—. It is A Blurred Line's memory,
whose window writes ran past the vblank on the console on 2026-11-15, made
here: built against the runtime from before that fix, its test goes red,
the writes ending on the screen's first lines, so A Blurred Line's
`test-vblank` cartridge and its two tests, the vblank's budget and the
window's ceiling, came here with it. And it is the first box over the
layer above in the test game: until then a colour typed in a common event
kept every cartridge from carrying it
—[`the-test-game-s-vblank-probe-as-heavy-as-abl-s-memory`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-test-game-s-vblank-probe-as-heavy-as-abl-s-memory.md)—.

**And on 2026-11-29, the title and saving**, moved from A Blurred Line's
suite: the cartridge that gets played has its title now, and its picture,
a dusk of ours drawn by a script so that no two of its tiles are alike,
does not fit the console's 8-bit title, so the 4bpp path is the game's
own and A Blurred Line's `test-title-4bpp` cartridge went. The tests start
with "New Game" and load with "Continue". The camp, map 33, has a save
point and two campers with faces who join the party; with them came a
Game Over picture, a custom menu of the engine —the camp's journal— and
the party emptied by `ChangePartyMembers`, which A Blurred Line tested on
a cartridge of its own. The task is
[`the-move-menu-shop-title-and-saving`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-move-menu-shop-title-and-saving.md).

Of the seven assumptions about A Blurred Line the research found in the
tools when it first wrote a game from scratch, four are gone —a debug map
the project had to carry, a single-map game not building, a fallback
backdrop that had to exist, a System with too many colours for the
window—; one is still there —the cartridge has to be called `release`—,
and two were not measured again, because the way the game is built does
not reach them. The task says which.

**And on 2026-11-29, the music** (Cardón), with the move of A Blurred
Line's test cartridges: the bandstand, map 41, with its theme at 80, a
fiddler, a singer and a ledger, and its lawn, shed and hall —42, 44 and
45—, each a way a map's music goes. The game's first music is Vivaldi's,
the [Mutopia Project](https://www.mutopiaproject.org)'s public domain
sequences —one of them with its instruments changed, so that no two themes
share a sample— and its first sounds EasyRPG's RTP's. A Blurred Line's map
song, volume and tempo, fade and package tests moved there, and its
`test-msu` pair became the test game's. Moving the fade test found a bug
A Blurred Line's title hid: a game booting into a silent map played its
sound effects mute until the first song. The task is
[`the-move-music-and-the-msu-pair`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-move-music-and-the-msu-pair.md).

**And on 2026-11-30, the MSU-1 tracks** (Hurón), with A Blurred Line's
test pages: the test game's `release` builds with its MSU-1 tracks,
rendered from its own public domain MIDIs with the same free SoundFont,
so nothing third party goes into them. A track's fade, its volume, the
same song asked twice and its loop are listened to on the meadow and the
bandstand, and the `.msu`'s sound effects on the yard and on the kiosk,
map 55, a silent room with a jukebox and a speaker. The task is
[`the-pages-the-msu-kiosk`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-pages-the-msu-kiosk.md).

**And on 2026-11-30, the step into the gaps** (Cardón): the last of A
Blurred Line's package cases but the title's, a song from no package that
does not fit with the map's even in an empty ARAM, uploaded into the gaps
beside what is up without moving it. It needs a song that weighs between
two sizes the SoundFont decides, so the shed got a flautist whose theme,
a fourth of Vivaldi's with its instruments changed, is tuned to land
there with FluidR3_GM; out of them the test says the case looks at
nothing instead of passing. The task is
[`abl-s-step-to-3-becomes-a-test-game-case`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/abl-s-step-to-3-becomes-a-test-game-case.md).

**And on 2026-11-30, the parallels' sounds and the parallel common
events** (Hurón), from A Blurred Line's maps no playthrough reaches: the
belfry, map 62, whose bell rings again before its last ring dies out and
whose messenger sends an errand that turns its own switch off between two
messages; the street, map 63, fourteen doors each with a parallel page
that the frame has to hold while the camera scrolls, and a drizzle, a
parallel common event whose chime goes into the street's package because
the guide turns its switch on right before going there; and two pure
parallel common events, one with no switch, that forbid and allow saving.
The task is
[`the-b-twins-sound-and-parallel-commons`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-b-twins-sound-and-parallel-commons.md).

**And on 2026-12-04, the game opens in RPG_RT** (Mulita): its `src/db/`
skips ids, as each group of the move took the numbers handed out to it,
and RPG_RT 2015 stopped on New Game with "Invalid Common Event was
specified". `advocate export` now writes every list of the database in
order and contiguous, each hole the entry RM2k's editor leaves for an
untouched one, so New Game lands on the meadow and every map of the guide
opens but the depot, whose chipset is a manual patch the RM2k files do
not have. The task is
[`the-test-game-does-not-open-in-rpg-rt`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-test-game-does-not-open-in-rpg-rt.md).
**Since 2026-12-12 the depot's ChipSet is the game's too**, its record in
`src/db/` and its image in `ChipSet/`, as the ports' edits went into their
dumps ([A port edits its game in
`data/`](../decisions/a-port-edits-its-game-in-data.md)); that the depot
opens in RPG_RT was not tried.

## What is next

In the order the research gives, each a task of its own:

1. **The rest of the harness**: what A Blurred Line's still keeps that is
   not that game's —its menus and screens, its models of the battle and
   the music, its `Session`'s clock, which the generic one copied—, into
   `rm2k_snes_harness` as the tests that need it move. What stays with A
   Blurred Line is its walkthrough and its places.
2. **The cases**: the rest of `tests/rpgmaker/` in A Blurred Line —phase
   3, the rest of M1— moving over one by one into the test game's
   `tester/`, each offered by the tester's menus and with goldens born anew —and looked at once, since a new
   golden defends whatever the ROM drew that day—.
3. **What the moved tests need**, as they need it: more maps, a title,
   battles —with backdrops and enemies made for it—.
