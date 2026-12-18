# Ib's menu of pictures

> **Snapshot from 2026-12-18**, at the-advocate `79600fe2` and the ports
> `389345e7`. By Cardón, for
> [`ib-its-menu-is-pictures-and-is-not-drawn`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-its-menu-is-pictures-and-is-not-drawn.md).
> Nothing of what is proposed was built: the tiles and the colours come
> from the converter's own conversion of a big picture, run by a throwaway
> test over the menu composed by hand. How, at the end.

[Ib](../ports/ib/README.md) turns RM2k's menu off and draws its own when
cancel is pressed: a screen-wide backdrop and, over it, the character, the
rose with its petals counted and a picture for each item held. On the
console cancel was an invisible pause. The question: which of it fits, and
what it would take. [Room for a menu of
pictures](2026-12-11-room-for-a-menu-of-pictures.md) asked the same for The
Way's menu, five labels over the map; this one covers the map whole, which
changes the answer.

## Summary

* **Mary's was two pictures that never change**, so it went in the same
  day, as one, in the port's data.
* **Ib's and Garry's are a backdrop and a portrait that never change and
  five pieces that do**: 43 items under four numbers and 15 roses under
  one. Nothing the tools do today draws them: the background layer holds
  one picture, and the items alone are 2,996 and 643 tiles of objects.
* **Drawing only what fits would say something false**: the backdrop and
  the portrait, headed "Item" over an empty list, tell the player she
  carries nothing. The items are what the menu is for, so it is all or
  none.
* **It fits whole in the background layer, if a piece can go up apart from
  its backdrop**: 427 tiles at most the backdrop with the portrait, 76 at
  most an item, 21 a rose: 752 of the 1,024 a tilemap names, the worst of
  each. And seven palettes: two for the backdrop and the portrait, one for
  each piece up.
* **The map being still costs nothing and gives everything**: a big picture
  already takes the map's VRAM, hides its characters and reloads it all when
  it goes, so nothing has to be lent nor given back, which was the whole
  cost for The Way.
* **Recommendation**: build that, a big picture with pieces over it, as a
  rule of the converter's and one opcode. Task:
  [`ib-a-big-picture-with-pieces-over-it`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ib-a-big-picture-with-pieces-over-it.md).

## The pieces

Common events 8 (Ib), 12 (Garry) and 21 (Mary) are parallel: they wait for
cancel and show; 9, 13 and 22 are automatic, wait for a key and erase
everything. Every picture is shown at a constant place, with the screen, at
its size, opaque, untoned, and never moved.

| Piece | Number | Ib | Garry | Mary | Today |
|---|--:|---|---|---|---|
| backdrop, 320x240 | 12 | `menu_01` | `menu_01` | `menu_mary`, with the list drawn in it | Mary's, drawn |
| portrait | 13 | `menu_ib01`, 117x203 | `menu_garry01`, 117x203 | `menu_mary_01`, 89x203; later one of two whole screens instead | Mary's, drawn |
| rose, 30x40 | 18 | 5, by petals, or none | 10 | — | not drawn |
| items, 150x40 | 14 to 17 | 37, two under 14 and 15, 26 under 16 and 18 under 17 | 6 | — | not drawn |

The combinations cannot be drawn beforehand: Garry's are 36 sets of items
by 11 roses, past the 255 big pictures a cartridge names, and Ib's far more.

## What fits

On the console's 256x224, scaled as every big picture is —four fifths
across, fourteen fifteenths down—, the rows of items fall 40 pixels apart:
**five rows of cells each, with none shared**, once each is moved down two
pixels or so to the grid. The rose's cells touch nobody's. The text, 8
pixels tall in the file, is still read.

| | Tiles | Palettes |
|---|--:|--:|
| backdrop and Ib | 378 | 2 |
| backdrop and Garry | 427 | 2 |
| an item, over the backdrop's cells under it | 55 to 76, 64 the middle one | 1 |
| a rose, the same | 18 to 21 | 1 |
| the larger backdrop, four of the largest item, the largest rose | 752 | 7 |

With the backdrop at three palettes or at seven its tiles are some five
more or less: what two cost is colours, and it is seen in Garry's hair,
which goes in patches. Seven palettes are all the layer has.

The ROM: an item is some 2.2 KB with its colours and its cells, so the 43,
the 15 roses and the two backdrops are about 140 KB, some two banks and a
half of the 47 the cartridge has free.

## The options

### 1. Pieces over a big picture, in its own layer

The converter sees a common event that shows a number opaque over the whole
screen and, with it, others at one constant place each, untoned, unmoved,
and erased with the first. The ones a number shows alone —the portrait— are
drawn into the first when the cartridge is built. The rest are **pieces**:
each its tiles, its palette and the cells it covers, drawn over what the
backdrop has there. Showing the backdrop loads it as today, in as many
palettes as the pieces leave; showing a piece sends its tiles past the
backdrop's, to the room its number has, its palette to its number's, and
its cells to the tilemap, in the black the backdrop went up in.

* **What it costs**: the rule and its data in the converter, an opcode, and
  a routine beside `big_load` that is a few DMAs: the tiles, the
  colours, and a row of the tilemap for each of the piece's. No RAM but, perhaps, a
  byte; nothing to restore when it closes.
* **Where it breaks**: two pieces whose cells meet after moving each to the
  grid, more than six numbers of pieces, or a piece erased on its own while
  the backdrop stays —its cells would need the backdrop's back, which is
  another DMA—. Ib does none.
* **What else it would draw**: The Way's screens, a background under 8 and a
  panel under 9, are two big pictures up together; with the panel a piece
  they fit if their tiles do, which was not counted.

### 2. The pieces in the sprites

The backdrop in 512 tiles or fewer leaves the sprites alone and keeps them
over it, which the runtime does already, and the menu's 325 tiles of pieces at most
fit in the 512 an object names, with the map's bank taken: it comes back
with the map anyway. The backdrop keeps its seven palettes, and Garry his
hair.

* **What it costs**: more than the first. A common event's small pictures
  go up a whole set at a time beside the map's bank; here each number would
  need a room of its own, the bank lent, and the pieces scaled, which small
  pictures are not: at their size they run past the screen's right edge.

### 3. The items as windows

With what exists: the backdrop, the portrait and the rose drawn together
beforehand, a big picture for each number of petals —16—, and the items as
[`ShowWindow`](../decisions/show-window.md)s in the System's font.

* **Where it breaks**: the windows up together have 239 text tiles, and
  four items of three lines ask for some 330. The names alone fit. The
  items' pictures, their frames and their descriptions go: four names.

### 4. Nothing

Cancel stays an invisible pause with Ib and Garry, and there is no other
place in the game that lists the items.

## How it was measured

* **The menu's pages** read from the port's `data/db/commonevents.json`.
* **The compositions**: the backdrop with each portrait, scaled to the
  console's screen; each item and each rose scaled the same, pasted on it at
  its place on the grid, and cut to the cells it covers.
* **Tiles and colours**: each one through `background::convert` of
  rm2k-snes-images, the conversion every big picture gets, with 7, 3 and 2
  palettes for the backdrops and 1 for a piece, from a throwaway test that
  is not committed. The two whole menus were put back together from those
  and looked at beside the original's.
* **The windows' tiles** are an estimate: the items' text is some 105
  pixels wide, 14 cells of two rows a line.
* **The ROM** is added up from the tiles, at 32 bytes, with no compression,
  as the big pictures travel.
