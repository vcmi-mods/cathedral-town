# Cathedral Legacy Collection — CAT-QA08 / DEV08

## Scope and evidence
Base: DEV07. Compared RedFanatic.json with historical Cathedral 1.2.0 and WoG 1.8 Paladin, Temple Guardian and Succubus. The current Cathedral class files both reference `saRedFanatic`. The original 1.2.0 Red Fanatic already had Expert Prayer and mind immunity. The baseline stats, casts, spell power and resistance are already consistent with WoG. Source references:
- https://github.com/vcmi-mods/wake-of-gods/blob/vcmi-1.8/Mods/Commanders/Content/config/commanders/paladin.json
- https://github.com/vcmi-mods/wake-of-gods/blob/vcmi-1.8/Mods/Commanders/Content/config/commanders.json
- https://github.com/vcmi/vcmi/blob/95370ec3d3a242e0e7ec552f475f63734a9440f1/config/spells/timed.json
- https://github.com/vcmi/vcmi/blob/develop/lib/mapObjects/army/CCommanderInstance.cpp

## Changes
- CAT-COM01: Prayer mastery 3 -> 1 (Expert -> Basic). Deliberate balance normalization, not an API fix. Expert affects eligible allied stacks (+4); Basic affects one eligible friendly stack (+2). Native spell mechanics preserved. Keep historical mind immunity as a faction distinction. No change to Templar or other recruitable units.
- CAT-COM02: creature cost 2000 -> 140 to match WoG baseline; `hasDoubleWeek: false` added to match standard commanders. The creature cost is not the commander resurrection price. No custom resurrectionPrice: the active global commander configuration supplies it (1500 gold in the inspected WoG configuration). No change to map amount or graphics.
- CAT-COM03: No permanent SHOOTER, no Stack Experience, no local/global commander settings override, no hard dependency on WoG. Commander skill development is provided by the active module. Base 1 cast, 5% spell damage reduction and native spell-power values remain. Both class references and creature ID preserved.
- CAT-COM04: Add English creature wiki description; preserve all other language files and prior English keys. No change to Helm of Immortality or global WoG scripts.

## Validation
- Source ZIP integrity: PASS
- Both class references: PASS
- Four commander asset paths: PASS (case-insensitive VCMI resource lookup)
- Existing files changed: RedFanatic.json, mod.json, english.json only.
- New file: this audit report. Other files byte-identical.
- Runtime checks pending: commander creation with module enabled, absence with module disabled, spell targeting, mind immunity, skill progression, resurrection price, shooter unlock, commander artifact interactions, visual animation. No engine execution or CI performed.
