# What names in messages do not model

## What

A message's `\N[n]` writes actor `n`'s name, and `\N[0]` the party leader's.
The console does it in two ways:

* **Baked**: an actor no `ChangeHeroName` nor `EnterHeroName` of the game
  names always has the database's name, so the converter writes it into the text, letter by
  letter, and the ROM never knows there was an escape.
* **Written when the box opens**: `\N[0]`, and the `\N[n]` of an actor some
  `ChangeHeroName` or `EnterHeroName` names. The text carries a mark and the actor, and the
  composer hands the name's letters out of the cartridge's text table, as it
  does a variable's digits for `\V[n]`. With an empty party `\N[0]` writes
  nothing, as easyrpg's `PendingMessage::DefaultCommandInserter` does.

`ChangeHeroName` compiles since 2026-10-15. Every name it can give is a
literal of the command, so they are all known when building: the converter
numbers them and writes them as texts, and the ROM keeps one byte per
renamed actor —which of them it carries, zero for the database's—, which
travels in the saved game. The menu, the battle, the equipment and skills
screens and the level up show the new name; the slot screen shows the
leader's name **as it was saved**, as RM2k's save screen does.

**The escapes in a name are the box's**, as in RPG_RT, which puts the names
in the text before it reads the text's escapes: The Longing Ribbon calls an
actor `\C[6]Not Lea` and the next one `rned`, and `\N[2]\N[3]` is a line in
grey. A baked name's are read by the converter with the rest of the text; one
written when the box opens has them read by the ROM, as its letters come out.
So a code can be cut between two names, `Rage \C` and `[0]Cost`, or
between a name and the box's own letters. The text screens and the battle's
lines draw the name as it is written, codes and all, as RPG_RT's do. Until
2026-12-23 every box drew them so.

A name the player types, with `EnterHeroName`, is written the same way: see
[The name screen](../internals/the-name-screen.md).

What does not come out as in RM2k:

* **The line is not measured with the name.** The converter reflows a box
  for the console's window, narrower than RM2k's, before it knows any name:
  a `\N[0]` counts there as the five letters of its escape, and when the box
  opens the line takes the name's real width. A long name can push the end
  of its line past the window's edge, where the composer cuts it. RM2k does
  not wrap a line a name makes long either, but its window is wider.
* **A name longer than 32 letters is cut** in a message, so that the line's
  length still fits in its byte. No line that long fits the window anyway.
* **A letter the console's text screens do not have** —RM2k's font has
  Latin-1, the text screens draw ASCII— is its plain stand-in in a name
  written when the box opens, as in the menu: Zounds' Unamë is Uname there.
  A baked name is part of the box's text, and the box draws its Latin-1.
  See [Letters the font does not have](letters-the-font-does-not-have.md).
* **Of a name's escapes, the ROM does the colour, the speed, the waits, the
  instant text and `\\`**; `\$`, `\_` and any other draw nothing and wait as
  a letter, and the build does not list them. A `\C` or an `\S` with no `[`
  does nothing, where RPG_RT takes it as 0; one still open at its line's end
  closes there; and a `\V[n]` inside its brackets is not read. A troop
  page's box draws the name without its codes and in one colour, as it does
  its own. A choice's options, on the other hand, do have a name's colours,
  and not those written in the option.
* **The menu and the slot screen cut a renamed name** to the cells they
  give a name, the same as the database's.

## Why

Writing every `\N[n]` at run time would have cost the same on the ROM's
side, but the baked ones cost nothing at all and are almost all of them: of
the eight games ported or surveyed on 2026-10-15, none wrote `\N[0]`, the
only `\N[n]` were The Frozen World's and Doom's Day 2's, of actors nobody
renames, and the only `ChangeHeroName`s were two in Sunset over Imdahl,
which renames its hero so that RM2k's save screen reads "Completed Game".
Keeping a name per actor in RAM, as RM2k does, would take far RAM that the
console does not have to spare, for names that are known when building.

## How it applies

The mark is `NAME` in `messages.rs` of the event compiler, and
`with_names`, in its `compile.rs`, decides which names are baked;
`OP_CHANGE_NAME` is in `rm2k-snes-bytecode`. In the runtime, everything is in
`actor_names.s`: `actor_name_txt` for the screens that draw from the text
table, `actor_name_row_now` and `actor_name_row_saved` for the menu and the
slot screen, `msg_name_mark` for the message; a troop page's box writes them
in `ba_page_message`, in `battle_troop.s`. A name's escapes are
`escape_feed`, in `actor_names.s`, which is assembled only in a cartridge with a
name that carries a backslash, `NAME_ESCAPES`; tested by
`test_coloured_names.py`. Tested by the test game's
`test_leader_name.py`: the leader before and after the party is reordered,
a renamed actor, the menu, an empty party, and the rename through a save and
a reset. Task:
[`n-0-and-renamed-actors-in-messages`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/n-0-and-renamed-actors-in-messages.md).
