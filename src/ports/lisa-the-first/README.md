# LISA: The First

*LISA: The First*, by Dingaling: a short surreal horror game made with
RPG Maker 2003, in English, with no battles. Measured on 2026-12-15
—[LISA: The First, what porting it would
take](../../research/2026-12-15-lisa-the-first.md)— and brought into the
ports on 2026-12-16, at taro's request, as `lisa-the-first/` in
the-advocate-ports: the second RPG Maker 2003 game, after
[Zounds](../zounds/README.md). Task:
[`ib-and-lisa-the-first-become-ports`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-and-lisa-the-first-become-ports.md).

It can be finished. On 2026-12-23 it was played from New Game to its two
endings —"The End", and the Game Over past the last tape— by the pad and the
maps' own doors, beside EasyRPG Player: the same map, cell, gold and
switches at every milestone. One optional tape has no way back, below. The
walk is `tests/test_lisa_played.py` in the ports, in parts, which skips the
rooms of the spiders; what was compared, in the task
[`frozen-world-and-lisa-played-against-the-original`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/frozen-world-and-lisa-played-against-the-original.md).

## Known issues

What playing the port shows today that the original does not. It is kept
current: whoever fixes one removes its line in the same change. The work
behind each one is a draft or a task in the tasks repository.

* **The Game Over's torrent is loud, slow and starts at once**: the
  original plays it at volume 70 and tempo 150, with three seconds of
  fade-in. Draft:
  [`the-game-over-song-ignores-its-volume-tempo-and-fade-in`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-game-over-song-ignores-its-volume-tempo-and-fade-in.md).
* **Nothing asks "Return to the lobby?"**: the original asks it on
  Shift, and the pad has no Shift: [A wait for a key the pad does not
  have](../../divergences/a-wait-for-a-key-the-pad-does-not-have.md). One
  walks back, **except from the "mart tea time" tape**: its room, map 44,
  has no other way out, and only the console's reset ends it. The tape is
  optional; save before playing it. Draft:
  [`lisa-the-first-the-marty-tape-has-no-way-out-without-shift`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/lisa-the-first-the-marty-tape-has-no-way-out-without-shift.md).
* **In the spiders' rooms, some spiders do not walk** when there are more on
  their way than the console keeps routes for. Draft:
  [`own-route-walkers-keep-their-slot-out-of-sight`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/own-route-walkers-keep-their-slot-out-of-sight.md).
* **A spider that crosses the hero while a step of his is under way may not
  bite**: the original's does. Draft:
  [`event-touch-does-not-fire-while-the-hero-is-in-a-step`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/event-touch-does-not-fire-while-the-hero-is-in-a-step.md).
* **The TV of the first house stays on the left in its own room** (map 1):
  in the hall it sounds on the left, as in the original, which moves it to
  the middle as one walks in. Draft:
  [`lisa-s-tv-stays-on-the-left-in-its-own-room`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/lisa-s-tv-stays-on-the-left-in-its-own-room.md).

## The game

45 maps, all of them in one cartridge, with nothing left out; every map
page compiles. 21 songs are played, all recordings: 13 MP3s only, five
an MP3 and a WAV of the same length, and three short WAV loops used as
ambience; the 141 MIDIs it carries are RPG Maker 2003's RTP, copied in
and never played. Only the MSU-1 plays a recording, so [the game requires
it](decisions/the-msu-1-is-required-for-the-music.md): without the `.msu`
it shows a screen that asks for it and does not start. The game carries everything it uses
(`FullPackageFlag=1`), so no RTP is read. Its RPG Maker 2003 battle data
is the editor's template and no event starts a battle: what 2003 reaches
outside battle is the menu's commands and the experience curve.

It came as a `.rar`, which the tools do not read: the port's `.zip` is its
folder zipped, every file as it came. The start map is the System's,
Marty's House, map 1, where the player walks from the first frame; the
boot test (the ports' `tests/test_boot.py`) looks for control there.
