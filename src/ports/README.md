# Ports

RPG Maker 2000 games —and two of 2003— taken to the Super Nintendo with the
tools. They live in the the-advocate-ports repository, **one directory per
game, and each one is a whole project**:

- **`advocate.toml`**: what the game decides —its name and title, which
  maps go in which cartridge, the starting map, the knobs (see [What a game
  can choose](../optimizations/lossy.md#what-a-game-can-choose))—. The tools find the
  project by looking for this file upwards from where they run, the way
  cargo finds its `Cargo.toml`, so everything is run from the game's
  directory.
- **`<game>.zip`**: the original game, as it came, never edited —see [A
  port edits its game in `data/`](../decisions/a-port-edits-its-game-in-data.md)—.
  The RTP the games use, Don Miguel's, is `rtp.zip` at the root of the
  repository, and beside it the SoundFont every game's music is rendered
  from, Microsoft's GS Wavetable Synth. None is ours to redistribute, and
  they are in it because the repository is private: a clone builds every
  game with nothing from outside. Zounds is the exception, read from a
  clone of its own repository: its README says why.
- **`justfile`**: where the original game is, `GAME_DIR` —its `.zip`
  beside it unless the variable says otherwise—, and the recipes
  that are the game's own; the ones every game shares —dump the game,
  build the cartridges, measure the space, list which pages don't
  compile— are in `game.just`, at the root, which each `justfile`
  imports. They translate the
  variables that say where the original game, the RTP and the SoundFont
  are (`GAME_DIR`, `RTP_DIR`, `SOUNDFONT`) into the tools' flags
  (`--game-dir`, `--rtp-dir`, `--soundfont`); the tools themselves come
  from the PATH. The game and the RTP can be a directory or a `.zip` of
  one: see [A game or an RTP as a
  `.zip`](../internals/pipeline.md#a-game-or-an-rtp-as-a-zip).
- **`data/`**: the game dumped to JSON by `advocate import` (`just
  dump`), which is where the port reads the game from (see [From a game
  to a ROM](../pipeline.md)), and where it edits it.
- **`build/`**: what the tools leave, cartridges included. It isn't
  versioned.

The ports:

| directory | game | |
|---|---|---|
| [`abl/`](abl/README.md) | A Blurred Line | the real port: the only one with the test suite and its goldens, MSU-1 and `just deliver` |
| [`book-of-three/`](book-of-three/README.md) | The Book of Three | from the survey |
| [`desert-nightmare/`](desert-nightmare/README.md) | Desert Nightmare | from the survey |
| [`dooms2/`](dooms2/README.md) | Dooms 2 | from the survey |
| [`el-dorado/`](el-dorado/README.md) | El Dorado | from the survey |
| [`frozen-world/`](frozen-world/README.md) | The Frozen World | from the survey |
| [`ib/`](ib/README.md) | Ib | made in RPG Maker 2000 VALUE!, its music MP3s; brought in on 2026-12-16, at taro's request, after a survey of its own |
| [`lisa-the-first/`](lisa-the-first/README.md) | LISA: The First | the second 2003 game; brought in on 2026-12-16, at taro's request, after a survey of its own |
| [`sunset-over-imdahl/`](sunset-over-imdahl/README.md) | Sunset Over Imdahl | from the survey |
| [`the-longing-ribbon/`](the-longing-ribbon/README.md) | The Longing Ribbon | brought in on 2026-12-18, at taro's request, after a survey of its own |
| [`the-way/`](the-way/README.md) | The Way, Episode 1 | brought in on 2026-12-10, at taro's request |
| [`vampires-dawn/`](vampires-dawn/README.md) | Vampires Dawn | from the survey |
| [`zounds/`](zounds/README.md) | Zounds | taro's own game, made in RPG Maker 2003: the first 2003 game, since 2026-10-15 |

## The seven of the survey

Until then the engine had ported a single game. On 2026-10-05 taro left
seven more RPG Maker 2000 games to see how general it had turned out, with
one request: find what they share before fixing anything. The answer is
the study [Other games: the
survey](../research/2026-10-05-other-games.md).

Each of the seven is a project built that day for the survey, **without
MSU-1 and without tests**, with the minimal recipes: `datos` and
`datos-vuelta` (dump the game, and check that Ditto brings it back byte
for byte), `cartuchos`, `espacio` and `culpables` (which commands keep
which pages out). Each has `cases/`, with the empty case for page 0, and
the values the survey had to choose say "relevamiento" (survey) in their
comment in `advocate.toml`. What the survey sidestepped to get to a
cartridge —a reduced System graphic, BMPs turned into PNGs, maps
excluded, no title screen— is in the study, with the cause of each. Until
2026-10-10 each one was a repository of its own; that day they joined
the-advocate-ports, with their history.

**Their pages here are dated snapshots**: what the survey found on
2026-10-05 and what the tasks that followed it changed up to 2026-10-06.
They say nothing about the state of each port after that date; what is
true today is what their recipes print.

**They have tests since**: `just boot`, at the root of the ports, builds
the seven and plays each one up to its first map, in snes9x and bsnes. Two
of them go further, because taro asked: Sunset's painted maps, against
goldens, and The Book of Three, played from the start to past the forge
(see [its page](book-of-three/README.md)).
