# A Blurred Line

## Known issues

What playing the port shows today that the original does not. It is kept
current: whoever fixes one removes its line in the same change. The work
behind each one is a draft or a task in the tasks repository, named here
as text. Where the ROM does what RM2k does in another way, on purpose, is
in the [divergences](../../divergences/README.md), not here.

* **Where nine or more characters stand on one line, the ones further
  back are cut** —a column missing, or gone—: the console draws 34
  slivers of 8 pixels a line and each character takes four. On maps 267, 318, 3, 52, 54, 199 and 20.
  Draft: [`abl-characters-cut-on-crowded-lines`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/abl-characters-cut-on-crowded-lines.md).
* **Three battle animations of the opening's first map are smaller than
  the original's** (map 2: the punch on the security door, a hit and the
  lightning): its sprite tiles and its ground's are both full, and it has
  one row of an animation.
  Draft: [`abl-map-2-has-one-row-for-its-battle-animations`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/abl-map-2-has-one-row-for-its-battle-animations.md).
* **The bursts over the whole screen come out cut along a straight edge**
  (map 311): a battle animation shown `global`.
  Draft: [`a-global-battle-animation-of-screen-scope-is-cut-at-the-screen-s-edge`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-global-battle-animation-of-screen-scope-is-cut-at-the-screen-s-edge.md).
* **The screen stays red under the fire** (maps 215 and 311), where the
  original flashes it briefly.
  Draft: [`the-screen-stays-red-under-a-big-battle-animation-where-rm2k-flashes-it-briefly`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-screen-stays-red-under-a-big-battle-animation-where-rm2k-flashes-it-briefly.md).
* **The tutorial's detect aura is not drawn** (map 58): it is half
  transparent all over.
  Draft: [`abl-a-battle-animation-all-half-transparent-is-not-drawn`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/abl-a-battle-animation-all-half-transparent-is-not-drawn.md).
* **The biggest battle animations on the map are smaller than the
  original's**, so that none of their frames is skipped: the fires of the
  emitter room and of the burning town at 72 %, the lightning at 70 %.
  And two of them still play slower than the original's, on maps 215 and
  311.
  Draft: [`a-battle-animation-s-drawing-of-three-rows-shows-late`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-battle-animation-s-drawing-of-three-rows-shows-late.md).
* **A device in the Emitter Room is a shade lighter** (map 3, event 42,
  shown by switch 19): drawn into the background, its greys take a merge
  the map's palettes already make.
  Draft: [`posed-event-takes-a-merge-the-map-already-made`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/posed-event-takes-a-merge-the-map-already-made.md).
* **The Lazer Teeth's stones still hitch when they hit** (map 11): a
  stone at a lamp or at the PC loses a few frames —the animation on the
  lamp, the lamp's page sending its cone away, and each switch it turns
  on—, where the original stays at 60; a few more with the timer on
  screen. Drafts:
  [`change-event-location-shifts-the-npc-table-per-event`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/change-event-location-shifts-the-npc-table-per-event.md),
  [`a-refresh-costs-frames-on-maps-of-many-pages`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-refresh-costs-frames-on-maps-of-many-pages.md),
  [`build-oam-costs-a-third-of-the-frame-on-busy-maps`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/build-oam-costs-a-third-of-the-frame-on-busy-maps.md)
  and
  [`the-on-screen-timer-is-expensive-to-draw`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-on-screen-timer-is-expensive-to-draw.md).
* **The doors of Lashe City's big maps stay black a moment longer** than
  the original's: a quarter to a third of a second more, decompressing the
  map's tiles, grid and sprites (maps 8, 9, 11 and 38); without MSU-1, up
  to a quarter of a second more on some, uploading songs the map is not
  playing. Drafts:
  [`a-map-load-still-decompresses-inside-its-tick`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-map-load-still-decompresses-inside-its-tick.md)
  and
  [`the-fades-last-black-tick-uploads-songs-the-map-is-not-playing`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-fades-last-black-tick-uploads-songs-the-map-is-not-playing.md).
* **The save slots show no HP**: each saved game says its leader's name
  and level, and the original also says its hit points ("HP 40") after the
  level. Draft: [`the-slot-screen-shows-no-hp`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-slot-screen-shows-no-hp.md).
* **Radin's Mix Formula and Sern's Weapon Forging do nothing**: chosen
  from Tech Skill they close the menu and nothing happens, where the
  original takes you to Radin's and Sern's menus. Emily's Change Tape
  asks which tape, as in the original; Radin's Field/Battery Repair runs
  its common event, which was not played through. Draft: [`radin-s-and-sern-s-menus-do-not-compile`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/radin-s-and-sern-s-menus-do-not-compile.md).
* **Without MSU-1 some drums and instruments sound duller** in every
  song that uses them: since the story's battles play their own themes,
  one of those themes, `T_AVGFighter_KyaraSelect`, has to fit next to the
  battle's sounds, and thirteen samples it shares went down to about
  9.5 kHz. With MSU-1 it is not heard. Draft:
  [`a-battle-song-with-many-instruments-squeezes-shared-samples`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-battle-song-with-many-instruments-squeezes-shared-samples.md).
