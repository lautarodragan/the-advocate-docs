# The `.msu` file: data the MSU-1 serves to the ROM

The MSU-1 has two parts: the audio tracks (`<rom>-N.pcm`, which
`advocate build` renders, see `rm2k-snes/rm2k-snes-audio/src/tracks.rs`) and a
**data port** that reads `<rom>.msu` as a stream. Until 2026-09-25 the
`.msu` was empty and only served to turn the MSU-1 on. Since that day it
carries **the battle backdrops**, which started as a pilot, and since
2026-09-27 **all of the game's**, whether or not they are in the
cartridge's maps: see "The backdrops" below. And since 2026-09-26, behind
them, **the quality sound effects** of each audio package: see "The
effects" below. And since 2026-10-11, only in a game whose ROM does not
reach, behind everything, **what does not fit in the ROM**: see "What does
not fit in the ROM" below. And since 2026-11-16, in the same region and in
every game that has it, **the debug screen's font, names and windows**: see
"The debug screen" below.

The ROM carries the backdrops the cartridge's battles ask for, and **light
ones**: 128x64 at 4bpp and 16 colors, which the ROM doubles in size,
against the 256x128 at 8bpp and 96 colors of the `.msu` —see `scene.rs` in
`rm2k-snes-convert`—. That way you can tell by eye which side the backdrop
came from, and each one costs in the ROM an eighth of what it weighs in the
`.msu`. A battle whose backdrop the ROM doesn't carry uses, without MSU-1,
a fallback one.

## The rule

**Without MSU-1 the game works the same.** taro plays in Mednafen, which
doesn't have it (in its default module; see [the
emulators](../reference/snes/emulators.md)). So what comes from the `.msu`
**replaces** something the ROM already has, never adds it: without MSU-1,
with a `.msu` from another build, empty or truncated, or if the MSU-1
doesn't finish seeking in time, the ROM uses its own.

**The one exception is a game whose ROM does not reach**, and it is the
project's decision, not the converter's: see [the MSU-1 is required only
when the ROM does not reach](../decisions/the-msu-1-is-required-only-when-the-rom-does-not-reach.md)
and "What does not fit in the ROM" below. LISA: The First is one by its
[music](../ports/lisa-the-first/decisions/the-msu-1-is-required-for-the-music.md),
all recordings, though its ROM reaches; and The Longing Ribbon, [by
both](../ports/the-longing-ribbon/decisions/the-msu-1-is-required-for-the-music-and-the-room.md). **And the other is the debug
screen**, which is not the game: without the MSU-1 START does not open
it, and the rest is the same game. See "The debug screen" below. **And a
game's movies**, which no ROM could hold: without the MSU-1 a `PlayMovie` is
skipped and the page goes on, as it did before any movie was played. See
"The movies" below.

## The port, from the console's side

```text
$2000..$2003  write: the position, 32 bits little-endian. The write
              to $2003 is the one that seeks.
$2000         read: bit 7 set while seeking ("data busy")
$2001         read: the next byte; advances by itself
```

It is read by DMA with the source **fixed** at `$00:2001` —bit 3 of
`DMAP`—, which runs at the speed of any DMA, 8 master cycles per byte:
32 KB are about three quarters of a frame, the same as from ROM. Which
emulators implement it: in [the emulators](../reference/snes/emulators.md).

## The format

`rm2k-snes-audio` builds it, in `msu_data.rs`, and its documentation is the
reference: an 8-byte signature (from the sha256 of what follows), `"ABLD"`,
the version, an index of `(position, length)` per entry, and the entries.
Each backdrop is two: its 512 tiles of 8bpp and its 96 colors, exactly as
they go to WRAM and CGRAM. The ROM has something else in `backdrop_dir` and
`backdrop_cgram`: the light fallback, which `scn_fill` and `scn_double`
expand to 8bpp and double in size.

The layout, since version 3 (2026-12-07):

```text
$000000  the header and the index, padded with zeros up to $20000
$020000  the game's backdrops, by number: backdrop k takes $8200
         bytes from $20000 + k × $8200 —its tiles, and $8000
         further on its colors; the rest is padding up to the
         512-byte sector—
behind   the effects, from the end of the last backdrop place
```

