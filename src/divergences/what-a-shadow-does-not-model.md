# What a shadow does not model

## What

RM2k draws every picture over every event, and a picture of black at half
transparency darkens what is under it, the characters too. As objects the
console cannot: it mixes an object with the background layers and never
with another object, so A Blurred Line's hover tram's shadow, on map 311,
covered the agents that walked into it —
[the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/abl-the-tram-s-shadow-hides-the-agents-under-it.md)—.
Under Wine RPG_RT leaves each pixel under that shadow at 0.44 to 0.49 of
its colour, the agents' too.

So since 2026-12-20 **a picture the game declares a shadow is not drawn**:
`[graphics] shadow_pictures` of the project, a list of names. The
converter reads it one bit a pixel, drawn or not, at its zoom, and keeps
one stretch a line; the console's **window 2 takes that shape line by
line**, by HDMA, and the colour math halves what is inside it —the fixed
colour, black, added and halved—: the map's two layers, the backdrop and
the objects of sprite palettes 4 to 7, where the converter puts the map's
characters. See `shadow_spans` in rm2k-snes-convert, `deal_high` in Wally's
split and `runtime/shadow.s`, in the-advocate.

What is lost, against RM2k:

* **Its colours are not looked at**: whatever it draws darkens to half,
  which is what 50 % of black is. A shadow of another colour, or at
  another transparency, comes out the same.
* **One stretch a line**: a line with gaps is darkened from its first drawn
  pixel to its last. The other window is the message window's mask of the
  objects. The converter's log warns.
* **The transparency is a cut**, as a picture's as objects: from 76 % it is
  not there, and under it it is half. 311's fade from 100 to 50 in a second
  shows it at once on its seventh frame.
* **The characters are darkened only if they fit in 4 to 7**: four
  palettes, on a map that draws no picture as objects —those take the
  palettes from the top— and has no inn's gold window. Otherwise the shadow
  darkens the map alone, and the log says so. What goes in 0 to 3 —the
  timer, the rain, the battle animation's box— is never darkened; in RM2k
  an animation is under the pictures.
* **A message's window is over it**, as in RM2k: a framed window's lines
  are left out. One without its frame has its letters in BG2, and they are
  darkened.
* **While a band of BG2 or a ShowWindow is up** they own the window's
  HDMA, and the shadow is not there.
* **One at a time**, the highest number's; at most 160 lines tall and as
  wide as the screen, or it stays a picture, with a warning.
* **Not on a map with the inn's gold window, nor on one whose messages go
  in [a frame the game draws](../decisions/a-message-s-frame-is-the-message-window.md)**:
  the shadow's tables are in the RAM where the console composes the gold's
  rows and what is beside the frame, and the build stops, saying which
  picture's name to take out of which list.
