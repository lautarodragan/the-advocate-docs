# ShowWindow: a window in a picture's place

## What

**RPG Maker 2000 PLUS has a `ShowWindow`**: a window like a picture,
numbered and put up and taken down by the events, whose pixels are not a
file. The console draws its frame and background from the System in use
and composes its text with the message window's font, at run time. It was
made for the menus games build out of `ShowPicture`s —an option lit is a
picture, the same option unlit another— that the console has no room to
show on most maps.

RM2k's editor has no new commands and the game has to keep running in
RPG_RT, so it is written as a **`Comment`** whose first line is a
directive, and its lines the window's text:

```text
@window <id> <x> <y> <w> <h> [plain] [cursor <variable>]
\c[1]Inventory
Keys
```

and `@window_erase <id>`. **When the command right after the comment is a
`ShowPicture` of picture `<id>`, the window stands in for that picture**:
the console compiles the window and not the picture, and an
`ErasePicture` of `<id>` takes the window down too. RPG_RT skips the
comment and shows the picture, so a game forked this way runs there as it
always did. A comment with no picture after it is a window alone, which
RPG_RT never draws.

`x`, `y`, `w` and `h` are pixels of **the console's 256x224 screen**, in
multiples of 8: RPG_RT does not draw the window, so there is no RM2k
position to translate. A framed window's text starts 8 pixels in; a
`plain` one —the System's background without its frame— at its corner.
Each line is 16 pixels, as a message's, with RM2k's escapes: `\c[n]`,
`\V[n]`, `\N[n]`. A higher id is drawn over a lower one, as a picture
with a higher number is.

**`cursor <variable>` makes the window a list** (2026-12-14): the System's
cursor is drawn under line `n`, counting from 1, while the variable holds
`n`, and under none while it holds anything else, and it follows the
variable as the events change it, the way RM2k's `Window_Selectable`
follows its index. The game keeps its own loop —a `KeyInputProc`, the
variable moved within the list, a branch on the decision key—, which is
how a menu made of pictures already works: the list takes the place of
the picture that marked the chosen row. The cursor reaches a cell past
each end of the line's text, so a list's text starts a cell further in.

## Why

taro, on 2026-11-20, after studying Desert Nightmare's room: a common
event's pictures are, almost always, custom systems —a menu, a grid, a
description—, and the experiment worth doing is replacing them one to one
with a "`ShowMessage` with a parametrisable x, y, w and h", on the 8-pixel
grid and with two to four of the System's colours, so they show inside the
maps without taking the screen. The pictures are read once as text —by a
person, or by a model with a prompt the port keeps—.

**A comment in front of the picture, and not a table in the project**
that says "picture `Optionen2` is this window", because the fork is then
a reviewed patch of the game's own data, as the ports' other forks are,
and not a rule the build applies; and because the comment is also how a
game written for PLUS asks for a window with no picture behind it.

## How it applies

- **Stage one: the message window's bank, with no message open.** A
  window takes the message window's own 32x32 tilemap and its 240 text
  tiles, as a `ShowChoice` does, so it fits on every map and costs no
  sprite tile. It cannot be on screen with a message, as none of RM2k's
  own menus can: when a box opens the windows are taken off and drawn again
  when it closes. A game that opens a box over its own menu of pictures
  —Desert Nightmare's "You have no items."— sees its menu go away while
  the box is up. Windows beside a message —in objects, as the inn's gold
  window— are the second stage, if a game asks for it.
- **The text tiles are fixed per window id for the whole game**: each id
  gets the most that one `@window` of it takes —its lines packed, two rows
  of cells each—, and every id of the game together has to fit 239 tiles
  —the 240th is the windows' background—, or 224 when a System tiles a
  pattern under them, and a list's lines take a cell more at each end for
  the cursor. The build says by how much when
  they do not. Two windows of the same id are never up together, as two
  pictures of the same number are not, so a grid of six squares serves
  the inventory, the keys and the notes with the same tiles. Until
  2026-11-20 an id had room for the widest text of each of its lines, and
  Desert Nightmare's keys and notes, its inventory's windows with other
  text, did not fit beside it.
