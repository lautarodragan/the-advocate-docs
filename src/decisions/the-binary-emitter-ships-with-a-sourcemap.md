# A map of the data by field is born where the tables are written

## What

**If the cartridge's data ever gets a map by field** —from an offset in
the ROM to which field of what it is, "the `trigger` of page 2 of event
12 of map 8"—, **it is written by the functions that write the tables**,
in the same pass, and not rebuilt afterwards. Whether the bytes reach
`ca65` as `.byte` lines or through `.incbin` changes nothing of it.

There is no such map today, and none is planned: it is a wish, kept so
it is not forgotten
([`a-field-level-map-of-the-rom-s-data`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-field-level-map-of-the-rom-s-data.md)).

## Why

From taro, in September 2026, when a binary emitter was first proposed;
until 2026-10-10 it was written in `DITTO.md`, in the-advocate. It then
said "the day the converter emits the data in binary it ships with a
sourcemap", out of fear that the `.inc`'s comments, the only thing that
told what a piece of data was, would be lost.

When the data did go through `.incbin`, on 2026-12-04, nothing was lost:
only the runs of bytes that carried no comment went to the `.bin`, every
block keeps its label in the `.inc` right above the `.incbin` that gives
its start and length, the labels reach the `.sym`, and a line with a
comment stays text. The map from an offset to its block is the `.inc`
itself. What the old wording asked for —which **field** a byte is— had
never existed, not even as text. It was rewritten on taro's word on
2026-12-06, as what it protects: the place such a map would come from.

A map by field would serve two things:

* that a red test says **which piece of data** fails, and not just how
  many pixels differ: the errors that showed up as "the screen turned to
  garbage" were pointers reading where they shouldn't;
* to translate a pointer read from RAM into what it points at, with the
  game running.

**It is born where the tables are written or not at all**: the writer
knows at which offset it puts each field while it writes it, and
rebuilding that afterwards means walking everything again. The block
writers are one place for every table since 2026-12-04 (`Inc` in
`rm2k-snes/mapdata/src/asm.rs`, in the-advocate), which is where it
would go. Its second hop, from a label to its address in the ROM,
already exists: the `.sym`.
