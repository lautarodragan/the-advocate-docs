# Events

Every event page that can be compiled travels in the cartridge as
**bytecode**, and that bytecode has three owners that don't step on each
other:

```text
rm2k-snes/bytecode/       declares it: each opcode, its number and the bytes it
                                carries, in `src/events.rs`
rm2k-snes/events/         emits it: `rm2k-snes-events`, in Rust;
                                `compile_command`, one case per RM2k command
runtime/interpreter*.s    runs it: `run_code` and one `.proc op_*` per opcode
```

**The interpreter reads it from WRAM, not from the cartridge**, since
2026-10-01: it travels as LZ2 and is decompressed with the grid, behind it
(see [Maps](maps.md)). Since the next map takes that place, a page that
keeps running after a `Teleport` to another map —a cutscene that jumps and
keeps talking, and every case in the test suite— takes its bytecode along
to `CODE_CARRY`, and the hero's forced route is copied whole: see
`code_carry_before` in `runtime/decompress.s`. Jumps inside a page
are relative to where it starts, so moving it is moving a pointer. A
**parallel** page that teleports carries nothing: as in RM2k, it goes on
in the same frame until it waits or ends, and it ends with the old map
(`op_teleport`, since 2026-10-16).

**A page that goes on for a short straight run carries only that**, since
2026-12-15: `OP_TELEPORT`'s last operand, written by the compiler over the
finished page (`teleport_tails`), is how many bytes follow it up to the
page's `OP_DONE` when they are only opcodes that read nothing of the page
but their own operands, or 0. `code_carry_before` copies those bytes aside
and `code_carry_after` puts them where the whole stream would have landed,
instead of decompressing it; whatever decompresses the carried map again
—`back_to_map`, a loaded save— writes the same bytes in the same places.
Only at the bottom of the call stack: a page inside a call returns to a
caller that may be anywhere in the bytecode.

**Except a map whose bytecode does not fit in WRAM**, since 2026-10-15:
over its LZ2 reserve —19,968 bytes, which is also what `CODE_CARRY`
holds— or over what the grid leaves of `$7F`. That map keeps it in the
cartridge, uncompressed, in blocks of up to a bank cut where a page
starts, and its page table points there (`code_in_rom` in
`rm2k-snes-mapdata`). The runtime does not tell the two apart: the
interpreter, the routes and the battle animation take the bank from the
page's pointer, and `carry_one` leaves a pointer outside `$7F` where it
is, since the cartridge does not change with the map. Its `map_code`
entry names an empty stream with a length of 0, so nothing is
decompressed and no carried pointer is mistaken for one of its own. Only
those maps and not all: the others' code would cost more ROM
uncompressed —A Blurred Line's, about 68 KB more— to save a decompression
of a few KB per load.

**The page table lives behind the bytecode**, since 2026-11-16: 32 bytes
a page, with its code pointer already a WRAM address, in a second LZ2
stream of the bytecode's block that `lz2_grid` decompresses after it.
The record's `pages` points there and `page_ptr` is loaded from it, so
whoever walks the table does not know. `code_carry_after` decompresses
only the first stream: the table of the map being left is not read on
the new one. A map whose bytecode stays in the cartridge keeps its table
there too —its pointers are labels the linker sets—, and so does one
whose table does not fit in what the grid leaves of `$7F`
(`pages_in_wram` in `rm2k-snes-mapdata`).

**It is in the order of the events**, so whoever wants one event's active
page —what a bump, the action key or a page that starts asks— halves the
table to its first page and walks only its own: `pages_of` in
`runtime/action_key.s`. The order is counted from the first page's event and
goes round, because a cartridge with test cases puts their pages, event
0's, at the end of the boot map's table; `check_counts` in
`rm2k-snes-mapdata` refuses any other.

**A map's block is laid out by the converter**: each page's bytecode and,
behind it, its own route's commands, and the page table points at each
with 24 bits. Since 2026-10-15 **two pages with the same bytes point at the
same code**, and two identical routes too (`lay_out_code` in
`rm2k-snes/convert/`). It holds because nothing in the runtime depends on
where a page is: besides the relative jumps, nothing writes the block, and
what tells two pages apart —a parallel's saved state, the refresh, the
action key— is the page's place in the table, `page_ofs`, never its code
pointer. **A routine that compared code pointers to know which page is
running would break it.**

