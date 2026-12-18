# ConditionalBranch: five of the twelve kinds

## What

**`ConditionalBranch`: five of the twelve kinds.** Switch, variable, gold,
item and actor, and of the actor kind its seven questions —is in the
party, is called this, has at least this level, has at least this many HP,
knows the skill, has the item equipped, holds the condition—. The HP one came on 2026-10-15, for The Book
of Three's parallel common event `Reraise KO'd chars`; the level one on
2026-12-13, for Vampires Dawn, which asks it 321 times: without it the
morning scene in Valnar's room never compiled, and with it 84 more of its
map pages do —see [the
task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-the-morning-scene-in-valnar-s-room-does-not-start.md)—.
The name came last, on 2026-12-18, for Ib, whose word panels ask what the
player typed.

## Why

The criterion with which they were added, from when only the switch kind
existed, and it still holds: **modelling a branch that nothing exercises is
inventing a difference**. With the switch kind alone, 21 of the 24 pages
the command unlocked got in, and the three missing ones asked whether the
hero was in the party, which without a variable party always gave the same
answer.

## How it compiles

To two opcodes: `OP_IF` —switch, polarity and target— and `OP_GOTO`, the
unconditional jump that goes where the `else` was. **The target is absolute
within the page**, so in the ROM jumping is assigning the cursor; which
target that is gets resolved by the converter, the only one that sees the
whole page, by emitting it blank and patching it when the branch closes.

Nesting comes from a stack and not from looking at the indentation the way
`SkipToNextConditional` does: it walks a flat list, while here the blocks
already come nested.

**An actor's name is compared by the converter.** The cartridge keeps no
name, only which of those known when building each renamed actor carries
—see [What names in messages do not
model](../divergences/what-names-in-messages-do-not-model.md)—, so the ROM
compares that number with the ones that are the branch's string: two at
most, the database's and a `ChangeHeroName`'s. For an actor nobody renames
the answer is known when building. A name the player typed is one of those
numbers when some branch asks for it: see [The name
screen](../internals/the-name-screen.md).
`name_branch` in the event compiler, and the test game's
`test_branch_on_a_name.py`.

**Kind 8, "started by the decision key", costs the ROM nothing**, since
2026-11-01: how a page was started is fixed by its trigger for most of
them, so the compiler answers it. easyrpg's `triggered_by_decision_key` is
true only on a frame pushed as an action: an action page always is, and
a parallel or automatic page, a common event or a called body never is.
A yes compiles to nothing and a no to the `OP_GOTO` past the branch; on a
touch or collision page, which starts either way, and on a troop page, it
does not compile. The seven that any ported game asks are Zounds' jail
guards, on parallel pages, where it is always no. The test is
`started_by_the_decision_key_is_answered_when_compiling` in
`rm2k-snes/events/src/compile.rs` in the-advocate.
