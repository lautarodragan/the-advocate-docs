# Room for a menu of pictures

> **Snapshot from 2026-12-11**, at the-advocate `d2e6c40e`, the ports
> `5ba72754` and the book `f14c488`, with The Way, The Frozen World and
> Desert Nightmare built by those tools. By Hurón, for
> [`the-way-room-for-its-menu-pictures`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-way-room-for-its-menu-pictures.md),
> option 2 of
> [`the-way-its-main-menu-is-not-drawn-on-52-maps`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-way-its-main-menu-is-not-drawn-on-52-maps.md).
> Nothing was built: the numbers come from the converter's own cut, run
> by a throwaway test, and from the built cartridges. How, at the end.

The question: what would it take for a menu a game builds out of
`ShowPicture`s to be drawn on any map, by **taking the map's sprites off
while the menu is open** —their VRAM, their palettes, their objects— and
bringing them back when it closes? And how does that compare with redoing
the menu as a `ShowChoice`, which is what The Frozen World's B menu
became and what The Way's is becoming.

## Summary

* **The Way's main menu itself is small**: five 79x20 labels, 41 objects
  in 71 tiles, but **five palettes**, because each of its five numbers is
  toned by its own `MovePicture` and a toned number shares its palette
  with nobody. Palettes, not tiles, are what keeps it off the maps: by
  the estimate below it fits beside the bank on none of the 53, its tiles
  alone on 37.
* **What the converter tried to fit is not the menu but the whole tree**:
  common event 135 with the 26 bodies it calls, **1,783 tiles and 61
  palettes** —every screen the arrows open—. That is past the 512 tiles
  the objects can name on any map, emptied or not, so freeing the map
  would not draw it either: the set has to be split first, the main menu
  apart from each screen.
* **With the map's sprites off, the main menu fits all 53 maps**, and The
  Frozen World's old menu —three pictures under one number, 320 tiles
  together and 128 the biggest— fits 146 of 155 whole, or all 155 if only
  the picture shown goes up. Desert Nightmare's one small menu picture,
  its map cursor, fits 189 of 189 instead of today's 115.
* **The screens behind The Way's menu are a different wall**, which
  neither freeing the sprites nor a `ShowChoice` reaches: each stacks two
  big pictures —a 320x240 background under number 8 and a 320x150 panel
  under 9— that the one background layer cannot hold together, the
  notches and auras ones carry 19 and 22 palettes of small pictures, and
  131 of the 256 picture files the tree names are not in the game.
* **What freeing costs**: the characters, the map's own pictures, the
  timer and the rain vanish while the menu is up —RM2k keeps them—; one
  more converter rule and a split of the sets; a few hundred bytes of
  runtime outside bank 1; and on closing, either two black frames or one
  to eight frames with the characters still gone. **Lending only the
  palettes** —the characters hidden, their bank untouched— costs a
  vblank to undo, but draws the menu on 37 of the 53 maps.
* **Recommendation**: keep the `ShowChoice` for The Way. If its menu's
  look is wanted back, the cheaper road is **`ShowWindow`** —five
  `@window` comments in a fork of common event 135, as Desert
  Nightmare's menus have—, which keeps its layout on every map and takes
  no sprite. Freeing the sprites is worth building only for a menu whose
  pictures are art a window cannot stand for, and then palettes first.
  The screens need their own task.

## 1. What each menu asks for

All three are automatic common events that read the keys in a loop and
erase their pictures on the way out:

* **The Way**, common event 135, "CHOICE MAIN MENU": a parallel one, 134,
  turns its switch 322 on when B is pressed. It shows five labels
  —`MainMenuBladeArtPic`, `MainMenuAurasPic`, `MainMenuNotchesPic`,
  `MainMenuStatPic`, `MainMenuLinksPic`, white text on a dark panel— in a
  cross around the screen's centre, two of them toned red, and reads the
  arrows. An arrow grows its label (a `MovePicture` to 120%) and calls a
  screen: 170 the sword notches, 189 the auras, 212 the stats. Each screen
  erases the five labels first, and uses numbers 8 to 20.
