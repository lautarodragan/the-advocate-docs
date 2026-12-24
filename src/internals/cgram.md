# The converter decides the CGRAM split

The 256 CGRAM entries are cut in half: the upper half belongs to the
sprites. The lower half is shared by the background, which is 8-bit and
addresses CGRAM directly, and the layer above, which is 4-bit and
therefore counts its index inside a 16-color palette.

A fixed cut doesn't work: with two palettes nailed down for the layer
above, the maps whose layer above asks for three or more fall out, and they
are several dozen, the first three of the game among them. And there is a
cause that **no split fixes**: a lone 17-color tile doesn't fit in a
15-color palette no matter how many there are, and that is fixed by merging
colors: `adeleine.reduce_colors` (see [When a game doesn't
fit](../optimizations/lossy.md)).

So the converter decides the cut map by map, and **the background gets
first pick**: it keeps the palettes it needs for the colors it really uses,
and the layer above takes whatever is left —up to what it asks for, never
more— and merges if that isn't enough. It goes in that order because there
are 300 maps whose layer above asks for one or two palettes against a
handful that would ask for seven: serving the layer above first would take
colors from the background in all of them so that a few wouldn't merge.

The converter's report says it map by map: how many colors the background
kept out of how many there were, how many palettes the layer above took,
starting from which, and how many colors it had to merge.

Converting both layers together is not a convenience: neither one can
decide the cut on its own, so `convert_with`, in `rm2k-snes/wally/src/background/layers.rs`
in the-advocate, is the only place where it is written. Before, each caller converted one and then the other, and
whether the three copies of the order matched was a matter of luck —exactly
the kind of error that had already loosened the comparison once.

## The black where the map draws nothing has an entry of its own

Where no tile draws, RM2k shows the screen it draws on: its clear colour,
black. Its tint goes over what is drawn and never reaches it, so a
`TintScreen` that raises a channel past 100 lifts a black the ChipSet
draws and leaves that one black. Since 2026-12-17 the 8-bit background
keeps the two apart: the clear colour goes in **the background's first
entry**, marked with bit 15 of its word, which CGRAM does not use, and
after every tint `nothing_untinted` puts that entry of `cgram_shadow` back
to black —or to what the sandstorm's overlay adds, which covers the whole
screen—.

It is not the backdrop, entry 0, which no tint reaches either, for two
reasons. What blends with the map —a translucent character, a veil, whose
map is drawn over it— needs it opaque: where the subscreen draws nothing,
the console adds without halving. And a `FlashScreen` does reach the clear
colour in RM2k, a rectangle over the finished screen; the flash here goes
over the map's entries.

It costs an entry only on a map that draws a black of its own too. If such
a map has every entry taken, the two blacks share one and a brightening
tint lifts both, rather than take a colour from the map under every tint.
And a background in 4 bits —a map in mode 1— has no such entry: its black
is in each palette that draws it, and takes the tint. See `Clear` in
Wally's `background/layers.rs` and `runtime/tint_nothing.s`, in
the-advocate.

## A ground at 4 bits splits the seven palettes with the layer above

