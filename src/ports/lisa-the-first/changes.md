# What the port changes

What this port changes in *LISA: The First* itself: its maps, its events and its
images. Where the console shows or does something in another way than RPG
Maker with the game as it is, is in the
[divergences](../../divergences/README.md), not here.

The list is git's: bringing the game back over `lisa-the-first/data/` with `just dump`
leaves these edits in the diff. An edit gets its entry here in the same
change.

## Texts

### The tapes name the pad's buttons

**Where:** map 5, events 4, 5 and 8: what each one says before its tape starts.

**It was:** "Press ESC for the inventory." and "Press SHIFT to return back to
here."

**It is:** "Press B for the inventory." and "Press SELECT to return back to
here."

**Why:** the console has no such keys: its B is the game's ESC, and its Select
the game's Shift. On one of the tapes that key is the only way out, so the line
has to name one the player has.