* **The Frozen World**, common event 15, `BringUpMenu`, in the original:
  three 88x59 pictures under number 1, one at a time. Since 2026-10-20 the
  port's fork is a `ShowChoice`.
* **Desert Nightmare**, common events 4 to 14: the menu is 320x240
  pictures, the background layer's, and since 2026-11-20 its fork draws
  them as `ShowWindow`s. The only small picture left is common event 14's
  map cursor, `Kartencursor`, one tile.

What each group of pictures takes, cut as a map's are —`for_map` in
rm2k-snes-convert's `pictures.rs`, from tile 0 and palette 0, the numbers
that are toned owning a palette each—:

| Pictures | Small ones | Objects | Tiles | Palettes |
| --- | --- | --- | --- | --- |
| The Way, 135 alone: the main menu | 5 | 41 | 71 | 5 |
| The Way, 170 and what it calls: the notches | 47 | 202 | 961 | 22 |
| The Way, 189 and what it calls: the auras | 65 | 236 | 1,088 | 19 |
| The Way, 212 and what it calls: the stats | 111 | 224 | 64 | 1 |
| The Way, 135 and the 26 bodies it reaches | 215 | 677 | 1,783 | 61 |
| The Frozen World, 15 (original) | 3 | 18 | 320 | 1 |
| The Frozen World, one of its three | 1 | 6 | 128 | 1 |
| Desert Nightmare, 14: the map cursor | 1 | 1 | 1 | 1 |

