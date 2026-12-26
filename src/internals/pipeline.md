# The pipeline

What each step does and why the tools read a JSON dump is in [From a game
to a ROM](../pipeline.md). This is the same road with the names of the
crates that do each step and what each one leaves behind; from the dump
on, it is all one process, `advocate build`, calling them as libraries:

```text
--game-dir (.lmu .ldb .lmt         --advocate import, with Ditto-->  data/ (JSON
  and the images)                                                    and the images)
data/ + MIDI and WAV              --the converter, rm2k-snes-convert--> build/<rom>/
  (--game-dir, --rtp-dir)           (its stages compiled in: wally,   mapdata.inc, musicdata.inc,
                                     events, screens, images,
                                     battle, mapdata, patches, audio)
                                                                  <rom>.msu (battle backdrops),
                                                                  patches/ (decisions),
                                                                  degradations.json
runtime/*.s + those .inc    --the cartridge library's assemble-> <rom>.sfc + <rom>.sfc.sym
                                    (their data's bytes into      and, with [rom] msu = "required",
                                     a .bin beside each, bank     what does not fit, behind <rom>.msu;
                                     packing, ca65 + ld65)        space.json, what it has left
<rom>.sfc + MIDI or recording     --rm2k-snes-audio's tracks----> <rom>-N.pcm
  and the movies' sound             (fluidsynth, ffmpeg)
every cartridge                   --advocate build, at the end--> build/advocate.json
```

The paths on the right belong to the game's project —where its
`advocate.toml` is, which declares them; `build/` is always beside it—,
and `<rom>` is its `[rom] name`. `advocate build` does all of that for
each cartridge the project declares, and leaves `build/advocate.json`:
the project as the tools read it, the machine values it was given, each
cartridge with its cases, whether it is up to date and its space, the
versioned patches compared, the memory map and the runtime's sources,
which is what a game's tests and recipes read instead of asking a
binary. Until 2026-11-25 the build was `rm2k-snes-cartridges`, which ran
`rm2k-snes-convert` and `rm2k-snes-audio msu` as processes.

**`ffmpeg` is a program of the machine, run from the PATH**, and has two
uses. The tracks: a song that the game ships as a recording, and a movie's
sound, are decoded with it. And, since 2026-12-23, the converter itself: a
project with `[movie]` has its movies decoded and scaled by it, into the
pictures that go in the `.msu` —see [Movies](movies.md)—. That is the one
place the converter runs a program, and only for a game that converts a
movie: without `ffmpeg` that build stops, saying so, and every other game
builds as before.

How A Blurred Line calls it, with which recipes and which flags: [its
pipeline](../ports/abl/pipeline.md). In which order the converter's
stages decide, and which budget each spends: [the converter's
stages](the-converters-stages.md).

## What the cartridge does with less than RM2k

Next to each ROM the converter writes `degradations.json`: **every place
where the cartridge runs something with less than RM2k does** —a command
accepted without being done, a parameter read and dropped, a graphic
change skipped, a teleport to a map the cartridge does not carry turned
into a message box, a ChipSet animation cut to fit, a map's rain or
battle animations not drawn—. A page left out whole is not in it: that is
`culprits.json`, beside it, which says which commands keep each page out.
Nor are the colours the converter merged,
which are the patches' (`patches/`, above).

It is **complete by construction**: each entry is noted where the loss
happens, not kept in a list by hand. The event compiler notes the
commands, in the arm of `compile.rs` that compiles each one, and its
`losses.rs` keeps where it is; Wally notes what a map does not draw, the
emission what it cut, the screens what they cut or merged, the converter
its own decisions —the events left out for RAM, a hero's flash on a shared
palette—, and the audio stage what a package that did not fit in the ARAM
lost, which it answers beside its files —and leaves in its `audio.json`
under `losses` too—; `degradations.rs` in `rm2k-snes-convert` gathers them
and writes the file after the music, which runs last. A page that does not compile takes its losses
back, as it takes its texts back, so what is listed is what reaches the
cartridge.

Each entry has a `kind`, a stable slug to count by —`system-bgm-not-changed`,
`route-repeat-dropped`, `flash-shared-palette`…—, a `text` that says what
is lost, and where, as precisely as whoever lost it knows:

- **a map's page**: `map`, `event`, `page` (RM2k's numbers), the event's
  cell as `x` and `y`, and the index of the `command` in the page, with
  its `code` and `name`; `page` is null when a whole event is lost;
