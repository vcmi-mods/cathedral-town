# CAT-QA04 – Creature balance and AI valuation

Base: Cathedral Legacy Collection 1.3.9 DEV03. Static audit of all 14 recruitable town creatures, rank 0, without heroes, fortification growth, horde buildings or Grail. Commander excluded (QA08).

## Method

A transparent, provisional comparison estimator, not the original H3 AI algorithm. The source mod's old AI/Fight Values are not inputs. For each creature, select two comparable SoD/HotA units, calculate I = sqrt(HP * mean damage) * (1 + 0.025*(attack+defense)) * sqrt((speed+5)/10). Estimate from each anchor = anchor AI Value * I_target/I_anchor * subjective relative ability multiplier. Average estimates, round to nearest 5 (T1–2), 25 (T3–5), 50 (T6), 100 (T7). Multipliers are judgmental, not calibrated; anchor spread is not a statistical confidence interval. T6 assumes Prayer active (+4 A/D/speed); T7 upgrade uses +12 mean damage as a proxy for 60% realization of nominal +20 Punishment, not a measured trigger probability. Redeem, hatred, retaliation and other conditional effects are represented only approximately. No use of Stack Experience in rank-0 valuation.

Reference data: [SoD/HotA creature list (historical snapshot)](https://staroceans.com/hero3/List_of_creatures_(HotA)), [AI/Fight Value](https://heroes.wikioasis.org/wiki/AI_value), [Prayer](https://heroes.thelazy.net/index.php/List_of_spells). Cove units provide HotA comparison anchors; no claim to a full current HotA dataset.

| Creature | Old AI | DEV04 AI | Anchor 1 (AI, relative modifier, estimate) | Anchor 2 (AI, relative modifier, estimate) |
|---|---:|---:|---|---|
| Sleuthhound | 106 | 85 | Pikeman (80, ×1.10, 78) | Centaur (100, ×1.10, 90) |
| Patrol | 116 | 120 | Halberdier (115, ×1.15, 117) | Centaur Captain (138, ×1.15, 128) |
| Slayer | 136 | 140 | Dwarf (138, ×0.98, 124) | Crew Mate (155, ×1.03, 157) |
| Executioner | 460 | 205 | Battle Dwarf (209, ×0.95, 207) | Seaman (174, ×1.12, 207) |
| Witch Hunter | 533 | 325 | Beholder (336, ×1.15, 323) | Pirate (312, ×1.18, 329) |
| Evil Hunter | 697 | 400 | Grand Elf (331, ×0.90, 362) | Corsair (407, ×1.12, 462) |
| Gourmand | 668 | 700 | Pegasus (518, ×1.02, 730) | Stormbird (502, ×1.04, 660) |
| Glutton | 748 | 850 | Silver Pegasus (532, ×1.12, 821) | Ayssid (645, ×1.00, 857) |
| Sexton | 1009 | 775 | Monk (582, ×1.12, 765) | Sea Witch (790, ×0.98, 768) |
| Cantor | 1182 | 900 | Zealot (750, ×1.13, 937) | Sorceress (852, ×1.03, 840) |
| Templar | 1260 | 1950 | Cavalier (1946, ×0.95, 2075) | Nix (1415, ×0.98, 1844) |
| Dark Templar | 1261 | 2850 | Champion (2100, ×1.12, 2749) | Nix Warrior (2116, ×0.98, 2968) |
| Punisher | 5260 | 4100 | Angel (5019, ×0.95, 3883) | Sea Serpent (3953, ×1.05, 4367) |
| Chastener | 6260 | 8300 | Archangel (8776, ×0.93, 7628) | Haspid (7220, ×1.02, 8906) |

## Weekly recruitment (base growth)

| Form | Gold | Sulfur | HP | Sum of nominal mean damage | Old weekly AI | New weekly AI |
|---|---:|---:|---:|---:|---:|---:|---:|
| Basic | 10415 | 1 | 943 | 227 | 19994 | 17880 |
| Upgraded | 14300 | 3 | 1120 | 251.5 | 25735 | 26460 |

Nominal damage excludes initiative, retaliation, spells, bonuses, terrain and hero skills. Not a battle prediction.

## Balance decisions (pending testing)

- T1: efficient early growth and mind immunity, double-wide drawback. Preserve.
- T2: Executioner reasonably priced compared to Seaman; conditional Scratch and defense reduction; prior AI 460 anomalous. Preserve.
- T3: ranged retaliation and no melee penalty are useful, but HP and damage are modest. Test against ranged opponents and early neutral clearing. No nerf.
- T4: high HP and fast flight, Glutton dispels helpful effects; costly for tier. Preserve, test dispel.
- T5: sturdy but slow shooters; Cantor has conditional AoE rather than universal splash. Preserve.
- T6: with Prayer, Templar 20/24/speed 10; Dark Templar 22/26/speed 11 and First Strike. Strong relative to cost; check automatic Prayer stacking and sustained effect before changing stats. If excessive, consider +100/+200 gold respectively, or reduce Dark Templar speed by one (alternatives, not applied).
- T7: Punisher has 150 HP, no resurrection or universal spell immunity. Chastener 200 HP, speed 20, high attack and post-hit damage, plus situational Redeem; expensive and resource gated. Candidate test: speed 20 vs 18 and +20 Punishment realization; do not nerf before results. T7 dwelling and upgrade total 35000 gold + 35 sulfur, besides other resources and prerequisites.
- Fight Value unchanged: no independent calibration performed. AI changes can affect AI/RMG/threat estimates and require runtime testing. All stat, cost, growth, bonus, localization and asset data retained.

## Runtime test queue

Compare T2/T3 early clear, T6 Prayer at rank 0 and rank 8, T7 initiative and post-hit damage on susceptible targets, Chastener Redeem duration/targeting, equal-gold and equal-growth battles against the listed anchors. Test AI threat estimates and RMG after changing AI Value. No runtime tests executed in this stage.

## Static packaging verification

ZIP CRC passed; 14 creature files modified only in aiValue; manifest changelog appended; all other existing files byte-identical; two QA04 evidence/report files added. No trailing whitespace in modified files.
