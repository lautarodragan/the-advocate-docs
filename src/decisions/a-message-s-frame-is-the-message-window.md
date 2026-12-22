# A message's frame is the message window

## What

**The converter turns the pictures a game frames its messages with into the
message window**, in every game, without being asked, and says in the
build's log which ones, on which maps, and what it left alone and why.

A game that wants a window RM2k does not have sets `MessageOptions` to a
transparent one, shows a picture where the window would be —a frame, or a
frame and its fill, one over the other—, writes over it and erases it. Ib
does it, and Zounds with its signs; and of the games surveyed, Unterwegs in
Düsterburg and Alter Aila. Desert Nightmare did, and its port drew it as a
System by hand before this.

The rule knows no game. Over each page, in order, with the common events it
calls, a picture is a frame if, **while a message shows with the window
transparent**:

1. it is up at a constant place of the screen, not the map's, at its size;
2. what it draws —without its transparent colour— is inside the rectangle
   the window takes at the position `MessageOptions` asked for, give or take
   12 pixels;
3. and covers 40 % of it or more. Less is a portrait or a caption, and
   stays a picture —or, for a portrait with no room on its map, becomes [the
   message's face](a-portrait-with-no-room-is-the-message-s-face.md)—.

**On doubt it stays a picture**: one that slides into its place, one whose
place is in variables, one command that shows it over different pictures
each time. A project can say no to one by its name:

```toml
[graphics]
not_message_frames = ["sign"]
```

taro's, on 2026-12-16: the tools do it and write it in the log, and offering
it instead of doing it is for when there is an interface to offer it in.

## Why

**The message window is the one thing of that size the console draws over
the map.** A picture 320x80 is some 240 tiles: as objects no map has room
for it, and on BG1 it takes the map's place, which is why every line of Ib's
dialogue blacked out the room. The window already lives on BG2 with its
tiles, its palette and its text area on every map, and it is drawn from a
picture: from a System, or, now, from these. It costs no VRAM, no palette
and no map its colours, on every map of the game; some 17 KB of cartridge a
frame; and a vblank when a box opens in another window than the last one's.

**A rule, and not a key each port writes**, because the pattern is in the
data: the four games say it in different words —which common event, in which
order, with how many pictures, at which position— and mean the same. Measured
over the thirteen ports and the two surveyed games, it takes frames and
nothing else —[the list is in the task](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-message-s-pictures-drawn-over-the-map.md)—.

**At the message, and not at the `ShowPicture`.** Zounds shows the box of its
pick-axe first and makes the window transparent after. What makes a picture
a frame is that a message is written over it.

**Cut, and not scaled.** RM2k's window is 320 pixels wide and the console's
256, and a frame scaled to four fifths has strokes of one pixel in some
places and none in others. A stretch of columns goes from its middle, where
what meets looks most alike, so its corners and its edges are the game's,
only shorter. Its sides go where the rest of the screen says: Ib's box
starts a quarter of the screen in, beside the portrait, and here too.

**The frame is a state apart from the System**, as a picture is in RM2k. The
commands only say which frame is up and where; the box that opens decides. So
a game can erase the frame and set the window back in any order, and one that
wraps each message in both pays for the change of window only when it leaves
its frame for its own window.

## How it applies

- `message_frames.rs` in rm2k-snes-convert has the rule and what it writes:
  a dump of the cartridge's own, with the `ShowPicture` as a
  `ChangeSystemGraphics` named `@frame-`, the `ErasePicture` as the bare
  prefix and a fade as the wait it made. Every stage reads that dump, so a
  map whose frame this takes plans its pictures without it.
- `frame.rs` in rm2k-snes-screens draws it, and `message_window.rs` fits it
  in the window's colours and tiles as any System's.
- `window_system.s` in the runtime has `MSG_FRAME`, and `frame_place`, which
  decides which window a box shows. `frame_mask` hides the characters only
  where the frame is.
- What it does not do: [What a message's frame does not
  model](../divergences/what-a-message-s-frame-does-not-model.md).
