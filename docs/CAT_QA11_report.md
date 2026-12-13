# Cathedral Legacy Collection — CAT-QA11 / RC1

Base: DEV10; reference: uploaded Modern 1.3.8 and Classic 1.2.0 archives.

## Final corrections
- Added required `version: 1.0` to Classic manifest (engine mod schema). Both optional submods remain disabled by default; main mod has no mandatory HotA or WoG dependency.
- Added the English player guide to the release-package script's explicit whitelist; technical QA files remain in the source tree only. Added a README link and changelog entry.
- Replaced the embedded guide with the latest standalone eight-page EN guide. Both had identical extracted text; latest guide rendered and inspected. No gameplay payload changes from DEV10.

## Static verification
- 75 JSON files parsed as VCMI-style JSON (comments and trailing commas allowed), no duplicate object keys. All 60 declared manifest file references exist. Three manifests contain required name/type/version/author fields. Not a full engine schema validation.
- No case-folded file-path collisions or BMP files. 191 converted images verified against source hashes, dimensions, mode, pixel data, RGBA and indexed palettes; 39 restored classic DEFs verified byte-for-byte against historical archive.
- 465 local prefixed resource references scanned: 456 directly resolved, seven existing JSON animation substitutes for dwelling flagports checked, two resource prefixes verified (48 puzzle pieces and siege assets). Runtime asset loading not tested.
- All original registered entity file lists and top-level IDs preserved; 15 creatures with descriptions, 16 heroes, two hero classes; 90 Stack Experience tables with ten entries each. Classic patch has 38 structures and only town artwork keys; HotA patch has eight existing hero IDs.
- All 245 original EN keys retained (286 total); seven other translation files byte-identical to Modern source. Custom compatibility translation filename retained.
- Content payload of base and both submods byte-identical to DEV10. No new combat or economic balance changes.
- Original non-BMP files all retained; source ZIP includes original GitHub workflow files, with only release packaging helper adjusted.
- Local release packaging tested with three content.zip archives and the English PDF. No engine execution or remote CI run.

## Required before publication
- GitHub PR CI: validate JSON, engine/schema startup, dependency resolution, translation export and preset. Check any generated EN changes against intended keys.
- Runtime test matrix: base only, Classic only, HotA patch only, Classic + HotA; test Stack Experience off/on and commanders off/on. Inspect townscreen layering/clickable masks, dwelling icons, siege/moat, hero specialties, wiki, Divine Execution damage and BattleLog, Templar Prayer stacking, FEARFUL immunity, Cantor splash and Red Fanatic progression.
- No claim of save compatibility or full runtime fidelity until these checks pass.

## Git handoff
- Git originally interpreted the mostly ASCII-encoded PDF as text. Added `*.pdf binary` in `.gitattributes` to prevent false whitespace warnings and CRLF conversion of PDF data. Git diff whitespace check covers text files; PDF bytes retained.
- Binary patch prepared against the supplied Modern source archive and tested locally against that exact base. It must still be checked against the live branch before applying.
