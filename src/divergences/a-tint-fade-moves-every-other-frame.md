# A tint fade moves every other frame

## What

`TintScreen` with a duration takes the screen's tint from where it is to
the one it asks for along a straight line, a step per frame: easyrpg's
`Game_Screen::UpdateScreenEffects`, `interpolate` over the frames left.
On the console the tint is a transform of the colours in CGRAM, and a step
re-tints every colour of the map —the background's palettes, the upper
layer's, the sprites', the panorama's—, which is
[a table per channel](../optimizations/lossless/cpu-time-in-the-frame.md#the-tint-is-a-table-per-channel)
and still does not fit in one frame next to everything else on many maps.
So **the tint moves every other frame**: on the fade's odd frames it jumps
to the next even step of the same line, and the tables and the background
are tinted; on the even frames the sprites are, and the palettes go up in
that frame's vblank, as the screen flash does its own. The upper layer goes
with whichever of the two has fewer colours. What is seen is
RM2k's line at steps 2, 4, 6…, each on the frame RM2k shows it, and the
target on the frame RM2k reaches it: a fade's frames are six per tenth,
always an even count. The screen is never shown half-built, with the
background a step ahead of the sprites.

A troop page's fade does the same, building the battle's smaller palette
whole on the odd frames. Under a screen flash a step is done whole, on its
odd frame: both build in the same buffer.

## Measured

On 2026-12-05, on A Blurred Line's 175 maps with a fade, a sixty-frame fade
requested on each and the frames lost over seventy ticks: with a step on
every frame, 80 maps lost none, 47 some and 48 nearly all; every other
frame, and with the tint made cheaper for it, 148 lose none, 17 some and
10 nearly all. Those that still lose frames are mostly maps where one half
alone takes 400 to 750 lines, more than a frame has, or where the frame
was already nearly full without the tint. Vampires Dawn's Klennar, whose
lightning fades back to night every three seconds, walks at 1.15 frames a
tick, its test's limit.
The method and the numbers are in the log of the task,
[TintScreen snaps instead of fading](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/tint-screen-snaps-instead-of-fading.md).

taro chose this on 2026-12-05, against a tint exact on every frame that
slowed the game down while it faded.

## When it stops being enough

When a slow fade over a few levels shows its steps: at 30 a second they are
as wide as two of RM2k's, which on a channel of 32 levels is rarely more
than one level a step. Doing it every frame is making a step cheaper than
a frame on every map, which a third of them were not.
