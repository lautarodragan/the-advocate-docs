# What the port changes

What this port changes in *Zounds* itself: its maps, its events and its
images. Where the console shows or does something in another way than RPG
Maker with the game as it is, is in the
[divergences](../../divergences/README.md), not here.

The list is git's: bringing the game back over `zounds/data/` with `just dump`
leaves these edits in the diff. An edit gets its entry here in the same
change.

A bug of the game's own is not fixed here but in the game's repository, since
it is taro's: those are in [What is fixed in the game
itself](README.md#what-is-fixed-in-the-game-itself).

## Drawn in another way

### The notebook is made of windows

**Where:** the item "Cuaderno de Notas": common events 29, 40 and 41.

**It was:** pictures: a title, the paper, the count of the notes, one picture
per note and the selector.

**It is:** three windows and a list, on a paper cut from the game's own picture,
with the letters in the console's font. Comments in front of the pictures ask
for the windows, and the game's own events move the cursor. The list shows the
first notes of the game's order, as many as the count says, which is how the
game's selector takes them too.

**Why:** the notes and the selector did not fit beside any map: only the paper
was drawn. taro asked for a window with the notebook's own paper, repeated,
instead of its picture. The paper is a System the port adds, `Zounds_Notas`; its
pattern has a seam, since the game's does not repeat at the size a window asks
for.

![The notebook in the original, with three notes, and in the port, with two](changes/notebook.png)

### A note's description has an opaque window

**Where:** the same notebook, on opening a note: common event 40.

**It was:** a transparent message over a picture of a box, `Zounds_Dialogue_4`.

**It is:** a message in an opaque window, whose frame and gradient are cut from
that same box, in a System the port adds, `Zounds_Notas_Nota`.

**Why:** on many maps the picture did not fit, and the letters went over the
map. taro asked for it opaque, as the original is seen.

### The skill screen's selector has no fill

**Where:** map 190.

**It was:** the chosen skill has a frame and, inside, a half transparent fill,
picture 49.

**It is:** the frame alone. A comment takes the place of each `ShowPicture`.

**Why:** the console draws only so many pictures on one line, and with the fill
it left out the frame. It also turned the list and the face half transparent.
The fill over the panel's blue is barely a change; what is seen is that the
skill's name stays white, where the original greys it.

![The skill screen in the original and in the port](changes/skill-screen.png)

## Where it starts

### The game starts on map 1

**Where:** the start position, in the map tree.

**It was:** Delmar, map 183, where the game was last tried from the editor.

**It is:** map 1, "Intro (Start Here)".

**Why:** it is where the game begins, by its own name.

## Added

### The Debug Room

**Where:** map 1000, which the game does not have. Only the build for playing
and testing carries it, and "New Game" lands there; a public one starts on map
1.

**What it is:** a room with a door to each point being tested, and a man who
levels Uname and Kazar up. What each door sets is said in the comments of its
event, and where each leads, in [the debug map](README.md#the-debug-map). An
event puts the two in the party on arriving, once.

**Why:** taro asked for it, to try a point of the game without playing up to it.
