# Known issues (v2.38 beta)

Already known, no need to report these. They are sorted by origin: problems of this translation patch, and bugs that the original Japanese game already has.

# In the translation patch

## Not translated yet

- A few on-screen images still show the original Japanese text (sort buttons, a save screen detail, some battle badges; see the [progress page](https://xales67.github.io/ggds-english/)).

## Text and display

- Some buttons and menu labels sit slightly off-centre: the Evade and Defend battle buttons, some menu labels (cosmetic, will be improved).
- Some battle lines where the weapon name starts the second line show garbled text after the weapon name (mostly ship attack orders, e.g. Bright: "Good! / Mega Particle Gun, ..."). Fixed for the next release.
- Mission conditions are worded a little differently from stage to stage; a full consistency pass is planned before v1.0.
- Sessions translated in v2.36 (route B Special Game) have not been played through yet: speaker names in some lines may be off.

# In the original game

These also happen on the untouched Japanese ROM: they are not caused by the patch.

- The top screen stays black when a team is attacked and the response menu appears (Individual / All Shoot / All Melee / All Evade / Team Attack). This is a bug of the original Japanese game, reproduced on the untouched Japanese ROM: closing **Unit List** leaves the game set to light up only the bottom screen, and the next response menu uses that setting.
  - How to trigger it: open Unit List as your last action, end your turn, and let an enemy attack you.
  - How to avoid it: after closing Unit List, open any other menu (Victory Conditions, a unit's info screen…) or attack before ending your turn; just moving a unit is not enough, since it opens no menu. If it happens, the menu still works: you can pick an option blind (the cursor starts on Individual).

# Emulation and hardware

- Tested in emulators only: mainly DeSmuME 0.9.13, lightly melonDS 1.1 (stage 00, saving / loading, battles, Extra menus). The patched ROM is 64 MB (a standard DS cartridge size) and its header is valid, so modern flashcarts and TWiLight Menu++ should be fine, but this has not been checked yet: reports from real hardware or flashcarts are welcome. Very old Slot-2 (GBA slot) linkers with 256 Mbit of memory cannot hold a 64 MB ROM.
- DeSmuME: with forced frame skipping the game can stutter; turn on *Auto-minimize skipping*.
