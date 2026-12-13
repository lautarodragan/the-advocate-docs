# Translucent events end up opaque

## What

RM2k's "Trans" draws the event at 160 out of 255 over whatever is behind it.
Here that blend is computed at conversion time and is **baked** into the
graphic, which is exact in a still picture and opaque in motion. Why it can
be done is in
[Translucent events are baked](../optimizations/lossy/events.md#translucent-events-are-baked).

What is lost:

* **Nobody shows through from behind**, neither the hero nor another event.
* **Two events with the same CharSet over different backgrounds are two
  graphics**, and therefore two palettes. Where that would leave a
  character drawn with someone else's palette, the ones that are only a
  drawing standing still —a window's light, a torch's glow: one page, no
  command, nothing that moves or names them— **share palettes among
  themselves first**, and lose the colours: a colour off in a beam of light
  shows less than a character in another one's colours, since the carpet
  under the light is already not the carpet. taro's, on 2026-12-08, after
  Vampires Dawn drew Asgar in a zombie's greens on Inneres Schloß, whose
  ten window lights took four palettes —
  [the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-asgar-turns-green-beside-a-zombie.md)—.
  The converter's log says each such join, with the colours and the
  pixels it cost.

## The ones that move are mixed by the console

Since 2026-12-13, **a translucent event whose bake would go wrong is not
baked**: one that walks —a move type that walks, or a route that steps or
jumps—, one a page of its map moves —a `MoveEvent` that steps or jumps, a
`SetEventLocation`, a `SwapEventLocations`—, or one over an animated tile of
the lower layer, in its cell or the one above. Its graphic goes as it is
into a sprite palette of 4 to 7, every other character of the map into 0
to 3, and the map turns on the console's colour math, the same a
half-transparent picture uses, so it is mixed with what is under it
wherever it walks. A still one over a still floor stays baked, which is
exact and costs no palette of 4 to 7 —unless it draws only what a mixed one
of its map draws: then it is mixed too, in that one's palette, rather than
take another of 0 to 3 for the same drawing—; a still one over an animated tile
that is only a drawing is painted into the background, blended into every
drawing of the tile's animation. Vampires Dawn's Klennar, map 6, whose
ghost walks toward the hero, was the case —taro's report, and
[the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/translucent-events-that-move-are-baked-opaque.md),
with the measurement over the ten ports that chose this—. See `colour_math`
in rm2k-snes-convert, `fit_mixed` in Wally's split and `mixed_blend` in
`runtime/terrain_steps.s`, in the-advocate.

What it does not do, against RM2k:

* **It mixes at half, not at 160 out of 255**: the console adds the two and
  halves, or adds; nothing in between. The event is a little fainter than
  in RM2k.
* **Only the map's two layers show through**: the hero or an event behind
  it is hidden by it, as baked. The console mixes an object with the
  layers, never with another object.
* **The opaque characters fit in four palettes**: where they took more,
  the pair of their palettes that loses least becomes one until they fit,
  the way the converter joins them when a map runs short, and its log
  says each join, the colours lost and the pixels drawn in another colour.
  taro chose it so on 2026-12-13, over keeping those maps baked.
* **While a picture is up it is drawn opaque**: a picture's objects are in
  4 to 7 too, and the math would mix an opaque one. A half-transparent
  picture turns the math on itself, and then both are mixed. Also opaque
  while a battle animation is drawn, whose box may take a palette of 4
  to 7.
* **The timer, the rain and the sand stay out of 4 to 7** on such a map,
  and are lent one of 0 to 3 when none has room. The hero's feet in a bush
  are not drawn half there: see [What a bush does not
  model](what-a-bush-does-not-model.md).
* **A map with a veil keeps the veil**, which holds the colour math, and
  its translucent events baked: Vampires Dawn's 62 and 456, under the
  "cloudsky" clouds. Only a map without a panorama of its own: on one
  with it the veil is most often left out —Sunset Over Imdahl's 13 and its
  "WinterMist"—, and where it is drawn the veil takes the math while it is
  up, and the events are drawn opaque meanwhile.
* **A route's transparency still goes all or nothing** —see [A route's
  transparency is all or nothing](a-routes-transparency-is-all-or-nothing.md)—:
  a route that makes one opaque leaves it mixed while it shows.
* **A `MoveEvent` from a common event does not count**: it names an event by
  number on whatever map calls it, and those stay baked. Nor does an event
  that walks behind a still one, which the colour math would not show
  through either.
* If the opaque side cannot be brought to four —its palettes are the
  leaders', or baked into the background—, the map's translucent events
  that move are drawn opaque, and the log says so in a WARNING.

Which maps take it is said by the converter's log, a line per map with
the graphics it mixes and the palette each took.

## Measured

On 2026-09-12, over the 39 bakeable pages of the 35 maps with translucent
events of A Blurred Line:

* four overlap another event's sprite —maps 74, 152 and 305—, and there the
  blend is against the floor and not against the neighbor;
* two are over water —the save points on maps 59 and 178—, which inside the
  sprite's 24x32 cell stays still;
* only three maps change palettes and **none fails**: 9 goes from seven to
  eight, 117 from six to seven, and 37 adds a graphic with someone else's
  palette.

That measurement missed that a `MoveEvent` steps some of them: on 305 both
of its translucent events, on 117 Emily. Those are mixed since 2026-12-13.

## How it looks today

A fire over a barrel or a save point look the same as in RM2k. The
translucent Kersh on map 305, which overlaps a Guard, covers him.

## As an optimization

What it saves, and where it lives in the code: [Translucent events are baked](../optimizations/lossy/events.md#translucent-events-are-baked), in Optimizations.
