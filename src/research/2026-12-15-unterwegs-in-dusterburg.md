# Unterwegs in Düsterburg: what porting it would take

> **Snapshot from 2026-12-15**, at the-advocate `dc2d6352` and the ports
> `814eebb4`, plus what this survey changed on the branches `chaja-uid`
> of both —the-advocate `fa416e60`, `46928dec`, `0bf2118c`, `5d96b882`
> and `bf44ca63`, merged with `73b4f5bd` in `8d5d5d24`; the ports
> `29ed2de4`—. The room and the first minutes were measured there; with
> the later main merged in, `e53e40b6`, the build stops earlier (see
> section 1). By Chajá, for
> [`unterwegs-in-dusterburg-what-it-takes-to-port`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-what-it-takes-to-port.md).
> It is a measurement, not a port: nothing of it is merged into the ports,
> and the game is in no repository. How each number was taken, at the end.

Unterwegs in Düsterburg 1.3, in its English translation: a long RPG Maker
2000 game, with battles, by far the biggest measured so far. 356 maps,
5,000 switches in its database, 320 variables, 333 MIDIs, 250 items, 140
enemies, 160 troops, 879 faces in its messages. The question is the one
the [survey of seven games](2026-10-05-other-games.md) asked: does it
build, what does the engine not compile or stop on, how much room does it
take, and how do the first minutes play against RM2k.


## Summary

* **It builds only with a crutch, and does not play.** After four fixes
  in the tools, 48 maps left out, a copy of the game with 23 songs
  replaced, and the MSU-1 required, a cartridge comes out; it does not get
  past its first question, which shows other messages' text as its
  options and never ends.
* **Size is what it breaks first**: switches past 2047, 14.8 MB of data
  against the cartridge's 8.3, the songs' sounds past one bank, more than
  255 big pictures, an actor with 757 HP. The tools held each of these
  for games half its size.
* **Its own window is two pictures**: the game turns RM2k's window
  transparent and draws a frame behind every line, 3,909 calls to six
  common events, and on about 280 maps the converter has no room for it.
  It is the same pattern as Desert Nightmare's, Alter Aila's and Ib's.
* **What compiles is most of it**: 28,519 of the 29,005 map pages. What
  is left out is in its battles: 200 of the 866 troop pages compile, most
  of the rest for the faces the bosses talk with.
* **Four small, general fixes were made** on the branch, each verified;
  the rest is drafts in the tasks, `game: unterwegs-in-dusterburg`, each
  found in the survey task.


## 1. Importing and building

`advocate import` reads it whole in two seconds: 356 maps. Its letters
are Latin-1 —ü, ö, ä, ß in the English messages too, from the German
names—, which the engine already writes. Its 25 backdrops in `.xyz` were
converted once in the copy's dump with EasyRPG's `xyz2png`, as The Way
did; two of them, `4-gang` and `xelram-villa`, also carry a PNG, which
RPG_RT reads first, and keep it.

**The project** is The Way's with what is this game's: the start map is
41, the tree's, where the intro runs; a fallback backdrop; baked and
decorative events, as A Blurred Line and Vampires Dawn have them, because
45 maps have more than 120 events. The debug screen is off: with this
game's System its windows take 390 tiles, and its layer names 256.

**Every build stopped at the first thing that did not fit**, one after
another, and each is a draft. In the order they came:

| stop | where | what was done |
|---|---|---|
| switch 4002 past the 2048 the ROM held | the whole game: 1,279 switches past 2047, seven of nine parallel common events | **fixed**: the table reaches RM2k's 5000 |
| more than 1024 tiles in a map's picture | maps 200, 216 | left out |
| a pose's colour without a palette entry | maps 246, 266 | left out; fixed since in main, by `e56a5da9` |
| no VRAM layout: the window, a panorama in mode 1, none at all | 15 maps, 2 and 4 beside the first walked and 17 in the intro among them | left out |
| a band past BG2's reach | map 56 | left out |
| more than 255 big pictures in the cartridge | about 440 over 141 maps | nine cutscene maps left out |
| more than 16 substituted blocks | maps 35, 36, 157 | left out |
| the debug screen's windows | the whole game | the screen off |
| `.xyz` backdrops | 25 images | converted in the dump |
| a band of more than 255 cells: the window pictures | 16 maps | left out |
| an actor past 655 HP | actor 7, 757 | **fixed**: the check was stale |
| the songs' sounds past one bank: 76,884 B | the whole game | 23 songs replaced in a copy |
| the data past the cartridge | the whole game | the MSU-1 required |
| `MSU_MISSING` with 128 bits for 150 songs | the whole game | **fixed**: 256 |

