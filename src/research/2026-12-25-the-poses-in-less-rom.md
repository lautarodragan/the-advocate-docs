# The poses in less ROM

> **Measured on 2026-12-25** by Carpintero, with the tools of the-advocate at
> `3baefc0e6` and the thirteen ports at `78c9753e`, over the cartridge each has
> built, and Unterwegs in Düsterburg at `af30d94c` of the ports with its 344
> maps that have room in the VRAM, converted for this. It is a snapshot: the
> numbers are from that day and this page is not updated. How each was
> obtained, and which are worked out and not measured, is at the end.

The question is taro's, on 2026-12-25, in the task
[`unterwegs-in-dusterburg-the-game-does-not-fit-the-cartridge`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/unterwegs-in-dusterburg-the-game-does-not-fit-the-cartridge.md):
with every map in, that game passes its cartridge by 2.6 MB. The characters'
poses, 3.04 MB, are the biggest thing in it, and they stay in the ROM because
the vblank uploads them [on the
fly](../optimizations/lossless/characters-and-sprites/poses-on-the-fly.md).
What would it take for them not to?

KB and MB are of 1,000 and 1,000,000 bytes here. A row of three numbers is the
median map, the one nine in ten do not pass, and the largest.

## Summary

* **It is enough, by a little, and only together with the tables that point at
  the poses.** Read from the `.msu` into WRAM as a map loads, the poses free
  2.52 MB of Unterwegs in Düsterburg's ROM and their tables 0.40 more: 2.92 MB,
  for the 2.60 it is over. **Some 0.31 MB would be left.** The poses alone are
  not enough, by 0.05 to 0.09 MB.
* **Not "the maps that fit": the poses that fit.** Of the 344 maps, 122 have
  WRAM for all their poses. If the other 222 kept theirs in the ROM, 0.11 MB
  would be freed, because the maps share them. A pointer is per pose, so a map
  can have most in WRAM and the rest in the ROM: 0.52 MB stay, the party's
  among them, and every map fits.
* **The WRAM is there already, and nothing has to move**: behind a map's grid,
  in the upper halves of the two banks, the median map of each game leaves 55 to 63 KB
  that only a battle writes over.
* **In the vblank it costs nothing that shows**: a DMA from WRAM takes what one
  from the ROM does. Fifteen maps that show it came out the same frame by frame
  in two emulators; one, with 104 characters and already losing ticks, lost 3
  more of 762 in one of them and none in the other.
* **At a load, and after each battle, a seek of the `.msu` and at most 1.3
  frames** of DMA.
* **Without the MSU-1, compressing is not enough**: 1.08 MB with LZ2, 1.42 with
  the tables, and 2 to 20 frames more a load. No other game needs it today: the
  ten that can do without the MSU-1 fit.
* **What it would give the others**: 1.61 MB to Vampires Dawn and 0.69 to The
  Longing Ribbon, the two whose ROM is full. LISA: The First needs the MSU-1 for its
  music and has room to spare: it would pay the seek for nothing.

## What a map asks for

A pose is looked for in one of two tables: the map's characters', twelve
pointers each —the events' pages, the graphics their routes change to,
what `ChangeSpriteAssociation` can put on an actor—, and the leaders'. Every pose a map can ask for is in one or the other, so what they
name is the whole of it. RM2k's vehicles are not in it: the engine does not have them
yet, and each would add its twelve poses where it can come. It is a little more than what is asked: two maps that
share a character's poses carry each other's.

