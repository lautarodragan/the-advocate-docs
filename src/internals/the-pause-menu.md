# The pause menu and its options

The pause menu is RM2k's `Scene_Menu` at 256x224: the command column on the
left, the party on the right and the gold at the bottom, over black, in the
same tile bank and palette as the save screen. B opens it when the hero is
standing still, and the game clock does not run while it is up. The code is
`runtime/menu.s` in the-advocate, and the geometry and the blocks come from
`rm2k-snes-screens`.

## The options

The column is a list of **rows**, and each row shows a **command**: the
runtime builds the list each time the menu opens —`menu_rows_build`, in
`runtime/custom_menu.s`—, so an option can come and go without the others
knowing. In order:

| Row | Command | What it opens |
|---|---|---|
| RM2k's first three | Items, Skills, Equipment | the item screen, and the skills and equipment screens after choosing whom on the menu itself; grey with the party empty |
| Status | an RPG Maker 2003 game's, or a 2000 one's that asks for it | the status screen, after choosing whom on the menu itself; grey with the party empty |
| Order | the same | the order screen; grey with fewer than two in the party |
| one per custom menu | the game's custom menus | a full-screen menu the game describes as data, while its condition holds —the console in A Blurred Line; see [the custom menu](../research/2026-10-04-the-custom-menu.md)— |
| RM2k's last two | Save, End Game | the slot screen, grey while `ChangeSaveAccess` forbids it; the End Game screen |

That is an RPG Maker 2000 game's column. **A 2003 game's is its database's**,
`System.menu_commands`, in its order and with End Game always last; of what
it can ask for, Row and Wait have nothing behind them on the console and are
left out (see [The status and the order
screens](../divergences/the-status-and-the-order-screens.md)).

RM2k's five are commands 0 to 4; Status and Order, in a cartridge that has
them, go next, and then the custom menus. The labels
are drawn by `rm2k-snes-screens` into the menu's bank, two blocks each
—the normal one and the grey one—, by command; the row they go on is the
runtime's. Every option that opens a full screen —the custom menus, the
skills, status and order screens— takes the whole VRAM, and the map comes back as from a big
picture when the menu closes: `CM_DIRTY`, and `big_back_far`.

Until 2026-12-11 the debug screen, below, was one more row, the last; now
START opens it from the map, and the menu of a cartridge with it is the
same as one without.

### Status and Order in a 2000 game

RPG Maker 2000's menu has neither command, and its database no name for
them. A game asks for them in its `advocate.toml`, each with the name it
shows:

    [menu]
    status = "Status"
    order = "Order"

Either one alone will do; without a key the cartridge carries nothing of its
screen. They go after Equipment, in that order. In a 2003 game the two keys
stop the build: its database already says whether its menu has them, and its
terms what they are called.

What the two screens write that no database says —RPG_RT 2003 has it in its
program, in English— is `[menu.words]`, in a game of either kind. These are
RPG_RT's, and a word that is missing is the one here:

    [menu.words]
    name = "Name"
    class = "Class"
    title = "Title"
    condition = "Condition"
    confirm = "Confirm"
    redo = "Redo"

The status screen of a 2000 game has no class. With Order anyone who can
join the party can lead it, so every map carries the walking poses of all of
them.

`--menu-status` and `--menu-order`, among a cartridge's `flags`, are the two
keys for that cartridge alone.

## The lines of a row