Since 2026-12-21, a map with nothing on a third layer whose ground goes at
4 bits —see [the VRAM
split](vram.md#a-ground-that-does-not-fit-at-8-bits-goes-at-4)— has the
seven palettes after the window's for its ground and its layer above, from
palette 1: there is no panorama to take it, and a face still borrows it on
the window's lines, where the ground is not seen. The ground does not
choose first here, since with palettes of fifteen it nearly always has
colours to lose: from six for it, the layer above gets one more as long as
that brings what the player sees —the layer above over the ground— nearer
the game's drawing. Both are reduced by the distance in CIE Lab, where the
8-bit split goes by luma. Its black is in the palettes that draw it, as any
background's at 4 bits. See `best_split` in Wally's `background/mode1.rs`,
in the-advocate.

## A message's face borrows palette 1 on the window's lines

Since 2026-10-15, a box's face —`ChangeFaceGraphic`'s— takes **no entry
from any map**. The message window is palette 0 and every other entry below
128 is the map's, so the face's fifteen colours go in **palette 1, entries
17 to 31, only while the window's lines are drawn**: HDMA channel 5 writes
them on the window's first fifteen lines, one colour a line, before the face
starts on line 16, and writes the map's own back —from `cgram_shadow`,
tinted as they are on screen, or from the big picture's colours while one
is up— on the fifteen lines after the face ends on
63. Over a window with its background no pixel of the map is on those lines,
so the swap shows nowhere; and a box with a face always has its background,
even if `MessageOptions` asked for none, because without it the map took
the face's colours across the screen —see [What faces do not
model](../divergences/what-faces-do-not-model.md)—. The channel runs
in indirect mode: its tables are in ROM, one per window position, and what
the main loop fills between two of the box's first vblanks, while no
window is up and the channel is off —or, in a window kept up with another
face, once its lines are blank and no cell says palette 1, so the old
colours still being written show nowhere—, is the 120 bytes of colours they
point at, in far RAM —`runtime/message_face.s`; a table with
the colours inline would have been 166, and A Blurred Line's release
cartridge had 12 to spare before the pool grew—; the
channel is one the map leaves free —the battle's shake uses it, with no
window up, and 7 is `vram_drain`'s general DMA every vblank, which the
battle does not run: its faces take it—. One colour a
line is what commercial games wrote to CGRAM in the horizontal blank; what
the console can take was measured in section 2 of [The windows, made
cheaper](../research/2026-10-11-the-windows-made-cheaper.md).

**In a cartridge whose game frames its messages with pictures, the palette
is each map's own**, since 2026-12-22. Beside such a frame, narrower than the
screen, the map does show on the window's lines, and with entries 17 to 31
borrowed on every map Ib's corridors came out striped in the face's colours
on both sides of it. So there the converter names, map by map, the
background palette fewest of its pixels are drawn with —`face_palette.rs` in
`rm2k-snes-mapdata`, never one a band of BG2 or the text's copies of the
layer above write—, a byte a map in `face_palettes`, which the runtime reads
for the colours and for the cells. On most maps it is one nothing is drawn
with; the build's log says the maps where it is not, and how many pixels.
Every other cartridge keeps palette 1 and carries neither the table nor the
code.

**The channel goes on only with a whole line of the vblank left**
—`hdma_on`, in `runtime/vblank.s`—. The console sets the channels up at the
top of the frame; one turned on an instant later runs that frame from where
its table ended in the one before, and what it finds there goes to CGRAM as
colours, for good if they are the map's. Asking whether the vblank still
lasts and then writing is not enough: it can end in between, and it did, on
[the first map of a game being
measured](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-purple-specks-on-the-first-map.md).

### And in battle, from the first battler's

A battle's box has its face in **object palette 0**, entries 129 to 143,
which are the first battler's: no entry is free in battle —the text has 0 to
31, the backdrop 32 to 127, the battlers 128 to 239 and the windows the
rest—, but on the lines under the scene nothing uses the backdrop's nor the
battlers'. So the same swap, on channel 7: one colour a line on the first
fifteen lines of the band, from under the scene's last to before the face's
first, and the battler's back on the fifteen after the face. What it puts
back is a copy `ba_tone_upload` renews in the vblank that uploads the
scene's palette, so a flash or a tint under a message reaches it. It is put
back by the HDMA and not in the vblank because the battle's loop takes more
than a frame while it flashes seven battlers, and a vblank it missed would
have left a frame of the battler in the face's colours. See
`runtime/battle_face.s`.

## The menu's faces take a BG2 palette each

