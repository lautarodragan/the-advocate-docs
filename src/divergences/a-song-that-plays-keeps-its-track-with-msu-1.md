# A song that plays keeps its track with MSU-1

## What

In RM2k a `PlayBGM` of the song that is already playing changes its tempo
on the spot and the song goes on: easyrpg-player's `Game_System::BgmPlay`
restarts nothing when only the tempo is another. An MSU-1 track plays at
one speed, 44.1 kHz, so with the MSU-1 a song has **a track at each tempo
the game asks for, three at most**, and the one that plays is chosen when
the song starts. Two things follow:

- **A tempo-only change is not heard.** Another track would start the song
  from its beginning, which is further from RM2k than the old tempo. The
  ROM notes the tempo, and the next time the song starts —back from a
  battle, on a map with another song and back, from a save— it starts with
  the track of the last one asked for.
- **A song asked for at more than three tempos plays at the nearest of
  its three.** They are the ones that leave the commands that ask for it
  closest to their tempo, all together.

Without the MSU-1, the SPC700 plays a MIDI at the tempo asked for, and
changes it while it plays, as RM2k does. The volume and the balance are not
part of this: a track follows both at once.

## Where it is seen

Vampires Dawn's escape from map 176: taking the magical key starts
`MW-Battle` at 60, and a parallel page asks for it 10 faster every sixteen
seconds, up to 150. Its tracks are at 80, 110 and 140: the song starts at
80 and goes on at 80 for as long as nothing interrupts it. Map 172, the way
out, has a song of its own; after it `MW-Battle` starts again with 140
asked for, and at 140.

## Why three, and why not the SPC700

Both are taro's, on 2026-12-16. Each tempo is the whole song once more on
the card, and the songs with more than three are the ones whose tempo moves
in steps while they play, where the steps between would not be heard
anyway. The SPC700 could follow a MIDI through its steps with the MSU-1 on,
but few songs that change while they play are MIDIs, and their samples do
not always fit beside the map's effects.

What each game asks for was measured in the task, [A recording's MSU-1
track plays at tempo
100](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-recording-s-msu-1-track-plays-at-tempo-100.md).

## When it stops being enough

When a game has a song that plays uninterrupted through a change of tempo
that matters, or uses one at four tempos that each stand on their own.
`MOST`, in rm2k-snes-audio's `tempos.rs`, is the three.
