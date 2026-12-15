# Alter Aila, what porting it would take

> **Measured on 2026-12-15** by Calandria, with the tools of the-advocate
> at `dc2d6352` —and, past the pictures' table, `dc2d6352` plus
> `8b76e509`, "The pictures' table writes the same objects and colours
> once", on the branch `calandria-alter-aila`— and the ports at
> `814eebb4`, over the game as downloaded (`alter-aila.rar`, sha256
> `450dc0bc…df11a7f36`). It is a snapshot: the numbers are from that day
> and this file is not updated. The game is not in the ports: the project
> lived on a branch, to measure, and the cartridge was built from a copy
> retouched past each stop, which is not a build to play. How each number
> was obtained is at the end.

taro left Alter Aila —Ming Hin Tam's (Neo Kuriyo), 2007, made in **RPG
Maker 2003**, in English— to see what porting it would take, as with the
seven of [Other games: the survey](2026-10-05-other-games.md), with
[Zounds](2026-10-15-zounds-an-rpg-maker-2003-game.md) and with
[LISA: The First](2026-12-15-lisa-the-first.md), the other 2003 games.
The task is
[`alter-aila-what-it-takes-to-port`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/alter-aila-what-it-takes-to-port.md).


## Summary

* **It imports as it comes, and builds only with crutches.** Every image
  is a PNG and the game asks for no RTP. The converter stops ten times
  before it builds: two maps that do not fit VRAM, the System's font
  twice, the pictures' table, three numbers past sixteen bits, and a
  troop of eight battlers. One of them was fixed in the tools on the
  branch; the rest were got past in a copy.
* **Its battle is a battle system of its own, written in troop pages,**
  and the engine's battle runs almost none of it. Each of the twelve
  actors has one command of its own —Analyze, First Aid, SiphonShot…—,
  and what it does is a troop page on "actor N used command M", RPG
  Maker 2003's condition: **1,418 of the 1,839 troop pages**, the same 13
  copied into every one of the 109 troops, some seven in ten of the
  game's commands. The engine leaves every one of them out.
* **The patched `RPG_RT.exe` is no patch**: the code is byte for byte
  RPG Maker 2003 1.06's; a resource editor swapped the splash screen,
  `LOGO1`, for one that names this game instead of the author's previous
  one. Nothing in the events depends on it.
* **It takes 107 of the 126 data banks**: 1 whole bank free and 18
  halves. The tightest is bank 1, with 641 bytes, the runtime's code as
  in every port. Most of it is the maps' tiles; the troops weigh little
  only because 1,689 of their pages do not compile.
* **The first minutes stop at once**: the title is the same as RPG_RT's,
  and New Data lands on a black map 1, because the page that sets up the
  whole game does not compile. Started past it, on the prologue, the
  arena's speeches look like the original —the game's own picture frame,
  faces, coloured names— until a box on map 259 stops typing and never
  closes.
* **What stands between it and playing**, by what each unblocks: the
  start page (the whole game), the troop pages on a command (every
  battle), the decision-key branch (382 map pages), the 2003 class and
  command changes, the message frame on 97 maps, and RPG Maker 2003's
  numbers —9,999 HP, 300,000 experience—.


## The game, in numbers

302 maps, all in the tree; the start is map 1 "Start". 45 actors —twelve
playable, named after colours, the rest save-file chapter names and
monsters' names—, 90 classes, 210 enemies (127 used), 180 troops (109
with enemies), 92 common events with code. **220,606 event commands** in
6,375 pages with code: 4,515 on maps, 92 common events and **1,768 in
troops**. The troops hold most of it: 51,099 of the 55,150 `ControlVars`,
all 21,267 battle branches, 9,084 `ChangeCondition`, 6,092
`ChangeMonsterHP`.

The folders: 22 MIDIs and 15 WAVs of music, 97 sounds, 182 pictures, 29
panoramas, 107 monsters, 107 battle animations, 26 frames; every image a
PNG. `RPG_RT.ini` says `FullPackageFlag=1`. `advocate import` reads it
whole.

**RPG Maker 2003-only commands**: `CallCommonEvent` 2,114 (all in
troops), `ChangeClass` 283 and `ChangeBattleCommands` 108. No
`ForceFlee`, `EnableCombo`, `ToggleAtbMode`, `OpenLoadMenu` or
`ExitGame`. **Messages**: 17,016 lines, 10,112 with an escape —`\c`
15,703, `\v` 4,929, `\.` 4,170, `\s` 3,688, `\<`/`\>` 3,651, `\n` 3,154,
`\|` 1,396—; `ChangeFaceGraphic` 1,693. **Battles are events**: 1,276
`EnemyEncounter` with their victory and escape branches; no random
encounters were counted.


## The patched executable

