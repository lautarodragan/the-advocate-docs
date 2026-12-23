# What a message's frame does not model

## What

A game that frames its messages with pictures gets them as the message
window: [A message's frame is the message
window](../decisions/a-message-s-frame-is-the-message-window.md). What RM2k
does with those pictures and the console does not:

* **The frame is up only with a message in it.** RM2k shows the picture from
  its command to its erase: between two messages, while a character walks,
  the empty box stays. Here it closes with the text and opens with the next.
* **It does not fade.** A `MovePicture` that brings it in or takes it out is
  the wait it made, if it made one: the box comes up whole, when its text
  does.
* **It is opaque where it draws.** A frame at 20 % transparency —Zounds'
  signs—, or a fill at 30, lets the map through in RM2k.
* **It has the window's colours**, the ones the starting System's takes,
  shared with the text: Ib's has fifteen and keeps them, Zounds' sign has a
  hundred and four and its parchment is one colour. What it lost is in the
  game's patches, under `@frame-` and its name, like a System's.
* **Its border is drawn with sixteen tiles**, the window's arrow among them:
  one whose edge is a texture, as the sign's wood, repeats a piece of it.
* **What BG2 draws beside it stands still.** On the lines of the window BG2
  is the window across the whole screen, so the cells the frame leaves free
  carry the map's: its layer above, or its panorama in mode 3 —see [Beside
  the frame](#beside-the-frame)—. They are as they were when the camera
  last stood on a cell: if it moves under an open box, they follow when it
  stops.
* **And in some places nothing of BG2 is seen beside it**, black where the
  ground is not: a panorama that scrolls on its own or that stops between
  two cells, a map with a veil or with a big picture up, a box over an
  inn's gold, and the pixels of a cell the frame covers in part —three
  columns at the right of Ib's, and two lines over it beside a face—.
* **It is narrower**: a stretch of its middle is gone, as RM2k's window is
  320 pixels wide and the console's 256.
* **A text colour that is not the box's first is not the paper's either.**
  The console draws a second colour with the nearest of the window's; in a
  frame, the nearest that is not what the text is written on.

## Why

It is what drawing it as the window costs; the window is what lets it be
over the map at all.

## How it looks today

Ib's dialogue, with its frame and the portrait beside it, or, where the map
has no room for the portrait, [the portrait as the message's
face](../decisions/a-portrait-with-no-room-is-the-message-s-face.md); Zounds' signs, on their parchment, and its pick-axe's
box.

## Beside the frame

The two tilemaps of BG2, the map's and the window's, name the same tiles,
so an entry of one is valid in the other, and what goes beside a frame
costs no tile, no colour and no VRAM. While the box's four lines go up with
the window still closed, two vblanks read the ten rows of the map's tilemap
under it, the main loop puts the frame's cells and the face's over them,
and another vblank writes them: the box opens on the frame it did. See
`runtime/message_beside.s` in the-advocate. Until 2026-12-23 those cells
were empty, and Ib's crayon maps went black beside its messages.

The test game's easel asks for it on both cores, against the screen without
the box: `test-game/tests/test_panorama_behind_messages.py`.

## When it stops being enough

When a game leaves its frame up with nothing in it for long enough to be
missed, or uses one so translucent that what is behind matters.