A member's row has five lines —the name, the level and condition, the HP,
the SP and the experience—, **one every 14 lines**, since 2026-12-22. The
experience is in sprites, which go anywhere. The other four are tiles of
BG2, two cells each, and in the tilemap they go every 16, with the tiles and
the texts of the slot screen and the actor choice; on screen each one is
raised two lines more than the one before it. The two lines that go are the
blank ones a line has over its glyphs, so 14 is the least that cuts nothing
(`MENU_LINE_STEP` in `rm2k-snes-screens`'s `layout.rs`).

BG2 has also the faces, the commands and the gold, which must not move, so
its vertical scroll cannot be what raises them. **The menu is in mode 2**,
where BG3 is not a layer: the PPU reads from its tilemap a scroll of its own
for each column of BG1 or BG2, what is called *offset per tile*. Only the
text's columns have one. Which row of that tilemap the PPU reads does not
depend on the line it draws, only on BG3's vertical scroll; so an HDMA, on
channel 7, writes that register at the start of each line of text, and the
columns take the next offset. The rows of offsets are at the end of BG2's
own tilemap, below what is seen, so they take no VRAM. The converter writes
both tables, `menu_line_offsets` and `menu_line_hdma`, and the runtime's
part is `runtime/menu_lines.s` in the-advocate.

Mode 2 has its two layers at 4 bits per pixel and no other, so **the
menu's bars** —the command's cursor and the one over the party, on BG1—
**have tiles of their own**, and their colours in BG2's palette 6, the first
the faces leave. The slot screen's cursor and the actor choice are in mode
3, with 8-bit tiles. Every screen the menu opens puts mode 3 back and turns
the HDMA off, and coming back from it uploads the whole menu again.

## The debug screen

RPG_RT's F9 —`Scene_Debug`, only in a test play—, which the console has no
key for: the switches and the variables of the database, turned on and off
and changed by hand. **START opens it from the map**, since 2026-12-11,
whatever the game does with the pause menu: see [The debug screen opens on
START](../divergences/the-debug-screen-opens-on-start.md), which says when
it waits and when it does not open. It is not part of the pause menu any
more, and it lives on this page because it was. It is
`runtime/debug_screen.s` and `rm2k-snes/screens/src/debug_screen.rs`, and
it is what RPG_RT 2000 shows, measured under Wine:

* the ranges on the left, ten rows of `S[0001-0010]`, and the list on the
  right, ten rows of `0001: Name` with `[ON]` or `[OFF]`, or a variable's
  value right-aligned;
* in the ranges, up and down go round the page's ten, left and right flip
  pages of ten ranges, round, and after the switches' pages come the
  variables' —`V[0001-0010]`—; L and R, which are ours,
  jump to a section's first page —the switches', the variables', the
  state's—, on its first range: R to the next section, L back to the
  current one's first page or, from there, to the previous one's, round; A
  goes into the list and B leaves;
* in the list, up and down go round its rows, A turns a switch on or off,
  left and right change a variable by one and L and R by ten, and B goes
  back to the ranges.

**A change takes effect when the map comes back**, as in RPG_RT: a switch
or a variable that changes asks for the pages' refresh, and the pure
parallel common events run again when the screen closes. Where it differs
from RPG_RT is in [What the debug screen does not
model](../divergences/what-the-debug-screen-does-not-model.md).

**It is there only with the MSU-1**, since 2026-11-16: its font, its
names and its windows travel only in the `.msu` —taro tests with it, and
the screen is not needed to enjoy the game—, so without the MSU-1, or with
another build's `.msu`, START does not open it. What it reads from there
and when, in [the `.msu` file](the-msu-file.md#the-debug-screen).

**It runs in the console's 512-wide mode**, mode 5, since 2026-10-20
—taro's: at 256 wide a third of A Blurred Line's switch names were cut—.
Its pixels are half as wide on screen, so a line holds twice as many; the
windows are drawn at 256 wide like every other screen's and go up with
each pixel twice, so they look as they did.

**It writes with a font of its own**, since 2026-11-01, in every game and
whatever the game's: `hires-wide`, in `rm2k-snes/text/fonts/` —its
README says how it is drawn—. Until then it wrote with the game's font,
whose pixels at half width left every vertical stroke one pixel of the
512, and on a CRT taro found it "practically unreadable"; this one has
them two pixels wide, and is about 1.4 times as wide as the game's at 256.
It is not a knob: no game can use it as its font —a letter moves the line
up to ten pixels, more than a cell of the other screens— and there is no
second one to choose. The cartridge carries its tables apart, which only
the 512-wide mode reads, and of its Latin-1 the letters the database's
names use, so `Händler` is written as such. See
[the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-wider-font-for-the-512-wide-debug-screen.md).

In mode 5 a tilemap word is a cell 16 pixels wide, two tiles side by side:

* **the text is BG1, at 4bpp**, with the text layer in its wide mode
  —`tl_hires` in `runtime/text_layer.s`—: a column of the layer is four
  tiles, a *quad*, where elsewhere it is a pair, and its inks are the
  items' white and grey, moved to palettes 2 and 3; the screen's upper
  half and its lower half take their quads from two pools, each its own
  1024 tiles of the VRAM, which an HDMA switches at line 112 —see
  [VRAM](vram.md#the-debug-screen-is-512-wide)—; a row is typeset in one
  of two stages in WRAM while the last row's quads go up from the other,
  twelve a vblank, since 2026-11-28: with one stage a row waited for them
  with nothing to do, and a page took 45 frames to show where it takes
  some 30;
* **the windows are BG2, at 2bpp**: eight palettes of three colours in
  the first 32 entries of the colour memory, which Adeleine's
  `reduce_colors` fills from the System —one with more colours, or more
  than three in a cell, loses some; A Blurred Line's has three—;
* **the main screen and the subscreen show both layers**, which is what
  mode 5 needs to show every pixel of the 512; no objects.

When B leaves, mode 3 and no subscreen again, and the map comes back whole,
as from a custom menu: `big_back_far`. The VRAM, in
[VRAM](vram.md#the-debug-screen-is-512-wide).

The converter measures the screen with that width: the ranges' window is
as wide as its widest label, and a name is cut only if it does not fit in
what is left —none of A Blurred Line's—. The names go in a block of their
own in a far bank, by reference; the code is in `FAR4`. A cartridge that
does not ask for the screen carries none of it: the code is inside an `.if
DEBUG_SCREEN`, and the converter writes only `DEBUG_SCREEN = 0`.

### The state's switches

**After the variables' pages comes one that is not RPG_RT's**, since
2026-11-17. Its ranges' window reads `Settings`, `Info` and the actions
below, since 2026-12-20 —one word, `State`, until then, which listed every
row; taro's, see [the
task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-enemies-hp-as-a-switch-of-the-debug-screen.md)—.
`Settings` lists six switches, and `Info` the PPU's counts and, under
them, the build, the map and the hero's cell, below. Three of the switches
—`Tint`, `Timer` and `Weather`— are each `[ON]` while the game has its way
and `[OFF]` once A forced it off.
Left from the first page goes round to it. They are for bisecting lag and
other bugs in a game as it is played, on its own save: the state the game
leaves on across maps, which a test's jump clears and a played game keeps.
taro asked for them after the opening's tint in A Blurred Line —saturation
40, kept through every door— turned out to be most of the frames each stone
lost in the Lazer Teeth HQ, and the timer on screen three more —see [the
task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/debug-switches-for-the-global-state.md)—.

**Its rows carry no number**, since 2026-12-13: on the game's pages the
number is the switch's or the variable's id, as in RPG_RT, and here it
would name only the row's place. So the names go where the numbers go on
the other pages, the values where they always were, and its entries on the
left read words instead of ranges —taro's, see [the
task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-debug-screen-s-state-page-drops-its-row-numbers.md)—.

* **`Tint`** forced off leaves the screen neutral, so the palettes and the
  flashes take their untinted paths. A fade it catches halfway, or one the
  game asks for meanwhile, is kept as where the fade was going.
* **`Timer`** forced off hides its digits; the count runs on, and still
  fires the pages that ask for it.
* **`Weather`** forced off is no weather: no raindrops, no sand grains and
  no sand overlay.

And two the other way round, `[OFF]` until A turns them on, for debugging
a battle, since 2026-12-20:

* **`Enemy HP`**: the target window writes each enemy's HP after its name,
  which RM2k never shows.
* **`Invincible`**: every attack and every skill against the party's side
  aimed at a member of the party misses —an attack's hit chance is 0, and
  a skill fails before it rolls anything—, so neither damage nor a state
  reaches the party from them. taro asked for "0 damage or always dodged,
  whichever is easier": a miss is one branch in each of the two places, and
  keeps the states off too. **Not covered**: a state's slip damage, and
  what the game's own events take —a troop's or a map's `ChangeHP`, a
  damage floor—, which are not attacks.

And the last says what Select is, since 2026-12-23:

* **`Select is Shift`**: `[ON]`, a page that waits for RM2k's Shift gets it
  from Select, as in the clean build; `[OFF]`, Select is phasing. It starts
  as the project's `[pad] debug_select` says —[The debug
  build](#the-debug-build)—, and turning it ends phasing.

**Forcing one off keeps what the game wants** and gives it back when the
switch goes on again, so turning a switch off and on changes nothing the
game sees: what the game asks for meanwhile —a `TintScreen`, a timer that
starts, a `WeatherEffects`— is kept, not shown, and a save made meanwhile
saves the game's tint, timer and weather, not the forced ones. A reset turns
them all on again, `Enemy HP` and `Invincible` off, and Select as it starts. The map takes a change when the screen closes, as it takes
a switch's.

**They cost nothing per frame**: the forced state is the game's own off
state, so the main loop asks nothing; the three commands look at the
switches when a page runs them, a `jsl` each in bank 0. `Enemy HP` and
`Invincible` cost a battle a read of a far byte where it writes a target's
line and where it rolls an attack's or a skill's hit, and the clean build
nothing: the battle reads them inside `.if DEBUG_SCREEN`. It is
`runtime/debug_switches.s` in the-advocate, which says why the screen's
flash and shake, the pictures, the panorama, the counter and the parallel
common events are not among them. It is part of the screen, so it comes
and goes with it —the debug build has it—, and needs the MSU-1 like the
rest of it.

### The PPU's counts

**Under `Info` go two counts**, since 2026-11-17 —under the three switches
until 2026-12-20—: `Range over` and `Time over`, the frames on
which the console dropped objects on some line —more than 32 objects on it,
or more than 34 slivers of 8 pixels—, since the map was entered or since A
on the row zeroed it. Every character is a 32x32 object, four slivers, so
it is time over that comes first: nine characters on a line. taro found the
first case playing, the Hover-Tram's crowd in A Blurred Line —see [the
task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/maps-with-more-objects-on-a-line-than-the-ppu-draws.md)—.

The NMI reads `STAT77` once a frame: the PPU clears its two flags at the
end of the vblank and sets them while it draws, so at the start of the next
one they hold the whole frame. It costs a read, a mask and a branch a frame
in bank 0, and a `jsl` to bank 1 only on a frame that went over; the counts
are two words of far RAM, which the tests read, zeroed on entering a map
—not at the boot: the title screen draws with an OAM nobody uploaded, which
never shows but is in range, and counted every frame—. On the console a
forced blank keeps the last frame's flags, so a load right after a frame
that went over counts its black frames too; bsnes and snes9x clear them
anyway.

**Mesen2 and bsnes's accurate PPU evaluate one line more than bsnes's fast
PPU and snes9x**: line 224, whose objects would be drawn on line 225, which
is not shown. Until 2026-12-10 every OAM of the runtime hid its unused
objects at Y 224, so on those two both counts went up every frame of every
map and screen with nothing crowded
—taro, in Vampires Dawn, see [the
task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-debug-screen-counts-range-over-on-itself.md)—.
Now they hide where no emulator evaluates: an 8x8 object at Y 248 where the
small size is 8x8 —the map, the pause menu, the shop's party—, and off the
left edge, X -128, where it is 32 tall —the custom menus— or not known
—the skills screen—; `oam_hide` in the runtime's `far_npcs.s` says why.
Whether the console evaluates line 224 is not measured. And a screen that
shows no objects is counted all the same: the PPU evaluates the OAM
whatever `TM` says, and a battle keeps the one the map uploaded last, which
goes over only if the map did. The debug screen does not: START hides the
map's objects before opening it, as the pause menu does, so the counts on
its page are the map's up to that frame.

The counts are for what a played game meets, a scene that brings people in.
Each map as it is entered is counted without the ROM by the ports'
`tests/objects_per_line.py`, which enters every map of every game.

### The actions

**Under `Settings` and `Info`, in the ranges' window, go the page's
actions**: `Save now` and `Open menu`. A on one leaves the screen as B does
and does it once the screen has closed; while the cursor is on one, the
list shows `Info`'s rows. `Save now` was the list's row under the counts
from 2026-12-13 until 2026-12-14, when `Open menu` came and the page's ten
rows —the five state rows, `Save now`, the build's, the loaded save's
build, the map's and the hero's cell— had none left —taro's choice, see
[the
task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-debug-screen-opens-the-pause-menu.md)—.
The code is "The actions" in `runtime/debug_switches.s` in the-advocate.

### Saving from the screen

**`Save now`**, since 2026-12-13: A on it leaves the screen and opens the slot screen
in save mode, the one `OpenSaveMenu` opens, and picking a slot saves there
and brings the map back. It is for bug reports, which go with a `.srm`
from right before the bug, in games that save only at save points or
forbid saving in scenes —taro's, see [the
task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-debug-screen-lets-the-game-save-anywhere.md)—.

