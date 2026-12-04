# Where a cold build spends its time

> **Snapshot from 2026-12-04**, at the-advocate `0b9a27d1` and the ports
> `300d21d1`. Measured by Carpintero for
> [`where-a-cold-build-spends-its-time`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/where-a-cold-build-spends-its-time.md).
> The machine: a laptop with 16 hardware threads (8 cores). Sampled
> every second in the last Vampires Dawn run, with the 16 threads busy
> they ran at 3.4–3.9 GHz (3.5 on average), and with one to three busy
> the fastest core at 4.0–4.6 GHz (4.4 on average): near the chip's
> turbo, not throttled below its base clock, though the fans run near
> their maximum through any build. The runs the numbers come from had
> the machine to themselves, unless marked.

## The question

taro, after a Vampires Dawn build with the cache thrown away:

> el build tardó bastante. Hay alguna oportunidad de optimización
> significativa? O el tiempo de CPU es por la complejidad intrínseca del
> proceso?

**The answer is the first.** A cold build of Vampires Dawn's `release`
takes 35 minutes, and for 28 of them at most three of the sixteen
threads are busy: two of Wally's map conversions, which convert the same background
again and again, keep the build waiting. Without those repeats the
same build would take about 8½ minutes, and with three other things
below, about 6. What is left after that is mostly the work itself.

## How it was measured

Nothing here could sample a running process —neither perf events nor
`ptrace` were allowed where it ran—, so the measuring is **timing
spans**: a start and an end, per thread, written to a file, around each
phase of the converter, each stage call (with the map), and inside Wally
each `convert_with`, each `layered` and the pieces of a background's
conversion. They were a patch on the-advocate for this measuring, and
were not committed. The CPU of the whole process tree was
sampled every second beside them.

A cold build is `just build` in the game's directory with an empty
`--cache` of its own: every stage runs, every song's volume ceiling is
played, `ca65` assembles. The instrumented runs took the same time as
the plain one —2,169 s, 2,130 s and, after everything else, 2,162 s,
against 2,132 s— and the three gave the same ROM. Between runs the
numbers below move by 1–3%.

## Vampires Dawn: the whole

**2,132 s wall, 8,149 s of user CPU, 9.5 GB at its peak**: on average
3.8 threads of 16 busy. The CPU of the process tree, second by second:

| seconds | threads busy | CPU-s |
|---|---:|---:|
| 0–68 | 1 | 68 |
| 70–206 | 16 | 2,144 |
| 211–311 | 10 → 5 | 601 |
| 312–966 | 3 | 1,960 |
| 967–1918 | 2 | 1,902 |
| 1919–1992 | 1 | 74 |
| 1998–2080 | 16 | 1,289 |
| 2082–2132 | 1 | 50 |

And by phase, from the spans (wall time):

| phase | s | threads |
|---|---:|---|
| reading the game, the scan, the windows | 3.4 | 1 |
| preparing the maps —the map's big pictures— | 62.3 | 1 |
| **Wally, every map** | **1,958.4** | 16, then 3, then 2 |
| compiling the events | 2.8 | 1 |
| the screens | 4.8 | 1 |
| animations, scenes, emission, the rest | 2.5 | 1 |
| the music —85 s of it the volume ceilings— | 88.3 | 16 |
| bank packing | 1.2 | 1 |
| `ca65` | 42.6 | 1 |
| `ld65`, the checksum, the space | 2.0 | 1 |

Wally's maps are 92% of the wall time and 85% of the CPU. Everything
before and after them is 170 s.

## The maps

The converter hands Wally 443 requests —438 maps and 5 ChipSet
variants— on 16 workers. They sum 6,797 s of CPU; spread perfectly they
would take 425 s. They take 1,906 s because **one request is 1,842 s**:

| request | s |
|---|---:|
| map 1 | 1,842 |
| map 1, with ChipSet 90 | 1,773 |
| map 28, with ChipSet 71 | 749 |
| map 179 | 219 |
| map 181 | 216 |
| map 165 | 134 |
| map 128 | 129 |
| map 28 | 127 |
| the other 435 | 1,608 |

The three dearest are 64% of Wally's CPU, and the phase lasts as long as
the dearest one; ordering the requests dearest first would not help,
since a single request is the floor.

### Why a map costs half an hour

A map that does not fit is tried again, whole: plain, sharing slots,
with a cache of slots, with fewer still events animating, without its
battle animation, and with its background fused up to four times, each
of those again with all the others —see `convert_fitting` in Wally's
`map.rs`—. Map 1 is 34 such conversions per request, 54 s each. And
each one asks for its background —`layered`— two to four times, the
first two being the same request whenever nothing is baked: what the map
is without its decoration, and the decoration's reference to compare
against.

None of the ways of laying out the slots changes the background, so the
same `layered` comes back for each. Each span carried a hash of its
request:

| | calls | distinct | s |
|---|---:|---:|---:|
| `layered`, every map | 3,578 | 1,379 | 6,674 |
| of it, repeats on the same map | | | **5,497** |
| map 1, one request | 102 | 4–5 | 1,842 |
| map 28, its variant | 104 | about 13 | 749 |

