# What the name screen does not model

## What

`EnterHeroName` opens RM2k's three windows at RM2k's size, and typing on them
is RPG_RT's. What is not there, or is not the same:

* **There is no page of symbols**, nor the button that turns to it: the
  places it takes are blank, and type a space. A command that asks to open on
  the symbols opens on the letters, and the build lists it as
  `name-symbols-missing`.
* **The face's window is empty**, also for an actor with a face.
* **What is behind the windows is black**, as on the other screens here, and
  not the System's background colour.
* **The keyboard is one of RM2k's, not the game's own.** Each version of
  RPG_RT has its layout, its limit and its way of erasing: here it is always
  capitals beside small letters, twelve letters, and cancel takes one.
* **A present name longer than twelve letters** shows its first twelve when
  the screen opens with it. Leaving without touching it keeps it whole; one
  letter typed or erased, and the name is what shows.
* **Nothing fades**: the screen comes and goes through a few black frames,
  as the shop's does.

## Why

taro chose it on 2026-12-18: of the ported games only Ib and Doom's Day 2
open the screen, neither for an actor with a face, and neither needs a
symbol. Each can be added later without moving the rest. The measurements
and the other options are in the research [The name
screen](../research/2026-12-18-the-name-screen.md).

## How it applies

[The name screen](../internals/the-name-screen.md) says how it works. Tested
by the test game's `test_name_screen.py`. Task:
[`ib-the-word-panels-ask-for-a-name`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-the-word-panels-ask-for-a-name.md).