* **It does not look at `ChangeSaveAccess`**: it saves where the game
  forbids saving, and the ban stays the game's, on the map and in the save.
  Nothing clears the ban so that the game's own Save works: that would
  change the game's state, and this row saves already.
* **It does not go through the pause menu**, so it works the same in a
  game that brings its own menu or closes the pause menu.
* **A page halfway through running is saved with the game**, as
  `OpenSaveMenu` saves its own —see [The save does not keep the
  events](../divergences/the-save-does-not-keep-the-events.md)—, and
  loading goes on with the command after where it stood. The screen never
  opens over a box, so the page is between two commands or in a `Wait`,
  whose frames left are not saved. With no page running the save carries
  none, as the pause menu's.
* **No guard against a moment the game would never allow**: a save taken
  there may load into a state the game did not expect, and that is the
  user's risk (taro's). It costs no code outside the screen's.

It is easyrpg-player's debug scene's `Save`; RPG_RT 2000's F9 has none.
The code is "Saving from here" in `runtime/debug_switches.s` in
the-advocate: `dbg_keys` opens the slot screen once the debug screen has
closed, before the map comes back.

### The pause menu from the screen

**`Open menu`**, since 2026-12-14: A on it leaves the screen, the map
comes back, and the pause menu opens over it as B opens it. It is for the
games that bring their own menu and keep RM2k's closed —The Frozen World,
The Way—, where the party, the items, the equipment and the conditions as
the engine holds them could not be looked at otherwise —taro's, see [the
task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-debug-screen-opens-the-pause-menu.md)—.