- **a pasted body**: a common event, or another event's page, that a
  `CallEvent` pastes into the page goes in `via`, with the command each
  one was at, under the call's command. A `CallEvent` compiled as a call
  —`OP_CALL`, `OP_CALL_PAGE`— has no `via`: the callee's losses are its
  own, under the common event or the page it is, and the call's own loss,
  if any, is at the call —a callee with no code, `call-skipped`; a chain
  deeper than the console's call stack, `call-stack-exceeded`—;
- **a common event** that runs as a shared body or a parallel one:
  `common` and its `command`, and the file's `commons` says how it runs
  —its trigger and switch— and which pages call it. An automatic one that
  shows small pictures is also copied into the maps where the copy draws
  them, as the pages of an added last event (`common_pages.rs` in
  rm2k-snes-convert; see [the converter's stages](the-converters-stages.md)): what
  the copies lose is not listed again, it is the common event's;
- **a troop's page**: `troop` and `page`, and its `command` in RM2k's list;
- **a map**: only `map`, and `events` when it is about some of them;
- **the cartridge**: no place, for its screens and its battle text.

### A map left out says why, and what can be done

A map the console has no room for is left out of the cartridge
(`map-left-out`), and the file has, only then, one more key:
**`maps_left_out`**, a report of each. It is written for whoever has nothing
else, a person or an AI: `advocate build` ends with a few lines a map and the
file's path, and the converter's log has the same as text.

- **`map`** and **`name`**, as RPG Maker's editor names it: `Map 0028 "Asgars
  Schloss"`. The events in the rest are ids, a run of them by its ends —`3,
  12-17`—, and **`events`** names the ones that ask for sprites: `event 0012
  "Guard" at (14, 7)`.
- **`stats`**: its size, its ChipSet, its panorama, its events —how many the
  console's RAM left out before, how many are sprites, how many went into the
  map, some of the first among them, and how many draw nothing—, the keys of
  `[graphics]` that make room and the project has on, and the console's mode
  and the bits of its ground in the conversion that came nearest.
- **`problem`**: what is in the way. Whether one kind of tile is too much on
  its own, in every way tried, or they only do not fit together; how near it
  came and with what; and what its two layers took before and after events
  were drawn into them. The counts are the nearest conversion's. There can be
  two for one kind of tile, and the text says so: what passes the most any
  layout has, and what passes the layout that lacked the least in all.
- **`sprites_asked_by`**: the sheets that ask for the sprite tiles, the most
  first, with their events. With a slot for each drawing, 16 tiles, which is
  how a map goes that fits.
- **`cache_names_asked_by`**, only when a [cache of
  slots](vram.md#when-not-even-taking-turns-is-enough-a-slot-cache) has too few
  names for the map: how many each character asks it for, how many of those a
  page shows, and which events a route turns, and from where.
- **`strategies_tried`**: each way of making room that was tried: what the map
  took so (`takes`), the layout that lacked the least (`nearest_layout`), what
  it lacked (`short_by`) and what else was on at once (`together_with`). One
  that changed no number says only whose they are. One that takes events out of
  the sprites says which it did not take and why, in `events_not_taken`, with
  the sprite tiles only those ask for.
- **`strategies_not_qualified_for`**: the ones the map did not qualify for, and
  why; several for one same reason, together.
- **`ways_out`**: what somebody can do: a key of `advocate.toml`, an edit of
  the game's `data/` (see [`data/` is the resolved
  view](../decisions/data-is-the-resolved-view.md)), or going without the map.
  Each has `what` in a few words, `how` —the key, or the file and the edit—,
  what it `gives`, as far as is known, and the page of this book that explains
  it. When what to edit was worked out, **`edits`** has it one by one, the ones
  that give the most first: which cells to draw again and the 8x8 tiles each
  saves, which events to stop turning, which to leave with a single page and
  what they stop changing with.
- **`see_the_original`**: the command that opens the map in [EasyRPG
  Player](https://easyrpg.org/player/), as a new game has its switches.

**It says only what the conversion measured.** The strategies go in an order,
each on top of others, and not in every combination: where a number would be a
guess, the report says it was not worked out.

**No list of strategies is kept by hand.** The ones there are, with their
names and pages, are the `strategies!` of `report.rs` in
`rm2k-snes/wally/src`, and each answers from the place that decides it. A
conversion of the map with something changed is written down by the one
function that converts it, which takes its whole request apart: a new field
does not compile until somebody says there whether it is a strategy. One that
declares itself and never answers is a test in red.

The list is sorted that way —the maps by map, event, page and command,
then the common events, the troops and the cartridge— and `counts` says
how many of each kind there are. The converter prints the total as it
writes it.

## When a cartridge is rebuilt

`advocate build` rebuilds a cartridge only when its stamp
—`stamp.txt`, next to the ROM— no longer matches: the cartridge's converter
flags, its test cases, and a **fingerprint** of everything else that goes
into the ROM. The fingerprint looks at contents, never at dates:

- the whole `runtime/`, and the binaries that build: `ca65`, `ld65`, and
  the running `advocate` —the converter, its stages and the assembler are
  libraries compiled into it—, not whichever is first on the PATH;
- the game's dump, `data/`, whole —each file with its name, since the
  images are looked up by it, below—, its project file and the files that
  file names —custom menus, its own font, its ExFont's sheet—;
- **the original game's resources**: every file below `--game-dir` with an
  extension the stages read —`.png`, `.bmp`, `.mid`, `.wav`, `.mp3`—, with
  its name. Not the `.lmu`, `.ldb` and `.lmt`, which reach the ROM through
  the dump, nor the saves, which change whenever someone plays the
  original. It is what the stages *can* read, not what they read: a
  resource the game ships and never uses goes in too.

**A game or an RTP that is a `.zip` goes in by the `.zip`'s content**,
whole: hashing even the biggest of the ported games takes tens of
milliseconds.

**The RTP and the SoundFont, as directories, go in by their path, not
their content**:
they are not edited, and hashing them would read them on every run. If one
is changed in place, `advocate build --force` rebuilds the cartridges
named —or all of them— without looking at the stamp. The MSU-1 tracks do
not need it: they are outside the stamp, and their own cache keys on the
SoundFont's content.

Without `--game-dir` the fingerprint is an error, not a guess. **Whether
a cartridge is up to date is what the last build saw**: `advocate build`
writes it into `build/advocate.json`, and a game's tests read it there
instead of computing the fingerprint again —every recipe that runs tests
builds first, and a `pytest` run by hand after editing a source runs the
ROM of the last build (taro's, 2026-11-25)—. Until that day the tests
asked `rm2k-snes-cartridges --list --json`, with the machine flags of
building.

## Where a build's time went

**Each cartridge built says it twice.** Its line at the end of the build
—`release: built in …`— gives the total and the three dearest phases,
each with `(from the cache)` when the cache answered all it asked, and
how many of all the answers asked the cache gave: on a warm build the
dearest phases are what the cache does not keep. A cartridge that was up
to date says only that. And the end of its `converter.log` has the whole
of it: every phase with its wall time and what the cache gave it, then
the map requests Wally took longest over —a map, or a map with one of
the ChipSets its pages swap in—, of those the cache did not answer. The
MSU-1 tracks' line says how long they took.

The phases are the converter's, in order —reading and scanning the
game, preparing the maps, Wally's maps, the maps' pictures and battles,
compiling the events, the screens, the pictures and the battle, the
emission, and the music with the `.msu`—, then the assembling's: the
bank packing, `ca65` —its object from the cache or not— and `ld65`.
What the cache gave a converter's phase is counted in the stages'
answers it asked for (`stage::call` in rm2k-snes-convert); the music
keeps its own cache of volume ceilings, and its own line in the log
says how many were new.

It costs an `Instant` at each phase's boundary, one around each of
Wally's requests and two counters a stage call, and nothing inside a
stage: see `timings.rs` in rm2k-snes-convert. It was added on
2026-12-04, after finding out where a cold build of Vampires Dawn spent
its time had taken spans patched in by hand: see [where a cold
build spends its time](../research/2026-12-04-where-a-cold-build-spends-its-time.md).

## What a build holds in memory

**The maps' phase is where a cold build's memory peaks**: Wally converts a
map per core, and a map's pictures are four bytes a pixel of the whole map,
one per layer and per drawing of its animated tiles. Two things keep it
down:

* **No drawn picture outlives its conversion.** A map's conversion asks for
  the same background many times over, so it remembers the answers it can be
  asked again —`layered` in Wally's `map.rs`—; what it remembers is
  `Settled`, in `layers.rs`: the map without the pictures it was drawn
  from. Anything new that a later step wants to ask of them is worked out
  there, before they go. What Adeleine decided, a byte a pixel, stays, and
  is shared and not copied.
* **What is freed goes back to the system.** `advocate` fixes glibc's
  threshold for mapping an allocation on its own —`memory.rs`—: left to
  move, as it does by default, each thread's heap keeps what its biggest
  map took until the build ends.

The stages' answers are held until the end of the conversion; next to the
pictures they are little.

## `ca65` reads the data's bytes as bytes

The converter and the music write every data block as text, sixteen
`$xx` to a `.byte` line, and parsing those lines was most of what `ca65`
spent on a big game. So the assembling, before packing, takes the bytes
of each run of them into a `.bin` beside the generated file
—`mapdata.inc` into `mapdata.bin`, `musicdata.inc` into
`musicdata.bin`— and leaves the block's label and, under it, an
`.incbin` with where its bytes start in the `.bin` and how many they
are: the same bytes at the same place. What the linker resolves
—pointers, tables of labels—, the constants and anything with a comment
stay text, and so does a run of up to four bytes, which Mesen2 would
take for an instruction under an `.incbin`. The bank packing counts and
splits an `.incbin` from its line, and opens the `.bin` only for what
goes to the `.msu`; `ca65`'s object in the cache is keyed by the `.bin`s
too. See `incbin.rs` in rm2k-snes-cartridge. Since 2026-12-04: see
[`ca65` reads the cartridge's data as
text](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ca65-reads-the-cartridge-s-data-as-text.md).

## The conversion cache

What a build computes and another can reuse goes into one directory,
`--cache` —by default `cache/` in the project's build—: each stage's
answer, `ca65`'s objects, the volume ceilings, the MSU-1 tracks —hard
links to the build's `.pcm`, so they cost nothing while a build keeps
them—, each movie's pictures as they go in the `.msu`, and the games
unpacked from their `.zip` and with the port's own
files on top, below. Each value is a file `<category>/<key>`, and its key
carries the contents of what it was made from and with —the inputs, the
code that made it—, never a checkout's paths, so a machine can point
every checkout's `--cache` at the same directory and a new worktree finds
what another one already built. A value is written aside and renamed into
place, whole or not at all, because two processes may make the same one
at once; and `NO_CACHE=1` is how a build is checked against it: with and
without, the ROMs must come out byte for byte equal. See `cache.rs` in
`rm2k-project`.

**What nobody used in four days is deleted** (taro's, 2026-11-28):
since a key carries the code that made the value, each change leaves a set
of answers behind, and on that day the
machine's cache had reached 92 GB in five days. Each use of an entry
—reading it, fetching it as a hard link, a build finding its own copy of
a track still the cache's— stamps it by its **access time**, written by
the cache itself, because the kernel's is not to be trusted —`relatime`
writes it once a day at most, `noatime` never, and a hard link is not
even read—; not by its modification time, which a track shares with the
build's `.pcm`. And once a day, `advocate build`, before touching the
cache, deletes every entry whose stamp is more than four days old,
and what a process that died left half written.

**Nothing is deleted while a process that may read it lives.** Every
process that uses the cache holds a shared lock on its `.lock` until it
exits —`Environment::unpack` takes it too, so a tool reading the game
below the cache holds it even when it unpacks nothing—, and the sweep
needs it exclusive: a build that finds the cache held by anyone else
does not sweep and does not wait, and the next build will. Locking each
entry would let the sweep run beside other builds, but nobody would
reliably unlock what a crashed process held; a lock that goes with the
process is released however it dies.

**A stage's answer is keyed by its stage's code, not by `advocate`**,
since 2026-12-18. The converter's build script, `build.rs` in
`rm2k-snes-convert`, hashes for each of the five stages the cache keeps
—Wally, the pictures, the screens, the battle, the event compiler— the
sources of its crate and of every crate of the workspace it is compiled
with, as the manifests say, with `Cargo.lock`, every manifest, the compiler
and its flags, and the converter's own files that call the stages. So a
change to the runtime's emission or to the packing leaves Wally's maps
where they were, a change to Wally leaves the pictures', and a merge finds
what its branch's worktree already built. What the script could not see
—a file included from outside its crate, a variable read when compiling, a
build script of a stage's, a stage called from another file— does not
compile. And `just install` deletes the `advocate` of a compilation during
which a stage's source changed, since its hash and its code could be of two
different moments.

## A game or an RTP as a `.zip`

`--game-dir` and `--rtp-dir` take a directory or a `.zip` of one, with the
game's files at the root of the archive. Nobody reads inside the `.zip`:
the lookups are several, in several processes, and some hand a path to
`fluidsynth` or `ffmpeg`. Instead, every tool that reads the game calls
`Environment::unpack`, in `rm2k-project`, right after reading its flags;
that unpacks the `.zip` once into `zip/` in the project's cache, named by
its content, and from there on the value is that directory —also for the
tools it runs—. A tool that forgets to call it gets an error, not an empty
game: a lookup that finds nothing in the game falls back to the RTP without
a word.

`advocate import` unpacks it into the same `zip/`, but not through
`Environment::unpack`, which also puts the dump's images in place of the
game's (see below): what is imported is the game as its author left it.
A game's tests take the directory a build read it from, the `machine` of
`build/advocate.json`, the same copy. Until 2026-11-25 both asked
`rm2k-snes-project --unpacked game_dir`, and until 2026-11-27 a game's
`dump` recipe read the `.zip` itself, with a script of the ports.

A `.zip` is what keeps the original game untouched: what the port changes
it edits in its dump, not in the game —see [A port edits its game in
`data/`](../decisions/a-port-edits-its-game-in-data.md)—.

## The game's images, from the dump

`advocate import` brings the game's image folders —RM2k's, `ChipSet/`,
`Picture/`, `System/`…, as the game spells them— into the dump beside
`maps/` and `db/`, and a port edits them there. Each image is copied as it
is but an `.xyz`, which is written as [its
PNG](../tools.md#rm2k-xyz-rpg-makers-own-image-format). The lookups that open an
image are several, in several processes, and all of them look in
`--game-dir`; so `Environment::unpack` does, right after the `.zip`, what
it does with it: it builds the game with the dump's images in place of
its own, in `game/` in the project's cache —links to the game's other
files, its music and sounds, and the dump's images copied, with the songs
and sounds the port adds in the dump's `Music/` and `Sound/`—, named by the
game's identity and by the names and contents of what came from the dump,
and from there on
`--game-dir` is that directory, also for the tools it runs. A copy is
never half of two versions: it is written aside and renamed, like the
`.zip`'s. A dump without images, from before 2026-12-12, is refused when
the game has some: it would build a cartridge with none.

**The stages' cache asks for each image by its own content**, not by that
directory's name, which any image or song of the game changes: one picture
edited is one picture drawn again. Until 2026-12-22 it was all of them. A
folder a stage searches is the exception: it goes whole.

The directory carries `.rm2k-game.json`: a tool that receives one already
built keeps it. `build/advocate.json` names the same directory as the one
the game is read from, so a game's tests see the dump's images too. See
`images.rs` in `rm2k-project`.

## A port's edits, in the dump

A port's maps, common events and ChipSets are the dump's own, edited:
every stage reads them where it reads the game's, and nothing is put over
the dump. Two things the converter still writes over it. One is the
project's `[maps] debug_start`, when the cartridge boots on its map: it asks
Ditto for a dump that is the game's with the tree's start position replaced
(`Dump::with_changes`, every other file a link to the game's), in
`build/start/dump-<hash>/` of the project, written aside and renamed; and
from there on `--data` is that dump for every stage it calls. See
`start.rs` in rm2k-snes-convert. The other, before it and in the same way,
in `build/start/frames-<hash>/`, is the frames a game draws around its
messages with pictures, whose commands become the message window's: the
common events and the maps that name them are written, and the rest linked.
See `message_frames.rs`, and [A message's frame is the message
window](../decisions/a-message-s-frame-is-the-message-window.md). The same
walk finds **the portraits** beside those messages, and with them the
conversion can run twice: the first time they are pictures, and if some map
had no room for its own, a second one starts over with a dump where those
maps' are the message's face. The stages the change does not reach answer
from the cache, and the log keeps only the second.

Until 2026-12-12 a port's edits were **manual patches**: whole files in
`patches/manual/` that went over the dump —a map, a common event, in a
dump of their own like the start's; a file that replaced the game's by
name, in a game of its own in `own-files/` of the cache; a ChipSet added
as a record and a recipe its image was built from, into the project's
`build/patches-manual/`—. The task that folded them into the dump is
[`the-ports-edit-data-instead-of-patching-it`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-ports-edit-data-instead-of-patching-it.md).
