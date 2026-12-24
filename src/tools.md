# The tools

An RPG Maker 2000 game is a folder: a database, a map tree and one binary
file per map, next to the PNGs it draws with and the MIDIs it plays. A
Super Nintendo cartridge is one file, the ROM. The tools are what goes
in between, written in Rust: **one command that builds a game,
`advocate`, a few more on the PATH for other jobs, and libraries under
them** that the commands are compiled with. Each command reads
something, decides something, writes something and says what it refused;
a game's recipes call them by name and never call `cargo`.

This page says which they are, in which order they run and what each one
does; the pages it links to say why things are the way they are.

## Commands and libraries

**The commands a person runs**, from a game's recipes or by hand:

- `advocate build`, which builds the cartridges a game declares, and
  leaves beside them what a person or a game's tests want to know of the
  build: how much each cartridge has left, the versioned patches against
  what the cartridges decided, which commands keep each page out, and
  `build/advocate.json` with all of it and the project as the tools read
  it;
- `advocate import`, to bring a game in, with Ditto, and `advocate
  export`, to write a dump —a port's `data/`, edits included— back as
  RPG Maker's files, where the editor opens them;
- `goombario`, the linter, over every built cartridge;
- `fxpak`, to talk to a cartridge on the console over USB;

**The pipeline runs no command of ours**: `advocate` is compiled with
the converter, `rm2k-snes-convert`, with the cartridge library that
assembles and measures each ROM, and with `rm2k-snes-audio`'s MSU-1
tracks, and it calls them all as functions —see the decision [One
command, and no tool of ours runs
another](decisions/one-command-and-no-tool-runs-another.md)—. **The
stages are not processes either**: `wally`, `rm2k-snes-events`,
`rm2k-snes-screens`, `rm2k-snes-images`, `rm2k-snes-battle`,
`rm2k-snes-mapdata`, `rm2k-snes-patches` and `rm2k-snes-audio` are
libraries the converter is compiled with, and it calls each one's `stage`
module as functions. Their binaries went on 2026-11-27, when no test
asked them any more, and so did the converter's; `rm2k-snes-audio`'s,
a `main` over its `volume-ceilings`, went on 2026-11-28, when each song's
volume ceiling came to be measured while the music compiles. What `advocate` still
runs is not ours: `ca65` and `ld65`, and what the MSU-1 tracks are
synthesized and encoded with.

Until 2026-11-24 the converter ran each stage as a program on the PATH,
from when it was written in Python, and the conversion cache keyed every
answer by the binary that gave it. Now it keys every stage's answer by
the binary running the conversion, `advocate`: any change to any stage,
or to the builder itself, expires every stage's answers, the price of the
simpler shape until a stage has a key of its own
([task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-stage-s-cache-key-once-it-is-a-library.md)).
Until 2026-11-25 the build was `rm2k-snes-cartridges`, which ran
`rm2k-snes-convert` once per cartridge and `rm2k-snes-audio msu` after
it, and had `assemble` and `space` subcommands; a game's tests asked it,
and a binary called `rm2k-snes-project`, what they read in
`build/advocate.json` now, and `rm2k-snes-patches` checked and copied the
versioned patches.

**A command with more than one job takes it as a subcommand**, when the
jobs share a crate: `advocate build`, `advocate import`. Until 2026-11-23
four of them were commands of their own
—`rm2k-snes-space`, `rm2k-snes-assemble`, `rm2k-snes-msu` and
`rm2k-snes-volume-ceilings`—, and the first three went into `advocate
build` on 2026-11-25. Folding them moved no boundary, and only one key had
to follow: the MSU-1 tracks' cache took the binary that renders them,
which became the whole of `rm2k-snes-audio`, so it takes the source of the
code that writes a track instead, and a change to the compiler does not
render every track again.

**The libraries under them**, which are not commands: Adeleine, Voodoo,
LZ2, Gunter and `spc-dsp` —blargg's S-DSP, vendored C++ under the LGPL—,
for the console's formats; Ditto, `rm2k-rules`,
`rm2k-render` and `rm2k-xyz`, for RPG Maker's; and `rm2k-project`,
`rm2k-snes-bytecode` and `rm2k-snes-text`, which join both. Each one is a
crate of its own, with its own tests, because it knows nothing of what
the others are for.

## The road, in order

```text
RPG Maker 2000 game                        the RTP: the pictures and songs
  RPG_RT.ldb  RPG_RT.lmt  Map*.lmu         the game does not ship
  ChipSet/ CharSet/ System/ … Music/
        │
        │  advocate import         once, when the game is brought in
        ▼
data/   one JSON per map, the database, the tree

        │  advocate build          once per cartridge the project declares
        │    └─ the converter, rm2k-snes-convert, calling each stage's functions
        │          1  events::scan                 which pages compile, every index
        │          2  screens::window              how many colours the message window takes
        │          3  wally::map                   one call per map, in parallel
        │          4  battle::tables               experience, random encounters
        │          5  events::compile              every page, the text block, the troops
        │          6  screens::convert             the menus, the slots, the fonts
        │             images::…                    the title, the pictures, the battle's
        │             battle::model                what the battle is made of
        │          7  mapdata::emit            ──▶ mapdata.inc
        │          8  patches::patches         ──▶ patches/     what was decided to lose
        │          9  audio::cartridge         ──▶ musicdata.inc, <rom>.msu
        │    └─ the assembling                  the runtime's .s + both .inc, ca65 + ld65
        │    └─ the MSU-1 tracks, rm2k-snes-audio's, from the MIDIs
        ▼
build/<cartridge>/   <rom>.sfc  <rom>.sfc.sym  <rom>.msu  <rom>-N.pcm
                     degradations.json  patches/  adeleine/  culprits.json  space.json
                     slots.json  msu-index.json  music-writes/
build/advocate.json  the project, the cartridges, their space, the patches compared
```

The converter's numbered steps are its stages' functions, each named by
its crate, without the `rm2k-snes-`, and the function in the crate's
`stage` module —`events::scan` is `stage::scan` in `rm2k-snes-events`,
`audio::cartridge` is `rm2k-snes-audio`'s—: the converter calls them in
`advocate`'s process, and no binary runs them on their own. Until
2026-11-27 most were also a subcommand of their crate's binary, under the
same name —`rm2k-snes-events scan`, `wally map`—, and the battle's
`model`, which the tests asked, was the last to go.

Inside the converter the order is not a convenience. The pages have to be
scanned before any map is drawn, because which pages compile decides who
can lead the party, and the hero's poses have to be in video memory before
the leader changes. The message window's colours have to be counted before
the maps, because every map's background starts after them. The maps have
to be built before the pages are compiled for real, because a
`TileSubstitution` is translated to the map's blocks. And the music runs
last because it is the last to decide what is lost, and the list of what
the cartridge does with less than RM2k —`degradations.json`— is written
when it is complete. The what-and-why of each step of the road is in [From
a game to a ROM](pipeline.md); the files each one leaves behind, in [The
pipeline](internals/pipeline.md) under Internals.

