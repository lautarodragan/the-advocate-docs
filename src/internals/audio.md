# Audio

Which piece does what, and where its reason is. Everything else lives in
the code.

Audio is handled by the **SPC700**, a separate processor with its own 64 KB
of ARAM; the 65816 doesn't touch the DSP, it only talks to the SPC700
through four ports. **The logic lives in the music compiler**,
`rm2k-snes-audio` —a Rust project in `rm2k-snes/rm2k-snes-audio/`,
which the converter runs from the PATH—: it decides which note goes to
which voice, with which sample and which envelope, and the console only
plays. The paths below that end in `.rs` are in its `src/`.

```text
MIDI + SoundFont  --rm2k-snes-audio-->  musicdata.inc: the bank, one stream
                                        per theme, the packages of each map
per-note stream   --music_frame-->      DSP writes, frame by frame
writes            --dsp_music-->        the SPC700 driver
```

- **Boot**: `spc_upload` (`runtime/spc700.s`) uploads through the
  IPL the driver and the sample directory, nothing else. What the driver
  serves —(register, value) pairs for the DSP, triples for ARAM, going back
  to the IPL— is in `DRIVER`, in `spc700.rs`. How long the ROM waits at
  power-on is `BOOT_FRAMES`, which each cartridge carries in its
  `musicdata.inc`: `BOOT_FRAMES_FLOOR` (`runtime/far_ram.s`) or the
  estimate for the boot map's package, whichever is larger. See [boot is
  sized for the boot
  package](../optimizations/lossless/audio.md#boot-is-sized-for-the-boot-package).
  The DSP is set up —FLG without the mute the SPC700 boots with, the master
  volume, the directory— by the start of a stream; a boot with no song
  starts none, so `music_boot` sets it up by hand (`dsp_set_up`, in
  `runtime/music.s`), as the MSU-1 path does. Until 2026-11-29 it did not,
  and a game without a title that booted into a silent map played its
  sound effects mute until the first `PlayBGM`.
- **The stream is per note**: notes, releases, changes of volume or pitch,
  and waits, which the 65816 expands into the same writes that used to go
  in the stream. The format is in "the per-note format" in `stream.rs`, and
  the opcodes in `rm2k-snes/bytecode/src/music.rs`; `irq_music`
  (`runtime/music.s`) runs one music frame per video frame.
- **What a theme plays the same is said once**: an `OP_REPEAT` goes back,
  reads as many events as the stream already had and continues after the
  jump, one level only. They are the same bytes, so they write the same.
  See "repeats" in `stream.rs`.
- **A note names its sound in one byte**, out of the theme's table of
  sounds (pitch, sample, envelope and release): six bytes, a word in each of
  three tables —`music_pitches`, `music_samples` and `music_releases`—, so
  that one sixteen-bit index reaches 32,768 sounds of the whole game's and
  each table stays in one bank. A theme with more than 256
  says `OP_SOUND_PAGE` before the notes that name the next 256, and the
  65816 moves `MUS_BASE` there; one with 256 or fewer never says it. The
  page is the decoder's state, like its register cache, so a repeat reads
  its bytes in the page the stream it stands for was in.
- **The eight voices belong to every channel** and are handed out note by
  note: a note takes a free voice or steals one by priority. See `assign`,
  `victim` and `frame_order` in `voices.rs`.
- **Volume has a ceiling per theme**, measured on every build: each
  song is played at half the headroom in blargg's S-DSP (`spc-dsp`, a
  library of the-advocate), from the writes its stream makes and with the
  samples it plays, six times with the writes of a frame spread
  differently, and gets the highest headroom that leaves the loudest of
  the six 0.5 dB below the cap. Each song's peak is kept per mix in the
  disk cache. How far the model is from the console, and the rest: see
  `ceilings.rs` in `rm2k-snes-audio`. Until 2026-11-28 it was measured by
  hand in the ROM, in a libretro core, and versioned in each port's
  automatic patches, `music/ceilings.toml` (ABL's `just ceilings`).
- **The samples come from the SoundFont** the game was composed with
  (`samples.rs`; `SOUNDFONT` points to another), and Gunter, which the
  compiler uses as a library, turns them into BRR.
- **A single sample bank for the whole cartridge, uploaded in packages, one
  per map**, and each sample with the budget of its worst package: `Bank`
  and `allocate` in `bank.rs`, and the reason in [a single sample
  bank](../optimizations/lossless/audio/the-sample-bank.md). `package_load`
  (`runtime/audio_package.s`) uploads it while the music plays —inside a
  teleport's fade, all but the song the map turns on goes up in the
  fade's frozen ticks: [a teleport's package goes up in the fade's frozen
  ticks](../optimizations/lossless/audio.md#a-teleports-package-goes-up-in-the-fades-frozen-ticks),
  and its sound effects after the fade, in the idle end of the ticks or
  when one is asked for: [a teleport's sound effects go up when they are
  needed](../optimizations/lossless/audio.md#a-teleports-sound-effects-go-up-when-they-are-needed)—; if
  the theme that is playing and the new package don't fit together, the
  theme wins: [the playing theme wins and the effects
  wait](../decisions/the-playing-track-wins-and-the-sound-effects-wait.md).
- **A song's drum kit** is the one its program changes on channel 10 ask
  for, note by note, and the standard one if the SoundFont does not have it.
  The bank is allocated as if every song had the standard kit, and the other
  kits' samples go in what each package has left, so they lower nobody's
  rate; a hit that does not fit plays as the standard's (`kits.rs`).
- **A hit plays as its zone in the SoundFont says** —pitch, loop, envelope—,
  the standard kit's too since 2026-12-22, since a kit is a few samples at
  several pitches: the six toms are one, and the ARAM has it once. `hit_zone`
  in `samples.rs`. The bend does not move it. The fall of a synthesizer's tom
  is not played, only where in it the tom is heard: `heard_fall` in
  `sdsp.rs`. A standard hit's loop is kept only where the sample is stored
  whole anyway, half a second at most, and the room is shared out by what it
  takes without it: `Samples::whole` in `bank.rs`.
- **Each drum is where its kit places it**, since 2026-12-22: the pan of its
  zone is added to its channel's, as fluidsynth does, and so the tracks have
  it. `SoundFontSamples::pan`. It does not count in how loud a note is when
  the eight voices are not enough, or a drum at a side would lose its voice
  for being there. A stereo sample, which is two zones, one panned to each
  side, is played once and in the middle. A song near the cap pays for a drum
  at a side, which is louder on that side, with a lower ceiling.
- **A package whose music would go below 6 kHz is relieved** (`relief.rs`,
  since 2026-10-15; at this floor since 2026-10-16): its songs go separate
  —each uploaded when its `PlayBGM` asks for it, with a pause, as `[music]
  apart_themes` does; all of them if none plays on entering, from the end of
  the list until the rest fits if the first does—, and then the sound
  effects at the end of its list are left out until the music fits at the
  effects' own rate, 6 kHz. Whether it is relieved is asked with every music
  sample at that rate —or its own, if lower— next to every effect. A
  package whose music stays at 6 kHz or above is not touched: how far a
  map's effects push its music down to there is the game's decision by ear
  (`paid_by_music`). The floor is taro's, after hearing A Blurred Line's map
  3 both ways: until then a package was relieved only when it did not fit
  even with every sample at the minimum, so one a few bytes lighter than
  another kept every effect with its music at ~4.5 kHz, and the other lost
  effects with its music at 6. Each relief is a loss in `degradations.json`
  —`songs-uploaded-on-play`, `sound-effects-left-out`,
  `package-waits-for-playbgm`—, which the converter reads from the stage's
  `audio.json`. The case is The Frozen World's battle screen: six songs it
  picks one of per fight and forty-one effects, ~89 KB of effects alone.
- **The SPC700 directory** has one entry per music sample —its number in
  the cartridge, which is the stream's SRCN— and behind them some **places
  the effects share**: two effects that never go in the same package go to
  the same place, so there need to be as many as the effects of the fullest
  package, and what is left of the directory is for the copies.
  `effect_places` in `bank.rs`; the ROM notes which effect it uploaded to
  each place in `FAR_EFFECT_IN` (`record_effect`, in
  `runtime/audio_package.s`).
- **Two keys whose samples came out the same share their entry**: a copy
  that reached the same rate as what it copies, or two keys of a program
  that pick the same zone, have the same BRR and loop, and they are stored
  and uploaded once. The tracks are built with one entry per key —the
  allocation, the copies and the ceilings' fingerprint count that way— and
  renumbered afterwards: `Bank::directory` in `bank.rs` and
  `merge_identical` in `compile.rs`, which checks that every track writes
  the same to the DSP with the same samples behind its SRCN. Until
  2026-10-14 each key had its own, and ABL's `release` stored 201 KB twice.
- **Sound effects** —`PlaySound`— steal two voices from the music while
  they last, the ones the voice assignment fills first with percussion:
  `runtime/sound_effects.s` and `effects.rs`. The ones that go whole
  and at a higher rate —`[sound_effects.whole]` in the project file,
  `advocate.toml`— are fitted into what the music leaves free in each
  package, so they don't lower the rate of any instrument. The ones in
  `paid_by_music` —the thunder of the opening and the ones taro chose whole
  even if they cost— are paid for by the music of their package: [the
  thunder goes whole and the rain pays for
  it](../ports/abl/decisions/the-thunder-plays-whole-and-pays-for-the-rain.md). One that
  sounds with another sample in one map is an alias: `per_map`. All three
  belong to the game, and each entry carries its reason in the file.
- **A package carries the effects of its map's pages**, and also those of
  the parallel common events its map can start: the ones whose switch the
  map's pages —or the common events they call— can turn on, and in every
  map those whose switch a switch item or skill, or a parallel or
  automatic common event, can. A common event is compiled once without a
  map, so this is where its effects get a package: `turned_on` in the event
  compiler's `commons.rs`. A switch turned on right before a `Teleport`
  counts for the destination, since RM2k moves the party in that same
  frame. A map the party only reaches with the switch already on doesn't
  carry them, and there they are silent.
- **A map's effects go up once it is on screen, except on the maps a project
  lists in `[sound_effects] effects_uploaded_on_entry`**, by number, `[49,
  52]`. On any map a teleport's effects wait past the fade for the idle end of
  the ticks, and one asked for before its turn stops the picture while it goes
  up: some 0.7 KB a frame, so 2.5 KB of one from the cartridge are 4 frames,
  and 36 KB of a three-second one from the `.msu`, 50. It is heard on the frame the
  ROM starts it, right after. On a listed map all of them go up in the fade's
  black, before the map is seen, and the black lasts what that takes beyond
  the fade's own; what the map before left in ARAM does not go up again. It is
  for a map that plays its effects from its first moments on ticks with little
  time to spare, as A Blurred Line's race does. A map the game does not have
  stops the build. The build does not suggest which maps to list: it would
  have to know what sounds in a map's first ticks, which depends on what the
  player does and on the switches they arrive with, and how much of each tick
  is left, which only playing it says. Missing, or in a cartridge that carries
  none of them, the runtime has no code for it: `EFFECTS_ON_ENTRY` in
  `musicdata.inc`, and `on_entry_l` and `package_settle` in
  `runtime/audio_package.s`.
- **`FadeOutBGM` lowers the theme and nothing else**: the volume of each
  music voice, or that of the MSU-1 track, and never the DSP's master
  volume, which is also the effects'. `bgm_fade_tick`, in
  `runtime/music.s`.
- **A theme starts at a level**: its volume as a gain, its balance as RM2k
  says it, its tempo as music frames per video frame, and a fade-in, which is the
  same ramp as `FadeOutBGM`'s going up. The tools write the level in those
  units —`Level`, in rm2k-snes-bytecode's `level.rs`—, and the same six
  bytes come from a `PlayBGM` (`OP_BGM`), from a `ChangeSystemBGM` of the
  battle or the victory (`OP_SYSTEM_BGM`) and from each map's properties
  (`map_song_level`, which the music's stage emits). A theme that is
  already playing only changes level, as RM2k's `BgmPlay` does with the
  same name. The SPC700 plays the balance with a gain per side, which
  `bgm_level_set` works out (`SONG_GAIN`): RPG_RT moves every channel's pan,
  and the far side drops by what that does, under the same pan law, to a
  channel in the middle (`side_drops`), 4.4 dB at 40 and off from 18 down or
  82 up. The near side, which that law raises up to 3 dB, stays as written,
  since the mix has no room for it; and a channel with a pan of its own is
  scaled, not moved. With MSU-1 the gain is the
  track's volume, and the tempo and the balance pick
  the track the theme starts with; after that they are ignored. How to start a song at a level, and what plays, is at the top of
  `runtime/bgm_level.s`; the level that plays travels in the save.
- **The battle's and the victory's themes are state**: the database's,
  until a `ChangeSystemBGM` gives them another, and they travel in the save
  (`SYS_SONGS`). A theme a `ChangeSystemBGM` names is a separate song of
  the battle's package, like a troop page's `PlayBGM`: it goes up first
  with the battle's effects and without the database's themes, which it
  plays instead of. A song a battle asks for that is not in ARAM rebuilds
  the battle's package, not the map's (`song_ensure`).
- **Which theme is on is a name, not whether it sounds**, as RM2k's
  `current_music`: `song_current`, whose high byte at `$FF` is `(OFF)`. A
  `FadeOutBGM` that ends silences the theme and leaves its name; only what
  RM2k does with `BgmStop` writes `(OFF)`. A battle, an inn, a
  `MemorizeBGM` and a save note that name (`song_named`, in
  `runtime/bgm_level.s`), so a theme that had faded out comes back after
  them, from its start, and a silence comes back as silence. RPG_RT was seen
  doing each of them, on 2026-12-19. The memorized theme travels in the
  save with its level.
- **A battle's silence is the MSU-1's too**: with `(OFF)`, or over a map
  where nothing played, `battle_bgm` stops the track and releases the
  SPC700's voices.
- **A theme the map and the battle share goes on**, into the battle and back,
  as RM2k's `BgmPlay` does with the name that plays. The MSU-1's track needs
  nothing; on the SPC700 `battle_audio_load` loads the battle's package, and
  the map's on the way back, around the samples of the theme that plays. If
  that leaves something out it silences the theme and loads again, and then
  it starts over: the gaps around its samples never cost a sound effect. A
  theme that is fading out starts over, as in RM2k. The Game Over's comes
  the same way.
- **The MSU-1**: every theme plays from a PCM next to the ROM, and the ROM
  silences the SPC700 meanwhile. The number of a theme's track is the
  theme's place in the game's `Music/` —`track_numbers` in `game.rs`—, and
  its tracks at other tempos and balances, if it has them, take the numbers after the
  last theme's; `advocate build` renders them with
  `rm2k-snes-audio`'s `tracks.rs`, from the MIDI or the game's own `.wav`.
  A theme can be both a `.wav` and a `.mid` under the same name: the
  SPC700 plays the MIDI and the track comes from the `.wav` —`song_path`
  and `track_source` in `game.rs`—, which is how a recorded theme gets
  music without MSU-1. With MSU-1, a package doesn't upload the samples of the
  themes that have a track, unless the track was missing from the card:
  `song_per_msu`, in `runtime/audio_package.s`.
- **How loud a track is**: a MIDI's render is normalized, its peak brought
  to `PEAK` in `tracks.rs`, because fluidsynth renders it low on purpose. A
  recording keeps the level it was recorded at, as RM2k plays it, so an
  ambience loop stays as quiet as its author left it; a mono one goes whole
  to both sides. Over that, the ROM plays every track at `MSU_VOLUME_MAX`
  (`runtime/msu1.s`), which leaves headroom for the sound effects, times the
  volume the song is asked for at. Until 2026-12-17 the recordings were
  normalized too.
- **A track per tempo and balance**: a track has one speed, and one volume
  for its two sides, so a theme gets one at each pair the game asks for it
  at: its `PlayBGM`s, the `ChangeSystemBGM`s and
  the System's themes the ROM plays, and the maps' own (`tempos.rs`). One
  at 100 is made only if something asks for 100. A MIDI is rendered with
  its tempo changes scaled, so it keeps its pitch (`at_tempo` in
  `midi.rs`), and a recording is resampled, so it doesn't (`decode` in
  `tracks.rs`), both as easyrpg-player does. At a balance, a MIDI is rendered
  with every channel's pan moved by twice what it is from 50, as RPG_RT sends
  it to the synthesizer (`at_balance`), and a recording has its far side 6 dB
  lower every 10. The ROM picks by the theme, the tempo and the balance of
  the level it starts with, `msu_track_pick` in
  `runtime/bgm_level.s`, so whatever starts a theme —a command, the title,
  a map, the way back from a battle or an inn, a memorized theme, a save—
  gets it. A theme already playing keeps its track: [its
  divergence](../divergences/a-song-that-plays-keeps-its-track-with-msu-1.md).
  `music.json`, beside the ROM, lists each theme's tracks, and `advocate
  build` prints what they add and warns of a theme with many.
- **Except the songs a project names in `[music] balance_starts_over`**, a
  list of the game's songs, `["TV"]`, in any case: asked for at another balance
  while its track plays, one of those starts over on the side asked for, with
  the fade-in asked for, by a `PlayBGM` or as the song of the map being
  entered. Another tempo or volume alone starts nothing over. A name nothing
  in the game plays stops the build, and one played at a single balance is
  warned about and does nothing. Missing, or in a cartridge that carries none
  of them, the runtime has no code for it: `SONGS_STARTING_OVER` in
  `musicdata.inc`, and `song_playing` in `runtime/bgm_level.s`. LISA: The
  First names one.
- **How a track loops**: the ROM plays it with the MSU-1's repeat bit
  (`msu_track_on`, in `runtime/bgm_level.s`), so the hardware goes back to the
  loop point in the `.pcm`'s header. A track from a MIDI loops like
  RPG_RT, as easyrpg-player reads it: it ends at the MIDI's last event
  —the end-of-track, not the last note, nor the two seconds fluidsynth
  renders after it—, the loop point is the last CC111 or the start, and
  the first pass skips the silence before the first note, but for a
  quarter note over 2.1. A song without CC111 whose start was skipped
  carries that silence at the end of the track, and loops to 0
  (`rm2k_cut` in `tracks.rs`, `Midi::rm2k_loop` in `midi.rs`). What still
  sounds at the end is cut there; RPG_RT lets it ring over the next pass.
  A track from an audio file loops at 0.
- **Effects with MSU-1**: while the SPC700 plays no music, the effects also
  get voices 0 to 5, and each `PlaySound` takes a free voice of the eight
  —a new copy of a sound still playing too, so copies overlap as in RM2k—
  and only steals, from the one with the fewest frames left, when all eight
  are busy (`se_msu_choose`). With the SPC700 playing music there are two
  voices: a new copy takes the free one and overlaps the old, and only
  when both are busy does it restart the voice already playing its sample,
  so it doesn't cut a different sound (`sound_play`).
  And if the `.msu` is this cartridge's, each package's effects are
  uploaded from there, whole and each at the rate the package allows now
  that the music isn't in ARAM —one version per package—: if they don't all
  fit, the one that loses the least of what is heard goes down first
  (`rates_per_package`, in `effects.rs`). Without MSU-1, or with another
  `.msu`, the usual. The split is in `msu.rs`; the ROM side, in
  `runtime/msu_effects.s`. See also [the `.msu` file](the-msu-file.md).
- **Each package's own samples, from the `.msu`**: with `[music]
  samples_per_package_in_msu` (off by default; `--msu-versions` for one
  cartridge), each audio package also gets its own version of its music's
  samples, allocated alone at the rate its ARAM allows, in the `.msu`
  (`versions.rs`). **None is at a lower rate than the bank's**, since
  2026-12-22: each has at least the bytes the bank gave it, which fit in every
  package, and what is left is shared out evenly among the rest (`fill`). The ROM takes them only with its `.msu` and **no
  tracks** —track `MSV_PROBE` missing from the card, asked once at the
  first package (`msv_prepare`)—; then no song asks for its track, the
  effects come from the ROM, and the bank is what plays without the
  `.msu`. **The directory numbers stay the bank's**: what changes is
  which version each entry holds (`FAR_VID`), so `sample_row` gives the
  version's row, and the IRQ multiplies every pitch a note or a bend
  writes by the version's rate over the bank's (`msv_pitch_l`): a song
  that goes on through a door keeps its samples and its pitch. The ROM
  side is `runtime/msu_versions.s`; what it measured, the research [Each
  package at its own quality, in the
  `.msu`](../research/2026-12-06-each-package-at-its-own-quality-in-the-msu.md).

Which test covers what: the test game's bandstand, in the-advocate
—`test-game/tests/test_bandstand.py`, `test_music_package.py` and
`test_song_fade.py`—, runs the ROM: a map's song and its level, a
`PlayBGM`'s volume, tempo and fade-in, the package beside what plays, the
sound effects through a fade. The rehearsal, `test_msu_tempos.py`, hears
which of a theme's tracks starts, at each way a theme has of starting; the
side stage, `test_msu_balances.py`, on which side; and the listening room,
`test_msu_balance_starts_over.py`, a song that starts over for another
balance. The porch and the lobby, `test_effects_on_entry.py`, measure what an
effect that has not gone up costs when it is asked for, and that a listed map
is shown with its own up. A Blurred Line's suite keeps what runs over
its own songs —the writes, the drum kit— and its title's song. The tests
of `rm2k-snes-audio` (`just crate-test rm2k-snes-audio`, in the-advocate)
look at the stream without a ROM.