**The backdrop region is fixed**: backdrop k is at the same byte in the
`.msu` of any cartridge, because a backdrop's number comes from the game
and not from the maps that are carried (see "The backdrops"). In version 1
they went right behind the index, and the index grows with each
cartridge's effects: a backdrop's place moved with any audio change. In
version 2 (2026-09-27) the region started at $10000, room for some eight
thousand entries in the index: Vampires Dawn went past it when its
summons compiled, whose sound effects every audio package carries. How
many backdrops there are and how much the `.msu` weighs is printed by the
converter, in `converter.log` ("`.msu:` N backdrop(s) and M sound
effect(s) in B B").

The converter writes it —it is the one that has the bytes and decides the
order—, next to each `.sfc` and with its name: `advocate build` passes
it `--msu`. Both cartridges carry it, and the test of the MSU-1 path
runs on `release`, which is the ROM that is played.

## How the ROM knows the `.msu` is its own

The converter emits in the `.inc` the signature it wrote
(`msu_data_signature`) and where each backdrop ended up
(`msu_backdrop_pos`, by backdrop number: it is the arithmetic above, in a
table so the ROM doesn't multiply). When a battle with a backdrop starts,
`msu_data_valid` —in `runtime/msu1.s`— seeks position 0 and compares
the 8 bytes; if they match, `scn_fill` and the colors of `scene_upload`
—in `runtime/battle_scene.s`— read from the `.msu`, and `SCN_MSU` is
left at 1.

**The signature is of the content, not of the commit**: a `.msu` from
another build with the same backdrops is accepted, and that is fine,
because they are the same bytes in the same positions. (The light
fallback, "The light fallback", didn't change the `.msu`: the quality one
is the one from before, byte for byte, and with it the signature.) What it
does **not** cover: a `.msu` with the header intact and the data damaged.
The ROM can't hash 32 KB per backdrop at the start of each battle.

The positions come from the `.inc` and not from the file's index: once the
signature is accepted they are the same data, and reading the index would
be one more seek per battle. The index stays for the tools —the build
also leaves it beside the ROM as `msu-index.json`, which a game's tests
read— and for adding entries without changing the format.

## The backdrops

**The game's backdrops** are all the ones a battle can ask for: the ones
named by the `EnemyEncounter` and `ChangeBattleBG` commands of the whole
game, those of the map tree and those of the terrains. They are sorted by
name ignoring case, which is how RM2k looks them up, and each one's place in
that list is its **number**: `scene.game_backdrops`. A name that is in
neither the game nor the RTP (`RTP_DIR`) doesn't go in; that battle
goes without a backdrop, as in RM2k.

Which backdrop a battle asks for is RM2k's rule —`Game_Map::SetupBattle`
and `Spriteset_Battle` in easyrpg-player—: the one the `EnemyEncounter`
names; or, if it is a random encounter or the command asks for "the one of
the place", the map's, going up the tree; and if the map names none, **the
one of the terrain of the cell the hero stands on**. The ROM resolves that
one when the battle starts (`scn_terrain`, in
`runtime/battle_scene.s`), with `backdrop_terrain`. That is how the
battles in the world come out.

**The ROM carries all the ones the cartridge's battles can ask for**: the
ones the troops name, those of the maps with random encounters and those of
the terrains of those maps when they name none —see `scene.rs` in
`rm2k-snes-convert`—. Without MSU-1, a battle whose backdrop the ROM
doesn't carry uses **the fallback**, `[battle] fallback_backdrop` in the
project file —why that one, in its comment—: `backdrop_fallback` says, by
backdrop number, which of the ROM's is drawn. taro asked for it on
2026-09-27, because the battles in the world came out black, and black is
confusing; the same day they asked for the ROM to carry all of `release`'s,
and since then the fallback is left for a troop that fights "of the place"
in a map without encounters, where the converter can't know what terrain
the hero will be standing on. With MSU-1 each battle reads its own from the
`.msu`. The ROM carries two numbers per battle: `SCN_BACKDROP`, the game's,
which is the one looked up in the `.msu`, and `SCN_FALLBACK`, the ROM's.

What each backdrop the ROM carries costs is printed by the converter
("battle backdrop … in the ROM … B"): 4,096 bytes of tiles and 32 of
colors, which is a property of the format, plus 4 of pointer.

## How long it takes

It is measured with `SCN_FRAMES`, which `scene_upload` leaves in RAM when
opening the battle: `tests/abl/test_msu_data.py` in the ABL port builds
both paths, and reading it there is one line. In snes9x and in bsnes the
`.msu` takes **less** than the ROM —measured in the droid battle—: both are
DMA at the same speed and seeking is instant there, but the fallback takes
one DMA per tile for the fixed planes and is then enlarged by the CPU,
pixel by doubled pixel: about four frames more than when it was 256x128
—measured with `SCN_FRAMES` in the world battle, on 2026-09-27—.

**Mednafen is the only emulator in which seeking takes time**
(`-force_module snes_faust`; what each one does, in [the
emulators](../reference/snes/emulators.md)): each seek costs one or two
frames, and there are four per battle —the signature, the colors and the
tiles for each of the two WRAM buffers—. Measured on 2026-09-26 in the
droid battle, played from the title screen with the map's track playing:
`SCN_FRAMES` at 11 with the `.msu`, against 5 without it in Mednafen and 4
with it in snes9x and bsnes. That is about seven frames of waiting, a little
over a tenth of a second. Mednafen's RAM is read by saving the state (F5):
the `.mc0` in `~/.mednafen/mcs/` is a gzip, and the WRAM goes whole in its
`WRAM` entry.

On the FX Pak seeking inside its 16 KB buffer is immediate, and outside it
means reading the SD card —`prepare_data` in `src/msu1.c` of sd2snes, its
firmware—. That is **not measured**. The cap on the wait —`MSU_WAIT`, in
`runtime/msu1.s`— is about ten times what Mednafen takes.

If a seek doesn't arrive in time, what was already read from the `.msu` is
the quality backdrop and what follows would come from the light one, and
they share neither colors nor tiles: `scene_upload` notices and redoes the
whole backdrop from the ROM. No emulator takes long enough to cut the wait,
so that path **is not run by any test**.

## After a save: a seek nobody reads

With a `.msu` the FX Pak writes the SRAM to its card only while no MSU-1
track plays: at a data seek, at a track change, once a second while idle,
or on a reset —`msu_savecheck` in its firmware's `src/msu1.c`—. Turning the
console off writes nothing, so a game saved while its song played from a
track was lost at power-off
([the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-save-on-the-fx-pak-waits-for-a-silent-seek.md)).
Since 2026-11-17 `save_game` ends in `msu_save_flush`, in `runtime/msu1.s`:
with a track playing it fades it out, pauses it, waits for `$2000` to say it
stopped, seeks to 0 and waits for the data busy bit —the firmware clears it
after writing the `.srm`—, plays the track again where it was and fades it
back in; with none playing, the seek alone. Nothing reads what that seek
points at, and nothing reads the port as a stream across a save: every
reader above seeks before it reads.

What it costs on the FX Pak was measured with the SRAM test ROM, not with
the game: with a track playing a seek takes about 2 ms, and with none about
1.5 ms per KB of the declared SRAM to checksum it and 2.6 ms per KB more to
write it when it changed. The routine's comment has the reasons for each
step; the order is checked on bsnes's MSU-1 log, by the save tests of
ABL's `test_msu.py`.

## The effects

Behind the backdrops go the sound effects of each audio package, whole and
each at the rate that package allows with ARAM free of music —the split
belongs to `rm2k-snes-audio`, in its `msu.rs` and `rates_per_package`—: by
package, in the order of the table, and inside each one in SRCN order,
which is how `upload_placed` uploads them. That way a package that goes up
at once —a battle's, the boot's— **seeks once** and reads straight
through; an effect that is in two packages goes twice. A teleport's go up
after its fade, in pieces in the idle end of the ticks or whole when one is
asked for, seeking again whenever another reader moved the stream, and one
that is still in ARAM in the version this package wants does not go up: see
[a teleport's sound effects go up when they are
needed](../optimizations/lossless/audio.md#a-teleports-sound-effects-go-up-when-they-are-needed). `cartridge::msu` in `rm2k-snes-audio` writes it, and also emits
what the ROM needs: `se_msu_pkg` and the rows it points into —where each
effect of each package is and how long it is, a word in each of `se_msu_at`,
`se_msu_high` and `se_msu_sizes`—, and `se_msu_pitch_pkg` and its pairs, a
word in each of `se_msu_sounds` and `se_msu_pitches` —the pitch of each sound
with each package's version, only for the sounds whose effect comes from
there, and two packages with the same list share it—. One index reads the
tables of each, and each takes at most a 64 KB bank: 32,768 rows and as many
pairs. And next to it a readable `effects.json`.

The signature is the same as the backdrops' and is checked once per
power-on, at the first package load (`se_msu_prepare`, in
`runtime/msu_effects.s`). Without the signature, the effects come
from the ROM as always. A seek that doesn't arrive in time leaves that
effect not uploaded: it doesn't sound, because the ROM's version has a
different pitch. `tests/test_msu_effects.py` in the test game covers it,
except for that wait, for the same reason as the backdrops'; until
2026-11-30 it was `tests/abl/test_msu_effects.py` in the ABL port.

## The music's samples, per package

With `[music] samples_per_package_in_msu` —or `--msu-versions` for one
cartridge—, behind the effects go **each package's own versions of its
music's samples**: one entry of the `.msu` per package that has any, so
the signature covers them, with its versions in directory order —the
order `upload_placed` uploads them in—. A version that came out equal to
the bank's is not there, nor one that would have been worse: the ROM uploads
that one from itself. A package's
run also carries its exit songs' versions, each allocated alone, so it can
be longer than the ARAM: they go up one at a time.

`cartridge::msu` writes them and emits `msv_pkg` —per package, where its
list starts and where its run starts in the `.msu`— and `msv_list` —per
package, (entry, version, where in the run) by entry, closed with $FF—;
`emit::musicdata` emits the versions' rows behind the bank's in
`sample_table` —their pointer at zero: their bytes are here—, `msv_first`
and `msv_factor`; and `audio.json` says each version's rate and each
package's list under `versions`.

The ROM reads a version whole (`msv_upload`, in
`runtime/msu_versions.s`): when the port was left behind it and less than
8 KB before, it reads the gap and throws it away instead of seeking; a seek
otherwise. Since every seek moves the port, `msu_data_seek` forgets where
the uploads left it, under the key. **It is only taken without tracks**:
with them, the effects' versions are the ones that go, as above. The test
game's `tests/test_msu_versions.py` covers it, on its `test-msu-versions`
cartridge.

## The movies

Behind those, **an entry per movie the cartridge plays**, in a project with
`[movie]`: the movie's two tilemaps and its pictures, each row of tiles and
each palette behind two bytes that count them, as [Movies](movies.md) says.
`rm2k-snes-movies` makes the entry and `cartridge::msu` gives it its place
and emits `movie_table`, a row per movie: where its entry starts, and what
the player needs of its layout. They are entries like the others, so the
signature covers them: a `.msu` with a byte of a movie changed is another
build's, and the ROM plays nothing of it.

**The ROM reads a movie in order**, by DMA from the port into VRAM, a part
of a picture a field (`movie_play`, in `runtime/movie.s`). It seeks once to
start, and again only to skip pictures it could not show in time. A movie
is by far the biggest thing in the file: 224x144 at thirty pictures a second
is a megabyte a second.

Its sound is not here: it is an MSU-1 track, beside the songs'.

## What does not fit in the ROM

A game whose ROM does not reach —Vampires Dawn, on 2026-10-11: 12.6 MB of
data for the 7.94 the cartridge has, and not enough even compressing the
poses— says so in its project file, `[rom] msu = "required"`, and then
what does not fit travels in the `.msu`. **The mechanism is the same for
every game**; what is particular to one is only that its ROM does not
reach. Without the setting nothing of this exists: the `.inc` and the ROM
are byte for byte the ones from before it existed.

**What may go** is marked by its emitter, with a `.msu` in front of its
`.block`, and only what the ROM reads through something that knows how to
read the port, and **when a map or a battle loads or a box opens, never on
every frame**: a seek costs Mednafen one or two frames (see "How long it takes" above).

```text
the map's LZ2 streams      tiles, upper layer, sprites, the ChipSet
                           animation, the grid and the bytecode
the battle's LZ2 streams   the battlers and the light backdrops
a big picture's tilemap    LZ2
a panorama's tiles         LZ2, since 2026-11-16
                                  all four through `lz2_decompress`,
                                  which sends them to `lz2_msu`
a big picture's tiles      one DMA, with the screen off, through
                           `msu_dma0`
the samples                `upload_sample`, which uploads them to ARAM
                           like the `.msu`'s effects: `msu_sample_l`
a message's face           one DMA into WRAM, when a box changes face:
                           `face_from_msu`, since 2026-12-24
```

**A face is read whole and once**, 1182 bytes, into the text layer's RAM,
which only a screen uses —the pairs of its cells, past what the `ShowWindow`
windows keep there—, and the box takes it from there: its rows as its lines
are composed, its colours, and the 36 tiles at once in a window kept up. The
next box with the same face reads nothing, unless a screen opened in between:
`tl_reset` lets go of it. **A face a troop's page or a common event names stays
in the ROM**: a battle uploads them a piece a vblank (`battle_face.s`). Being
among the smallest pieces, faces are the last to go. In Unterwegs in
Düsterburg they are 879, a megabyte.

**The poses stay in the ROM**, and they are the biggest thing there is: they
are uploaded on the fly, in the vblank —see
[poses are uploaded on the fly](../optimizations/lossless/characters-and-sprites/poses-on-the-fly.md)—,
and a seek per pose is not affordable. A game may ask for its maps' to be read
into WRAM instead: see "The poses, in WRAM" below. Nor does what the CPU reads
while the map is played go: the event pages, the panorama's tilemap, the music streams, the
texts.

**Which ones go is decided by the bank packing**, `pack_with_msu` in
`rm2k-snes-cartridge`, which is the one that knows what fits: the fewest
possible, from the largest to the smallest, until the rest fits. In
Vampires Dawn that is almost everything that may go —1,533 pieces, 5.3 MB—,
because what stays is 7.10 MB for the 7.94. If even with all of them out
it does not fit, it says so, and how many there were.

**The region** goes behind the entries the index describes, from the next
512-byte sector, and the packing writes it after the converter wrote the
rest:

```text
start          8 bytes: the region's signature, from the sha256 of
               everything from start + 256 up to the tail
start + 256    the pieces, each from a multiple of 256 —its "unit"—
               and padded with zeros to the next one; in a region past
               16 MB, of 512, or of 1024
tail           the pieces marked `.msu_last`, the same way: what
               changes with the build's id and nothing else
```

It is not in the index, and **the `.msu`'s signature covers up to where
the entries end, not the region**: that is how the region is appended
without the other signature changing —for a `.msu` without a region it is
the same signature as always—. Each piece that went leaves its label as a
constant: bank `$3D` —in `$00-$3F`, where the cartridge has no data— and
its unit. The ROM seeks `MSU_SPILL_AT + unit`, times 256, and in a region past
16 MB the unit doubles first `MSU_SPILL_SHIFT` times, the fewest with which
sixteen bits name every piece (`shift` in `msu.rs`); in the others it is zero and
the ROM the same. **A place inside a piece is not counted in units**: the
converter writes it before the packing knows how large a unit is, so it is in
256s, or in bytes, and the ROM adds it after the doubling. The debug screen's
blocks of letters and its maps' names are the only ones there are: `dbg_seek` in
`debug_screen.s`. A stream
asked for at unit `$FFFF` goes on from where the port was left: that is how
`lz2_grid` and `lz2_backdrop` chain the streams of one piece.

**The tail is not signed**, since 2026-12-12: what goes there is the debug
screen's letters of the build's id —below—, which the packing puts after
every other piece and outside the signature, so that two builds of one
program differ only in the id and the tail, which `advocate compare`
leaves out; it publishes where the tail starts as `MSU_SPILL_TAIL`, in
units from the region's start, which the `.dbg` carries. A `.msu` whose
tail is another build's of the same program still passes the boot's
question, and the screen reads the letters it lacks one by one.

**The boot asks first**, before loading anything: whether there is an
MSU-1, whether the `.msu` is this cartridge's —its signature— and whether
the region is this build's —its own, against `msu_spill_signature`—. If
any of the three fails, it shows a screen that says so, drawn by the
converter with the game's font (`msu_missing.rs` in `rm2k-snes-convert`),
and stays there. Once it passed, the readers do not look again; and the
seek has no cap, because what is read there has no other source.

**What it costs**, in snes9x, where seeking is instant —measured on
2026-10-11 against a twin cartridge with everything in the ROM—: one to
eight frames more per map load, because the LZ2 literals come from the port
one byte at a time through the CPU instead of with `mvn` (map 66 of A
Blurred Line, with the biggest background: 94 frames against 86). In
Mednafen, besides, each seek: a map of Vampires Dawn does zero to five for
its streams —most, three or four—, one for its panorama, and one per sample
of its package that is in the `.msu`. That was not measured frame by frame.

**How it is tested**: the test game fits, so it runs this path on two
cartridges of its own, `test-msu` —everything that may go, in the `.msu`,
with the converter's `--msu-everything`— and `test-msu-rom`, its twin with
everything in the ROM; until 2026-11-29 A Blurred Line carried the pair.
`test-game/tests/test_msu_load.py` checks VRAM and WRAM after each map
load against the converter, like for the ROM; `test_msu_twins.py`
compares the boot frame by frame, a battle with its battler, and the
bandstand's music's envelope, with the samples zeroed as the control; and
`test_msu_required.py` the screen, without the `.msu` and with a region
from another build. A region past 16 MB is run by two cartridges more,
`test-msu-poses` and `lint-debug`, with the converter's `--msu-past-16-mb`:
the packing puts 16 MB of zeros before the pieces, so the file is that long and
the region counts in 512s because of it, with no shift set by hand. **Not run by the tests**: a big picture from the
`.msu` —no map of `test-msu` shows one—, a light backdrop from it —with
the MSU-1 the battle uses the quality one—, the seeks' wait, and the
console.

### The poses, in WRAM

Since 2026-12-25 a game that requires the MSU-1 may say `[rom] poses_in_msu =
true`: then **the characters' poses travel in the `.msu`, and each map's are
read into WRAM as it loads, with the table that points at them**. The vblank
uploads a pose from wherever its pointer says, so it does not know. It is a
decision of the game and not the packing's, because it changes where every map's
table is: asked for without `msu = "required"`, the build stops. taro's, for
Unterwegs in Düsterburg, whose poses are 3 MB; what it was measured against is in
[the poses in less ROM](../research/2026-12-25-the-poses-in-less-rom.md).

**Where they go** is what the map's grid and what lives behind it leave of the
two upper halves of WRAM, which only a battle writes over: see [the WRAM
map](wram.md#the-upper-halves-the-grid-and-the-buffers). The converter lays them
out, `poses_in_msu.rs` in `rm2k-snes-mapdata`: the table first, then the poses,
the largest first, each whole in the half with more left. Each map's is one piece
of the region, its *image*, marked `.msu_only`, read in order after one seek:

```text
word, word    where in $7E, and how many bytes
...           the bytes: one DMA
word, word    the same, for $7F
...
word, word    what of the table points at the ROM: where in the table a
...           character's twelve pointers are, and which row of `pose_rows`
$FFFF         has them
```

**What stays in the ROM**, chosen for the whole cartridge:

* **The leaders' poses.** The table of who can lead is the same on most maps, and
  points at them by address.
* **The poses that make every map fit**, for the fewest bytes: while a map does
  not fit, the one that solves the most of what the maps are over by for each of
  its own bytes; and at the end, back go the ones that turned out not to be
  needed. A greedy choice, with no number to tune, and not proven the smallest.
* The table of a map without room for it, with every pose it names.

Only the linker knows where those are, so the image does not have their pointers:
the ROM has a **row** of twelve for each character with some pose in it, each row
once however many maps share it, with a bank of 0 for the poses that are in the
image. The converter says how many poses went and how many rows there are, in
`converter.log`.

**`lz2_grid` ends in `poses_from_msu`** (`runtime/poses_from_msu.s`), so whoever
decompresses the grid brings the poses: a map's load —a door, a save loaded, the
debug screen's jump— and the way back from a battle. The menus, the shop, the save
slots, the big pictures and the movies write neither half, and read nothing again.

**What it costs**: a seek at each load and each return from a battle, and the DMA
of the image, under a frame and a half if it filled both halves. In a map being
played, nothing: a DMA takes the same from WRAM as from the ROM.

**How it is tested**: the test game's `test-msu-poses` against its twin with the
poses in the ROM, `tests/test_msu_poses.py`: what every pointer of a map's table
points at, byte for byte, after a teleport, a battle, a menu, a save and its load,
and the concourse, map 920, tick by tick —its grid leaves no room for all its
crowd, so it shows some poses from WRAM and some from the ROM—. Its region is past
16 MB. **Not run by the tests**: a seek that takes time, and the console.

## The debug screen

The debug screen START opens —see [the pause
menu](the-pause-menu.md#the-debug-screen)— is a tool for testing the port,
and taro tests with the `.msu`; it is not needed to enjoy the game. So
since 2026-11-16 **its bulk travels only in the `.msu`**: its font
precomposed —eight phases of each letter—, the switches' and variables'
names, each range's letters again, together, and the windows' tilemap,
bars, tiles and colours. The ROM keeps the code, the geometry, each
letter's advance and reach, and where each piece is.

**They go in the region of what does not fit in the ROM**, above, in any
game: the converter marks them `.msu_only` instead of `.msu`, and the
packing sends those always, whether the game needs the MSU-1 or not —see
`msu_only_block` in `rm2k-snes-mapdata` and `pack_with_msu` in
`rm2k-snes-cartridge`—. In a game that does not need it, the region holds
only those; in Vampires Dawn, those and what did not fit.

**START asks each time it opens it** —`dbg_available`, in
`runtime/debug_screen.s`—: whether there is an MSU-1, whether the `.msu`
is this cartridge's and whether the region is this build's, the same three
questions the boot of a game that needs it asks. If any fails, START does
nothing. Two seeks each time: nothing without an MSU-1, and one or two
frames each in Mednafen. Until 2026-12-11, when the screen was the pause
menu's last row, the menu asked each time it was drawn.

**What the screen reads, and when**, into `LZ2_BUFFER`, which is free
while it is open —the map reloads it when the screen closes—:

```text
when it opens       the windows' tilemap and bars, and their tiles and
                    colours, which go to VRAM
when a page shows   its names: a hundred switches or variables, their
                    table and their strings, into one of two buffers
when a range shows  its block: every letter, at every phase, that showing
                    it composes, 104 bytes each, into the cache of them
                    —some 140— from its first slot
when the state's    the map's record: its name, and the letters its row
page shows          composes that the page's block lacks, into the cache
                    from its first slot, the page's block after them, and
                    after that the block of the build id's letters the
                    page's lacks, the `.msu`'s last piece
when a letter is    that letter at that phase, into the cache's ring, the
composed and the    slots past what the blocks take —at least 32—, taken
cache lacks it      in turn: a variable's value, and what a block that
                    does not fit leaves out
```

How many letters a block has is its first word, read from the `.msu`: a block
that says more than the converter's longest, `DBG_BLOCK_MAX`, or whose list does
not fit in what is left of the cache is not read, and its letters come one at a
time.

The names go to the buffer the screen does not show, and a page flip waits
until the text on screen is the last one written: the text layer keeps a
name as the address of its letters, so the page shown must not change
under it. The font cannot go whole —its eight phases are some 80 KB, and
what A Blurred Line's names use of them 53 KB, where the screen has 32—,
and until 2026-11-28 a letter was read when the text layer composed it and
it was not in the cache: a seek each, 30 to 80 a step. A seek is instant
in snes9x, bsnes and Mesen2, but **in Mednafen it held the screen's loop
some three frames**, measured, and on the FX Pak a seek outside its buffer
reads the SD card: two to five seconds a step. So **the converter writes,
after each page's names, each range's block** —the letters, at the phases
the text layer will put them, that showing the range composes, the most
composed first— and the page's names carry a table of where each block
is: a range step is one seek, a page flip two. The state's page has no
names to load and four seeks, plus one for each digit of the hero's cell
the cache's ring lacks: the map's place in `dbg_maps`, its record
—its name, then its letters—, the page's block, and the id's —three until
2026-12-12, when the id's letters went after the page's block's own and
moved, with the id, everything after it in the `.msu`: see [A build says
which it is](../decisions/a-build-says-which-it-is.md)—. See `block` in
`rm2k-snes-screens`' `debug_screen.rs`, `block_load` in the runtime, and
[the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-debug-screen-takes-half-a-second-per-step.md). The
blocks are most of what the screen puts in the `.msu`: 1.6 MB in A Blurred
Line. **How long a seek takes on the FX Pak is still not measured.**

Every seek here has the cap `msu_data_seek` has, not the uncapped one of
"What does not fit in the ROM": a page that does not arrive in time shows
no names, a letter that does not shows blank and is asked for again next
time, and the windows go without their tiles. No emulator of the suite
seeks slowly enough to run any of that.

**How it is tested**: the debug screen's tests run with the `.msu` next to
the ROM —`test_debug_screen.py` in the test game,
`test_debug_screen_ranges.py` in the ABL port and
`test_debug_screen_room.py` at the ports' root—, and the walk over every
range compares each page's names and every letter the cache holds with the
`.msu`'s bytes. `test_a_step_reads_its_letters_with_one_seek` counts the
seeks a step makes on the log of the MSU-1's accesses the audited bsnes
keeps. `test_without_the_msu_1_start_does_not_open_it` presses START
without the MSU-1 and with a region from another build.

## How it is tested

The test suite runs without MSU-1, so its battle goldens are the light
fallback. `tests/abl/test_msu_data.py` in the ABL port runs both paths
in snes9x and bsnes and compares **each one against its golden**
—`msu-data-rom` and `msu-data-msu`—, and the clean backdrop in WRAM:
with the `.msu`, against that backdrop's bytes in the `.msu` itself; without
it, the light one expanded to 8bpp and doubled, against a golden of its
own, whole. The same with a battle in the
world, whose backdrop is that of the terrain the hero stands on
—`msu-world-rom`, its fallback, and `msu-world-msu`, the quality one—, and
that each backdrop is in its fixed place with the same bytes in the `.msu`
of every cartridge. The fallback is covered by the test game's
`tests/test_inn.py`, in the-advocate: a battle on a map all of one
terrain, whose backdrop the ROM does not carry, draws the project's
`fallback_backdrop`.

**The wait is not covered by the test suite**, because the three libretro
cores the suite uses seek instantly, and the harness can't simulate the
delay: it sees memory, not the bus, so it has no way to answer anything
else when the ROM reads `$2000`. What exercises it is Mednafen, by hand: a
cartridge that opens the battle when the game starts —the flags of
`release` with `battle-droid` as page 0—, Xvfb and `xdotool` to get past
the title screen, F5 in the battle, and reading `SCN_MSU` from the `.mc0`.
That is how it was verified on 2026-09-26, and also by playing up to the
droid with the test suite's save loaded into Mednafen's SRAM. Putting it in
the suite would cost one more cartridge and a test that runs in real time
against an emulator with a window; it wasn't done. What still nobody runs
is the cut by the cap, above.
