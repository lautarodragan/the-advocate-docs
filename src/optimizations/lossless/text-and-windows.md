# Lossless: text and windows

## A repeated box is stored once

`OP_MESSAGE` carries an offset into one block of text for the whole
cartridge, not the text itself, so a box the game repeats —whole boxes
repeat often— is stored once: the content is the key.

- **Saves**: ROM in the messages.
- **Where**: `rm2k-snes/events/src/messages.rs`.
- **More**: [Events](../../internals/events.md).

## DTE in the messages

The byte values the text never uses each stand for a pair of letters, one
level only, so a box is still read on its own.

- **Saves**: ROM in the messages.
- **Where**: `rm2k-snes/events/src/messages.rs`; the ROM side,
  `runtime/message_letter.s`.
- **More**: [Events](../../internals/events.md),
  [The whole game without MSU-1](../../ports/abl/research/2026-10-01-the-whole-game-without-msu-1.md).

## Glyphs pre-rendered in the cartridge

The variable-width font is stored already shifted to every phase of a
tile, so composing a letter is masking, not shifting pixels. It is stored
**once and without colour**: per row and cell, the pixels the letter inks
—glyph and shadow— and, of those, the glyph's; each writer puts its
colours in as it composes, with them as immediates in code unrolled per
writer —`runtime/font_ink.s`—. Until 2026-11-20 the message window, the
text screens and the menu's bank each carried their own copy already
coloured for its palette: three copies of the same letters, the biggest
single item of the font. See
[the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-font-is-precomposed-three-times.md).

- **Saves**: CPU while text is written —it costs ROM instead—, and ROM
  against carrying it coloured: two words per row and cell instead of
  three, and one copy instead of three.
- **Where**: `font_prerender` and `FontInk` in
  `rm2k-snes/screens/src/message_window.rs`; `runtime/font_ink.s`,
  `compose_char_far` in `runtime/messages.s` and `tl_paint_scr` in
  `runtime/text_layer.s`.
- **More**: [Events](../../internals/events.md).

## The message window's text area from one line

When every line of the message window's text area comes out the same, the
cartridge carries one line and `prime_line` copies it under each.

- **Saves**: ROM.
- **Where**: `prime_line` in `runtime/messages.s`.
- **More**: [The windows' background is the project's, by System](../../decisions/the-windows-background-is-the-projects-by-system.md).

## One tilemap, two planes, placed by HDMA

The message window's tilemap holds two planes of ten rows —with frame and
without—, and HDMA says which one is seen and on which lines.

- **Saves**: VRAM —one 2 KB tilemap for every position and style of the
  window—.
- **Where**: `runtime/message_place.s`; `build_hdma` and `msg_hdma_build`.
- **More**: [The VRAM split](../../internals/vram.md).

## A face borrows the window's text cells and, by HDMA, palette 1

A message's face is drawn into the text cells of the window that the text
leaves free beside it, and its fifteen colours are written into BG palette
1 by HDMA only on the window's lines, the map's coming back below it.