* **In the forest of Core Retrospective (map 5) the hero's feet are drawn
  whole**: in the original the lowest third of the hero is half
  transparent. Draft:
  [`a-bush-on-a-map-with-more-than-four-character-palettes`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-bush-on-a-map-with-more-than-four-character-palettes.md).
* **On the items screen the bar gets to an item before its description**:
  for two frames after a press the bar is on the new item and the
  description is still the old one's. Draft:
  [`the-items-screen-s-bar-runs-ahead-of-its-text`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-items-screen-s-bar-runs-ahead-of-its-text.md).

## The port

A port of *A Blurred Line*, a game made in RPG Maker 2000, to the Super
Nintendo. It is the game the project was born porting, and still the one
that is ported for real: the others are measured against it (see
[Ports](../README.md)).

It lives in `abl/` in the-advocate-ports. That directory is **the game**: its
dump into a format that can be looked at (`data/`), what was decided about
it while porting it (`patches/`), which cartridges are built and with which
knobs (`advocate.toml`), its tests with their goldens (`tests/`) and the
test ROMs that were built to decide something (`experiments/`).

What sets it apart from the other ports:

- **The test suite and its goldens.** `tests/` runs the cartridges in
  snes9x and bsnes through libretro and compares the screen, pixel by
  pixel at 15 bits, against frozen captures (see [How it is
  tested](../../testing.md)). Almost all of `tests/rpgmaker/` is what RM2k
  does, using ABL as the stage: **until there is a test game, these are the
  only ROM tests of the engine**, and a change in the tools is verified by
  running this suite with the tools of the change.
- **MSU-1.** The release cartridge carries MSU-1 tracks for every theme,
  at the tempos the game asks for it at, and an `abl.msu` with the quality battle backdrops and sound effects
  ([the `.msu` file](../../internals/the-msu-file.md)). Without MSU-1 the game
  works the same: what comes from the `.msu` only replaces something the
  ROM already has.
- **`just deliver`**, which hands over a build to be played.

What is **not** here:

- **the tools and the runtime** —what converts the game and the engine
  that runs it on the console—, which live in their own repository,
  the-advocate, and are consumed from the PATH. The architecture decisions
  —mode 3 always, the ExHiROM cartridge, the tables in bank 0— are in
  [The cartridge](../../internals/README.md), how each part of the port
  works in [Internals](../../internals/README.md), the console in
  [Reference](../../reference/README.md), and where the ROM doesn't do what
  RM2k does in the [divergences](../../divergences/README.md);
- **the history up to 2026-10-02**: ABL's repository was born that day
  from scratch, with the files from the-advocate, and the earlier `git log`
  stayed there. What lived at `rom/X` there is `X` here —and since
  2026-10-10, when ABL moved into `abl/` in the ports, `abl/X` in the
  repository—;
- **where the work stands**: the tasks and the decisions, this game's too,
  live in their own repository, the-advocate-work, since 2026-10-10, to have
  a single board. A `workflow/…` in one of this game's files is the same
  path there, without the prefix. How things got here is told by the
  `git log`.

## The original game

**It is in the repository as it came**, `abl.zip`, untouched —the ports
repository is private, and that is what lets it carry a game that isn't
ours to redistribute—. It is read from the folder or the `.zip`
`GAME_DIR` says, that one by default —the `justfile` passes it to the
tools as `--game-dir`—, and from
there come the maps (`.lmu`), the database (`RPG_RT.ldb`), the map tree
(`RPG_RT.lmt`), the pictures, the MIDIs and the WAVs. What the game
doesn't bring is supplied by Don Miguel's RTP, at the root of the same
repository: see [its RTP](rtp.md).

The game's starting map is 4, an empty room that only teleports. The first
real map is 1.

## The debug map

**"Begin the Story" starts in a room of the port's own**, map 1000 of
`abl/data/maps/`, with a door to each key point of the game
—each one leaves what someone who played up to there has— and an NPC per
companion; the comments of each door's page say what it sets.
`[maps] debug_start` in `abl/advocate.toml` is the party's map and cell in
the room, and in the debug build, which carries the room, the tools write
it over the game's start position in the cartridge: `release` boots on the room, as
RM2k's editor does when the party's start is moved. `data/` keeps the
game's own start; until 2026-12-13 the room's cell was a `start` in its
JSON, which did not survive a trip through RPG Maker. An autostart page
of the room puts Talan in the party, once, so that the hero shows. The first door is the game's own
start, map 4.

The clean build, `just build --release`, leaves the room out
—`exclude_maps` in `[cartridges.release]`— and "Begin the Story" starts on
map 4 like the game; until 2026-12-20 that was `debug_map = false`. Until
2026-12-02 the room was entered by a test page on map 4, a `Teleport`,
and the project carried cases only for that: see
[`a-project-with-a-debug-map-needs-no-cases`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-project-with-a-debug-map-needs-no-cases.md).

