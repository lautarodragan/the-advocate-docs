# The Longing Ribbon, what porting it would take

> **Measured on 2026-12-15** by Tijereta, with the tools of the-advocate
> at `dc2d6352` plus two commits —`e56a5da9`, a fix to Wally, on the
> branch `tijereta-ribbon`, and Chajá's `2f9a7afb`, "The converter names
> every map that stops", picked for the count only— and the ports at
> `814eebb4`, over the game as
> downloaded (`the-longing-ribbon.zip`, sha256 `b20aeb74…1a47564f2449`).
> It is a snapshot: the numbers are from that day and this file is not
> updated. The game is not in the ports: the project lived on a branch, to
> measure. How each number was obtained is at the end.

taro left The Longing Ribbon —Gibmaker's, made in **RPG Maker 2000**, in
English, released in 2005— to see what porting it would take, as with
the seven of [Other games: the survey](2026-10-05-other-games.md) and
with [LISA: The First](2026-12-15-lisa-the-first.md). The task is
[`the-longing-ribbon-what-it-takes-to-port`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-longing-ribbon-what-it-takes-to-port.md).


## Summary

* **It builds, with two maps out and one fix.** A character whose poses
  are all blank stopped five maps in Wally; fixed on the branch, with its
  test. The two wildernesses, maps 12 and 77, use more distinct blocks
  than Wally's table holds, and are left out. Then 110 of 112 maps build.
* **It fills the cartridge**: 119 of the 126 data banks, no whole bank
  free. The pictures take some 3.2 MB. It is the first port to fill the
  8 MB, and two maps and ~440 pages are still out.
* **The start does not play.** After New Game the screen stays black and
  the game goes round three maps forever: the start page jumps from map to
  map and calls each scene's event *on the map it landed on*, and the
  compiler looks those events up on the page's own map. Gibmaker makes
  every scene that way: 360 commands in 134 pages on 57 maps.
* **The battles are events, and they keep their bookkeeping through
  pointer variables** —`V[V[13]]`—, which the compiler does not take:
  some 220 pages on 32 maps. With the scenes, the two things that most
  stand between this game and playing it.
* **Its music is all WAV**: 32 songs, 786.6 s of loops, 14 of them
  ambience. **Without the `.msu` the game is silent**; with it the 32
  songs are 138.8 MB of tracks, which play every recording at tempo 100
  —RM2k changes their speed and pitch, and this game asks for 30 other
  tempos— and normalized, the quiet wind up to 22 times louder.
* Past the start, in a copy of the data that jumps straight there, the
  road scene where the player first walks plays as in RM2k: the truck,
  the friends, their faces, their messages.


## The game, in numbers

112 maps; 111 pictures (16 of them full-screen), 10 panoramas, 27
charsets, 18 battle animations; `Harmony.dll` is RM2000's own. The
database starts the party on map 43 with actor 1, Jeannine; the System
is `RedBlood`.

What the events use, by count: `MoveEvent` 4,426, `ConditionalBranch`
3,789, `ControlVars` 3,678, `Wait` 2,469, `ShowMessage` 2,320,
`ShowBattleAnimation` 1,680, `ChangeFaceGraphic` 1,539, `CallEvent`
1,535, `PlaySound` 1,419, `ChangeEventLocation` 1,110, `FlashSprite`
710; then pictures, tints, pans, screen erases. **No `EnterBattle`**:
the fights are events —a monster's page reads where it stands into a
block of variables, and the common machinery attacks, flashes and
counts—. The `walkthru.txt` the game ships describes the monsters' and
heroes' stats as the event system computes them.


## Building

`advocate import` and `advocate build` with the neutral `advocate.toml`
every port starts from and the start map, 43.

**What stops it**, in the order it showed up:

