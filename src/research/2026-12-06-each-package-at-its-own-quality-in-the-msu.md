# Each package at its own quality, in the `.msu`

> **Snapshot from 2026-12-06**, at the-advocate `5e6839bf` and the ports
> `e09c0013` (branch `chaja-msu-samples` in both). Measured by Chajá for
> [`every-audio-package-at-its-own-quality-in-the-msu`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/every-audio-package-at-its-own-quality-in-the-msu.md),
> on A Blurred Line's `release`, in the emulator. The console's timing is
> not measured here: it is taro's, by eye and ear, on the FX Pak.

## The question

taro, after the measurement of
[`abl-s-first-copies-could-stop-being-frozen-at-92`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/abl-s-first-copies-could-stop-being-frozen-at-92.md):

> directamente quiero que implementen la version que guarda todos los
> paquetes en buena calidad en el msu. quiero escuchar si un rom con msu
> pero sin PCMs se puede escuchar bien […]
>
> Hace más opcionales a los PCM, que son lo que más pesa y lo más
> molesto de distribuir.

That is: a ROM with its `.msu` and **no `.pcm` tracks**, where the SPC700
plays all the music and every audio package uploads from the `.msu` its own
version of its music's samples, as good as its ARAM allows, instead of the
cartridge's one bank.

## What was built

Behind `[music] samples_per_package_in_msu`, off by default; see "Each
package's own samples, from the `.msu`" in [the audio](../internals/audio.md)
and [the `.msu` file](../internals/the-msu-file.md). In short: the
directory numbers stay the bank's —the streams and the sound tables do not
change—, and what changes is which version of each entry is in ARAM and so
the pitch every note is written with, which the IRQ multiplies by the
version's rate over the bank's. Each package's music is allocated alone, as
the bank allocates the cartridge, and its budgets go by 24 steps per
octave, so neighbouring packages land on the same bytes and a door between
them keeps the entry. The ROM takes them only with its `.msu` and no
tracks.

## What it measured

All on A Blurred Line's `release`, built with the key and without it from
the same commits; without it, the ROM and the `.msu` are byte for byte
those of the tools before the change.

### What it weighs

| | without | with |
|---|---|---|
| the `.msu` | 9,541,888 B | 12,404,992 B |
| versions (rows of `sample_table`) | — | 341, 831,276 B distinct |
| free data banks | 1 | 0 |
| bank 0 free | 2,859 B | 2,800 B |
| bank 1 free | 691 B | 667 B |
| `FAR2` free | 2,056 B | 1,181 B |
| far RAM | — | 0: `FAR_VID` and the scratch live in a gap of `FAR_MUSIC` |

The `.msu` grows by 2.9 MB because a package's run carries every version
it uploads, and two packages that want the same version each carry it, so
that a package reads its run in one pass. Of those 2.9 MB, 0.8 are
distinct. The data bank goes to `sample_table`'s rows, `msv_first`,
`msv_factor`, `msv_pkg` and `msv_list`.

### The rates

Today's rate is the bank's for that sample; with the versions, the rate of
the version each package uploads. In kHz, over (song, directory entry):
each sample of each song, counted once per song.

| | mean | floor |
|---|---|---|
| today, per (song, key) | 15.6 | 5.9 |
| today, per (song, entry) | 15.9 | 5.9 |
| versions, the worst package of each (song, entry) | 19.7 | 6.3 |
| versions, the mean of its packages | 20.4 | 6.3 |
| versions, per (package, song, entry) | 20.9 | 6.3 |

Against today, in the worst package of each of the 899 (song, entry):
432 go up, 127 go down and 340 stay within 50 Hz. The ones that go down
are songs today's bank favoured: it gave its spare room in two rounds of
copies to the samples that lost the most, and a package allocated alone
shares its room evenly. The worst, `brcklayr` in package 217, one sample
23.3 → 13.3 kHz; `hzstream` in Talan's Pad, 16.1 → 15.6 on average, while
in the Trash Dump and the Delcentric Factory it goes to 22.2.

### The doors

Frames in snes9x from the door until the next map's first tick: today
without the `.msu`, today with it (no tracks), and with the versions. The
emulator charges nothing for a seek, so this is what the extra reading
costs, not what the FX Pak's seeks do.

| door | today | today, `.msu` | versions |
|---|---|---|---|
| 7 → 9 | 109 | 84 | 159 |
| 12 → 7 | 75 | 75 | 98 |
| 47 → 38 | 87 | 87 | 92 |
| 17 → 12 | 84 | 83 | 106 |
| 58 → 57 | 80 | 76 | 93 |
| 9 → 11 | 83 | 83 | 106 |
| 19 → 20 | 89 | 84 | 122 |
| 20 → 21, KSSMKEND starts | 90 | 90 | 93 |
| 8 → 11 | 83 | 83 | 103 |
| 11 → 12 | 93 | 83 | 120 |
| 28 → 26, KSSMKEND starts | 90 | 89 | 92 |
| 18 → 19, Gaden starts | 78 | 93 | 132 |
| 21 → 26, KSSMKEND goes on | 77 | 77 | 88 |
| 26 → 21, KSSMKEND goes on | 77 | 78 | 78 |
| 19 → 18, Gaden goes on | 81 | 75 | 142 |
| 21 → 20, KSSMKEND goes on | 88 | 84 | 119 |
| 18 → 17, Gaden goes on | 83 | 83 | 104 |

From 0 to 67 frames more. No sample a song was playing was lost after a
door in any of them. The boot also takes about 60 frames more: the first
package's versions.

### Where it breaks

* **ABL has no data bank left** with it on; the next table that grows
  does not link. Turning it on for a game is a choice against its ROM.
* **`sample_table` in one bank**: seven bytes per row, the bank's and the
  versions'; over 64 KB the converter refuses.
* **A byte per version**: `FAR_VID` and `msv_list` hold up to 254
  versions of an entry, and `FAR_VID` up to $100 music entries (the
  assembler refuses more).
* **A factor up to `$7FFF`**: a version at most eight times the bank's
  rate. A pitch that goes over `$3FFF` drops an octave, as the bank's own
  notes do.
* **The FX Pak's seeks**: not measured. A package whose versions are
  spread over its run seeks once per gap of 8 KB or more; at some 48 ms
  per seek, a package with many could take seconds at a door.
* **With tracks it gives nothing**: the songs come from the tracks, and
  the effects' own versions stay the better use of the `.msu`.
