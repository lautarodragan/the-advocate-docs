# The Longing Ribbon

*The Longing Ribbon*, by Gibmaker: a horror game of 2005 made with RPG
Maker 2000, in English. Three friends and a dog, lost in a forest, ask for
shelter in a mansion. Measured on 2026-12-15 —[The Longing
Ribbon, what porting it would
take](../../research/2026-12-15-the-longing-ribbon.md)— and brought into the
ports on 2026-12-18, at taro's request, as `the-longing-ribbon/` in
the-advocate-ports. Task:
[`the-longing-ribbon-becomes-a-port`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-longing-ribbon-becomes-a-port.md).

Its `readme.txt` gives no licence, and credits art, music and sounds of
many hands: the game is kept only in the ports repository, which is
private, and nothing of it is in this book.

## Known issues

What playing the port shows today that the original does not. It is kept
current: whoever fixes one removes its line in the same change. The work
behind each one is a draft or a task in the tasks repository.

* **The menus of her techniques do not draw the icon of what each costs**:
  `Rage [2x ]`, where the original has a little drawing before the bracket.
  Draft:
  [`an-icon-in-an-actor-s-name-is-dropped-from-a-message`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/an-icon-in-an-actor-s-name-is-dropped-from-a-message.md).
* **On South Face, with both gates in view, it rains less**: the gates and
  the people leave the drops 24 of the console's 128 objects.
* **In "FARCHIE!", map 103, pieces of the figures are missing**: they are
  made of sixty-seven events, more than the map's sprite slots and, on some
  screens, than the console's objects. Draft:
  [`the-longing-ribbon-s-map-103-figures-miss-pieces`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-longing-ribbon-s-map-103-figures-miss-pieces.md).
* **On some maps somebody is drawn with very few colours**, three or four, as
  on Ib: the big one of map 95. Draft:
  [`ib-a-character-is-drawn-in-five-colours-to-make-room-for-the-timer`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-a-character-is-drawn-in-five-colours-to-make-room-for-the-timer.md).
* **On twenty maps Jeannine, if she gets there in her nightgown or as one of
  her other selves, is in other colours.** Draft:
  [`the-longing-ribbon-some-maps-draw-the-hero-s-looks-in-others-colours`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-longing-ribbon-some-maps-draw-the-hero-s-looks-in-others-colours.md).
* **On some maps a blow has no claw nor blade drawn**, only its flash and its
  sound: the map's characters leave no room for a battle animation. The
  street of the first battle is one.
* **The intro has no title and no credits**: the house comes up dark and
  without the game's name, and the road goes by empty where the original
  puts four cards over it. Later, the
  stairs down, the cliffs of the first wilderness, the last boss' picture
  and "The End" are missing too. Draft:
  [`the-longing-ribbon-its-credits-and-chapter-pictures-are-not-drawn`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-longing-ribbon-its-credits-and-chapter-pictures-are-not-drawn.md).
* **The credits after the end are black**: the last scene scrolls them up for
  a minute, and only their music is there; then the title comes back, as in
  the original. Draft:
  [`the-longing-ribbon-the-end-has-no-credits`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-longing-ribbon-the-end-has-no-credits.md).
* **The paintings have no caption, and stand on black**: the original shows
  each one over the map, with its title and its painter below. In the port
  the map goes while it is up, and the text is not seen. Draft:
  [`a-message-over-a-zoomed-picture-is-not-seen`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-message-over-a-zoomed-picture-is-not-seen.md).
* **Ground, trees and roofs repeat** where a map has more distinct tiles
  than the console's video memory holds: the house's fronts, the
  wildernesses, the first floor. It is the reduction every port has; see
  [Maps](../../internals/maps.md).

## The game

112 maps, all of them in one cartridge, with nothing left out. It never
enters RPG Maker's battle and never opens its menu: its battles are common
events over the map, after Chrono Trigger's, and B opens a menu of its own,
whose "End Game", answered "No" three times on the same cell, lets the player
skip the battles in the original.

Its 32 songs are WAVs, loops of 0.6 to 79 seconds, and 14 are ambience
—the one MIDI it names is the RTP's `GameOver3`—: only the MSU-1 plays them,
so [the game requires
it](decisions/the-msu-1-is-required-for-the-music-and-the-room.md).

The start map is the System's, 43, which shows nothing and plays the intro
from map to map. The player first walks on map 17, by the crashed car, until
a timer calls the friends back, and then up the drive, map 9. The boot test
(the ports' `tests/test_boot.py`) looks for control at the first, and
`tests/test_longing_ribbon.py` goes on to the second.