**The port changes one thing the game does, on purpose**: a bug of the
original on Mountain Path, where the guard that chases Talan never changes
his route when Talan goes down to the planks. See [The chasing guard
follows Talan's row](decisions/the-chasing-guard-follows-talans-row.md).

## The data in a versionable format

```sh
just dump         # the game -> data/, with advocate import
```

`data/` has the same data as the `.lmu` files but in a format git can
really version: you can see what changed, review it and edit it by hand.
And **it is where the port reads the game from**: the converter, its
stages and the tests look at these files and not at the binaries. The one
that writes it is `advocate import`, with **Ditto**, the tools' reader,
which also knows how to go back: `advocate export` writes `data/` back
as the game's files, byte for byte where the port did not edit them. The
reason for the
decision is in [data is the resolved
view](../../decisions/data-is-the-resolved-view.md), and what is inside,
in `data/README.md`.

## How it is built

**The tools have to be installed**, from their repository —`just -f
justfile install`, in the-advocate—, and with them a libretro core,
`ca65` and `ld65`: what each one needs, in that repository's README.

```sh
just build     # builds the ROMs: release and the test ones
just tests       # the whole suite; builds first whatever is needed
```

The ROM that is played comes out at `build/debug/abl.sfc`, with its
`abl.msu` and the MSU-1 tracks next to it. Which ROMs there are and which
test covers what, in `tests/README.md`; what else can be run, in the
`justfile`, with its reasons. The road from the game to those files, with
each recipe: [the pipeline](pipeline.md).

## How ABL finds the tools

ABL doesn't know where they live: it knows executables on the PATH, and
nothing in this repository names the path of the other one —
`tests/tooling/test_abl_side.py` makes sure of it—.

- **The executables**, by name: `advocate`… They
  find this project by looking for `advocate.toml` from where they run,
  and what belongs to the machine reaches them through flags, which the
  `justfile` sets.
- **The runtime** is built by `advocate` from the checkout of the tools it
  was installed from.
- **What the tools know about the project** —where each folder is, where
  the runtime is, what `advocate.toml` says, which cartridges there are
  and whether each is up to date— the harness reads in
  `build/advocate.json`, which every `advocate build` leaves: see
  `tests/harness/project.py`. Until 2026-11-25 it asked
  `rm2k-snes-project` and `rm2k-snes-cartridges`, executables of the
  suite. The harness imports nothing from the tools but their generic
  harness, the Python package `rm2k_snes_harness` —the libretro driver,
  the cores' patches, RPG Maker's rules, the engine's numbers—, which
  `just install` links beside the tools' `bin/` and puts on Python's path;
  the harness takes the one beside the `advocate` of its PATH first, the
  checkout the tools were installed from, like the runtime. From
  2026-10-02 until 2026-11-22 the driver was its own, in
  `tests/harness/emulator/`.

So **to run ABL with other tools** —those of a checkout where someone is
changing them— it is enough to put them first on the PATH: the `justfile`
builds its own from the one it receives. How, in the `AGENTS.md` of
the-advocate-work, which since 2026-10-10 is a single one for all the
repositories: a "see AGENTS.md" in a file of this repository means that
one.

## What is missing

It isn't written here, because here it went stale without anyone noticing:

- what is decided and not started, and what we would like and nobody is
  doing, are the [tasks](https://github.com/lautarodragan/the-advocate-work/tree/main/tasks)
  of the-advocate-work with `status: todo` and `status: wishlist`;
- where the ROM doesn't do what RM2k does, in the
  [divergences](../../divergences/README.md);
- and what no test looks at, in `tests/UNTESTED.md`.

## The pages of this port

- [The pipeline](pipeline.md): this game's road to the ROM, **today**.
- [The RTP](rtp.md): the RTP this game uses, and where to get it.
- **Research**, dated studies: "on such a day, with such a commit, we
  measured this".
  - [A full inspection of the
    repository](research/a-full-inspection-of-the-repository.md) (2026-09-28)
  - [The maps through the MSU-1: how far the cartridge
    reaches](research/2026-10-01-the-maps-through-the-msu-1.md) (2026-10-01)
  - [The whole game without MSU-1: the
    count](research/2026-10-01-the-whole-game-without-msu-1.md) (2026-10-01)
  - [What still blocks the end: the story's path, and what stops the rest
    of the game from going in](research/2026-10-14-what-still-blocks-the-end.md)
    (2026-10-14)
- **Decisions** about its content and its cartridge, in
  [decisions](decisions/README.md).

The rest —the format of RPG Maker 2000, the console and its emulators, how
each part of the port works— belongs to the tools and is in the rest of
this book. The studies that were written about this game before
2026-10-02 came with it; the ones about the engine, even if they measured
it on ABL, stayed with the tools.

The difference that matters is between the pipeline page and the
research:

- **A page about the port today has to be up to date, or it lies.** That
  is why it is best kept short and pointing at the code instead of
  repeating it. Whoever changes what such a page describes changes it in
  the same commit.
- **A study is a snapshot and is not touched.** At the top it says the
  date and the commit of what it measured, and its numbers are from that
  moment. If something changed, it is measured again and a new study is
  written; the old one stays as it was.

If a task ends in a document instead of code, the document goes to the
research and the task —in the-advocate-work— moves to `tasks/done/` pointing
at it.
