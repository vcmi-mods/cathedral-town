# CAT-QA06 — Heroes and specialties

Base: DEV05; historical comparison: 63611a1bec73afb3325114e922116b1f556acd4a (1.2.0). Engine reference: 95370ec3d3a242e0e7ec552f475f63734a9440f1. Static audit, not a headless/in-game test.

## Roster

| ID | Name | Class | Specialty | Skills | Starting spells | Nominal mean army AI |
|---|---|---|---|---|---|---:|
| amanda | Amanda | cthbishop | Negative Morale | wisdom (basic), leadership (basic) | curse | 3532.5 |
| brooke | Andreas | redtemplar | Offence | logistics (basic), offence (basic) | stoneSkin | 3532.5 |
| erika | Gonzalez | redtemplar | Templars | leadership (basic), tactics (basic) | — | 3532.5 |
| helena | Alexia | redtemplar | +350 Gold | pathfinding (basic), estates (basic) | — | 3532.5 |
| kasumi | Caballero | redtemplar | Slayers | logistics (basic), pathfinding (basic) | — | 2980.0 |
| nariko | Leonor | redtemplar | Gourmands | archery (basic), learning (basic) | — | 3532.5 |
| noli | Nathaniel | redtemplar | Armorer | armorer (basic), leadership (basic) | — | 3532.5 |
| patricia | Lucero | redtemplar | Witch Hunters | armorer (basic), tactics (basic) | — | 4270.0 |
| ranin | Von Fredrich | redtemplar | Resistance | armorer (basic), resistance (basic) | — | 3532.5 |
| salvirana | Farrebique | cthbishop | Health | wisdom (advanced) | cure | 3532.5 |
| stefan | Franco J | cthbishop | Intelligence | intelligence (basic), wisdom (basic) | stoneSkin | 3532.5 |
| susan | Camellia | cthbishop | Frost Ring | waterMagic (basic), wisdom (basic) | frostRing | 3532.5 |
| sveneld | Gabrielle | cthbishop | Negative Luck | wisdom (basic), earthMagic (basic) | slow | 3532.5 |
| tarinus | Palencia | cthbishop | Sextons | airMagic (basic), wisdom (basic) | bless | 3532.5 |
| volh | Jean Cesar | cthbishop | Fireball | fireMagic (basic), wisdom (basic) | fireball | 3532.5 |
| vseglas | Riera the Baroness | cthbishop | Weakness | waterMagic (basic), wisdom (basic) | weakness | 3532.5 |

Army estimate sums the mean of every listed slot multiplied by DEV04 AI values; it assumes all slots are present, not the actual random hero initialization. All 16 armies, skills and spell lists match the historical source. 64 hero image paths resolve.

## Findings

- CAT-H01: five creature specialties incorrectly say rounded up. Engine TimesHeroLevelUpdater uses integer division; generic creature specialties multiply creature attack/defense source by the configured percentage per completed tier-sized step, and grant +1 speed. EN descriptions corrected.
- CAT-H02: four secondary skill specialties and two spell damage specialties already use native shortcuts. No stepSize/spellScalingVal override is added: standard engine defaults are 5/5/3; game settings can override them. Clarified descriptions in source and EN translation. HotA integration (20% policy) to be checked in QA09, not asserted as tested here.
- CAT-H03: Riera's historic description specifies 3/3/2/2/1/1/0 Weakness. Historic implementation used SPECIAL_SPELL_LEV; modern spellFixedAdditive matches the described bracket. Keep it.
- CAT-H04: Archon is might but has A/D/P/K weights 15/15/35/35 then 5/5/45/45, while Bishop has 10/10/40/40 throughout. All weights and class affinities match 1.2.0; preserve by default. Archon starts 2/3/1/1 (7 points), Bishop 1/0/2/3 (6 points). No class redesign.
- CAT-H05: Lucero has 7–13 Witch Hunters in two slots; Caballero has 12–16 Slayers in two slots. Both historical, no nerf.
- CAT-H06: Amanda and Gabrielle use BATTLE_WIDE, BONUS_OWNER_UPDATER and OPPOSITE_SIDE; check negative morale/luck only on opponents in battle. Farrebique uses +10% base health. Alexia +350 gold/day. Preserve.
- CAT-H07: Andreas has starting Stone Skin despite being might; explicit historical spellbook. All Bishops have a spellbook. Preserve.

