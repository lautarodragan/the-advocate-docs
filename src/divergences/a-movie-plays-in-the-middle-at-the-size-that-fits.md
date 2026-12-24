# A movie plays in the middle, at the size that fits

## What

`PlayMovie` plays a movie of the game's `Movie/` folder, since 2026-12-23,
from the MSU-1: [Movies](../internals/movies.md) says how. What differs from
RM2k:

* **The picture is in the middle of the screen, at the size the port
  chose**, with black around it. The command's own place and size —RPG_RT
  draws the movie at any position, stretched to any width and height, over
  the map— are not read. The size is the project's `[movie]`, one for every
  movie of the game: 224x144 or 256x144 at thirty pictures a second, 192x160
  for a 4:3 movie, larger at twenty.
* **The map is not seen around it.** The movie has the screen to itself, as
  a battle does, and the map comes back when it ends, as it was: erased, if
  the page had erased it.
* **Each picture has 255 colours of its own and black**, chosen for it
  alone. A drawing loses nothing that is seen; a filmed movie, with smooth
  gradients, is where it would show first.
* **The pictures are taken at the console's rate**, 60.0988 fields a second,
  so a movie at 30 pictures a second repeats one every twenty seconds or so.
  The sound is not touched, and the pictures follow it.
* **The song stops, and starts over when the movie ends**, at the level it
  had. RPG_RT leaves the song to the page, which nearly always fades it out
  first; a song already faded out stays silent here too.
* **Nothing else runs while it plays**: no parallel page, no timer. In
  RPG_RT the movie plays over a game that goes on.
* **Without the MSU-1 it is not played**: the page goes on as if it had
  ended at once. With the `.msu` and without the tracks, it plays silent.
* **With a big picture on the screen it is not played either**, as the
  custom menu does not open: the movie takes the VRAM the picture is in.

A port that wants none of it writes no `[movie]`, and its `PlayMovie`s are
skipped.

## Why

A picture goes to the screen through the lines of a field that are not
drawn, and how many bytes cross in them is fixed by the hardware: the whole
screen at thirty pictures a second is some three times what fits. So the
picture is smaller than the screen, and the port chooses between size and
rate. Drawing the map around it would take the same lines away from it.