The last The Way row is the set the converter builds today, and its 1,783
tiles are the number its log gives ("their small pictures aren't shown:
1783 tiles, and the objects name 512"). The objects are what the whole
set would take if every picture were up; at once, the menu's five take 41,
and no screen has more than thirteen numbers up.

**The Way's main menu is five palettes for five labels** because each of
its numbers is toned —shown at red 200, or moved to a blue— and a toned
number shares its palette with nobody: the console tones a picture by
toning its palette (`share_palettes` in `pictures.rs`). Untoned, its five
labels would share one or two.

## 2. What a map leaves, and what freeing it would leave

A common event's small pictures go up **past the loaded map's bank**
when shown —its characters, its own pictures, the timer, the rain, the
message arrow and the inn's gold window, rounded to a row of blocks— and
take **sprite palettes from the top**, past the map's pictures' and the
arrow's and over its characters': `common_room` in rm2k-snes-mapdata,
`runtime/picture_common.s` in the-advocate, and [the common events' small
pictures](../internals/vram.md#the-common-events-small-pictures-go-up-when-shown).
**With the sprites off, a menu has the whole sprite piece of its map's
VRAM layout and all eight sprite palettes.** The piece is what the
layout gives the sprites —it ends where BG1's tiles or a tilemap begin—:

| Game | Maps | 256 tiles | 384 | 448 | 512 |
| --- | --- | --- | --- | --- | --- |
| The Way | 53 | 4 | 32 | 13 | 4 |
| The Frozen World | 155 | 9 | 9 | 132 | 5 |
| Desert Nightmare | 189 | 136 | 6 | 42 | 5 |

On how many maps each menu fits, three ways:

| Menu | Beside the bank, as today | Its palettes lent, its tiles beside the bank | The sprites off |
| --- | --- | --- | --- |
| The Way's main menu: 71 tiles, 5 palettes | 0 of 53 | 37 of 53 | 53 of 53 |
| The Frozen World's three: 320 tiles, 1 palette | 117 of 155 | 118 of 155 | 146 of 155 |
| The Frozen World's one shown: 128 tiles | 128 of 155 | 136 of 155 | 155 of 155 |
| Desert Nightmare's cursor: 1 tile | 115 of 189 | 138 of 189 | 189 of 189 |

**"The sprites off" is exact**: the layout's piece against the set's
tiles, and eight palettes. Desert Nightmare's "as today" is exact too: it
is the emission's own count, in its log. The rest are **estimates** from
each map's record in the cartridge —its bank's tiles and its sprite
palettes—, counting the message arrow's two tiles and palette on every
map, the worst case. They err both ways: for Desert Nightmare's cursor the
same estimate says 135 where the emission says 115, and The Frozen
World's copies drew on 133 of 155 before the fork where it says 117.
Read them as the size of the gap, not as a list of maps.

**The Frozen World's whole menu breaks on the nine maps with 256 sprite
tiles**: its three pictures take 320 together. Uploading only the picture
shown —room for the biggest of its number, as its task already proposed—
is what makes it fit all of them.

## 3. Three ways to free it

From the cheapest to undo to the one that frees most:

**A. Lend the palettes only.** While the menu is up, the map's objects
are left out of OAM —the characters, the map's pictures, the timer and
the rain— and the set's palettes go into the sprite palettes from 0. The
set's tiles still go past the bank, as today, so the bank is not touched.
Closing uploads the map's sprite palettes again: at most 256 bytes, one
vblank, and the characters are back on the next frame. Palettes are what
keep The Way's menu out, so this alone takes it from 0 to 37 maps.

**B. Lend the whole bank.** As A, and the set goes up from the first
sprite tile, over the bank. It fits wherever the layout's piece is as big
as the set: the last column above. Closing has to bring the bank back.

**C. Lend the bank, a picture at a time.** As B, but each number gets
room for the biggest picture it shows and only the one shown goes up. It
is what a menu of one picture at a time, like The Frozen World's, asks
for; The Way's labels are all up together, so it gains nothing there.

**What none of them can do**: a set past the 512 tiles OAM names, or past
eight palettes. The Way's whole tree is both, so splitting it is the
first step of any of them.

## 4. What it costs

### The converter

* **Splitting the sets.** Today a set is "what one common event shows
  with every body it calls": `picture_sets` in rm2k-snes-events'
  `commons.rs`. A body called from the menu that erases the menu's
  pictures before showing its own —each of The Way's three screens does—
  can be a set of its own, since one set at a time is already the rule
  and showing another's takes the first's pictures down
  (`picc_drop_others`). The set table holds eight sets (`COMMON_SETS` in
  `emit.rs`); The Way would use four.
* **The fit per map gets a second bit**: "fits beside the bank" as today,
  and "fits lent". `picture_common_maps` has two spare bytes in each
  map's entry. A map where it fits beside keeps its characters; only the
  others lend.
* **Recognising a menu**: see section 5.

### The runtime

What is already there: hiding the map's objects is what a big picture that
keeps the small ones does —`pic_oam` in `runtime/picture_far.s` marks the
hero and every row as drawn when `BIG_FLAGS` says so—; uploading a set a
few blocks per vblank is `picc_drain`; and reloading the bank, the
palettes and forgetting what every slot showed is `big_back_far` in
`runtime/picture.s` —`load_sprite` and `npc_poses_forget`—, which runs
when a big picture is erased. What would be new:

* a flag, set by `picc_show` when the loaded map's bit says "lent", that
  the OAM build and `vram_drain` read: no character drawn, no pose
  uploaded while it is on —the poses would land on the set—;
* the set's destination and first palette at 0 instead of the map's;
* on the last picture of the set going down —an `ErasePicture`, a map
  change, a set swap— the bank and its palettes back;
* and the same after anything that reloads the bank while the menu is up:
  a battle, the pause menu, a big picture.

**Not built, so not measured**: by its parts, a few hundred bytes, in
`FAR3` beside `picture_common.s`, with a handful in bank 1 for the two
flag tests. Bank 1 is the tightest bank of all three cartridges —718
bytes left in The Way's, 831 in The Frozen World's—, which is why the
tests have to be `jsl`s and nothing more. No WRAM beyond a byte.

### ROM

The set's tiles, raw, once for the cartridge: 2,272 bytes for The Way's
main menu, 10,240 for The Frozen World's three. Nothing per map: the
spare bytes carry the bit.

### Frames

The vblank's budget is five poses of 512 bytes; `picc_drain` takes all
but the hero's, **2,048 bytes a frame**.

| | The Way's menu | The Frozen World's three | Its one shown |
| --- | --- | --- | --- |
| Up, the set at 2 KB a frame | 2 frames | 5 frames | 2 frames |
| Down, A: the palettes | 1 vblank | 1 vblank | 1 vblank |
| Down, B or C: the bank at 2 KB a frame | 1 to 8 frames | 2 to 8 frames | 2 to 8 frames |
| Down, B or C: the bank with the screen off | 2 black frames | 2 black frames | 2 black frames |

The bank's frames depend on the map: The Way's banks go from 52 tiles to
508. Uploading it piece by piece needs it decompressed somewhere —it is
LZ2 in the cartridge, decompressed into the load buffer by
`lz2_field`— and that buffer free for those frames, which was not looked
at. With the screen off it is what a big picture's erase does today,
"with its two black frames": a blink, over a visible map.

## 5. How the converter would know a menu

Four things, all readable from the common events, that The Way's 135, The
Frozen World's 15 and Desert Nightmare's 14 share:

1. **It is automatic**, or called only from automatic ones. While RM2k's
   foreground interpreter runs the hero does not move and the events do
   not walk on their own: easyrpg-player's `Game_Event::UpdateNextMovementAction`
   returns while `Game_Map::GetInterpreter().IsRunning()`. A parallel
   common event leaves the map running, and its characters cannot go.
2. **It waits for a key**: a `KeyInputProc` that waits, in a loop or
   behind a label it jumps back to.
3. **Its pictures go down on the way out**: on the path that turns its own
   switch off, an `ErasePicture` of each number it showed, or an
   `EraseAllPictures`. Then the bank is free again when it ends.
4. **The set does not fit beside the bank** on that map. Where it does,
   nothing is lent.

The split comes from the same walk: a `CallEvent` from the menu whose body
erases the menu's numbers before showing others starts a set of its own.

What the rule would also catch, and is not a menu: an automatic cutscene
that waits for a key over pictures. Its characters would vanish too,
which is why the bit is per map and only where nothing else fits.

## 6. Where each path breaks

### Freeing the sprites

* **The characters vanish while the menu is up**, and RM2k keeps them
  under it: The Way's menu is five labels over the map, the map seen
  around them. That is a divergence, seen on every map where it lends.
  With A, the characters' own palettes could not stay anyway: the set
  takes palettes from 0.
* **So do the map's own pictures, the timer, the rain, the sandstorm and
  a battle animation's box**: all in the bank. The Way's timer is on 14
  maps.
* **What still runs underneath does so unseen**: a `SetMoveRoute` given
  before, a parallel event, a stepping animation. RM2k shows them; the
  cache's slots are all forgotten and asked for again on closing.
* **A message over the menu**: the message arrow's two tiles go past the
  bank, and with B or C the set can be on them. The Way's screens show
  111 messages; its main menu none.
* **Closing is a blink or a delay** with B and C, which RM2k does not
  have.
* **The sets' limits stay**: 512 tiles, eight palettes, 128 objects, 34
  slivers on a line. The Way's notches and auras screens are past the
  first two on any map.

### `ShowChoice`

* **The menu's look and layout go**: five labels in a cross, two toned,
  one growing when chosen, become a list in the message window. The game's
  key loop is replaced by the choice's: the arrows no longer pick an entry
  each.
* **It is a fork per game**, written by hand: The Frozen World's is
  `patches/manual/commonevents/` in its port, and Chajá's is The Way's.
* Nothing else: it is the message window, BG2 with its own bank in every
  layout, so it fits every map and takes no sprite. And it costs no
  runtime.

### `ShowWindow`

The middle road, not in the question but already in the tools
([ShowWindow](../decisions/show-window.md)):

* **The layout and the key loop stay**: a `@window` comment in front of
  each of the five `ShowPicture`s, at the label's place, with its text.
  The game's `KeyInputProc` and its calls are untouched, and RPG_RT runs
  the fork as before.
* **The art goes**: the labels are text in a window of the System. The
  Way's labels are text already —"Blade Arts" in white on dark—, so what
  is lost is the font, the red tone, which a `\c[n]` colour can stand for,
  and the grow on choosing.
* **It cannot be up with a message**: the windows go down while a box is
  open. The main menu shows none.
* It is a fork per game too, read off the pictures once.

### The screens behind the menu

Whichever path the main menu takes, the screens it opens are not drawn
today, and none of the three changes that:

* each puts a **320x240 background under number 8** and, in the notches
  and auras ones, a **320x150 panel under number 9**: two big pictures up
  together, and the background layer holds one —the log says "its 22 big
  pictures are not shown: they are under 3 numbers"—;
* their small pictures are 961 and 1,088 tiles in 22 and 19 palettes;
* each background is some 870 distinct tiles at 4 bits on the console's
  screen, past the 512 a big picture can take and **keep the small ones
  over it** ([one over a map's panorama keeps the small
  pictures](../internals/vram.md#one-over-a-maps-panorama-keeps-the-small-pictures));
  over a background that hides the map, taking the sprites off would cost
  nothing seen, but the background does not fit beside them;
* and **131 of the 256 picture files the tree names are not in the
  game**, nor in the RTP: `MenuSword7`, the `MenuAuraFlow…` panels, most
  `MenuAuraPattern…`.

## Recommendation

1. **Keep the `ShowChoice` for The Way's main menu.** It works on every
   map, costs nothing, and loses the look of five text labels.
2. **If the look is wanted back, `ShowWindow` before freeing the
   sprites**: five comments in the fork keep the cross, the arrows and
   the game's own logic on every map, take no sprite, and cost no new
   runtime. What it loses —the font, the grow— is less than what freeing
   loses: the characters under the menu.
3. **Do not build the freeing for The Way.** Build it when a game's menu
   is art a window cannot stand for and does not fit beside the bank;
   then **A first, the palettes only**: it is one vblank to undo, touches
   no bank, and palettes are what keep most menus out. B and C after it,
   only if a menu's tiles are what is short.
4. **Split the sets anyway**, a set per screen: it is cheap, it is what
   all three ways need first, and on its own it decides which pieces of a
   menu tree can fit at all.
5. **The screens are their own task**: two big pictures under two numbers
   and too many palettes, which a `ShowWindow` fork of their text pages
   —Desert Nightmare's way— reaches and the sprites do not.

## How it was measured

* **The builds**: The Way, The Frozen World and Desert Nightmare's
  `release`, with the tools at `d2e6c40e`, from the conversion cache. The
  converter's log gives the copies, the sets and their tiles; each
  cartridge's `map_table`, in its `mapdata.inc`, gives each map's bank
  (`SPRITE_TILES`), its sprite palettes (`SPRITE_CGRAM`) and its VRAM
  layout, matched to the layouts in `vram.rs` of rm2k-snes-mapdata by
  where BG1's tiles, its tilemap and the window's tilemap go; Desert
  Nightmare's `picture_common_maps` gives the emission's own fit.
* **The cut**: a throwaway test in rm2k-snes-convert, not committed, that
  hands groups of picture keys to `pictures::for_map` —the cut a map's
  pictures get— with the game's unpacked directory and the numbers toned.
  The keys are the event compiler's `picture_key` of each `ShowPicture`
  of the group's common events, and the toned numbers its
  `gather_tinted`: a tone other than 100 shown or moved to. With them,
  The Way's whole tree gives the log's 1,783 tiles exactly.
* **The menus' trees**: a throwaway script over `data/db/commonevents.json`
  of each port, following `CallEvent`s, listing what each body shows and
  erases.
* **The backgrounds' tiles**: each 320x240 file scaled to 256x224 and its
  distinct 8x8 tiles counted, without flips: an upper bound on what the
  converter would make of them.
* **The frames**: `VQ_PER_FRAME` and `PICC_POSE_BYTES` in the runtime,
  and the bytes of each set and bank.
