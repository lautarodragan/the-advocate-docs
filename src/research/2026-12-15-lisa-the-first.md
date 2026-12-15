# LISA: The First, what porting it would take

> **Measured on 2026-12-15** by Mulita, with the tools of the-advocate at
> `dc2d6352` and the ports at `814eebb4`, and for the music also with
> `20044e2f` —"An MP3 in Music/ is a song", Cardón's, on the branch
> `cardon-ib`, for Ib—, over the game as downloaded (`lisa.rar`, sha256
> `1c0f9a06…4fa413954`). It is a snapshot: the numbers are from that day
> and this file is not updated. The game is not in the ports: the project
> lived on a branch, to measure. How each number was obtained is at the
> end.

taro left LISA: The First —Dingaling's, made in **RPG Maker 2003**, in
English— to see what porting it would take, as with the seven of
[Other games: the survey](2026-10-05-other-games.md) and with
[Zounds](2026-10-15-zounds-an-rpg-maker-2003-game.md), the other 2003
game. The task is
[`lisa-the-first-what-it-takes-to-port`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/lisa-the-first-what-it-takes-to-port.md).


## Summary

* **It imports and builds as it comes**, on the first try and with no
  crutch: the neutral `advocate.toml` every port starts from, the start
  map and nothing else. Every map page compiles (974 of 974), and 9 of 10
  common events.
* **It has no battles.** No `EnterBattle` in any page, no encounter on any
  map. Its RM2003 battle data is the editor's template, plus one enemy and
  troop, "Marty", never reached. **The gap between RM2003's battle and the
  engine's costs this game nothing.**
* **It takes 10 of the 126 data banks**: 97 whole banks free (51 fast) and
  19 halves. The tightest is bank 1, with 684 bytes, as in every port:
  it is the runtime's code, not LISA's.
* **The beginning plays as in RPG_RT**, step for step and at 15 bits the
  same in snes9x and bsnes: the room, the corridor, the stairs, Marty at
  the television and his "Get back to your room...". What differs is seen
  in three places: the black around the rooms is navy (a brightening tint
  reaching the backdrop), the menu has RM2000's commands where LISA has
  Item and Quit, and **there is no music**.
* **Its music is all recordings**: 21 songs, 13 only MP3s, 5 MP3 and WAV,
  3 WAV loops; no MIDI is played. Without the MSU-1 the game is silent;
  with it, 8 songs at `dc2d6352`, and all 21 with Cardón's MP3 fix.
* **What is left is small and mostly the engine's**: in order of what it
  reaches, the music (every song), the 2003 menu (every time the menu
  opens), the tint on the backdrop (the house, the whole first minutes),
  the Shift key (one common event), a one-colour panorama (one map), the
  2003 experience curve (one number in the menu).


## The game, in numbers

