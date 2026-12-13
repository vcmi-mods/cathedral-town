# Cathedral Legacy Collection – CAT-QA03

Base: DEV02. Historical reference: 1.2.0 (63611a1bec73afb3325114e922116b1f556acd4a).

## Findings
- CAT-012: Divine Execution lost its legacy offensive flag during migration without receiving an explicit damage effect. Added core:damage in base battleEffects, inherited by all masteries. Kept power 70, mastery power 50/50/200/400, costs 30/30/25/25, Attack/Defense penalty 2/2/3/5 and STACK_GETS_TURN. Nominal damage at SP 10: 750/750/900/1100. This restores historical functionality, not a balance nerf. Runtime damage and effect order remain untested.
- CAT-013: Holy Chant uses SPELL_LIKE_ATTACK, not spell casting. Engine collects extra affected stacks, then calculates physical ranged damage. The primary target is attacked normally; adjacent eligible enemy undead stacks are extra targets. Kept area, target filters and power unchanged. Test mixed living/undead stacks and melee/ranged retaliation in engine.
- CAT-014: Scratch: 20% after attack, -10% maximum health and -2 Defense. Conviction: 20% after attack, -20% maximum health, -5 Attack/Defense. Historical values retained. No cumulative effect requested. Punishment uses 100% after attack and SPECIFIC_SPELL_POWER 20 (nominal 20 per surviving caster creature); conditional on target eligibility and survival. Do not equate the damage effect's ignoreImmunity flag with bypassing all spell immunities.
- CAT-015: Redeem: one cast, +25% base maximum HP and regeneration 100; exclude listed non-living/undead/mechanical targets and rebirth script bearers, retain existing targeting and duration. No resurrection effect. Test default duration, stacking, Orb of Vulnerability and rebirth restriction. Preserve temPrayer +2 at none/+4 at other masteries, automatic Advanced on Dark Templar. Keep normal Prayer and Dispel Helpful immunities and the separate experience Bless. Test repeated rounds for unintended accumulation.
- CAT-016: Confession Song: single enemy -2 A/D/speed at none/basic, -4 advanced; expert all enemies -4. Costs 16/16/16/14. Retain mutual countering with Prayer, explicitly scope both counter identifiers. Test hero guild acquisition and counter resolution in engine. No global changes to Prayer or Dispel Helpful beyond existing overrides and counter identifier qualification.
- CAT-017: Plague River retains 90 damage, -3 Defense, trap and original 10 hexes. Do not redesign until siege QA07. Test bridge gap, allied crossing, repeat movement, immunity and defense modifier removal.
- CAT-018: English descriptions synchronized in spell JSON and english.json, including previous placeholder/empty descriptions. Add native timed effect BattleLog singular/plural only for Scratch, Conviction and Redeem; no repeated Prayer log or extra damage log. Verify native log duplication and localization registration in runtime. bloodlustAni.json exists but is not registered in manifest; preserved unmodified.

## Validation
- All JSON parsed with JSON5; all spell graphics and affect animation references resolved case-insensitively against local Content.
- Semantic comparison DEV02 -> DEV03: only directDamage, counter identifier qualification, descriptions and six BattleLog fields changed in spell definitions. Existing numeric parameters, flags, target conditions and effects preserved.
- All seven non-English localization files, classic submod, graphics, creature configs and hero configs byte-identical to DEV02. No removals. No external repo writes.
- No engine run, schema/CI validation or visual testing. All runtime checks are pending. New English strings require Weblate translation.

## Engine references
- https://vcmi.eu/modders/Entities_Format/Spell_Format/ (explicit effects, power, timed BattleLog and targeting)
- https://vcmi.eu/modders/Bonus/Bonus_Types/ (SPECIFIC_SPELL_POWER, HP_REGENERATION, SPELL_AFTER_ATTACK)
- https://github.com/vcmi/vcmi/blob/develop/lib/spells/CSpellHandler.cpp
- https://github.com/vcmi/vcmi/blob/develop/server/battles/BattleActionProcessor.cpp

Next: CAT-QA04 – creature balance and AI estimation using SoD/HotA benchmarks; evaluate restored Divine Execution separately before balance decisions.
