# The name screen

> **Snapshot from 2026-12-18**, at the-advocate `bcf3e762` and the ports
> `ddc61b14`. By Calandria, for
> [`ib-the-word-panels-ask-for-a-name`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-the-word-panels-ask-for-a-name.md).
> Nothing of the screen was built. What RM2k does was measured on three of
> its runtimes under Wine; the mockups and their tiles come from the
> converter's own windows, cursor and font. How, at the end.

`EnterHeroName` (10740) opens a keyboard on the screen and leaves what the
player types as an actor's name. The design talked over in October put it
after most of the [cheaper windows](2026-10-11-the-windows-made-cheaper.md):
the cursor in sprites, the gradient through HDMA, the windows drawn by the
runtime. The questions: what the screen is exactly, which of that it really
needs, what it costs, and what the cheapest honest version gives up.

## Summary

* **It needs none of the cheaper windows.** The text screens —items, shop,
  equipment— have since learnt everything it asks for: windows on BG1, text
  composed on BG2, a cursor that is a few cells. The steps it was waiting
  for would save it tiles it does not lack.
* **RM2k's three windows take 256x224 exactly**, the console's screen:
  nothing has to shrink. Only the margin around them goes.
* **There is no one RM2k keyboard**: the three runtimes measured have three
  layouts, two limits and two ways of erasing. Which one to draw is ours to
  choose, and no game can tell.
* **The thirteen ports open it in two places**, one in Ib and one in Doom's
  Day 2. Ib's data has three, but **two are behind a question that is always
  no** —is actor 4 in the party, whom no event ever adds—: those two doors
  need no screen at all.
* **Neither place shows a face, nor needs a symbol.**
* **The cost is small everywhere**: some 4 KB of data and an estimated 1.5
  to 2 KB of code, only in a cartridge whose game has the command; no
  sprite, no HDMA channel, nothing in the `.msu`, 13 bytes of SRAM for each
  actor named.
* **Recommendation**: the whole screen with its letters page, without the
  symbols page nor the face, in four steps. A keyboard inside the message
  window saves little and looks like nothing RM2k has.

![The screen on RM2k, and two mockups: the whole screen, and a keyboard in the message window](images/2026-12-18-name-screen.png)

