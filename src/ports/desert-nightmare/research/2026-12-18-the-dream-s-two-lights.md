# The dream's two lights (2026-12-18)

*Measured on the-advocate `4013a206`, branch `aguara-light`, against
`ce7b8dc9`, with the ports at `5f5aceab`. Task
[`desert-nightmare-the-dream-keeps-its-first-light`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/desert-nightmare-the-dream-keeps-its-first-light.md).*

The dream, map 34, opens under a dark mask, and puts up under the same
picture number a light under the door and then the open door's, each right
before a `ChangePBG` to the same room. The map is
[painted](../../../internals/vram.md#a-painted-map-keeps-only-what-the-screen-shows),
and a painting drawn with each light shows them both. **The question is what
that costs the dark it opens with**, since the paintings of a map share seven
palettes and each cell has one palette in all of them.

## What it costs

In ROM, 8,960 bytes of the cartridge's gaps: the two lights bring 6,528 and
5,408, and the one painting they replace was 2,976. No bank, and no code:
`$C0` has the 64 bytes it had. The lights come in with no tick lost.

In colours, against the original under EasyRPG, at 15 bits, over the room
without its door, which is an event:

| | mean error of 31, before | after | pixels off by more than one step, before | after |
|---|---|---|---|---|
| the dark it opens with | 0.006 | 0.032 | 6 of 6,848 | 17 |
| the light under the door | 1.035 | 0.085 | 1,214 of 8,528 | 28 |
| the door open | 1.350 | 0.081 | 3,455 of 8,528 | 44 |

The worst pixel of the dark goes from two steps off to three, and the dark
from 53 colours on the screen to 49.

In what goes in front of the hero, 421 pixels of 9,515 go to the wrong side
of him, where none did: an edge that is not lit the same in every painting
goes by the whole cell. The map is one scene nobody walks in.

## Can the dark keep all it has?

Not with the paintings sharing palettes. A cell can have 15 colours: 3 cells
of the dark have more on their own, and 33 do with the three paintings
together, up to 47. What each way of sharing leaves, in colours of the dark's
57 and in its pixels that change out of 76,800:

| | the dark's colours | its pixels | the first light's | the second's |
|---|---|---|---|---|
| as before, the dark in both paintings | 41 | 159 | — | — |
| the three, each cell in one palette | 36 | 863 | 874 | 1,348 |
| the same, the dark counted 4 times | 38 | 435 | 1,117 | 1,764 |
| the same, 16 times | 39 | 377 | 1,776 | 2,644 |
| the same, 64 times | 39 | 275 | 3,212 | 3,442 |
| each cell in a palette of each painting's | 38 | 548 | 943 | 1,370 |
| the same, the dark counted 16 times | 38 | 208 | 1,175 | 1,989 |
| only the first light with the dark | 42 | 405 | 685 | — |

A palette of each painting's would also have the swap change the tilemap,
which it does not do today. **Palettes of its own for each painting** is the
only way measured here that leaves the dark as it is, and then the lights
alone change 547 and 1,138 pixels; but a swap would change colour memory and
the whole screen at once, six vblanks in black in the middle of the scene.

## No other map

Only Desert Nightmare and Sunset Over Imdahl draw pictures into their maps,
and of their `ChangePBG`s only this map's two come after a picture put in
another's place. Sunset's cartridge is the same byte for byte but for its
id, and Desert Nightmare's converter reports a change on no other map.
