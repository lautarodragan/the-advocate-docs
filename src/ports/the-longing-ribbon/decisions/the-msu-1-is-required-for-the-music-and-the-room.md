# The MSU-1 is required, for the music and the room

## What

**The Longing Ribbon requires the MSU-1**: its project file says `[rom] msu =
"required"`, and without the `.msu` the cartridge shows a screen that says
so and does not start.

It is for both reasons a port has had until now: the music, as [LISA: The
First's](../../lisa-the-first/decisions/the-msu-1-is-required-for-the-music.md),
and the room, as [Vampires
Dawn's](../../../decisions/the-msu-1-is-required-only-when-the-rom-does-not-reach.md).

## Why

- **Its 32 songs are WAVs.** The SPC700 plays MIDIs, so without the MSU-1
  the game had its sounds and no music. A third way was open, to loop the
  short ambiences in the SPC700 as samples, a kind of song the tools do not
  have; the music proper, up to 79 seconds a loop, does not fit that way.
- **Its pictures and its maps fill the 8 MB.** The survey's build, with two
  maps out and a good part of the pages not compiling, already took 119 of
  the 126 data banks. Required, the packing sends what does not fit to the
  `.msu`.

taro chose it on 2026-12-16, in
[`the-longing-ribbon-without-the-msu-1-is-silent-and-the-cartridge-is-full`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-longing-ribbon-without-the-msu-1-is-silent-and-the-cartridge-is-full.md).

## How it applies

- **The tracks have to be there too**, the `.pcm` files next to the `.sfc`
  and its `.msu`. The boot asks for the `.msu` and not for them: with the
  `.msu` and without the tracks the game starts, and is silent.
- **The room alone would not make it optional again**: even if the game fit,
  it would be silent.
