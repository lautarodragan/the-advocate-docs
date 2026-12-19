# Pictures drawn into the map

## What

A project with `[graphics] map_pictures = true` gets the `ShowPicture`
pictures **that stay put on a map** drawn into the map itself, when the
cartridge is built, instead of shown as pictures: see `map_pictures.rs` in
rm2k-snes-convert and in Wally (the-advocate). They are the ones a game
drawn as a painting uses for what goes in front of the hero, its lights, its
shadows and its mists. Over a panorama fixed to the map, each is blended
into the panorama, and what the opaque ones cover goes in front of the hero
by the priority bit of the panorama's cells, in mode 3. On a painted map
—`[graphics] painted_maps`, see [the VRAM split](../internals/vram.md#a-painted-map-keeps-only-what-the-screen-shows)—
the cells they cover whole go in front by BG1's priority, and the edges
exactly, in BG2. **On a ChipSet map** —one with no panorama fixed to it,
as Desert Nightmare's interiors, which it lights with a mask per map at
transparency 20 to 65— the translucent ones are blended into the tiles of
both layers, the lower one and the layer above the hero, at their RM2k
opacity, and the opaque ones are drawn into the layer above. Their
commands are accepted without being done: the conversion did them.

It is drawn in because the console has no layer for it: in mode 3 the map
takes BG1 and BG2 —the layer above, the message window, the panorama—,
colour math works per layer, and the objects cannot cover the screen. What
colour math would give if it had one was measured on Desert Nightmare's WC
(see "Measured"): a 50 % blend or a subtraction is five times farther from
RM2k than the drawn-in mask, at 15 bits.

What the ROM does not do that RM2k does:

* **The characters are not shaded nor lit.** A shadow or a light is part of
  the painting under them, so a character that walks into a shadow keeps
  its colours; in RM2k the picture is over him too. The same with the
  mists.
* **What goes in front of the hero goes by 8x8 cells** in mode 3: a cell
  goes in front when the opaque pictures cover half of it or more. On
  Sunset that put 5 to 21 % of a roof's pixels on the wrong side —the
  hero's head over a thin beam, or a corner of floor over him—. On a
  painted map the edges are exact while they fit in BG2's 127 tiles, and
  the rest go by cells: 2.2 % over Sunset's 60 painted maps. The converter
  says how many per map ("its pictures put N pixels in front of the
  hero").
* **Nothing changes over time.** Each picture is drawn with the tone and
  transparency its `MovePicture`s leave it at: a light that comes on in
  four seconds is on from the start, a roof that appears from black is
  there before, and an `ErasePicture` on the map does not erase it.
* **The map has one drawing under each number.** A number shown in several
  ways on a map —another file, place, transparency or tone— cannot be drawn
  in whole, and a scene's picture, one its own page erases further on, is
  not the map's at all: drawn in, Desert Nightmare's piece of wall stayed
  in front of the hero for good. Since 2026-12-18 the **small ones by what
  they draw go as objects**, [with what that
  loses](what-pictures-as-sprites-do-not-model.md), if the map has room for
  them besides its own pictures and loses nothing for them: the figure that
  stops at the window of Desert Nightmare's warehouse (map 21). On a map of
  one screen they go with the map, unscaled —Sunset Over Imdahl's flags wave
  on two of their four maps—, unless it also shows a card, a big picture they
  would go over. If there is no room, or they are big, **the one shown most is
  drawn and the rest are lost**, as all were until that day: a room with or
  without a second ceiling, a light that changes with a door. Nor does one go
  as an object that an object would show wrong: translucent with more than
  fifteen colours, or letting less than a quarter through, which it would hide.
  As objects, they have not the room's light: the flag on Sunset's map 65 is
  brighter than when it was drawn under the mist.
  `degradations.json` has each, `still-picture-not-drawn`, or
  `still-picture-one-way` when it is the same file at another place,
  transparency or tone. Showing one the map has still takes down what was up
  under its number. And the only still drawing of a number whose others are
  cards, with the screen, is one more card: Desert Nightmare's credits end on
  one, which until then was on the screen from the first.
* **Except several drawings of one place** —the same size, opaque,
  every show of the number on the map one of them, none a scene's, and
  all from pages that run on their own—: since 2026-11-20 what most of
  them have is drawn in, and each `ShowPicture` shows only what its
  drawing has of its own, as a small picture that goes with the map.
  **And except in a panorama a `ChangePBG` swaps in**, since 2026-12-17: it
  is drawn without the pictures its page erased on the way to it, as Sunset
  Over Imdahl's tutorial does, and, since 2026-12-18, with the ones its page
  put in another's place under its number, as Desert Nightmare's dream does
  with a light under a door and then the open door's —see [the VRAM
  split](../internals/vram.md#a-changepbg-to-another-picture-swaps-it-in-the-same-tiles)—.
  On a painted map, what those put in front of the hero stays there.
  Desert Nightmare's start menu is three drawings of its three options,
  each with its own lit, and the arrows swap them: drawn in as one, the
  arrows changed nothing on the screen. A screen the player opens is not
  split: Desert Nightmare's locks (115, 161) are drawn in as before, one
  symbol frozen in the room. **A known bug**: the common part stays drawn
  after the game's `ErasePicture` of the number —task
  [`a-picture-s-common-part-stays-after-it-is-erased`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-picture-s-common-part-stays-after-it-is-erased.md)—.
  See `Parts` in `map_pictures.rs` of rm2k-snes-convert, and [its entry
  among the optimizations](../optimizations/lossless/the-map.md#several-drawings-of-one-place-their-common-part-in-the-map-each-ones-own-as-a-sprite).
* **The screen's tint tints them**, which RM2k does not do to pictures.
* **A mist that goes with the screen on a map that scrolls is repeated over
  the whole map**, from where it is shown, and moves with the map; its wave
  and its drift are not done.
* **A small picture under a lower number than an opaque one drawn in goes
  behind it, and behind the layer above the hero too.** RM2k shows a
  higher number over a lower one, and since 2026-11-21 such a picture goes
  at the characters' object priority instead of 3, behind the cells the
  opaque one raised: Desert Nightmare's dog, picture 1, runs behind the
  warehouse's roof, picture 2, on map 11, where it ran over it. So it also
  goes behind the ChipSet's layer above the hero, which RM2k draws under
  every picture, and the events "above the hero" go over it. See
  `behind_map` in `pictures.rs` of rm2k-snes-convert.
* **A piece of the map shown over the map is a mask.** An opaque small
  picture that stays still and whose every pixel is the map's own —within a
  step of the fifteen bits— goes behind the map, at object priority 0: it
  draws nothing, and hides the pictures of a lower number and whoever walks
  there, to the pixel, with the room's light where it stands. Until
  2026-12-18 it was lost, or as objects it would have been a lighter patch
  on a shaded wall. Not where the map is in two layers under it, a panorama
  seen behind its ChipSet: there it is drawn as any other. See `alike` in
  Wally's `map_pictures.rs` and `PIC_MASK` in `runtime/picture_far.s`; the
  test game's `test_mask.py`.
* **The events "above the hero" go in front of the roofs**: they are
  objects at priority 2, in front of BG2.
* **A map with such pictures is not baked**: its panorama goes in BG2 at 4
  bits, or painted, even if it would fit at 8 in BG1, because baked the
  cells in front of the hero would also be in front of the message window.

## Measured

On 2026-10-11, on Sunset Over Imdahl, with captures of snes9x of maps 28,
2, 13, 33, 7 and 22 against the 2015 RPG_RT under Wine: see the task
[`sunset-the-pictures-over-the-map`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/sunset-the-pictures-over-the-map.md) in the-advocate-work, and the
study, [The pictures over the map](../ports/sunset-over-imdahl/research/2026-10-11-the-pictures-over-the-map.md).

On 2026-10-16, on Desert Nightmare's WC —map 7, `Lichteffekt_Tankstelle_WC`
at transparency 35—, the console's capture against the 2015 RPG_RT under
Wine, over the mask's pixels and without the heroine: a mean error of 0.35
of 31 levels at 15 bits, the same as the mask blended in software
(rounding and the capture). Over the same capture, what the colour math
the console has would give: a 50 % blend 1.76, map / 2 1.71, a subtracted
constant 1.73. See the task [`pictures-that-go-over-the-map-outside-sunset`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/pictures-that-go-over-the-map-outside-sunset.md).
The ChipSet side runs in the test game's `test_map_picture.py`; A Blurred
Line has the knob off.

## When it stops being enough

When a game moves those pictures —clouds that drift, grass that scrolls— or
shades its characters with them. Mode 1 gave the exact
edges; colour math for the shadows does not reach the characters drawn with
object palettes 0 to 3, and on a painted map there is no VRAM left for its
mask: see [Mode 1 for the painted maps](../ports/sunset-over-imdahl/research/2026-10-11-mode-1-for-the-painted-maps.md).
