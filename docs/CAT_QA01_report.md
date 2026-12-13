# Cathedral Legacy Collection – CAT-QA01 / QA02A

Development build 1.3.9 (not release-ready).

## Sources
- Classic: 1.2.0, commit `63611a1bec73afb3325114e922116b1f556acd4a`.
- Modern: supplied `vcmi-1.8` archive, manifest 1.3.8.

## Restoration
- Modern stays in the parent mod. `The Old Order – Classic Townscreen` is optional and disabled by default.
- Recovered 79 classic bitmaps and 39 classic DEF files (38 buildings and town hall icons), with separate asset paths.
- Restored 38 structure mappings, including 16 different layer values. Missing historical z is represented as zero to prevent the modern layer from surviving a merge.
- Also restored classic hall background reference (base-game TPTHBKRM).
- Adventure-map art, puzzle map, siege, portraits, gameplay and soundtrack stay modern. Both supplied soundtracks are byte-identical; pre-May 2024 music was not provided.
- All 112 modern BMP files were converted to PNG; every conversion checked dimensions, mode, pixel bytes, RGBA and indexed palette when applicable. Explicit local image references updated (217 references).
- All eight modern translation files are unchanged byte for byte; entity manifests and IDs unchanged.

## Initial mechanics audit
- All 14 recruitable units have stack experience: 90 entries. Commander has no stack experience table.
- Both archives retain identical base recruitable unit stats (attack, defence, damage, HP, speed, growth, price and names). Red Fanatic gained a 2000 gold cost field.
- Review FEARFUL/AT_MOST 0, especially for Gourmand/Glutton and stack experience; this is intentional-looking Fear immunity, not a confirmed bug.
- Review Templar enchanted prayer migration and possible stacking across base and experience bonuses.
- Review Holy Chant (Cantor), Chastener spell effects and value/price, moat, commander implementation, Grail effects and descriptions.
- No balance edits, HotA compatibility or wiki changes in this development build.

## Validation status
PASS: archive integrity, JSON5 parsing, declared configuration files present, static classic image references, byte identity of recovered DEFs, lossless PNG checks, localization preservation, entity data unchanged except graphics path extensions.
NOT RUN: engine schema validation, runtime/headless, classic townscreen rendering and clickable masks, HotA/WoG integration.
See `CAT_QA01_evidence.json` for hashes and comparison inventory.
