# What the port changes

What this port changes in *The Way* itself: its maps, its events and its
images. Where the console shows or does something in another way than RPG
Maker with the game as it is, is in the
[divergences](../../divergences/README.md), not here.

The list is git's: bringing the game back over `the-way/data/` with `just dump`
leaves these edits in the diff. An edit gets its entry here in the same
change.

## Drawn in another way

### The main menu is a choice

**Where:** any map where B opens the game's menu: common event 135, `CHOICE MAIN
MENU`.

**It was:** five words around the middle of the screen, each one a picture,
picked with the arrows: Auras to the right, Notches down, Stats to the left.
Blade Arts, up, and Links, with the action key, are in red and only beep: they
are locked in Episode 1.

**It is:** RPG Maker's own choice, "Auras / Notches / Stats", in the message
window. Each one opens the screen its arrow opened, and B closes the menu.

**Why:** on nearly every map the pictures did not fit beside the characters, and
the menu opened unseen. The same on every map is taro's choice. Blade Arts and
Links are left out because they did nothing, and a choice holds four options.
The word picked no longer rises, and the sounds are the System's. After Stats
the menu closes, as it does after the other two; in the original it came back
with its words erased. What it would take to draw the pictures: [Room for a
menu of pictures](../../research/2026-12-11-room-for-a-menu-of-pictures.md).

![The five pictures of the original's menu, and the port's](changes/menu.png)

### The mist is part of the background

**Where:** E1Map6, E1Map7 and E1Map8, maps 36, 37 and 38.

**It was:** a picture of clouds over the whole map, a quarter opaque, in two
copies that take turns growing, sliding to the left and fading.

**It is:** the same clouds drawn into the map's panorama, still, as they are
when the first copy ends its slide. The event that moved them is empty.

**Why:** the console has no layer left for them there, and the maps were seen
without mist. This way was taro's choice. What is lost is the movement, and that
the mist also covered the characters.

![E1Map6 on arriving: the original, put together from its images and without the rain or the characters, and the port](changes/mist.png)
