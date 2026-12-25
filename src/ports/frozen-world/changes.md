# What the port changes

What this port changes in *The Frozen World* itself: its maps, its events and its
images. Where the console shows or does something in another way than RPG
Maker with the game as it is, is in the
[divergences](../../divergences/README.md), not here.

The list is git's: bringing the game back over `frozen-world/data/` with `just dump`
leaves these edits in the diff. An edit gets its entry here in the same
change.

## Drawn in another way

### The B menu is a window

**Where:** any map, with B: common event 15, `BringUpMenu`.

**It was:** three pictures of the same small menu —"Equip Plates", "Item
Management", "Party Stats"—, each with another row lit, shown in turn as the
cursor moves.

**It is:** a window of the console's own with the same three rows, in the middle
of the screen, with the cursor of the game's System on the row. Each
`ShowPicture` has a comment in front of it that asks for the window, and
variable 212, which the game does not use, says the row. The keys, the sounds
and what each row opens are the game's, and RPG Maker's own player skips the
comments and shows the pictures.

**Why:** on some twenty maps the pictures did not fit beside the characters: B
opened the menu and nothing was seen. The same on every map is taro's choice.
What is lost is the lit bar, the game's letters and the gradient. See
[ShowWindow](../../decisions/show-window.md).

![The menu in the original and in the port](changes/menu.png)

## Changed once, and the game's again

* **The B menu** was RPG Maker's own choice, in a message window as wide as the
  screen, from 2026-10-19 to 2026-12-21, and for some hours before that three
  pictures the port drew for the console.