| Game | maps | poses | their KB | the pose tables, KB | a map asks for, KB | free in WRAM, KB | maps that fit whole |
|---|--:|--:|--:|--:|--:|--:|--:|
| A Blurred Line | 308 | 1,574 | 394 | 80 | 34 / 40 / 62 | 38 / 56 / 62 | 308 |
| The Book of Three | 89 | 472 | 127 | 12 | 19 / 26 / 31 | 54 / 58 / 62 | 89 |
| Desert Nightmare | 189 | 2,325 | 497 | 55 | 24 / 31 / 50 | 48 / 57 / 60 | 189 |
| Dooms 2 | 93 | 722 | 189 | 27 | 42 / 51 / 61 | 61 / 62 / 63 | 93 |
| El Dorado | 13 | 1,090 | 245 | 9 | 41 / 53 / 57 | 52 / 53 / 55 | 12 |
| The Frozen World | 155 | 1,075 | 289 | 15 | 12 / 16 / 101 | 48 / 58 / 62 | 154 |
| Ib | 146 | 1,809 | 520 | 30 | 15 / 24 / 65 | 54 / 58 / 61 | 146 |
| LISA: The First | 45 | 255 | 58 | 4 | 6 / 11 / 14 | 47 / 52 / 62 | 45 |
| Sunset Over Imdahl | 65 | 1,425 | 355 | 23 | 17 / 33 / 53 | 55 / 56 / 60 | 65 |
| The Longing Ribbon | 112 | 3,173 | 755 | 55 | 28 / 41 / 69 | 18 / 35 / 55 | 97 |
| The Way | 53 | 1,749 | 351 | 27 | 15 / 41 / 65 | 5 / 59 / 62 | 51 |
| **Unterwegs in Düsterburg** | 344 | 13,082 | 3,042 | 447 | 88 / 112 / 245 | 20 / 51 / 60 | 122 |
| Vampires Dawn | 439 | 6,219 | 1,476 | 229 | 47 / 56 / 99 | 25 / 51 / 60 | 420 |
| Zounds | 189 | 944 | 229 | 40 | 23 / 29 / 38 | 23 / 58 / 62 | 189 |

*Free in WRAM* is, here, the smallest, what nine in ten pass, and the median.
*Fit whole* leaves the leaders' poses in the ROM.

**Unterwegs in Düsterburg is another size.** Its median map can ask for 356
poses, 88 KB, and has 60 free; the throne room, map 348, for 245.
No arrangement of the 128 KB of WRAM would hold that. The ones at the top are
the maps of its finale and the ones with a crowd.

## The WRAM there is

The upper half of `$7E` has a map's grid, and that of `$7F` what goes past it,
the blocks, the bytecode and the page table ([the WRAM
map](../internals/wram.md)). What they leave, but for `GRID_TOP` and, in a
cartridge with painted maps, the 2,304 bytes of their queue, is nobody's while
the map is played.

**Seen, and not only read**: with a pattern written there from outside after
arriving, and 420 frames of walking, talking and opening the menu, no byte of
it had changed on any of the 156 maps tried, of the thirteen ports. 38 more were left
by a door or a scene before the time was up, and say nothing.

* **A battle writes over both halves.** The way back already decompresses the
  grid and what is behind it again; the poses would go in the same place.
* **The other 32 KB, the load buffer, are not free**: the menu, the message
  over a panorama, the battle animations and the big pictures borrow them with
  the map up.
* **In bank 0 and in far RAM there is nothing to win, and nothing is asked**:
  the pointers are already three bytes long.
* The save RAM [was looked at for this kind of
  thing](2026-11-17-far-ram-in-the-sram.md) and left: on the FX Pak it is
  written to the card at a seek.

## The ways

