# A portrait with no room is the message's face

## What

A game can draw who speaks as a picture beside the message instead of with
`ChangeFaceGraphic`: Ib does, on 86 maps, with portraits of 72x71. **Where the
map has room for that picture, it stays one, at its size and its place. Where
it does not, the message shows it as its face**, 48x48, where RM2k would
draw one. The converter does it without being asked, writes in the build's
log which maps got which, and lists every one that became a face in
`degradations.json`, as `portrait-as-face`.

The rule knows no game. A picture is a message's portrait if, while a
message shows with a transparent window:

1. **the message has a face that draws nothing** —a blank square of a
   FaceSet of the game's—, which is how a game moves the text aside in RM2k
   without showing a face;
2. the picture is up at a constant place of the screen, at its size, inside
   the window's rectangle, and is not the frame;
3. and what it draws **covers the whole square where that face would go and
   does not reach the text**.

From there, every `ShowPicture` of the same picture at the same place in the
page is one, and the face goes when the picture does: the `ErasePicture`
gives the message its blank face back.

**It is decided by map, whole**: a conversation never has one line with the
picture and the next with the face.

## Why

The portrait at its size is the game's, and taro chose to keep it wherever it
fits (2026-12-21); but a picture of 72x71 with its own colours fits on some
twenty of Ib's maps, and on the others nothing said who was speaking. The
message's face costs the map no tile and no colour, so it fits on every one.

**It asks the conversion, and predicts nothing.** Whether a picture fits
depends on the map's palettes, its characters and its other pictures, and
changes each time one of those is made cheaper. So the maps are converted
with their portraits as pictures, and only then are the ones not drawn made
faces. A portrait that starts to fit is a picture again on the next build,
with nothing to edit.

**The blank face is what tells a portrait from any other picture.** Without
it there is no place for a face: the text would be under it. A game with its
portraits beside a message and no blank face keeps them as pictures.

**Shrunk whole, and not cropped.** The square of a face is smaller than the
portrait; a crop at the original's scale lost the hair or the chin of most of
Ib's, and which part matters is different in each. Shrunk with a Lanczos
filter it has the portrait's border too, in one pixel.

## How it applies

- `message_frames/portraits.rs` in `rm2k-snes-convert` has the rule, on the
  same walk that finds [the frames](a-message-s-frame-is-the-message-window.md),
  and `convert.rs` the second attempt.
- `portrait` in `faces.rs` of `rm2k-snes-screens` shrinks it, and reduces it
  to a face's fifteen colours as any face.
- Its colours go in a palette the map leaves free: [the CGRAM
  split](../internals/cgram.md#a-messages-face-borrows-palette-1-on-the-windows-lines).
- The test game's `test_message_portraits.py` shows the same message on a map
  with room for the pictures and on one with none.

What stays a picture, and so may be missing:

- a portrait **a common event shows by itself**, which belongs to no map: the
  maps cannot say whether it fits;
- one on the side the blank face is not on;
- one a page leaves up for another page to erase keeps its face only until
  the page ends, when RM2k forgets it.
