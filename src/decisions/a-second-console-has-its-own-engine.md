# A second console has its own engine

From taro, on 2026-12-27, after a day in which A Blurred Line was brought to
the Nintendo 64 as far as its SNES port had been played.

## What

The Nintendo 64 is a second console of The Advocate and not a project apart.
It lives in `rm2k-n64/` of the-advocate, beside `rm2k-snes/`, with **an engine
of its own**, in C on libdragon. The two share what knows RPG Maker and no
console —`rm2k/`— and the games' projects: a port's `data/`, with its edits,
is one, whichever console it is built for.

## Why

- **The SNES's runtime is made around limits the Nintendo 64 does not have**:
  palettes, video memory, sprites on a line, banks. A layer common to both
  would complicate the two and save neither anything.
- **A project apart would copy what they do share**, the reading of the games
  and their edits, and keep it twice.
- **The tests are worth sharing too.** The playthroughs written for the SNES,
  played on the Nintendo 64, found faults of that engine nobody had seen.

## How it applies

- `rm2k-n64/` depends on `rm2k/` and never on `rm2k-snes/`, nor the other way
  round: `tests/test_layers.py` guards it for the Rust projects.
- What both need goes to `rm2k/`.
- What is one game's goes with its port, as for the SNES.
- **A game whose edits are only the SNES's is played without them**: its
  `n64.toml` says `data = "original"`. Desert Nightmare is one: its nights, its
  message box and its titles were changed for what that console cannot draw. An
  edit made because the game asked for it stays in `data/`, for both.