## Engine references

- https://github.com/vcmi/vcmi/blob/95370ec3d3a242e0e7ec552f475f63734a9440f1/lib/entities/hero/CHeroHandler.cpp
- https://github.com/vcmi/vcmi/blob/95370ec3d3a242e0e7ec552f475f63734a9440f1/lib/bonuses/Updaters.cpp
- https://github.com/vcmi/vcmi/blob/95370ec3d3a242e0e7ec552f475f63734a9440f1/config/gameConfig.json

## Changed strings

- `brooke`: Receives a 5% per level bonus to Offence skill. → Increases the effect of Offence by 5% of its normal value per hero level with standard game balance (the percentage follows the active game balance settings).
- `erika`: Increases Speed of any Templars and Dark Templars by 1 and their Attack and Defense skills by 5% for every 6 levels (rounded up). → Increases the Speed of Templars and Dark Templars by 1. Increases their base Attack and Defense by 5% for every 6 complete hero levels with standard game balance (the percentage follows the active game balance settings).
- `kasumi`: Increases Speed of any Slayers and Executioners by 1 and their Attack and defense skills by 5% for every 2 levels (rounded up). → Increases the Speed of Slayers and Executioners by 1. Increases their base Attack and Defense by 5% for every 2 complete hero levels with standard game balance (the percentage follows the active game balance settings).
- `nariko`: Increases Speed of any Gourmands and Gluttons by 1 and their Attack and Defense skills by 5% for every 4 levels (rounded up). → Increases the Speed of Gourmands and Gluttons by 1. Increases their base Attack and Defense by 5% for every 4 complete hero levels with standard game balance (the percentage follows the active game balance settings).
- `noli`: Receives a 5% per level bonus to Armorer skill. → Increases the effect of Armorer by 5% of its normal value per hero level with standard game balance (the percentage follows the active game balance settings).
- `patricia`: Increases Speed of any Witch Hunters and Evil Hunters by 1 and their Attack and Defense skills by 5% for every 3 levels (rounded up). → Increases the Speed of Witch Hunters and Evil Hunters by 1. Increases their base Attack and Defense by 5% for every 3 complete hero levels with standard game balance (the percentage follows the active game balance settings).
- `ranin`: Receives a 5% per level bonus to Resistance skill. → Increases the effect of Resistance by 5% of its normal value per hero level with standard game balance (the percentage follows the active game balance settings).
- `stefan`: Receives a 5% per level bonus to Intelligence skill. → Increases the effect of Intelligence by 5% of its normal value per hero level with standard game balance (the percentage follows the active game balance settings).
- `susan`: Casts Frost Ring with damage increased by 3% for every N hero levels, where N is the level of the target creature. → Increases Frost Ring damage by 3% for every complete group of N hero levels, where N is the target creature’s level, with standard game balance.
- `tarinus`: Increases Speed of any Sextons and Cantors by 1 and their Attack and Defense skills by 5% for every 5 levels (rounded up). → Increases the Speed of Sextons and Cantors by 1. Increases their base Attack and Defense by 5% for every 5 complete hero levels with standard game balance (the percentage follows the active game balance settings).
- `volh`: Casts Fireball with damage increased by 3% for every N hero levels, where N is the level of the target creature. → Increases Fireball damage by 3% for every complete group of N hero levels, where N is the target creature’s level, with standard game balance.

No hero mechanical values, starting armies, class definitions, other translations or graphic assets changed. Runtime tests pending. Non-English descriptions may still contain stale wording; preserved for Weblate review.
