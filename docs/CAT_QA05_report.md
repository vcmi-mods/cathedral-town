# Cathedral Legacy Collection – CAT-QA05

Base: DEV04 / 1.3.9. Historical reference: Cathedral 1.2.0, commit 63611a1bec73afb3325114e922116b1f556acd4a.

## Accepted balance decisions

CAT-BAL01 A and CAT-BAL02 A: user accepted preservation of all current Templar and Chastener combat parameters and costs. No nerfs. DEV04 AI values remain.

## Static Stack Experience audit

- 14 recruitable creatures; 90 tables, 900 rank entries, 154 per-unit rank snapshots (0–10). All arrays have 10 homogeneous boolean or integer values; all nondecreasing. No duplicate semantic keys per unit after expansion of creatureDamageBoth; no inverted damage ranges.
- Historical 1.2.0 has 94 tables. Four pairs of identical min/max damage arrays (T3 and T7, both forms) were merged into creatureDamageBoth. All 94 normalized historical rank series match DEV04 exactly, including all rank thresholds. This comparison maps ENCHANTED to enchanted, FEARLESS to FEARFUL/AT_MOST/0, and omitted SPELL_DAMAGE_REDUCTION subtype to the intended any. These are semantic mappings, not runtime equivalence proofs.
- All 14 have +5 percentage points of base HP per rank, up to 50%. The evidence lists nominal fractional HP before engine rounding, not actual in-game HP. No commander experience arrays are added.
- T2: double damage chance rises to 40% (Slayer) or 50% (Executioner); expected damage factor 1.4 or 1.5 from this ability alone before other effects. T3: +4/+5 shots by rank 10; Evil Hunter gains no distance penalty at rank 10 (not no wall penalty).
- T5: Sexton gains mind immunity at rank 3; both gain 50 HP regeneration at rank 5, and magic damage reduction reaches 33%. The rank 6 jump from 15% to 21% is historical, not interpolated. Regeneration is a fixed healing amount, not 50% nor 50 HP per creature.
- T6: Templar's native and experience Prayer use common stacking group; rank 0–7 mastery 2, rank 8–10 mastery 3. No massive flag; self only. Dark Templar uses distinct temPrayer and Bless; Bless levels 0 through rank 3, 1 at 4–5, 2 at 6–7, 3 at 8–10. Both gain fear immunity at rank 5. Runtime script stacking and repeated cast behavior remain unverified.
- T7: +10 attack, defense, both damage bounds, +50% HP at rank 10; no speed gain. No new abilities.

## CAT-SE01 – T3 speed asymmetry (historical)

Witch Hunter reaches speed 8 at rank 7 and 9 at rank 10; Evil Hunter reaches 7 at rank 7 and 8 at rank 10. Upgrading a veteran may therefore reduce movement speed in battle if its rank is retained. The arrays match 1.2.0. Preserve as documented historical asymmetry; no change without evidence of a bug. Optional future harmonization would copy the basic form's speed table to the upgrade, but is not applied. Test upgrade/rank retention.

## Test queue (not executed)

- Rank 0,1,3,4,5,6,7,8,9,10: inspect actual rank bonuses against evidence, including integer HP rounding and non-cumulative numeric rank ranges.
- T2: double-damage frequency and interaction with luck; T3: veteran upgrade and ranged retaliation/ammunition, distance and wall penalty.
- T5: regeneration of wounded top creature, damage reduction for all magic schools, mind immunity at rank 3.
- T6: Prayer once per round, mastery change at rank 8, no repeated permanent accumulation, Bless at ranks 4/6/8, fear immunity before and after rank 5. Test custom temPrayer separately.
- T7: verify no rank-related speed bonus and unchanged Punishment/Redeem behavior.
- Test Stack Experience enabled/disabled in engine; no extra mod dependency introduced.

Engine references: https://github.com/vcmi/vcmi/blob/develop/lib/CCreatureHandler.cpp ; https://github.com/vcmi/vcmi/blob/develop/docs/modders/Bonus/Bonus_Types.md ; https://github.com/vcmi/vcmi/blob/develop/docs/modders/Lua/Battle_Event_Scripts.md . Develop is not a pinned runtime build. No headless, in-game, or CI execution.

## Packaging

DEV05 is a documentation checkpoint; all existing DEV04 files are byte-identical. Two QA05 files added. No gameplay, translation, assets, manifest or repository changes.
