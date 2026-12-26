# Known issues (v2.38 beta)

Already known, no need to report these.

## Not translated yet

- A few on-screen images (sort buttons, a save screen detail, some battle badges; see the [progress page](https://xales67.github.io/ggds-english/))

These show the original Japanese text.

## Text and display

- The *Evade* and *Defend* battle buttons sit slightly off-centre (cosmetic, will be improved).
- Some menu labels are slightly off-centre (cosmetic, will be fixed).
- Mission conditions are worded a little differently from stage to stage; a full consistency pass is planned before v1.0.
- Sessions translated in v2.36 (route B Special Game) have not been played through yet: speaker names in some lines may be off.

## Emulation

- Tested in emulators only: mainly DeSmuME 0.9.13, lightly melonDS 1.1 (stage 00, saving / loading, battles, Extra menus). The patched ROM is 64 MB (a standard DS cartridge size) and its header is valid, so modern flashcarts and TWiLight Menu++ should be fine, but this has not been checked yet: reports from real hardware or flashcarts are welcome. Very old Slot-2 (GBA slot) linkers with 256 Mbit of memory cannot hold a 64 MB ROM.
- DeSmuME: with forced frame skipping the game can stutter; turn on *Auto-minimize skipping*.
- A rare black top screen (the screen stays dark until a button is pressed) has been seen in DeSmuME; it is being investigated.