| Game | from the `.msu`: poses, KB | and the tables, KB | into WRAM, KB | LZ2 a character: KB | its frames | LZ2 a pose: KB | a pose, % of a frame | mirrored, KB | recoloured, KB |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| A Blurred Line | 367 | 73 | 7 / 14 / 37 | 155 | 2.2 / 4.5 / 12.1 | 76 | 8 / 12 / 20 | 61 | 0 |
| The Book of Three | 95 | 10 | 0 / 8 / 13 | 38 | 0.0 / 2.6 / 4.7 | 27 | 8 / 14 / 19 | 16 | 0 |
| Desert Nightmare | 494 | 51 | 21 / 29 / 48 | 214 | 7.5 / 10.3 / 17.5 | 133 | 9 / 12 / 21 | 25 | 1 |
| Dooms 2 | 154 | 24 | 11 / 20 / 30 | 64 | 3.4 / 6.0 / 9.7 | 39 | 8 / 12 / 21 | 20 | 0 |
| El Dorado | 240 | 8 | 37 / 50 / 53 | 122 | 12.1 / 16.0 / 17.4 | 80 | 7 / 14 / 21 | 17 | 6 |
| The Frozen World | 243 | 13 | 2 / 6 / 64 | 107 | 0.8 / 2.0 / 22.6 | 74 | 9 / 13 / 16 | 46 | 59 |
| Ib | 486 | 27 | 3 / 12 / 54 | 249 | 1.0 / 4.1 / 19.7 | 164 | 10 / 18 / 27 | 11 | 11 |
| LISA: The First | 55 | 3 | 4 / 9 / 11 | 28 | 1.2 / 2.9 / 3.7 | 22 | 9 / 12 / 19 | 5 | 8 |
| Sunset Over Imdahl | 352 | 21 | 14 / 31 / 51 | 132 | 4.0 / 9.3 / 17.1 | 92 | 8 / 15 / 29 | 46 | 18 |
| The Longing Ribbon | 642 | 48 | 13 / 30 / 48 | 320 | 4.2 / 9.1 / 16.1 | 217 | 8 / 13 / 20 | 118 | 118 |
| The Way | 304 | 23 | 5 / 22 / 59 | 149 | 1.5 / 6.3 / 19.1 | 95 | 7 / 9 / 16 | 64 | 23 |
| **Unterwegs in Düsterburg** | 2,522 | 399 | 7 / 26 / 57 | 1,081 | 2.1 / 8.4 / 20.2 | 698 | 7 / 12 / 25 | 313 | 83 |
| Vampires Dawn | 1,400 | 208 | 7 / 16 / 53 | 570 | 2.1 / 4.9 / 18.1 | 309 | 7 / 12 / 22 | 153 | 25 |
| Zounds | 219 | 36 | 13 / 19 / 29 | 96 | 4.0 / 6.0 / 9.2 | 58 | 8 / 12 / 21 | 31 | 4 |

### Read from the `.msu` as the map loads

For a game that requires the MSU-1. The map's poses go in one piece of the
`.msu`, raw, and one DMA for each half takes them to WRAM. The converter knows
where each lands, as it knows for the bytecode, so what reads a pose does not
change.

**Which stay in the ROM** has no threshold to choose: the leaders', whose table
many maps share, and then the ones that make every map fit in what its own
grid leaves, for the fewest bytes. The choice measured is a greedy one, which
is not proven the smallest: a better one could only free more. In eight of the
thirteen ports none but the leaders' has to stay.

**The tables with them.** A map's table is twelve pointers a character, and
Unterwegs in Düsterburg's take 447 KB. With the poses placed at the load, the
table can be made then: the ROM keeps, a map, one pointer a character, and the
twelve pointers once for each character with a pose in the ROM. The numbers
count the 36 bytes a character that takes in WRAM.

* **The load**: one seek, and 0.2 / 0.6 / 1.3 frames of DMA in Unterwegs in
  Düsterburg, worked out at 8 cycles a byte. A seek is nothing in snes9x, one or
  two frames in Mednafen, and on the FX Pak some 2 ms with a track playing and
  some 48 without one, both measured on the console in November, where blocks
  of 64 KB also came through whole. Making the table is under a frame in the
  largest map, worked out.
* **Where it breaks**: it needs the MSU-1. The margin is 0.31 MB, and what the
  engine learned to draw in the week before took 2.4 from this same game. And
  the converter would have to know that a game's poses go to the `.msu` before
  the banks are packed, because it is what writes their addresses: today the
  packing decides what goes, and last.

### Compressed in the ROM, and decompressed as the map loads

The only one for a game without the MSU-1. In LZ2, a character's poses are one
stream, stored once for every map that shows it, at 48 to 62% of their size:
the empty tiles, which LZ2 made nothing of, are already out. A whole map in a
stream compresses no better and repeats what the maps share: in nine of the
fourteen games it takes **more** ROM than today.

* **The load**: 2.1 / 8.4 / 20.2 frames more in Unterwegs in Düsterburg, 2.2 /
  4.5 / 12.1 in A Blurred Line, and the same after each battle. By the
  converter's model of the decompressor, which is on the high side.
* **Where it breaks**: it frees 1.08 MB of the 2.60.

### Compressed a pose at a time

