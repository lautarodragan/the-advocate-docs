# Vampires Dawn

What the port changes in the game itself is in [What the port
changes](changes.md).

## Known issues

What playing the port shows today that the original does not. It is kept
current: whoever fixes one removes its line in the same change. The work
behind each one is a draft or a task in the tasks repository, named here
as text.

* **A box with two colours shows one of them nearly white**: the towns'
  names in the intro,
  for one. Draft:
  [`a-second-colour-in-a-box-is-white-in-vampires-dawn-and-zounds`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-second-colour-in-a-box-is-white-in-vampires-dawn-and-zounds.md).
* **The song of the escape from map 176 does not speed up with the
  `.msu`**: it starts slow and stays so, where the original goes faster
  every sixteen seconds. Why, in [its divergence
  page](../../divergences/a-song-that-plays-keeps-its-track-with-msu-1.md).
  Draft:
  [`vampires-dawn-the-escape-s-song-speeds-up-with-the-msu-1`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-the-escape-s-song-speeds-up-with-the-msu-1.md).
* **The save and load screen draws at most seven different faces**: when
  the four saves it shows hold more than seven different characters
  between them, the faces past the seventh are blank. Draft:
  [`the-slot-screen-shows-at-most-seven-faces`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-slot-screen-shows-at-most-seven-faces.md).
* **On Valnar's balcony (map 88), after "I'm cursed for all eterny !", the
  four red words that fade in one by one are not drawn**: the screen stays
  still for some 46 seconds. The four together have more tiles than the
  console's sprites can name beside the map's characters, and a picture that
  does not fit is left out whole. Task:
  [`a-picture-with-a-few-colours-too-many-is-not-drawn-at-all`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-picture-with-a-few-colours-too-many-is-not-drawn-at-all.md).
* **Where nine or more characters stand on one line, the ones further
  back are cut** —a column missing, or gone—: the console draws 34
  slivers of 8 pixels a line and each character takes four. On 58 maps, the worst 347, 429, 341, 350 and 228.
  Draft: [`vampires-dawn-characters-cut-on-crowded-lines`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-characters-cut-on-crowded-lines.md).
* **At the execution in Shannar, once Asgar is found out, the villagers on
  the scaffold above him are not drawn** until others run off the screen:
  the map has more characters on screen at once than its sprite slots.
  Draft: [`vampires-dawn-shannar-hinrichtung-s-villagers-wait-for-a-sprite-slot`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-shannar-hinrichtung-s-villagers-wait-for-a-sprite-slot.md).
* **A door keeps the screen black for one to three and a half seconds**:
  the original changes map at once. It is the map's sound effects, which
  come from the `.msu` and go up to the SPC700 inside the black. Draft:
  [`vampires-dawn-loads-spend-seconds-on-effects-from-the-msu`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-loads-spend-seconds-on-effects-from-the-msu.md).
* **A skill that turns a switch on, used from the pause menu, is
  silent**: the original plays its sound effect. Draft:
  [`switch-skills-from-the-menu-play-no-sound`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/switch-skills-from-the-menu-play-no-sound.md).
* **Two maps are not in the cartridge**, 402 and 403, whose panorama alone
  is past what mode 1 has, and an event page that would take the hero to
  one of them is left out whole. Draft:
  [`vampires-dawn-maps-that-dont-fit-in-vram`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-maps-that-dont-fit-in-vram.md).
  The world map, 1, is in since 2026-11-29, its grid read from the
  cartridge: [`vampires-dawn-s-world-grid-does-not-fit-in-wram`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-s-world-grid-does-not-fit-in-wram.md).
* **Only the message window follows the game's switches between its
  Systems**: the menu, the slot screen and the battle keep `VDBlutsys`, the
  one it starts with. The old man's three styles, the signs in `Wood` and
  the graves in `Stone` show, each over one colour of
  `[windows.background]` —the wood's grain and the stone's joints are
  lost—, and `Stone`'s frame loses most of its 57 colours to fit in the
  starting System's fifteen. See [What `ChangeSystemGraphics` does not model](../../divergences/what-changesystemgraphics-does-not-model.md).
