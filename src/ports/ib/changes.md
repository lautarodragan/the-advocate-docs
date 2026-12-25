# What the port changes

What this port changes in *Ib* itself: its maps, its events and its
images. Where the console shows or does something in another way than RPG
Maker with the game as it is, is in the
[divergences](../../divergences/README.md), not here.

The list is git's: bringing the game back over `ib/data/` with `just dump`
leaves these edits in the diff. An edit gets its entry here in the same
change.

This page tells nothing of the story: where an edit is on a map past the start,
it is told by its number.

## Texts

### The pamphlets name the pad's buttons

**Where:** the gallery, map 1, event 20.

**It was:** "Enter Key - Talk, Check, Confirm", "Escape/X - Check Inventory" and
"Shift Key - Return to Title".

**It is:** "A", "B" and "SELECT" in place of the three keys.

**Why:** the console has no such keys, and its Select is the game's Shift. taro
asked for the first two, since beside SELECT a line that named the keyboard read
as forgotten.

## Drawn in another way

### The bar over a choice is the lighter one

**Where:** every choice: the System `or`.

**It was:** two drawings of the bar, a dark grey and a lighter one, which RPG
Maker shows by turns.

**It is:** the lighter one, twice.

**Why:** the console always shows the first, which was the dark one. Under
"Return to title?" the gallery's white floor is seen dimmed to nearly that same
grey, and it could not be told which answer was chosen.

![The question in the original, at the moment of its darker bar, and in the port](changes/choice-bar.png)

### Full-screen pictures shown together are one

**Where:** common event 21; map 1, event 16; map 48, event 14; and map 56,
event 1.

**It was:** two to four pictures of the whole screen at once: a drawing with
another over it, a frame or a text over a scene, or a black one on top that goes
transparent little by little, for a fade.

**It is:** one picture at a time, with everything that was seen at once drawn in
it. Where the black one faded, the picture itself does, in the same time.

**Why:** the console holds one picture of that size, and shows only the front
one: a black screen, a drawing with a black hole, or nothing. On map 56 the
texts no longer fade one into the other, nor the scenes behind them: the screen
changes at once, halfway through where the fade was, and the whole lasts the
same. Where the drawings had more than 256 colours between them, the closest
ones are merged.

## The same, for the console

### A route given by a command

**Where:** map 57, events 2 and 4.

**It was:** event 2 moved by the route of its own page, with sounds, changes of
graphic and a switch at its end. Event 4 waited for its routes to finish.

**It is:** the same route, step by step, given by a `MoveEvent` of the same page,
which then waits. Event 4 waits seven tenths of a second each time, what its
own routes take, because now it would wait for event 2's too.

**Why:** the tools had no room for a sound or a change of graphic in a page's
own route and left the whole of it out, so the event never moved.
