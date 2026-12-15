# Seraphic Blue, what porting it would take

> **Measured on 2026-12-15** by Aguará, with the tools of the-advocate at
> `dc2d6352` and, past two of the stops, the branch `aguara-seraphic-blue`
> at `003910cd` (two fixes on top of `dc2d6352`), and the ports at `814eebb4`, over the game as downloaded
> (`seraphic-blue.zip`, sha256 `dc2a0290…bb8aa8d2d`). It is a snapshot: the
> numbers are from that day and this file is not updated. The game is not
> in the ports: the project lived on a branch, to measure. Past the stops
> the tools have no fix for, the build ran on a binary made only to
> measure —each stop turned into a count—, never committed. How each number
> was obtained is at the end.

taro left Seraphic Blue —Sakaki's, 2004, the 2006 Director's Cut, made in
**RPG Maker 2000** and played here in its English translation— to see
what porting it would take, as with the seven of
[Other games: the survey](2026-10-05-other-games.md). It is the biggest
game measured so far, and the most built out of pictures: its battles
and its menus are not RPG Maker's but its own, made of `ShowPicture` and
common events. The task is
[`seraphic-blue-what-it-takes-to-port`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/seraphic-blue-what-it-takes-to-port.md).


## Summary

* **It does not build.** Seven stops, one after the other, each the
  whole cartridge: the switches past 2047; a walk of the timer and the
  weather that asked for hundreds of gigabytes; a one-pixel picture; a
  character's pose without a palette; **1,047 big pictures** where a
  byte names 255; a text block past the 512 KB `OP_MESSAGE` reaches; and
  a System whose font colours do not fit a palette. Two were fixed for
  the survey; the rest were crutched to see the next. Past the seventh
  it was not followed, so **how much room it takes was not measured**.
* **Its battle and its menus are not RPG Maker's**: they are a thousand
  common events of pictures —2,000 files, text drawn as pictures, 1–50
  numbers, 28 up at once— that the engine's picture system has no room
  for by two orders of magnitude, and **954 of its 1,200 common events do
  not compile**, almost all for writing to the variable or the switch
  another variable names.
* What is left compiles: **23,961 of the maps' 24,141 pages**.
* Its MP3s are songs since main's `20044e2f`; its 9-byte patch only
  changes the PC's font.


## The game, in numbers

729 maps (ids up to 829), 1,200 common events (9 automatic, 3 parallel),
300 troops and 210 enemies that no battle of RPG Maker ever uses, 15
actors; **5,000 switches and 5,000 variables**, the most the editor
gives. 26,425 pages and common events and troop pages, 403,993 commands. 4,122 pictures (37 MB), 171
panoramas, 84 charsets, 75 chipsets, 269 sounds; `Monster/` is empty.
Music: 81 MIDIs, 49 MP3s and 4 WAV loops.

What the events use, by count: `ControlVars` 58,480, `ShowMessage` and
its continuation lines 73,921 in all, `ConditionalBranch` 32,242, `CallEvent` 26,879,
`ControlSwitches` 26,831, `Wait` 17,260, `ShowPicture` 12,435,
`MovePicture` 4,703, `MoveEvent` 4,680, `Teleport` 3,738,
`EraseScreen`/`ShowScreen` 3,295 and 3,284, `TintScreen` 2,615,
`ErasePicture` 2,090. **There is no `EnemyEncounter` anywhere**: a battle
is a teleport to map 2, "Battle System", and a thousand common events.

**Its `RPG_RT.exe` differs from the `.bak` beside it in nine bytes**, at
offset 442,400: the name of the font the runtime draws text with, from
`RMG2000` —the English RM2k's— to `MS Gothic`. It is the translator's
choice of a monospaced font; it changes nothing the console does, which
draws with its own font (`[text] font`).

**The zip** carries two panorama names, `Ep30_屋上遠景.png` and
`Ep37_青空.png`, mangled in its central directory —Shift-JIS bytes
flagged as UTF-8— and right, in UTF-8, in their local headers: `7z` and
Python's `zipfile` refuse them, and the survey named each file by its
local header. `advocate import` read the unzipped folder in 9 seconds.
Besides those two names, the game's own strings carry Japanese the
translation left: 1,528 of the 73,921 message lines (decoded as
Windows-1252, as every RM2k string is), a `ChangeSystemGraphics` to a
System called `システム` that the game does not have, and 60 pictures
named in Japanese that are not in `Picture/`.