`RPG_RT.exe` and the `RPG_RT.exe.bak` beside it are both RPG Maker 2003's
runtime, `FileVersion 1.0.6.0`. Their sections are the same size, and the
code, the data, the imports and the relocations are byte for byte equal:
of the 36,901 bytes that differ, 36,895 are in `.rsrc` and 6 in the PE
header —the resource directory's size and the checksum—. In `.rsrc` a
single resource differs, `XYZ/LOGO1`, the 320x240 picture RPG_RT shows
before the title. Both copies are the author's "Warning" disclaimer: the
`.bak`'s says "9th Life is copyrighted 2006 to Ming Hin Tam", the patched
one "Alter A.I.L.A. is copyrighted 2007"; the rest of the text is the
same.

So it is **no known patch** —not DynRPG, not the Ineluki key or MP3
patches, not a version update, not a custom battle system—, the game's
events use nothing from it, and the ExFont is the stock one in both. A
port would show the disclaimer as an image before the title, or not at
all: the tools do not read executables.


## Building

`advocate import` and `advocate build` with a neutral `advocate.toml`.
Each stop, and what got past it, in order:

| # | stop | what it is | got past by |
|--:|---|---|---|
| 1 | map 226 "Heaven" | 280x200 cells, 859 background, 795 sprite and 222 upper tiles: no layout leaves room for the message window | leaving it out |
| 2 | map 228 "Heaven Kingdom" | no mode 1 layout holds its 750 panorama tiles with the rest | leaving it out |
| 3 | the System's font | "row 6 of System colour 0 has 3 distinct colours": rows one 15-bit step apart, invisible | each row its most common colour, in a copy |
| 4 | the menu's text | "uses 19 colours and 4bpp fits 15": the font colours are 12-row gradients of up to 9 steps | each odd row the colour of the row above, in a copy |
| 5 | the fallback backdrop | the toml's | the game's own |
| 6 | the pictures' table | "map 173: the pictures' table passes 64 KB" | **fixed in the tools**, below |
| 7 | troop 176 | "gives 125000 experience and the ROM adds it in sixteen bits" | experience and gold cut, HP to 65,535, in a copy |
| 8 | troops 154, 170, 171 | "shows 8 distinct battlers and the battle has palettes for 7" —one is a blank— | the blank without a battler, in a copy |
| 9 | actor 1 | "has 736 HP and the ROM's healing computation is sized for 655" | every HP entry cut to 655, in a copy |
| 10 | item prices | `ca65`: "Range error (400000 not in [0..65535])" on `item_price` | prices cut to 65,535, in a copy |

Every other map converts. **The pictures' table**: Alter Aila draws each
message as a transparent window over two pictures, `MsgBoxFrame` and
`MsgBoxBack`, and `picture_tables` wrote each map's copy of their objects
and colours again until the table, read through 16-bit offsets, passed
64 KB at map 173. The console reads them only through the entry's two
offsets, so on the branch `picture_entry` writes each run of bytes once
for the whole table and points every entry at it, with a test that was
seen red before.

Stops 3, 4 and 7 to 10 are RPG Maker 2003's ranges against the engine's,
which RPG Maker 2000's games had not reached: actors to 9,999 HP and
level 99, enemies to 99,999 HP, troops giving 300,000 experience, items
costing 400,000, font colours with many steps. Stop 10 is the todo
[`an-enemy-with-32-bit-numbers-breaks-the-assembler`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/an-enemy-with-32-bit-numbers-breaks-the-assembler.md),
whose "Done" already names prices.

**Space**, `just space` over that cartridge:

| | |
|---|---|
| data banks | 107 of 126 used, 45 in the slow 4 MB |
| free | 1 whole bank (0 fast), 18 halves |
| gaps | 31,392 B in the used ones |
| bank 0 | 2,355 B |
| bank 1 | 641 B, the tightest |
| far RAM | 1,339 B |
| texts | 127,283 of 524,288 B |

The maps' material is 2,697 KB in LZ2 —their tiles 1,690 KB, the
sprites' 394 KB— and the blocks shared between maps 424 KB. The battle's
code is small only because almost none of it compiles; the 1,418 pages on
a command, compiled as they are, would not fit in the bank and a half
left. Sharing them across troops —they are the same 13 in 109 troops— is
what would make them fit.


## What compiles

`culprits.json` of that cartridge: **maps 8,911 of 9,342 pages; common
events 73 of 106; troops 150 of 1,839**, 1,489 of them on a trigger the
ROM cannot look at.

