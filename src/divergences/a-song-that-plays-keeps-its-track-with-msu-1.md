# A song that plays keeps its track with MSU-1

## What

In RM2k a `PlayBGM` of the song that is already playing changes its tempo
or its balance on the spot and the song goes on: easyrpg-player's
`Game_System::BgmPlay` restarts nothing when only those are others. So does a map whose own
song is the one playing, at another tempo or balance.

An MSU-1 track plays at one speed, 44.1 kHz, and has one volume for its two
sides, so with the MSU-1 a song has a track at each tempo and balance the
game asks for, and the one that plays is chosen when the song starts. **A
change of either on a song that plays is not heard until the song starts
again**: after another song, a battle, an inn or a save. Then it is the
track of the ones last asked for.

**A game can name songs whose balance does start them over**, in its
project's `[music] balance_starts_over`: asked for on another side, such a song
starts from its beginning there, with the fade-in it was asked for with.
RM2k would go on from where it was. Another tempo alone still waits.

Without the MSU-1, the SPC700 plays a MIDI at the tempo and the balance
asked for, and changes them while it plays, as RM2k does. The volume is not part of this: a
track follows it at once.

## Where it is seen

Vampires Dawn's escape from map 176: taking the magical key starts
`MW-Battle` at 60, and a parallel page asks for it 10 faster every sixteen
seconds, up to 150. The song goes on at the tempo it started at for as long
as nothing interrupts it. Map 172, the way out, has a song of its own;
after it `MW-Battle` starts again with 140 asked for, and at 140.

LISA: The First's first house: the TV, heard from the hall, is on the left,
and the game puts it in the middle as one walks into its room. LISA names it,
so it is where the game asks on both sides of that door, and the broadcast
starts again each time one crosses it, with the game's two seconds of
fade-in.

## Why

The MSU-1 cannot change tracks and go on: its registers take a track number
and no position, and resuming goes on only with the track that was stopped.
So a change on a song that plays is either not heard or a new start.
Starting the new track from its beginning was tried on that escape, and
taro, on 2026-12-17, found it unlistenable. What each game asks for was
measured in the task, [A recording's MSU-1 track plays at tempo
100](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-recording-s-msu-1-track-plays-at-tempo-100.md).

The balance of a song a game names is the other way round: a TV one walks
towards is a broadcast and not a tune, and which side it is on is what the
scene is about. taro chose it for LISA on 2026-12-19, over leaving it on the
left or in the middle everywhere: [its
task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/lisa-s-tv-stays-on-the-left-in-its-own-room.md).
It is a list by song because the same restart ruined that escape's music.

Each tempo and balance is the whole song once more on the card. `advocate build` says
what they add when it makes the tracks, and warns of each song with many:
`MANY`, in rm2k-snes-audio's `tempos.rs`, is how many.

## When it stops being enough

When a song's change of tempo, with nothing else in between, is what a
scene is about.
