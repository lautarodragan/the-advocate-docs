# Lossy optimizations

What **trades fidelity for fit**: something RM2k draws or plays is drawn
or played a little differently so that the game fits the console.

A game made for a PC asks for things a Super Nintendo doesn't have: more
colors in a window than a palette holds, more distinct tiles than video
memory, more sounds than the sound chip can index. The tools treat each of
those limits the same way: **lose the least, say so, and keep building**.
The build prints a warning naming what was lost, and what was decided is
written down next to the game —the converter's log, the game's
`build/<cartridge>/adeleine/` images, its patches—, so it can be reviewed
and changed.

Refusing to build would be the safer-looking answer, and the worse one: a
game that runs with a missing effect can be played, measured and fixed; a
game that doesn't build can only be guessed about.

## What a game can choose

Some of those choices belong to the game, not the tools, and are knobs in
its `advocate.toml`:

- **Another System graphic**, when the game's own is not the one the port
  should show, or costs what the cartridge doesn't have: one from the
  game, from the RTP, or one made for the port.
- **A background of its own for a System's windows**, a colour or a
  gradient: see [the windows' background, a colour of the
  project's](lossy/tiles.md#the-windows-background-a-colour-of-the-projects).
- **Decorative events as background**: see [decorative events become
  background](lossy/events.md#decorative-events-become-background). It is off by default,
  because it changes how those maps are drawn.

- **The variables to keep that no page names**, `[events] kept_variables`,
  for a game that reaches them through another variable: see [a variable no
  page names is not
  kept](../divergences/a-variable-no-page-names-is-not-kept.md#how-a-game-keeps-them).

What is left out of an event page that uses a command the console can't
run yet is not an optimization but a gap: it is in [The engine against
RPG Maker 2000](../progress/engine-vs-rm2k.md), and the converter's report
lists, for every map, which commands keep which pages out.

One page per part of the port:

## [Colours](lossy/colours.md)

* [Adeleine merges the least visible colours](lossy/colours.md#adeleine-merges-the-least-visible-colours)
* [The message window takes its colours from every background](lossy/colours.md#the-message-window-takes-its-colours-from-every-background)
* [An event without a palette borrows one](lossy/colours.md#an-event-without-a-palette-borrows-one)
* [The timer borrows a character's palette](lossy/colours.md#the-timer-borrows-a-characters-palette)
* [The raindrops are lent a palette](lossy/colours.md#the-raindrops-are-lent-a-palette)
* [Seven palettes on a map with battle animations](lossy/colours.md#seven-palettes-on-a-map-with-battle-animations)
* [The screen flash changes every other frame](lossy/colours.md#the-screen-flash-changes-every-other-frame)

## [Tiles](lossy/tiles.md)

* [Similar background tiles are fused, as a last resort](lossy/tiles.md#similar-background-tiles-are-fused-as-a-last-resort)
* [A ground with too many tiles goes at 4 bits](lossy/tiles.md#a-ground-with-too-many-tiles-goes-at-4-bits)
* [A window with a gradient is fused until it fits](lossy/tiles.md#a-window-with-a-gradient-is-fused-until-it-fits)
* [The windows' background, a colour of the project's](lossy/tiles.md#the-windows-background-a-colour-of-the-projects)
* [A panorama's similar tiles are grouped](lossy/tiles.md#a-panoramas-similar-tiles-are-grouped)
* [A map that shows its panorama gives up its layer above](lossy/tiles.md#a-map-that-shows-its-panorama-gives-up-its-layer-above)
* [A ChipSet animation that does not fit in WRAM stands still in part](lossy/tiles.md#a-chipset-animation-that-does-not-fit-in-wram-stands-still-in-part)
* [The ChipSet animation's clocks come from the game tick](lossy/tiles.md#the-chipset-animations-clocks-come-from-the-game-tick)
* [The choice bar keeps one of its two drawings](lossy/tiles.md#the-choice-bar-keeps-one-of-its-two-drawings)

## [Events](lossy/events.md)

* [Translucent events are baked](lossy/events.md#translucent-events-are-baked)
* [Decorative events become background](lossy/events.md#decorative-events-become-background)
* [Still events that animate past the sprite bank](lossy/events.md#still-events-that-animate-past-the-sprite-bank)
* [Still events that animate share one phase](lossy/events.md#still-events-that-animate-share-one-phase)
* [A common event declared a counter is one opcode](lossy/events.md#a-common-event-declared-a-counter-is-one-opcode)
* [A common event declared a menu is a screen of the engine](lossy/events.md#a-common-event-declared-a-menu-is-a-screen-of-the-engine)

## [Pictures and animations](lossy/pictures-and-animations.md)

* [Battle animations on the map, shrunk where the map has no room](lossy/pictures-and-animations.md#battle-animations-on-the-map-shrunk-where-the-map-has-no-room)
* [Pictures in sprites: scaled, fifteen colours](lossy/pictures-and-animations.md#pictures-in-sprites-scaled-fifteen-colours)
* [Big pictures in mode 1, 105 colours](lossy/pictures-and-animations.md#big-pictures-in-mode-1-105-colours)
* [Pieces over a big picture, a palette a number](lossy/pictures-and-animations.md#pieces-over-a-big-picture-a-palette-a-number)
* [The zoom in mode 7, with a 255-tile texture](lossy/pictures-and-animations.md#the-zoom-in-mode-7-with-a-255-tile-texture)
* [The title at 16 colours a tile when it does not fit](lossy/pictures-and-animations.md#the-title-at-16-colours-a-tile-when-it-does-not-fit)
* [Light battle backdrops in the ROM](lossy/pictures-and-animations.md#light-battle-backdrops-in-the-rom)

## [Audio](lossy/audio.md)

* [Each sample at the rate its worst package allows](lossy/audio.md#each-sample-at-the-rate-its-worst-package-allows)
* [Past 256 samples, the least used are dropped](lossy/audio.md#past-256-samples-the-least-used-are-dropped)
* [A package whose music would go below 6 kHz is relieved](lossy/audio.md#a-package-whose-music-would-go-below-6-khz-is-relieved)
* [Sound effects borrow two of the music's voices](lossy/audio.md#sound-effects-borrow-two-of-the-musics-voices)
* [A song the map plays only to leave, or apart, goes up alone](lossy/audio.md#a-song-the-map-plays-only-to-leave-or-apart-goes-up-alone)

## [Tables of a fixed size](lossy/tables-of-a-fixed-size.md)

* [Graphics a move route switches to](lossy/tables-of-a-fixed-size.md#graphics-a-move-route-switches-to)
* [Events that walk by a movement type, past the route slots](lossy/tables-of-a-fixed-size.md#events-that-walk-by-a-movement-type-past-the-route-slots)
* [Variables](lossy/tables-of-a-fixed-size.md#variables)
* [A troop of more than eight enemies](lossy/tables-of-a-fixed-size.md#a-troop-of-more-than-eight-enemies)