| section | family | pages it keeps out | draft |
|---|---|---|---|
| troops | a page on an actor's command | 1,418 | [`troop-pages-on-an-actor-s-command-never-run`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/troop-pages-on-an-actor-s-command-never-run.md) |
| troops | `ControlVars` on an enemy's parameter; the branches on a monster's target and an actor's command | about 760, 109 alone | [`troop-pages-that-read-an-enemy-s-parameters-do-not-compile`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/troop-pages-that-read-an-enemy-s-parameters-do-not-compile.md) |
| maps | `ConditionalBranch` type 8, "started by the decision key" | 382, each alone | [`a-branch-on-the-decision-key-does-not-compile`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-branch-on-the-decision-key-does-not-compile.md) |
| maps, commons | `ChangeClass`, `ChangeBattleCommands` | 12 map pages and 9 common events, the start page among them | [`changeclass-and-changebattlecommands-do-not-compile`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/changeclass-and-changebattlecommands-do-not-compile.md) |
| maps | message boxes | 23 pages, always with others | — |
| maps, commons | `EndEventProcessing` | 15 | compiles on Cardón's `cardon-ib` |
| maps, commons | `EnterHeroName` | 10 | — |
| maps | ranges of switches past 64, of variables | 9, map 1's among them | [`alter-aila-the-start-page-does-not-compile`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/alter-aila-the-start-page-does-not-compile.md) |
| maps, commons | `ChangeEquipment` | 17 | — |
| maps | `ChangeSystemSFX` | 4 | — |

**The one page that matters most is map 1's**: "Initiate", the autostart
page that adds the twelve actors, gives items, sets levels and classes,
calls the common events that set the hero's graphic, and teleports to the
prologue. It has two switch ranges past the compiler's `MAX_RANGE` of 64
(1–216 and 234–320), a variable range (1–100), twelve `ChangeClass` and
two `ChangeEquipment`. Without it nothing of the game happens.

**What the converter does with less**, from `degradations.json`: the
message frame not drawn on 97 maps —47 for lack of VRAM for its 269
tiles, the rest for lack of sprite palettes—, so the text floats over the
map there
([`alter-aila-the-message-frame-is-missing-on-97-maps`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/alter-aila-the-message-frame-is-missing-on-97-maps.md));
630 `ShowPicture` not shown; 401 battle animations not played; 960
warnings of a `ChangeSystemGraphics` that changes only the window; 254 events left out of
map 41, which has more than the console's 120; 123 escapes dropped.


## Battles: RPG Maker 2003's against the engine's

What Alter Aila set up, read from the database and seen in RPG_RT's
battle test under Wine (troop 3, three Drones):

* **The layout**: the ATB with gauges, side view, a small command window.
  Each actor has a battler set of its own and its face, with two gauges,
  in the status row.
* **The commands**: each actor has Attack, *its ability*, Inventory,
  Guard and Escape. Of the fourteen named abilities seven are of type
  `attack`, six `special` and one a skill set (P.Kinesis). The classes are weapons, and the
  "Weapon Check" common events swap class and commands by what is
  equipped.
* **The troop pages**: every troop with enemies opens with a nameless,
  blank placeholder enemy and brings the real ones in hidden, shown by
  `ShowHiddenMonster`. Its 15 to 26 pages are the same in every troop:
  one per actor and ability on `command_actor` —read the target's numbers
  into variables, branch on them, show the analysis or the heal, change HP
  and conditions by formula—, an MP regeneration and a dodge on turns, and
  the troop's own on HP or a switch.
* **The numbers**: actors from 458 to 3,377 HP at the start and up to
  9,639 at level 99; 30 enemies past 9,999 HP or 16-bit experience; items
  up to 400,000.

| 2003 thing | Alter Aila | the engine's battle | |
|---|---|---|---|
| ATB, side view, battler sets | yes | turns by agility, front view, the monsters' pictures | a look, not the story |
| each actor's own command | 12 | the 2000 battle's five, named from the battle commands by type | [the command window](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-2003-actor-s-command-window-is-the-2000-one.md) |
| troop pages on an actor's command | 1,418 | left out: every ability is lost; the `attack` ones become a plain attack | the draft above |
| enemy parameters and battle branches in pages | ~760 pages | do not compile | the draft above |
| `CallCommonEvent` in a troop page | 2,114 | compiled, as a paste of the common event | done for Zounds |
| `ChangeClass`, `ChangeBattleCommands` | 391 | do not compile | the draft above |
| HP past 655, experience past 16 bits | throughout | refused | [655 HP](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/an-actor-past-655-hp-stops-the-converter.md), [experience](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-troop-s-experience-past-sixteen-bits-stops-the-converter.md) |
| eight battlers in a troop | 3 troops | refused | [eight battlers](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-troop-with-eight-battlers-stops-the-converter.md) |

**The gap is the opposite of Zounds'.** There, the 2003 part was 36
escape pages the console's Escape stood in for; here it is the game's
battle design. Degrading to the 2000 battle as it is leaves each actor
with Attack and Inventory, the abilities gone, and the analysis, heals and
damage formulas the pages compute never run. Making the pages run needs
the battle to know which command an actor chose, the command window to
list each actor's own, the enemy-parameter operands, and room for the
pages, which only fits if the 13 shared pages are compiled once and not
per troop.


