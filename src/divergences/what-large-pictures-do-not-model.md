# What large pictures do not model

## What

The `ShowPicture` pictures that cover the screen go in BG1, with the console
in mode 1 while they are shown —see `runtime/big_picture.s` and
`rm2k-snes/images/src/fullscreen.rs` in the-advocate, and
[Large pictures in mode 1](../decisions/large-pictures-in-mode-1.md)—,
and they do not do everything they do in RM2k:

* **Zoom is done in mode 7, with a 255-tile texture**, since 2026-10-03
  —see `runtime/big_picture_zoom.s` in the-advocate and the task
  [`picture-zoom-in-mode-7`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/picture-zoom-in-mode-7.md) in `tasks/` in the-advocate-work—. Still, the
  picture is at full resolution in mode 1, like any large one; when the zoom
  starts it switches to mode 7, and there each place in the picture shows
  the closest tile out of the 255 that fit —in noisy photos, sometimes a
  piece of a tree or a tombstone that is not its own—. Mode 7 does not
  filter: as it shrinks, the grain flickers. What does not fit in that —a
  picture of more than 960 tiles or more than 32 rows— still fades to black
  instead of shrinking, as before: what reaches transparency is what remains
  of its area.
* **The point that stays still in the zoom of a cropped picture is the
  center of the screen**, not RM2k's center of the picture, which falls
  outside what is visible (in `PhoneCallDiff`, 24 pixels to the left and 8
  up). What shrinks is what is visible, not the whole 320x240 photo. It is
  what taro saw in the pilot.
* **With a picture with a still texture there are no messages**: the window
  lives in the half of VRAM the picture occupies while the texture is
  uploaded. It comes back during the zoom, so messages over the black after
  a zoom to zero are visible; **in mode 7 there is no second layer**, and a
  message during the zoom, or with the picture still at another size, is
  not visible. No scene in ABL does either of those. **Only on the maps
  that zoom it**: the same picture shown still on another map goes without
  the texture, as any large one, and its messages are seen. Until
  2026-11-23 it carried the texture on every map, and Desert Nightmare's
  black screen, which one map zooms, hid the messages over it on all of
  them —see the task
  [`desert-nightmare-the-scene-after-the-bar-is-black`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/desert-nightmare-the-scene-after-the-bar-is-black.md)—.
* **Transparency darkens.** Under the layer there is only the backdrop
  color, which is black, so a picture at 50 % is a picture at half its
  color: exact over the black screen, which is where the game shows them.
  With a tone that lightens and transparency at the same time it is an
  approximation, which no picture in the game asks for.
* **It goes up in a black frame**, or a few when the map's sprites have to be
  moved out of its way, also when it takes the place of another big one: in
  RM2k there is nothing in between. Two pictures of the whole screen do not
  fit in VRAM together —see [the VRAM split](../internals/vram.md)—.
* **The map is not visible while it is there**: not its layers, not the
  characters, not the timer. The instructions on 285, which in RM2k go
  over the map with the map around them, here go over black. And the menu
  does not open. **Over a map's panorama** the panorama is, since
  2026-10-20: on a map of one screen whose panorama does not scroll, a big
  picture with holes shown still is drawn over that panorama when the
  cartridge is built. There, the map's tiles are not under it, only its
  panorama, and a `ChangePBG` or a move of the picture leaves the rule out.
  Zounds' skill screen is one.
