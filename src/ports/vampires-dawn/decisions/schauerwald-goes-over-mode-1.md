# Schauerwald goes over mode 1

## What

Schauerwald, the forest of maps 8 and 10, is the one place of Vampires
Dawn whose veil —its fog, a picture over the whole screen— goes **over
mode 1**: its project, `vampires-dawn/advocate.toml` in the ports, lists
both maps in `[graphics] veil_over_mode1`. There the trees are a layer of
their own, BG2, and the hero walks under them to the pixel; the fog is a
2-bit layer in BG3 and the ground is at 4 bits. Every other map with a
veil stays flattened, the default: what the map draws above the hero goes
into BG1 with the ground, by whole 8x8 cells. What each way does and
loses is in [What a veil does not
model](../../../divergences/what-a-veil-does-not-model.md#over-mode-1-by-the-projects-choice).

It is taro's, from 2026-12-05, having seen both ways side by side on both
maps.

## Why

Flattened, Schauerwald puts thousands of pixels of its trees on the wrong
side of the hero —the trunks over him where he walks in front, the crowns
under him where he walks behind—. Over mode 1 the fog bands: taro found
it clearly worse than the 4-bit fog flattened, but not terrible, and
likely acceptable through an emulator's filter or on a real TV.

The choice is per map and not by what each map loses, so that the maps
of one path look alike; and the ChipSet's tiles above the hero as masks,
the other way to the same, are to be the default where a map is not
listed.

## How it applies

Both maps fit the layout: the ground in the 128 units it leaves. A map
added to the list that does not fit stops the build saying why; 179, for
one, needs 322. The captures taro judged, before and after, and the
prototype's history are in the task
[`a-veil-over-mode-1-the-layer-above-in-bg2`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-veil-over-mode-1-the-layer-above-in-bg2.md).
