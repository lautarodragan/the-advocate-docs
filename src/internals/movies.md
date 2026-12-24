# Movies

RPG Maker 2000's `PlayMovie` plays a video file of the game's `Movie/`
folder over the screen, and the page waits for it. The console plays it
from the MSU-1: **the pictures from the `.msu`, through the data port, and
the sound as a track**. Without the MSU-1 the movie is skipped and the page
goes on, which is what every cartridge did until 2026-12-23; see [a movie
plays in the middle, at the size that
fits](../divergences/a-movie-plays-in-the-middle-at-the-size-that-fits.md)
for what differs from RM2k when it does play.

The player came out of an experiment, a ROM of its own that played a clip
on the console —the task
[`an-msu-1-video-player-tried-on-ib-s-storybook`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/an-msu-1-video-player-tried-on-ib-s-storybook.md)
has what it measured there—, and went into the tools with
[`playmovie-plays-the-movie-from-the-msu`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/playmovie-plays-the-movie-from-the-msu.md).

## What a project says

```toml
[movie]
width = 224     # whole tiles, and centred: a multiple of 16, up to 256
height = 144    # a multiple of 8
fields = 2      # the console's fields a picture lasts: 2 is 30 a second
```

**Without `[movie]` no movie is played**, and nothing changes for the game:
its `PlayMovie`s are skipped, and it does not need `ffmpeg`. The section is
what asks for them because nothing else can choose the size: a bigger
picture is a slower one, and which is worth more depends on the movie. Every
movie of the game plays at that size and rate.

A size that does not fit stops the build, saying which of the two limits
below it breaks and by how much.

## How a picture gets to the screen

The picture is in the middle of the screen, in mode 3 on BG1 —8 bits a
pixel, 256 colours of its own—, with black above and below. From the line
under it to the line above it in the next field nothing of it is drawn, so
**the screen is off there and VRAM takes a DMA straight from the MSU-1's
data port**, `$2001`, some 165 bytes a line.

A whole picture does not fit in one of those gaps. So it goes up in
**parts**, one a field, as many as the fields a picture lasts; and the parts
before the last must not touch what is on the screen, so each has **two
places** in VRAM, used in turn. The last part has **one**: while it goes up
the screen is off, and by the time it is back on the new picture is the one
shown. Right behind it, in the same gap, go the picture's palette and the
change of tilemap —there are two, fixed, one for each place—. No field shows
a mix of two pictures, and what VRAM holds is one picture and all but the
last part of another.

**Two limits follow**, and `Layout::new` in `rm2k-snes-movies`, in
the-advocate, is where they are computed:

* **the lines**: each part, with its share of the palette, has to go up in
  the lines a field leaves without picture, 262 less the picture's height.
  A line carries 165 bytes of DMA; what the player does around each row of
  tiles and around each part is added as two measured constants, and the
  test game holds them by playing the widest size at thirty pictures a
  second, 256x144, and reading how many lines its longest part took.
* **VRAM**: one picture and all but the last part of another, under the two
  tilemaps at the top.

At thirty pictures a second —two fields each— the lines are what limits:
224x144 and 256x144 fit, and 192x160 for a 4:3 movie. At twenty, three
fields, VRAM is: 224x160, 192x184. At sixty, one field, 224x104.

## The stream

`rm2k-snes-movies` makes it: `ffmpeg` decodes the file, takes **one picture
every so many of the console's fields** —60.0988 a second, not the movie's
own rate, so that the pictures cannot drift from the sound: a movie at 30 a
second repeats one picture every twenty seconds or so— and scales it; each
picture goes down to 15 bits and then to 255 colours and black with
Adeleine's `merge_least_visible`, one picture at a time, and each pixel
takes the nearest of the colours left. Nothing ties one picture's colours
to the next one's.

