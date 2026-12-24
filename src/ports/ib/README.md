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

* **Mary's portrait is missing from what she says alone in the gallery**,
  after the ending where she takes Ib's place. Task:
  [`ib-the-portraits-common-events-show-are-pictures-that-may-not-fit`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-the-portraits-common-events-show-are-pictures-that-may-not-fit.md).
* **The rose in the corner shows on some rooms and not on others**: it is
  the health, and the menu, on cancel, has it always. Draft:
  [`ib-the-rose-in-the-corner-shows-on-58-maps`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-the-rose-in-the-corner-shows-on-58-maps.md).
* **The yellow door's password has one of its three colours.** Draft:
  [`ib-a-door-s-password-is-told-by-three-colours`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-a-door-s-password-is-told-by-three-colours.md).
* **Mary is in the wrong colours in two scenes** —her dress white in the
  corridor with the doors, her hair white where Garry finds her rose—, **and
  in the ending with her dolls TRASH is not written.** Draft:
  [`ib-mary-changes-colours-in-her-bad-ending`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-mary-changes-colours-in-her-bad-ending.md).
* **On some rooms a character or a picture on the wall is drawn with very few
  colours**, five or six: a face goes flat. The timer's digits take the rest,
  though it is not running. Draft:
  [`ib-a-character-is-drawn-in-five-colours-to-make-room-for-the-timer`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-a-character-is-drawn-in-five-colours-to-make-room-for-the-timer.md).
* **Where the original darkens the room it goes black**, behind "Return to
  title?" for one. Draft:
  [`ib-a-dimmed-map-is-a-black-one`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-a-dimmed-map-is-a-black-one.md).
* **The Ib that walks away in the last hallucination stands still.** Task:
  [`order-34-in-a-page-own-route`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/order-34-in-a-page-own-route.md).
* **The credits' texts change at once**, and do not fade one into the
  other: each screen of theirs is one picture, in the port's data. It stays
  so.

## The game

146 maps, all of them in one cartridge, with nothing left out. 23 songs:
20 MP3s, two WAVs and one MIDI, and one more MP3 the port adds. The MP3s and the WAVs are MSU-1 tracks,
so **without the `.msu` the game is silent but for its one MIDI**,
`puppet`. 279 of its images are in RM2k's `.xyz` format, which `advocate
import` writes into its `data/` as PNG. The download keeps the game in a `Data/`
folder; the port's `.zip` is the same files with the game at its root,
which is where the tools look.

**The console's Select is the game's Shift**, which asks "Return to
title?". The pamphlets' line about it names SELECT, in the port's data. In
the debug build the debug screen can turn Select into
[phasing](../../divergences/phasing-is-a-toggle-on-select.md).

**The storybook's movie is played from the MSU-1**, since 2026-12-23: the
game plays its one video in the Small Room, 86 seconds, and the cartridge
plays it [as any movie](../../internals/movies.md), at 192x160 and thirty
pictures a second —the movie is 4:3, and on the console's wide pixels that
is nearly it—, in the middle of the screen, with its sound as one more
MSU-1 track. **Without the MSU-1 it is skipped**, and the scene goes on:
the door opens all the same. From 2026-12-21 until then the port's data
showed its shots as seventy pictures of the whole screen, in the ROM, with
the sound as a recorded song
([`ib-the-storybook-s-movie`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-the-storybook-s-movie.md));
the movie itself took their place with
[`playmovie-plays-the-movie-from-the-msu`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/playmovie-plays-the-movie-from-the-msu.md).

The start map is the tree's, map 2: the intro's text over black. The
player first walks on map 1, the gallery's reception, which is where the
boot test (the ports' `tests/test_boot.py`) looks for control.
