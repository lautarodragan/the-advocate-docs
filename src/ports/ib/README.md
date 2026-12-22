# Ib

*Ib* 1.07, by kouri, in vgperson's English translation: a horror and
puzzle game made with RPG Maker 2000 VALUE!, with no battles. Measured on
2026-12-15 —[Ib: what porting it would
take](../../research/2026-12-15-ib.md)— and brought into the ports on
2026-12-16, at taro's request, as `ib/` in the-advocate-ports. Task:
[`ib-and-lisa-the-first-become-ports`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-and-lisa-the-first-become-ports.md).

Its manual asks not to reprint or misappropriate any of the game's
material: the game is kept only in the ports repository, which is
private, and nothing of it is in this book.

## Known issues

What playing the port shows today that the original does not. It is kept
current: whoever fixes one removes its line in the same change. The work
behind each one is a draft or a task in the tasks repository.

* **The speaker's portrait is missing from most dialogue**: the box is the
  game's own, since 2026-12-19, and the portrait beside it shows only on
  the maps with room for it. On map 1 the portraits are faces in the
  System's window, an edit of the port's. Task:
  [`a-message-s-pictures-drawn-over-the-map`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-message-s-pictures-drawn-over-the-map.md).
* **The crayon storybook blinks**: its movie is a slideshow here, and each
  change of picture is two to four frames of black. Draft:
  [`a-big-picture-that-replaces-another-blinks`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-big-picture-that-replaces-another-blinks.md).
* **Nothing returns to the title**: the original's Shift does, and the
  pad has no Shift. It stays so: [A wait for a key the pad does not
  have](../../divergences/a-wait-for-a-key-the-pad-does-not-have.md).

## The game

146 maps, all of them in one cartridge, with nothing left out. 23 songs:
20 MP3s, two WAVs and one MIDI, and one more MP3 the port adds. The MP3s and the WAVs are MSU-1 tracks,
so **without the `.msu` the game is silent but for its one MIDI**,
`puppet`. Its 279 images in RM2k's `.xyz` format, which the tools do not
read, are carried as PNG, converted once with EasyRPG's `xyz2png`, in its
`data/` in place of the `.xyz`. The download keeps the game in a `Data/`
folder; the port's `.zip` is the same files with the game at its root,
which is where the tools look.

**The storybook's movie is rebuilt**, since 2026-12-21: the game plays its
one video in the Small Room, 86 seconds of a theater of drawings, and the
console plays none. The port's data shows its shots instead, seventy
pictures of the whole screen, each for as long as it lasts in the movie, and
plays its sound as one more recorded song. The pictures are in the ROM, so
the story is seen without the MSU-1, in silence. Task:
[`ib-the-storybook-s-movie`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-the-storybook-s-movie.md).

The start map is the tree's, map 2: the intro's text over black. The
player first walks on map 1, the gallery's reception, which is where the
boot test (the ports' `tests/test_boot.py`) looks for control.
