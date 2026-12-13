# CAT-QA11B — The Old Order: Classic Visuals (RC2)

Source: Cathedral 1.2.0 archive, commit `63611a1bec73afb3325114e922116b1f556acd4a` (2025-01-29). Base: RC1.

- Restored five town adventure-map DEF files (village, fort, citadel, castle, capitol), byte-identical to the historical archive, and eight town icons converted from BMP to PNG without pixel/palette loss. All use isolated `cathedralClassic` paths.
- Patched only `town.mapObject.templates.*.animation` and `town.icons` in the existing Classic faction patch; town filters and other map properties are unchanged. Modern town assets remain untouched. Existing submod ID `cathedral-town.classictownscreen` is retained; visible name is The Old Order – Classic Visuals, version 1.1.
- The 48 historical puzzle images match Modern pixels; no replacement required. External dwellings and siege assets remain Modern (historical T1 and T6 dwelling masks differ; legacy dwelling flagports are unavailable in this archive). No new faction, gameplay changes, global settings, dependencies or changes to HotA compatibility.
- Updated manifest, EN mod strings, README and page 2 of the existing English player guide, including genuine decoded map sprites. Other PDF pages retained.
- Static verification: archived DEF hashes, PNG mode/size/pixel/palette equality, original map filters and template keys unchanged, all registered data parse, non-English localization and RC1 base gameplay files unchanged. No VCMI runtime available; test switching styles, town upgrades, flags/placement, saved maps and CI before merge. This is the pre-January-2025 map appearance, not an assertion that it is the original 2018 map art.