The declaration is a `macro_rules!`, `bytecode!`: it gives one constant per
opcode, which the compiler takes with a `use`, and the table from which
the assembling, in `advocate build`, writes `event_opcodes.inc` into the cartridge's
directory, on every build. Until 2026-10-02 the declaration was a TOML file
in `snes/protocol/`, and from it came, generated and committed, the
Rust module, the `.inc` in `runtime/` and a Python module the ABL
tests read the bytecode with; since that day none of them reads it, and
`test_abl_side.py` makes sure of it. It is in English because nothing in
there knows about this game. The compiler is in English for the same
reason, and its README says what it receives and what it answers; the
converter, `rm2k-snes-convert`, calls it twice. Until 2026-09-29 it was
`tools/port/events.py`, whose constants and models stayed for the tests, in
`tests/harness/events.py` in the ABL port. **A new opcode is declared there
and nowhere else**: the number used to be chosen by the compiler and reach
the interpreter inside `mapdata.inc`, and that is how two branches chose
the same one without git seeing anything.

**On the ROM side, a new opcode is its `.proc` and nothing more.**
`run_code`'s dispatch is a `jmp (table, x)` and the table comes from the
same declaration —the `EVENT_HANDLERS` macro in `event_opcodes.inc`—, with
a rule for the name: the handler of `OP_X` is called `op_x`, and if it
doesn't exist the ROM doesn't assemble. That requires the numbers to stay
contiguous from 0, and the declaration doesn't compile if there are gaps.
The last numbers can be of opcodes only some games use: `ONLY_WITH`, beside
the declaration, names the symbol each one needs, and the table of a
cartridge without it ends before them, so nobody else pays for their entry.
Until 2026-09-25 the dispatch was a chain of `cmp`/`bne`/`jmp`, one link
per opcode, and it was the point where two branches that each added one
collided.

**A page is emitted only if all its commands can be run.** `compile_page`
stops —`Stop::Cannot`— and the event is left without code: running half a
script would leave the game in a state that doesn't exist, and the
comparison wouldn't see it: the golden is a capture of the ROM itself. For
the same reason, an event with a condition we don't know how to evaluate is
left out entirely: without knowing which page is active, running the wrong
one is worse than running none.

A `Teleport` to a map the cartridge doesn't carry is the exception: since
2026-10-15 it does not leave the page out but becomes a box that says so,
after showing the screen if an event erased it, and the page goes on —see
[A teleport to a map not carried](../divergences/a-teleport-to-a-map-not-carried.md)—.
The converter warns, one line per map, about the missing maps it jumps to: it is
fixed from the outside, by adding the map to the ROM.

### What names an event that is not there

A command can name an event its map does not have: one deleted in the
editor, one of the map the page was copied from, or, in a common event, one
that only some of the maps that call it have. RM2k's `GetCharacter` finds
nobody and the command does nothing, so **the page goes on, as there**:
`MoveEvent`, `FlashSprite`, `ShowBattleAnimation`, `ChangeEventLocation` and
`TradeEventLocations` are nothing, their waits too; a branch on where the
event faces takes the `else`, and a `ControlVars` of its cell reads 0. The
first two since 2026-12-15 and the rest since 2026-12-18 —until then they
left the page out, and with it The Longing Ribbon's battle, which ends
placing two events that only one of its 32 maps has—. All but the animation
are in `degradations.json`, as what does nothing here: `move-skipped`,
`flash-skipped`, `placement-skipped`, `trade-skipped`, `facing-of-nobody`
and `position-of-nobody`; and a `CallEvent` to a page of nobody's, skipped
the same, `call-skipped`.

It is `nobody` in the compiler, and it answers only when RM2k would find
nobody either. These still leave the page out: a **vehicle**, which RM2k has
and the console does not; an event the console's **RAM left out** of its map
(see [Events that do not fit in the
RAM](../divergences/events-that-do-not-fit-in-the-ram.md)); and an event
named where **the compiler is not sure of the map**, whose id may be
somebody's: after a jump to a map only a variable knows, and where a page
that left its own may be on more than one. "This event" is nobody
after a jump to another map, since RM2k's frame forgets its event there.

