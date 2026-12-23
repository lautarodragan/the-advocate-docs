# A flash on someone else's palette

## What

On the console `FlashSprite` is **a CGRAM tint**: `paint_flash` uploads the
character's whole palette, so it tints everything that shares it —another
event with the same graphic, one that was lent the palette, or the hero when
the leader is also an NPC on the map—. **RM2k applies it to the sprite's
image**, that is, to just one. They are two different things.

## Measured

Before accepting it, on 2026-09-13, the compiler defended itself by not
compiling any page that flashed an event sharing a graphic: that cost **51
pages**, and one of them —`EV0027` on map 20— is the Bum's cutscene, without
which the player shows up invisible in Rat Tracks B2 and the game cannot go
on. There the one that flashes is `BumGuardingEntrance` and the one tinted
with it is `InnBum`: both are `Future3:1`.

It is seen in the test game's `test_flash.py`, in the-advocate: on the
workshop the Mover flashes red, and his Twin, the same graphic two cells
away, flashes with him —the golden `flash-mover`—. Until 2026-11-29 it was
A Blurred Line's `flash-shared` case, on its map 6, where the target was the
Kersh NPC and the one tinted with him the hero.

## How it looks today

Wally guards it at every build, in every game: the split stops the
build if anyone but a possible leader goes into a leader's palette
(`hold` in `rm2k-snes/wally/src/sprites/split.rs`, in the-advocate),
because there the one that leaks is the hero, who is on screen all the
time. Until 2026-11-25 it was a test of the ABL port, over three of its
maps. **It protects the leader and not the one that
flashes**: the target is decided at run time and the hero is the only one
that can be known at conversion time, so a flash on another event would leak
just the same.

Since 2026-12-23 a graphic only the hero shows can go **beside a leader an
event draws**, in the entries his palette leaves: a flash on that event tints
the hero while he wears it. The Frozen World's battle: a blow on the wizard,
with a plate as the cursor.

## When it stops being enough

When the one sharing the palette is next to the one that flashes and it
shows. The general way out would be to give the one that flashes a palette
of its own, on the fly, and today there is none free: the tight maps already
ask for more than eight.
