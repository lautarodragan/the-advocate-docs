# A picture too wide for the objects is a band of BG2

## What

**A `ShowPicture` picture that takes more than 18 of a line's 34 slivers
is shown as a band of BG2**, when it can be, and not as objects. On the
lines it covers, HDMA points BG2 at rows 20 and up of the message window's
tilemap —past the message's two planes, as [ShowWindow](show-window.md)
does— and those rows carry the picture's cells; the objects of those lines
are left to the characters. The converter decides which pictures go, and
its log says where each one went: "a band of BG2, rows 8 to 12" or
"objects", with the slivers it takes.

A picture goes as a band only if all of this holds, and otherwise as
objects, as before:

- it takes **more than 18 slivers** at its widest line, cut as objects;
- it is a **screen picture placed by constants**, at zoom 100, and no
  `MovePicture` of its map moves it elsewhere or zooms it —one that
  changes its transparency or its tone does not count—;
- **no message runs while it is up**, in the list that shows it;
- it is **a map's own**, not a common event's;
- its map's BG2 is **the layer above**: no panorama of its own, no veil,
  no painting;
- it inks **twelve rows or fewer** of the screen's 8-pixel grid;
- and its game's window leaves **palette 0 its fifteen colours** —Vampires
  Dawn's, Zounds', Desert Nightmare's and Dooms 2's do; A Blurred Line's
  and The Book of Three's do not—: the band takes a background palette
  past the map's colours that the layer above's leave, or else palette 0.
  Whether the map leaves one free is known only once its colours are,
  after its pictures are cut, so without palette 0 to fall back on a band
  could find none, and the picture would be lost instead of cut.

## Why

The console draws 34 slivers on a line, and a 32x32 object costs four on
each of its lines, drawn or not. Vampires Dawn's place titles are 240x93
on the console, across the middle of the screen: the castle's took 32
slivers, and the hero and the two doors on its lines, 12, so the console
dropped a third of what was on those lines (2026-12-07, task
[`vampires-dawn-asgar-s-castle-title-picture-is-cut`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-asgar-s-castle-title-picture-is-cut.md)).
taro chose, among the options written there, a band of BG2 shared with
the message window's HDMA, and the converter routing each picture to
objects, the band or the big pictures' layer.

**18** leaves 16 slivers, four characters, on the picture's lines; past
it, fewer. Vampires Dawn's titles that the objects cut take 20 to 32, and
the shortest ones, which leave four, 12 to 17. The measure of every port,
picture by picture, is in the log of the task
[`a-picture-too-wide-for-the-objects-shows-as-a-band-of-bg2`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-picture-too-wide-for-the-objects-shows-as-a-band-of-bg2.md).

**The cells are the map's sprite tiles**, cut on the screen's grid: BG2
reaches them past its base, which wraps at 32K words. So the band costs
no VRAM the objects did not —fewer tiles, often: a sparse title as 8x8
cells takes fewer than its 32x32 blocks— and no layout changes. Its
tilemap rows are the window's past the message's two planes, which a
message does not write.

**Placed by constants and never moved** because the band does not move:
its rows are fixed to the screen's. **No message in its own list while it
is up** because the converter cannot tell where that box goes against the
band's lines: Zounds' signs are read under a message, and stay objects.

**A box beside the band does not take it off**: Vampires Dawn's titles
fade in from a parallel event while whoever arrives is talking, so with
the message winning the castle's title, which the objects cut, did not
show at all. The window's tables are cut around the band instead.

## How it applies

- **The layer above stays beside the picture with the camera at rest**:
  the band's rows are the layer's own, read from VRAM, with the inked
  cells over them. While the camera moves, or off the 8-pixel grid, they
  are the cells alone, and the layer above is lost on the band's lines
  until it rests.
- **A message's box and the band share the screen** when the band's
  lines are all above or all below the window's —the window's HDMA tables
  carry it— and its palette is its own, or is 0, the window's, with
  fifteen lines between the two, and above and below the band: HDMA
  channel 5 writes the band's colours into palette 0 on the fifteen lines
  above it and the window's back on the fifteen below, a colour a line,
  as a face's go into palette 1 (since 2026-12-09: Vampires Dawn's
  Klennar fades its title in under Valnar's first box, and with the box
  winning it showed for the end of its fade out alone). All of them the
  HDMA's, on every frame: the first version wrote one side from the
  vblank, and a vblank that ran out —a tint fade's, a box's opening—
  drew one in the other's colours. Never in palette 1, which a face
  writes on the window's lines. Otherwise **the message wins**: while it
  is composed or up the band is off, and palette 0 the window's again; it
  comes back when it closes. A choice and a big picture always win.
- **Its rows are made one at a time** and go up one per vblank, since the
  line being typed holds the message's buffer: made again while it shows
  —the camera started or stopped— they change one by one over a few
  frames.
- **The transparency is a cut**, for now: the band shows from the objects'
  half step down —under 76— and is hidden above it, with no half step.
  Which fade it gets —a glow from black, a 50% step, mosaic, a cut— is
  taro's, asked in the task.
- **One band at a time**: the last picture shown with one takes it.
- **A game with `ShowWindow` gets no band**: both take the same rows of
  the window's tilemap, and the build refuses the two together.
- **What the common events do to a band's picture is not looked at**: a
  `MovePicture` of theirs leaves it where it is.

The runtime is `runtime/band.s`, in the-advocate; the routing,
`BAND_SLIVERS`, `Bands` and `band_words` in `pictures.rs` of
rm2k-snes-convert; the entry, `picture_tables` in rm2k-snes-mapdata. Where
it lives in VRAM and CGRAM is in [VRAM](../internals/vram.md) and
[CGRAM](../internals/cgram.md).
