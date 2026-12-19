# What faces do not model

## What

`ChangeFaceGraphic` gives the message window a face —48x48 out of a
FaceSet, on the left or on the right, mirrored or not— and every box from
then on draws it, until another command changes or clears it or the
event that set it ends. Since
2026-10-15 the console draws it:

* **Its tiles go in the window's own text cells**, where RM2k draws it:
  cells 1 to 6 of text rows 1 to 6 on the left, 23 to 28 on the right. The
  text starts 72 pixels in with a face on the left —RM2k's `LeftMargin +
  FaceSize + RightFaceMargin`— and stops where the face starts with one on
  the right. The composer copies the face's tiles into the line's buffer
  after priming its background, as it composes a letter. A face costs the
  window no VRAM.
* **Its colours go in BG palette 1, on the window's lines only.** The text
  is palette 0 and the map owns every other entry, so an HDMA channel
  writes the face's fifteen colours on the window's first fifteen lines,
  one a line, before the face starts, and puts the map's own back on the
  fifteen lines after it ends, from the shadow of the colour memory, tinted
  as they are on screen. A face costs the map no colour.
* **Each face the game names is drawn once by the converter**: cut from its
  FaceSet, mirrored if the command asks, reduced to fifteen colours the way
  the slot screen reduces an actor's face, 1,152 bytes of tiles and 30 of
  palette. Vampires Dawn's 88 faces are 104 KB of an 8 MB cartridge.
* **A box compiled after a face is set is laid out for the room the face
  takes**, 168 pixels a line instead of 240: a box that no longer fits in
  one window becomes two, one key press each, as any box the console's
  narrower window splits.

**And the battle draws it too**, since 2026-12-18, on the boxes of a
troop's pages, which RM2k shows in the same window: at the same place, the
text as far in, and the face the same state —a battle starts with none, a
page's stays for the next page's boxes, and past the battle for the map's
page that started it—. The lines of the fight itself, an attack's and the
rest, are another window's in RM2k and have none there either. The face is
drawn with objects, of which the battle has no other, and its colours are
borrowed from the first battler's palette on the lines under the scene: it
costs the scene no colour. See [the battle's VRAM](../internals/vram.md#battle-doesnt-use-the-layout)
and [the battle's face in colour
memory](../internals/cgram.md#and-in-battle-from-the-first-battlers).

What does not come out as in RM2k:

* **A box with a face draws the window's background even if
  `MessageOptions` asked for none.** With a background, nothing of the map
  shows on the window's lines and the palette swap shows nowhere. Without
  one the map is visible on those lines, and whatever pixels of it use
  colour entries 17 to 31 took the face's colours for the 80 lines of the
  window, across the whole screen. On Zounds' ship, map 21, that was the
  whole floor and walls under the boss's speech, in bands: taro saw it on
  2026-10-20 (the task
  [`zounds-the-ship-s-transparent-messages-come-out-broken`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/zounds-the-ship-s-transparent-messages-come-out-broken.md)).
  Since that day `msg_face_begin`, in the runtime's `message_face.s`, takes
  the bare bit off the window when the box opens with a face. Walking each
  page in order, the boxes that ask for a face in a bare window are 123 in
  Vampires Dawn, 34 in Zounds and 15 in Desert Nightmare; the other games,
  none. A bare box without a face is still bare. And so is one, or the one in
  [a game's own frame](what-a-message-s-frame-does-not-model.md), whose face
  is blank —a FaceSet with nothing drawn, which moves the text aside for a
  portrait shown as a picture—, in a game that frames its messages with
  pictures: there is no face to have a background.
* **The face's transparent pixels do not show the window behind them.** A
  4bpp cell is one palette, and the face's cells are palette 1: a
  transparent pixel takes the colour the window's background has where
  RM2k draws the face, and is then one of the fifteen. Since a face always
  has the window's background behind it, it looks the same.
* **In battle, a face's transparent pixels have the map's window behind
  them**, which is sixteen lines shorter than the battle's: where a System's
  background is stretched over the window, they are the colour it has a
  little higher or lower. Measured on 2026-12-18 over the faces the troops'
  pages name: nine of Vampires Dawn's eighteen have such pixels, at most 41
  of 2,304; two of Dooms 2's, at most 303; none of The Way's nine nor of The
  Longing Ribbon's one.
* **A battle that opens with a face's box shows the face when its mosaic is
  over**, a frame after the text, which is in the mosaic: the console's
  mosaic does not reach the objects. In RM2k the box comes after the
  transition, whole. And one a `TerminateBattle` ends leaves without the
  face, with the text of the last box still there.
* **A face has fifteen colours**, and a FaceSet face can have a hundred:
  Adeleine merges them, the least visible first, as for the slot screen.
  The RTP's faces have 125 to 150 colours each, and lose their finest
  shades.
* **The box's width is decided when building, and the face when playing.**
  RM2k's face is one state the whole game shares, which the foreground
  interpreter clears as it starts an event and as it finishes one
  —`Game_Interpreter::Push` and `OnFinishStackFrame`, easyrpg—, and a
  battle clears as it starts; so a foreground page —one the player starts
  by talking or touching, or an autostart— shows none until it names one,
  and a parallel page, a common event called from another page and a page
  another page calls show whatever there is. The console does the same
  since 2026-10-19, `face_forget` in the runtime: until then it kept the
  face past the page's end, and taro saw Zounds' save point and chests
  with someone else's face (the task
  [`zounds-a-message-shows-a-face-it-should-not`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/zounds-a-message-shows-a-face-it-should-not.md)). The compiler walks each page in order
  and knows the face after a `ChangeFaceGraphic` in it; before any, it
  does not ask what kind of page it is. In a game that shows faces at all
  it lays those boxes out for a face anyway, and a box that in RM2k had
  the whole line comes out laid out for 168 pixels with no face beside
  it: more boxes, nothing lost. The guess was made while the console kept
  the face past the page's end —in Vampires Dawn 2,160 of the 2,686 pages
  with a face command end with one still set—; now it is only right for
  the pages that run inside another, or in parallel. A page
  that cleared the face gets the whole line. The other way round, a face
  set in one arm of a branch and not in the other leaves the compiler with
  the last one it saw: a line laid out for the whole window under a face is
  cut at the window's edge, where the composer cuts every letter that would
  paint past it.
* **The face travels in the saved game only with a page.** RM2k saves
  `Game_System`'s face; here it goes with the page an `OpenSaveMenu` saved
  in, which goes on when the game is loaded (`fg_capture` in the
  runtime's `save_game.s`), and a game saved from the menu loads with
  none, until the next `ChangeFaceGraphic` —a face a parallel page left
  is lost—. The window's other options do not travel either.
* **The colours written back after the face are the ones on screen when the
  box opened.** A tint that changes while a box with a face is up —a
  parallel event's— reaches the map above and below the window at once, and
  the window's lines at the next box.
* **`InputNumber`'s digits do not move for a face.** RM2k puts the number
  window past a face on the left (`LeftMargin + FaceSize +
  RightFaceMargin`); here the digits stay where they go without one. A
  choice's bar does follow the face since 2026-11-02: until then it ran
  under it (see
  [the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-choices-cursor-runs-behind-the-face.md)).
* **A FaceSet that is neither the game's nor the RTP's** gives a face of the
  window's background alone, blank, with the text still moved over for it,
  and a `face-missing` degradation.
* **Writing the colour memory in the horizontal blank is "fragile" on the
  real console** (fullsnes's word): one colour a line, which is what this
  does, is what commercial games did; the prototype that measured it in the
  research wrote up to eight in snes9x, bsnes and Mesen-S. It is not yet
  seen on taro's console.

## Why

No game of the eight puts the face on the right or mirrors it —measured
over every page of their dumps on 2026-10-15—, and three use it at all:
Desert Nightmare on 1,848 boxes, Dooms 2 on 717, Vampires Dawn on 8,100.
The window's 256 tiles are fixed in every VRAM layout and its palette has
no room, so a face had to cost neither: the text cells it covers are free
because the text moves over, and the window's lines are the only place
where the map's colours can be borrowed without showing. The alternatives
—sprites, hidden on the window's lines by the object mask that keeps the
characters under the window; a reserved palette, which eleven of A Blurred
Line's maps already lose colours to the window for— cost VRAM or colours
on every map for three games. The measurement is in section 4 of [The
windows, made cheaper](../research/2026-10-11-the-windows-made-cheaper.md),
and the task is
[`draw-the-faces`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/draw-the-faces.md).

## How it applies

`OP_FACE` is in `rm2k-snes-bytecode`, and its arm in the event compiler's
`compile.rs`, with `Ctx::face` and `box_faced` deciding the width; the
faces are swept by `indices::faces`, drawn by `faces.rs` in
`rm2k-snes-screens` and emitted as `message_face_N` and `message_face_ptr`
by `rm2k-snes-mapdata`. In the runtime everything is in `message_face.s`,
with hooks in `messages.s`, `vblank.s`, `interpreter_message.s` and the
reset, and `face_forget`'s where a foreground page starts and ends and
where a battle starts. The test game's `test_faces.py` shows the five boxes.
The battle's is `battle_face.s`, hooked in `ba_compose`, `ba_page_message`
and the battle's loop; the compiler's, `starting_face` and `reflow_from` in
`troops.rs` of `rm2k-snes-events`; and its tests, `test_troop_faces.py`.
