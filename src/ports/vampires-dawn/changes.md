# What the port changes

What this port changes in *Vampires Dawn* itself: its maps, its events and its
images. Where the console shows or does something in another way than RPG
Maker with the game as it is, is in the
[divergences](../../divergences/README.md), not here.

The list is git's: bringing the game back over `vampires-dawn/data/` with `just dump`
leaves these edits in the diff. An edit gets its entry here in the same
change.

## Added

### The Debug Room

**Where:** map 1000, which the game does not have. Only the build for playing
and testing carries it, and "New Game" lands there; a public one starts where
the game does.

**What it is:** a room with two doors, one to the game's start and one to
Valnar's room in Asgar's castle, map 87, as in a saved game of taro's. What
each door sets is said in the comments of its event, and where each leads, in
[the debug map](README.md#the-debug-map). An event puts Valnar in the party on
arriving, once, because the game starts with a character that is not drawn.

**Why:** taro asked for it, to try a point of the game without playing up to it.