**The map is the game's, not the frame's**: a page that `Teleport`s goes on
on the other side, and the events it names next are that map's. Which
commands those are is not their place in the list: the `else` of a branch
that jumped comes after the jump and is reached without it. So the compiler
follows every way through a page —the arms of each block, the loops, the
labels, what ends it— and knows on which maps each command is reached
(`rm2k_rules::whereabouts`, and `Followed` in `landings.rs`, which says where
each jump goes). With one, the command is compiled for it: its events, its
blocks, its panoramas, "this event" if the page never left. The route
graphics' table and the panoramas a map carries ask the same one. Until
2026-12-18 the page was walked straight down, and past the first jump it
named the other map's.

A route given after a jump counts for the map it is given on: the compiler's
scan tells the converter which events of each map other maps' pages send, what
it can make them show, and the graphics it gives them (`routes_landed`), and
`wally` hears of it as of one more page of the map. So whoever only another
map's page moves has its poses in the cartridge and a slot to walk with, and is
not painted into the background. Until 2026-12-19 it had the one pose its page
shows: The Longing Ribbon's Matthew ran up the stairs in pieces. What is left
out for lack of RAM, on a map with too many events, is chosen before that and
does not know of it.

Where a command is reached on more than one map —past the end of a branch
that jumped— only the console knows, when it runs. There the page is taken
for **its own map**, if it may not have left it: the pages that have this go
through one branch after another, each for its case, and whoever gets to a
later one did not jump. The refreshes are asked for as after a jump, and the
log says that the page may be elsewhere of whoever is skipped for it. If it
left for certain and may be on several, the last one jumped to is taken, and
a command that names an event that map does not have leaves the page out.

A jump goes where its `Teleport` says, or a `RecallToLocation` whose variable
the page itself set: with a constant, or with a `MemorizeLocation`. And a
`CallEvent` goes where its body ends, if every way through it ends on one
map. A body that may jump —a door that asks for its key— leaves the page
where it was, and a call inside a branch counts only to its end.

### A jump to a label inside a block

`JumpToLabel` goes to the first `Label` with its number, wherever it is, and
the block around that label is the hard part. RM2k keeps no stack of open
blocks, only **one number per indent** for each event running: which body a
block chose. The body that has it clears it and runs, and any other is
skipped. A jump writes nothing, so at the end of the body it lands in, whether
the next one —the `else`, the next option, a battle's other handler— runs or
is skipped depends on what that number was left at. Here those are jumps past
the block, always. So the page compiles if RM2k would skip them too:

* if the label is in the **last** body of its block, there is nothing to skip;
* if the number is **clear on every way through the page** that gets there:
  `rm2k_rules::leftovers`, which follows the same ways as above. It is what
  a jump from inside a body finds, of that block or of any other at that
  indent, since going in cleared it. The Longing Ribbon's keys jump so into
  the branch they share, and The Way's lessons into the victory of a battle
  they skip;
* if it jumps **between two bodies of one block** at an indent where the page
  wrote no number yet. EasyRPG has that one clear; RPG_RT reads what its
  memory had, so no answer is certain, and it is taken to be clear. Ib's
  flower is that, and on RPG_RT it does the same.

What leaves the page out is a jump that may find a body's number there: past
a branch that was false and had no `else`, for one, RM2k runs the `else` of
the block jumped into after its true body. No page of the thirteen games has
one. Until 2026-12-18 only the first of the three compiled, and 33 pages of
four games were left out. The rules are the ones of RPG_RT, which was asked
them under Wine that day; the test game's `jump-into-a-body` leaves the same
numbers in both.

The command codes the converter decides all this with come from liblcf and
from nowhere else: the compiler's `codes.rs` is held against the names in
Ditto's schema, which is generated from liblcf. When they were written from
memory —in the filter that recognized doors, which no longer exists— three
were wrong, and two of those were `PlayBGM` and `ChangeSpriteAssociation`:
the filter accepted as doors events that change the music and the hero's
sprite. **The comparison can't see that class of error**, because a wrong
list compiles a wrong ROM and the golden is the capture of that ROM. It is
checked by reading against liblcf, not by running.

