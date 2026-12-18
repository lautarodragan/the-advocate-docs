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
no page names has no slot: a write to it is lost, and a read gives 0**,
unless the game's project file lists it.

## How a game keeps them

`[events] kept_variables`, in the game's `advocate.toml`, lists the
variables to keep though no page names them, each a number or a stretch
with both ends in:

    [events]
    kept_variables = [52, "59-66"]

Each gets a slot as a named one does, two bytes of far RAM and of the save;
one in the list that some page names already has its own, and costs nothing
more. It is taro's, since 2026-12-18.

**The build finds what to list.** For each variable something is written
through, `rm2k-snes/events/src/pointers.rs` works out the first and the last
value it can hold, from everything that sets it: the constants, the ranges
of the random ones, the sums. It is a fixed number of passes over the game's
commands with nothing recursive, so what does not settle in them —a counter
in a loop— is taken as having no top, which is the database's last
variable: it may say too many, and is made not to say too few. If some
variable in there has no slot, the converter's log warns, with the line to
add:

    variables: WARNING, what is written through V[13] (1-111), … can land in
    9 variables no page names, between 52 and 66, and would be lost there.
    `[events] kept_variables = ["52-66"]` keeps them, …

and `degradations.json` has it as `variables-not-kept`. The key answers the
warning: with it in the project file, an empty list too, the build does not
warn again, and the entry in `degradations.json` stays while something in
reach has no slot.

## Why

Which numbers a pointer reaches is not known when building —the pointer is a
value—, and what the build can work out is often every variable the game
has: Seraphic Blue's lists, measured on 2026-12-18, give 2,691 unnamed
variables out of 5,000, more far RAM than any port has free. So the
converter does not keep them on its own: the game's project says which. The blocks a game walks with a pointer are
almost always named somewhere else too: set to zero with a range at the
start of a battle, read one by one by a page that shows them, compared in
a branch. The Longing Ribbon's battles, which keep their bookkeeping in
blocks of variables with the pointer in variable 13, are what brought the
pointers ([the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/controlvars-into-the-variable-another-one-points-to.md)).

## How it applies

* A game that writes through a pointer into a variable only pointers ever
  reach, and reads it back through a pointer, loses what it wrote and reads
  a zero, unless its project file keeps that variable. The build warns of
  the ones it can see.
* **What the build does not see**: a pointer whose value was itself written
  through another pointer and then read by its number. And a variable the
  game sets somewhere is taken as set before it is used.
* A wide variable —see [Variables saturate at sixteen
  bits](variables-saturate-at-16-bits.md)— reached through a pointer is
  written and read in its low word only.
