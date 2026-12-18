# How it is tested

Nothing is considered right because it looks right. A test builds a
cartridge, runs it in an emulator, and **compares the screen pixel by
pixel at 15 bits**, which is the console's real color depth, against a
frozen capture (a *golden*).

Three rules come with that:

- **Changing a golden is deliberate.** It goes into version control, it is
  looked at, and the commit says why the picture changed.
- **A golden catches regressions, not birth defects.** A feature that is
  wrong from day one bakes its bug into its golden. What balances that is
  someone actually playing the game.
- **Two emulators, compared to each other.** One of them starts with
  garbage in work RAM and the other with zeros, so a difference between
  them means the ROM reads memory it never wrote.

## The test game

Most of those tests live in A Blurred Line's suite and test what RPG Maker
2000 does, using that game as a stage. They are moving to a game of our
own, in the-advocate, built from text with free assets and run with `just
test-game`; where that stands is [its progress
page](progress/the-test-game.md).

It runs in several processes at once, as the ports' suites do: half the
machine's threads unless `PROCESSES` says how many, and `PROCESSES=0` in
series, which is what a debugger needs. So no case leans on another having
run before it.

## The other games

A Blurred Line's suite runs only A Blurred Line, so a change to the tools
could break another port without anyone noticing. The root of
the-advocate-ports has a `justfile` of its own for that:

    just boot            # every port but A Blurred Line
    just boot -k sunset  # one of them

For each game it builds the cartridge from its `advocate.toml` —only if
it is stale— and plays it in snes9x and in bsnes until the player has
control: it presses A every few ticks while an event page runs, which goes
through the title screen, the intro, the messages and any question by its
first option. It fails if the game does not build, if the player never gets
control, if that happens on another map than the one recorded in the test,
if the hero cannot walk, or if the two emulators disagree. Beyond that it
does not look at how the maps are drawn: goldens of seven games would bake
their birth defects in and multiply what has to be reviewed.

The exception is the painted maps of Sunset Over Imdahl, the only game with
any: they are the only path of the engine A Blurred Line never runs, so a
square and a bar have goldens, still and walking with the camera moving.

It is not part of A Blurred Line's suite —one game alone takes a couple of
minutes to build from scratch—: it is run before handing a build over, or
after a large change to the tools.

## The dump's round trip

What makes a game's `data/` the game, and not an approximate reading of
it, is that Ditto writes back from it the very bytes it read: `data/`
exported gives every `.lmu`, `.ldb` and `.lmt` equal to the one it came
from. It is asked from two sides:

- **Ditto reads what Ditto writes**: `advocate`'s
  `the_test_game_comes_back_through_the_editor`, a test of the crate that
  calls the library —no test runs a binary of ours, taro's since
  2026-11-25—. The test game's `src/`, a dump written by hand, exported,
  imported and exported again gives the same RPG Maker files byte for
  byte, and importing those again the same `data/`. It runs in CI, with
  `just test`, where no one else's game can go.
- **Ditto reads what RPG Maker wrote** —2003 too—: Ditto's corpus tests,
  over the game `DITTO_CORPUS` names, unzipped, which unpack it and pack
  it back from both views. They run by hand, one game at a time, when
  Ditto changes: CI has no game. **A port's `just dump` does not check it**:
  until 2026-12-12 every `advocate import` packed the exact dump it left
  in `build/exact/` and compared it with the game, so each port's dump
  proved it on its game every time `data/` was written; that day the
  exact dump went, since nothing else read it, and with it that check
  (taro's: [`advocate-import-writes-an-exact-dump-nobody-reads`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/advocate-import-writes-an-exact-dump-nobody-reads.md)).

Until 2026-11-25 both were a `test_round_trip.py`, one in `just test-game`
and one in the ports' `just boot`, once per game; until 2026-11-27 the
recipes ran `ditto unpack` and `ditto pack` and compared the files
themselves; until 2026-12-12, `advocate import` itself.

**The way through the editor** —a port's `data/` exported as RPG Maker's
files and imported again, see [The
tools](tools.md#a-ports-game-in-rpg-maker-and-back)— is held by tests of
the crates, which need somebody's game and skip without it, as Ditto's
take theirs from `DITTO_CORPUS`: Ditto's directory round trip packs each
game from both views and compares them with the original, and `advocate`'s
`through_the_editor` tests take a port's `data/` in `EXPORT_DATA` and its
game unzipped in `EXPORT_GAME`, and check that `data/` comes back
identical and that every file of the game the port did not edit comes back
byte for byte. They run by hand, one game at a time, when Ditto or
`export` change: CI has no game.

Ditto's own tests ask the same of the library, over whatever game
`DITTO_CORPUS` names: see its README.
