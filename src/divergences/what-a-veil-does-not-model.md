# What a veil does not model

## What

RM2k shows a picture over the whole screen half see-through —clouds that
drift over a town, a fog, smoke, the light under water— and the map stays
visible under it. Since 2026-11-28 the console draws such a picture as the
map's **veil**: a layer of its own, BG2, blended with the map by the
console's colour math, instead of as a [large
picture](what-large-pictures-do-not-model.md), which takes the map off the
screen.

A picture is a map's veil —`veil_for_map` in `pictures.rs` of
rm2k-snes-convert, in the-advocate— when every `ShowPicture` of its number
on the map shows it by the same name, **with the screen and by a
constant, translucent** —from 25 to 75— **or unseen** —at 100—, all at
the same zoom, tone and colour key; its `MovePicture`s go by a constant
too and keep all that but the transparency, which goes between those —so
a veil can fade in and out—; it is seen somewhere; and it **covers the
whole screen** wherever a show or a move puts it and is opaque in every
pixel, or it is a screen at least and its only holes are its colour key's.
One per map, on a map with no panorama of its own —or one the map covers
everywhere, which is never seen— and no `ChangePBG`; or, since 2026-12-01,
over a panorama of the map's own that is seen, in BG3 —see below—.
Vampires Dawn's Tradan (map 170), whose clouds drift over the town, was
the first, and the same clouds are a veil on 34 more of its maps
—forests, deserts, shrines, houses—, 18 of them waving; six more show
them over a panorama of their own, in BG3, and one leaves them out; Zounds'
dream (map 30), whose fog hangs over it, is the other game's. Vampires Dawn's world (map 1) has the first that fades and
has holes, since 2026-11-29: sparse night clouds, faded in from 100 to 60,
slid across the screen and faded out by a parallel page, now and then.

How it is drawn: Wally makes the veil the map's panorama in mode 3,
flattened —BG2 at 4 bits, the map's layer above raised into BG1, the map
drawn over black so that BG1 hides the veil while it is not up—; the
picture is scaled to the console's screen as any screen picture is, as a
tile that repeats, so that a sky slid by one of its copies loops with no
seam; and while it is up the runtime puts BG2 alone on the main screen and
the map and the characters on the subscreen, and adds and halves the two.
On the message window's lines HDMA channel 4 puts the screens back: there
the colour math adds the black fixed colour without halving, which leaves
the window as it is. See `runtime/veil.s` in the-advocate, and `OP_VEIL`.

A veil with holes goes the other way round: the map and the characters on
the main screen, the veil alone on the subscreen, and the math on the
map's side. Where the veil has a hole the subscreen has nothing, and the
hardware adds the black fixed colour without halving: the map comes out as
it is there, and halved with the veil everywhere else.

What is lost:

* **The blend is half and half.** RM2k's transparency is any percentage;
  the console adds and halves. Tradan's clouds are at 40, 60 % clouds, and
  come out at 50 %; the world's night clouds are at 60, 40 % clouds, and
  come out at 50 % too.
* **A fade is a step.** The console has nothing between no veil and half,
  so a show at 100 leaves the veil up and unseen, and a move between 100
  and a translucency changes it halfway through: the world's clouds, which
  RM2k fades in and out over a third of a second, appear and go at once,
  ten frames into the move. The colour math could fade the veil smoothly
  by adding without halving and darkening its palette frame by frame, but
  then the map under a cloud stays whole and the cloud is added on top,
  which over a bright map is far from RM2k's mix; half and half is the
  closer one where the veil is seen, which is most of the time.
