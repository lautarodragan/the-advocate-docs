# What the port changes

What this port changes in *El Dorado* itself: its maps, its events and its
images. Where the console shows or does something in another way than RPG
Maker with the game as it is, is in the
[divergences](../../divergences/README.md), not here.

The list is git's: bringing the game back over `el-dorado/data/` with `just dump`
leaves these edits in the diff. An edit gets its entry here in the same
change.

## Drawn in another way

### No box under the timer, on two maps

**Where:** maps 2 and 3, the top left corner.

**It was:** a box for the timer painted on the map, six tiles; on map 3 one of
its corners was an event, 21, "Schild", which did nothing else.

**It is:** the timer alone, over the map. The tiles and the event are gone, and
on map 3 the plant the event covered is seen.

**Why:** the maps are as big as RPG Maker's screen and never scroll there. The
console's screen is smaller and follows the hero, so the box slid away and the
timer stayed. taro edited both maps in RPG Maker 2000. Maps 4 to 7 and 9 to 12
still have theirs.

![Map 3 on the console, one step to the right: with the game's box and without it](changes/timer-box.png)

## The same, for the console

### The jaguar has a CharSet of its own

**Where:** map 6, event 25.

**It was:** one of the animals of the CharSet `Tiere`, which it shares with a
frog and a jellyfish.

**It is:** the same jaguar alone, in a CharSet named `Jaguar`.

**Why:** a character has fifteen colours on the console, for all it may show.
The frog and the jellyfish took some of them, and the black of the jaguar's
mouth came out blue.

![The jaguar in the game, on the console with the game's CharSet, and with its own](changes/jaguar.png)