* **The clouds over Tradan (map 170) and 34 other maps are at half, and
  the hero hides under roofs and trees by squares**: the clouds drift over
  the town as in the original, a bit fainter, and every character goes
  under them; where a roof or a tree covers the hero, it covers him by
  whole 8x8 cells; on the other maps the clouds do not wave, and in the
  forests the ground is coarser. See [What a veil does not
  model](../../divergences/what-a-veil-does-not-model.md).
* **The world's night clouds appear and go at once, and the hero walks
  over them**: in the original they fade in and out over a third of a
  second and cover everything; here they are at half from the middle of
  the fade, and the characters in some palettes are not blended with
  them. See [What a veil does not
  model](../../divergences/what-a-veil-does-not-model.md).
* **The mountains' clouds band, and one map has none**: the mountains
  of maps 11, 12, 121, 134 and 135 and their peak, 136, drift the same
  clouds as Tradan over a sky or a valley of their own, and here the
  clouds go in a layer of 2 bits, twelve colours, in bands the blend
  softens; under them the peak's valley keeps fewer colours than the
  others'. 128's surface has no clouds: the map and its panorama are seen
  without them, because there is no room for the clouds' layer. See [What
  a veil does not model](../../divergences/what-a-veil-does-not-model.md).
* **The bat, on the castle's maps (28, 56, 89, 90), flies over every
  cell**, as the game swaps the map's tileset for that, but what the
  castle draws above the hero stays above it and the rest below: the
  console takes only that tileset's passability. See
  [What `ChangeMapTileset` does not model](../../divergences/what-changemaptileset-does-not-model.md).
* **Coloured words have fewer shades than RM2k's gradient, and a second
  colour in the same box comes out in the window's own shades** —"Valnar
  is a young warrior from Limm" with the town in another colour than the
  rest—; and the message window has one colour less: its last entry is the
  box's ink. See [What message escapes do not model](../../divergences/what-message-escapes-do-not-model.md#the-colour).
* **Where a message has a half space, the words on both sides of it come
  together**: the console drops RM2k's `\_`. See [What message escapes do not model](../../divergences/what-message-escapes-do-not-model.md).

* **In the busiest towns part of the people stand still**: a map whose
  people walk around on their own takes at most eight of them walking
  —Limm (141) has fifty-six, Thessa (164) thirty-six—, and the rest stay
  at their cell. See [What walking by a movement type does not model](../../divergences/what-walking-by-a-movement-type-does-not-model.md).
* **In the Giftwasser of maps 201, 236 and 240 the hero's feet are drawn
  whole**: in the original they are half transparent, as they are on map
  435 in the port. Draft:
  [`a-bush-on-a-map-with-more-than-four-character-palettes`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-bush-on-a-map-with-more-than-four-character-palettes.md).
* **Shannar still stutters now and then**, near its centre, standing or
  walking: a frame lost every so often, where the original runs at full
  speed. It is drawing its walking people. The garden of Asgars Schloss
  in the rain, and Shannar at half speed, were the rain's common event
  refreshing the map's pages every frame, and that is gone. Measured in [Where Shannar and Asgars Schloss
  spend their
  frames](research/2026-12-06-where-shannar-and-asgars-schloss-spend-their-frames.md),
  and the cuts since in each task's log. Draft:
  [`shannar-still-loses-a-frame-now-and-then-drawing-its-villagers`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/shannar-still-loses-a-frame-now-and-then-drawing-its-villagers.md).
* **Some shadows, the windows' beams of light and the torches' glow are
  drawn opaque, over the hero**: in the original they are half
  transparent and the hero walks under them. The houses' shadows are
  painted under him on most maps, but not on Uruya (165) and Iranis
  (167), where some do not fit; the beams change with night and indoor
  rain, and the torches animate. Drafts:
  [`vampires-dawn-shades-stay-opaque-on-uruya-and-iranis`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-shades-stay-opaque-on-uruya-and-iranis.md),
  [`vampires-dawn-window-lights-stay-opaque-over-the-hero`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-window-lights-stay-opaque-over-the-hero.md),
  [`vampires-dawn-torches-glow-opaque-over-the-hero`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-torches-glow-opaque-over-the-hero.md).