The pause menu, the actor choice and the slot screen draw on BG2 at 4bpp
with eight palettes of their own: 0 is the text's and 1 the menu's
disabled commands'. Each face shown takes one more, uploaded with its
tiles when the screen opens —see [the faces' slots](vram.md#the-menus-and-the-slot-screens-faces-go-up-when-shown)—:
the menu's four rows 2 to 5, and the slot screen's faces 2 to 7 and then
1, which it does not otherwise use. The pause menu's bars take 6, since
2026-12-22 —see [the lines of a row](the-pause-menu.md#the-lines-of-a-row)—. So no face borrows another's palette
any more; until 2026-12-14 the bank carried a palette per face, and a
seventh face was drawn with the nearest of the others'.

## A band takes a background palette while it shows

Since 2026-12-08, a small picture shown as [a band of
BG2](../decisions/a-picture-too-wide-for-the-objects-is-a-band-of-bg2.md)
takes **no sprite palette**: its fifteen colours go in a background
palette, which the converter chooses per map —the first one past the
map's colours, if the layer above's palettes leave it, or else palette
0, the window's, but only in a game whose window leaves it all fifteen
entries, `CGRAM_BASE` at 16, as Vampires Dawn's—. A game whose window
does not leave palette 0 whole gets no band: its wide pictures stay
objects. The colours are written in
every vblank the band shows: the tint uploads the map's palettes from
`cgram_shadow`, which does not have them, and the band is not tinted, as
RM2k leaves pictures out of the screen's tone. A band in a free palette
from 2 up can stay beside a message's box —palette 1 a face writes on the
window's lines—. **A band in palette 0 shares it with the box by lines**:
HDMA channel 5 writes the band's colours into palette 0 on the fifteen
lines above the band, a colour a line, and the window's back on the
fifteen below it —with the box's ink, which a colour typed put in the
window's last entry—, so palette 0 is the window's everywhere but on the
band's lines; and the face's palette if the box has one, the face's own
entries in the same table. While the band has the channel nothing else
points it: the face's own table waits until the band gives it back, or
a vblank that runs into the screen leaves the HDMA to read its address
from the halves of two. Every one of those colours is the HDMA's,
written on every frame at its lines: a colour written from the vblank is
lost when the vblank runs out, which a tint fade's halves do. The channel
runs while the band is up, with a box or not, so that a box that opens
finds its colours already written. It needs fifteen lines above the band
and below it, and fifteen between the band and the box: a box closer
than that takes palette 0 back and the band goes. When it goes, palette
0 gets the System's colours back, from entry 1 as `ChangeSystemGraphics`
writes them, and the box's ink over them if a box is up; with no box,
the ink is written again by the next box that types a colour. See `band_words` in rm2k-snes-convert's
`pictures.rs` and `runtime/band.s`, in the-advocate.

## A box's colour takes the window's last entry

Since 2026-10-20, in a game whose message boxes type a colour other than
0 —`\c[n]`—, the window's last entry is **the box's ink**: the first such
colour a box types writes its one shade there in the next vblank —the mean
of the System's colour block, row by row, weighted by how many of the
font's pixels each row has— and its letters are recoloured to it as they
are composed. The window gives up one of its own colours for it, so the
entries it takes, and with them every map's background, stay where they
were: the converter asks the screens for the window with `--text-inks`,
and Adeleine merges whichever of the window's colours costs least. With
more than one, `[text] inks`, the second colour's is the entry before the
last, and so on. The ink is not in `cgram_shadow`, so the tint leaves it alone, as it does the
rest of the window; a map's load or a `ChangeSystemGraphics` writes the
window's palette again and zeroes it, and the next coloured box writes it
back. What it does not model is in [What message escapes do not
model](../divergences/what-message-escapes-do-not-model.md#the-colour).
See `inks` in rm2k-snes-screens' `message_window.rs` and `colour` in
`runtime/message_pace.s`, in the-advocate.

## A message without its background puts the text in the layer's palettes

Since 2026-11-14, in a game with a `MessageOptions` without the background
and whose boxes type no colour —or whose project asks for it, `[graphics]
layer_under_coloured_text`—, a window without its background carries
the map's layer above on its lines, and its cells with letters are drawn
in a palette of the layer's —see [The layer above,
carried](../divergences/the-window-without-a-background-does-not-cover-the-characters.md#the-layer-above-carried)—.
So the text's colours —the glyph's rows' and the shadow's, and in a game
with coloured text its ink and the other entries a colour's rows take, at
the window's own entries— have to be in that palette at the same entries, and
in entries no pixel of the layer uses. The converter arranges each map's,
in this order: the layer's colours moved off those entries if its palettes
have room; or **copies** of the layer's palettes right under them, in BG
palettes the background does not reach, used only by the cells with
letters; or, if they are near enough, the layer's least visible colours
merged until its palettes have room. Otherwise the letters stay in the
window's palette, over nothing, and only the cells without them carry the
layer. Each map's choice is a byte of `layer_texts`, and the
converter's log says which maps merge and how many colours. See
`layer_text` in rm2k-snes-mapdata and `runtime/message_layer.s`, in
the-advocate.

The text's entries are written after every tint, in `cgram_shadow`, with
the window's colours untinted —`layer_text_tint`—, and the copies are
uploaded with the layer's from there, never from the flash's `pal_buf`:
the letters are neither toned nor flashed, as RM2k leaves the window out
of both.

## The small pictures take sprite palettes from the top

A `ShowPicture` picture that goes in sprites draws with a whole sprite
palette, counted **from the top** —7, then 6—: the map's characters take
theirs from the bottom, and 4 to 7 are the ones the console's colour math
can blend, which is what a half-transparent picture uses. How many the map
leaves is Wally's, which leaves the pictures out as a whole when they do not
fit even in the fewest they can be drawn in.

The hero's feet in a bush use one of 4 to 7 too, from the bottom, while
nothing else does: on a map whose characters fit in 0 to 3, with no picture
up and no battle animation, the first of 4 to 7 that the timer, the rain
and the window's objects do not take gets a copy of the hero's palette in
each vblank —from `cgram_shadow`, or from `pal_buf` under a flash—, and
the hero's lower tile rows go again in it. See [What a bush does not
model](../divergences/what-a-bush-does-not-model.md) and `bush_blend` in
`runtime/terrain_steps.s`, in the-advocate.

Since 2026-12-13 **a map whose translucent events move takes 4 to 7 for
them**: the converter leaves those unbaked, Wally gives them palettes no
opaque character shares, joins the opaque ones' down to four —the pair
that loses least, each join in the log— and deals them so: the opaque
ones from 0, empty ones up to 3, and the translucent ones from 4. The
timer, the rain and the sand go in 0 to 3 there, lent one if none has
room, and the battle animation's box after the translucent ones. The
map's byte of `mixed_table` turns on the same colour math a
half-transparent picture uses while no picture is up and no battle
animation is drawn —`mixed_blend` in `runtime/terrain_steps.s`—. See
[Translucent events end up
opaque](../divergences/translucent-events-end-up-opaque.md#the-ones-that-move-are-mixed-by-the-console)
and `fit_mixed` in `rm2k-snes/wally/src/sprites/split.rs`, in the-advocate.

Since 2026-10-16 **the pictures of a map share palettes**: each picture's
entry in the map's table says which, and the colours go in the cartridge
once per palette. How many there are for them is known only with the map's
characters placed, so since 2026-12-22 the converter asks Wally with **every
way of drawing them**, from the most palettes to the fewest
(`rm2k-snes/images/src/together.rs`):

* the first, each picture in its own fifteen colours, two in one palette only
  if their colours fit in it as they are;
* and then a palette fewer each time, down to one, with the colours chosen
  over all the pictures together: Adeleine groups them and chooses each
  group's fifteen, out of the ones its pictures keep by themselves, as it
  does a map's tiles (`reduce_drawings`), so that the least lands away from
  the file's colours, measured in CIE Lab.

Wally takes the first that goes in (`picture_way` in
`rm2k-snes/wally/src/map.rs`): the first of all; that one with some palettes
in a character's, below, which loses no colour; the others, from the most
palettes on; and those with some in a character's. It first tries to leave
whole the palettes that something else would not be drawn without —the inn's
gold window, a set of the common events' pictures that goes up beside the
map (`palettes_kept`)—. A map whose pictures are not in the first way says so
in `degradations.json`, `pictures-share-colors`.

There is no tolerance in it: until that day a picture went down to its
fifteen by itself, one went in a palette without room if its colours were
within two steps of 31 of one there, and a map without a palette for each
that did not share drew none.

**A number the
map tones** —a `ShowPicture` or `MovePicture` with a tone other than the
neutral, as the event compiler's scan writes it down— shares only with
itself, since the console tones a picture by toning its fifteen entries in
`cgram_shadow`, and the vblank uploads the palettes a picture or a ramp left
waiting. See `ways` in `rm2k-snes/convert/src/pictures.rs` and
`pic_palette` in `runtime/picture.s`, in the-advocate. Until that day each
of the two slots the console had took a palette of its own, 7 and 6.

Since 2026-12-13 **a picture's palette can go into a character's** when the
characters and the battle animation's box leave the pictures too few whole
ones: its colours as they are, in **the entries that palette leaves free**
—never in one a character uses, even of the same colour—, so its cells'
indices move to those entries and the picture's entry says that palette,
counted from the top too, with `PIC_LENT`. It goes only where nothing else
would touch it: not a number the map tones or draws half transparent —the
colour math blends only 4 to 7, and a character's may be lower—, nor a
palette a tile of it shares with another, nor the leaders' palettes, nor
one a `FlashSprite` or a battle animation can flash. Its colours are in the
map's palette in the cartridge, so the map's load uploads them; showing it
writes no palette; and since the screen's tint runs over the characters'
palettes and RM2k 2000 does not tone a picture with the screen,
`pic_lent_raw` writes those entries back untinted into `cgram_shadow` at
the end of every tint, from a per-map mask, as `upload_timer_pal` does the
timer's digits. A `FlashScreen` builds on the shadow, so it flashes them,
as RM2k flashes a picture. One character's palette per map; see
`lend_pictures` in Wally's `sprites/extras.rs`, `lend_of` in
`rm2k-snes/convert/src/pictures.rs` and `pic_lent_raw` in
`runtime/picture_far.s`, in the-advocate. A Blurred Line's "REC" on map
45, over a dark tint, was the first.

**A common event's small pictures** —see [The common events' small
pictures go up when
shown](vram.md#the-common-events-small-pictures-go-up-when-shown)— take
theirs under the map's pictures' and the message arrow's, also from the
top, when they are shown: their entries count them from their set's first,
and the console adds the map's. A set whose palettes the map's characters
and pictures do not leave is not shown on that map. One the project puts
first, `[graphics] hud`, goes before the arrow, and two characters share a
palette to leave it one.

A map with a shadow —see [What a shadow does not
model](../divergences/what-a-shadow-does-not-model.md)— **deals its
characters from 4**, since 2026-12-20: the colour math the shadow darkens
with reaches only 4 to 7. If they fit in four and the map draws no
picture as objects nor the inn's gold window, Wally moves them there whole
—`deal_high`—, and the timer, the rain and the battle animation's box go
in 0 to 3, which the shadow does not darken. A shadow takes no palette.

## The message arrow takes the palette under the pictures'

Since 2026-10-18 a window without its background draws its arrow as two
objects —see [The window without a background does not cover the
characters](../divergences/the-window-without-a-background-does-not-cover-the-characters.md#the-arrow-as-objects)—,
in **the top sprite palette the pictures leave**, if it is above the
characters' and the battle animation's box: 7 in a map without pictures.
The console copies the window's colours into it, entries 1 up, when the
window appears, so the arrow's tiles are the window's own; and nobody tints
it, because the tint and the flash upload the map's sprite palettes only
—`M_SPRITE_CGRAM` entries from 128—, the same as RM2k leaves the window out
of the screen's tone. A map with the eight taken keeps the arrow in the
window's cells. See `arrow_obj` in rm2k-snes-mapdata.

An inn's gold window goes in the same palette, since 2026-10-19, and fills
its fifteen entries: the window's own from entry 1, as the arrow's, and
after them the colours the window does not have —the gold term's, in text
colour 1—, the most used first; one that does not fit is drawn with the
nearest. See `gold` in rm2k-snes-screens' `message_window.rs`.
