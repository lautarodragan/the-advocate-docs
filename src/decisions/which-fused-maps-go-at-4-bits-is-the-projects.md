# Which fused maps go at 4 bits is the project's

## What

A map whose ground has more tiles than VRAM holds at 8 bits can go two
ways: at 8 with its most alike tiles fused, or in mode 1 with its ground at
4, half the bytes a tile, in palettes of fifteen. **One that fits by fusing
stays fused unless its project lists it**, since 2026-12-21, taro's:

```toml
[graphics]
four_bit_ground = [148, 250]
```

**One that fits no layout even so goes at 4 bits by itself**, if it fits
that way: there is nothing to choose. And one that fits at 8 with nothing
fused is not touched, listed or not.

## Why

The two lose different things. A fusion draws a few cells with another
cell, very wrong where it is wrong; the palettes draw many cells, each a
little off. Which looks closer to the game's drawing is a look at both, and
no number was found that says it: on the 45 maps of the ports that fuse
with no panorama, veil or shades, on 2026-12-21, the mean over the map of
the squared distance in CIE Lab sent fifteen to 4 bits, and three of them
look worse so —a lake whose waves become specks, a wallpaper that loses its
pink, a chair turned blue where the fusion showed nothing—; the mean of the
distance kept those three and also one whose ruins the fusion turns green.
Choosing a mean, or a margin between the two ways, so that these maps come
out right would be tuning it to them, and the next game's would not be.

## How it applies

The converter converts each such map both ways and its log says both
numbers, `map 148: its ground stays at 8 bits, and [graphics]
four_bit_ground would put it at 4: …`, with what else the map would lose at
4 if anything. Whoever ports the game looks at the ones where 4 bits is
nearer, and lists the ones that look better. The rule is `four_bits` in
`rm2k-snes/wally/src/map.rs`, in the-advocate.
