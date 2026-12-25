# What the port changes

What this port changes in *Desert Nightmare* itself: its maps, its events and its
images. Where the console shows or does something in another way than RPG
Maker with the game as it is, is in the
[divergences](../../divergences/README.md), not here.

The list is git's: bringing the game back over `desert-nightmare/data/` with `just dump`
leaves these edits in the diff. An edit gets its entry here in the same
change.

## Drawn in another way

### The nights that scroll are a tint

**Where:** eight maps of the town and the motel by night: 32, 59, 61, 62, 66,
68, 69 and 70.

**It was:** two pictures the size of the map, one over the other: a nearly
black one with the cones of the lamps, and one with only the lit windows.

**It is:** a `TintScreen` as dark as the first picture leaves the map, a tone
for the streets, one for the workshop's and two for the motel. The picture of
the lit windows is not shown, and the tint is taken off, with the screen
already black, before each door out, since RPG Maker keeps a tint from one map
to the next and a picture not.

**Why:** the game places those pictures by variables, because the map scrolls,
and the console does not draw a picture of that size placed so: the town was in
daylight. What it costs is the lamps and the windows. The nights of one screen
keep their own pictures. See [Nights with a tint of their
own](research/2026-11-19-nights-with-a-tint-of-their-own.md).

![The entrance to the town at night: with its lamps in the original, dark all over in the port](changes/night.png)

### The message box is the message window

**Where:** nearly every message: common events 2 and 3, and the System
`Systemset_Spiel`.

**It was:** a transparent message over two pictures, a black panel and a double
frame, which common event 2 fades in and common event 3 fades out.

**It is:** the message window itself, which the two events turn on and off. Its
frame, in the System, is cut from the game's own picture, in colours that System
already had.

**Why:** taro's choice. As pictures the box was more than the console draws on a
line, and on most maps it did not fit at all. The box comes and goes at once,
without its fade of 0.3 seconds, is four lines shorter, and closes between two
messages when something else happens in between. See [The message box is the
message window](decisions/the-message-box-is-the-message-window.md).

![A message in the original and in the port](changes/message-box.png)

### The menu's pictures are windows

**Where:** the menu B opens: common events 4, 5, 7, 9, 11 and 13.

**It was:** pictures of the whole screen, with their texts drawn in them: the
options, the grid of the inventory, the keys, the notes and the maps, and the
description of what is chosen.

**It is:** windows with the same texts, in the console's letters and the game's
frame. Each picture has a comment in front of it that says which window goes in
its place, and nothing else changes: RPG Maker's own player skips the comments
and shows the pictures. The burning face, the notes and the maps are still
pictures.

**Why:** the console has no room for those pictures, and the menu drew nothing.
See [ShowWindow](../../decisions/show-window.md).

![The menu's options in the original and in the port](changes/menu.png)

### The titles of the intro fade by their colour

**Where:** the road of the intro, map 9, event 2.

**It was:** five titles that fade in by their transparency, and leave with three
copies of themselves sliding off, six for the last one.

**It is:** each title fades between the colour of the ground and its own, half
transparent while it is faint and solid from there on. It is two pictures, the
half over the road and the half over the sand, since each needs its own colour.
It leaves with one copy; the last title's splits, "Desert" up and "Nightmare"
down.

**Why:** the console draws a small picture solid, half transparent or not at
all, so a fade was two jumps; its colour it can change every frame. One copy,
because two titles are what fits on a line. When each title comes, how long it
stays and the music are the game's.

![The last title leaving, in the original and in the port](changes/titles.png)

## The same, for the console

### The silhouette on the skylight moves with the room

**Where:** the warehouse's last room, map 28, event 24.

**It was:** the silhouette's pictures, `LagerhausDach_Szene1` to `4`, are shown
fixed to the screen.

**It is:** they are shown fixed to the map, in the same place.

**Why:** the room is as big as RPG Maker's screen and never scrolls there, so it
is the same. The console's screen is smaller and follows the hero, and the
silhouette came down some twenty pixels to the left of the skylight.