45 maps; one actor, "Girl"; 1,737 event commands in 1,318 map pages, 10
common events and 88 troop pages. 175 files in `Music/` —141 MIDIs, 19
MP3s, 15 WAVs— and 228 in `Sound/`, of which 15 effects are played, all
WAVs. 4 pictures, 17 panoramas (5 used), 116 monsters and 65 battle
charsets (the RTP's). `RPG_RT.ini` says `FullPackageFlag=1`: the game
carries everything it uses, and no RTP is needed. Its runtime is
`Lisa.exe`, RPG Maker 2003's `RPG_RT` 1.08.

What the events use, by count: `ChangeSpriteAssociation` 318 (the
hero's graphic, swapped as a mood), `ShowMessage` 234, `Teleport` 207,
`PlaySound` 167, `ControlSwitches` 128, `MoveEvent` 126, `Wait` 120,
`PlayBGM` 105, `ShowScreen`/`EraseScreen` 71 and 70; then a handful of
each of the rest. Ditto reads the whole game: no chunk is left unknown.


## Building

`advocate import` and `advocate build` with the neutral
`advocate.toml` —the start map 1, "Marty's House"; `party = []`, the
System's is actor 1— built an 8 MB cartridge in 23 seconds, with no
error.

`just space`:

| | |
|---|---|
| data banks | 10 of 126 used |
| free | 97 whole banks (51 fast), 19 halves |
| gaps | 14,880 B in the used ones |
| bank 0 | 2,534 B |
| bank 1 | 684 B |
| bank $C0 / $C1 / $FF | 2,098 / 3,918 / 17,713 B |
| texts | 3,162 of 524,288 B |

Bank 1 is just as tight in the other ports' last builds —The Way 702,
Zounds 636, The Book of Three 726—: it is the runtime, and LISA adds
nothing there. Room is not a question for this game. The `.msu` carries
55 sound effects in 1.3 MB; with the music, 198 MB of tracks.

`just culprits`: maps 974 of 974 pages compile; common events 9 of 10;
troops 0 of 88, all counted as "a trigger the ROM cannot look at" —but
the 88 are the empty default page, with no condition and no command,
which RPG_RT never runs: the report's own wart, already a task,
[`culprits-counts-empty-troop-pages-as-a-bad-trigger`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/culprits-counts-empty-troop-pages-as-a-bad-trigger.md)—.

The converter's 111 degradations, in 8 kinds: 64 `EraseScreen` and
`ShowScreen` zooms done as a fade ([The teleport
transitions](../divergences/the-teleport-transitions.md)); 16 moves of
a picture not done (map 29, a 0.2 s fade of "marty guts2"); 15 events
whose "forbid overlap" is not kept; 9 route steps of transparency, all
or nothing; 2 maps (6 and 12) that send 14 walkers for 12 route slots;
2 translucent events drawn opaque; map 34's ground with 84 tiles fused
into their nearest; and the title's and End Game's windows with 2 and 5
colours merged. And map 32's panorama goes black (below).


## The battles

There are none. A census of every command finds no `EnterBattle`, and
the map tree gives no map an encounter. The 2003 battle data —the battle
layout, eleven battle commands, 18 classes, 32 battler animations, 115
enemies, 88 troops— is RPG Maker 2003's template, untouched but for
enemy 1 and troop 1, "Marty" (1,029 HP), and the System's battle song,
`Marty.mp3`: a fight that was prepared and is never reached.

So what [Zounds' study](2026-10-15-zounds-an-rpg-maker-2003-game.md)
weighed —the ATB, side view, the per-actor commands, `ForceFlee`, the
flag bits— does not come up. What 2003 does reach, outside battle, is
two things of the menu:

* **The menu's commands.** RPG Maker 2003 lets a game choose them,
  `System.menu_commands`. LISA's is Item alone, with Quit always last;
  the console's menu is RM2000's —Item, Skill, Equip, Save, Quit—, so the
  player gets a save anywhere where LISA saves only where it chooses (one
  `OpenSaveMenu`, on map 5). Draft:
  [`a-2003-game-s-main-menu-shows-rm2000-s-commands`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-2003-game-s-main-menu-shows-rm2000-s-commands.md).
* **The experience curve.** RPG Maker 2003 sums `base + level ×
  inflation + correction` per level, from the actor's class if it has
  one; the rules have RM2000's formula only. The menu says 41 to the next
  level where RPG_RT says 718. Nothing else of LISA uses experience; in
  Zounds, which levels up in its battles, every level comes from the
  wrong table. Draft:
  [`a-2003-game-s-experience-curve-is-rm2000-s`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-2003-game-s-experience-curve-is-rm2000-s.md).


## The first minutes, against RPG_RT

RPG_RT under Wine —`Lisa.exe`, a new game— against the cartridge in
snes9x, walked the same route tile by tile: from Girl's room through the
door, down the corridor, to the stairs, into the television room, where
Marty turns, the song changes to `Dead end`, and "Get back to your
room..." sends her back. Every step lands on the same cell, every event
fires where it does in RPG_RT, and the cartridge in bsnes draws the same
screens to the pixel at 15 bits. The title is the same.

What differs:

* **The black around the rooms is navy.** The house is tinted (60, 60,
  130) with saturation 120 from the first frame, and the console's tint
  transforms the backdrop's colour too: a value above 100 lifts black to
  some (0, 0, 82). RPG_RT's tone reaches only what is drawn, and the
  black stays black. Every screen of the house, and the white and red
  tints of maps 30 and 42. Draft:
  [`a-brightening-tint-lifts-the-black-where-the-map-draws-nothing`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-brightening-tint-lifts-the-black-where-the-map-draws-nothing.md).
* **The menu** (above).
* **The music** (below).
* As in every port: 256 pixels across where RPG_RT has 320, and the
  console's proportional font.

Jumping to a sample of the other maps —the yard, the outside world, the
lobby, the town, the bar, the mountains, the spider cave, the mansion,
Bile, the endings— every one loads with the player in control. Map 32,
"Bile", shows black where RPG_RT shows a red sky: its panorama,
`planet3`, is one flat colour, and the converter drops it because the
map's own tiles leave it none —"in mode 3 the background spends 597 tiles
and the layouts leave it 448"—, though a flat colour needs no tile: it
could be the backdrop. Draft:
[`a-one-colour-panorama-goes-black-when-the-map-leaves-it-no-tiles`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-one-colour-panorama-goes-black-when-the-map-leaves-it-no-tiles.md).


## The keys

LISA reads the keyboard in six parallel common events, each a
`KeyInputProc` that waits, in RPG Maker 2003's fourteen-parameter form.
Five wait for cancel —the walk to the game's own menu map, map 20, and
back, the two "Return to the entrance?" and "Exit Game?"— and compile.
The sixth, common event 1, **"Return to lobby"**, waits for Shift alone,
from the first room on: the pad has no Shift, so it does not compile, and
the console has no way to ask "Return to the lobby?". Ib asks for Shift
the same way, to return to the title; that finding and its question for
taro are Cardón's, in Ib's survey, and whatever is decided there decides
this one too.


## The music

The 21 songs LISA plays are all recordings, none a MIDI:

| | songs | what |
|---|--:|---|
| MP3 only | 13 | the title's `Dead end` (188.6 s), the first room's `The Sireen's Call`, `TV`, `Remember`, `creepy sax`… |
| MP3 and WAV, the same length | 5 | `Anger`, `Angrier`, `Confuse`, `Hate`, `Manipulate` |
| WAV only | 3 | `se-torrent` (65 `PlayBGM`s), `se-gale`, `se-rain`: ambience loops of a few seconds |

Its 141 MIDIs are RPG Maker 2003's RTP copied in, and only the System
names four of them —battle, victory, inn, vehicle—, none reachable.

* **Without the MSU-1, the game is silent**: the SPC700 plays MIDIs, and
  every song is an empty stream. The 15 sound effects play.
* **With the MSU-1, at `dc2d6352`**, the 8 songs with a WAV get a track;
  the lookup knows `.mid` and `.wav`, so the 13 MP3s are not songs.
* **With `20044e2f`**, Cardón's, an MP3 in `Music/` is a song: all 21
  get a track, 198 MB, and in the cartridge the first room's song plays
  through the MSU-1. Where a song is both, the WAV is taken, as EasyRPG
  does; LISA's pairs are the same length.

Whether a LISA cartridge should require the MSU-1, play silent without
it, or get MIDIs for its songs is taro's question, in
[`lisa-the-first-its-music-is-recordings-only`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/lisa-the-first-its-music-is-recordings-only.md).

Under Wine, RPG_RT could not open the MP3s —DirectShow without a
decoder— and stopped at the title with "Not implemented" dialogs; the
comparison was played with each MP3 decoded to a WAV beside it, in a copy
of the game, which changes nothing that is seen.


## The images

Ten chipsets and one charset are BMPs, and eight of the chipsets are
used: all 8-bit indexed, read by the converter as they are. The images
that RPG_RT itself would not take —24-bit `Diary.bmp` and `Diary.png`,
`main1.bmp`, the RGBA `main.png`, `red.png`, `white.png`— are named by
nothing. BMP asks for nothing.


## What it would take

Nothing stops the build, so this is a list of what is seen, by how much
of the game each reaches:

1. **The music** (every song): the MP3 as a song, which is Cardón's fix,
   and taro's choice about the cartridge without the MSU-1.
2. **The 2003 menu's commands** (every time the menu opens): the engine,
   and Zounds benefits.
3. **The tint on the backdrop** (the house, the first minutes, and
   two more tints): the engine's, the same cause as a veil's black.
4. **Shift** (one common event, "Return to lobby"): decided with Ib's.
5. **A one-colour panorama** (map 32): the engine's, any game with a flat
   sky.
6. **The 2003 experience curve** (a number in the menu here; every level
   in Zounds): the rules.

And the degradations above, none of which LISA alone asks to fix. The
port itself would be a project directory, a `data/` with nothing to
edit, and the cartridge with its tracks.


## How it was measured

Throwaway scripts, each with what it counts at the top, in the measuring
agent's scratch:

* `census.py`: every command of `data/` by code, in maps, common events
  and troops; it is where "no `EnterBattle`" comes from, with the map
  tree's encounters read beside it.
* `music.py`: every song the game names —`PlayBGM`, the tree, the
  System— with the files `Music/` has for it and their length and format
  by `ffprobe`. `images.py`: every image the data names, the file
  EasyRPG's order (`.bmp`, `.png`, `.xyz`) resolves it to, and its mode.
* The build: `just dump`, `just build`, `just space` and `just culprits`
  in a `lisa-the-first/` project of the ports, with `GAME_DIR` at the game
  unpacked; for the music, `TRACKS=1 just build` with the tools of a
  throwaway branch, `dc2d6352` plus `20044e2f`, installed locally.
* The play: `route.py`, the ports' `tests/games.py` `Session` walking a
  route tile by tile and capturing at named steps, in snes9x and bsnes;
  the same route by `xdotool` in RPG_RT under Wine, one key tap per tile;
  `maps.py`, the same `Session` jumping to a map at the cell the game's
  first `Teleport` into it lands on. RPG_RT's tone, from EasyRPG's
  `Bitmap::ToneBlit`; its experience curve, from `Game_Actor::CalculateExp`;
  its `KeyInputProc`, from `CommandKeyInputProc`.
