# What the port changes

What this port changes in *Unterwegs in Düsterburg* itself: its maps, its
events and its images. Where the console shows or does something in another way
than RPG Maker 2000 with the game as it is, is in the
[divergences](../../divergences/README.md), not here.

The list is git's: bringing the game back over `unterwegs-in-dusterburg/data/`
with `just dump` leaves these edits, and nothing else, in the diff. An edit gets
its entry here in the same change.

## Not shown

### The night, the fogs and the rooms' lights

**Where:** 90 maps, most of them in the event named `Nebelwabern`, "swaying
fog".

**It was:** a translucent picture over the whole map for as long as the player
is there, waving or breathing with a loop of `MovePicture`: the blue of the
night over the town and the castle, a fog over the forests, the light of a room
painted for that room alone, the hole of light around a torch.

**It is:** no picture. Their `ShowPicture`, `MovePicture` and `ErasePicture`
are out of the pages; a `MovePicture` that made its page wait leaves a `Wait`
as long, where something else is left in the page. The switches and the sounds
of those events stay.

**Why:** taro's choice. On the console a picture that size is a layer of its
own, which hides the map instead of dimming it: on the first map the player
walks there was only fog. Drawing it into the map's tiles was tried, and it
gives nearly every cell a drawing of its own: 50 maps no longer fitted, against
13. What is lost is the mood, not the game.

![Where the player first walks, in the original under its fog, and in the port](changes/fog.png)

| picture | maps |
|---|---|
| `nacht`, the night | 6, 16, 17, 37, 45 to 55, 79, 80, 85 to 87, 99, 105, 107 to 109, 116, 122 to 124, 141, 142, 158, 159, 164, 165, 178, 213, 215, 231, 255, 325, 349, 350, 354 |
| `fog2` | 1, 2, 4, 7, 24, 56, 88, 180, 279 |
| `fog` | 35, 77, 96, 97, 231 |
| `bösnebel`, `nachtanfang`: the edge of a bank of fog and of the night | 1; 56 |
| `test-fackel`, `test-fackel-2`: the dark around a torch | 206 to 209, 235, 316 |
| `fackel`, and `schwarz` without the torch | 35 |
| a room's light: `111-…`, `11-…`, `51-…`, `77-…`, `kellerpic`, `43-halle`, `boxring`, `boxring-box`, `44-licht-…`, `light-church-b`, `last-light`, `fliegender-fisch`, `unterwasser-licht` | 62 to 64, 196, 220, 226 to 230, 232 to 234, 236, 256, 265, 284 to 286, 298, 325, 327, 337, 342, 348 |
| `Weird`, the journey through time | 216 to 218 |
| `dankwarts rauch`, `rauch3`: a column of smoke | 46; 54 |

The pictures of a scene stay, also on these maps. The cases that were not
clear, and what was done:

- **The sewer, 35.** Without the torch the game covers the map with a black at
  18 % of transparency, and with it a black with a round hole. Both are out:
  the sewer is seen with and without the torch.
- **The end of the villa, 234.** `11-serena-schutzshild`, a shield of red
  light, covers the whole room while it is up, not only the shield. It is out;
  its flashes and its sounds stay.
- **The dungeon of the beam of light, 208.** `b-schein-…`, the beam as it turns, also covers the
  whole map, but it is how its puzzle is read. It stays.
- **Under water, 337.** `w-1` to `w-10`, the bubbles at the edge that say how
  much air is left, stay.
- **The eclipse, 55.** Its `sofi`, the glow over the sun, is part of the scene,
  which is all pictures, and stays; the night over it does not.
- **The laboratory, 27, and the cave, 36.** `schwarz` over the two halves of the
  first is a curtain its scene opens, and over a part of the second hides a room
  until it is found. Both stay.

## Drawn in another way

### The first scene is one tall picture

**Where:** Intro, map 41, event 1, after "Yes" to "Play Intro?".

**It was:** three big pictures at once, each going down at its own speed for
five seconds: the three heroes, `Introface3`; the vampire behind them,
`Wahnfried1`; and the clouds, `Wolken`.

**It is:** one picture twice as tall as the screen, `Wahnfried-Introface`, made
of those three: the clouds and the vampire where the scene ends, with the
heroes at his foot. It goes down in the same five seconds, and all three planes
at one speed: the vampire goes as in the original, and the heroes, slower. The
last stretch of the clouds is mirrored, behind the heroes. The heroes behind
the questions are the lower half of the same picture, and the vampire at the
end its upper half; the eyes and the fangs over them are the game's own
pictures. The white that ends the scene is those pictures brightening to white,
and not a white one over them. The sounds and the song are at their moments.

**Why:** the console shows one big picture at a time —[What large pictures do
not model](../../divergences/what-large-pictures-do-not-model.md)—: the heroes
went down alone over black, coming round at the top, and the vampire was never
seen. taro's choice. What else there was: the heroes erased and the vampire
over black. The screen is black for one frame twice: at the breaking
glass, when the tall picture takes the heroes' place, and when the camera
stops, just before the vampire's eyes change.

![Six moments: above, the original; below, the port](changes/first-scene.png)

### The intro's credits are text over the forest and the snow

**Where:** Wolfswald, map 17, event 1, and the snow of map 37, event 126: the
last two maps of the intro, which the camera goes along.

**It was:** eleven pictures one after another, red letters with the names of who
made the game, each fading in and out over the map.

**It is:** the same names, in the same order and for as long, as messages with
no window, in the console's white letters, in the first lines of the screen.
Some go at the left and not in the middle, where the treetops would cover them.
On the snow the trees' tips go from the lines the names are on, and come back.

**Why:** a picture that size is a layer of its own, which hides the map: it was
names over black, with the forest between one and the next, and three of the
names had no room at all. As objects over the map they would take up to 240 of
the 384 tiles there are for everything that moves, and the forest's trees and
wolves, which are events, already ask for more than there is. What else there
was: the names over black, with no forest; or the forest without the names.

![Above, the original; in the middle, the port; below, the pictures as the console showed them](changes/credits.png)
