# What items in battle do not model

## What

The battle's Use Item is RM2k's `Game_BattleAlgorithm::Item` for medicines
and, since 2026-12-19, for switch items; and, since 2026-10-19,
`Scene_Battle::AssignSkill` with the item for special items: the item casts
its skill —the target by the skill's scope, the damage or the heal as if the
actor cast it— and spends the item instead of the SP. A switch item asks for
nobody and turns its switch on when its turn comes, so a page of the troop
that waits for it runs before the next action. The list offers what RM2k's
does and greys the rest: any medicine not marked for outside battle, whatever
it does, and to who its `actor_set` lets, a switch item marked for battle or
a special one whose skill the battle casts.
What goes in the list is `item_in_battle` in `rm2k-snes-battle`, which
the converter writes the list's table with; the console's side is
`runtime/battle_items.s` in the-advocate. What is not the same yet:

* **A medicine is given to whoever it is good for**: the cursor skips the
  fallen for a potion and the standing for an elixir, and one good for nobody
  is not chosen, though it is white: an elixir with everyone standing, or a
  `ko_only` one that raises nobody. RM2k lets it stop on anyone, and spends the
  item for nothing. A medicine for the whole party —`entire_party`— asks for nobody,
  as in RM2k, and is spent even if it does nothing: since 2026-12-19 it goes
  on each member in turn, the fallen too, each one's results under the item's
  line; until then it went on one.
* **A special item casts only what a skill does in this battle**: a
  `normal` skill —its HP, SP, parameters and attribute ranks— or a `switch`
  one with `occasion_battle`, and since 2026-11-01 the conditions it gives
  or takes. Absorbing and reviving are not done, as with any skill; RM2k3's
  `subskill` is not offered.
* **Its message is the item's line**, "Kersh Carbon Battery used", with
  the skill's result on each target under it since 2026-10-20, as any
  skill's —see
  [What a skill's result lines do not model](what-a-skill-s-result-lines-do-not-model.md)—.
  The skill's battle animation is not played, which no skill plays.
* **The item is spent on choosing it**, and RM2k's when its turn comes:
  there the next actor's list still offers the last one. Here it is not handed
  out to two actors in the same turn. A failed
  escape gives it back. Spending it is RM2k's `ConsumeItemUse` all the
  same: an item with `uses` above 1 —the Bag of Volatile Shells' five—
  counts its uses in the save, as RM2k's `item_usage`, and loses one of the
  count when they reach `uses`; one with `uses` 0 is never spent. So
  choosing it counts a use, and the failed escape gives that use back.
* **Equipment that casts a skill** —a weapon or an accessory with
  `use_skill`, which RM2k adds to the list of the actor wearing it— is not
  offered.

## Measured

Against easyrpg-player's source, on 2026-10-19: `Window_Item::CheckEnable`,
`Game_Party::IsItemUsable`, `Scene_Battle::ItemSelected` and `AssignSkill`,
and `Game_BattleAlgorithm::Skill::vStart` and `GetStartMessage`. The test
game's `test_battle_special_items.py`, in the-advocate, throws a Firebomb
at a Sentry and gives a Mending Draught to an ally, against easyrpg's
arithmetic —A Blurred Line's, with a Carbon Battery and a Cloudy Potion,
until 2026-11-30—; the ports'
`test_zounds_special_items.py` has Kazar throw Zounds' Piedra at a Pez
Shark, with the same two checks. The uses, on 2026-10-20 against
`Game_Party::ConsumeItemUse` and `AddItem`: the ports'
`test_book_of_three_item_uses.py` throws the Bag of Volatile Shells five
times and gives a throw back with a failed escape. The conditions a
medicine removes, on 2026-11-01 against `Item::vExecute` and the order of
`Scene_Battle_Rpg2k::ProcessBattleAction`: A Blurred Line's
`test_medicine_conditions.py` has Kersh cure his Poison with an Antidote
and Talan his Blind with an OmniAntidote, each line under the item's;
since 2026-11-30 it is the test game's, with Kael and Mira, an Antidote and
a Remedy. The medicines for the whole party, on 2026-12-19 against
`Scene_Battle::ItemSelected`, `Item::vExecute` and `ApplySpEffect`: the test
game's `test_battle_party_medicine.py`. The medicines that heal nothing, the
one that only removes death, which leaves 1 HP, and the switch items, that day
in RPG_RT under Wine: the test game's `test_battle_items_rm2k_lets_use.py`.

## When it stops being enough

When a game leans on what a special item's skill does beyond its damage
and its conditions —absorbing, reviving—. Vampires Dawn's Itching Powder
and The Book of Three's Runes, which only give conditions, do since
2026-11-01:
[`items-that-give-a-condition-in-battle-only-hurt`](https://github.com/lautarodragan/the-advocate-work/blob/main/tasks/items-that-give-a-condition-in-battle-only-hurt.md).