* **A few tiles under the houses' shadows are drawn wrong** —Melsan's
  barrels flat grey, a piece of wall in Asran—: those maps fuse the tiles
  that do not fit, and the painted shadows make more of them. The
  question is in
  [`vampires-dawn-lights-and-shadows-over-the-hero`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-lights-and-shadows-over-the-hero.md).
* **The place titles —"Asgar's Castle" and the others— show with the hero
  and the characters in front of their letters**, and appear and go at
  once in the middle of their fade: they are a band of BG2, which the
  characters' objects go over. Draft:
  [`the-characters-show-in-front-of-a-band`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-characters-show-in-front-of-a-band.md);
  the fade is a question in
  [`a-picture-too-wide-for-the-objects-shows-as-a-band-of-bg2`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-picture-too-wide-for-the-objects-shows-as-a-band-of-bg2.md).
* **The titles of Shannar and the ice forest are not shown**: the maps
  have no background palette left for their colours. Draft:
  [`vampires-dawn-shannar-s-and-the-ice-forest-s-titles-have-no-palette`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-shannar-s-and-the-ice-forest-s-titles-have-no-palette.md).
* **Under Klennar's title a strip of roof goes black**: where the title's
  letters cross the layer above, the roof around them is not drawn while
  the title shows. Draft:
  [`a-band-s-inked-cell-hides-the-layer-above-under-it`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-band-s-inked-cell-hides-the-layer-above-under-it.md).
