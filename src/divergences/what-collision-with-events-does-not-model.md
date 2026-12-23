# What collision with events does not model

## What

Collision with events **is there** —see its row in the mechanics table of
`docs/port/events.md` in the-advocate— and it leaves out three things RM2k does:

* **`overlap_forbidden`**, which is 17 pages of the game;
* that **a touch event on the hero's layer fires when it bumps into him**
  —`CheckCollisonOnMoveFailure`—;
* that a non-skippable forced route **retries** the blocked step instead of
  skipping it. That one has a page of its own, with what was measured and the
  golden that freezes it today:
  [A blocked step in a forced route](a-blocked-step-in-a-forced-route.md).

## Measured

The one closest to showing is the retry —the third, the one with its own
page—: **in the opening, collision stops no step**, measured, but **the droid on map 2 depends on it**.

## How it looks today

It is not seen: no test fails because of this, and no page that compiles
today exercises the first two. The first one is also noted in the comment on
`cell_blocked`, in `runtime/event_pages.s` in the-advocate, which is where the
mechanic lives: the `overlap_forbidden` field is read and ignored, it is not that the page fails to compile.

The **conflict of an event with a tile graphic against its own block** was on
this list until 2026-12-23. The console did something worse than leave it out:
the tile's passage held its own event, which never left its cell. On The Longing
Ribbon's map 36 a chair shoved out of a door stayed in it, and the story
stopped there.