*The test game's actor Wren, with its System and FaceSet. Left, RPG_RT, the
256x224 its windows take; centre, the whole screen as the converter would
draw it; right, the keyboard in the message window, over a black map. The
System is andwhyisit's, CC BY 4.0, and the face Garakuta's, CC0, both from
[EasyRPG's RTP](https://github.com/EasyRPG/RTP).*

## What RM2k's screen is

### The windows

On RM2k's 320x240, in pixels:

| Window | At | Size | In it |
|---|---|---|---|
| face | (32, 8) | 64x64 | the actor's, 48x48, 8 pixels in; an empty window without one |
| name | (96, 40) | 192x32 | what is typed, and a cursor on the next place |
| keyboard | (32, 72) | 256x160 | ten columns by nine rows |

Their union goes from (32, 8) to (288, 232): **256x224**. Behind them RM2k
fills the screen with the System's own background colour —black in Ib,
(24, 24, 24) in Doom's Day 2—, as in its other menus.

The columns are 24 pixels apart, with some five more between the fifth and
the sixth; the rows, 16. The cursor is the System's, 16 pixels wide on a
letter and as wide as the word on the two buttons, which take the last four
places of the last row: the other page, and done.

### The keyboards

| | Ib's `RPG_RT.exe` | Doom's Day 2's | RPG_RT of 2015 |
|---|---|---|---|
| letters page | `A`–`E` beside `a`–`e`, five a row; digits on the seventh | `A`–`J`, ten a row, then `a`–`j`; digits on the seventh | as Doom's Day 2's, with the punctuation in the gaps |
| the other page | 29 signs, and icons of the ExFont | the 52 icons | not looked at |
| its buttons | `<Symbol>` `<Done>` | `<Spec>` `< Ok >` | `<Sym>` `<OK!>` |
| letters at most | **11** | **11** | **12** |
| cancel takes | **two letters**, and never the only one left | the same | one |
| the name shows | six cells of two letters | the same, with a mark under each | twelve, with a mark under each |

EasyRPG's is a fourth: Ib's letters, a `SPACE` key where those have a row of
blanks, twelve letters, and cancel takes one.

The two old ones are translations of the Japanese runtime and still count
in letters of two bytes: that is why cancel takes two and why the twelfth
does not get in. An icon is two bytes, so it takes a whole cell.

### The keys

* **The arrows** move one place, repeat while held, and wrap around within
  the row and within the column. **The cursor stops on the blank places
  too.**
* **Accept** on a letter adds it; past the limit, nothing. **On a blank
  place it adds a space**, which is the only way to type one, and a space at
  the end is kept.
* **Cancel erases.** It never leaves the screen, not even with nothing
  typed: the screen has no way out but done.
* **Done** with something typed is the actor's name from there on. **With
  nothing typed it puts the actor's present name back in the window** and
  stays: a second one accepts it.

### The parameters

`[actor, page, default]`. **The page** is the one it opens on: 0 the
letters, 1 the symbols. **The default**, at 1, opens with the actor's
present name already typed —what it is called now, not in the database—;
at 0, empty. All four uses in the ports say 0 and 0.

**There is no parameter for the face**: it is the actor's.

### What a branch makes of it

`ConditionalBranch` on an actor's name compares letter by letter and tells
cases apart: in the original, `Abyss` is "Abyss" and `abyss` is not.

## Who uses it

Over the thirteen ports' `data/`:

| Game | Where | The actor | Its face | What for |
|---|---|---|---|---|
| Ib | map 139, event 8 | 4 | none | the word that gives the painting its second half: "Fish", "fish" or "FISH" |
| Ib | map 48, event 13 | 6 | a fish | "Abyss": **never opens** |
| Ib | map 63, event 11 | 7 | a starry picture | "Marvelous": **never opens** |
| Doom's Day 2 | map 1, event 1 | 8 | none | the player's own name, at the game's opening |

Alter Aila, surveyed and not a port, has ten more
([its study](2026-12-15-alter-aila.md)).

**Ib's two doors.** Both pages ask first whether actor 4 is in the party,
and only then open the screen. Ib's party starts empty, and its 98
`ChangePartyMembers` name actors 1, 2, 3 and 8: the answer is always no. On
the other side the game does without a keyboard: at map 48's door the
character tries the answer alone once the clue was found, and at map 63's
the game offers three names in a choice. Played in the original, that is
what comes up. So the doors are shut in the port because code that never
runs does not compile, and they open by taking it out of the port's data:
tried on both emulator cores, in a branch not merged that day.

**Map 139 asks for one thing more.** Its page jumps from an `else` into the
body above it, and a jump into a body that is not its block's last does not
compile, whatever the screen does. It has a task of its own.

**Doom's Day 2's** page is the game's opening, thirty commands of which the
screen is one, so the port starts without it. The name shows in eight
boxes, `\N[8]`, and in the menu and the battle near the end, when actor 8
joins the party.

**The letters.** Every cartridge carries the 95 characters of ASCII for its
text screens, whatever the game's font, so every game has both halves of
the letters page and the 32 signs. The ExFont's icons are in the twelve
ports that name a sheet; LISA: The First has none.

## What it needs of the cheaper windows

| Step | Does the screen need it? |
|---|---|
| 1, a flat background by setting | no: it is done, and saves tiles; a System with its gradient fits without it |
| 2, the message window's text area | no: another window |
| 3 and 4, the gradient through HDMA | no: the gradient's cells fit |
| 5, the cursor in sprites | no, see below |
| 6, windows drawn by the runtime | no: three fixed windows are drawn by the converter, as the items' are |
| 7, the faces out of BG1 | no: here the face can go **in** BG1 |

**The cursor was the reason for the sprites.** The design counted some 90
positions, each with its own baked rectangle. But the columns are 24 pixels
apart and the rows 16, whole cells both, so over a flat background **the
cursor is the same six cells in every place**, and moving it is writing six
entries to erase and six to paint. Over a gradient it is the same on every
column of a row: nine drawings, not ninety.

**The face was the reason for a layer apart.** BG1 at 8 bits has the
entries 64 to 255 on the text screens, 192 of them, and the windows take 7
to 27. The widest face looked at has 161 colours: it goes in whole, with no
palette chosen and nothing lost.

What does come from October is what the engine did meanwhile: the text
layer, with the font's variable width, and the items screen's extra room in
video memory.

## What it costs

### Video memory and colours

The windows and every cursor, as the converter cuts them, in 8-bit tiles;
the text in pairs of 4-bit tiles, which weigh the same as one of those:

| System | Windows and cursors | Their colours | Face |
|---|--:|--:|---|
| Ib | 22 | 14 | 36 tiles, 23 colours at most |
| Doom's Day 2 | 31 | 11 | none; 51 its lead's |
| the test game, its gradient | 139 | 25 | 36, 133 |
| the test game, flat | 17 | 10 | 36, 133 |
| The Book of Three, its gradient | 140 | 22 | 36, 154 |
| Frozen World, its gradient | 99 | 16 | 36, 161 |
| Vampires Dawn, its gradient | 121 | 27 | 36, 137 |

The letters page is 83 pairs of text and the symbols one, with the icons,
105. A text screen has 192 such places in the bank and 192 more where the
items screen already goes: the worst case, a gradient, a face and the
symbols, is 281 of 384. Coming back to the map restores all of it already.

**Sprites, none. HDMA channels, none.** Both stay off, as on every text
screen.

### The ROM

| | Ib | Doom's Day 2 | a gradient and a face |
|---|--:|--:|--:|
| windows' tiles and colours | 1.4 KB | 2.0 KB | 8.9 KB |
| the tilemap, and the cursors' cells | 1.9 KB | 1.9 KB | 2.0 KB |
| the keys of two pages | 0.2 KB | 0.2 KB | 0.2 KB |
| the face | — | — | 2.6 KB |
| **together** | **3.5 KB** | **4.1 KB** | **13.7 KB** |

In the data banks, of which Ib has 47 free and Doom's Day 2, 73.

**The code is an estimate**, from screens like it: the actor choice is
1,127 bytes, the items screen 677, the number input 1,081. This one is some
1.5 to 2 KB, and the fifth code bank has 8 KB free in the tightest of the
thirteen. **Bank 0**, the tight one, gets an opcode's entry in every
cartridge, two bytes, and a call of some fifteen where the command is used;
**bank 1**, one line of the table of what is saved. A game without the
command carries none of the rest.

### The memory, and the save

Twelve letters and their length, 13 bytes for each actor the player can
name, in far RAM and in the save. Ib's save is 882 bytes and Doom's Day 2's
996, of the 8 KB of a slot; their far RAM has 3.6 and 3 KB free. A save from
before does not load, as with any change of format.

### The time

The screens it would be like, in frames of black, the same on both emulator
cores, in the test game:

| | Opening | Closing |
|---|--:|--:|
| the shop, over a map | 3 | 8 |
| the items, from the pause menu | 3 | 1 |
| the pause menu | 2 | 8 |

So some 3 to open and 8 to give the map back, a fifth of a second in all,
where RM2k fades. **Changing pages** would compose 83 to 105 cells of text
anew with the screen on, as the items' list does when it jumps; the keys of
the page before stay until the new ones are whole.

### With and without MSU-1

The same. Nothing of it would go to the `.msu`, so it is the same screen in
a cartridge alone, with its `.msu`, and with its tracks.

## Where the typed name lives

The cartridge keeps no name: every one an actor can have is known when
building, and a byte says which it carries
([What names in messages do not
model](../divergences/what-names-in-messages-do-not-model.md)). A typed one
is the first that is not.

It does not have to change what is there. **On done, the typed letters are
looked up among the names the cartridge knows**, the ones some branch asks
for included, and if one is the same the actor carries that one's number, as
after a `ChangeHeroName`. Only a name nobody wrote needs its letters: a
number of its own says "the typed one". So the branch on a name, which
compares numbers, stays as it is, and **a game that only asks for a word
—Ib— never shows a typed letter outside the screen**.

A name that shows does need them, in as many places as ask for a name
today: the messages' mark, and the menu, the slots, the battle, the
equipment, the skills and the level up. Doom's Day 2 needs the first for its
opening and the rest at its end.

## The versions

### 1. The whole screen, its letters page

RM2k's three windows in their places and sizes, Ib's and EasyRPG's layout,
twelve letters, cancel takes one. The face's window is drawn empty and the
symbols page is not there.

**It gives up** the face and the symbols: in the two places that open the
screen, nothing is missing but a button.

### 2. The same with the face and the symbols

Another 2.3 KB and its colours for each face, and the second page's keys,
with the icons where the game has them. It is what Alter Aila would want, or
a game that names a hero who has a face. Each of the two is a step of its
own after the first version, and nothing has to be redone.

### 3. A keyboard in the message window

Four lines: the name, two of keys with the capitals or the small letters,
and one with the change of case, the space and done. It takes no video
memory and no screen to open and close, and it goes by the number input's
way.

**It gives up** RM2k's screen whole, half of the letters at a time, and the
signs. And it is not much cheaper: what it saves is the 3 to 4 KB of data
and the black frames. Its keys are 9 or 10 pixels apart, so the cursor under
one is not whole cells and has to be composed with the line: code the whole
screen does not need.

### 4. No screen

Ib's two doors open anyway. Its third panel could ask with a choice, as the
game itself does on map 63, which tells the player the answer is among them.
Doom's Day 2 could leave the name at the database's, "Player", and get its
opening back.

**The last one is worth doing today, whatever is chosen**: an
`EnterHeroName` whose actor no branch asks about can be skipped and noted,
as any command not done yet, and its page runs with the name it had.

## The steps

For version 1, each with what shows it is right:

1. **The converter draws it**: the three windows, the cursors and the keys,
   only for a game with the command. Shown by the crates' tests, by the test
   game's tiles and by every other cartridge coming out the same.
2. **The screen opens, moves and closes**: the opcode, the letters page, the
   cursor; done leaves. Goldens in the test game on both cores, and the map
   back as it was.
3. **It types**: letters, spaces, erasing, the limit, done on nothing, the
   default; the word looked up among the known names. The branch on an actor
   named this way compiles again —until then it stops its page, on purpose—,
   and Ib's panel works once its jump does.
4. **The typed name is kept and shown in the messages**, through a save and
   a reset. Doom's Day 2's opening, whole.

And after them, each on its own: the typed name in the menu, the slots, the
battle and the other screens; the symbols page; the face.

## What was not measured

* **The code's size and the time it takes to change pages**: both are
  compared with screens that exist.
* **Real hardware.** Nothing here is new for it: no HDMA, no sprites.
* **The 2015 runtime's second page**, and what it does with a full name
  beyond not taking more.
* Whether a typed name with a space at its end is told from one without it
  by a branch: the space was seen kept, the branch was not tried.

## How it was measured

* **RM2k**: Ib's own `RPG_RT.exe`, Doom's Day 2's and the one RPG Maker 2000
  has been sold with since 2015, under Wine, each on a copy of the game
  whose first map had one automatic page: the screen with each parameter, a
  message with the name and a branch on it. Pressed key by key and captured
  at 320x240. Ib's maps 63 and 139 were played as the game has them, from a
  start next to each panel.
* **The uses**: every command of every page in the ports' `data/`.
* **The mockups and the tiles**: a throwaway program over
  `rm2k-snes-screens`, with its windows, its cursor, its `borders` —which
  cuts the tiles and counts the colours— and the cartridges' font. The pairs
  of text, from `rm2k-snes-text`'s count, which the converter warns with.
* **The room**: each port's `space.json`; the sizes of the code, from the
  `.dbg` of Ib's cartridge.
* **The time**: each screen opened and closed in the test game on snes9x
  and bsnes, counting the frames with nothing lit.