* **While Klennar's title shows, the villagers furthest from the hero are
  not drawn**: the title borrows their sprite slots for those seconds. See
  [A full sprite cache makes the furthest wait](../../divergences/a-full-sprite-cache-makes-the-furthest-wait.md#while-a-title-borrows-its-slots).
* **The ending's pictures are not shown**: the map has no room for their
  tiles. Draft:
  [`vampires-dawn-the-ending-s-pictures-are-not-drawn`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-the-ending-s-pictures-are-not-drawn.md).
* **At the execution in Shannar some of the crowd is not drawn**: the
  scene has more characters on screen than the map's sprite slots, and
  the ones furthest from the hero wait for one —until 2026-12-08 those
  drawn last did, and the crowd next to Asgar vanished while the Mayor
  talked—; and with the camera on the scaffold, away from the hero, a
  villager at its foot can be one of them. Task:
  [`vampires-dawn-the-execution-s-crowd-still-waits-far-from-the-hero`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-the-execution-s-crowd-still-waits-far-from-the-hero.md).

## The debug map

**In the debug build "New Game" starts in a room of the port's own**, map
1000 of `vampires-dawn/data/maps/`, so a part being tested is reached
without replaying the way there. "Continue" is untouched. Its two doors are
the gaps in the bottom wall, and each asks before jumping:

* **The game**, on the left: map 3, from its start, with the intro.
* **Valnar's room**, on the right: map 87, in Asgar's castle, in the bed
  where he wakes after his escape, with the switches and the variables of a
  saved game there. Valnar is a vampire, alone and at level 1; the scene
  where Asgar and Alaine come in plays on arrival.

As in [Zounds](../zounds/README.md#the-debug-map), `[maps] debug_start` is
where the room is entered, an autostart page of it puts Valnar in the party
once, and the clean build, `advocate build --release`, leaves the room out.
Task:
[`vampires-dawn-a-debug-map`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/vampires-dawn-a-debug-map.md).

## Its own System again (2026-10-12)

It builds with `VDBlutsys` and no longer with A Blurred Line's System:
what does not fit in the ROM goes to the `.msu`, which the game requires,
and with its gradient in `[windows.background]` —[The windows' background is the project's, by System](../../decisions/the-windows-background-is-the-projects-by-system.md)— none of its
screens is fused. Until the runtime draws gradients, its windows are the
gradient's average colour.

## Its own System (2026-10-11)

> Measured on 2026-10-11 with the tools of the-advocate's branch
> `tijereta-ventana-tiles` and the ports' of the same name.

- **Its screens fit with its own System, `VDBlutsys`**: the message
  window's frame took 28 tiles of 16, the actor choice's windows 158 of
  64, the shop's 166 of 96, and the item and equipment windows had to
  leave 160 pairs to their text; all of them are fused —[A window with a
  gradient is fused until it fits](../../optimizations/lossy/tiles/a-window-with-a-gradient.md)—.
- **The ROM doesn't**: "a piece of 65536 bytes needs a new bank, and the
  127 banks the cartridge has for data are taken". It keeps A Blurred
  Line's System, which builds.
- **Maps 15 and 150 are not the window's**: "this map can't carry a
  message window" says that no VRAM layout leaves the window's 8 KB next
  to what the map spends —576 background tiles, 436 sprite tiles and 130
  upper ones in map 15—. The window's bank is 256 tiles whatever the
  System.

## As of 2026-10-11, later still: troops past a byte, 21 maps out

> Measured on 2026-10-11 with the tools of the-advocate's branch
> `huron-tropas-dos-bytes` (`5d7d5601`) and the ports' (`29d4c24`). The
> sections after this one are the earlier snapshots of the same day, kept
> as they were.

- **A troop's place in the ROM is a word now**, so a cartridge can carry
  up to 32,768 troops instead of 255. Of the four maps that were out only
  for the troops, **98 and 182 come back**; with 327 or 339 on top of
  them, the build stops on the ROM's 127 banks, the same limit as the
  poses, and they stay out with them. 419 of the 440 maps go in, and the
  cartridge carries 266 troops.
- A battle with a troop past place 255 —troop 332, at place 260— was run
  in snes9x and in bsnes: the right enemy, its HP and, on winning, its
  experience. **Playing it is still to be done.**

## As of 2026-10-11, later: it builds from its project, with 23 maps out

> Measured on 2026-10-11 with the tools of the-advocate `0bb1120a` and the
> ports' branch `aguara-vd-toml`, the game read whole from its `.zip`
> —all 281 songs—. The section after this one is the earlier snapshot of
> the same day, kept as it was.

- **The project builds the release as committed**: `excluded` in
  `vampires-dawn/advocate.toml` lists 23 maps, each with what stops it,
  and `start_map` is 3, the game's own: its boot fits now. 417 of the 440
  maps go in; 2,227 pieces, 6.5 MB, travel in the `.msu`.
- It boots in snes9x with its `.msu` on map 3's "Skip Intro ?", and
  "Yes" takes it to the first house. **Playing it is still to be done.**
- **Each map alone**, next to map 8: 433 of 440. What stops the seven:
  the message window (15), VRAM (57, 99, 399), the mode 1 panorama (402,
  403) and map 1's grid, 147,232 bytes against 32 KB of WRAM. Since
  2026-10-10 maps 28, 95, 165, 195, 225, 236 and 351 stopped failing
  alone.
- **The whole cartridge asks for more than the maps alone**: with every
  map present, pages that teleport to them compile, more events come in
  and more of them are baked into the background. Map 150 then can't
  carry the window (609 background tiles; alone, 384), and 165 (Uruya)
  and 225 don't fit VRAM.
- **Two limits of the whole game decide the rest.** Its troops: 277,
  where a troop's place in the ROM is a byte (255); four maps whose
  troops nobody else uses are out for that. And what can't go to the
  `.msu`: the characters' poses, 4.3 MB of the ROM's 8, are uploaded on
  the fly and stay; nine maps with poses of their own are out so the
  rest fits the 127 banks. Each of those thirteen was tried back in: none
  returns without breaking the build.
- **Where the poses go**: the converter keeps one bank of twelve poses
  per character *and* per quantization, so a character whose colors come
  out differently in another map takes a bank of its own. 420 of the
  1,239 banks are such repeats. Sharing one quantization per character
  is what would bring back those nine maps, and make room for the others.

## As of 2026-10-11: it requires the MSU-1, and it builds

> Measured on 2026-10-11 with the tools of the-advocate's branch
> `tijereta-vd-msu` (e9a9488f) and the ports' (3a6ca29), with the 82 maps
> that don't convert excluded and starting on map 8, as the earlier
> measurements did. The older snapshots follow, as they were.

- **Its ROM does not reach.** Its data is 12.6 MB for the 7.94 the
  cartridge has —4.3 of them poses, 2.2 the maps' backgrounds—, and
  compressing what is reasonable leaves it about 1 MB short: the poses in
  LZ2 were the only thing that paid off, and they cost A Blurred Line
  frames. taro chose the MSU-1 rather than two cartridges: [the MSU-1 is
  required only when the ROM does not
  reach](../../decisions/the-msu-1-is-required-only-when-the-rom-does-not-reach.md).
- **So its project says `[rom] msu = "required"`, and it builds**: 1,533
  pieces, 5.3 MB, travel in the `.msu` —the maps' streams, the samples,
  the battlers, the panoramas' and big pictures' tiles—, and the rest fits
  in the 127 banks. How, in [the `.msu` file](../../internals/the-msu-file.md),
  "What does not fit in the ROM".
- It starts on map 8 in snes9x and in Mednafen with its `.msu`, and without
  it shows the screen that says the MSU-1 is missing. **Playing it is still
  to be done.**
- **The 82 excluded maps will ask for more ROM** when they convert, and
  what is left to send to the `.msu` is little: what stays in the ROM is
  mostly poses, which are uploaded on the fly.

## As of 2026-10-10

> Measured again on 2026-10-10 ([Other games, measured again](../../research/2026-10-10-other-games-measured-again.md),
> with the tools of the-advocate `1afe6457` and the ports at `951471f`),
> without fixing anything. What follows the next heading is the snapshot
> of 2026-10-06, kept as it was.

- **It still builds no cartridge**, and two limits of the whole game
  showed up: its `Music/` has 281 songs and the track number is a byte
  (unused files count too); and, with a copy of the game that only has the
  125 songs it names, its troops take 470 members where the table is one
  byte. Its start map, 3, doesn't fit the boot either: 46 of the 44 frames.
- With its own System, "the window needs 262 tiles of 256".
- **Each map**, next to map 8 and with the 125 songs: 359 of 440. What
  stops the rest: a song with more than 255 sounds (28), OAM (25), more
  than 120 events (15), VRAM (5), the tile animation in WRAM (4),
  panoramas (3).
- **The pages that compile**: 21,272 of 22,977 on the maps, 14 of 52 common
  events, 0 of 362 troop pages.

## As of 2026-10-06

> **A snapshot as of 2026-10-06.** What the survey of 2026-10-05 found
> ([Other games: the survey](../../research/2026-10-05-other-games.md),
> measured on `24e0223e` of the-advocate) and what the tasks that followed it
> changed up to 2026-10-06. It doesn't describe the port after that date.

The project is `vampires-dawn/` in the-advocate-ports, without MSU-1 and
without tests (see [Ports](../README.md)). **As of 2026-10-06 it doesn't
build a cartridge.**

## The game

440 maps, in English, with 274 MIDI themes and RM2k's own `Harmony.dll`.
It comes in a nested folder, with its installer. No DynRPG, no custom
fonts, an RM2k database.

## What the survey found (2026-10-05)

- **It builds no cartridge**: it uses more variables than the engine's
  256. The compilation of its pages stops there, so their count doesn't
  get measured.
- **Each map alone**: 0 of the 440: more than 256 variables (290 + 92), the
  window (19), OAM (19), battle animations (7), more than 120 events (7).
- **The window**: its System isn't in the game's copy; the survey used the
  RTP's, reduced.
- **The recommendation** put it last: it asks for redoing how the
  variables live —256 one-byte slots and 512 bytes of far RAM— for a
  single game.

## What changed after it (to 2026-10-06)

- **More than 256 variables degrade**: the ones without a slot leave the
  list with a warning, and the pages and events that use them stay out.
  Vampires Dawn gets past this (it names 600 variables). It still doesn't
  build, for other limits: maps with a panorama that doesn't fit, battle
  animations without room in the sprite bank (twenty-five excluded and
  more keep appearing) and the message window, which asks for 262 tiles
  against 256. (Task [`degrade-instead-of-failing`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/degrade-instead-of-failing.md).)
- **Map 1 without its animation box**: a map whose battle animation box
  doesn't fit in any VRAM layout is converted without it, with a warning.
  But that wasn't what stopped map 1: it is 300x300 and its background has
  597 unique 8x8 tiles, against the 544 of the biggest layout. (Task
  [`have-vampires-dawn-map-1-build-without-its-animation-box`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/have-vampires-dawn-map-1-build-without-its-animation-box.md).)
- **Fusing similar tiles**: 18 maps go over the ~544 background tiles (the
  biggest, Uruya, 817; the world, 597). With the fusion the background no
  longer blocks any of them, but what cuts is the sprite bank and the
  layer above —maps 15, 57, 95, 99, 150, 165 (Uruya), 225 and 399—, the
  mode 1 panels of maps 28, 402 and 403, and then the encounters. (Task
  [`merge-similar-tiles-when-the-background-doesnt-fit`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/merge-similar-tiles-when-the-background-doesnt-fit.md).)
- **Encounters with two-byte indices**: it has 779 troops and 136 zones,
  which didn't fit one-byte tables. With that the battle conversion passes
  (with maps excluded); next come the maps with more than 104 NPCs in OAM,
  and then map 1: "a stream of anim_tiles is 27264 bytes and 8192 fit in
  WRAM". (Task [`encounters-with-two-byte-indices`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/encounters-with-two-byte-indices.md).)
- **Uruya in 4bpp**, a throwaway experiment: map 165 alone, in mode 1 with
  both layers at 4bpp, fits in VRAM with room to spare (878 tiles); with
  Adeleine's palettes it keeps 19 distinct colors, with clustering by
  tile 73. (Task [`experiment-uruya-in-4bpp`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/experiment-uruya-in-4bpp.md).)
- **Decorative events as background**: in map 95 (Weg), 209 translucent
  `water1` events paint a river and took the whole sprite bank; baked into
  the background, with a knob. 5,483 candidates in the game, measured
  without looking at the drawing. (Task
  [`decorative-events-into-the-background`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/decorative-events-into-the-background.md).)
- **Four shortcuts**: the condition on direction (37 pages) and the random
  step and moving away from the hero (16 and 48). Map pages that compile,
  from a scan and not a cartridge, went from 21,214 to 21,272 of 22,977;
  what is left in `MoveEvent` is the hero's diagonal moves, about 45
  pages. (Task [`four-shortcuts-for-the-other-games`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/four-shortcuts-for-the-other-games.md).)
- **Parallel common events** don't run in the engine: Vampires Dawn has 35.
  (Task [`dashboard-against-the-whole-of-rm2k`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/dashboard-against-the-whole-of-rm2k.md).)
- **A ChipSet animation that doesn't fit in WRAM** (2026-10-10) keeps the
  tiles that cover the most cells moving and leaves the rest still: in
  maps 236 and 351, 9 of 51 and 5 of 37 water tiles stand still; in map
  1, the world, 100 of its 142, which cover only 4,275 of its 262,866
  water cells. Each in a cartridge with the starting map, map 1 then stops
  at its grid —180,000 bytes, against the 64 KB of WRAM it has—, and 236
  and 351 at the music: 281 songs, and the track goes in a byte. (Task [`tile-animations-that-dont-fit-in-wram`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/tile-animations-that-dont-fit-in-wram.md).)

The tasks named here are in `tasks/testing/` in the-advocate-work.
