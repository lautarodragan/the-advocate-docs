# A dead enemy goes at once, without fading out

## What

In RM2k an enemy that dies fades away: easyrpg's
`Scene_Battle_Rpg2k::ProcessBattleActionDeath` starts the enemy's death
timer at 36 frames, `Game_Enemy::UpdateBattle` counts it down one a frame,
and `Sprite_Enemy::Draw` draws the battler with an opacity of seven times
what is left —from 252 down to 7—, so it thins out over the background for
some six tenths of a second.

**On the console it goes all at once.** `scene_tick`, in
`runtime/battle_scene.s` in the-advocate, puts back the cells the enemy
covered from a clean copy of the backdrop, with the enemies still alive on
top, clipped to those cells and in drawing order, and uploads those rows
in the next vblanks, up to `SCN_SUB_BUDGET` bytes in each —see
[A dead enemy redraws only its cells](../optimizations/lossless/battle.md#a-dead-enemy-redraws-only-its-cells)—.
The enemy is seen whole until its rows go up, and then not at all: a small
battler in one frame, a large one over a few, a band at a time. Two that
die in the same turn go one after the other.

Seen in any game with battles, on the frame an enemy dies. The test game's
`tests/test_battle_scene.py` checks what is left once an enemy is gone,
not how it went.

## Why

Nobody tried the fade: the enemy has gone at once since the scene began to
be composed on the console, on 2026-09-21, and that change gave no reason
for it, of cost or otherwise. Before it the scene was one baked picture
per troop, and a dead enemy stayed on screen.

What a fade would cost was not measured. What stands in its way is how the
scene is drawn: the backdrop and the battlers are **one 8bpp layer**, BG1,
composed in far RAM, and a battler's pixels are indices into its palette,
not colours that could be mixed with the backdrop's under them. The
console's colour math mixes whole layers, or the objects with what is
behind them, not some pixels of a layer with others of the same one; and
fading a battler's palette fades it toward one colour, not toward the
backdrop, and fades with it every enemy of the same battler, which share
the palette. So a fade would take the dying enemy out of BG1 for its 36
frames —onto objects, or another layer—, or a new composition of its cells
on every frame. Making the enemy fade, if that is worth it, is a task of
its own.
