# What attributes do not model

## What

Since 2026-10-15 the battle applies RM2k's attributes —the database's
`Attribute`s, Sword, Flame and the rest— as easyrpg-player's
`ApplyAttributeMultiplier` does for RPG Maker 2000. Of the attributes a hit
carries, the target's rank in each, `A` to `E`, gives that attribute's
rate —`a_rate` to `e_rate`—; within a kind, physical or magical, the best
rate counts, and with both kinds the effect goes through both,
`magical * (physical * effect / 100) / 100`. It is applied after the base
damage and before the critical and the variance. A skill carries its
`attribute_effects`; an actor's normal attack, the `attribute_set` of the
weapons in its first two slots; an enemy's attack, nothing. An enemy's rank
is its `attribute_ranks`; an actor's, its own, one step up if any armor it
wears carries the attribute. Since 2026-10-18 a skill with
`affect_attr_defence` —Heat Barrier, Cold Barrier— shifts its target's rank
in each attribute it carries one step for the rest of the battle, more
resistant on an ally and weaker on an enemy, never more than one step
either way, with a roll against the skill's hit chance per attribute and no
roll at the bound (`Game_Battler::ShiftAttributeRate`); the damage reads the
shifted rank. A healing skill from the menu goes through the same, on the
actor it heals, with no shift. And an actor's skill with a physical
attribute, unless it has `affect_attr_defence`, is greyed in the battle
list and the menu unless a weapon it holds carries that attribute
(`Game_Actor::IsSkillUsable`; `ba_weapons_allow` in `runtime/battle_weapons.s`).
See `runtime/battle_attributes.s` in the-advocate, the console, and
`rm2k-snes/battle/src/attributes.rs`, what the converter reads of the
database for it; until 2026-12-15 that file was also the model's, the
battle played in Rust, which went.
What is not the same:

* **An actor a troop page takes out and brings back comes in with the
  database's ranks.** In RM2k its shifts stay with it until the battle ends
  or it falls; here coming back clears them, as for one who gets up.
* **An effect past 32,767 before the variance is held there**: the console
  multiplies in thirty-two bits and keeps sixteen. No game comes near: the
  damage's cap is 999.

## How it applies

The tables are the converter's (`attributes` in `emit.rs` of
rm2k-snes/mapdata), outside bank 0, and only for the attributes a carried
skill or weapon can carry; the scratch is the zero page's. The shifts take
far RAM, a byte per combatant and attribute, only for the attributes some
carried skill can shift. The tests are the test game's
`tests/test_battle_attributes.py`, in the-advocate —A Blurred Line's
`test_battle_attributes.py` and `test_battle_attribute_shift.py` until
2026-11-30—, against easyrpg's arithmetic, and its `tests/test_skills_weapons.py`
for a skill that asks for its weapon's attribute —A Blurred Line's
`tests/rpgmaker/test_skills_weapons_drawing.py` until 2026-11-30—. The tasks are
[`elemental-attributes-are-not-applied-in-battle`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/elemental-attributes-are-not-applied-in-battle.md),
[`skills-that-shift-an-attribute-rank-do-not-shift-it`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/skills-that-shift-an-attribute-rank-do-not-shift-it.md),
and
[`a-skill-with-a-physical-attribute-does-not-ask-for-the-weapon`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/a-skill-with-a-physical-attribute-does-not-ask-for-the-weapon.md).
