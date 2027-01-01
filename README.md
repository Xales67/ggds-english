# SD Gundam G Generation DS — English translation patch

English fan translation of *SD Gundam G Generation DS* (SDガンダム GGENERATION DS, Bandai, 2005, Nintendo DS, Japan only).

**Current version: v2.40 beta (1 January 2027)** · [Download](../../releases) · [Changelog](CHANGELOG.md) · [Known issues](KNOWN_ISSUES.md)

**[Project status](https://xales67.github.io/ggds-english/)**: overall progress, what's coming in the next release, next goals, known issues and stage-by-stage checks.

<p align="center">
  <img src="docs/img/title-screen.png" width="200" alt="Title screen with the patch version">
  <img src="docs/img/battle.png" width="200" alt="Battle dialogue and attack selection">
  <img src="docs/img/backstage.png" width="200" alt="BackStage menu">
  <img src="docs/img/unit-stats.png" width="200" alt="Unit stats screen">
</p>

## About this translation

An independent translation, made from the Japanese text. Every line is drafted and reviewed, then each stage is played through and its story events are checked in game against the game's own script. In-game checking is still in progress.

- Story dialogue, briefings and battle dialogue in English
- Menus, lists and many on-screen images redrawn in English
- Established English names for each Gundam series wherever one exists
- The version is shown on the title screen, next to the copyright lines, and in the ROM banner

This is my first ROM hacking project. It is built with the help of Claude (Anthropic's AI), which helped write the tools and draft the translation; every stage is then played and checked by hand.

## Status

| Part | State |
|---|---|
| Main story: common route, route A (UC), route B (AU), X stages | Translated; a large part played through in game (scenes and events work), full proofreading still to come |
| Special Game sessions, routes A and B (SP1a–SP7a, SP1b–SP7b) | Translated, not yet checked in game |
| Tutorial | Translated and checked in game |
| Extra / Free Battle sessions, test stages | Translated, partly checked in game |
| Menus, lists, battle quotes, mission previews | Translated |
| Library: unit encyclopedia, character profiles, sound test (BGM, SE, cutscenes) | Translated; all screens work in game, only some entries read so far |

All story dialogue, the Library and the sound test are now translated. The few remaining untranslated parts (a handful of images) show the original Japanese text. The [progress page](https://xales67.github.io/ggds-english/) lists every stage, how to reach it, and the story events found in the game's script (with what has already been seen in game).

## What's next

No fixed schedule: this is a hobby project.

- Play through the remaining sessions in game (currently replaying route A; we'll see what to play next as we learn how the game works)
- A consistency pass on mission conditions and a full proofreading pass
- The last few on-screen images (a few small badges)
- Interface polish (experimental): trying a tile-sharing rework so that a few buttons can be properly centered and outlined. No promise yet: it will only ship if it works cleanly.

## How to patch

> [!CAUTION]
>
> **1) Keep an untouched copy of your original ROM for future updates: never overwrite or delete it.**
>
> **2) Always apply the patch to your clean Japanese ROM, not to a ROM already patched with an earlier version.**
>
> **3) Give your patched ROM a distinctive name (e.g. `GGDS_EN_v2.40b.nds`) to avoid mixing them up later.**

You need your own dump of the Japanese cartridge (game code **ASGJ**). This repository and its downloads contain **no game data**.

| | |
|---|---|
| Size | 33,554,432 bytes |
| CRC32 | `F0EF3C40` |
| SHA-1 | `12443b91297a57bcd2ace8da989c26ae635a79fd` |

1. Check that your ROM matches the table above.
2. Download the `.bps` patch from the [Releases](../../releases) page.
3. Apply it with **Rom Patcher JS** (in the browser, nothing is uploaded: https://github.com/marcrobledo/RomPatcher.js) or **Floating IPS** (https://github.com/Alcaro/Flips).
4. The patched ROM is 67,108,864 bytes.

### Keeping your save

Saves from earlier versions of the patch keep working, but emulators look for a save file with the same name as the ROM. If your new patched ROM has a different name, **rename your save file to match it** (keep a copy of the old one first, just in case):

- **DeSmuME**: the `.dsv` file in the `Battery` folder (e.g. `GGDS_EN_v2.40b.dsv`). *File → Import Backup Memory* also works.
- **melonDS**: the `.sav` file next to the ROM.

Tested mainly in **DeSmuME 0.9.13**; lightly tested in **melonDS 1.1** (stage 00, saving / loading, battles, and the Extra menus: profiles, BGM, sound effects, cutscenes). Saves can be moved from DeSmuME to melonDS: in DeSmuME, *File → Export Backup Memory* as a raw .sav, then in melonDS *File → Import savefile*. If the game stutters in DeSmuME, turn on *Auto-minimize skipping* in the frame-skip settings.

## Screenshots

<p align="center">
  <img src="docs/img/character-profiles.png" width="260" alt="Character profiles list, sorted A-Z">
  <img src="docs/img/character-profile.png" width="260" alt="Character profile">
  <img src="docs/img/unit-profile.png" width="260" alt="Unit profile">
</p>
<p align="center">
  <img src="docs/img/ev-scenes.png" width="260" alt="Cutscene list (EV Scenes)">
  <img src="docs/img/bgm-mode.png" width="260" alt="BGM titles">
  <img src="docs/img/se-mode.png" width="260" alt="Sound effect names">
</p>
<p align="center">
  <img src="docs/img/scout-map.png" width="260" alt="Scout map">
  <img src="docs/img/id-commands.png" width="260" alt="ID commands of a pilot">
  <img src="docs/img/organize.png" width="260" alt="Organize units">
</p>
<p align="center">
  <img src="docs/img/victory-conditions.png" width="260" alt="Victory and defeat conditions">
  <img src="docs/img/options.png" width="260" alt="Options">
</p>
<p align="center">
  <img src="docs/img/team-commands.png" width="260" alt="Team attack commands">
  <img src="docs/img/doghatia.png" width="260" alt="Story dialogue during a battle">
  <img src="docs/img/oz-soldier.png" width="260" alt="Story dialogue during a battle">
</p>
<p align="center">
  <img src="docs/img/natarle.png" width="420" alt="Story dialogue on the map">
  <img src="docs/img/game-over.png" width="260" alt="Game over screen">
</p>

## Video

https://github.com/user-attachments/assets/f6565d08-9e50-4386-bccb-fc14bc1856d7


https://github.com/user-attachments/assets/e30782bb-60f1-45a7-8498-4cf905abc369



## FAQ

**What is the "EN v… by Xales" text on the title screen?** The patch version. It helps identify which patch you're using when reporting issues.

**Where can I get the ROM?** Not here. Please dump your own cartridge; don't ask for ROMs.

**Will my saves keep working with a newer version of the patch?** Yes, saves (.dsv) from earlier versions of this patch work with newer ones.

**Does it work on real hardware / flashcarts?** It has been tested in DeSmuME. Reports from melonDS, real hardware or flashcarts are welcome.

## Reporting a problem

Open an [Issue](../../issues/new/choose) with the *Text / display problem* form. The most useful reports give the patch version, the stage, the line as shown on screen, and a screenshot.

## Credits

- Translation, tools and in-game testing: **Xales**, with the help of Claude (Anthropic)
- Many thanks to the authors of the **GameFAQs** guides and of the **Chinese strategy guide by cnut1648** (https://github.com/cnut1648/sd-gundam-g-generation-ds): their work on stage conditions, hidden characters and routes was a huge help.

## Disclaimer

Unofficial fan project, not affiliated with or endorsed by Bandai Namco, Sunrise or Sotsu.
*SD Gundam G Generation DS* and all related names and characters belong to their respective owners.
No ROM or other game data is distributed here: please only patch a game you own.
