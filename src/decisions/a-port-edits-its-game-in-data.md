# A port edits its game in `data/`

## What

**What a port changes in its game is edited in its `data/`, and
committed**: a map, a common event, a ChipSet, an image. Since
2026-12-12, taro's: the task
[`the-ports-edit-data-instead-of-patching-it`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/the-ports-edit-data-instead-of-patching-it.md).

`data/` is the game dumped by `advocate import` —the resolved view of its
maps and database, see [data/ is the resolved
view](data-is-the-resolved-view.md)— **and its images**, RM2k's image
folders as the game spells them —`ChipSet/`, `Picture/`, `System/`…—, so
an image is edited where a map is; an `.xyz`, RPG Maker's own format, comes
in as its PNG, with nothing lost, since 2026-12-21. The build reads the game's data and
images from `data/` and from nowhere else; only the music and the sounds
come from the game's `.zip`, which is never touched.

**`just dump` is the way back**: it writes the game as its author left it
over `data/`, and then `git diff` shows exactly what the port changed, to
be kept or let go hunk by hunk. A change of the game's own, the day there
is one, comes out mixed with the port's edits in that same diff.

**An edit can be made in RPG Maker too**: `advocate export data <the game
unzipped>` writes `data/` as RPG Maker's files, edits included, the editor
edits them, and `advocate import --game-dir <that directory>` writes them
back over `data/`; what the editor changed is the diff. `data/` exported
and imported without editing comes back identical. Since 2026-12-12,
taro's: the task
[`advocate-export-cannot-write-back-a-port-s-data`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/advocate-export-cannot-write-back-a-port-s-data.md);
how, in [The tools](../tools.md#a-ports-game-in-rpg-maker-and-back).

**What each edit is, and why, lives in the book**, in a page of the game's
port, "What the port changes": where in the game, what it was, what it is
now and why, with a picture of both where it is something seen. The JSON
has no room for a comment, and here there is room for the picture. One page
per game, the same in every game, and written only there: the port's
`data/README.md` says so and no more. taro's, since 2026-12-24, when it
began with [A Blurred Line's](../ports/abl/changes.md); a game that has no
page yet keeps its whys in its `data/README.md`, where they all were.

**A map numbered from 1000 on is one the port added**: its JSON and
`.tiles` in `data/maps/`, its node in `maps.json` like any other. Today
the only such map is a port's debug map, which the tools take as the
debug map by that number —see [The pause menu](../internals/the-pause-menu.md)—.
Where "New Game" lands while the map is in the cartridge is not in its
JSON but in the project file, `[maps] debug_start` (`[debug] start`
until 2026-12-20): `data/` carries nothing
RPG Maker's files have no place for, so it goes through the editor whole.

**`patches/auto/` stays**, where a port has it: it is what the converter
decided about the game as `data/` has it, edits included, and not a
change to the game. **No transformation of the game goes in the
project's `advocate.toml`** either: what is seen or played differently is
an edit in `data/`, where the diff shows it.

## Why

**Until then a port changed its game through patches**: whole files in
`patches/manual/` that the converter put over the dump —a forked map, a
common event redone, an image that replaced the game's by name— and
ChipSets added as a database record and a recipe the converter built the
image from on every build. Each kind had its own mechanism, its own
checks and its own cache, and what a port had changed was never in one
place to read: the fork was a whole file, and what it changed against the
game had to be worked out by comparing it with the dump by hand.

**In `data/` the diff is the edit.** git already tracks what changed and
shows it; `just dump` brings the game back, and with it the diff of what
the port changed. A forked map whose game's version moved went stale
silently; an edited map shows the game's change beside the port's.

**The images came in because an edit is one**: a ChipSet the port draws,
a picture redrawn for the console. Music and sounds stayed out: they are several times the
images' weight in the big games, no port edits one, and the build reads
them from the `.zip` as before. **What a port adds goes in `data/` too**, since
2026-12-21, in its `Music/` and `Sound/`: the build reads them together with
the game's, and one of a name the game has takes its place. The first was
the sound of a movie rebuilt out of pictures, which went when the movie
itself could be played. An import leaves them alone,
so whatever is in those two folders is the port's.

**What it costs**: the games' images are committed in the ports'
repository, which is private, as their data already was.

**What it lost**: the ChipSets a recipe built were checked against their
recipe and against the map they replaced —that the recipe drew over no
slot the map drew, that a copied tile kept its source's passability—.
Those checks held while the images were built; the images are fixed
files now, and the checks are in the history with the recipes.

## Pictures drawn for the console

A picture tied to the screen is scaled from RM2k's 320x240 to the console's
256x224, and **text drawn one pixel wide does not survive four fifths**:
redrawing Frozen World's menu flat at RM2k's size blurred again. So a
port's own picture can be drawn at the console's resolution, and the
project names it:

```toml
[graphics]
console_pictures = ["MyMenu"]
```

It is shown unscaled, with its centre where RM2k's lands: the runtime
places a picture by its centre and half its size in RM2k's pixels, so the
converter gives it the size RM2k would scale to it —an 88x56 picture is
110x60— and the corner comes out the same on both sides. No runtime change, in the
sprites and in the big pictures' layer alike. A zoom, or a picture fixed to
the map, would scale it, and is refused. In RPG_RT such a picture would
look small: it is the console's, not the game's. Since 2026-10-19, with
Frozen World's menu, which is a [window](show-window.md) since 2026-12-21
and no longer uses it; Desert Nightmare's intro titles do. Until 2026-12-12
the pictures were files in `patches/manual/Picture/` that replaced the
game's by name.

## How it applies

- `advocate export` writes `data/` back as RPG Maker's files: `export.rs`
  in `rm2k-snes/advocate`, with Ditto's `pack`, which takes either view,
  and `images::export` in `rm2k-project` for the image folders and the
  songs and sounds the port adds.
- `advocate import` brings the image folders: `images.rs` in
  `rm2k-project`, in the-advocate. `Environment::unpack` hands every tool
  the game with the dump's images in place of its own, a directory of the
  cache named by what it holds; the cartridges' fingerprint takes each of
  the dump's files with its name.
- The debug map: `new_maps` in `rm2k-snes-cartridge` and `start.rs` in
  `rm2k-snes-convert`, each with `FIRST_NEW_MAP`.
- `[graphics] console_pictures`: `Cropped` in
  `rm2k-snes/convert/src/pictures.rs`, and `Screens::place_unscaled` in
  `rm2k-snes/images/src/show_picture.rs`.
- Each port's edits and their why: its "What the port changes", here, or
  its `data/README.md` in the-advocate-ports until it has that page.
- It replaced two decisions, deleted that day: "A port's own files replace
  the game's, by name" (2026-10-19) and "The manual patches are one folder
  per kind of asset" (2026-10-19); their URLs lead here.