Adeleine's reductions are already remembered per map, since 2026-11-28;
everything else in `layered` is not. Taking the repeats out of each
request and scheduling the rest as the converter does: **Wally's CPU
goes from 6,797 s to 1,506 s, and the phase from 1,906 s to 290 s**
(237 s if the dearest go first). The whole build, about 515 s.

### What a background's conversion costs

Inside `layered`, on three of the dearest maps (181, 128 and 165, built
as a cartridge of their own; while the machine was in use, so the
shares count and not the seconds):

| | s | share |
|---|---:|---:|
| `voodoo::convert` | 81.6 | 30% |
| the rest of `convert_background` | 28.0 | 10% |
| `Grid::quantize`, lower, upper and the variants | 51.2 | 19% |
| the panorama in mode 3 | 26.0 | 10% |
| drawing the layers | 29.5 | 11% |
| the rest —Adeleine's reductions, remembered, among it— | 54.0 | 20% |

This is the work itself, but not all of it at its cheapest:
`Grid::quantize` numbers the distinct 8x8 cells with a hash map whose
key is 64 `Option<[u8; 3]>`, hashed piece by piece with the standard
library's hasher. How much a faster hash gains was not measured.

### The variants

Vampires Dawn's five ChipSet variants all draw like their map's own
ChipSet: the converter keeps the map's tiles and colours and takes only
the variant's blocks. It still asks Wally for the whole map with each.
Today they run beside their maps; without the repeats above, map 28's
variant (237 s) is the longest pole, ahead of map 1 (207 s).

## Before and after the maps

* **The map's big pictures, one after another: 62 s on one thread.**
  The loop that prepares each map converts the pictures it shows —57 s
  in 38 calls of the images stage, the dearest 9.8 s—. They do not
  depend on each other; in parallel they would take about the dearest
  one.
* **The volume ceilings: 85 s on sixteen threads**, 155 songs played
  six times each in the model of the S-DSP. This is the work itself, and
  it is not lost when `advocate` is reinstalled: their key is the model's
  sources and the song, not the binary that asks.
* **`ca65`: 43 s on one thread.** The converter writes the ROM's data
  as `.byte $xx,…` text: 464,306 lines, 33.5 MB for 7.3 MB of bytes.
  Those lines alone take `ca65` 33 s; the same bytes as one `.incbin`,
  a tenth of a second (measured while the machine was in use). Its
  object is cached by the content of what it reads, so a reinstall that
  writes the same `mapdata.inc` skips it.

## A Blurred Line

The same cold build of ABL's `release`, without its tracks: **372 s
wall, 1,891 s of user CPU** (382 s in a first run while the machine was
in use). The same picture, smaller:

| phase | s |
|---|---:|
| preparing the maps | 13.2 |
| Wally, every map | 220.7 |
| the music | 98.8 |
| `ca65` | 30.6 |

Wally's 308 requests sum 399 s, and map 3 alone is 221 s of them: the
phase lasts what it lasts. Its `layered` is 21 calls for 7 distinct
requests; without the repeats it would be 83 s, and ABL's build about
235 s. ABL's music is a larger
share, because it has more songs and its maps are lighter.

## What it adds up to

For Vampires Dawn, each measured or bounded on its own, in the order
they matter:

| what | where | gain, cold |
|---|---|---:|
| [the same background converted again](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/wally-converts-the-same-background-again.md) | Wally's `layered` | ≈ 1,616 s |
| [a variant that draws alike, converted whole](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-chipset-that-draws-alike-is-converted-whole.md) | `convert.rs`, `variants.rs` | ≈ 80 s after the first |
| [the maps' pictures, one after another](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-maps-pictures-are-converted-one-after-another.md) | `maps::prepare` | ≈ 50 s |
| [the cartridge's data, as text to `ca65`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/ca65-reads-the-cartridge-s-data-as-text.md) | the emission, `assemble.rs` | ≈ 30 s |
| [what is left of a background's conversion](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/what-is-left-of-a-background-s-conversion.md) | `Grid::quantize`, Voodoo | not measured |

From 2,132 s to about 515 s with the first, and to about 355 s with the
next three. What would remain is Wally's distinct work on the dearest
map, the volume ceilings and the rest of `ca65`: the process's own
complexity. And `advocate build` itself
[could say where its time went](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/advocate-build-says-where-its-time-went.md):
it prints no times today, and that alone would have answered most of
this.

## What a reinstall loses, and what an empty cache does

taro's build was cold because `advocate` had been reinstalled, not
because the cache was empty. The two are not the same: every stage's
answer —Wally's maps, the pictures— carries the binary in its key and
is lost, but the volume ceilings and `ca65`'s object are keyed by what
they read, and stay. So the build taro waited for was this one minus
the ceilings' 85 s, and minus `ca65`'s 43 s if no map came out
different. Wally's 1,958 s are lost either way; see also
[`a-stage-s-cache-key-once-it-is-a-library`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-stage-s-cache-key-once-it-is-a-library.md),
about throwing less of it away.

## What was not measured

* The MSU-1 tracks, which `just build` does not make and a delivery
  does.
* The other games: only Vampires Dawn and ABL.
* Where Voodoo's time goes, and what a faster hash in `Grid::quantize`
  gains.
* The gains above as runs: they are the spans with the repeats taken
  out, scheduled as the converter schedules them. A memo of `layered`
  is checked by building every game cold with and without it and
  comparing the ROMs byte for byte.