### What goes in, what comes out

| Step | Reads | Writes |
|---|---|---|
| `advocate import` | the game's `.ldb`, `.lmt` and `.lmu`, and its images | `data/`: the same document as JSON, the resolved view, and the images, an `.xyz` as its PNG |
| the events' scan, `stage::scan` in `rm2k-snes-events` | `data/`, the project's cases | each variable's and switch's slot, which pages of each map compile and what they send walking |
| the message window's colours, `stage::window` in `rm2k-snes-screens` | the System picture | how many colour-memory entries the message window takes, and what it merged to fit |
| Wally's map stage, `stage::map` in `wally`, once per map | one map and its ChipSet, its events' CharSets | the two background layers as tiles, the 16x16 blocks, the sprite bank, the eight object palettes, and what it merged |
| the battle's tables, `stage::tables` in `rm2k-snes-battle` | the actors, the tree, the maps' encounters | the experience and level per actor, each map's encounter odds as integers |
| the events' compilation, `stage::compile` in `rm2k-snes-events` | every page the cartridge carries | the bytecode of every page, the text block with its pair table, the songs each map asks for |
| the screens, `stage::convert` in `rm2k-snes-screens` | the System, the faces, the terms | every screen as tiles and tilemaps, the font precomposed, each face with its palette |
| the pictures, one `stage` function of `rm2k-snes-images` per kind | the title, the Game Over, the pictures, the backdrops, the battlers, the animation sheets | each one scaled to the console's screen and brought down to its palette |
| the battle's model, `stage::model` in `rm2k-snes-battle` | the skills, the items, the troops | what each one can do, and the battle's text screen laid out |
| the emission, `stage::emit` in `rm2k-snes-mapdata` | everything above | `mapdata.inc`: the constants the runtime is built with and every table it reads, the shared blocks as LZ2 streams |
| what was decided to lose, `stage::patches` in `rm2k-snes-patches` | what the converter decided | `patches/`: the merged colours, the shrunk animations, the battlers' palettes, as TOML |
| the music, `stage::cartridge` in `rm2k-snes-audio` | the MIDIs, the SoundFont, the sound effects | `musicdata.inc`: the sample bank, a stream per song, a package per map; and the `.msu` |
| the assembling | the runtime and both `.inc` | each `.inc`'s data as bytes, in a `.bin` beside it; the ROM, its symbols and its debug file; how much it has left, `space.json` |
| the MSU-1 tracks | each song's MIDI, or the game's own recording | one `.pcm` track per song, for an MSU-1 |
| `advocate build`, at the end | every cartridge, the versioned patches | `build/advocate.json` |

## Three layers

The tools are one Cargo workspace in three folders, and each one only
depends on the ones below it. That is what lets either half go somewhere
else: the console's formats to a game that is not from RPG Maker, RPG
Maker's to a port that is not for the console.

