# Mode 3 by default

**This is the choice that fit A Blurred Line, not a rule of the engine.** It
was made for that game's maps, and the engine already uses mode 1 where a
map needs it (see below). A game whose maps ask for another mode, or for
color math, can have it: what matters is what that game needs.

Maps are drawn in **mode 3, with 8 bits per pixel**. Every pixel of the
background is a direct index into the color memory (CGRAM), so there are
no per-tile palettes to juggle.

That was not a matter of taste: RPG Maker tiles with 16, 17 and 19 colors
exist, and no number of 15-color palettes fits them.

What it costs:

- **Twice the video memory per tile**: 64 bytes instead of 32. A map with
  many distinct tiles runs out of VRAM sooner.
- **Only two background layers**: the map, and the layer above the hero
  together with the message window. Anything that would need a third one
  has to find another place.
- **Sprites stay at 4 bits**: 15 colors and transparency per palette.

The exception is the **panorama** (a map's parallax background). For
each map, the tools choose how to show it: not at all if it is never seen,
baked into the background if it doesn't move against the map, in the
second layer if the map draws little above the hero, or with the map in
mode 1 at 4 bits and the panorama on a third layer. Baked is tried on a map
no bigger than RM2k's screen, if it fits as it is; and where a message without
its background would have the panorama behind its letters, on any map it does
not move against, fused if it takes that and is no farther from RM2k's
drawing: see [A panorama that is
BG2](../divergences/the-window-without-a-background-does-not-cover-the-characters.md#a-panorama-that-is-bg2).
One of a single colour
looks the same wherever it moves, so it is baked too: it is a colour of the
map, and not the screen's backdrop, which no tint reaches. And a map whose
panorama *is* the map —a painting, as in Sunset Over Imdahl— can go in mode
1 with the painting in BG1, a tile per cell, uploaded as the camera moves:
see [the VRAM split](vram.md#a-painted-map-keeps-only-what-the-screen-shows).
On a layer of its own, the other pictures the map's `ChangePBG`s name go
with it, in the same tiles: see [the VRAM
split](vram.md#a-changepbg-to-another-picture-swaps-it-in-the-same-tiles);
and on a painted map, [cell by
cell](vram.md#a-changepbg-on-a-painted-map-sends-the-cells-that-change).

And a map with no panorama whose **ground has more tiles than VRAM holds
at 8 bits** can go in mode 1 too, with its ground at 4 and nothing on the
third layer: half the bytes a tile, and its colours in palettes of fifteen.
One that would fit no other way does it by itself; one that would fit with
its most alike tiles fused, only if its project asks: see [the VRAM
split](vram.md#a-ground-that-does-not-fit-at-8-bits-goes-at-4) and [Which
fused maps go at 4 bits is the
project's](../decisions/which-fused-maps-go-at-4-bits-is-the-projects.md).

Of the screens, only the debug screen leaves mode 3: it runs
in mode 5, 512 wide, so that the switches' names fit —see [the pause
menu](the-pause-menu.md#the-debug-screen)—.

The choice is `Way` in `rm2k-snes/wally/src/background/panorama.rs`, and
the runtime side is `runtime/pano.s`, both in the-advocate; what was
measured is in [Panoramas](../research/2026-10-05-panoramas.md). How VRAM
and CGRAM are split map by map: [VRAM](vram.md) and
[CGRAM](cgram.md).