1. **Map 10, and four more**: `wally: colour [11, 10, 11] of pose 0 has
   no palette entry`. The game's invisible switches face a blank row of a
   sheet whose other rows draw (`Object1`); the poses the event can show
   are all blank, so its palette is empty, and the pose bank, which draws
   all twelve, had nowhere to send the other rows' colours. **Fixed on the
   branch** (`e56a5da9`, with a test seen red): blank poses count the
   whole sheet. It changes no cartridge that built before.
2. **Maps 12 and 77**: `the map uses 1133 distinct blocks and the table
   can't go over 1024`, and 1354. The two wildernesses, 61x89 and 185x48.
   Left out. Draft:
   [`a-map-with-more-than-1024-distinct-blocks-stops-the-build`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-map-with-more-than-1024-distinct-blocks-stops-the-build.md).

Then it builds: 13 min 19 s cold on a shared CPU, a minute and a half
with the cache.

`just space`:

| | |
|---|---|
| data banks | 119 of 126 used, 57 of them slow |
| free | no whole bank; 7 halves |
| gaps | 11,253 B in the used ones |
| bank 0 | 2,078 B |
| bank 1 | 687 B |
| bank $C0 / $C1 / $FF | 1,905 / 5,409 / 16,751 B |
| texts | 64,722 of 524,288 B |

Bank 1 is the runtime's, as in every port. What fills the rest, from
the `.incbin`s of `mapdata.inc`:

| what | bytes |
|---|--:|
| pictures (`big_tiles`, `big_m*_tiles`, their rows, maps, colours) | ~3.2 MB |
| the maps' background tiles | 1.29 MB |
| the characters' poses | 0.67 MB |
| sound samples | 0.36 MB |
| the maps' cells and code | 0.48 MB |
| panoramas | 0.31 MB |
| battle animations | 0.13 MB |

The `.msu`, beside it, carries 939,634 B the packing sends there whatever
the count —the debug screen's—, 2 backdrops and the 1,123 sound effects'
higher-quality copies. Whether a port would require the MSU-1, and with it let the
packing move pictures there, is taro's question in the draft about the
music, below.

The converter's 1,987 degradations, in 39 kinds; the biggest: 608
battle-animation flashes dropped, 257 flashes on a shared palette, 222
route steps of transparency all or nothing, 147 events left out (maps
12, 33 and 77 have more than 120; 12 and 77 are out anyway), 117 picture
moves not done, 109 repeating routes run once, 73 pictures not shown for
lack of sprite palettes, 63 calls skipped, 56 transitions as a cut.


## The pages that compile

`just culprits`: **maps 8,989 of 9,432 pages; common events 23 of 30**;
troops 0 of 2, which nothing uses. By family:

| family | uses | pages | maps |
|---|--:|--:|--:|
| `ControlVars` into `V[V[n]]`, from this event's X and Y | 378 | 189 | 32 |
| `ControlVars` into `V[V[n]]` from a constant, variable or random; or from `V[V[n]]` | 211 | 34 | 7 |
| `MoveEvent` of an event that is not on the page's map | 155 | 29 | 10 |
| `ChangeEventLocation` by constant | 37 | 17 | 6 |
| map 77's own, judged though the map is left out: animations, flashes, moves and places of its events | ~500 | ~280 | 1 |

* **Pointer variables.** RM2k's `ControlVars` can write the variable
  whose number another holds, and read one so; the compiler takes one
  variable by number only. Variable 13 —and 15, 16— is the battles'
  pointer: 491 uses as a target's, 98 as an operand's. Variables live in
  packed slots, so the console would have to turn a number into a slot.
  Draft:
  [`controlvars-into-the-variable-another-one-points-to`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/controlvars-into-the-variable-another-one-points-to.md).
* **Events named after a jump.** The `MoveEvent`s and most
  `ChangeEventLocation`s are pages that teleport and then move the people
  on the other side, by id: the compiler looks the id up on the page's
  own map, and where it is not there the command does not compile. Where
  it is, it compiles and moves the wrong event —and `CallEvent` compiles
  either way, which is the start's black screen, below—.


