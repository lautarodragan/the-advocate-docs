# What pictures as sprites do not model

## What

The `ShowPicture` pictures that go in sprites —see
`runtime/picture_far.s` and `rm2k-snes/images/src/show_picture.rs` in the-advocate— do
not do everything they do in RM2k:

* **Transparency comes in three steps**: at 76 % or more it is not visible,
  from 25 % to 75 % it blends half and half with what is underneath —the
  console's color math, which blends at 50 % or adds, and nothing in
  between—, and below that it is opaque. The smoke on 207 (40 %) comes out
  at 50 %, and the shadow on 311 appears all at once halfway through its
  one-second fade, already at 50 %. While there is a blended one, the
  characters the map has in sprite palettes 4 and 5 are blended too, and so
  is the battle animation's box if it lands there: the hardware blends
  palettes 4 to 7 entirely. It is the `pic_blend` experiment, in
  `runtime/picture.s`, and it comes out with its commit.
  **The build lists them**, since 2026-12-19, in each cartridge's
  `degradations.json`: `picture-transparency-rounded`, each `ShowPicture`
  or end of a `MovePicture` at a transparency the console rounds, with what
  it draws instead; and `picture-fade-in-steps`, each `MovePicture` that
  changes the transparency over time, also between 0, 50 and 100, with the
  steps it goes through. The transparency a fade starts from is the last the
  same page gave that number; when the page does not say, or it depends on
  the way taken to the move, the entry says so, and it may be a move that
  changes nothing. A picture drawn as a band of BG2 has no half, and is
  listed at 50 % too. A big one fades for real and is not listed. See
  `transparencies.rs` in `rm2k-snes/events/`.