**With the later main merged** (`e53e40b6`, 52 commits of engine fixes
of 2026-12-15), maps 246 and 266 go through, and the build stops before
the packing, at the audio: `the .msu sound effect tables go over a bank:
94546 B`
([`unterwegs-in-dusterburg-the-msu-sound-effect-tables-pass-a-bank`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-the-msu-sound-effect-tables-pass-a-bank.md)),
which the same maps passed before; which commit of the 52 is not
bisected. The room below is the earlier build's.

Two fixes made the stops come faster: the converter **names every map
that stops**, not only the first, both in Wally and in the pictures,
layers and battles, so a game with many no longer takes a build per map.

**Room**, with 308 of the 356 maps and the MSU-1 required:

| | |
|---|---|
| data banks used | 126 of 126, 64 in the slow 4 MB |
| free | none |
| in the `.msu` | 1,635 pieces, 8,369,497 B |
| bank 0 | 2,091 B left |
| bank 1 | 155 B left: the tightest |
| `BSS` | 17 B left |
| texts | 364,868 B of 524,288 |

The `.block`s the build asks for add up to 14.8 MB: map tiles 2.76 MB,
big pictures 2.57, poses 2.53, message faces 1.04, samples 0.74,
panoramas 0.52, the rest under half a megabyte each. Without the MSU-1 it
does not link. **How the game is carried is taro's**, as it was for
Vampires Dawn
([`unterwegs-in-dusterburg-the-game-does-not-fit-the-cartridge`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-the-game-does-not-fit-the-cartridge.md)).


## 2. What does not compile

From the build's `culprits.json`, each page read in the game, the maps
left out included:

| kind | pages | compile | culprits |
|---|--:|--:|---|
| maps | 29,005 | 28,519 | `SimulatedAttack` 188 (maps 19 and 208), `MoveEvent` 274, `TileSubstitution` 156, `ShowBattleAnimation` 109, `ChangeEventLocation` 88, `ConditionalBranch` 78, `FlashSprite` 66, `OpenMainMenu` 8 |
| common events | 115 | 109 | `MoveEvent` 6, `ChangeEquipment` 4 |
| troops | 866 | 200 | **`ChangeFaceGraphic` 1,348 on 570 pages**, `ChangeBattleBG` 45, `ConditionalBranchB` 58 |

None of the culprit map pages is on the first maps. Most of the map
culprits are on maps left out for other reasons —208, 35, 99, 36, 122,
220—. **The battle's talk is what is lost**: a boss's page sets a face
and speaks, turn after turn, and in a troop page `ChangeFaceGraphic` does
not compile
([`unterwegs-in-dusterburg-change-face-graphic-in-troop-pages`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-change-face-graphic-in-troop-pages.md)).
Troops 98 and 99 have ten members, and a battle holds eight.


## 3. The four fixes

**The switch table reaches RM2k's 5000.** `compar_table`, the parallel
common events' table, kept the byte of the switch table a switch is in in
a byte: the one reader that capped it at 2048. Every other reader
already indexed it at sixteen bits. Now the entry carries a word, seven
bytes, and `SWITCH_TABLE_MAX` is RM2k's 5000, with a test each in the
event compiler and the emission.

**The converter names every map that stops**, in Wally and in the
pictures, layers and battles, with a test.

**An actor past 655 HP no longer stops the build.** The check guarded
the healing's `rate * hp_max` in a word; both of the ROM's healings
stopped overflowing, the battle's on 2026-10-04, and the check stayed.

**`MSU_MISSING` has a bit for each of 256 songs**: it had 128, and this
game plays 150.

The switch table and the naming each came with tests, the switch
table's emission seen red first; the HP check and `MSU_MISSING` with no
new test: one only took a refusal away, the other is checked by its own
`.assert`. The branch with main merged, `e53e40b6`, ran
the crates `mapdata` and `events`, the tools' `just test` and the test
game with its tools: the test game's only two reds are in `test_retro.py`,
two tests of the bsnes core's audio queue that came with main that day
and ask for a patched core this machine did not have yet; nothing of the
switch table or the songs. A Blurred Line's suite was not run, so the
switch table's new entry —seven bytes, for ABL's parallel common
events too— is covered by the test game alone.


