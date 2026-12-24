# What a black over the whole screen does not model

## What

Many games darken what is on the screen with a picture: the whole screen,
all of it black, shown at some transparency or fading in or out. Ib asks
"Return to title?" over the map at 20 %, and Desert Nightmare's scenes come
and go through one. As a [large
picture](what-large-pictures-do-not-model.md) it took the map off, so
everything was black from its first frame to its last —
[the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-a-dimmed-map-is-a-black-one.md)—.

Black at transparency `t` over anything is that thing at `t` per cent of its
colours. So since 2026-12-23 **such a picture is not drawn: the palettes of
what is under it are scaled**, as a `TintScreen` scales the map's. The map, its
panorama and its characters come out dark, on the console's fifteen bits
exactly; the message window and its letters, which no tint reaches, as they
were; and the map goes on underneath, with nothing loaded and no black
frames. See `blacks_over_the_screen` in rm2k-snes-convert and
`runtime/screen_dim.s`, in the-advocate.

**The converter finds them by itself**: a file of RM2k's whole screen or more,
all black and opaque, that covers the screen where it is shown; with the
screen, at a constant place and without an effect; and that no show nor move
of its number tones past 100, which would lift the black. A common event's
too, over whatever map it runs: it takes nothing from any of them, no layer,
no tile and no colour, so no map is left out.

**It darkens what is under its number**, as in RM2k: the map always, a large
picture or a small one of a lower number, and not one of a higher number. Two
can be up at once, and what is under both goes through both.

What is lost, against RM2k:

* **A fade moves every other frame**, two of its steps at a time, as the
  tint's does.
* **Where it is and how big**: a move that shrinks it, or slides it off the
  screen, is only its fade. Desert Nightmare's map 151 shrinks one as it
  fades out.
* **A third one at once** takes the place of the one of the lowest number.
* **What is out of the tint is not darkened**: a small picture that borrows a
  character's palette, a title in a band of the background, the pieces over a
  common event's picture, the rain and the sandstorm's grains. At
  transparency 0 a small picture under it is not drawn at all, whatever its
  palette.
* **A map's [veil](what-a-veil-does-not-model.md) is darkened by any of
  them**, also by one of a lower number than its own.
* **One that goes with the map** is not one of these: it is [drawn into the
  map](pictures-drawn-into-the-map.md), or a large picture as before.

## Why

Of the console's other ways to darken, the screen's brightness has sixteen
steps and takes the message with it, and the colour math halves or forces
black. The tint's tables were there, reach everything that has to go dark and
nothing that has not, and are exact at every percentage; what they cost is
rebuilding the palettes at each step, which a `TintScreen` that fades already
does.