- **"The whole game" is the cartridge's maps and the common events**: the
  windows on a map a cartridge does not carry are not its, as they are
  not counted for its slots, and a cartridge with none assembles nothing
  of them —a test cartridge, or the test game's `release`, which carries
  bands of BG2, and a cartridge does not get both—. Until 2026-12-14 the
  event compiler numbered the windows over every map, and a window on a
  map `release` left out put a window-covering opcode its runtime lacked
  after each of its big pictures, which ended the page there:
  [the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-test-game-s-big-pictures-break-with-three-more-variables.md).
  For a port, whose `release` carries every map, it is the same.
- **A change shows on one frame** (taro's report, 2026-11-21): a window's
  new text is composed into a run of text tiles the screen does not show
  and no other window up takes, a line a vblank, while the old text stays
  on the screen; then the screen's rows that changed and the HDMA's tables
  go up in one vblank. The fixed tiles per id are what guarantees that the
  windows up together fit, and where a window's text goes when no other
  run is free —then it changes a line at a time on the screen, as every
  window did until that day—. A stage in RAM put up whole with the rows
  was tried first: a description box's text and the rows were more than
  the twenty lines the menu's vblank has left.
- **A big picture covers the windows under its number**, as a picture
  covers the lower ones in RM2k: the big ones are a background layer, under
  the windows', so after a big picture's `ShowPicture` the windows with a
  lower id are left off the screen, and its `ErasePicture` puts them back.
  Desert Nightmare's notes and maps are big pictures over its menu's
  windows.
- **The layer above stays beside a window narrower than the screen**
  (taro's requirement, 2026-10-19): on the lines a window covers, the
  window's tilemap carries the layer above's entries in every cell no
  window covers, read out of VRAM, as a message without its background
  carries them on its text lines —"The layer above, carried" in
  [the transparent window's divergence](../divergences/the-window-without-a-background-does-not-cover-the-characters.md)—.
  With the camera on the 8-pixel grid, which is where it is at rest.
- **A list's cursor follows its variable by composing the window again**:
  the runtime looks at each list's variable every frame, and a change
  composes its text again with the lit line over the System's cursor, and
  puts it up on one frame as any other change. The cursor's pieces —its
  two ends and the two cells its middle repeats, a line tall— and what
  each keeps of what is under it go in the cartridge, for every System,
  only when one of the game's windows is a list. Its first drawing only:
  it does not blink.
- **A System that tiles its background fills the windows with its
  pattern** (2026-12-14): the 32x32 square in sixteen cells, the last
  sixteen of the text tiles, when a System of the cartridge —the starting
  one, or one a `ChangeSystemGraphics` asks tiled— tiles a square that is
  not one colour. **From the screen's corner, not each window's**: RPG_RT
  never draws these windows, so there is no anchor of RM2k's to keep, and
  that way a narrow `plain` window laid over a big one shows the same
  paper under it, with no seam. A stretched System, or one with a colour
  of the project's own, fills them with one cell, as before; and the
  windows' text then has fifteen tiles fewer —the build says so when they
  do not fit—. Zounds' notebook was the first: a System cut from its own
  background, a list of its notes over it.
- **The windows' screen shares its far RAM with the text layer of the
  screens** (taro's choice, 2026-12-14): the screen composed, 28 rows of 32
  entries, is the text layer's tilemap, the same shape. The windows are
  composed only on the map and the text layer is written only on a
  screen —the pause menu and its screens, the debug screen, the shop, the
  battle—, so they are never alive at once; a screen that opens tells the
  windows their screen is lost, and they compose it again from their
  records when the map comes back. On its own it was most of the windows'
  far RAM, and Zounds, which had never had a window, did not have it:
  [the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/zounds-has-no-far-ram-for-show-window.md).
- **Two colours exactly, more approximately**: colour 0 and the first
  other colour the windows use take the boxes' ink; a third goes with the
  System's nearest, as in a box.
- **A port may need an image-to-text step**, a prompt kept beside its
  patches —Desert Nightmare's `windows/prompt.md`—, done once and
  reviewed, and only if it is trivial: copied into a chat with the
  pictures, and run on a 20 USD plan without taking a significant part of
  its five-hour limit (taro, 2026-11-20).
- How it is built is in `runtime/show_window.s` and `windows.rs` of the
  event compiler, in the-advocate; the task is
  [`show-window-a-window-command-of-our-own`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/show-window-a-window-command-of-our-own.md),
  and the list's and the pattern's,
  [`zounds-the-notebook-is-a-window-of-our-own`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/zounds-the-notebook-is-a-window-of-our-own.md).
