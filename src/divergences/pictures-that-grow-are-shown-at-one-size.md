# Pictures that grow are shown at one size

## What

**A picture that a `MovePicture` takes to a larger zoom is shown, from
its `ShowPicture` on, at a single size: the one it is seen best at.** Every
move of it keeps that size, so its fade, its tone and its slide are done,
and its growth is not. RM2k grows it: the opening of a game that shows its
logo at 1 % and grows it to 300 % shows a logo that comes out of a point;
the console shows the logo still, already grown, and fades it in and out
as RM2k does.

**Seen best** is where the picture is most opaque times most of its size,
its size counted only up to what fits RM2k's 320x240 screen: past it, what
is seen is a part of the picture, not more of it. The time line is played
as RM2k plays it —each `MovePicture` from wherever the picture is, in a
straight line, cut short by the next one; a `Wait`, or a move that waits,
lets time go by— and, of the moments that tie, the one it rests at
longest wins, and of those the last: a picture that fits the screen whole
and is then blown up, opaque, is seen as much all the way, and is shown
where it rested. It is
not where its last move leaves it, because what games do last is often to
blow the picture up as it fades out: The Way's logo grows for six seconds
and is then taken to 1000 % fading out in three tenths; at 1000 % it is a
few letters. In The Way:

| Picture | RM2k | Shown at |
|---|---|---|
| `CrestfallenlogoWay`, 548x277, map 15 | 1 % towards 300 % in 35 s, taken at 6 s —52 %— to 1000 % fading out | 58 %, where it fills the screen across |
| `ProudlyPresents`, 467x73, map 15 | 1 % to 100 % fading out in 5 s | 50 %, half faded |
| `WayIntroCreatorof`, 458x60, map 15 | 1 % to 65 %, then to 25 % fading out | 65 % |
| `WayLuncalsariProd`, 360x41, map 15 | 700 % shrinking to 85 % | 89 %, where it fills the screen across |
| `Rhue`, map 32 | 6 % to 100 % | 100 % |
| `E1IntroMap6B`, map 32 | 50 % to 100 % | 100 % |
| `TheWay`, 374x100, map 32 | 75 % to 90 %, rests, then to 160 % fading out | 90 % |

**Only a picture that grows, or that is shown over 100 %.** One that only
shrinks from a size the console draws is left as it was: a big one with
room for a mode 7 texture shrinks as RM2k shrinks it, and the rest stay at
their first size —see [What large pictures do not
model](what-large-pictures-do-not-model.md) and [What pictures as sprites
do not model](what-pictures-as-sprites-do-not-model.md)—. One shown over
100 % was not shown at all until the console enlarged pictures, and its
moves keep its size even when it is seen best at it: a move to another
size is not done, and one that took it to nothing would leave it up.

**Within one list of commands**: from the `ShowPicture` to the next
`ShowPicture` or `ErasePicture` of its number, in the order they are
written. A move behind a branch that is not taken counts as if it ran, and
a move of the number from another page, at another size, is still not
done.

**Over 100 % a picture is enlarged when the cartridge is built**, at the
size it is shown at, as RM2k enlarges it —each pixel of the file repeated,
nearest neighbour— on RM2k's screen, and that screen scaled to the
console's as every picture is. That is not a divergence of its own: it is
what RM2k draws at that size. **But a big one over 100 % is shown only
over a screen tinted black**: a big picture hides the map —see [What large
pictures do not model](what-large-pictures-do-not-model.md)—, and what
games show over 100 % on a map is mostly laid over it. The Way's mist on
six maps, its forests' foregrounds and a shadow, and Sunset Over
Imdahl's clouds and mist would have turned maps the player walks black;
they are not shown, as before, and the map is seen without them. The mist is the task
[`the-way-the-mist-pictures-are-not-drawn`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-way-the-mist-pictures-are-not-drawn.md).
On three of its six maps the port has drawn it into the panorama since
2026-12-22: see [The Way](../ports/the-way/changes.md#the-mist-is-part-of-the-background).
A small one over 100 % goes in the sprites as any small one.

The code: `zooms.rs` in `rm2k-snes/events/`, which settles the commands
both the converter and the event compiler read, and `enlarge.rs` in
`rm2k-snes/images/`, in the-advocate. The task is
[`the-way-pictures-that-grow-are-not-drawn`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-way-pictures-that-grow-are-not-drawn.md),
taro's option 1 of three; the second, growing them by frames, is the
research
[`pictures-that-grow-by-frames`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/pictures-that-grow-by-frames.md).

## What enlarging costs

Measured on 2026-12-11 with a 548x277 picture, The Way's logo, in the
release profile:

* **Only what the screen shows of it is drawn.** At 1000 % the screen
  shows 32x24 of the file's pixels —320 / 10 by 240 / 10—, and the rest of
  a 5480x2770 picture would be thrown away. RM2k's screen is cut on whole
  cells of the five-by-fifteen grid that maps onto whole pixels of the
  console's, a cell more on each side, so any part comes out with the
  pixels the whole screen would have.
* **So the cost is the window's, not the zoom's**: the tallest canvas the
  layer takes, 256x1248, costs 0.10 s at 300 %, 0.16 s at 1000 % and
  0.13 s at 2000 %. The whole picture enlarged and then scaled, which is
  how a picture at 100 % or less is drawn, costs 0.30 s at 300 % and
  2.7 s at 1000 %, with 61 MB of pixels and 243 MB of floats for the
  scale; four times that at 2000 %.
* **The highest zoom is 2000 %**, only to catch a wrong number: the
  ported games ask for 1000 at most.
* **The planes do not change**: a picture over 100 % is a small one while
  it fits the sprites —256 wide, 128 tall placed by a constant with the
  screen— and a big one past that, with the layer's tiles; cut to the
  screen, it is at most 32x28 cells.

## When it stops being enough

When a game's growth is the effect, and not the way a picture arrives: a
picture that pulses —The Way's lantern on map 47, 100 to 115 to 105 %,
shown at 115 %—, or one that zooms in on a detail —Desert Nightmare's
house on map 170, blown up from 100 to 450 %, shown at 100 %—. Growing by frames
—the picture converted at a few sizes along its move, swapped as it
grows— is the research above.