* **It does not look at `ChangeMainMenuAccess`**, nor at whether a page is
  running, which RM2k's B waits for: the menu opens where the game closes
  it, and the ban stays the game's.
* **Every cartridge carries the pause menu**, whatever the game does with
  it: `runtime/menu.s` is the runtime's, and the converter writes the
  menu's labels for every game. So this costs only the request and its
  call, with the rest of the screen, and nothing in a cartridge without
  it.
* **No guard against a moment the game would never allow**: an item used
  or a member's equipment changed while a page runs is the user's risk
  (taro's).

It is easyrpg-player's debug scene's `Open Menu` —`DoOpenMenu`, which
puts `Scene_Menu` in the debug scene's place—, where the menu opens with no
map in between; RPG_RT 2000's F9 has none.

### The map the hero is on

**The page's next-to-last row says which map the hero is on**, since
2026-12-09: `Map 0054: Outfitter`, its RM2k id —the number the events see,
not the cartridge's index— and its name in the map tree. **The last row
says which cell he is on**, since 2026-12-13: `Hero at (10, 8)`, the cell
`ControlVars` reads, numbered from 0 as the editor numbers it, so a bug
report names it as it names an event's —see [the
task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-debug-screen-shows-the-hero-s-position.md)—.
It has a row of its own because a long map name fills its row to the
frame. Its label is in the state's block; the digits go through the cache's
ring as a variable's value does, a seek for each one missing. Neither row
is one the cursor reaches. taro asked for it —see [the
task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-debug-screen-shows-the-map-s-name-and-id.md)—.