## 4. The first minutes against RM2k

The original runs under Wine with its own `RPG_RT.exe` and `Harmony.dll`,
with no RTP. New Game asks three questions over a picture of the three
heroes —"Movement Speed", "Measure time with clock?", "Play Intro?"—, and
the intro plays on its own: pictures over a storm, the castle wall,
faces in the boxes, a credits roll; then the hero wakes in a forest with
a wolf beside him, on map 1, with control.

The cartridge, in snes9x with the ports' harness, **does not get past
the first question**. The picture of the heroes is not drawn; the box
says "Movement Speed", and under it, where "Slow" and "Fast" should be,
it shows pieces of other messages —a German shop line, "It won't take
long… we're just looking"—. A never moves the page on, and tapped for
30,000 ticks the question opens again and again on map 41. The page is a
parallel one, and the question and its choice are one box; the draft has
the leads
([`unterwegs-in-dusterburg-the-first-question-shows-other-text-and-loops`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-the-first-question-shows-other-text-and-loops.md)).

Past it the intro would go through map 17, left out for VRAM, and the
first map walked, 1, has 2 and 4 beside it, both left out.


## 5. What its own pieces ask for

**Its window.** The game's dialogue is common events 34 to 41: a
transparent window over two pictures, `xrahmen` and `xfarbe`, in three
sizes. On about 280 maps they are not drawn, and on 16 they stop the
build. Desert Nightmare's was turned into the game's System in the port's
data, taro's choice
([`unterwegs-in-dusterburg-the-message-window-is-two-pictures`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-the-message-window-is-two-pictures.md)).

**Its music.** 333 MIDIs, the most of any game measured. On the
SPC700 the songs' sounds pass the one bank their table has, so the game
as it comes does not build
([`unterwegs-in-dusterburg-the-music-s-sounds-pass-one-bank`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-the-music-s-sounds-pass-one-bank.md));
on 14 maps their songs do not fit the ARAM together and are uploaded when
played.

**Its fonts**, `Font/RM2000.fon` and `RMG2000.fon`, are its own, made in
2008, not RM2k's stock ones. The engine draws its own font, so they do
not reach the console.

**Its battles**: 140 enemies, 160 troops, 755 troop pages with code. The
battle builds: its battlers, backdrops but one (`battlelair`, in neither
the game nor the RTP) and animations, shrunk to 64 pixels. What is lost
is the talk, section 2, and the battle animations on 76 troop pages
(`ShowBattleAnimation_B`).

**Its pictures**: some 440 shown as big ones across 141 maps, against a
table of 255; the cutscenes are made of them.


## 6. Where to go

If it is ported, in this order: **the first question**, which stops the
game at its first screen and may be any parallel page's choice; **how the
game is carried**, taro's; **the songs' sounds in more than one bank**,
without which the game as it comes does not build; **the window
pictures**, which are its every line of dialogue; then the map stops
—more than 255 big pictures, the bands, the substitutions, the 1024
tiles, the VRAM layouts—, each of which costs maps; and **the faces in
the troop pages**, which are its bosses' talk.


## How it was measured

* **The game**, unpacked from its `.rar`; a copy with its 23 heaviest
  songs replaced by `Inn1.mid`, as `GAME_DIR`. A project on the ports'
  `chaja-uid` branch, `unterwegs-in-dusterburg/`, without the game: its
  README says how to remake `data/`, the `.xyz` included, and which songs.
* **The stops**: `just build` in `unterwegs-in-dusterburg/`, again after
  each exclusion or fix, with the branch's tools installed locally.
* **The pages and the losses**: the build's `culprits.json`, through
  `just culprits`, and `degradations.json`, counted by kind.
* **The room**: `just space`, and the `.block`s of `mapdata.inc` and
  `musicdata.inc` summed by label.
* **The switches, the window's calls, the songs' notes**: throwaway
  counts over `data/` and the MIDIs.
* **The first minutes**: the original under Wine with Enter tapped and a
  capture every few seconds; the cartridge with the ports' game harness
  (`tests/games.py`), A every 8 ticks and then by hand, a capture every
  600 and every 60 ticks.
