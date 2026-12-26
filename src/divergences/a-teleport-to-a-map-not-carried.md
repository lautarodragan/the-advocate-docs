# A teleport to a map not carried

## What

When a `Teleport` names a map the cartridge does not carry, **it shows a
message box instead of going**: `Teleport to missing map N`, N being the map's
RM2k id. The hero stays where he is, and the page goes on after the box.

Until 2026-10-15 the whole page was left out. A game whose fighting happens on
maps that are excluded —The Frozen World's 1 and 2— lost every page that
could take the hero there, and with them everything else those pages did.

## Why

A page that does nothing is a hole nobody can see; a box says where the hole
is. The converter also warns, one line per map, with how many such teleports
there are and to which maps.

A map is not carried when the game's project excludes it, or since
2026-10-17 when its grid does not fit in WRAM even one byte a cell, and
since 2026-12-19 when the console has no room for it for any other reason
—no VRAM layout that holds its tiles, and until 2026-12-25 more than 1024
distinct background tiles, [which are fused
now](../optimizations/lossy/tiles.md#similar-background-tiles-are-fused-as-a-last-resort)—: the converter leaves it out on its own, with a warning, a
`map-left-out` in `degradations.json`, [what can be done about
it](../internals/pipeline.md#a-map-left-out-says-why-and-what-can-be-done)
beside it and a few lines at the end of `advocate build` (see [The converter's
stages](../internals/the-converters-stages.md)).
Until that day a map without room in VRAM stopped the whole build.

**To leave a map out on purpose**, list it in `advocate.toml`:

```toml
[maps]
excluded = [66, 312]
```

The converter then does not try it, and does not list it as left out. That is
also the way to stop waiting for a map it leaves out on its own: finding out
that one does not fit takes longer than converting it, since every strategy
is tried, though the cache keeps the answer while neither the game nor the
tools change.

## How it looks today

The box is an ordinary `ShowMessage`, so its text goes to the text block like
any other. Nothing else about the teleport happens: no fade, no song change,
no new map. Only the screen: if an event erased it before the jump, it is
shown again with the cut before the box. An erased screen is black over the
windows too, as in RPG_RT, and a game that erases it before a `Teleport`
leaves the showing to the destination; until 2026-10-17 the box waited for A
in the black and the screen stayed black after it —Zounds' bed, whose dream,
map 30, was left out until the same day—. It is only the `Teleport`: `MemorizeLocation` names no map, and
`ChangeVehicleLocation` is not compiled at all.
