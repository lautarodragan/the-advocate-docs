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

* **Every line of dialogue blacks out the map**: while a line is up the
  map goes black, the text sits in the System's window, indented for a
  face that is not there, and the frame and the speaker's portrait the
  original draws around it are missing. Draft:
  [`ib-the-dialogue-box-and-its-portraits-are-not-drawn`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-the-dialogue-box-and-its-portraits-are-not-drawn.md).
* **B opens an invisible menu**: the original's menu —a backdrop, the
  portrait, the rose and the items— is not drawn, and the player stands
  frozen until B again. Draft:
  [`ib-its-menu-is-pictures-and-is-not-drawn`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-its-menu-is-pictures-and-is-not-drawn.md).
* **The crayon storybook in the Small Room shuts the player in**: reading
  it plays no movie, and neither answer opens the room's door. Draft:
  [`ib-the-storybook-s-movie`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-the-storybook-s-movie.md).
* **The two word panels never ask for the word**, "Abyss" and
  "Marvelous", so their doors stay shut. Draft:
  [`ib-the-word-panels-ask-for-a-name`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-the-word-panels-ask-for-a-name.md).
* **Rooms and paintings that change keep the old picture** on 34 maps,
  where the original swaps the panorama behind them. Task:
  [`ib-its-panorama-changes-keep-the-map-s-picture`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-its-panorama-changes-keep-the-map-s-picture.md).
* **Nothing returns to the title**: the original's Shift does, and the
  pad has no Shift. Draft:
  [`ib-shift-returns-to-the-title`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-shift-returns-to-the-title.md).

## The game

146 maps, all of them in one cartridge, with nothing left out. 23 songs:
20 MP3s, two WAVs and one MIDI. The MP3s and the WAVs are MSU-1 tracks,
so **without the `.msu` the game is silent but for its one MIDI**,
`puppet`. Its 279 images in RM2k's `.xyz` format, which the tools do not
read, are carried as PNG, converted once with EasyRPG's `xyz2png`, in its
`data/` in place of the `.xyz`. The download keeps the game in a `Data/`
folder; the port's `.zip` is the same files with the game at its root,
which is where the tools look.

The start map is the tree's, map 2: the intro's text over black. The
player first walks on map 1, the gallery's reception, which is where the
boot test (the ports' `tests/test_boot.py`) looks for control.