## The first minutes, against RPG_RT

RPG_RT under Wine —the game's own `RPG_RT.exe` and `Harmony.dll`, New
Game, Return every two seconds— against the cartridge in snes9x and
bsnes, A every two seconds.

**RPG_RT**: the title; a dark foyer (map 14) with "GAMMA TEST / You
ought to be able to see this screen", waiting for a key; a sepia room
(map 21) where three people argue over a sick man, in messages without
a window; the credits, pictures over a red car driving down a road (map
1); then the road at night (map 17), where a truck pulls over by a
crashed car, the friends get out and talk, with faces, until the player
walks.

**The cartridge**: the title is the same. After New Game, **black, for
as long as it is left running**, in both cores alike; the map goes 14,
21, 1, 14, 21… The start map, 43, has one autostart page —"Skipping the
annoyingly long and dark intro scene", says its comment— that teleports
to each map and calls the scene's event there: `Teleport` 14 and
`CallEvent` event 61; 21 and event 15 page 3; 1 and event 1; 17 and event
1. The compiler resolves a map event's call on the page's own map,
deliberately —`MapEvents::after_jump` says "an event named by id after
the jump is translated against this map and not against the destination.
No page of the game that compiles today does it"—: map 43 has no event
61 nor 15, so nothing runs, no `ShowScreen`, no tint back; it does have
an event 1, its own start page, which the call after the jump to map 1
pastes in, and the round begins again. Draft:
[`a-map-event-named-after-a-jump-is-looked-up-on-the-map-the-page-left`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-map-event-named-after-a-jump-is-looked-up-on-the-map-the-page-left.md).

In the whole game, 118 map-event calls come after a jump to another map,
in 97 pages on 46 maps —73 would run the wrong page, 45 none—; with the
other commands that name an event by id, 360 in 134 pages on 57 maps.
It is how Gibmaker opens every door into a scene.

**Past it**, in a scratch copy of `data/` where map 43 jumps straight
to the road and the road's `CrashInit` starts on its own: the road scene
plays as in RPG_RT —the hero walks in from the left, the truck comes,
the friends step out and walk to the wreck, "Nasty...", "The car must
have gone off the road or something.", "Nice one, Sherlock.", "Hey
Jeannine, don't you want to see this?", with the faces, the box at the
top as there—, to the end of its first page. The rest is a second page that waits for a
ten-second timer, and the edited first page, autostart now, starts over
before it: the copy shows no further. Its two
pictures, smoke and a patch of forest, are not drawn: "the map uses 8
sprite palettes and they need 2 more". No music, since nothing here
plays a WAV without the MSU-1.

As in every port: 256 pixels across where RPG_RT has 320, and the
console's proportional font.


## The music

All 32 songs are WAVs, none a MIDI:

| | songs | seconds | what |
|---|--:|--:|---|
| ambience | 14 | 0.6 to 27.7 | `SErain2`, `SEinsiderain` —the most played—, `SEkaos`, `SEwind`, `SEclock`, `SEdream1`… |
| songs | 18 | 8.2 to 79.4 | the title's `Seeker`, `Crawford1` and `2`, `Ives4-2`, `Reconstruct`, `TestChamber`… |

At 11,025 to 24,000 Hz, most of them 8-bit; the readme credits Ruth
Crawford, Charles Ives and the soundtracks of Half-Life, Quake, Max Payne,
Unreal Tournament and Gunman Chronicles. One `PlayBGM` names `Asylum`,
which is in neither the game nor the RTP.

**What the tools do with a WAV song today** (`tracks.rs`, `song.rs`):
the SPC700 plays MIDIs only, so a song that is a WAV is an empty stream
—the ROM is silent when it plays— and gets an MSU-1 track, decoded with
`ffmpeg` and looping at 0. Desert Nightmare's recorded songs go the same
way.

* **Without the `.msu`, the game has no music.** Its 163 sound effects
  play.
