# Cathedral Legacy Collection – CAT-QA02B

Base: DEV01, 1.3.9. Historical reference: 1.2.0 (63611a1bec73afb3325114e922116b1f556acd4a).

## Findings and changes
- CAT-001: four FEARFUL / AT_MOST / 0 entries preserve old FEARLESS. T4 always; T6 rank 5 onward. Retained. Boolean experience loader preserves bonus val; runtime fear interaction still needs testing.
- CAT-002: Templar native and experience Prayer use the same enchanted handler. Added matching stacking group `cathedral-templar-prayer` and canonical core:prayer identifier to both. Intended mastery advanced ranks 0–7, expert ranks 8–10. Dark Templar temPrayer and Bless kept separate; numerical zero experience ranks are skipped by current engine loader.
- CAT-010: explicit subtype `any` on Sexton/Cantor SPELL_DAMAGE_REDUCTION experience bonuses (as in core golems). No change to rank values (3–33%). Red Fanatic already uses any. This normalizes an ambiguous omitted subtype; whether it previously defaulted to any is not established.
- CAT-011: Chastener SPELLCASTER Redeem mastery normalized from 6 to 3 (Expert). CASTS remains 1. All mastery definitions of Redeem use same base effects. No change to effects or intended targeting.
- No remaining active COMBAT_EVENT_TRIGGER, combatEvent, rollCombatAbility, INDEPENDENT_MAX/MIN or SPECIAL_ADD_VALUE_ENCHANT identifiers in scanned JSON/Lua. Four BATTLE_EVENT_TRIGGER ability/experience entries remain; Redeem also references that type in a target condition.

## Verification
- 70 JSON files parsed using JSON5; 90 stack experience entries, all with ten rank values.
- Exactly 5 existing files modified, including manifest changelog. All other DEV01 files byte-identical (including eight translation files, all graphics and historical submod).
- Static assertions: Prayer stacking and rank progression, damage reduction subtype and original rank values, Redeem mastery.
- Engine validation, battle runtime and CI NOT RUN.

## Engine references
- https://github.com/vcmi/vcmi/blob/develop/docs/modders/Bonus/Bonus_Types.md
- https://github.com/vcmi/vcmi/blob/develop/docs/modders/Lua/Battle_Event_Scripts.md
- https://github.com/vcmi/vcmi/blob/develop/lib/CCreatureHandler.cpp (stackExperienceRanges/loadStackExperience)
- https://github.com/vcmi/vcmi/blob/develop/config/creatures/tower.json (SPELL_DAMAGE_REDUCTION any)

## Deferred CAT-QA03
Check actual behavior of Cantor area attack, Chastener punishment/conviction/Redeem (including rebirth target condition), Templar custom Prayer, commander and other spell interactions. No balance redesign in this build. No changes to GitHub.
