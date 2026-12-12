# A build says which it is

## What

**Every ROM carries the build it is**: the commit of the tools it was
built with and the commit of the game's project, eight characters each,
each with a `+` when its tree had uncommitted changes in what goes into the
ROM —`8efe7300+ 5dabb80b`—. It is in four places, one for each file a report
travels with:

* **the ROM**, after the magic `BUILD:`: the `.sfc`;
* **the WRAM**, copied at boot, followed by the id of the build that wrote
  the save that was loaded, if one was: every emulator's savestate;
* **each save's header**, beside its length and its signature: the `.srm`;
* **the debug screen**, on the state's page above the map's row —`Build`
  and the id—, and under it `Save` and the save's, when another build wrote
  it: what is on screen —see [the pause menu](../internals/the-pause-menu.md#which-build-it-is)—.

`advocate build-id <file>` reads it back from a `.sfc`, a save or a
savestate, compressed or not, so a report is matched to its commits without
asking. **It is to read, not to refuse**: a save from another build still
loads if its format is this one's.

**Who fills each half**:

* **the game's**, its project's `justfile`, from `git` in the game's
  directory, through `advocate build --game-commit`. The tools never run
  `git` in a game's directory: a game is not theirs to look at.
* **the tools'**, `advocate` itself, from **its own checkout**, the one its
  runtime comes from —the path is compiled into the binary—. It is the one
  `git` the tools run. A release's archive has no `.git`, and carries its
  commit in a `COMMIT` file beside its runtime.
* With neither, `unknown`.
* **A project can fix both**, `[rom] fixed_build_id`: the test game does,
  so that its debug screen's goldens do not move on every commit of the
  tools.

Decided on 2026-12-11, in the task
[`a-build-does-not-say-which-it-is`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-build-does-not-say-which-it-is.md).

## Why

taro's, that day: testing several builds of Vampires Dawn they were never
sure which one the emulator had open, took screenshots again so as not to
send wrong information, and thinks they sent some anyway. The commits were
only in the README that the delivery leaves beside the build, which says
nothing of the ROM an emulator has open, nor of the `.srm` or the savestate
sent with a report.

**The tools' half is `advocate`'s and not the game's `justfile`'s**
because only `advocate` knows which checkout its runtime comes from, and a
game's recipes must not name where the tools live. And it is the checkout
and not the binary: the runtime, which is most of what changes from one
build to the next, is read from the checkout at every build. The price is
that a binary not installed again after a change to a crate builds with
the old code and says the new commit.

**Nothing in the id changes between two builds of the same commits** —no
date, no machine—: the ROMs of the same commits are the same byte for byte,
and the conversion's cache still answers. The id reaches the ROM through
the emission, which is not cached, and goes into the cartridge's stamp, so
a commit with nothing else changed rebuilds the cartridges once, to say
it: an emission, a `ca65` and an `ld65` each.

## How it applies

* **The `+` covers what goes into the ROM**, not the whole tree: for the
  tools, the runtime and the crates without the games' test harness; for a
  game, its directory without its tests, its scripts and its prose.
* **The id is ASCII**, letters, digits and `+ - . _`, up to nine a half: the
  debug screen writes it with the console's glyphs. **Its letters that the
  state's page's block lacks go in a block of their own, last in the
  `.msu`**, in the tail of the region the packing writes there, which the
  region's signature leaves out; the screen's cache keeps room for the most
  letters any id shows, not this one's. So nothing else in the ROM or the
  `.msu` moves with the id, at the price of one seek more when the state's
  page opens —some three frames in Mednafen—. Since 2026-12-12, taro's, in
  [a-debug-screen-cartridge-moves-with-the-build-s-id](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-debug-screen-cartridge-moves-with-the-build-s-id.md):
  until then they went after the state's block's own, which grew by as
  many as the id had, and moved everything after it.
* **Two commits' ROMs are no longer equal byte for byte**: they differ in
  the id and in the header's checksum, which adds it up. A mechanical
  change is shown harmless with `advocate compare BEFORE.sfc AFTER.sfc`
  instead, which compares everything else byte for byte, the `.msu`
  too up to its tail, and takes where the id and the tail are from each
  side's `.dbg` —taro's way, in
  [two-commits-roms-differ-in-the-build-s-id](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/two-commits-roms-differ-in-the-build-s-id.md)—.
  A cartridge with the debug screen compares as any other since
  2026-12-12; one built before, whose `.dbg` does not say where the tail
  is, compares only built with the same `[rom] fixed_build_id` on both
  sides.
* **The save's header grew by the id**, so the saves of before 2026-12-11
  do not load: saves are not a problem to break.
* **Where it is**: `runtime/build_id.s` and `SRAM_BUILD` in
  `runtime/save_game.s` in the-advocate; the id and its layout in
  `rm2k-snes/mapdata/src/build_id.rs`, whose numbers the runtime asserts
  its own against; who fills each half in
  `rm2k-snes/cartridge/src/build_id.rs`; the reader in
  `rm2k-snes/advocate/src/build_id.rs`; the comparison in
  `rm2k-snes/advocate/src/compare.rs`; and the game's half in each port's
  `game.just`, in the-advocate-ports.
