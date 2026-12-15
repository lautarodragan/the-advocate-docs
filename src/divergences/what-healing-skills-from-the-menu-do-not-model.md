# What healing skills from the menu do not model

## What

A healing skill used from the pause menu's skills screen —Tech Skill in A
Blurred Line, Skill or Special in other games— does what RM2k's
`Scene_ActorTarget` does with a skill: the actor choice with the skill's
name, the cost's term and its cost; the bar on the chosen row, on the user
for a skill on oneself, or over the whole party for one on the party; A
heals, **stays there**, and spends the SP only if it was of use; the fallen
are raised by a skill that cures death. Measured against the 2015 RPG_RT
under Wine and easyrpg-player's `Game_Party::UseSkill` and
`Game_Battler::UseSkill`. What it does differently:

* **The randomness is the battle's**, the sixteen-bit xorshift of
  `rm2k-snes-battle` with its own seed, and not RPG_RT's: a heal falls in
  the same range —the skill's power, the user's attack and spirit, the
  variance— but not on the same number. The console computes it with the
  battle's code; ABL's tests hold each heal to the range and the SP to the
  cost, RM2k's rules, since 2026-11-27. Until 2026-12-15
  `field::use_skill` of `rm2k-snes-battle` gave the exact number for a
  seed; only its own tests asked it by then, and it went.
* **No sound.** RPG_RT plays the first sound of the skill's animation on a
  heal that was of use, and its buzzer when it was not; the port plays
  neither, as its menus play no system sound at all.
* **The party's rows are the console's**: the choice is the medicine's,
  over the pause menu's party panel, with the SP on its fourth line, under
  the HP —see [What the party panel does not model](what-the-party-panel-does-not-model.md)—.
  Until 2026-11-01 it had no SP line, and the SP the skill spent were only
  seen back in the list's status line.
* **The name goes in two lines** of eleven cells, as a medicine's, cut at a
  space where it fits, or in the middle of a word that does not
  ("LifeFromDec" and "ay"); RPG_RT writes it whole in one. **The cost has two
  places**, as in the list.

## How it applies

The choice is `target_screen` in `runtime/menu.s` and the skill's part of
it in `runtime/actor_choice.s`; the effect is `sk_heal_use` in
`runtime/skills_screen.s`, over the battle's `ba_skill_effect` and
`ba_variance`. The tests are
`test-game/tests/test_skills_menu.py` in the-advocate, at the test
game's camp —until 2026-11-30, `tests/rpgmaker/test_healing_skills.py` of A
Blurred Line—. The task is
[`healing-skills-from-the-menu`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/healing-skills-from-the-menu.md).
