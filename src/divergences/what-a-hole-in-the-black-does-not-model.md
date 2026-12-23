# What a hole in the black does not model

## What

Some games light a dark room with a picture: the whole screen black, with a
hole round the hero, fixed to the screen, through which the map is seen.
Ib's candle, on map 122, is one: 320x240, black at 5 % transparency, a
round hole 40 pixels wide —
[the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-the-candle-s-circle-in-the-dark-room-is-black.md)—.
As a [large picture](what-large-pictures-do-not-model.md) it hides the map,
and its hole was as black as the rest.

So since 2026-12-23 **such a picture is not drawn**. The converter keeps
where its hole is, line by line; the console's **window 2 takes that shape**,
by HDMA from the cartridge, and the colour math forces the screen black
outside it: the map, the layer above it and every character, with nothing
loaded, no black frames and the map whole underneath. See `hole_lines` in
rm2k-snes-convert and `runtime/screen_hole.s`, in the-advocate.

**The converter finds them by itself**: a picture of the whole screen,
with its transparent colour, all of the rest of it black, whose hole is one
stretch on each line. And as its page shows it: with the screen, at a
constant place and at its size, untoned, never moved by its map, opaque as
the console draws one —under 25 % transparency—, and with no other picture
up. Any other goes on as it was.

What is lost, against RM2k:

* **The dark is whole.** Ib's lets 5 % of the room through, and its shapes
  can be guessed; here around the circle there is nothing. The colour math
  halves or forces black, and has no twentieth.
* **The hole is where the hero is, not where the picture is.** What is seen
  through it is the map, which is not scaled as the screen's pictures are:
  the hole keeps its size, and its place from the hero. Where the camera
  stops at a map's edge, the two screens, which are not as wide, stop at
  different cells, and there it falls up to two and a half cells off
  RM2k's.
* **What goes over the pictures and is no message is black too**, outside
  the hole: the timer, the weather, and the pictures of a higher number that
  another page shows as objects.
* **A message is over it**, as in RM2k. Around the letters of one without
  its frame the map is seen, and not the dark.
* **While a band of BG2 or a ShowWindow is up**, they own the window's HDMA,
  and so does a message without its frame over a painted map: the dark is
  not there, and the map is seen whole.
* **Not one a common event shows**: what is up with it is not known, and it
  stays a large picture.
* **It is not in the saved game**, as no large picture is.
