# Real pixels per tile, and a packer that does not give up

> **Snapshot from 2026-12-18**, at the-advocate `d7fe4e21`, the ports
> `5f5aceab` and the book `3257007`. By Carpintero, for
> [`a-colour-s-pixels-are-shared-evenly-among-its-tiles-when-adeleine-reduces`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-colour-s-pixels-are-shared-evenly-among-its-tiles-when-adeleine-reduces.md),
> [`overload-and-remove-for-try-pack`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/overload-and-remove-for-try-pack.md)
> and
> [`wally-compares-a-rescue-s-losses-by-kind`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/wally-compares-a-rescue-s-losses-by-kind.md).
> No ROM changed: the variants were built apart and replayed.

Three things an outside audit pointed at in how the converter decides
colours. How often does each one cost a game something, and what would
fixing it look like?

## Summary

* **Weighing each tile by the pixels it really has makes most pictures
  better and some worse.** Over the 1,260 reductions that end up on screen,
  the error goes down 4.9 %: 695 better, 162 worse. Doing it **both ways and
  keeping the one that costs less with the real pixels** takes it down
  5.6 %, with 652 better and 78 worse. It is the one worth doing. It
  doubles the time of the grouping.
* **Best-fit misses a packing that exists in 11 requests of 4,700.** An
  exact search finds all of them, in eleven milliseconds at worst, and
  proves there is none in the other 2,115 where best-fit gives up.
  Overload-and-remove finds nine. Five maps on screen would stop losing
  199 pixels between them.
* **No try is taken that loses something else of the same kind**, in the
  four comparisons looked at. A fifth one lets one through, on one map of
  Ib, where being stricter would cost a character.

## What was measured

One cold conversion of the thirteen ports and the test game wrote down
every request to `reduce_colors`, with the pixels of every colour in every
tile, and every comparison Wally makes between two tries of a map, with
the notes of both. The requests were then replayed with each variant. With
nothing asked of them, the instrumented tools build El Dorado byte for byte
as the plain ones do.

The error is CIEDE2000 between each pixel's 15-bit colour and the one it
becomes, over the real pixels. Wally converts a map several times and
throws most of it away; the tables are of **the requests that ended in the
cartridge**, told by their merges, and each one once.

## Real pixels per tile

`reduce_colors` gets each colour's total and shares it evenly among the
tiles that have it. The variants:

* **real**: each tile weighs what it has, with the same sixteen starts;
* **half and half**: eight starts each way, judged by the real pixels;
* **the cheaper of both**: sixteen starts each way, and the answer that
  costs less with the real pixels, by Adeleine's own cost.

| | error | better / worse | visibly better / worse | grouping time |
|---|---|---|---|---|
| today, 0.737 dE a pixel | | | | 6,700 s |
| real | −4.9 % | 695 / 162 | 328 / 42 | −8 % |
| half and half | −4.3 % | 649 / 100 | 296 / 25 | about the same |
| **the cheaper of both** | **−5.6 %** | **652 / 78** | **315 / 22** | **about twice** |

"Visibly" is more than 0.05 dE a pixel over the whole picture. The time is
the processor's, summed over every thread, on a busy machine: rough.

By what is being reduced, the cheaper of both:

| | requests | error today | change | better / worse |
|---|---|---|---|---|
| the map in mode 1 | 38 | 0.579 | −8.5 % | 28 / 2 |
| panorama, 4 bits | 144 | 0.724 | −6.8 % | 107 / 6 |
| panorama and veil, 2 bits | 26 | 3.603 | −6.1 % | 23 / 2 |
| the same, dithered | 6 | 1.900 | −5.3 % | 6 / 0 |
| painted maps | 189 | 1.465 | −5.3 % | 170 / 8 |
| big pictures | 376 | 1.997 | −1.9 % | 267 / 46 |
| the layer above | 468 | 0.286 | −0.4 % | 45 / 12 |
| the debug screen's windows | 13 | 1.305 | −10.3 % | 6 / 2 |

By game:

| | requests | error today | real | the cheaper of both | better / worse |
|---|---|---|---|---|---|
| A Blurred Line | 74 | 0.310 | −6.7 % | −7.6 % | 39 / 5 |
| The Book of Three | 22 | 1.248 | −0.8 % | −1.3 % | 10 / 1 |
| Desert Nightmare | 200 | 0.374 | −10.2 % | −10.2 % | 160 / 4 |
| Dooms 2 | 9 | 1.533 | −1.1 % | −0.6 % | 6 / 1 |
| El Dorado | 7 | 0.366 | −15.4 % | −15.7 % | 4 / 0 |
| The Frozen World | 38 | 1.785 | −8.2 % | −8.4 % | 12 / 3 |
| Ib | 110 | 0.587 | −7.1 % | −6.9 % | 79 / 6 |
| LISA the First | 3 | 0.111 | −21.5 % | −21.5 % | 2 / 0 |
| Sunset Over Imdahl | 75 | 3.033 | −4.4 % | −4.4 % | 66 / 5 |
| The Longing Ribbon | 200 | 0.671 | −2.9 % | −3.4 % | 85 / 27 |
| The Way | 67 | 1.064 | −9.7 % | −9.5 % | 46 / 8 |
| Vampires Dawn | 370 | 0.676 | −4.8 % | −6.0 % | 113 / 14 |
| Zounds | 64 | 0.764 | −2.5 % | −2.6 % | 18 / 1 |
| the test game | 21 | 1.243 | −9.0 % | −9.6 % | 12 / 3 |

