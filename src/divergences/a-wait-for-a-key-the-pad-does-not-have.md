# A wait for a key the pad does not have

## What

`KeyInputProc`, RM2k's "Enter Password", can ask for keys the pad has no
button for: Shift, the number keys and the operator keys. What happens
depends on what else it asks for:

* **Other keys too**: it compiles and waits for those. The missing key
  never comes, and the build warns of it, `key-not-on-the-pad`.
* **Nothing the pad has**: the page or common event **does not compile**.
  In the original it would wait for that key; here the wait would never
  end.

No button of the pad stands for Shift.

## What it costs

Two of the ported games wait for Shift alone, each in parallel common
events that nothing else waits for:

* **Ib**: Shift asks "Return to title?", in common events 10, 14 and 25.
  Here the way back to the title is the console's reset.
* **LISA The First**: Shift asks "Return to the lobby?", in common event 1.
  Here one walks: seven maps have a way of their own to the lobby. **Map 44
  has none**, the room of the "mart tea time" tape: one who plays that tape
  is left with the console's reset. It is not decided what to do there:
  [`lisa-the-first-the-marty-tape-has-no-way-out-without-shift`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/lisa-the-first-the-marty-tape-has-no-way-out-without-shift.md).

## Why

taro's, on 2026-12-19: in these games it is a shortcut of the keyboard's,
not worth a button. If a game comes up where it matters, it is decided
then —LISA's map 44, found on 2026-12-23, is one—; the options are in the task,
[`ib-shift-returns-to-the-title`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-shift-returns-to-the-title.md).

See the arm of `KeyInputProc` in `rm2k-snes/events/src/compile.rs` in
the-advocate.