A movie is one entry of [the `.msu`](the-msu-file.md#the-movies):

```text
the two tilemaps        4,096 bytes, as they go to VRAM
and for each picture:
  for each row of tiles its number, two bytes, high first,
                        and its tiles, 64 bytes each
  the palette           its number, and 512 bytes
```

**The numbers count every row and palette of the movie from 0**, and are how
the ROM knows that what it read is what it asked for. The FX Pak serves the
data port from a 16 KB buffer it refills from its card in halves as they are
read (`src/msu1.c` of its firmware), and if the card falls behind the
console reads what was there 16 KB before, without a word. No emulator does
that.

The conversion is minutes of work for a movie of a few minutes, so its
answer is kept in [the conversion
cache](pipeline.md#the-conversion-cache), under the movie's bytes, the size
and the rate, `ffmpeg` —its binary and what it says its version is— and the
code of `rm2k-snes-movies` and of Adeleine.

**The sound is an MSU-1 track**, made with the songs' by `rm2k-snes-audio`'s
`tracks.rs`: the file's sound decoded by `ffmpeg`, at its level, and cut or
padded with silence to what the pictures last. The movies' tracks are
numbered from 1000, by the movie's place among the game's, far from the
songs', which count from 1; a build whose songs' tracks got there would
stop. A movie without sound gets no track.

## In the cartridge

The event compiler turns a `PlayMovie` of a movie the game ships into
`OP_MOVIE`, with the movie's place among the ones the cartridge's pages
play; a `PlayMovie` of a file that is not there, and every one in a project
without `[movie]`, is skipped as before, with its line in the build's
report. The music's stage, which writes the `.msu`, puts each movie's entry
in it and a row of `movie_table` in ROM: where the entry is, and what
`Layout::record` says of it —how many pictures, the track, the parts, their
rows and their places in VRAM, the line under the picture—.

**Only a cartridge that plays a movie carries the player**: `MOVIES`, how
many it plays, is what `runtime/movie.s` and the opcode's entry in the
dispatch table are assembled under. A game without movies pays nothing.

## Playing it

`movie_play`, in `runtime/movie.s`:

* **Asks whether the `.msu` is this cartridge's**, as the battle's
  backdrops do. If not, it returns having touched nothing, and the page
  goes on.
* **Stops the song**, if one sounds, and notes it: it comes back when the
  movie ends, from its start, at the level it had. A song a `FadeOutBGM`
  already cut does not come back, and one still fading is cut there.
* **Takes the screen**: BG1 alone at 8 bits, the two tilemaps, the port at
  the movie's entry, and the track loaded and waiting.
* **Takes the vertical IRQ** from the music, at the line under the picture,
  with interrupts masked: a `wai` wakes on it and nothing vectors. That
  line is the clock. The NMI goes on counting fields, which is how a field
  that was lost is known.
* **Each field, a part**: the screen off, its rows from the port —each
  number read and compared first—, and the screen back on. After a
  picture's last part, the palette and the tilemap of the place just
  filled. **The first picture shown starts the track**, so its first sample
  goes with it.
* **The screen comes back on in the horizontal blank.** Anywhere else in a
  line the PPU has not fetched that line's tiles, and draws what its
  registers held until the next ones arrive: on the console and on Mesen, a
  dash above the picture that changes colour; snes9x and bsnes do not show
  it.
* **When it ends** it gives the line back to the music, puts the map back as
  after a battle —it took all of CGRAM and most of VRAM—, and starts the
  song it stopped.

**A picture that is late is not shown.** Each picture has the field it is
due in, counted from the first one; if the field that comes is past it
—after anything that took longer than a field—, the pictures up to where
the sound will be by the time a seek is done are skipped, the port is sought
to the first one that can still be on time, and the one on the screen stays
until then. So the pictures catch up with the track and never drift from it.
A row or a palette that comes with the wrong number does the same at the end
of its picture, since the port is then somewhere the count does not say.

The movie cannot be left with a button: RPG_RT's cannot either.

## How it is tested

The test game has a movie made for it, `Movie/Countdown.avi`, four seconds
generated by `tests/movie_clip.py` out of nothing but `ffmpeg`: each picture
carries its own number as eight squares, and once a second the picture
flashes while the sound, silent otherwise, beeps. `tests/test_movie.py`
plays it on `release` with its `.msu` and tracks beside it, on snes9x and on
bsnes:

* every field of the movie is compared, at 15 bits, with the pictures the
  `.msu` carries, decoded by the format's rule: each field shows one whole
  picture, each picture for its two fields, in order, none missing;
* the frame each flash appears in is compared with the frame its beep
  starts in, by the sound the core gives;
* the lines the longest part took are under the ones a field has without
  picture, at the size with fewest to spare;
* a `.msu` with one row's number damaged: that picture is shown, the ones
  that cannot be in time after the seek are skipped, and from then on every
  picture is on the screen in the fields it would have been;
* the map and the song come back; after a fade and with the screen erased
  the pictures are seen all the same and the silence stays;
* without the MSU-1, or with another build's `.msu`, the page goes on.

**What no test covers**: the FX Pak's card falling behind, which no emulator
does —the damaged `.msu` reaches the same code by another door—; a seek
that takes time, which only Mednafen's module with MSU-1 and the console
have; and the dash above the picture, which the two cores of the suite do
not draw either way. Those are seen on the console.