- **Saves**: VRAM and CGRAM —a face takes none beyond the window's—.
- **Where**: `runtime/message_face.s`; `msg_face_vblank`.
- **More**: [What faces do not model](../../divergences/what-faces-do-not-model.md),
  [The CGRAM split](../../internals/cgram.md#a-messages-face-borrows-palette-1-on-the-windows-lines),
  [The VRAM split](../../internals/vram.md#a-messages-face-uses-the-windows-own-cells).

## The screens' text takes tiles only where it has ink

The items', equipment's, shop's and battle's text is composed row by row
into pairs of tiles from a pool, one pair per column that gets ink, and a
row is typeset again only when it changed. A row that says what another
one said takes that one's tiles, which each pair counts, so a list that
scrolls by one row composes one row.

- **Saves**: VRAM —a list of ten rows fits— and CPU.
- **Where**: `runtime/text_layer.s`, `TL_FREE` and `TL_REFS`.
- **More**: the header of `runtime/text_layer.s`.

## The screens' text is typeset while the frame waits for the vblank

The text layer typesets its rows in the frame's idle time, called from
`wait_vblank` until the line it is on reaches a limit, and the tilemap
goes up once everything is typeset, in a vblank that carries no tiles, so
a screen switches in one frame. The rows are composed in the 2 KB buffer
the battle animation uses on the map, which no screen needs, as a ring of
32 columns: each column a row inks takes the next free one, and a row
starts while the last ones' tiles wait for the vblank. Until 2026-11-17 the
buffer was one row at its columns' places, and a screen showed one more
changed row per frame at most.

- **Saves**: frame time on the screens, and far RAM.
- **Costs**: the text arrives some frames after the cursor, and the
  equipment screen's bar waits for it —`tl_settled`—.
- **Where**: `tl_idle` in `runtime/text_layer.s`, from `wait_vblank` in
  `runtime/boot.s`; `scr_upload` in `runtime/text_screens.s`; `TL_STAGE`.
- **More**: the header of `runtime/text_layer.s`.

## The window's arrow and the shop's windows go up only when they change

The message window's arrow writes its cells in the vblank only on the
frame it appears or goes away, the shop's windows and bar only when the
mode, the greeting, the cursor or the list changed, and the equipment
screen's bar only when it moves, not every frame; the equipment's vblanks
with text tiles take eight pairs more for it.

- **Saves**: vblank time, the tightest budget there is.
- **Where**: `msg_arrow` in `runtime/message_arrow.s`; `ti_windows` in
  `runtime/shop.s`; `eq_bar` in `runtime/equipment_screen.s`, and
  `TL_PAIR_CAP`.
- **More**: the comments of those routines.

## The text's colours are palette entries

Each row of a System's text is a single colour —the gradient is vertical—
and the shadow is flat, so what a writer puts in a letter is which palette
entry each row takes, and the colour is the palette's: thirteen numbers
per writer, constants of the cartridge (`MSG_INK_k`, `SCR_INK_k`,
`SLOT_INK_k`). The converter gives the text the same entries in every
System a cartridge switches to, so the message window's are the same for
all of them, and a `ChangeSystemGraphics` is a palette and a few tiles;
and the screens' text lays every ink out the same way —row k is entry
1 + k, the shadow 13—, so one set of numbers paints every colour of the
items, equipment, shop and battle.

- **Saves**: ROM —the font is not carried per System nor per ink— and the
  CPU of sampling the System's colours per pixel. The converter refuses a
  System whose text rows are not one colour each.
- **Where**: `text_rows`, `common_rows` and `font_prerender` in
  `rm2k-snes/screens/src/message_window.rs`; `ink_colors` in
  `rm2k-snes/screens/src/items.rs`; `compose_char` in `runtime/messages.s`,
  `tl_glyph` in `runtime/text_layer.s`, and `runtime/window_system.s`.
- **More**: the header of `runtime/window_system.s` and the comment on
  `tl_glyph`.

## A message is composed into one line's buffer, and typed by its cells

The message window's text is composed by the main loop into a buffer of one
line, at most five letters a frame. A box is typed in its window already
up, as RM2k types it: what a frame typed goes up in the next vblank as the
cells its letters touched —two small DMAs, one per cell row—, and a line
that ends goes up whole, as one DMA. Either one waits for the vblank after
if what went up before it left no room. A box's four lines are blanked
first through the same buffer, a line a vblank, before its window opens.

- **Saves**: frame time and vblank time while a box is typed —a few tiles a
  vblank and not the line's 1,920 bytes—, and bank 0's RAM: one line's
  buffer, not the window's.
- **Costs**: four frames of blanking before a box's window opens, where
  RM2k opens it with an animation; and the instant text, `\>`, goes at five
  letters a frame instead of a stretch at once.
- **Where**: `MSG_CHARS`, `message_tick` and `upload_line` in
  `runtime/messages.s`; `msg_next`, `typed_up` and `ink_dirty` in
  `runtime/message_pace.s`.
- **More**: the comment on `MSG_CHARS`, with what was measured, and the
  header of `runtime/message_pace.s`.

## A wait in the middle of a box is a stop in its typing

A box with `\.`, `\|` or `\!` stops typing there, with what it typed on
screen, and goes on from the same letter when the wait is over. Until
2026-10-20, when the console did not type, a box was cut at the wait and
composed again from the start of the cut line.

- **Saves**: the composer's frames that composing the cut line again took.
- **Costs**: nothing beyond the typing.
- **Where**: `msg_control` and `msg_pace_tick` in `runtime/message_pace.s`.
- **More**: the header of `runtime/message_pace.s`.
## The party panel is one block for every row and every actor

The pause menu's and the actor choice's party rows share one fixed block
—the level and HP terms, the status— whoever is in the row; the name, the
level and the maximum go over it, the name composed into tiles of its own
and the numbers with the bank's glyphs. The menu's last line, the
experience, is objects over the same glyphs, so it takes no tiles but its
term's; the SP are cells of those glyphs on both screens.

And since 2026-11-01 the menu, which shows three of its four rows and
scrolls, paints each row **once** when it opens and keeps its cells in
WRAM: a scroll is one vblank's upload of three rows' cells, and the names
are composed once per actor, as before.

- **Saves**: VRAM and ROM —the menu's tile bank does not grow with the
  number of actors—, and the scroll's black frame. The slot screen does the
  same with its leader's name and level.
- **Where**: `menu_row_paint`, `menu_list_paint`, `menu_list_show` and
  `menu_sp_cells` in `runtime/menu_list.s`; `menu_exp_build` in
  `runtime/menu_experience.s`; `slot_party_paint` and "the text that
  depends on the actor" in `runtime/slots.s`; `tl_strip` and
  `tl_slot_name` in `runtime/text_layer.s`.
- **More**: the header of `runtime/menu_list.s`.

## A renamed actor's name is one byte, and the others are baked

Every name a `ChangeHeroName` can give is a literal of the game, so the
converter writes them all as texts, and what changes at run time is one
byte per actor some `ChangeHeroName` renames: which of its names it
carries. An actor nobody renames keeps the database's name, which a
message's `\N[n]` gets baked into its text, letter by letter.

- **Saves**: RAM and SRAM —no name buffer per actor—, and the CPU of
  writing a name the box can already carry. A game that renames no one
  carries no byte and no table.
- **Where**: `actor_name_txt`, `actor_name_row_now`, `change_name` and
  `msg_name_mark` in `runtime/actor_names.s`; `with_names` and
  `OP_CHANGE_NAME` in the event compiler.
- **More**: [What names in messages do not model](../../divergences/what-names-in-messages-do-not-model.md).

## A changed face is one byte

Every face a `ChangeActorFace` can give is a literal of the game, so the
converter puts them all in ROM with the database's, each different face
once, and what changes at run time is one byte per actor some
`ChangeActorFace` changes: which of its faces it carries.

- **Saves**: RAM and SRAM —no FaceSet name and index per actor—. A game that changes
  no face carries no byte, no table and no opcode handler in bank 0.
- **Where**: `actor_face_now`, `actor_face_saved` and `change_face` in
  `runtime/actor_faces.s`; `actor_faces` and `OP_ACTOR_FACE` in the event
  compiler.

## End Game's cursor is a palette

End Game's two windows come drawn whole, and its two pictures —the bar on
"Yes" and on "No"— share the tiles and the tilemap: each pair of colours a
pixel takes in the two pictures is a palette entry, so moving the cursor is
writing the other picture's palette.

- **Saves**: VRAM —no second tilemap and no tiles of a second bar— and the
  vblank of moving the cursor, sixteen colours.
- **Where**: `end_game.rs` in `rm2k-snes/screens/src/`; `ending_palette`
  in `runtime/end_game.s`.
- **More**: the header of `end_game.rs`; what happens when those pairs do
  not fit is [lossy](../lossy/tiles.md#a-window-with-a-gradient-is-fused-until-it-fits).

## The shop's party: its frames when the vblank has room, its grey a palette

The shop's party walks as objects. Its OAM is written once, when the shop
opens; a member that cannot equip the item under the cursor is greyed by
giving its objects its grey palette, not other tiles; who can equip it is
worked out only when the item or the layer changes; and a member's next
frame goes up only if the vblank's line leaves room after the text and the
windows, or the next frame.

- **Saves**: vblank time, the tightest budget there is, and VRAM.
- **Costs**: a member can step a frame or two late after a key.
- **Where**: `ti_party_open`, `ti_party_compute` and `ti_party_vblank`,
  with its `room` and `TI_PARTY_VBLANK`, in `runtime/shop_party.s`.
- **More**: the header of `runtime/shop_party.s`; [The shop's party
  window](../../divergences/the-shops-party-window.md).