## The first minutes

RPG_RT 1.06 under Wine, against the cartridge in snes9x (and bsnes where
said), tapping A as the ports' boot test does:

* **The title** is the same: the logo, the menu, the author's line.
* **New Data**: RPG_RT runs map 1's set-up and lands in an arena, map 14
  then 258: Kugar on a screen speaks to the teams, in the game's own
  frame —two pictures— with his portrait and his name in red; the team
  talks; each actor's ability is introduced with a picture card; then
  control, a tutorial corridor and a city. **The cartridge lands on map 1
  black**, the hero invisible and in control, and nothing else happens:
  the set-up page does not compile.
* **Started on map 14** with actors 1 to 3 —a second cartridge, to look
  past it—, the arena plays as in RPG_RT: the frame, the faces, the
  coloured names, the boxes. The leader is invisible, since its graphic
  comes from the set-up, and the screen's picture is missing. On map 259,
  in the ability introductions, a box whose last line ends in
  `\|\|\|\|\^` stops typing before its last letter and never closes, in
  snes9x and bsnes alike
  ([`alter-aila-a-box-ending-in-waits-and-a-close-stays-open`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/alter-aila-a-box-ending-in-waits-and-a-close-stays-open.md)).
* **The battle** was seen only in RPG_RT's battle test; no battle was
  reached on the cartridge.


## What it would take

In order of what each step unblocks:

1. **The start page**: the two switch ranges —a range opcode, or a
   larger `MAX_RANGE`—, `ChangeClass` and `ChangeEquipment`. Without it
   nothing of the game happens.
2. **RPG Maker 2003's numbers**: HP to 9,999, experience and prices past
   sixteen bits, the System's gradient fonts, eight battlers. Each stops
   the converter; together they are what any 2003 game with its own
   balance will bring.
3. **The decision-key branch**: 382 map pages at once, and RM2k's, not
   2003's.
4. **The battle**: the command a troop page is conditioned on, each
   actor's own command window, the enemy-parameter operands, and the troop
   pages shared and not copied per troop. It is the bulk of the work, and
   without it the game's battles are a shell.
5. **The message frame** on 97 maps, and the box that never closes.

The question of whether it is worth it is taro's, in the drafts that
carry one: [the troop pages on a
command](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/troop-pages-on-an-actor-s-command-never-run.md),
[the gradient fonts](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-system-whose-font-colours-are-gradients-does-not-fit-the-menu-s-palette.md)
and [the message frame](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/alter-aila-the-message-frame-is-missing-on-97-maps.md).


## How it was measured

Throwaway scripts, each with what it does at the top, in the measuring
agent's scratch:

* `census.py`: every command of `data/` by code, in maps, common events
  and troops, and the message escapes. `actors.py`, `battle.py` and
  `troop.py`: the actors' commands and classes, the troops' members,
  conditions and calls, a troop's pages printed. `mapev.py`: a map's
  pages printed.
* The executable: its sections with `objdump -h`, a byte comparison per
  section, and the resource tree walked with a small PE reader; `LOGO1`
  decoded as XYZ (`XYZ1`, width, height, a zlib stream of a 256-colour
  palette and the indices).
* The build: `just dump`, `just build`, `just space` in an `alter-aila/`
  project of the ports, with `GAME_DIR` at the game unpacked and copied.
  `exclude_loop.py` built, read the converter log's last line, left a map
  out when the stop named one, and built again; the other stops were got
  past by hand: `flatten_ink.py` and `pair_ink.py` over the two Systems,
  `cap_numbers.py` over the enemies, and the actors' HP, the prices and the
  placeholder's battler edited in the project's `data/`. The tools of the
  branch installed locally with `just install-local .local-tools
  advocate`.
* The pages: the build's `culprits.json` and `degradations.json`, grouped
  by `culprit_families.py` —`ConditionalBranch` by type,
  `ControlVars` by operand, messages by escape—.
* The play: `boot_caps.py`, the ports' `tests/games.py` `Session`, A every
  16 ticks while the player has no control, a capture every 150 ticks;
  `probe.py`, the same with A every 16 ticks throughout, reading the
  flags that say who holds control. RPG_RT 1.06 under Wine on its own
  Xvfb, keys held with `xdotool`, and `RPG_RT.exe BattleTest ShowTitle
  Window 3 0 0 1` for the battle —easyrpg's `player.cpp` says where the
  troop goes among the arguments—.

What was **not** measured: whether what compiles does what it should past
the arena; any battle on the cartridge; the music, which was built
without MSU-1 tracks; and the tools' change on ABL —only the
`rm2k-snes-mapdata` tests and the test game ran with it—.