## Building

`advocate import` reads it whole. `advocate build` stops the cartridge
seven times before it would write a ROM; each stop, in the order the
build meets them, with what got past it:

| # | the stop | got past with |
|--:|---|---|
| 1 | `the game names switch 5000 and the ROM's table holds 2048`: 793 switches past 2047, 23,995 uses | the switches renumbered in the measured copy of `data/` (5,000 named, 1,382 used) |
| 2 | the converter killed for memory past 40 GB: the walk that looks for timers and weather expanded the common events eight calls deep, 35.9 billion commands | fixed, `12e6c44d`: the walk keeps only the bodies that reach what it looks for, 838,978 commands |
| 3 | `map 2: a 320x1 picture centred at (-160, 120) is 256x0 on the console's screen` | fixed, `003910cd`: a picture the scale leaves under a pixel draws nothing |
| 4 | `map 710: wally: colour [9, 9, 10] of pose 3 has no palette entry` | map 710 left out; main's `e56a5da9` fixes a stop with this message, unverified here |
| 5 | `the maps show more big pictures than the 255 the cartridge's table names`: 1,047 | a binary that numbers them modulo 255 |
| 6 | `this ROM's messages are 524344 bytes and the OP_MESSAGE operand is 16 bits, counting by 8 bytes` (where it crossed, not its size) | the same binary without the cap |
| 7 | `the text of the slots and the menu uses 22 colours and 4bpp fits 15` | not followed |

Between 6 and 7, `rm2k-snes-screens` refused the database's terms: the
translation left **81 terms and 12 actor titles in Japanese** —the
battle's and the shops' messages, the stats' names— because the game
never opens RPG Maker's battle or shop. A port writes them in `data/`.

What the converter says with every map but 710, the stops aside: maps 2,
3 and 8 have more events than the 120 the console's RAM holds (135, 124,
204); 117 drawn events on map 2 for a table of 104, and up to 75 on
screen at once for a cache of 22; the common events 113 and 173 copied
into 725 maps; rain possible on all 728, lent a palette on 619.

**What compiles**, from `culprits.json` of the last build:

| | pages | compile |
|---|--:|--:|
| the maps | 24,141 | 23,961 |
| the common events | 1,200 | 246 |
| the troops | 300 | 0 —no battle ever starts one— |

| what stops a common event | uses | alone |
|---|--:|--:|
| `ControlVars` into or from the variable another one names | ~1,950 | 187 |
| `ControlSwitches` on the switch a variable names | 906 | 106 |
| `ChangeEventLocation`, `MoveEvent`, `ConditionalBranch` | ~260 | 13 |

In the maps' pages, 656 of the 1,860 `ShowMessage`s that do not compile
are lines in Japanese with a letter no stand-in has; 121 `ControlVars`
set constants past 16 bits (999,999).


## The picture-built systems

Where RPG Maker would draw a window, Seraphic Blue shows a picture of
one: **its text is drawn into pictures too**. 1,110 of its 4,122 files
are 208x16 names —`AbilityName001`…, `ItemName`, `WeaponName`,
`FrameName`, `EnemyName`, 15 colours each— and 669 are 320x64
descriptions, `AbilityInfo001`…; a list on screen is ten names under ten
numbers, re-shown when the cursor scrolls. 169 files are full screens,
601 more are past the console's plane of objects (256x128 at its scale),
3,301 are small. 4,071 of the files are named by some `ShowPicture`.

### What each screen holds, and how often it changes

Walked as [More pictures at once](2026-10-16-more-pictures-at-once.md)
walked them —each root in order, its calls inlined, `ShowPicture` +1 and
`ErasePicture` −1, the branches as written, which counts high—:

| screen | where | numbers it uses | files | at once (walk) | the busiest frame |
|---|---|--:|--:|--:|---|
| **the battle** | map 2 and common events 109, 110 (main loops), 102, 113, 153, 158, 59 (consoles), ~1,050 bodies in all | 33–45 of 1–50 | 2,013–2,057: 1,834 small, 147 big, 32 full screens | 10–28 | 5,077 picture commands between two `Wait`s in 109; ~206 in the consoles |
| **the menus** | maps 3 (main), 5 (items), 6 (abilities), 12 (upgrade), 19 and 28 (shop), 217 (save), from common event 14 | up to 50 | a 320x240 `Screen_*` under faces, names and descriptions | 9–20 | a page of ten names at a key |
| **the cutscenes** | 212 maps | 1–50 | 492 distinct big pictures: 320x180 "Vis" scenes in `Screen_VisFrame` bars, text as pictures over them | 1–29 | a fade by `MovePicture` per line |
| **the encounter** | common event 173, from every map | 9 (1–20) | `Screen_Black`, `EncountEffect03/04` | 9 | 8 |

The battle's screen, from `BT_BattleSystemSetUP` (77) and the manual's
screenshots: the enemies are **one picture**, number 1, 320x160, drawn
over the backdrop; numbers 9–18 a list of ten 208x16 names, 20 a 320x64
description, 21 the command's 128x16 label, 22–24 the HP meter, 30–35
the elements, 31–44 HP and TP digits (10x16 each); 45–50 the ability
animations, 120x96 to 320x240, **over** number 1. And the console's
frames and labels are not pictures but **events**, each drawing a tile
of the chipset `Battle_str01`: map 2 has 135 events, up to 75 on screen
at once.

### Against what the engine holds

What the console keeps, from [The VRAM split](../internals/vram.md) and
[More pictures at once](2026-10-16-more-pictures-at-once.md): **16
numbers** at once, small pictures in sprites —512 object tiles and eight
sprite palettes shared with the characters, 128 objects, 32 to a line—;
**one big picture**, in BG1 with the map hidden, and no small one over
it; a common event's small pictures as **one set**, cut once for it and
every body it calls, uploaded when shown if it fits beside the map.

* **The battle does not fit in any of those.** Its set —one tree of a
  thousand bodies— is 1,834 small pictures, some 126,000 opaque 8x8 cells
  at the console's scale: 250 times the 512 tiles. One screen of it
  alone is past them: ten names are 10 × 42 tiles and the description 256
  more. It shows two big pictures at once (the enemies and an
  animation) and small ones over both, and up to 28 numbers.
* **The menus** are small pictures over a full-screen one, under numbers
  up to 50: the converter keeps their faces and names off 352 maps for
  sprite palettes and off 187 for VRAM, and 803 pictures on 13 maps are
  under numbers past the 16.
* **The cutscenes** are a big picture with small text over it; 96 go to
  the background layer over a black screen and show, the rest not, and
  their 492 distinct big pictures pass the 255 a byte names (below).
* **The encounter**, the only common event the converter copies into the
  maps for its pictures (725 of 728), fits on none: "the map has no room
  for them besides its own".

**What would carry them** is not more slots. The pictures that are text
are the database's names and descriptions drawn in a font: the road the
ports already have is a window of text —[`ShowWindow`, the `@window`
comments](../decisions/show-window.md), which Desert Nightmare's
menus use— in a fork of the common events, the battle's console and every
list with it. That is a port's own rewrite of about a thousand bodies,
not a feature of the engine. The cutscenes ask for the one the engine
priced in [More pictures at once](2026-10-16-more-pictures-at-once.md)
as option 4, small pictures over a big one. The enemies and the
animations ask for two big pictures at once.


## The first minutes, against RPG_RT

Played with the 2015 `RPG_RT` of the game's own folder under Wine —the
original runtime asks DirectShow for the MP3s and stops with "Not
implemented" there, so in that copy the MP3s were silent WAVs of the same
name—, tapping Enter:

* **The title** is `Title05` with the game's own System behind its three
  options ("Birth of Blue", continue, quit).
* **The first minutes are all cutscenes**: lines of text drawn as
  pictures over a sky picture, framed 320x180 between two black bars;
  a man on a hill, his messages in the bottom bar; the "Seraphic Blue
  2004/2006 Director's Cut" credits; Fritz and a colleague on a bridge;
  more text over black; the gate, its guards, Doris and the Lady in Blue;
  a laboratory and a corridor. No battle and no menu come up in them:
  what those look like was taken from the screenshots of the game's own
  manual (`Manual/image`).