| Layer | Knows about | Tools |
|---|---|---|
| `snes/` | the console's formats, nothing of RPG Maker | [Adeleine](#adeleine-which-colours-are-lost), [Voodoo](#voodoo-a-picture-into-tiles), [LZ2](#lz2-nintendos-compression), [Gunter](#gunter-samples-for-the-sound-chip), [Goombario](#goombario-a-linter-for-the-65816) |
| `rm2k/` | RPG Maker 2000's formats, nothing of the console | [Ditto](#ditto-reads-and-writes-the-formats), [the rules](#rm2k-rules-what-the-format-means), [`rm2k-render`](#rm2k-render-draws-like-rm2k), [`rm2k-xyz`](#rm2k-xyz-rpg-makers-own-image-format) |
| `rm2k-snes/` | both | [the project](#the-project-and-the-bytecode), [the converter](#the-converter) and [its stages](#the-stages), [the emission](#rm2k-snes-mapdata-the-emission), [the patches](#rm2k-snes-patches-what-was-decided-to-lose), [the cartridge builder](#the-cartridge-builder) |

A test of the tools fails if a crate in `snes/` or `rm2k/` depends on
anything outside its layer, or so much as names the project file.

## The console's side: `snes/`

Nothing here knows what a picture is of, or what a sample is for. These
are the formats the hardware reads, and the decisions that have to be
made to fit them.

### Adeleine: which colours are lost

The console draws a 4-bit background or sprite tile with one palette of
sixteen entries, the first one transparent; a map, a System or a battler
usually has more colours than that, spread in ways no grouping fits.
Adeleine is the one place that **decides which colours go and how the
rest are grouped into palettes**, so that there is a single answer to
"which colour was lost". It is a library: Wally, the screens and the
images call it.

- **Reads**: colours with the pixels each one covers, and tiles as the set
  of colours each draws with. Never a picture: the caller counts.
- **Writes**: for `merge_least_visible`, which colour each one became;
  for `try_pack`, the palettes, or none if the tiles do not fit; for
  `reduce_colors`, each tile's palette and the mapping of its colours.
- **Decides**: the pair that *shows the least* is merged first —the cost
  of sending `a` to `b` is `pixels(a) × distance(a, b)`, the distance
  weighted by luma—, so two near-equal greys over half the sheet melt into
  one and a highlight of a few pixels survives. It never invents a colour,
  and it is deterministic. As a library it also groups similar 8x8 tiles
  into fewer, for a picture with more distinct tiles than video memory
  holds, and measures how far apart two colours of the console look, in
  CIE Lab, for whoever has to draw a colour with one it is not: Wally, with
  a character drawn with someone else's palette. `reduce_colors_over` is
  `reduce_colors` for tiles with one colour beneath them all, which each
  has besides its palette's: a panorama's, over the screen's backdrop.
  And `thin_tiles` takes out the tiles a drawing misses least, once its
  colours are chosen.
  `try_pack` is best-fit, and where best-fit finds no room it searches
  every way of placing the tiles before saying they do not fit, up to a
  fixed number of steps: a picture with a packing keeps all its colours.
- **Refuses**: nothing it can answer; it answers no when no amount of
  merging fits.

Where the rule is explained against the game: [Lossy:
colours](optimizations/lossy/colours.md), [The CGRAM
split](internals/cgram.md).

**For example, `merge_least_visible`.** A character of the EasyRPG RTP's `People1`
—the elder of the test game, character 6— uses 21 colours at 15 bits over
its twelve poses, and an object palette holds fifteen. What it is given is
those 21 colours with the pixels each one covers, to keep fifteen; the
answer is six merges, each the cheapest left. Before, on the left; after,
on the right:

![The elder before and after merge](tools/adeleine-merge.png)

The six pairs, in the order they were merged —each victim and the colour
it went to—: two near-equal oranges of the skin first, then dark browns
of the hair and the boots, a highlight of the skin, a grey of the
outlines into the coat's darkest green, and two more browns; each the
one that, by pixels times distance, shows the least:

![The six merges](tools/adeleine-merge-pairs.png)

**And `reduce_colors`, on the hardest input there is.** The whole `Exterior`
ChipSet —193 colours at 15 bits over 1,894 drawn cells— asked into
eight, four, two and one palettes of fifteen, which is what the layer
above the hero goes through: `try_pack` with eight palettes says it does
not fit as it is, and `reduce_colors` groups the cells and chooses each
group's colours. Top row: the original and the eight- and four-palette answers;
bottom row: two palettes and one. The crop is the sheet's middle band,
the house and the stone walls:

![The Exterior ChipSet reduced into 8, 4, 2 and 1 palettes](tools/adeleine-reduce.png)

No map asks for this: a map draws a few dozen of these tiles, not the
whole sheet, and on the console the layer *behind* the hero is 8 bits a
pixel and takes its colours without any per-cell grouping —only the layer
in front, at 4 bits, is split this way—. What the picture shows is the
shape of the loss when there is one: a cell keeps the colours of the
palette it was put in, and a palette is chosen for a group of cells that
look alike.

### Voodoo: a picture into tiles

Voodoo cuts an indexed picture into 8x8 tiles, numbers the distinct ones
—a mirrored cell is not a new tile—, and writes them the way a planar PPU
reads them: bit planes, a tilemap entry per cell and colour memory as
15-bit words. It **makes no decision anyone could see**: drawing back
what it wrote gives exactly the indices it was given. It is a library:
Wally, the screens and the images call it.

- **Reads**: an 8-bit indexed picture whose indices *are* colour-memory
  entries: index 37 is entry 37 in every picture, so at 4 bits `index >>
  4` is the palette and `index & 15` the colour inside it.
- **Writes**: the tiles at 4 or 8 bits, the tilemap, the 256 entries of
  colour memory; and an animation's run, for the cells that differ between
  frames.
- **Decides**: nothing. The palettes arrive chosen —by Adeleine, upstream—.
- **Refuses**: a cell that draws with two palettes, a palette a tilemap
  cannot name, more distinct tiles than the caller allows. The message
  names the cell, because fixing that cell is what the caller does next.

That Adeleine decides and Voodoo only converts is a design decision, and
it had a cost: Voodoo once had a `--merge` of its own, and it was removed
so that the answer to "which colour was lost" lives in one place.

**For example.** The meadow's background, as Wally leaves it —an indexed
picture whose indices are colour-memory entries—, converted at 8 bits a
pixel: forty cells by thirty, nineteen colours in one palette, and 1,088
bytes of tiles. Twelve hundred cells, seventeen distinct tiles: drawn once each, with a
tilemap that counts them, they are the whole meadow's material —the grass
in its few patterns, the bushes' corners, the flowers—:

![The seventeen tiles of the meadow](tools/voodoo-tiles.png)

Drawn back with the real tilemap, the picture is identical to the one
that went in. And the ChipSet reduced to eight palettes above, asked in
at 4 bits, is refused: the picture needs more than 1024 distinct tiles.

Which is right: a tilemap entry has ten bits for the tile number, and
what to do about a sheet that needs more is not Voodoo's to decide.

### LZ2: Nintendo's compression

LC_LZ2 is the LZ format Nintendo used in its own Super NES games: a run of
commands —literal, byte fill, word fill, increasing fill, and a repeat of
up to 1024 bytes from an absolute position in the output— ended by `$FF`.
The absolute address is what makes it cheap to decode on a 65816 with the
output in RAM, and why no stream can decode to more than 65536 bytes. The
maps' blocks, the screens and the pictures travel in it.

- **Reads**: any bytes, up to 65536 per stream.
- **Writes**: the **shortest stream the format allows** and, among the
  shortest, the one with the fewest commands, since the decoder pays a
  fixed time per command. It is a shortest path over the input, not a
  greedy matcher.
- **Refuses**: an input longer than 65536 bytes —where to split it is a
  decision about the consumer's memory—, and a stream with bytes after its
  terminator.

It is a library: the emission and the converter compress with it.

**For example.** The meadow's seventeen tiles and its tilemap, what Voodoo
wrote above, compressed: the tilemap, which is mostly the same grass tile
over and over, goes from 2,400 bytes down to 183, less than a tenth, as
repeats of its own output; the tiles, which are drawings, from 1,088 to
592, about half. Decompressing gives both back byte for byte.

### Gunter: samples for the sound chip

The S-DSP plays BRR: nine bytes for every sixteen samples, and nothing
else —no sample rate, no loop point; those live in the chip's registers—.
Gunter does the two jobs that always turn up together: it **reads a
SoundFont** and finds the sample a program or a drum key plays, and it
**encodes PCM into BRR**. It is a library: the music stage calls it.

- **Reads**: a `.sf2`, with a selector —a General MIDI program at a key, a
  drum key, a sample by name—; or PCM samples.
- **Writes**: the sample's contract —where its audio is, its rate, its
  loop, its tuning, the zone's volume envelope—; or the BRR blocks.
- **Decides**: for each block of sixteen samples, which of the four
  prediction filters and which shift lose the least.
- **Refuses**: nothing; a selector the font has nothing for is answered
  with nothing.

More: [Lossless: audio](optimizations/lossless/audio.md), [Lossy:
audio](optimizations/lossy/audio.md).

**For example.** General MIDI program 0, the piano, out of a free
SoundFont —FluidR3—, into BRR and back: 103,887 samples at 32 kHz became
6,493 blocks, 58,437 bytes, with the worst sample off by three percent of
the peak. The same six hundred samples a little after the attack, before
in blue and after in orange:

![The piano before and after BRR](tools/gunter-brr.png)

Two blocks took filter 0: the first ones, which have no previous samples
to lean on; the rest chose, block by block, the filter and the
range that lost the least.

### Goombario: a linter for the 65816

The runtime is assembled by `ca65` and linked by `ld65`, and some mistakes
assemble fine and are wrong. Goombario reads the ROM, the debug file `ld65`
writes and the sources, so every instruction is read from where its line
put it and nothing is disassembled by guessing.

- **Reads**: the ROM, its `.dbg`, and the `.s` files following their
  `.include`s, replaying `ca65`'s width state —`.a8`, `.i16`, `rep`, `sep`—.
- **Writes**: findings, one per line, with the file and the line.
- **Checks**: a branch on a flag that a pull left —`pla`, `plx`, `ply` set
  N and Z from what came off the stack, the bug that bit the runtime four
  times—; a routine entered with `jsl` that returns with `rts`; a path that
  leaves something on the stack; an instruction run at a width other than
  the one the source declares; a `jsr`, `jmp` or branch that lands outside
  its own linker segment, which may be in another bank. The walk knows two
  ways out of a routine that are not its own return: an `rts` or `rtl` over
  a return address the routine pushed itself (`phk`, `pea`, `per`) is a
  jump, and taking off exactly its own return address and then returning returns from its
  caller, which is checked at the caller's call.
- **Exceptions**: a `; goombario: <check>: <why>` comment on the line it
  allows. One that allows nothing is a finding too, except on a line of code
  that put no bytes in this cartridge —an `.if` left it out—: that one is
  judged in the cartridges that assemble it.

It is a lint and not a test: the-advocate's `just lint` runs it over every
cartridge of the test game, and no game's suite runs it. Since it sees only
what was assembled, the cartridges have to assemble everything between
them. No single one can —the code banks do not hold it all—: `lint` is the
whole game with the flags that change what a player's cartridge carries
—and `--slot-text-last`, which puts the slot screen's text last in the
menu's bank, the branch only a bank too full for the names takes on its
own—, `lint-debug` the debugging aids, the others carry what those flags
leave out, and the runtime's branches on what a game has are content of the
test game. `test_every_branch_is_assembled.py`, in the test game, holds it:
it reads every conditional of the runtime and the `.dbg` of every cartridge,
and is red on a branch none assembles. The few it lets by are named in it
with why —a sandstorm, which only a port has; a game with no parallel
common event—. What it lints is the runtime the tools were installed from.

## RPG Maker's side: `rm2k/`

Nothing here knows what a console is. It is RPG Maker 2000's formats, what
they mean, and how the original engine draws them.

### Ditto: reads and writes the formats

RPG Maker's binary formats leave a field out when it holds its default
value, so reading them right means knowing every default; two readers that
each wrote theirs by hand once agreed on a wrong one. Ditto reads the
formats **once**, with the defaults from liblcf's schema, and everything
else reads what it wrote.

- **Reads**: `RPG_RT.ldb`, `RPG_RT.lmt`, `Map*.lmu`, of RPG Maker 2000 and
  of 2003: the version is told by one field of the database, and it changes
  what is written back and nothing of what is read —a flag field's width,
  which sections are always there, three of an actor's defaults—.
- **Writes**: the same document as JSON, in **two views**: the *exact
  dump*, with the binary's own shape; and the *resolved view*, every field
  written, which needs no schema to read —`unpack` writes this one, what
  a project keeps, and `unpack_views` both from one read, for Ditto's
  tests; an exact dump is written by hand, and read—. Both write an enum by
  liblcf's name. And the schema itself, as data. **And the binaries back
  from either view**, the same bytes from both: a chunk is left out when
  its field holds the default, whatever the JSON says, so writing every
  field in the resolved view loses nothing. Until 2026-12-12 it refused to
  pack the resolved view, on the belief that it would write every chunk;
  measured that day, each game's resolved view packs to what its exact
  dump packs.
- **Decides**: nothing: it copies somebody else's shape, which is why it
  is called that. Unpacking a game and packing it again gives the same
  bytes.

It is a library, and the one place in Rust that reads a dump, with the
schema's own types: every stage below reads the game through it, and
`advocate import` and `export` are its `unpack` and `pack`. Until
2026-11-27 it had a binary of its own, `ditto`; taro's, that day:
`advocate import` instead. Why a
dump at all: [From a game to a ROM](pipeline.md#why-a-json-dump-and-not-the-game-itself),
[`data/` is the resolved view](decisions/data-is-the-resolved-view.md).

A map's two layers do not go in its JSON: they go beside it, in a
`.tiles`, a grid of RM2k's ids with a line per row —`4000` is the first
terrain autotile in its plain pattern, `10007` a bush on the upper
layer—, which diffs well and is the thing the renderer below reads:

```text
# 20x15, 300 tiles per layer
# lower
  4000  4000  4000  4000  4000  4000  4000  4000  4000  4000 …
# upper
 10007 10007 10007 10007 10007 10007 10007 10007 10007 10007 …
 10007 10000 10000 10002 10000 10000 10000 10000 10000 10000 …
```

A `#` line is a comment, so a `.tiles` written by hand can say what its
map is for; the test game's maps are written that way —[The test
game](progress/the-test-game.md)—. What is hard in writing one is not the
format but the autotiles: each grass, path or water cell's id is one of
47 variants, chosen from its eight neighbours, which RPG Maker's editor
works out as one paints. Until 2026-11-27 the test game's maps were
sketches, a grid of characters and a legend of the tiles each stood for,
which `rm2k-sketch` made into the `.tiles`; its legend named one variant
per character, so it never solved that, and it went.

### `rm2k-rules`: what the format means

Ditto says a ChipSet is a list of passability bytes; this says where one
can walk. It is a library of the original engine's rules —which layer
covers which, which page of an event is showing and what it draws, the
experience curve, which troops a step can meet, what a map inherits from
the tree—, and **none of the numbers are its own**: each function says
which of easyrpg-player's or liblcf's it is. The stages use it so that a
rule of RPG Maker is written once.

### `rm2k-render`: draws like RM2k

Everything the cartridge draws starts from what RM2k would have drawn.
This draws it, the way the original engine does, and nothing about what
anyone does with the pictures afterwards: a map's two layers stacked
around the hero by the ChipSet's passability, with the other drawings of
its water and its animated tiles; a ChipSet expanded into every tile it
can draw —32 by 45, every combination of every autotile—; what events are
drawn with, a translucent one blended over what is behind it; faces cut
from their FaceSets; the System's windows, cursors and text colours; the
pictures of `ShowPicture` with their transparent colour; a battle
animation's cells placed as RM2k places them; backdrops and enemies. It
is a library: Wally, the screens, the images, the text and the converter
call it.

- **Reads**: a map as its two layers of tile ids and its ChipSet's
  passability; the pictures from the game's folder and then the RTP's,
  without regard to case, since the games were made on a system that did
  not care.
- **Writes**: RGBA pictures at eight bits.
- **Decides**: nothing of its own; where the line is drawn is whether a
  viewer of the game on a PC would draw it the same way.

The goldens of a port's suite are compared against the console, not
against this; it is what the stages start from, and what the tests use to
predict the console with.

**For example.** The meadow's two layers, from the test game's dump: the
lower one, what is drawn behind the hero on opaque black, and the upper
one, what is drawn in front of them on transparency —here, the
four trees' crowns, which the ChipSet's passability puts above—:

![The meadow's lower and upper layers](tools/rm2k-render-meadow.png)

### `rm2k-xyz`: RPG Maker's own image format

RPG Maker 2003 saves every image it imports as `.xyz`, and some 2000 games
have them too: `"XYZ1"`, the width and the height, and a zlib stream of
256 colours and an index per pixel. That is what an indexed PNG holds, and
this library writes one as the other, **with the same palette and the same
indices, entry by entry**: RM2k's transparent colour is index 0, whatever
colour it is, so nothing is reordered nor left out.

`advocate import` is the only one that uses it: it writes each `.xyz` of the
game into `data/` as its PNG, and nothing after it knows the format exists.
A damaged file stops the import, with its name and what is wrong with it.
**When the game has several images with one name, the import brings the one
RM2k finds first** —a `.bmp`, then a `.png`, then an `.xyz`, easyrpg-player's
order—, and not the others, which the game never shows.

## Both sides: `rm2k-snes/`

What joins the two: an RPG Maker game made into a cartridge. One program
orchestrates, the converter; the rest are **stages**, each a library with
the same shape, a `stage` module of functions the converter calls. A
stage reads the game from the dump itself, with Ditto's library; gets in
a **request** what the cartridge decided and the dump does not say; and
answers pieces and a JSON, as files by name, which the conversion cache
keeps. Until 2026-11-27 each stage also had a binary over it, for the
tests and for a person, which wrote those files into a directory. A
rule of RPG Maker is `rm2k-rules`', a format of the console is
`snes/`'s, and what a stage keeps is what belongs to the cartridge.

### The project and the bytecode

Two libraries the rest is built with.

**`rm2k-project`** answers which game is being built and what it decided:
a game declares itself with an `advocate.toml` at its root, and the tools
find it from where they run upwards, the way cargo finds its `Cargo.toml`.
**A missing key is an error that names the key, never a default**, since a
default would be one game's value, and another game would be built with
it in silence. **Except a list or a table whose absence means "none"**
—the maps a cartridge leaves out, the CharSets drawn opaque, the sound
effects that go whole— and a knob at rest, which no project writes only to
say so: until 2026-12-20 every project wrote each of them, mostly empty. Where the machine keeps the original game, the RTP and the
SoundFont arrives by flags —`--game-dir`, `--rtp-dir`, `--soundfont`—, a
`.zip` or a directory, with no default either. What gets built goes in
`build/`, beside `advocate.toml`, always: the way Cargo's `target/` is,
so whoever reads what a build left finds it without reading the project
file. The project as it resolves it goes into `build/advocate.json` with
every build, for a game's tests to read instead of reading
`advocate.toml` themselves; until 2026-11-25 they asked a binary of this
library's, `rm2k-snes-project`, and `[paths] build` said where the build
went. **The rest of the layout is fixed too**, since 2026-12-20, when
`[paths]` went: the dump in `data/`, the versioned patches in `patches/`
and the cases, in a project that has any, in `cases/`, all beside
`advocate.toml`.

**`rm2k-snes-bytecode`** declares the two bytecodes the cartridge reads
—the events' and the music stream's— **once**. A bytecode has two sides
that have to agree byte for byte, and when each writes the numbers down
for itself they drift, and the result does not fail: it reads from the
middle of the next instruction and carries on. So the Rust side takes the
constants with a `use`, and the assembler's equates are written next to
the cartridge at every build; a repeated number, a gap or a name both
bytecodes use stops the compilation. What each opcode does is still
hand-written on both sides.

### The converter

`rm2k-snes-convert` is called once per cartridge, and **asks each stage, in
order, what the cartridge needs, and hands each one what the others
answered**. What it decides itself is only what joins them —none of it is
a rule of RPG Maker nor a format of the console—:

- **which maps and which test pages** the cartridge carries, in table
  order, which is the order a compiled teleport counts in;
- **who can lead the party** in each map, by simulating the
  `ChangePartyMembers` of the pages that compile;
- **which items and actors** need a name and a face, **where the timer can
  run**, and whether it rains;
- **which pictures, animations, backdrops and battlers** go in, and where
  each lands;
- **the checks of the compiled pages** against the runtime's caps, which
  the console cannot warn about.

And it writes, next to the ROM, two things that are the game's to look at:
`degradations.json`, every place where the cartridge runs something with
less than RM2k, noted where the loss happens and not kept in a list by
hand —[The pipeline](internals/pipeline.md#what-the-cartridge-does-with-less-than-rm2k)—,
and `adeleine/`, what Adeleine decided for each map as indexed pictures,
to look at which colours were lost without building the ROM.

### The stages

**`wally`**, the maps, one call per map and in parallel. A map on the
console is two background layers in mode 3 —the one behind the hero at 8
bits a pixel, the one in front at 4—, the events as 32x32 objects in eight
palettes of fifteen colours, and a table of 16x16 blocks the console
redraws its tilemap window from. Its two halves do not know each other:
the *background* splits the lower half of colour memory between the two
layers map by map —the background gets first pick, the layer above takes
what is left and merges if it must—, cuts the layers to 15 bits, fuses the
most similar tiles only when no VRAM layout holds them all, and makes the
blocks; the *sprites* split the eight palettes among the characters —the
leader candidates first and alone, the rest while they fit and borrowing
someone else's colours when they do not—, fill the VRAM bank with one pose
per slot and the bank of the twelve poses of whoever changes pose, and
put the timer's digits, the raindrops and the battle animation's box at
the end. An opaque event drawn with a ChipSet tile that never moves is
**baked** into the layer instead of being a sprite. A map that fits no
layout is tried again with its still events taking turns in a slot, then
with a cache of slots whoever comes into view asks for, and refused only
after that. What it decides, against the game: [Lossy:
colours](optimizations/lossy/colours.md), [Lossy:
tiles](optimizations/lossy/tiles.md), [Lossless: the
map](optimizations/lossless/the-map.md), [Characters and
sprites](optimizations/lossless/characters-and-sprites.md), [The CGRAM
split](internals/cgram.md), [The VRAM split](internals/vram.md),
[Maps](internals/maps.md).

*For example*, the background half alone, on the meadow, with the
message window's count from the screens —through the `wally` binary,
which went on 2026-11-27, and `stage::layers_of` after it, which went on
2026-11-29: `draw_converted`, `blocks` and `files` in Wally's `layers.rs`
are what both composed, and what a whole map calls—:

```text
$ wally layers --data build/data --search-dir build/game \
      --request layers.json --out meadow/
```

where `layers.json` is `{"map": 1, "map_files": {}, "chipset_files": {},
"baked": [], "window_colors": 15}`. Out come the two layers as indexed
pictures whose indices are colour-memory entries —what Adeleine decided—,
their tiles and tilemaps, and `layers.json` with the numbers: the
background used 19 colours of a budget of 96, with no merges, and the
layer above took palette 7, with none either. On the right, the lower
half of colour memory as the meadow leaves it, one square per entry:
entry 0 is the backdrop, entries 1 to 15 are the message window's —not
drawn by the map, so crossed—, the background's colours start at 16, and
the layer above's palette is the last row:

![The meadow as Wally leaves it, and its colour memory](tools/wally-meadow.png)

The layers came back identical to what `rm2k-render` drew: nothing was
lost on this map. The ones where something is are further down this
page, under "The same ChipSet, three times".

**`rm2k-snes-events`**, the event compiler, called twice. RM2k has about
130 event commands and a page is a script of them; the console runs a
bytecode with every operand already resolved —an event is its index in the
map's table, a variable its slot in RAM, a text its offset in the ROM's
text block—. The rule is one: **a page is emitted only if all of its
commands can be run**; one the console does not model leaves the whole
page out, since running half a script would leave the game in a state
that does not exist. `scan` compiles every page on its own, before any
map is drawn, to learn the indices and which pages compile; `compile`
compiles them all for real, with the text block, the songs and the troops,
after the maps exist. `culprits` is for people: which commands keep each
page out, which every build leaves beside the ROM as `culprits.json`. More: [Events](internals/events.md), [Lossless:
events](optimizations/lossless/events.md), [Lossy:
events](optimizations/lossy/events.md), [What the compiler ignores
silently](research/2026-10-14-what-the-compiler-ignores-silently.md).

**`rm2k-snes-battle`**, the battle, called twice too. `tables` computes
ahead of time what the console only reads: RM2k's experience curve —in
floating point, which the console does not have— for every level of every
actor, and each map's random encounters with the odds per step turned
into integers the console shifts and compares. `model` answers what the
battle is made of —which skills, to whom, what each enemy can do, which
items, what a troop gives— and lays out its text screen on the grid of
cells. The battle itself is played only by the console: until
2026-12-15 `simulate.rs` played it in Rust too, with the console's rules
and randomness, which a game's tests compared the console against until
2026-11-27 and only the crate's own tests played after
([`the-battle-model-is-played-only-by-its-tests`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-battle-model-is-played-only-by-its-tests.md)). The tests expect RM2k's rules now —each hit in its formula's
range, the books kept, exact where RM2k is—. More: [Lossless:
battle](optimizations/lossless/battle.md).

**`rm2k-snes-screens`**, with `rm2k-snes-text` under it, draws once what
is not a map or a battle: the message window cut into tiles and its font
precomposed for each of the eight places a letter can land in a cell, the
title's menu, the save slots and the pause menu —which share a tile bank,
with each actor's face brought to a palette—, the text screens' inks, the
windows behind them, End Game, the skills screen, and every message box of
the game **reflowed** for a window narrower than RM2k's. Before all that,
`window` counts how many colour-memory entries the message window takes
from the System, since the maps' backgrounds start after them, and merges
the System's colours when it has more than fifteen. More: [Text and
windows](optimizations/lossless/text-and-windows.md), [A window with a
gradient](optimizations/lossy/tiles/a-window-with-a-gradient.md), [The
windows, made cheaper](research/2026-10-11-the-windows-made-cheaper.md).

*For example*, `window` on the test game, whose System is the RTP's, as
the stage's binary answered it until 2026-11-27:

```text
$ rm2k-snes-screens window --data build/data --game-dir build/game \
      --rtp-dir empty/ --request empty.json --out window/
```

with `{}` in `empty.json`: the test game switches to no other System.

The window draws with 30 of the System's colours and palette 0 gives it
fifteen, so the answer is fifteen merges, each the least visible left:
thirteen are greens of the gradient behind the text, which keeps its
bands and loses the shades in between, and two are light blues that go
to their neighbours. The whole System picture before and after, so that
what moved can be seen —the window only draws with its upper half and the
text colours—:

![The System before and after the window's merges](tools/screens-window.png)

![The fifteen merges](tools/screens-window-pairs.png)

**`rm2k-snes-images`**, the pictures: the title and the Game Over at 8
bits a pixel, the picture of a `ShowPicture` as a sprite or —too big for
the sprites— as a 4-bit layer, the battle's backdrops in quality and in a
light fallback, the battlers turned by their hue and cut at half their
alpha, and the animations toned with the console's arithmetic, stacked,
shrunk until they fit their box, with one palette chosen over every frame.
It scales with the `image` crate, brings colours down with Adeleine and
cuts tiles with Voodoo; which pictures go in, and where, is the
converter's. More: [Pictures and
animations](optimizations/lossy/pictures-and-animations.md), [The picture
system](research/2026-10-01-the-picture-system.md).

**`rm2k-snes-movies`**, the movies of a game whose project asks for them:
each decoded and scaled by `ffmpeg`, a picture for every so many of the
console's fields, each picture brought down to 255 colours and black with
Adeleine, and all of them laid out as the stream the ROM reads from the
MSU-1's data port; and the arithmetic of which sizes and rates the console
can show. A library the converter calls, with a cache of its own in the
conversion cache. More: [Movies](internals/movies.md).

**`rm2k-snes-audio`**, the music, last. A game's songs are MIDIs written
for a General MIDI synthesizer with as many voices as it wants; the S-DSP
has eight voices playing samples out of 64 KB. From each MIDI and the
SoundFont the game was composed with, it builds one sample per program and
per percussion key, shared by every song and each with the budget of its
worst package; a stream per song that says what each voice plays frame by
frame; and a **package** per map, the samples it has to have in sound RAM
when it is entered. It writes `musicdata.inc` and the `.msu`, and what a
package lost to fit, which the converter adds to `degradations.json`.
Its MSU-1 tracks, which `advocate build` renders from the same MIDIs
with fluidsynth or takes from a recording, at its own level, are not a
stage; until 2026-11-25 they were its subcommand `msu`. **Each song's
volume ceiling** —the highest headroom that keeps it from clipping— is
measured while the song compiles, by playing what it writes to the S-DSP
in `spc-dsp`, and kept per mix in the disk cache; until 2026-11-28 it was
the binary's subcommand `volume-ceilings`, which played each song of a
built ROM in a libretro core and wrote a table into the game's automatic
patches. More:
[Audio](internals/audio.md), [A single sample
bank](optimizations/lossless/audio/the-sample-bank.md), [Lossy:
audio](optimizations/lossy/audio.md), [The .msu
file](internals/the-msu-file.md).

### `rm2k-snes-mapdata`: the emission

The runtime —the engine, in 65816 assembly— is assembled together with one
`.inc` of data: the constants it is built with and every table it reads.
`emit` writes that file from what every other stage answered, and
**decides nothing that is not about how the cartridge carries it**: which
blocks are shared between maps, how each is cut into LZ2 streams and
whether each fits where the console decompresses it, which segment each
table goes in. It also owns the **VRAM layouts**, the contract with the
runtime that says where a map's tiles, tilemap, sprites and window go: the
maps and the screens read them from here, and `vram` publishes them. A
ChipSet animation whose drawings do not fit their WRAM area is cut here,
and said. More: [The VRAM split](internals/vram.md), [The
cartridge](optimizations/lossless/the-cartridge.md), [A map of the data by
field is born where the tables are written](decisions/the-binary-emitter-ships-with-a-sourcemap.md).

### `rm2k-snes-patches`: what was decided to lose

Everything the conversion decided to lose —which colour was merged with
which in each layer, how a map shows its panorama, at what size each
battle animation is drawn, which fifteen colours each battler was reduced
to— is written as TOML next to the ROM, copied into the project with the
playable cartridge's decisions —`advocate build --write-patches`—, and
**checked against every cartridge** on every build, which says the stale
ones and keeps the comparison in `build/advocate.json`: a change in the
tools that moves a decision shows as a diff someone has to look at, not
as a pixel nobody notices. The decisions travel in the converter's
request; the text they are written as is this library's. Until
2026-11-25 the copy and the check were a command of their own,
`rm2k-snes-patches`.

### The cartridge builder

`advocate`, over one library, `rm2k-snes/cartridge/`.

- **`advocate build`** knows which cartridges the project declares
  —`release`, the one that is played, is required and carries every
  case, in a project that has them: a `cases/` directory, `[cases]` and a
  cartridge's `cases` are all there or none is; page 0, the game as it
  boots, is the tools' own empty case, `nothing`, unless `[cases]
  real_game` names another— and builds the stale
  ones: it calls the converter, the assembler
  and the MSU-1 tracks for each. A cartridge is stale when its **stamp**
  no longer matches: the converter's flags, its cases, and a fingerprint
  of everything that goes into the ROM by content, never by date —the
  whole runtime, `ca65`, `ld65` and `advocate` itself, the dump, the
  project file, the original game's pictures and songs—. Every build
  leaves **`build/advocate.json`**, also when nothing was stale and when
  a cartridge failed: what a game's tests read instead of knowing any of
  this, and "up to date" in it is what the build saw.
- **The assembling** packs what the two `.inc` send to `RODATA` into
  banks, writes the bytecodes' equates, runs `ca65` with the runtime, gives
  the code that does not say its bank the one with room, runs `ld65`, fixes
  the header's checksum and writes the symbols. It refuses to build if a
  generated `.inc` is found inside the runtime's folder, since `ca65` would
  take it over the cartridge's without a word.
- **The space** each bank and each RAM area has left is measured when a
  cartridge is built, into a `space.json` beside its ROM and into the
  file, and `advocate build` ends with one line per cartridge: its free
  data banks, its tightest bank and how much [loose
  code](internals/exhirom.md#the-code-whose-bank-the-build-chooses) still
  goes in. It is **written down nowhere else**:
  how much is left is a property of the build, not of the documentation.

Until 2026-11-25 this was `rm2k-snes-cartridges`, with `assemble` and
`space` subcommands, and `space` measured a ROM when asked.

More: [ExHiROM, 8 MB](internals/exhirom.md), [The cartridge goes to 8
MB](decisions/the-cartridge-goes-to-8-mb.md), [RAM is placed by the
linker](decisions/ram-is-placed-by-the-linker.md).

## The same ChipSet, three times: nothing lost, a little, too much

Which colours a map loses depends on the map, not on the ChipSet: on how
many colours it draws behind the hero, which share one 8-bit background
with a budget, and how many in front of them, where every 8x8 cell draws
with one of the palettes the background leaves. The test game has three
maps on the same `Exterior` ChipSet, made for this: each one as RPG Maker
2000 draws it, as the console draws it, and where the two differ at 15
bits, marked in red. The console's side is the test game's golden for
that map —what snes9x drew, and bsnes the same—; the original's is a
capture of RPG_RT running the folder the test game makes, cut to the
console's window.

**The meadow: nothing lost.** Grass, bushes, flowers and four trees whose
crowns are the only thing in front of the hero. The converter's report
for it:

```text
Map 1 'Meadow': 40x30 cells of 8x8 px
  19 distinct colors, 19 in CGRAM of 96 available, 0 merged
  17 unique tiles of 1200 cells (99% reuse)
  layer above the hero: 5 tiles, 16 colors in 1 palette(s) from 7, 0 merged
```

![The meadow: RM2k, the console, and where they differ](tools/grade-meadow.png)

The red is the two characters: each sprite gets fifteen colours, and the
elder and the hero have a few more, so Adeleine merged those —the first
example of this page, on the elder—. The map itself is identical.

**The garden: a little.** The meadow's grass with a path, a fence around
a well, and in front of the hero two roofs, a dome and a tent —what a
game author marks ★ in the ChipSet so that the hero walks under them—.
The background keeps every colour it draws; the layer in front asks for
48 and gets the three palettes the background leaves, so sixteen go:

```text
Map 2 'Garden': 40x30 cells of 8x8 px
  61 distinct colors, 61 in CGRAM of 64 available, 0 merged
  49 unique tiles of 1200 cells (96% reuse)
  layer above the hero: 71 tiles, 48 colors in 3 palette(s) from 5, 16 merged
```

![The garden: RM2k, the console, and where they differ](tools/grade-garden.png)

The dome comes out a shade greyer and the tent a shade flatter; the
roofs lose a pixel along their edges. It is the loss a player does not
notice unless the two are side by side.

**The showcase: too much.** Ninety-six of the ChipSet's lower tiles, one
each, and its forty most coloured upper tiles, every one of them in front
of the hero through a second ChipSet entry with every upper tile ★. No
game draws a map like this; it is as much as the biggest VRAM layout
holds, and the worst the engine allows: the background asks for more than
its budget, and the layer in front, which would need at least five
palettes for its 64 colours, is left one:

```text
Map 3 'Showcase': 40x30 cells of 8x8 px
  117 distinct colors, 96 in CGRAM of 96 available, 21 merged
  320 unique tiles of 1200 cells (73% reuse)
  layer above the hero: 150 tiles, 16 colors in 1 palette(s) from 7, 49 merged
```

![The showcase: RM2k, the console, and where they differ](tools/grade-showcase.png)

The front row is where it shows: the barrels, the pots, the lanterns and
the stones drawn with fifteen colours between all of them, browner and
greyer than they were. The background, two rows above, lost twenty-one
of its hundred and seventeen and it takes the red mask to find them,
because what Adeleine merges first is what shows the least.

The three maps live in the-advocate's `test-game/`, as `.tiles`
—`src/maps/Map0001.tiles` to `Map0003.tiles`— and each has its golden in
`tests/golden/`, so a change in Adeleine or in Wally that moves a merge
shows on a map small enough to look at.

## Two decisions worth knowing before reading any of it

- **Adeleine decides which colours are lost**, and Voodoo only converts a
  picture that already fits and refuses one that does not. The test for
  which side something belongs to: does it change a pixel of what is seen?
- **The event compiler leaves a page out whole** rather than run part of
  it, and a report says which command kept which page out. Something the
  console can do with less than RM2k is done with less, declared as debt
  in `degradations.json`.

## Running them by hand

Each command prints what it reads and what it writes with `--help`.
Besides `advocate build` and `advocate import` and `export`, what a
person runs by hand:

* `advocate build NAME --into DIR -- FLAGS`: one cartridge converted and
  assembled somewhere else, with more flags for the converter, without a
  stamp and without touching `build/advocate.json`.
* `advocate build-id FILE`: which build a `.sfc`, a save or an emulator's
  savestate comes from —see [A build says which it
  is](decisions/a-build-says-which-it-is.md)—.
* `advocate compare BEFORE.sfc AFTER.sfc`: whether two builds are the same
  program, which is how a mechanical change is shown harmless. Byte for
  byte, but for the build's id each ROM carries and the header's checksum,
  which change with every commit; where the id is, each side's `.dbg`
  says, the one `ld65` leaves beside the ROM; and the `.msu` beside each
  up to its tail, where the debug screen keeps the id's letters, which
  the `.dbg` gives too. What differs past them is told with its address,
  segment and nearest label. A cartridge with the debug screen built
  before 2026-12-12, whose `.dbg` does not say where the tail is, differs
  past them when the two ids are written with different letters: it
  compares built with the same `[rom] fixed_build_id` on both sides.

The steps of the road the converter alone takes —a whole map, the
battle's tables, the compilation of every page, the screens, the full
pictures, the emission, the music, a build's patches— are functions it
calls, and no binary runs them on their own; neither do the MSU-1
tracks, which `advocate build` renders. Until 2026-11-27 Wally's binary
answered `layers`, `bakeable` and `split`, the event compiler's the
culprits report, and the battle's `model`, `simulate`, `lines`,
`experience` and `field-skill`, which ABL's tests compared the console
against: they hold it to RM2k's rules now, in the harness. And the
converter's binary answered a game's tests the questions it asks itself
—`leaders`, `map-context`, `boxes`—, and the screens' and the emission's
had theirs:
`rm2k-snes-screens render`, a screen as the console has to show it, which
ABL's tests compared the console against and compare against goldens of
what the ROM showed now; `refit`, `window` and `equip`; and
`rm2k-snes-mapdata vram`. Every message box the converter reflows is
checked at every build against the reflow's promise —it fits, and says
the same words—, and a box that breaks it stops the build.

What a game's tests read **of a built cartridge** they do not ask a
binary: where each RM2k variable and each (actor, skill) pair lives in the
ROM is `slots.json`, beside it; which pages do not compile,
`culprits.json`; and the engine's numbers, the screens' and the battle's
geometry and the `.msu`'s layout are equates of the `.inc`, which `ld65`
writes into the `.sym` and the `.dbg` at no cost in ROM —the ones the
runtime does not name, `for_readers` in `rm2k-snes-mapdata`'s `emit.rs`
writes for them—: how many colours the message window takes is
`CGRAM_BASE` less one, and the battle font's advances are the ROM's
`font_advance`; the `.msu`'s index is `msu-index.json`; and what each
song's stream writes to the DSP, the compiler's spec the tests hold the
65816's decoder to, is `music-writes/<song>.json.gz`, one compressed file
per song because a whole game's are tens of megabytes of JSON. Until
2026-11-25 the tests asked `rm2k-snes-events
scan`, `rm2k-snes-convert scan`, `rm2k-snes-mapdata engine`,
`rm2k-snes-screens layout` and `rm2k-snes-battle layout`, which went;
and a troop's page triggers, `rm2k-snes-convert compile`, which went for
the LDB read with RM2k's rule. Until 2026-11-27 they asked
`rm2k-snes-audio` for the writes (`decode`), the `.msu`'s index and its
signature (`msu-index`, `msu-sign`), a sound effect's WAV, a song's file
and a pitch (`wav`, `find-song`, `pitch`) and the engine's constants
(`constants`), and compiled made-up jobs with `compile` and `keys`: those
tests went to the crate, over songs it makes, and the rest are read from
the build or are rules of the console and of RM2k's files, written in
the harness.

### A port's game in RPG Maker, and back

A port's game lives in its `data/`, with the port's edits —see [A port
edits its game in `data/`](decisions/a-port-edits-its-game-in-data.md)—,
and RPG Maker 2000 and EasyRPG open RPG Maker's own files. `advocate
export` writes the first as the second, and `advocate import` brings it
back. Standing in the port's directory, the one with its `advocate.toml`:

```sh
# 1. the original game, unzipped somewhere of your own
unzip <the game>.zip -d ~/edit/game
# 2. data/ over it: the .ldb, the .lmt, every .lmu and the images
advocate export data ~/edit/game
# 3. open ~/edit/game in the editor, edit, save
# 4. the edited game back into data/
advocate import --game-dir ~/edit/game
# 5. what changed is the edit, and only it
git diff data/
```

**`data/` exported and imported again without editing comes back
identical**, on every port, and a game with no edits exported from its
`data/` gives back its own `.ldb`, `.lmt` and `.lmu` byte for byte:
Ditto writes the binary from the values, so the resolved view packs to the
same bytes as the exact dump, and a fresh checkout does it.

What `export` does to the game's directory, so that importing it gives
`data/` back: it writes each file over the game's own, under the name the
game already has —some games ship `RPG_RT.LDB` in capitals—; it removes a
`.lmu` the dump does not have; and, when the dump has images, it leaves
the game's image folders holding exactly the dump's, removing what the
dump does not have —a picture the port took out would come back on the
next import otherwise—, so an `.xyz` of the game is a `.png` in it
afterwards, which RPG Maker reads the same. Music, sounds, `RPG_RT.ini` and the
rest are not touched, which is why it goes over the unzipped game and not
an empty directory: RPG Maker opens only a whole game, and `export` says so
when there is no `RPG_RT.ini`. It also takes an exact dump written by
hand, such as the test game's `src/`, whose lists it writes
contiguous: RPG_RT does not open a database whose lists skip ids.

What the editor writes that the port did not mean to change shows in the
diff of step 5, to be let go with `git checkout -p`.

**`import` needs no project** when it is told where everything goes:
with `--game-dir`, `--data` and, for a `.zip` game, `--cache`, it reads
nothing of an `advocate.toml`, so a game can be imported anywhere to look
at it.

### How the pictures on this page were made

Every picture above comes out of two scripts in `figures/tools/`, at the
root of this book's repository. `make.py` counts pixels, writes each
tool's request, runs the tool from the PATH and pastes the answers side
by side. It runs Adeleine, Voodoo, LZ2, Gunter and `rm2k-render` as
commands, which they were until 2026-11-23: to make their pictures again
it needs those five installed from the-advocate at `ca74a4d4`, the last
commit that had them, `rm2k-snes-screens` from `2b4f8cf2`, the last that
had its binary, and the rest from today's tools. It takes the EasyRPG RTP, a SoundFont and the test game's
`build/` —made with `just game` in the-advocate's `test-game/`— as flags,
and prints what each command printed, which is where the numbers quoted
above were read from on the day the pictures were made; the tools move,
so the way to know today's is to run it again. `grades.py` makes the
three-way pictures of the graded maps from the test game's goldens and
the originals kept next to it in `originals/`: a capture of RPG_RT, which
nothing here can run, so those are made by hand when a map changes. The
converter's reports are from the test game's `build/release/converter.log`
(it builds `--release`, the clean build).

The pictures are the [EasyRPG RTP](https://github.com/EasyRPG/RTP)'s:
`ChipSet/Exterior.png` by Jason Perry, CC0, and `CharSet/People1.png`
by VictorSena and `System/System.png` by andwhyisit, both CC BY 4.0. The
piano is the one FluidR3's General MIDI bank carries at program 0.

The tools are installed on the PATH with `just install`, from the root of
the-advocate, the tools' repository; its `LAYOUT.md` says where each one
lives, and how a checkout that changes one installs its own copy first on
the PATH of its recipes.