* **With it**, `TRACKS=1 just build` made the 32 tracks: **138.8 MB**.
* **The tempo.** 65 of the 165 `PlayBGM`s ask for a tempo other than
  100: 30 pairs of song and tempo over 22 songs —the dream loops at 50 to
  80, the truck and the earthquake at 150—. RM2k resamples a WAV at the
  tempo, faster and higher or slower and lower, as EasyRPG's decoder
  does; a track always plays at 100. A track per pair would be 123.5 MB
  more. Draft, a question for taro:
  [`a-recording-s-msu-1-track-plays-at-tempo-100`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-recording-s-msu-1-track-plays-at-tempo-100.md).
* **The level.** Every track is normalized to a peak of 0.97, which is
  meant for fluidsynth's low render; a recording goes through it too:
  `SEwind` comes out 22 times louder, `SEdream3` 4.5, `Crawford1` 3.
  Draft, a question for taro:
  [`a-recording-s-track-is-normalized-to-full-scale`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-recording-s-track-is-normalized-to-full-scale.md).
* **The ambience could be the SPC700's.** At 6 kHz in BRR, the floor the
  sound effects play at, a second of a loop is 3.4 KB: the loops of 0.6
  to 8 s —eleven of the fourteen— would fit a package as a looping
  sample, and the game would have its rain and wind without the `.msu`.
  The 18 songs, 8 to 79 s, and the three longer loops would not.

Whether a port of this game requires the MSU-1, plays silent without it,
or puts the ambience on the SPC700, is taro's question in
[`the-longing-ribbon-without-the-msu-1-is-silent-and-the-cartridge-is-full`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-longing-ribbon-without-the-msu-1-is-silent-and-the-cartridge-is-full.md).


## What it would take

In order of what each unblocks:

1. **Events named after a jump** (the start, and 134 pages on 57 maps:
   every scene behind a door): the compiler, a bug against RM2k. Without
   it nothing past the title can be played.
2. **Pointer variables in `ControlVars`** (~220 pages on 32 maps: every
   fight): the compiler and the runtime.
3. **The MSU-1, required** (all the music; and room for the pictures):
   taro's choice; then the tempo and the level of the tracks.
4. **More than 1024 blocks** (maps 12 and 77, the wildernesses):
   Wally's table.
5. **Room**: even with the MSU-1 taking pictures, the two maps and the
   pages still out will ask for more; how much is measured once 1 and 2
   compile.

And the degradations above, none of which this game alone asks to fix.


## How it was measured

Throwaway scripts in the measuring agent's scratch, each with what it
counts at the top:

* `cmds.py`: every command of `data/` by code, in maps, common events and
  troops, with every `PlayBGM`'s song and level. The songs' lengths and
  formats, by `ffprobe`.
* `poses.py`: the events whose starting pose is blank on a sheet that
  draws elsewhere, which is how the five maps of the Wally fix were found.
* The build: `just dump`, `just build`, `just space` and `just culprits`
  in a `the-longing-ribbon/` project of the ports, with `GAME_DIR` at the
  game unzipped and the tools of the measuring branch installed locally;
  `families.py` groups `culprits.json`; the room by summing the
  `.incbin`s of `mapdata.inc` by label; the tracks with `TRACKS=1`.
* `calls_after_jump.py` and `ids_after_jump.py`: the commands that name a
  map event after a `Teleport` to another map, in command order.
* The play: RPG_RT under Wine on its own Xvfb, Return by `xdotool` every
  two seconds, a capture each; the cartridge with the ports' `Session`
  (`tests/games.py`), A every two seconds, a capture and the map each
  second, in snes9x and bsnes. The road scene, on a copy of `data/`
  edited by `skip_intro.py` and dumped again afterwards.

What was **not** measured: anything past the road scene on the cartridge
—no fight was played, no door crossed—, the two wildernesses, and the
music on the console: the tracks were built, not listened to.
