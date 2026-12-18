# The name screen

`EnterHeroName` opens RM2k's `Scene_Name`: a keyboard the player types an
actor's name on. What RM2k's is, and why this one is the way it is, are in
the research [The name screen](../research/2026-12-18-the-name-screen.md);
what it leaves out, in [What the name screen does not
model](../divergences/what-the-name-screen-does-not-model.md).

```text
rm2k-snes/screens/src/name_screen.rs       the windows, the cursors, the keyboard
rm2k-snes/mapdata/src/emit/name_screen.rs  their data, and the typed names' texts
runtime/name_screen.s                      the screen: `name_screen`
runtime/actor_names.s                      which name an actor carries, for whoever asks
```

**Only a cartridge whose game has the command carries any of it.**
`NAME_SCREEN` is how many actors the player can name, and with zero the
code, the data, the memory and the opcode's entry in the dispatch table are
not assembled. For the last one, the opcode has to be among the last
numbers: `ONLY_WITH`, in the bytecode's declaration.

## The screen

It opens inside the interpreter, like the shop: the page waits in
`op_enter_name`, no tick passes, and `back_to_map` brings the map back. The
letters are the text layer's, on BG2, and the three windows and the two
cursors go on BG1, with the shop's base in video memory.

A cursor is not a picture but **the few cells it touches**, copied over the
windows' tilemap: the converter draws the screen once per place the cursors
can be on, and keeps of each only those cells, the repeated ones once. The
keyboard's moves in the vblank after the key; the name's waits for its
letter, which the text layer composes while the frame waits.

The name's letters are twelve pixels apart, which is not whole cells: each
is a run of its own, placed by the pixel.

## Where a typed name lives

Every other name an actor can have is known when building, and the ROM keeps
only a number per actor: which of them they carry, in `ACTOR_NAME`.

**What is typed becomes a number too whenever it can.** On done it is looked
up among the names the cartridge knows for that actor: the ones its
`ChangeHeroName`s give, the ones some branch asks for —`add_names` in the
event compiler gathers both— and the database's. So the branch on a name
goes on comparing numbers, and nothing else of the game has to know there
is a screen.

**Only a name nobody wrote keeps its letters**, in `TYPED_NAMES`, sixteen
bytes per actor, which travel in the save. Whoever shows a name asks
`actor_name_txt` for a text number and writes that text; for a typed one it
answers one past the cartridge's. Those texts' addresses point at the
letters in RAM, and there is one per length a name can have, since a text's
length is in a table of the ROM. That is why the messages, the battle, the
equipment, the skills and the level up needed no change. The menu and the
slot screen read rows of the ROM instead, and are handed a strip made from
the letters: the slot screen's, from the ones in the save.