**The names travel in the `.msu`** with the rest of the screen: a record
per map of the cartridge, read when the page shows —see [the `.msu`
file](the-msu-file.md#the-debug-screen)—. The ROM keeps only the label and
the code; the id comes from the table of RM2k ids every cartridge already
carries. So a ROM without the debug screen does not change.

**What a name can show**: the debug font's letters, ASCII and Latin-1 —so
Vampires Dawn's `ß` and umlauts are drawn as they are—; a letter it does
not draw goes as its plain stand-in, as the switches' names do, and one
with none as `?`. A name is cut at the last letter that fits before the
window's frame: the row runs from the list's numbers to its right edge,
and the converter cuts the name there, measured with the font.

**A row of the list is the screen's whole row** for the text layer —the
range's label beside it is the same record—, so a step that changes the
list would compose the ranges again. The layer keeps a record's head when
it did not change and the rest starts further right —`tl_split`—, so
within a page the ranges are never composed again, and a step asks the
pool only for the list's columns.

### Which build it is

**Two rows above the map's say which build the ROM is**, since
2026-12-11: `Build 8efe 7300 / 5dab b80b`, the tools' commit and the
game's, each with a `+` if its tree had uncommitted changes, and each that
is a commit in two groups of four, so two builds are told apart at a
glance (taro's). Between the halves goes a `/` and not the `·` the
request gave as an example, which the screen's font does not carry: its
letters are the console's ASCII and each game's names' Latin-1. And under
it, only when a save was loaded and another build wrote it, `Save` and
that build's id. Neither is a row the cursor reaches. What the id is, who fills it and
where else the ROM keeps it, in [A build says which it
is](../decisions/a-build-says-which-it-is.md).

**The ROM's id is read with the rest of the page**: the emission, which
is the one that knows it, writes the letters of its row that the state's
block lacks in a block of their own, the `.msu`'s last piece —`row_block`
in `rm2k-snes/screens/src/debug_screen.rs`—, and the cache keeps room for
the most any id can have, so the page reads with four seeks —plus one
for each of the hero's digits the ring lacks— and nothing
else in the `.msu` or the ROM moves with the id: since 2026-12-12, see [A
build says which it is](../decisions/a-build-says-which-it-is.md). A
save's id can be any, and its letters go through the cache's ring, a seek
each, only when that row shows.

## The debug build

`advocate build` builds **the debug build**, with every debugging aid, as
`cargo build` does; `advocate build --release`, as `cargo build -r`,
**the clean one**, without any of them. Each goes to its own directory of
the project's `build/`, `debug/` and `release/`. The debug build is what
the suites run and what `just deliver` leaves to be played; the clean one is
built only for a public delivery. taro's, on 2026-12-20: until then a
`[debug]` table in each project turned each aid on or off for its only
build, and the clean delivery was that build with them off, which nobody
built. What the debug build has:

* **The debug map**: a map of the port's own, with a door to each key point
  of the game, where "Begin the Story" starts —see A Blurred Line's project
  file—. It is the map of the project's `data/` numbered from 1000 on, has
  to be the only one, and goes in **as any other map**, by `[maps] added`;
  the clean build leaves it out because the cartridge says so,
  `exclude_maps = [1000]` in `[cartridges.release]`, which only the clean
  build reads. Every game enters it the same way, by **`[maps]
  debug_start`**, below, and what the room does on arrival —who joins the
  party— is an autostart page of its own, which a switch turns off. Until
  2026-12-21 there was another way in, `[cases] debug_map_entry`, a test
  page that teleported there: A Blurred Line's until 2026-12-02, and
  Zounds' until it went.
* **`[maps] debug_start`**, required with a debug map: the party's map and cell on the debug
  map, `debug_start = { map = 1000, x = 13, y = 9 }`, where "New Game"
  lands in a cartridge that carries it. The tools write it over the game's
  start position —the map tree's— in the dump of a cartridge that boots on
  that map, so that one starting where the game does boots on it, as RM2k's
  editor does when the party's start is moved; `data/` keeps the game's
  own, and the clean build starts where the game does with nothing to
  undo. The map has to be the debug map. And `release` has to start where
  the tree does if it carries the map: anywhere else "New Game" would never
  reach it, so `advocate build` refuses it, naming both maps. Until 2026-12-13 it was a `start`
  in the debug map's JSON, which RPG Maker's files have no place for —see
  [`the-debug-map-s-start-does-not-go-through-rpg-maker`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-debug-map-s-start-does-not-go-through-rpg-maker.md)—,
  and until 2026-12-20 `[debug] start`. Read by `start.rs` in
  rm2k-project, checked by rm2k-snes-cartridge and applied by `start.rs`
  in rm2k-snes-convert.
* **The debug screen**: START opens it from the map, above, when the MSU-1
  is there —its state's switches included—; the converter's
  `--debug-screen`. Without it the ROM is the same byte for byte as one
  built before the screen existed, and the `.msu` carries nothing of it.
* **Phasing**: Select turns on and off the hero walking through walls and
  events, which RPG_RT's test play does while Ctrl is held, and the hero
  blinks while it is on; the converter's `--phasing`, and
  `runtime/phasing.s` in the-advocate. Without it the ROM is the same byte
  for byte as one built before it existed. **Select is RM2k's Shift
  instead** while the debug screen's `Select is Shift` is on; the project's
  `[pad] debug_select = "shift"`, the converter's `--select-is-shift`, makes
  the cartridge start so, and `"phasing"`, or no key, as phasing. The clean
  build does not read it: there Select is always Shift. See [Phasing is a
  toggle on Select](../divergences/phasing-is-a-toggle-on-select.md).

The debug build gives the two flags to every cartridge of the project; the
clean one, only to a cartridge whose own `flags` ask for them, as the test
game's do, which builds clean so that its other cartridges go without
them. The enemies' HP in battle, which RM2k never shows, were `[debug]
enemy_hp` and then the converter's `--enemy-hp` until 2026-12-20; since,
they are a switch of the debug screen, `Enemy HP` under `Settings`, above.
