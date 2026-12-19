# The phase of still events that animate

## What

RM2k's `animation_type` 1 and 3 —"Continuous" and "Fixed Dir/Continuous"—
make the event run through its walking cycle without moving; the save point
in Lashe City is of the second type. In RM2k each character carries its own
counter, which starts at zero when the map creates it.

Here the counter is **global**: the column comes from dividing the game tick
by the speed's `ANIM_CONTINUA`. An event that appears in the middle of the
game comes in with the cycle already started at any point. The reason —there
is no per-event byte to keep it in— is in `animate_still` in
`runtime/animated_stills.s` in the-advocate.

Whether an event steps in place is its current page's to say, as in RM2k.
One whose new page stops it shows that page's column at once, where RM2k
lets it finish the step it is in and stop on the middle one. An event that a
route has moved steps with the counter of its route's slot, and stops as
RM2k does.

## Measured

Nothing to measure: the cycle has four steps, and the only thing that changes
is which one each event starts on.

## How it looks today

Nothing that can be seen on a still screen. On a moving one, the last step
of who stops is cut short, by as long as a column lasts.

## What leans on it

Since 2026-10-15 still events that animate with the same graphic, pose
and speed **share a VRAM slot** —not one that a page starts or stops—: one uploads the pose and the rest are
drawn with it —`moves` in Wally, in the-advocate—. That is right because
the phase is global, and it is also what RM2k shows for them, since the
map creates them all at once. A counter per event would give each of
them its own slot back, with the cost described in
[Still events that animate past the sprite bank](still-events-that-animate-past-the-sprite-bank.md).