* **The small pictures over it are seen only if it takes 768 tiles or
  fewer**, since 2026-12-14 —see [the VRAM
  split](../internals/vram.md#one-that-leaves-the-sprite-bank-alone-keeps-the-small-pictures)—:
  the ones of a higher number, which RM2k draws over it; the lower ones
  stay hidden under it, as in RM2k. Until then only one drawn over a
  panorama kept them, and it showed the lower ones over it too. Its tiles
  have to leave the sprites' alone, so **a full-screen photo hides them**:
  Vampires Dawn's level-up screen, The Way's menus and Desert Nightmare's
  burning face behind its menu take 781 to 928 tiles. One with a zoom
  texture hides them too, and **the common events' pictures** do while
  their set is going up again after one of those, which it does only out of
  the layer. From 513 to 768
  tiles the layer keeps only the first 256 object tiles, and the map's
  pictures are moved down there when it loads: **a small picture past the
  256 from the map's first is not drawn** over it, a piece of one either
  —an object at a time—. Desert Nightmare's town maps, some 700
  tiles each, show their cursor over them this way, and A Blurred Line's
  tutorial its cursor; see the task
  [`desert-nightmare-the-town-map-has-no-cursor`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/desert-nightmare-the-town-map-has-no-cursor.md).
* **A picture that goes over the map hides it.** Sunset Over Imdahl draws
  its roofs, ceilings, lights, shadows and mists as screen-sized pictures
  over the map —about 140 of them, most with the transparent colour
  covering half or more of the image, or shown at 45 to 95 %
  transparency—. Each is a big picture here: the map goes, what RM2k shows
  through it is the black backdrop, and a mist at 95 % transparency is a
  black screen. Measured on its map 22 on 2026-10-11: see
  [Sunset Over Imdahl](../ports/sunset-over-imdahl/README.md). Since the
  same day a project can have the ones that stay put on a map drawn into
  the map instead —[Pictures drawn into the map](pictures-drawn-into-the-map.md)—;
  Sunset does, and since 2026-10-16 Desert Nightmare too, whose ~150
  `Lichteffekt_*` masks light its interiors and nights that way, and the
  rest of their pictures are still big ones. **And one translucent over
  the whole screen is a veil**, since 2026-11-28: blended over the map in
  BG2 —see [What a veil does not model](what-a-veil-does-not-model.md)—.
  **And one that is all black** darkens what is under it, since 2026-12-23,
  and hides nothing —see [What a black over the whole screen does not
  model](what-a-black-over-the-whole-screen-does-not-model.md)—;
  Vampires Dawn's Tradan drifts its clouds that way. On a map whose own
  panorama is seen, and takes that layer, such a picture is left out
  since 2026-12-01, and not left a big one: the map and its panorama are
  seen without it. A translucent big one
  neither rule takes —placed by a variable, or not over the whole screen—
  is listed in the build's `degradations.json` as
  `translucent-picture-hides-the-map`.
  **Nor is a black one with a hole**, since 2026-12-23: the screen is
  blacked around the hole and the map seen through it —see [What a hole in
  the black does not model](what-a-hole-in-the-black-does-not-model.md)—.
  **And one that draws little is not a large one**, since 2026-11-21:
  a file of the whole screen that the objects take in sixteen of them or
  fewer —its transparent colour is no object— is a small picture, over the
  map, and on a map without room for it, it is left out and the map is
  seen. Desert Nightmare's warehouse drops its monster in four 320x240 files
  that each draw a 14x19 silhouette, and the screen went black for six
  seconds. See `sparse` in `pictures.rs` of rm2k-snes-convert.
  **And since 2026-12-18 one with a title in it, if its map loses nothing
  for it**: cut on the grid where it falls best, in 32 objects or fewer
  —96 for all the numbers that show it—, it goes over the map when the map
  has the sprite tiles and the palettes to spare, and stays a large one,
  over black, when it does not. Desert Nightmare's intro shows its five
  titles over the road that way; until then two of them covered it. Not one
  shown over a black tint or a black picture, whose fade is exact here and
  would be two jumps in sprites; nor one a common event shows; nor on a map
  that swaps its ChipSet. On a map that also has small still pictures of its
  scenes to show —[several under one
  number](pictures-drawn-into-the-map.md)—, the two are tried together
  first; if that costs the map something, the small ones are settled alone,
  and the titles go over it only where the small ones did not go in: neither
  takes out the other. See `over_map`, beside `sparse`.
* **A number is one picture's, big or small**, since 2026-12-23: a
  `ShowPicture` takes down what its number showed, wherever the console had
  it, as in RM2k. Until then a small one left the big one of its number up,
  over it, and the moves meant for the small one moved the big one: Desert
  Nightmare's third card of credits was not seen, and the second's last
  lines crept in its place. **One the console leaves out takes down the big
  one of its number too**, so the map is seen, and not the old picture; but
  not a small one, which is often another drawing of the same thing and
  better than none.
* **One faded to nothing is taken down**, since 2026-11-20: a
  `MovePicture` that takes a big picture to transparency 100 and waits,
  with no other big one seen by its page and no later move of the page
  bringing it back, is followed by its `ErasePicture`, so the map is seen
  again —after the fade to black, at once—. In RM2k what is under a picture
  at 100 % shows; here it stayed black: Desert Nightmare's intro, map 6,
  fades its title and a black picture out and talks over the gas station,
  and every message of it went over a black screen. **A fade that does not
  wait** is taken down too, since 2026-11-22, where the page has waited the
  fade's time, or sooner, before the first command that may wait or jump
  —a message, a branch, a call—: the screen goes black and the map comes
  back, where RM2k brings the map up through the picture. Desert
  Nightmare's motel at night, map 32, played its whole scene after the bar
  on black. Not when a picture's command, a teleport or an `EraseScreen`
  comes before the fade's time: another big picture would take the layer
  right after the map came back, and Sunset Over Imdahl's intro lays its
  title cards one over the fading other. See `big_fade_outs` in `compile.rs` of rm2k-snes-events.
* **Showing it and erasing it turn the screen off**: measured, two frames
  when showing one and fourteen when erasing it, which reloads the map like
  the return from battle. The game's appear and go away over the black
  screen, except the photo on 212, which appears over the map with a
  flicker. After the reload the characters come back over three or four
  frames, as black boxes first. Draft:
  [`the-map-comes-back-in-pieces-after-a-big-picture`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-map-comes-back-in-pieces-after-a-big-picture.md).
* **The screen flash is not visible over it**, nor the tint —which RM2k does
  not apply to pictures either—: both are the map's palette, and the
  picture's is another one. The white on 213, 214 and 216, which starts
  right before the photo, is cut when it appears.
* **Coming back from a battle, a shop or the slot screen to one takes a few
  more black frames than to the map**, since 2026-12-23: the map's VRAM is
  loaded and then the picture's over it, with the tone and the place it had.
  Until then the map came back in its place, broken. One that a move had
  left at another size comes back at the one it was shown at, and one of a
  common event with pieces over it, without them. No port is known to do any
  of these.
* **It moves by scrolling its layer**: `MovePicture` moves it up or down
  —the layer is taller than the screen if the picture is, and one taller
  than the layer is fed to it as it goes, as said below— and, since
  2026-12-07, sideways, and changes its tone, transparency, saturation and
  waves. Its pixels are where the conversion drew them: where its
  `ShowPicture` puts it, or, if the screen's sides cut it there, where a
  move of its number leaves it whole —Vampires Dawn shows its portraits half
  off the left edge at transparency 100 and slides them to the middle as
  they appear—. So what the sides cut where it is drawn is not in the
  cartridge: a picture cut where every move of its number leaves it, or
  that hangs past the screen's top or bottom, that has a texture for the
  zoom, or that was drawn over its map's panorama, does not slide —it fades and moves up or down where it was drawn—,
  and one that slides further than a screen is off it. Until 2026-12-07 a
  move to another x was left out whole, its fade with it, and the portraits
  never appeared: see the task
  [`vampires-dawn-portraits-do-not-slide-in`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-portraits-do-not-slide-in.md).
* **A move up or down faster than 32 lines a frame, or one at once, is a
  black frame** if it goes past what the layer leaves free around the
  picture —32 lines, for one as tall as the screen—, where the layer's rows
  are brought again. Slower than that, what goes past its ends is nothing,
  as in RM2k, since 2026-12-26; until then it came in again at the other end
  of the screen: see [the VRAM
  split](../internals/vram.md#past-the-ends-of-the-layer-there-is-nothing).
* **A move's tone, transparency and waves step every second frame past
  255 frames, every third past 511**, and so on: their ramp's arithmetic is
  a byte's. Up and down it moves every frame, a line at a time when it is
  that slow, whatever the distance and the time, since 2026-12-23: the
  scroll has a ramp of its own, in sixteen bits. Until then a move went 255
  lines at most and arrived at 510 frames, however long, and Desert
  Nightmare's and Vampires Dawn's credits, screens that each go by in ten
  or twenty seconds, ask for more of both. Sideways it still steps with the
  tone. One longer than 65,279 frames, eighteen minutes, arrives then.
* **One taller than its layer scrolls whole only if it stands alone**: a
  picture a move takes up or down, that fits neither the layer's 64 rows
  nor its 1024 tiles, is uploaded row by row as it scrolls, since
  2026-12-23 —see [the VRAM
  split](../internals/vram.md#one-taller-than-the-layer-is-fed-row-by-row)—.
  The Longing Ribbon's credits, 939 lines that go up for 56 seconds, are
  one. While it is up no small picture is seen over it, it does not slide
  sideways and it does not zoom; and **a move faster than 16 lines a frame,
  or one at once, to rows that are not on screen, is a black frame**, where
  the rows are loaded again. One as tall that no move scrolls —or that is
  cropped, drawn over a panorama or moved to another size— is still cut to
  the screen where it is shown.
* **Waves show the edges mirrored**, if the picture goes past the sides of
  the screen: RM2k shows what the picture has beyond them, and the console
  has no room for that. `GTest4` is 389 wide. If it does not go past them,
  like `ShipFlash`, what is outside is black, the same as in RM2k.
* **A cropped picture is only the console's window.** The ones the game
  asks for in `[graphics] cropped_pictures` —in ABL, the Diff photos, which
  are captures of the map— are not scaled: the 256x224 screen is cut out of
  them from the pixel the game says, which is where the ROM's camera is
  when they are shown. What RM2k shows outside that window is not in the
  cartridge, and the crop is the same wherever the `ShowPicture` puts it. A
  `MovePicture` that moves it up or down shifts it with the scaled ones'
  arithmetic —14 console lines for every 15 of RM2k—, not line by line: no
  cropped picture moves in the game.
* **105 colors**: seven palettes of fifteen, distributed per 8x8 cell by
  Adeleine. The photos and `GTest4` lose gradients.
* **Only one at a time on screen, and one remembered under it**: the
  console shows the highest number and keeps the one below it —its image
  and its tone, not its scroll—, which it shows again when the top one is
  erased, as RM2k does with Desert Nightmare's notes over its menu's
  burning face. Coming back it loads like any big picture, with the
  screen off a moment; one at transparency 100 does not come back, the map
  does. A third one under is lost, and the windows a picture covers are
  the ones its own number covers, not the ones of the picture that comes
  back (since 2026-11-29; until then the top one taken down left the map).
  **But a common event that draws a still backdrop with other pictures over
  it shows them all**, since 2026-12-18: they go up as [pieces in the
  backdrop's layer](../internals/vram.md#one-with-pieces-over-it). What that
  costs is colours —the backdrop keeps the palettes the pieces leave, and a
  piece has fifteen colours with the part of the backdrop in its cells—;
  a piece whose cells would meet another's is moved up to four pixels; and
  if another big picture covers them and goes, the backdrop comes back
  without its pieces.
  The ones tied to the map only if they cover
  the whole screen, which are drawn as if they belonged to the screen. The
  hovertram on 32, attached to the map and with the scene around it, is
  still not drawn.
* **The montage on 217** —the four photos at 50 %, one every six frames,
  with a white flash— loads each photo with the screen off: five frames of
  photo and three of black, without the white. The other option, only the
  flashes without photos, is captured for taro to choose: see the task named
  below.

## Measured

On the `release` cartridge, on 2026-10-02, with the test pages of
`test_big_pictures_golden.py`, against captures of the six scenes from
the 2015 RPG_RT under Wine: see the task [`large-pictures-on-bg1-in-mode-1`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/large-pictures-on-bg1-in-mode-1.md),
in `tasks/` in the-advocate-work. Since 2026-11-30 what those scenes showed
of the engine —the zoom, the scroll, the tone, the waves and the map left
the same— is measured by the test game's `tests/test_big_pictures.py`, in
the-advocate, with pictures of its own; A Blurred Line's test keeps its
photos and its race sign.

## As an optimization

What it saves, and where it lives in the code: [Big pictures in mode 1, 105 colours](../optimizations/lossy/pictures-and-animations.md#big-pictures-in-mode-1-105-colours), in Optimizations.
