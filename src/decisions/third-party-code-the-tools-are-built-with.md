# Third-party code the tools are built with

## What

Three pieces of other people's code take part in building or testing a
ROM, and each was a decision, with an audit of what was checked and what
was not:

* **cc65's `ca65` and `ld65`** assemble and link every cartridge. They are
  compiled from source, from the cc65 project on GitHub.
* **blargg's `SPC_DSP`**, the accurate S-DSP of snes_spc 0.9.0 (2007, Shay
  Green), is vendored in `snes/spc-dsp/` of the-advocate: six files as they
  came, under the LGPL 2.1 or later, behind a Rust wrapper. The music
  measures each song's volume ceiling in it. It is the first C++ in the
  workspace and the first third party's code compiled into the tools; with
  it the-advocate took a licence, **GPL-3.0-or-later**, which the LGPL code
  can go into.
* **SuperFamiconv**, pinned at `v0.12.0-beta4`, is only a referee: it is
  not part of the toolchain. Adeleine's `tests/superfamiconv.rs` hands it
  the same tiles as `try_pack`, and fails without it; CI builds it.

## Why

cc65 is not packaged where the tools are developed, and the rule against
compiling sources from the internet next to the repo came from when each
command was wrapped in its own container; taro declared it expired on
2026-09-15. Until 2026-09-16 the output of `ca65` was compared byte for
byte against an assembler of our own, `w65`; that day the two reference
ROMs came out identical and `w65` was deleted.

The S-DSP is vendored because a song's volume ceiling is measured by
playing it, and doing that without a ROM needs the console's DSP as it
really mixes. blargg's site no longer answers and the Wayback Machine has
only 404s for the zip, so the files come from a third party's mirror,
`yupferris/snes_spc`, at its first commit, `8f0ea63`. taro's, on
2026-11-28, in
[`the-volume-ceilings-are-measured-without-a-rom`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-volume-ceilings-are-measured-without-a-rom.md).

SuperFamiconv is the reference other people use for packing tiles into
palettes, so it says whether Adeleine packs worse than it should; taro's,
on 2026-11-22.

## What was checked, and what was not

**cc65**, before its first use: the repo brings no committed binaries
—those in `bin/` come from its 989 C sources—, the build downloads nothing
and writes nowhere outside its directory, and `ca65` uses 55 external
symbols, none about network or execution (no `socket`, `connect`, `exec*`,
`fork`, `system`, `popen` or `dlopen`). Not checked: its tags are not
signed, the clone was shallow and has no history, nobody read the 989
files, and the build ran with network access and full privileges; auditing
afterwards does not undo that. What would catch an altered binary is what
catches any regression since `w65` left: the goldens, and the two cores
that play every test. Recompiling them without looking is not harmless.

**`SPC_DSP`**, on 2026-11-27: the six files carry the 0.9.0 header and the
LGPL notice; `SPC_DSP.cpp` differs from bsnes's copy only in bsnes's own
known changes, which is what an untouched 0.9.0 would show; they include
only standard headers, their only `asm` is PowerPC-only behind a guard,
and they make no file, network, process or environment calls; the static
library leaves undefined only `malloc`, `free`, `memcpy`, `memset` and
`__stack_chk_fail`; the build is the `cc` crate compiling two files, and
the crates it brings —`cc`, `find-msvc-tools` and `shlex`, MIT or
Apache-2.0— have no build scripts. Not checked: there is no original zip
to hash the files against, the mirror is not signed and its first commit
is that third party's import, nobody read the DSP's algorithm line by
line, and the build ran with full privileges. The defence that does not
depend on the audit is the comparison the model was taken on: its output
against the ROM's, sample for sample.

**SuperFamiconv**, on 2026-11-22: no `build.rs` and no committed binaries,
and its sources have no `unsafe`, network or process calls; 57 crates go
into its release build, whose 12 build scripts only probe `rustc
--version` and write into their `OUT_DIR`; the binary imports nothing
about network or execution. It was built with `cargo fetch --locked` and
then `cargo build --release --locked --offline`, the network only for the
fetch. Not checked: the tag is not signed, nobody read the crates beyond
their build scripts, and the build ran with full privileges.

## How it applies

A new piece of third-party code in the build or the tests goes through
the same: a decision of taro's, and an audit written here with what was
not checked as plainly as what was.

**The crates of `Cargo.lock`** are more than anyone here reads, and what is
watched is what others find in them: every Monday, and whenever the file
changes, CI runs RustSec's `cargo-audit` over it, and goes red for a security
advisory or for a version withdrawn from crates.io (taro's, 2026-12-19;
`.github/workflows/advisories.yml` in the-advocate). Red asks for somebody to
look, and does not say that the tools are affected. Updating one is read before
it is taken: why, and what changes in its code. The first time, in
[`serde-1-0-229-was-withdrawn-from-crates-io`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/serde-1-0-229-was-withdrawn-from-crates-io.md).