* **A half-transparent one that goes with the map is drawn behind the
  characters**, since 2026-12-20: the console never mixes an object with
  another, and in front of them it covered them where RM2k shows them
  through it, darkened. Whole is nearer than lost (taro's). One that goes
  with the screen stays in front. A shadow, which is not drawn but darkens
  what is under it, characters included, is declared by the game: see
  [What a shadow does not model](what-a-shadow-does-not-model.md).
* **`MovePicture` does not zoom**: it changes tone, transparency and
  place —since 2026-10-16; until then not the place, and until 2026-12-19
  not one back to the place of its `ShowPicture`—, each picture with its
  own ramp. One that asks for another zoom does not compile and is accepted
  without being done; but a picture that grows is shown, since 2026-12-11,
  at the size it is seen best at, and its moves keep it: see [Pictures that
  grow are shown at one size](pictures-that-grow-are-shown-at-one-size.md).
  One that goes with the screen but that the console puts with the map,
  because on a map RM2k never scrolls it is placed by the same variables as
  one with the map under its number —Desert Nightmare's hit dog, on map
  11—, goes with the map unscaled, since scaled to the console's screen it
  would land apart from that one, and moves as a screen picture does.
* **A move longer than 255 frames steps every second frame, past 510 every
  third**, and so on, up to every eighth: the ramp's arithmetic is a byte's.
  A card of credits that goes up for twenty seconds, Desert Nightmare's
  third, moves two lines every five frames, where the ones beside it, [big
  pictures](what-large-pictures-do-not-model.md), move one every two or
  three. It arrives up to seven frames early if its frames are not a multiple
  of its pace. One longer than 2,040 frames, thirty-four seconds, is not
  done, and the converter says so —`picture-move-not-done`—; only its wait
  is. Until 2026-12-23 no move past 510 was, and until 2026-12-19 none past
  255.
* **One that goes with the map moves by RPG Maker 2000's own rule**, since
  2026-12-18; until then it stayed where it was shown. See
  [below](#a-move-of-a-picture-that-goes-with-the-map): a game of a later
  engine, whose rule is another, would see its second moves, and those after
  the camera panned, land elsewhere. No port has one.
* **Sixteen numbers at a time on a map**, and what goes in is what the map's
  characters leave: the pictures share the sprite palettes they get from
  the top, and the 512 object tiles. A map whose pictures do not fit loses
  all of them, not the last one: Zounds' menu on map 136, two faces of 180x59
  and a bar as wide as the screen, needs 512 tiles. Until 2026-10-16 it was
  two at a time, one palette each. Since 2026-12-13, when the characters
  leave too few, a picture's palette can go in the free entries of one of
  theirs —see [CGRAM](../internals/cgram.md#the-small-pictures-take-sprite-palettes-from-the-top)—,
  but not a number the map tones or draws half transparent, nor beside a
  character that can be flashed. And since 2026-12-22 what is left is enough
  if it is one palette, and one more for each number the map tones: a map
  loses its pictures for want of palettes only when its characters leave
  none.
* **Pictures that share a palette have colours chosen for all of them**: as
  they are while they fit, and if not, fifteen over all of them, the ones
  that leave the least away from its own. The fewer palettes the map leaves,
  the further: see [CGRAM](../internals/cgram.md#the-small-pictures-take-sprite-palettes-from-the-top).
  A number the map tones does not share: the console tones a picture by
  toning its palette.
* **They count against the line's objects and slivers**: the console shows
  32 objects on a line and 34 slivers of eight pixels. A block of a picture
  with four of its sixteen cells drawn or fewer goes as 8x8 objects, and
  since 2026-10-20 so does one with up to eight in no more than two of its
  four rows —a frame's edges, a line of text—, unless they are two whole
  rows side by side; a 32x32 costs four slivers on each of its 32 lines,
  drawn or not. Pictures over many characters, or several wide ones on the
  same lines, can still lose some of their pieces: what a line holds is
  272 pixels of objects. Past the slivers what goes is what is **in front**:
  Desert Nightmare's last title leaves with six faint copies of itself, 17
  slivers each, and where more than two share a line it is the title that
  goes, or loses letters, and the copies behind it that stay (measured on
  2026-12-18). Zounds' skill screen goes in only without its
  selector's fill, which [its port leaves
  out](../ports/zounds/changes.md#the-skill-screens-selector-has-no-fill).
* **No rotation or waving, no saturation**, and nothing wider
  than 256 —nor taller than 128 if it is placed by a constant with the
  screen, which is then a big one; one placed by variables, or with the map,
  goes up to 256 tall since 2026-10-20—: those belong to the BG1 plane.
* **Fifteen colors**, those of one sprite palette: gradients get banded.
  The ones that show the least go, by their pixels and how far the nearest
  is. Until 2026-12-22 they were the fifteen most used, and what is small
  lost its hue: Ib's portraits their eyes', and a blue face of Vampires
  Dawn's came out red.
* **They go above the message window**: object priority 3, which is the one
  from before. In RM2k the window covers the pictures. But for one under a
  lower number than a picture drawn into its map, which goes at the
  characters' priority: see [Pictures drawn into the
  map](pictures-drawn-into-the-map.md). A window with its background masks
  them on its lines, so it covers them as in RM2k; under a message without
  it, since 2026-12-15, the objects on its lines go under its letters
  —priority 1 in mode 3, 2 in mode 1—, so a game's own box drawn as a
  picture has its text on it, as Zounds' notebook writes a note's
  description. An object on the window's edge goes under the map's layer
  above on its rows off it: `pic_under` in `runtime/picture_far.s`.
* **The ones tied to the screen are scaled to 256x224, the map's are not**:
  on the console the map is not shrunk, so a picture attached to it keeps
  its pixels and only its zoom is applied. Nor are a port's own pictures
  drawn for the console, which its project names in `[graphics]
  console_pictures`: see [A port edits its game in
  `data/`](../decisions/a-port-edits-its-game-in-data.md).
* **The screen shake** moves the map's pictures —`screen_x` is subtracted
  from them, as from the characters— but not the screen's.
* **A common event's pictures show only where their set fits beside the
  map**: a common event compiled without a map —automatic, parallel, or a
  body one of those calls— shows its small pictures from a table the
  cartridge shares, and their tiles go up past the loaded map's bank when
  one is shown, if the map leaves room for all that the common event and
  the bodies it calls show; the converter's log says on how many maps each
  one fits. One set at a time: showing another common event's takes
  down what the first had up. And they take their slots from the top, so a
  map that shows sixteen numbers between its own and theirs loses some.
  See [The common events' small pictures go up when
  shown](../internals/vram.md#the-common-events-small-pictures-go-up-when-shown).
* **A page that goes on after a `Teleport`** and shows a picture uses the
  table of the map it was compiled in: the destination's may be another.
  Measured over the game's maps: only one page does it, the one on 288, and
  its two pictures are large ones.

## A move of a picture that goes with the map

RPG Maker 2000's runtime does not take it to the move's place. It adds **the
move's place less the place of its `ShowPicture`** to where the picture was
going, and the picture keeps going with the map all along. Measured on
2026-12-18 under Wine, with an event that shows a square at x 100 and moves
it, and the square's x read off the captures:

| | the runtimes the games ship | the one of 2015 |
|---|--:|--:|
| shown at 100, moved to 200 | 200 | 200 |
| then to 150 | 250 | 150 |
| then to 150 again | 300 | 150 |
| shown at 100, the camera 48 further, moved to 200 | 152 | 200 |
| then to 200 again | 252 | 200 |
| moved to 200 and, halfway, to 200 again | 300 | not measured |
| moved to 200 and, halfway, to 100 | 200 | not measured |

The first column is the `RPG_RT.exe` of Desert Nightmare —The Longing
Ribbon's is the same file—, of The Way and of Sunset Over Imdahl; El
Dorado's agrees in what was asked of it. The one of 2015 goes to the place on
the screen as the screen is when the move runs. EasyRPG does that too for a
game it takes for a later one, and for one of these it does not move the
picture (`ignore_position`), which none of them does.

The console does the first column: `pic_move_with_map` in
`runtime/picture_far.s`, and the test game's `test_moves_with_the_map.py`. The
evidence is in the task
[`a-movepicture-does-not-move-a-picture-fixed-to-the-map`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-movepicture-does-not-move-a-picture-fixed-to-the-map.md).

## Measured

On the test game's `test_pictures.py`, on 2026-10-16: six pictures on the
meadow at once —three digits in one palette and one tile each, a panel, a
second digit over it and a bar—, two of them sliding in sixty frames at the
same time, and one toned without toning the others.

On the `release` cartridge, on 2026-10-01: the sign on 4, the one on 81, the
Fortitude's label on 95 and the shadow on 311 are drawn. The shadow lands in
the same place on the map as in RPG_RT under Wine: its box gives
(39,59)-(140,179) there and (40,60)-(138,178) here, in map pixels. The
`ABLrec` on 45 was not drawn because the map uses seven character palettes
and the battle animation's box the eighth; since 2026-12-13 it goes in the
free entries of one of the characters', untinted over the map's dark tint:
see [the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-picture-cannot-share-a-palette-with-the-map-s-characters.md).

On Zounds' `release`, on 2026-10-20, with the-advocate's branch
`carpintero-ce-pictures`: the record player's bar —common event 36— slides
down over the debug room and comes back after the debug screen. Nothing in
the game gives its item, so its pictures left the cartridge on 2026-12-18,
and the test game's `test_gallery.py` looks at a set that slides down and
comes back after the items screen. The permit fits on 53 of the
189 maps, the notes on 96, the record player on 128 and the music bar on
145; the pick-axe screen —400 tiles and seven palettes, most of the tiles
the 320x80 box under its messages— and the notebook —704 tiles— on none.

## When it stops being enough

When 207 gets into the cartridge —the smoke is the only translucent one
that is looked at up close— or a common event's screen that no map leaves
room for: Zounds' pick-axe and notebook, which would need the characters to
give up the plane while they are up. See [More pictures at
once](../research/2026-10-16-more-pictures-at-once.md).

## As an optimization

What it saves, and where it lives in the code: [Pictures in sprites: scaled, fifteen colours](../optimizations/lossy/pictures-and-animations.md#pictures-in-sprites-scaled-fifteen-colours), in Optimizations.