**Why some get worse with the truth**: the grouping is a search that stops
at a minimum, and other weights lead to another one, not always a lower
one. On the layer above, small and with one to four palettes, the real
pixels alone come out even: +0.4 %, 48 better and 48 worse. Judging the two answers
by the real pixels takes care of most. What is left is where Adeleine's
cost, a luma distance, and CIEDE2000 disagree.

**The worst left, with the cheaper of both**: Dooms 2's `jackass03.png`,
3.01 to 3.24; The Longing Ribbon's `Fire.png`, 2.45 to 2.59; the debug
screen's windows of The Longing Ribbon, 1.04 to 1.36, over 18 distinct
cells. Inside a picture that improves, single cells still lose: 19,321
cells get better by more than 2 dE and 9,826 worse, and 83 pictures that
do not lose as a whole have a cell that loses more than 5.

**The best**: The Frozen World's map 140, whose panorama at 2 bits gets its
sky back, 10.63 to 8.96. The other gains are hard to see without the
original beside them.

**What can be seen of the losses** is single cells more than pictures:
Sunset Over Imdahl's map 56 gets yellow patches in its paving and its map 3
a few green cells at the edge of a roof.

### What it moves besides colours

Wally weighs some choices by the pixels a conversion merges, so a map can
also change in what it draws. Built with the real pixels alone, the
pictures of 490 maps change. Three games change in what the converter says
they lose: Vampires Dawn leaves out three events less on map 28 and leaves
undrawn two less on map 216, map 411 paints its still events into the
ground, and map 28's translucent events go dithered, which is a new loss.
The other two are veils with another count of tiles.

The memory is the same: Adeleine already keeps a count per colour and tile.

## A packer that does not give up

| | requests |
|---|---|
| in all | 4,700 |
| best-fit packs them | 2,574 |
| a single tile has more colours than a palette | 1,522 |
| more colours than entries in all the palettes | 496 |
| neither, and there is no packing | 97 |
| **a packing exists and best-fit misses it** | **11** |

| map | layer | pixels moved today | overload-and-remove |
|---|---|---|---|
| A Blurred Line 6 | the map, 5 palettes | 147, in each drawing of its animation | misses it |
| The Frozen World 32, 46, 58 | above, 2 palettes | 6, 12, 18 | finds it |
| Vampires Dawn 84 | above, 3 palettes | 16 | finds it |
| LISA the First 32 | the map, in a try thrown away | 996 | finds it |
| Vampires Dawn 378, 391 | above, 3 palettes | 0: the reduction lands on it | finds it |

Where best-fit does pack, overload-and-remove needs fewer palettes in 19
requests and the search in 28, and neither ever needs more. Those palettes
would go to nobody today.

**The search**: take the tile with the fewest palettes left to go to, try
each, and go back when it does not work; stop early when the colours no
palette has yet do not fit in the entries left. It looks exponential and
here it is not: 2,505 steps the longest. Behind best-fit, with a limit of
steps, it changes nothing where best-fit packs, and it is exact where it
does not. It counts steps and not time, so the answer is the same on every
machine.

**Together with the real pixels** there is nothing to add up: the
requests the packing takes away from the reduction are five on screen, and
the total error of the two is the same −4.9 % as the real pixels alone.

## A rescue's losses

When a map is tried again to fit its pictures, the try is taken if it
loses nothing the map did not lose already, and the notes are compared by
their kind.

| comparison | compared | taken | with the same notes | the same kinds, other notes |
|---|---|---|---|---|
| the common events' pictures too | 456 | 165 | 165 | 0 |
| the ground fused with the pictures in | 38 | 13 | 12 | 0 |
| the pictures first in the bank | 3 | 3 | 3 | 0 |
| the pictures' join | 314 | 1 | 0 | 0 |

The fifth, whether the characters a route dresses cost the map something,
goes by kind and event. Of 126, 123 were taken and 22 have other notes.
Twenty-one are costs its comment already accepts. The other is Ib's map
104: drawing Mary makes two more characters share a palette, with 26.7 % of
their pixels in another colour, and it passes because the map already had
two sharing one. A stricter comparison would leave Mary out.

## What it would cost to take

* **The goldens**: A Blurred Line's pictures change on 34 maps, all the 18
  the restarts changed in November among them, which moved 222 goldens.
  Estimated from that: 200 to 300 in A Blurred Line and 50 to 100 in the
  other games, the test game included. The search alone moves those of five maps, at most.
* **The time of a cold build**: the grouping is about 6,700 processor
  seconds over the fourteen. Twice that is some 15 to 20 minutes more for
  all of them, more than half in The Longing Ribbon, whose 123 big pictures
  are more than half of the grouping. Estimated, not timed. With the stages
  cached, nothing.

## What was not measured

The goldens, by running the suites with a variant. The peak of memory. The
dithered panoramas are measured before the dither. And the pictures,
the battle's backdrops and the sprites that choose colours by other rules
are not here.

## How

`ADELEINE_TRACE` and `ADELEINE_VARIANT`, in `snes/adeleine/src/trace.rs`,
and the replay, `snes/adeleine/examples/replay.rs`, on the branch
`carpintero-colours` of the-advocate; off unless asked for.
