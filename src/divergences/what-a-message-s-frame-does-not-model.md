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
* **The layer above the map is not seen beside it.** On the lines of the
  window BG2 is the window across the whole screen. Where a frame leaves room
  beside it, as Ib's for the portrait, the ground and the characters show and
  a roof or a treetop does not.
* **Nor is a panorama that is BG2 itself**, a map's in mode 3: on those
  lines it is black across the screen. Ib's crayon maps, 90 and 92 among
  them. Task:
  [`a-panorama-is-black-beside-a-message-s-own-frame`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-panorama-is-black-beside-a-message-s-own-frame.md).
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

## When it stops being enough

When a game leaves its frame up with nothing in it for long enough to be
missed, or uses one so translucent that what is behind matters.
