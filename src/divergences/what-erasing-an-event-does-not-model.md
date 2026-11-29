# What erasing an event does not model

## What

`EraseEvent` **is there** —`OP_ERASE_EVENT`, with `FLAG_ERASED` in
`ev_flags`—: the event that runs it is not drawn, does not block, and none of
its pages start, until the map is loaded again; if the one running it is a
parallel page, it ends there. And it leaves out what RM2k does do or does
take care of:

* **It does not travel in the save.** The erasure lives in `ev_flags`, which
  `clear_waits` clears on every map load, and loading a save loads the map:
  an erased event comes back. It is the same gap as
  [The save does not keep the events](the-save-does-not-keep-the-events.md).
* **A forced route that is already moving it is not cut.** The route of its
  page is taken away and its row is hidden, but a forced `MoveEvent` that
  was walking stays in its slot and draws it again.
* **An event without a graphic keeps occupying its cell** for whoever looks
  at `ev_pos_buf` —the action button looks at the cell and finds no page—;
  there is none in the game that needs it.
* **"This event" is erased and nothing else.** `EraseEvent` in RM2k takes no
  parameters, so that is all there is; in a common event it does nothing,
  same as there, and after a jump to another map neither.

## Measured

`rm2k-snes-events culprits --every-map` on Desert Nightmare —today
`culprits.json`, which every build leaves beside the ROM—: `EraseEvent` was
the command that left the most pages out on its own (127 of the 157 that use
it), and it no longer leaves any. All 157 are parallel pages without a
graphic.

## How it looks today

It is not seen. The test game's `tests/test_erase_event.py`, in
the-advocate, enforces it: a statue on the hero's layer that erases itself
is not drawn and lets the hero through, its page keeps going, its other page
does not start, a jump to the same map keeps it erased and going to another
map and back brings it back; and a walking event whose parallel page erases
it stops there, is not drawn and walks no more. Until 2026-11-29 the
foreground half was also enforced by the ABL port's
`tests/rpgmaker/test_erase_event_for_real.py`, on an event with no graphic.
