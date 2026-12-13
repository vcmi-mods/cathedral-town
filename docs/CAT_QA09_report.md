# CAT-QA09 – HotA Game Balance compatibility

Base: Cathedral Legacy Collection 1.3.9 DEV08.

## Reference

- HotA `vcmi-1.8`, `mods/gameBalance/mods/heroes/mod.json` (152 listed hero patches; no global specialty settings).
- `config/hotaGameBalance/castle/valeska.json`: creature specialty stepSize 20.
- `config/hotaGameBalance/castle/adelaide.json`: Frost Ring spellScalingVal 10.
- `config/hotaGameBalance/inferno/xarfax.json`: Fireball spellScalingVal 10.
- `config/hotaGameBalance/castle/cuthbert.json`: Weakness spellFixedValues [-4,-4,-6,-6,-8,-8,-10].
- Fairy `vcmi-1.8`, `Mods/04modern/Mods/hotaGameBalance/mod.json`: compatibility manifest and scoped hero patch pattern.
- VCMI engine CHeroHandler.cpp / Updaters.cpp: native aliases and integer division (floor).

Source: https://github.com/vcmi-mods/horn-of-the-abyss/tree/vcmi-1.8/mods/gameBalance/mods/heroes

## Implemented

- Gonzalez — Templars: `{"stepSize": 20}`
- Caballero — Slayers: `{"stepSize": 20}`
- Leonor — Gourmands: `{"stepSize": 20}`
- Lucero — Witch Hunters: `{"stepSize": 20}`
- Camellia — Frost Ring: `{"spellScalingVal": 10}`
- Palencia — Sextons: `{"stepSize": 20}`
- Jean Cesar — Fireball: `{"spellScalingVal": 10}`
- Riera the Baroness — Weakness: `{"spellFixedValues": [-4, -4, -6, -6, -8, -8, -10]}`

## Deliberate scope decisions

- Secondary skill specialists Andreas, Nathaniel, Von Fredrich and Franco J retain the engine default (5% under standard settings); matching HotA specialties have no listed scaling patches. This supersedes the preliminary QA06 assumption that all secondary skill specialties should receive 20%.
- Frost Ring and Fireball use the actual HotA 10% values; Weakness uses the actual signed tier table. Base spell specialties remain unchanged (3% default for scaling).
- No unit, hero starting army, building, Grail, commander or Stack Experience stats changed. T6/T7 accepted variant A preserved.
- Optional Compatibility submod, disabled by default; depends on cathedral-town and hota.gamebalance.heroes. Classic townscreen is independent. No mandatory HotA dependency added to root.
- Localization override uses cathedralHotaBalanceEnglish.json rather than english.json. 16 scoped description/tooltip IDs. Updated main EN mod display metadata to match manifests; other languages byte-identical.

## Static checks

All JSON parses (including VCMI-style comments and trailing commas in unchanged files), all hero patch keys and EN IDs resolve to the original Cathedral definitions, both new submod manifest file references resolve, all existing gameplay config files and assets are byte-identical. No trailing whitespace in modified or added files. ZIP integrity verified after creation.

## Pending

Headless/schema CI and actual game tests (base, Classic, HotA, Classic+HotA), including Weakness tier 7 and above and localized override precedence. No runtime or CI pass claimed.
