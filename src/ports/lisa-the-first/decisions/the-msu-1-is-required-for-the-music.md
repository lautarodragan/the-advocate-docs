# The MSU-1 is required, for the music

## What

**LISA: The First requires the MSU-1**: its project file says `[rom] msu =
"required"`, and without the `.msu` the cartridge shows a screen that says
so and does not start.

It is not for room, as [Vampires Dawn's
is](../../../decisions/the-msu-1-is-required-only-when-the-rom-does-not-reach.md):
the game fits in the ROM, and since what goes to the `.msu` is the fewest
pieces that make the rest fit, none goes. What the `.msu` carries is what it
carries for every game.

## Why

Every one of the 21 songs the game plays is a recording, an MP3 or a WAV.
The SPC700 plays MIDIs, so without the MSU-1 the game had its sounds and no
music at all, and nothing told the player that anything was missing. The
other ways were to leave it silent, or to have someone make a MIDI for each
song: a sax and noise loops that no MIDI would stand in for. taro chose
this one on 2026-12-16, in
[`lisa-the-first-its-music-is-recordings-only`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/lisa-the-first-its-music-is-recordings-only.md).

## How it applies

- **The tracks have to be there too**, the `.pcm` files next to the `.sfc`
  and its `.msu`. The boot asks for the `.msu` and not for them: with the
  `.msu` and without the tracks the game starts, and is silent.
- **It stays required even though the game fits**: what would make it
  optional again is music the SPC700 can play, not room.
