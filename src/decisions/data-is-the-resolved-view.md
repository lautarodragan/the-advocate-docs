# data/ is the resolved view

## What

`data/` is the **resolved view** of the game —every field written out,
its default applied, and enums **by liblcf's names**, as the exact dump
writes them: a page's `"trigger": "parallel"`, a command's
`"code": "ShowPicture"`, `{"Other": n}` for a value liblcf does not name—
and the exact dump **isn't versioned**.

## Why

From 2026-09-20. `ditto unpack` —`advocate import` since 2026-11-27— emits both in the same run: `data/` and
ABL's `build/ditto-exacto/`, shaped like the binary. With that,
`tools/rpgmaker/lcf.py` doesn't know any rule of the format, which was the
goal.

**The enums were numbers until 2026-12-09**, the number the binary
stores: the reader of `data/` was Python then, with no tables, and losing
the names was accepted until the pipeline was Rust and Ditto a library.
That day came —the converter reads `data/` through Ditto's own types,
whose `Deserialize` takes a name, `{"Other": n}` or a bare number—, and
the numbers were left with a cost and no reason: a page read `4` and a
command `11110`, and nobody could find a `ShowPicture` without liblcf's
tables at hand. So the names came back, and `data/` reads and greps as the
game does in the editor (taro's, that day; the task is
[data-names-its-enums-again](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/data-names-its-enums-again.md)).
What stays a number is what liblcf does not name either: a command's
`parameters`. What a port edits in its game it edits here, so its edits
read by name as well: see [A port edits its game in
`data/`](a-port-edits-its-game-in-data.md).

Not versioning the exact dump is what makes **the game the only source of
the binary**, which is what `ditto pack` already needed to have alongside
to compare against. (From 2026-11-27 both views came out of `advocate
import`, which checked that round trip itself, and the exact one went to
each game's `build/exact/`. Since 2026-12-12 Ditto packs the resolved view
to the same bytes, so nothing read the exact dump but that check, and both
went: `advocate import` writes `data/` alone, and the round trip is a test
—see [Testing](../testing.md#the-dumps-round-trip)—.)

And the reason for reading the dump and not the binary, the decision this
one hangs from: the format **doesn't store a field when it holds its
default**, so whoever reads it has to know every default. Until 2026-09-14
there were two readers of the same format, each with its own defaults
written by hand, and both got them wrong the same way: an enemy's `max_hp`
arrived as 1 where the format says 10, the enemy died in one hit, and
there was nothing to compare against. Since then only Ditto reads the
format, with the defaults of liblcf's schema, and everything else reads
what it dumps.

Until 2026-10-10 this, with the story of how it was reached, was in
`DITTO.md` in the-advocate; it was deleted that day, and what holds for an
outside reader went into the book, in
[From a game to a ROM](../pipeline.md).
