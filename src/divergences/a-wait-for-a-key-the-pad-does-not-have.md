# A wait for a key the pad does not have

## What

`KeyInputProc`, RM2k's "Enter Password", can ask for keys the pad has no
button for: the number keys and the operator keys. What happens depends on
what else it asks for:

* **Other keys too**: it compiles and waits for those. The missing key
  never comes, and the build warns of it, `key-not-on-the-pad`.
* **Nothing the pad has**: the page or common event **does not compile**.
  In the original it would wait for that key; here the wait would never
  end.

**Shift is Select**, since 2026-12-23: a page that asks for it reads 7 from
that button, by its press if it waits and held if it does not, and before
every other key, as RPG_RT looks at them. A debug build can have Select as
phasing instead: [Phasing is a toggle on
Select](phasing-is-a-toggle-on-select.md#select-is-phasing-or-shift-one-at-a-time).

## What it costs

No ported game waits for a number or an operator alone. Zounds asks for
them beside every other key, and there only they are lost.

## Why

taro's, on 2026-12-23: the numbers and the operators stay out until a game
needs them. Shift was out too, from 2026-12-19, as a shortcut of the
keyboard's not worth a button, until LISA The First turned out to have a
room with no other way out:
[`lisa-the-first-the-marty-tape-has-no-way-out-without-shift`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/lisa-the-first-the-marty-tape-has-no-way-out-without-shift.md).

See the arm of `KeyInputProc` in `rm2k-snes/events/src/compile.rs` in
the-advocate, and `key_value` in `runtime/menu.s`.