## The mechanics that aren't an opcode

What the interpreter needs around it: who triggers a page, which one is
active, who blocks whose way, and what happens while the screen is black.
Again, the reason is in the comment of each routine.

**The ROM does the mechanics, and the table says where.** There was a time
when each of these lines was written twice, in assembly and in Python, and
the second column was the other program; that program no longer exists.
What is left outside the ROM is the converter, `rm2k-snes-convert`, and the
stages it asks —the compiler, `wally`, `rm2k-snes-mapdata`,
`rm2k-snes-screens`—, in Rust, which compile what the routine later reads:
the pages, the routes, the palettes, the glyphs. When there is something
like that, the third column names it; when the mechanic belongs entirely to the console, there is nothing to
name and a dash goes there.

And what does **not** go here anymore: a Python function nobody calls, left
as "the written definition" of what the ROM does. It is documentation
shaped like code, it doesn't run, no test touches it, and it goes stale
without anyone noticing. The reason for each mechanic goes in the comment
of its routine.

| Mechanic | in `runtime/` | who compiles it, or who measures it |
| --- | --- | --- |
| Stepping on an event, and stepping on it at the end of a forced route —a door is that: a touch page with a `Teleport` inside— | `try_touch`, `action_in_cell` | — |
| Two or more events on the cell looked at —a box pushed onto a ladder, a dog sent onto a doorway—: every one whose page has the trigger and the layer asked for fires, as RM2k's `CheckEventTriggerThere` and `CheckEventTriggerHere` do, and they run by event number; the rows and then the twins, for the bump, the step and the button alike | `action_in_cell`, `queue_by_action` | — |
| Talking to an event with the action key: the touch pages in front, the action pages under the hero and those in front, all three, and every one that queues runs | `try_action`, `queue_by_action` | — |
| Talking across a counter: with no action page answering in front and a counter on the upper layer there, the action pages of the next cell the same way, up to three cells past the one in front —the innkeeper behind the bar— | `try_action`, `counter_cell`, `step_ahead` | `PASS_COUNTER` in the block's passability, from `blocks::passability` in Wally |
| Which key a `KeyInputProc` reads —the pad's, by edge or held, with Select as shift—, and the keys the pad does not have, which never come: the numbers and the operators of RM2k 1.50's and 2003's long forms | `op_key`, `key_value` | the `KEY_INPUT_PROC` arm of the compiler, which reads each engine's layout and compiles the long forms that ask for the same keys as the short one |
| An actor's data into a variable: its HP, SP and maximums; its level and experience —the experience saturates at the word—; its attack, defense, spirit and agility with the equipment; and what it has equipped | `actor_stat` in `level.s`, `actor_stat_other` in `actor_stats.s` | the `VAR_ACTOR` operand of `ControlVars`, in the compiler; `actor_level` in `rm2k-snes-mapdata`, for an actor who never fights |
| An event's touch (trigger 2): touch from the hero's side, and an event on the hero's layer whose step the hero refuses | `queue_by_action`, `collide_with_hero` | `pages::triggerable`, in the compiler |
| An event's touch from another layer, above the hero or below him: whoever takes the step, it fires on the frame after it starts and not when it ends, if the other stands —a cell belongs to who steps on it from the step's first frame, and the hero's step ends under the page—; and again on every frame, once the page ends, while they share the cell: a held direction does not take him off it. A page with no command fires nothing and holds nobody. Two that are both in a step do not touch, nor does anybody a hero on a forced route. As RPG_RT 2000 does it, measured frame by frame | `collision_here`, before the events and the hero move, on the maps with such a page; `collision_queue` | `touches_elsewhere` in `rm2k-snes-mapdata` |
| A page waiting its turn is one bit per event, not a queue | `mark_waiting` | — |
| Which page is active, frozen until the refresh | `pick_pages`, `apply_pages` | — |
| The page's own routes, and the speed they bring. Every command of a forced one goes, in the same bytes: a switch's, a graphic's or a sound's operand after its code | `page_routes`, `animate_ev_route` | `route::own`, in the compiler; `ScannedPage::given_graphics` in Wally, for the graphics either kind of route gives |
| The speed of a route forced on an event: its current page's, drawn or not, until the route's own 28 and 29 change it, and then until the next page: the page's own route, back when the forced one ends, goes at it too | `slot_speed`, from `route_for_event`; `page_applied` | bit 6 of the pages' +13, which `page_table` in `rm2k-snes-mapdata` also gives to an event whose pages lend a route another speed, frequency, layer or facing lock |
| A page that comes under a forced route: the route walks on to its end, and `ProceedWithMovement` waits for it; the page's own route starts then, from its first command or, if it has the same ones as the page before, where that one was. What the page brings at once, with a route of its own or without one, is its speed, its frequency, its layer and its animation type, as RM2k's `SetupFromPage`; a page that always faces the same way turns the event there, in the middle of a step too, and though it draws the same as the one before. On one tick the order counts, for RM2k refreshes before each command: a route sent before its event's switch is turned on goes at the new page's frequency, and one sent after it at its own. The refresh comes here after both, so the sending notes the page the event had by then. And when a parallel page sends one, the refresh runs right after the parallels and not on the next frame, so that the page comes before the route's first command | `page_into_slot` and `page_stands`, from `apply_pages`; `page_pose_into_slot`; `resume_page` when the route ends; `parallel_sent`, from `map_events`; `page_when_sent`, from `route_for_event`, and `sent_after_page` | `follow_facing`, in `wally`: the row of who something turns follows its pages if only some fix the direction |
| A page's own route after a forced one: it goes on where it was, RM2k's `original_move_route_index`, and retries what blocks it or skips it as its own `skippable` says, where a forced one always skips. A new page starts its route, unless its commands are the same as the old one's | +29 of the slot and `ROUTE_PAGE_SKIPS`, `resume_page`; `route_keep_note` | bit 2 of the page's +13, and its family at +2 |
| The movement types —random, vertical, horizontal, toward the hero and away from him—: a route of one command that repeats, and the step it decides | `walk_choose`, `walk_blocked`, `walk_may_take`, in `walk_by_type.s`, from `ev_route_frame`; and `walk_rotate`, from `move_events`, which hands the slots to the walkers in sight | `route::own` and `ROUTE_BY_TYPE`, in the compiler |
| The route frequency, and facing the hero | `step_route`, `toward_hero`, `after_step`, `after_turn` | `wait_after_step`, `wait_after_turn`, in `rm2k-snes-mapdata` |
| Frequency goes up and down in the middle of a route (orders 30 and 31) | `step_route` | `route::min_frequency`, in the compiler |
| Diagonals, and which way they leave the character facing: an event's and, since 2026-10-14, the hero's | `cell_allowed_diag`, `face_diagonal`, `try_diagonal` | — |
| Locking the facing in the middle of a route and releasing it (orders 26 and 27): a page whose animation type fixes the direction stays locked after a 27, as RM2k's `SetFacingLocked` leaves it, and only the face orders turn it | `fix_or_speed` in `step_route`; `unlock_facing`, which asks the event's page | bit 3 of the page's +13 |
| The relative turns (16 to 20) and moving forward (11), from where the character faces | `turn_relative`, `facing_now`, `forward` and `relative` in `step_route` | — |
| On the hero, what looks at the hero looks at himself: toward is down and away is up | — | `route::on_hero`, in the compiler |
| A jump whose steps are drawn at random (8) or look at the hero (9 and 10): the side is asked each time the jump is built, so one that could not land is drawn again. Forward (11) inside a jump is refused | `accumulate_jump`, `build_ev_jump` | `route::not_in_a_jump`, in the compiler |
| Changing the graphic in the middle of a route (order 34); an event no page draws gets a hidden row if a route dresses it —unless that costs the map something of its own—, a new page undoes the change, and coming back from a battle does not | `load_route_graphics`, `change_graphic`, `page_graphic` | `Graphics` and the scan's `route_graphics`, in the compiler; `dressed_by_routes` and `loses_more`, in `wally` |
| Turning a switch on or off in the middle of a route (orders 32 and 33), forced or the page's own, with its number in two bytes after the order; inside a jump it is not run. The refresh is a `ControlSwitches`'s: see [A route's switch refreshes the pages a frame later](../divergences/a-route-s-switch-refreshes-the-pages-a-frame-later.md) | `route_switch`, from `switch_ev` and `switch_hero`; `set_switch` | `compile_route` and `route::own`, with `Page::route_switches`, in the compiler |
| Collision with events | `cell_blocked`, `event_crossable` | — |
| The graphic follows the page, and the tile rules over the terrain | `page_graphic`, `pass_with_event`, `fit_npc` | `drawable_npcs`, in `wally` |
| Whether a character that stands steps in place, bit 4 of its page's +13: by its row, or by its route's slot once it has one | `row_steps`, `still_row`, `page_pose_into_slot`, `release_slot` | `steps_in_place` and `moves`, in `wally` |
| The poses a battle or a big picture takes from the sprites: the bank brings each slot back with the pose its page has as the map loads, and each row that walks, and whoever is turned to the hero, uploads the one it showed, all of them [before the screen comes back](vram.md#the-map-comes-back-whole). The pages are not set up again | `npc_poses_forget`, `poses_back`, `row_owed` | — |
| Events drawn with a chipset tile | `load_npcs` | `drawable_npcs`, in `wally`; the sheet is drawn by `rm2k-render`, as a library of `wally` |
| The ones that are also opaque and fixed: baked into the map, with no row to draw | `build_oam` skips the hidden row | `baking::bakeable`, in `wally` |
| The teleport fade, with the map loading inside the black | `start_fade`, `fade_tick` | `fade_ramp`, and the `FADE_*` constants, in `rm2k-snes-mapdata` |
| A map's events run once before it shows, RM2k's pre-update: the common events, the map's parallel pages, the steps and the autostart marks, but not the hero, the timer or the foreground. After a teleport, inside the same map too, a new game and a loaded save, with the map's song already asked for and held on its first note, so that one the events play is the only one heard; not on the way back from a battle or a menu. A `Teleport` in it loads the next map in the same black; an `EraseScreen` does nothing; what opens a scene waits for the map to show | `black_pass`, in `enter_map.s`, from `load_requested`, and `arrival_pass` from the boot and the title; `song_hold`; `scene_waits` in `interpreter.s` | — |
| The inn's night, RM2k's `Scene_Map::CallInn`: the song fades out with the screen, the System's inn music plays once —or ten seconds— with the world frozen, and the screen comes back with the party healed and the song before it, kept apart from `MemorizeBGM`'s | `inn_phase` and `inn_tick`, in `inn.s`, from `op_inn` and `fade_tick`; `SONG_LAPS`, which `music_frame` counts | `compile_inn` and `inn_staging`, in the compiler, out of the fades, `OP_BGM`, `OP_HEAL` and `OP_INN`'s three phases |
| A message and the choice after it in one box, as RPG_RT's `CommandShowMessage` does when the options fit under the message's lines: the question typed, then the options under it and the cursor on them at once, no A in between. The lines counted are the console's box, so a translation the project's box table made longer can leave apart a choice RPG_RT joins; a face that splits the message in two asks in the second | `op_ask`, `ask_open`, `ask_tick`, `ask_lines`, and `pick_first` in `prime_line`, `msg_face_prime` and `msg_ink_char` | `questions` and `message_frames` in the compiler, `OP_ASK`; a paid inn's greeting in `compile_inn` |
| A map's parallel page that stops being its event's active one, for another or for none, starts from its first command when it is back, RM2k's `interpreter->Clear()`; a refresh that leaves it active, the menu, a battle and a teleport inside the map do not touch it, and another map forgets it | `parallel_gone`, from `apply_pages`; `one_parallel`; `clear_parallel` | — |
| A map's parallel page whose command makes another page of its event the active one stops there, the command after not run; left with no page it goes on. RM2k refreshes before each command; here the refresh stays at the start of the next frame, and after a command that changes a switch, a variable, an item, the party or the timer only the pages of the event that is running are looked at | `run_code::written`, `own_page_gone`; `PAGE_LOOK` | — |
| A choice or an `InputNumber` asked by a parallel, a common event's or a map page's: read and answered with the code and the cursor of whoever asked, the foreground's page standing still meanwhile. A parallel waits for a box that is already up, whoever's it is. Its switch off with the choice open, a common event goes on from the answer when it is back on; a map event whose page changed drops the answer and starts over; and the map changing closes it, where RM2k goes on past the choice and the console asks again on the new map | `pick_claim`, `pick_enter`, `pick_leave`, `pick_answered` and `pick_drop`, in `number_input.s`; `choice_tick`; `msg_owner` | — |
| A box over a page that waits: the box a parallel opens, a message, a choice or a number, answers the pad at once, its pauses and its closing by itself run, and the page's `Wait` counts under it; the page goes on once both are over. RPG_RT does that, the runtime of 2000 and that of 2015; easyrpg-player stops the wait under the box | `events_tick`, from `held` | — |
| A parallel's `Teleport`, `RecallToLocation`, battle, shop, inn, save, name screen or custom menu waits for the box another one has up, RM2k's `if (Game_Message::IsMessageActive()) return false;`. A parallel's box still up when the map changes closes | `scene_waits`, and its `box`, in `interpreter.s`; `pick_drop` | — |
| A paid inn's gold window, and its "Yes" greyed without the price: `Window_Gold` next to the greeting and its choice, one box, and A refused on the greyed option | `inn_gold`, `gold_begin`, `gold_vblank`, `gold_oam`, `choice_pick` and `msg_ink_char`, in `gold_window.s` | `compile_inn`, with `OP_INN`'s phases 3 and 4; `gold` in `rm2k-snes-screens`; `arrow_obj` in `rm2k-snes-mapdata` |
| The cap on chained teleports | `JUMPS_MAX` and its uses | enforced by the test game's `tests/test_jumps.py` |
| The screen turns on in vblank and nowhere else | `flush_video` | — |
| The message window, placed by HDMA where `MessageOptions` asks —top, middle or bottom, with background or without— | `build_hdma`, `msg_place`, `msg_hdma_build`, `msg_start`, `msg_ptr_next`, `msg_letter` (the DTE pairs) | `rm2k-snes-screens`, which builds it with `rm2k-render` as a library, and `Messages` and `OP_MESSAGE_OPTIONS` in the compiler |
| Text composed on the fly, with the glyphs already pre-rendered | `message_tick`, `compose_char`, `prime_line` | `font_prerender` in `rm2k-snes-screens` |
| The box typed at RM2k's pace in a window already up, its four lines blanked first: speed 1 two letters a frame, `\s[n]` one every `n / 2 + 1`; the waits in the middle —`\.`, `\!` and the second-long one, backslash and bar— and the instant text `\>` `\<` stop or hurry the typing where they are; what a frame typed goes up in the next vblank, only the cells it touched. A box drawn again with its window up is not typed. A box the foreground opens on the tick it closed the one before —an A, a `\^`, a choice, a number— takes the window still up, if it is drawn in the same place; another face changes whole in it, `face_swap_begin` in `message_face.s`. Not if the page opened a screen in between —a battle, a shop, the save menu, the name screen, a custom menu—: the window went with the map, and the box opens one with its lines blanked, `scene_waits` in `interpreter.s` | `msg_held` in `low_ram.s` and `msg_keep` in `message_place.s`; `msg_pace_begin`, `msg_pace_tick`, `msg_next`, `msg_control`, `msg_opened` and `typed_up`, in `message_pace.s` | `CONTROL` and `Messages::add_waiting` in the compiler; `Control` and `control_mark` in `rm2k-snes-text` |
| `\c[n]`, the System's text colour: the box's first colour other than 0 takes one entry of the window's palette, its ink, which one of the window's own colours gives up; another colour in the box goes with the window's nearest. Each letter is recoloured after it is composed. See [What message escapes do not model](../divergences/what-message-escapes-do-not-model.md#the-colour) | `colour` and `msg_pace_vblank` in `message_pace.s`; `msg_ink_char` in `gold_window.s` | `inks` in `rm2k-snes-screens`; `types_a_colour` in the converter, which asks for the ink with `--text-ink`; `text_inks` in `rm2k-snes-mapdata` |
| A literal backslash, RM2k's `\\`: it is a mark in the lines, like a wait, and draws the font's backslash. `\V[n]` and `\N[n]` also go through the same escapes in a choice's options and in the box before an `InputNumber` | `units` draws the mark as an ordinary letter | `backslash_mark` in `rm2k-snes-text`; `with_variables`, `with_names` and `choice_boxes` in the compiler |
| The escapes the console cannot show —`\$`, `\_`, an unknown letter, and the colour, the speed and the instant text in a box that is not a `ShowMessage`'s— are dropped with their argument, and the box compiles; each one is a `message-escape-dropped` loss in `degradations.json`. A `\^` in the middle closes the box at its end. See [What message escapes do not model](../divergences/what-message-escapes-do-not-model.md) | — | `escape_tail` and `with_wait_marks` in `rm2k-snes-text`; `Messages::take_dropped` and `Ctx::lose_dropped` in the compiler |
| The Latin-1 letters a game's boxes use, and the halves of its ExFont icons —at most 64 together— drawn with their own glyphs, after the console's 96, and the pairs after them; any other letter shown as its plain ASCII stand-in, `é` as `e`, and any other icon dropped, a `letter-plain` loss in `degradations.json`. See [Letters the font does not have](../divergences/letters-the-font-does-not-have.md) and [What ExFont icons do not model](../divergences/what-exfont-icons-do-not-model.md) | `msg_letter` reads them as any letter below `MESSAGE_PAIR_FIRST`, the second of a pair waiting plus one in `FAR_MSG_SECOND`; `compose_char` draws them from `font_pre0` to `font_pre7`, with `msg_font_advance` and `msg_font_reach` | `plain`, `exfont` and `Font::latin_letters` in `rm2k-snes-text`; `rm2k_render::exfont`; `Window::carrying`, `Messages::letters_used` and `Messages::store` in the compiler; `font_bytes_with` in `rm2k-snes-screens` |
| The items', equipment's, shop's, skills' and battle's ExFont icons: the ones the database's items and skills use, each as two glyphs after the console's 96 and `TL_FIGURE`'s place, a byte each from 129; in the menu's bank too | `tl_glyph` from `scr_pre0` to `scr_pre7` and `slot_pre0` to `slot_pre7`, with `font_advance` and `font_reach` | `screen_icons`, `glyphs_after` and `text_inks` in `rm2k-snes-screens`; `Texts::add` in `rm2k-snes-mapdata` |
| An actor's name in a message, `\N[0]` and a renamed actor's `\N[n]`, written when the box opens; the others are baked. `ChangeHeroName` picks one of the game's names, which every screen that draws a name asks for: see [What names in messages do not model](../divergences/what-names-in-messages-do-not-model.md) | `msg_name_mark`, `actor_name_txt`, `actor_name_row_now`, `actor_name_row_saved`, in `actor_names.s` | `NAME` in `messages.rs`, `with_names` and `OP_CHANGE_NAME` in the compiler; `name_txt` and `name_actor` in `rm2k-snes-mapdata` |
| `ChangeActorFace`: which of the game's faces an actor carries, the database's or one a `ChangeActorFace` gives, all of them in ROM; the pause menu and the actor choice show the one it carries, the slot screen the one in the save, and it travels in the save right before the names. A game that changes no face carries no byte, no table and no handler in bank 0 | `actor_face_now`, `actor_face_saved`, `change_face`, in `actor_faces.s`; `face_show` and `face_art_show` in `slots.s` | `actor_faces` in the compiler's indices and `OP_ACTOR_FACE`; `actor_face_art` and `face_actor` in `rm2k-snes-mapdata` |
| Boot always lasts the same | `BOOT_FRAMES` | run by `Session` in `tests/harness/console.py` in the ABL port |
| Lost frames are counted | `count_lost` | read from WRAM by `Session.lost_frames` |
| Music doesn't wait for the loop: it goes in a vertical IRQ | `irq_music`, `IRQ_LINE` | — |

What makes the loop fit in one frame —FastROM, the precomposed glyphs, the
product table of the flash, the cheaper rain— doesn't change what is drawn
or when, and so it is checked without touching anything else: the goldens
and the tests come out the same.
