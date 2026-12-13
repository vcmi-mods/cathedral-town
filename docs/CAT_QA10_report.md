# Cathedral Legacy Collection – CAT-QA10

Base: DEV09.

- Added English wiki descriptions to 14 existing registered recruitable creature definitions, retaining the existing Red Fanatic entry (15 total). Added 14 matching `creatures.cathedral-town.<id>.description` keys to main English localization. Each new entry includes special abilities and rank-10 Stack Experience with notable unlocks.
- Used existing creature definition fields; no separate duplicate creature registration. Each edited creature object is semantically identical after removing the new description. No previous English key changed.
- Created an eight-page English illustrated player guide with authentic archive screenshots, both town background assets, 14 creature icons, the commander and 16 hero portraits. Classic is explicitly graphical only; no separate legacy gameplay edition.
- Guide includes recruitment stats, hero specialties, economy, key spells, Stack Experience, commander and HotA compatibility. Source: DEV09 configuration and prior QA reports. Runtime behavior remains untested.
- No gameplay settings, costs, non-English translations, compatibility patches or graphics changed. No repository write.
- PDF visual verification and package checks performed separately. Engine/schema CI and in-game encyclopedia visibility remain pending.
