# LISA: The First

*LISA: The First*, by Dingaling: a short surreal horror game made with
RPG Maker 2003, in English, with no battles. Measured on 2026-12-15
—[LISA: The First, what porting it would
take](../../research/2026-12-15-lisa-the-first.md)— and brought into the
ports on 2026-12-16, at taro's request, as `lisa-the-first/` in
the-advocate-ports: the second RPG Maker 2003 game, after
[Zounds](../zounds/README.md). Task:
[`ib-and-lisa-the-first-become-ports`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-and-lisa-the-first-become-ports.md).

## Known issues

What playing the port shows today that the original does not. It is kept
current: whoever fixes one removes its line in the same change. The work
behind each one is a draft or a task in the tasks repository.

* **Silent without the `.msu`**: every song the game plays is a
  recording, an MP3 or a WAV, which only the MSU-1 plays; the cartridge
  alone has the sounds and no music. Draft:
  [`lisa-the-first-its-music-is-recordings-only`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/lisa-the-first-its-music-is-recordings-only.md).
* **The Game Over's torrent is loud, slow and starts at once**: the
  original plays it at volume 70 and tempo 150, with three seconds of
  fade-in. Draft:
  [`the-game-over-song-ignores-its-volume-tempo-and-fade-in`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-game-over-song-ignores-its-volume-tempo-and-fade-in.md).
* **The black around the rooms is navy** in the house, and white or red
  on the maps tinted so, where the original leaves it black. Task:
  [`a-brightening-tint-lifts-the-black-where-the-map-draws-nothing`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-brightening-tint-lifts-the-black-where-the-map-draws-nothing.md).
* **Bile, map 32, has a black sky** where the original's is red. Task:
  [`a-one-colour-panorama-goes-black-when-the-map-leaves-it-no-tiles`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-one-colour-panorama-goes-black-when-the-map-leaves-it-no-tiles.md).
* **Nothing asks "Return to the lobby?"**: the original asks it on
  Shift, and the pad has no Shift. Ib's draft decides both:
  [`ib-shift-returns-to-the-title`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-shift-returns-to-the-title.md).

## The game

45 maps, all of them in one cartridge, with nothing left out; every map
page compiles. 21 songs are played, all recordings: 13 MP3s only, five
an MP3 and a WAV of the same length, and three short WAV loops used as
ambience; the 141 MIDIs it carries are RPG Maker 2003's RTP, copied in
and never played. The game carries everything it uses
(`FullPackageFlag=1`), so no RTP is read. Its RPG Maker 2003 battle data
is the editor's template and no event starts a battle: what 2003 reaches
outside battle is the menu's commands and the experience curve.

It came as a `.rar`, which the tools do not read: the port's `.zip` is its
folder zipped, every file as it came. The start map is the System's,
Marty's House, map 1, where the player walks from the first frame; the
boot test (the ports' `tests/test_boot.py`) looks for control there.