[Built and taken out](../optimizations/tried-and-left-out.md#the-poses-in-lz2) in
October. What has changed since is that a pose is stored without its empty
tiles, about half the bytes: decompressing one is 7 to 8% of a frame in the
median and 25 in the largest of this game, where it was 13. But for the same
reason it frees less: 698 KB here, 23%, where it was 60%. The vblank takes up
to five a frame, so it is still over a third of a frame in the moments that
are already the tightest. **It is not worth trying again.**

### One that is another, mirrored or with other colours

* **Mirrored**: 313 KB here, 10%, and 2 to 18% in the others. It costs a bit
  in the object, and the console flips the whole 32x32, so only poses whose
  place agrees count; letting them move sideways adds 38 KB.
* **Other colours**: 964 poses are another with its colours in another order,
  166 KB, but a palette is the character's and not the pose's: with the same
  change for its twelve, 83 KB. And the palette would be one more of the eight.
* **Where it breaks**: not enough alone, and nearly nothing on top of the first
  way, whose copies in the `.msu` are free.

The S-DD1 [was measured in October](2026-10-11-the-s-dd1.md) and left out by
taro; nothing here reopens it, since there is a way without it.

## Whether it is enough

Unterwegs in Düsterburg, its 344 maps, against the 7.63 MB the banks have for
data:

| | the ROM keeps, MB | over |
|---|--:|--:|
| as it is | 10.24 | 2.60 |
| a pose at a time in LZ2 | 9.54 | 1.91 |
| a character in LZ2 | 9.16 | 1.52 |
| a character in LZ2, and the tables made at the load | 8.82 | 1.19 |
| the poses from the `.msu` | 7.69 | 0.05 |
| **the poses and their tables from the `.msu`** | **7.32** | **0.31 to spare** |

With the pieces laid in the banks one by one, the last one fits with 0.31 MB
free, and the one before leaves 0.09 out. **No such cartridge has been
linked.** The twelve maps without room in the VRAM are not in these numbers.

If it were not enough some day, the next in size are the songs' streams, 1.88
MB, which are the music of a card without the tracks; the pictures fed from the
ROM, 1.24; and the battle animations' rows, 1.06.

**The tables alone**, made at the load from the ROM as it is, with no MSU-1 and
no pose moved, would free 338 KB here, 178 in Vampires Dawn, 67 in A Blurred
Line and 2 to 37 in the rest.

## What is not known

* The runtime for it is not written: how many bytes of code, and in which bank,
  is a guess.
* The time of a load was worked out and not played.
* Nothing was run on the console. The parts it stands on were: a DMA from the
  data port of that size, and the seeks.

## How it was measured

* **The poses, the tables and the maps' use of WRAM**: read from each build's
  `mapdata.inc`, `mapdata.bin` and `raw/`. In a cartridge with painted maps
  every map was counted as if it were one.
* **What stays in the ROM**: the leaders' poses, then a greedy choice, by how
  many bytes of the maps that do not fit each pose solves for each of its own,
  and then taking back the ones that turned out not to be needed. No pose
  crosses from one half to the other.
* **LZ2**: the project's compressor, without the increasing fill, every stream
  decompressed and compared. Its time, the converter's: 700 master cycles a
  command and 60 a byte, over a frame of 357,954.
* **The free WRAM**: some fifteen maps of each port in snes9x, by a jump to each.
* **The vblank**: a copy of the ROM with one map's table pointing at WRAM, and
  the poses written there from outside; 900 frames from the jump on, compared
  one by one with the ROM as it is, the picture and the count of ticks. As the
  control, the same with zeros in place of the poses, which changes the picture
  in the sixteen maps that say something. Fifteen were equal in snes9x
  and in bsnes; the other, Zounds' 178, is the one of the 3 ticks,
  and in bsnes it had nineteen pictures a tick late and no tick lost. Vampires
  Dawn's 374 was equal until a battle came up, which the poses written from
  outside then broke.
* **Mirrors and colours**: every pose drawn to its 32x32 pixels and compared.
* **The banks**: the build's own pieces, largest first, into 107 whole banks
  and 19 halves, the songs in a run.
