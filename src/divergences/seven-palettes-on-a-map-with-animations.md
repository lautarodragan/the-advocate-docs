# Seven palettes on a map with animations

## What

A battle animation on the map needs **a whole sprite palette to itself**: its
fifteen colors belong to the animation and are overwritten when another one
starts, so a character placed there would change color with it. On the maps
that show animations the characters share **seven** palettes instead of
eight, and that merges more of their colors than in RM2k, where there are no
palettes.

**Where the timer's digits do not fit in the seven**, the eighth is opened
for them, and the animation shares it, since 2026-12-23: the digits, the
drops and the grains take its first entries and the animation its last, as
many as are left, so its drawings are made with that many colours —a
version of its own, cut by how much each colour is used—. No character is
drawn with that palette, so nothing changes colour when an animation
starts. Until then such a map went back to eight palettes of characters
and drew no animation. With the inn's gold window on the map, which wants
the eighth's entries too, it still does: the build says so.

The rule is `palette_cap` and `map_animation`, in `rm2k-snes/wally/src/map.rs`
and `sprites/extras.rs` in the-advocate; the console copies only the
animation's entries, `anim_drawing_palette` in `runtime/battle_animation.s`,
and copies them again after a tint, which rebuilds the whole palette.

## Measured

On 2026-09-12 the maps with animations were 2 and 3, the intro's. The one
left without one because of the timer was 9.

On 2026-12-23, A Blurred Line: maps 9 and 157 share the eighth palette,
thirteen entries for the animation, and their characters went from eight
palettes to seven.

## How it looks today

The characters on those maps may have an extra merged color or two; the
converter writes down each map's merges next to the ROM.

## As an optimization

What it saves, and where it lives in the code: [Seven palettes on a map with battle animations](../optimizations/lossy/colours.md#seven-palettes-on-a-map-with-battle-animations), in Optimizations.
