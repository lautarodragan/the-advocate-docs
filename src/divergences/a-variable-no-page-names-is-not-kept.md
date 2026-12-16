# A variable no page names is not kept

## What

The cartridge keeps only the variables some page of the game names by
number —in a `ControlVars`, a branch, a page condition, an `InputNumber`, a
window's text…—, each in a slot of its own; the rest are not in the
console's RAM nor in the save (`variables` in `rm2k-snes/events/src/indices.rs`
in the-advocate). RM2k keeps all of them.

Until a page could name a variable by another one's value that made no
difference: a variable no page names is one nothing reads. Since
2026-12-15 a `ControlVars` can write and read `V[V[n]]` —the variable whose
number variable `n` holds— and the console turns that number into its slot
when it runs (`var_slot_of` in `runtime/variable_arithmetic.s`). **A number
no page names has no slot: a write to it is lost, and a read gives 0.**

## Why

Giving a slot to every number up to the highest a pointer could hold is not
known when building —the pointer is a value— and giving one to every
number up to the game's last would grow the far RAM and the save for what
the game may never reach. The blocks a game walks with a pointer are
almost always named somewhere else too: set to zero with a range at the
start of a battle, read one by one by a page that shows them, compared in
a branch. The Longing Ribbon's battles, which keep their bookkeeping in
blocks of variables with the pointer in variable 13, are what brought the
pointers ([the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/controlvars-into-the-variable-another-one-points-to.md)).

## How it applies

* A game that writes through a pointer into a variable only pointers ever
  reach, and reads it back through a pointer, loses what it wrote and reads
  a zero. Nothing warns at build time, since which variable a pointer
  reaches is known only when it runs.
* A wide variable —see [Variables saturate at sixteen
  bits](variables-saturate-at-16-bits.md)— reached through a pointer is
  written and read in its low word only.