* **The hero hides under roofs and trees by whole 8x8 cells.** The veil
  takes BG2, which is where the layer above the hero goes, so what the map
  draws above him goes into BG1, raised in front of him by the cell: the
  cells it covers at least half of. Tradan puts 4400 pixels on the wrong
  side of the hero that way, and a forest far more: Vampires Dawn's 181,
  54568. It is the [flattened
  map's](../internals/vram.md#a-map-that-shows-its-panorama-uses-one-of-its-own)
  loss; unless the project puts the map's veil over mode 1 —see "Over
  mode 1, by the project's choice", below—.
* **The ground is fused tighter.** The panorama's layouts leave the
  background 448 tiles at most, and flattened the map has more distinct
  cells: Tradan fuses 605 of them into 440 tiles, where it fused 263 into
  480; the forest of 181, 991 into 422.
* **Every sprite goes under the veil**: the characters, the rain, the timer
  and every small picture, also the ones RM2k draws over it because their
  number is higher. The objects are all on the subscreen. **Under a veil
  with holes it is the other way**: the objects are on the main screen,
  and the colour math reaches only those in sprite palettes 4 to 7, so the
  others come out over the veil, where RM2k draws a picture over the
  characters.
* **The translucent small pictures and the hero's feet in a bush are opaque
  while it is up**: the colour math is the veil's.
* **A wave is not done.** Zounds' fog and most of Vampires Dawn's cloud
  veils wave in RM2k; the veil goes still.
* **The black where the map draws nothing takes the screen's tint**: the
  map is drawn over black so that BG1 is opaque, and that black is the
  map's, which a tint that brightens brightens. Zounds' dream brightens to
  110, and its fog over the dark comes out some 16 levels of 255 lighter
  than RM2k's. The veil itself is not tinted, as RM2k does not tint a
  picture. Draft:
  [`a-veil-s-black-takes-a-brightening-tint`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-veil-s-black-takes-a-brightening-tint.md).
* **A window without its background lifts the veil off its lines of
  text**: there BG2 is the window and the screens go back to the map's, so
  the map shows under the letters without the veil, in bands. Read from
  the code, not seen: whether either map shows such a window was not
  looked at.
* **The game's windows of `ShowWindow` are blended**: only the message
  window puts the screens back on its lines.
* **A map with a veil and a large picture** puts the veil down while the
  large one is up, and both share HDMA channel 4.
* **On a map whose own panorama is seen the veil is left out** if it
  does not go in BG3 —see "Over a panorama of the map's own, in BG3",
  above—, since 2026-12-01: the panorama takes the veil's layer, and the
  map and its panorama are seen without the picture —Vampires Dawn's
  surface (128) loses its drifting clouds—. The converter's log says it for each
  map, and the build's `degradations.json` lists it as `veil-left-out`. Until that day
  such a picture stayed the big one it was, and the map was not seen at
  all: taro chose leaving it out over that, and over baking the panorama
  into the map to free the layer, in the task
  [`vampires-dawn-clouds-over-a-panorama-still-hide-the-map`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-clouds-over-a-panorama-still-hide-the-map.md).
  Which layer the panorama takes is the way Wally gives it —see
  `Way` in Wally's `background/panorama.rs`, in the-advocate—: in mode 3
  and flattened it is BG2 itself; in mode 1 and painted the map takes
  mode 1's layers, and the veil goes in mode 3's BG2; baked and black
  leave BG2 to the map's layer above, but the veil flattens the map over
  black, and a veil over a baked panorama, or one over a map whose
  panorama fits no layer, is a way nobody has built —no game asks for
  it—. **A panorama that goes hidden
  keeps the veil**: the map covers it everywhere, so it is never seen and
  BG2 is free, and the map is drawn as one without a panorama, under the
  veil —Vampires Dawn's Schauerwald (8), taro's question on the same
  day—.

### Over a panorama of the map's own, in BG3

Since 2026-12-01, a map whose own panorama is seen —it goes on a layer of
its own, in mode 3, flattened or in mode 1— gets its veil in BG3 if it
fits: `Way::Veiled` in Wally's `background/panorama.rs`, in the-advocate.
The map goes in **mode 1**: BG1 the map, flattened as a flattened map is
but at 4 bits; BG2 the panorama at 4 bits, as in mode 3, scrolling as it
does; and BG3 the veil at 2 bits, whole, in a tilemap of its own that does
not repeat it. While it is up the runtime puts BG3 alone on the main
screen and the map, the panorama and the characters on the subscreen, and
adds and halves the two, as with the veil in BG2; down, BG3 is off the
main screen. Where it is goes to BG3's scroll, BG2's being the panorama's.
The VRAM layout is [the last of the panorama's](../internals/vram.md#a-map-that-shows-its-panorama-uses-one-of-its-own).

It fits on Vampires Dawn's mountains (maps 11, 12, 121, 134 and 135) and
their peak (136), whose clouds drift over a night sky or a valley that
scrolls on its own, and on the test game's haze (68). The map's tiles and
the veil's share 16 KB of VRAM, the veil's right after the map's, so the
veil gets what each map leaves —see [the
layout](../internals/vram.md#a-map-that-shows-its-panorama-uses-one-of-its-own)—;
since 2026-12-02, when the peak, whose map spends two tiles more than the
fixed split of the day before left it, took it too. Besides what any veil loses, above:

* **The veil at 2 bits**: three colours a cell, in four palettes, twelve
  in all; Vampires Dawn's `cloudsky` keeps 12 of its 31 and bands, which
  the blend at half softens. And in the tiles the map leaves: a veil with
  more distinct cells than fit is grouped, the cells that differ least
  sharing a tile, so a map that spends more leaves it coarser. RM2k shows it at 60 % and the console at 50,
  as any veil.
* **The map at 4 bits**: fifteen colours a cell, five palettes at most;
  the mountains fit one and lose nothing, and the peak its 33 in four.
* **The panorama loses a palette**: the veil takes one of the six the map
  and the panorama shared in mode 3, so a panorama of many colours keeps
  fewer —a few per cent more of the mountains' valley's pixels are off—;
  and it gets what the map leaves of the rest: on the peak, whose map
  takes four, the valley keeps 30 of its 255 colours in two, where the
  mountains below keep 63 in five.
* **The map is flattened**, as under any veil: what it draws above the
  hero goes in front of him by whole cells, and a map that puts more than
  `ABOVE_LOST_MAX` pixels on the wrong side of him that way does not go
  in BG3.

What still leaves a veil out over a panorama that is seen: a map whose
background at 4 bits leaves the veil fewer tiles than it can be grouped
into, of the 16 KB they share; one that puts too much on
the wrong side of the hero flattened —Vampires Dawn's surface (128),
27,047 pixels, where 1,024 are the limit—; a veil with holes, which the
layer would have to repeat; a veil of which the screen shows more than
BG3's 512x256 —see below—; a map whose
`ChangePBG`s name other pictures, or whose pictures are drawn into its
panorama; and a panorama baked into the map, painted or black, which have
no layer of their own. The converter's log says which and why
(`veiled: …` among what the map tried), and `degradations.json` lists the
veil as `veil-left-out`. taro chose to build it, after the mock-ups, in the
task
[`a-veil-over-a-scrolling-panorama-in-mode-1`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-veil-over-a-scrolling-panorama-in-mode-1.md).

### Enlarged past BG3's tilemap

Since 2026-12-11 a veil goes up to the zoom any picture goes to —until
then 200 %—, and **of one bigger than BG3's 512x256, only the part the
screen ever shows is drawn**: the screen at every place its shows and
moves put it, all together —`veil_window` in `pictures.rs` of
rm2k-snes-convert, in the-advocate—. The layer starts at that part's
corner. The Way's mist, `cloudsky` at 175 % on map 7, is 896x396 on the
console and still in the middle of the screen: BG3 holds the 256x224 of it
that is seen.

**A part wider than the tilemap, of a picture that repeats across**, is
drawn at the zoom nearest its own at which whole repeats of it are 512 of
the console's pixels, or 256, or 128: then the tilemap's own wrap carries
the slide on. The Way's intro (its map 29) slides `cloudsky`, two copies of
a 320-pixel mist, at 250 % from (500, 141) to (0, 120) every sixteen
seconds, and the screen shows 656 of its columns on the way; at 200 % a
copy is 512, and the mist slides as far and as fast. Besides what any veil
in BG3 loses:

* **The mist is a fifth smaller than RM2k's** on The Way's intro, where it
  goes at 200 % instead of 250 %. The build's `picture-as-veil` says it.
* **What changes in its zoom is not done**: a veil is shown at one size, as
  [any picture that grows](pictures-that-grow-are-shown-at-one-size.md).
  The Way's maps 3 and 7 breathe their mist between two zooms every three
  seconds (260-290 %, 175-210 %); the console shows it still at the
  smallest.
* **The zoom's scale is smooth**: the veil is scaled as a tile that
  repeats, with LANCZOS, where RPG_RT repeats each pixel of the file —a
  mist at 250 % is made of blocks two and a half pixels wide—. At 2 bits
  the blocks would not be seen.

**A veil in BG3 that RM2k shows under half is pulled toward what is
under it**, since the same day: its colours go `2a·veil + (1 − 2a)·mean`
for RM2k's opacity `a`, the mean of its panorama's, so that halved with the
map it comes out as RM2k's blend on average —`pull_toward` in Wally's
`layers.rs`—. What is lost is the contrast of what is under it, at half
where RM2k keeps `1 − a`. On The Way's map 7, `cloudsky` at 30 % over its
panorama, measured over one screen against RM2k's blend at 15 bits: 0.67
levels of 31 off, where the veil at half as it is came 2.72 off —a mist
twice as thick— and added without halving 1.35, clipping over the bright
ground. A veil at half or over, and one in BG2, are drawn as they were.

What still does not take it, on The Way: map 3, a forest whose mode 1 takes
every layer —flattened, its trees put 3,453 pixels on the wrong side of the
hero, where 1,024 are the limit—, and maps 36 to 38, whose mist is shown
fixed to the map, which a veil is not, under two numbers that take turns
fading. Their drafts, and the measures of each map, are in the task
[`the-way-the-mist-pictures-are-not-drawn`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-way-the-mist-pictures-are-not-drawn.md).

### Over mode 1, by the project's choice

Since 2026-12-05, a veil's map with no panorama of its own that the
project lists in `[graphics] veil_over_mode1` goes in **mode 1** instead
of flattened: `UnderTheVeil::Mode1` in Wally's `request.rs`, in
the-advocate. BG1 the ground alone at 4 bits; BG2 the layer above at 4
bits, a background of its own, so the hero goes under roofs and trees to
the pixel; and BG3 the veil, as the map's mode-1 panorama at 2 bits. The
runtime blends it as a veil in BG3: BG3 alone on the main screen, the rest
on the subscreen, added and halved —and on the backdrop too, which as in
any mode-1 panorama carries the colour the veil draws most; with the math
off there it showed as an opaque grey along the veil's bands—. The VRAM
layout is [its own](../internals/vram.md#a-map-that-shows-its-panorama-uses-one-of-its-own).

It is not chosen by what each map loses but by the project, map by map:
the maps of one path should look alike (taro's). A listed map that cannot
go so stops the build saying why —no veil, a veil with holes, which BG3
behind everything cannot blend the other way round, or a ground past the
128 units the layout leaves it— rather than going flattened in silence.
Vampires Dawn lists Schauerwald, maps 8 and 10: see [its
decision](../ports/vampires-dawn/decisions/schauerwald-goes-over-mode-1.md).
What it loses, against flattened, besides what any veil loses:

* **The veil at 2 bits**: four colours a cell —three and the backdrop—,
  in four palettes; it bands where it is thick, without the 4-bit veil's
  soft gradient. On Schauerwald it is what is seen first. A project can
  trade the bands for a grain, `[graphics] veil_dither`: see [A veil at 2
  bits can be dithered](../optimizations/lossy/colours.md#a-veil-at-2-bits-can-be-dithered),
  which reaches the veil over a panorama of the map's own too.
* **The ground at 4 bits**: fifteen colours a cell; Schauerwald's screen
  shows about half the 15-bit colours it does flattened (map 8, 535 to
  294 in the open), which under the fog is hard to see.
* **The ground's room**: 128 units, so a map whose ground needs more
  —Vampires Dawn's 179, 322— cannot take it.

What it gains is the map's own layer above, drawn over the characters as
RM2k draws it. The prototype, the captures taro judged and the grey's
cause are in the task
[`a-veil-over-mode-1-the-layer-above-in-bg2`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-veil-over-mode-1-the-layer-above-in-bg2.md).

## Why

The two maps it was made for showed only the picture, still, where the town
or the dream were. taro chose this over leaving the picture out:

> Let's try (c)! The pictures look beautiful. It'll be hard, but it may be
> worth it, and it's a nice effect to support in general (clouds, smoke,
> fog, an "underwater effect", etc; all could be achieved with this
> feature).

The way to it, the original under Wine beside a mock-up, and its costs
measured before it was built, are in the task
[`vampires-dawn-tradan-is-hidden-under-its-clouds`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-tradan-is-hidden-under-its-clouds.md).

**Why BG2 alone on the main screen, and not the map**: with the map on the
main screen and the veil on the subscreen, the characters would be blended
only in sprite palettes 4 to 7, and the others would come out over the
veil. With the veil alone on the main screen everything under it is
blended; and where the map draws nothing the subscreen would show nothing,
which the hardware does not halve —the veil would come out whole—, so the
map is drawn over black.

**And why a veil with holes goes the other way round**: with the veil
alone on the main screen a hole shows the backdrop, black, and the map
under it only halved; there is no setting of the colour math that halves
on the veil's pixels and not on its holes. With the veil alone on the
subscreen its holes are nothing, and the hardware's rule of not halving
against nothing is what leaves the map whole there. What it costs is the
sprite palettes, above. taro chose the fading veil for the world's night
clouds in the task
[`vampires-dawn-the-world-goes-black-under-its-night-clouds`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-the-world-goes-black-under-its-night-clouds.md).

**Why the panorama's machinery**: a veil is a picture in BG2 that scrolls,
which is what a panorama in mode 3 already is —its layouts, its record, its
ring and its loading—; only where it is comes from the veil's `OP_VEIL`
and not from the camera.