* Every one of those scenes is a big picture —the frame, the sky, the
  backdrop— with text pictures over it: what the engine has no room for
  (above). The cartridge that would show them was not built, so
  the console was not compared.


## The music

49 of the songs are MP3s straight in `Music/` (192 kbps, 2 h 19 min in
all, 1.48 GB as MSU-1 tracks), 81 MIDIs and 4 WAV loops
(`SEearthquake`, `SErain`, `SErain2`, `SEsea`). No name is both a MIDI
and an MP3. The game's own `RPG_RT` plays an MP3 from `Music/` as
it plays a WAV —it needs no patch, and the game has no `Harmony.dll`—.

At `dc2d6352` the tools look for `.mid` and `.wav` only, so those 49
songs are songs with no file: no track, silent with the `.msu` too.
Cardón's `20044e2f`, "An MP3 in Music/ is a song", made for Ib and on
main since the same day, is exactly what this game needs: with it each one gets its MSU-1
track, decoded with ffmpeg, as Desert Nightmare's MP3s behind their
`.link.wav` already do. Without the MSU-1 they stay silent, as every
recording does; the 81 MIDIs play on the SPC700 either way. This survey
did not build the tracks.


## What stops it, in order of what each fix unblocks

1. **Writing to the switch or variable another variable names**: it
   is the battle, the menus and the encounters —954 common events—.
   `ControlVars`' half is Tijereta's
   [`controlvars-into-the-variable-another-one-points-to`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/controlvars-into-the-variable-another-one-points-to.md),
   for The Longing Ribbon; the switches' half is not taken yet.
2. **Switches past 2047**:
   [`a-game-that-names-switches-past-2047-is-refused`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-game-that-names-switches-past-2047-is-refused.md).
   Stops everything; renumbering in `data/` gets past it for a port.
3. **The big pictures a byte names**:
   [`more-than-255-big-pictures-stop-the-cartridge`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/more-than-255-big-pictures-stop-the-cartridge.md).
   Stops everything; four times past.
4. **The text block**:
   [`seraphic-blue-s-messages-pass-the-512-kb-op-message-reaches`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/seraphic-blue-s-messages-pass-the-512-kb-op-message-reaches.md),
   taro's choice between a wider step and a wider operand.
5. **The System's font colours**, Calandria's
   [`a-system-whose-font-colours-are-gradients-does-not-fit-the-menu-s-palette`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-system-whose-font-colours-are-gradients-does-not-fit-the-menu-s-palette.md)
   for Alter Aila, met here too.
6. **Map 710's pose**:
   [`a-character-pose-without-a-palette-entry-stops-the-build`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-character-pose-without-a-palette-entry-stops-the-build.md),
   probably already fixed by `e56a5da9`.

With all of them fixed the cartridge would build and its maps would
walk; **the game would still not play**, because its battle and its
menus are pictures the console has no room for (above). That is the
size of the port: a rewrite of the battle's and the menus' common events
in what the console has —`ShowWindow` and its text, one big picture—, or
an engine with room for two big pictures and small ones over them. Not a
list of fixes.


## How it was measured

* **The data**: `just dump` —`advocate import`— over the unzipped game;
  the counts, with throwaway scripts over its JSON: commands by code, the
  switches and variables each command names, pictures by size on the
  console's scale (`ShowPicture`'s file, its zoom).
* **The picture walks**: each root —a map page, a common event— in order,
  its `CallEvent`s inlined to eight deep and memoized by body, `ShowPicture`
  +1 and `ErasePicture` −1 by number, every branch taken; "the busiest
  frame" counts the picture commands between two `Wait`s. It counts high
  on purpose: it is what the converter has to plan for, not what a
  player sees.
* **The build**: `just build` in the port's project, with the tools'
  output in `build/release/converter.log`; each stop was crutched in the
  measured copy —switches renumbered in `data/`, maps excluded— to see
  the next. Every number of "what the converter says" is counted from
  that log, with every map but 710.
* **The original**: the game's own `RPG_RT` under Wine, its window
  captured every few seconds.
* **The patch**: `cmp` of `RPG_RT.exe` against `RPG_RT.exe.bak`.
