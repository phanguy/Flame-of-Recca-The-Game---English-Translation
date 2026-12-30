# Flame of Recca: The Game - English Translation

An English translation patch for the 2001 Game Boy Advance fighting game *Flame of Recca: The Game* (烈火の炎 THE GAME).

I've loved this story ever since I watched the bootleg DVDs my brother had in the 2000s. When I learned that were video games for the series of course I picked them up. Every few years I would look around to see if anyone had done a translation, and if not then I'd give it a shot myself. I always got close in some ways, but there was so much I just couldn't wrap my brain around. Now thanks to AI I can enjoy this game in it's entirety in English. This game and story means a lot to me so if you find ANY bugs then please report them and I'll fix them as soon as possible.

## Screenshots

| Original (Japanese) | Translated (English) |
| :---: | :---: |
| ![Original Title Intro](Screenshots/title-jp.png) | ![Translated Title Intro](Screenshots/title-en.png) |
| ![Original Dialogue](Screenshots/dialogue-jp.png) | ![Translated Dialogue](Screenshots/dialogue-en.png) |
| ![Original Database](Screenshots/database-jp.png) | ![Translated Database](Screenshots/database-en.png) |
| ![Original Kurei](Screenshots/kurei-jp.png) | ![Translated Kurei](Screenshots/kurei-en.png) |

## What's Translated & Updated

- **Full Script Translation:** All Japanese text throughout the game has been translated into English, with every single line manually reviewed for consistency and faithfulness to the original manga.
- **Localized Graphics:** In-game Japanese graphics have been updated to English.
- **Character Name Fixes:** Standardized in-game character names to match the source material, including **Crey → Kurei** and **Kagerou → Kagero**.
- **Domon's Weapon Palette Swap:** Updated Domon's primary weapon color palette from gold to **silver** to match the manga, moving the original gold color to his secondary palette instead.
- **Real Hardware Playthrough:** Played through from start to finish on real GBA hardware to catch and squash display and gameplay bugs.

## Known Limitations

- **Koganei's Profile Picture:** The only small detail left untouched is Koganei's weapon color in his profile portrait (which appears silver instead of gold). Modifying that specific asset cleanly proved practically impossible due to how the game handles it.

## ROM Information

Apply this patch to a clean, unmodified Japanese ROM matching the following No-Intro dump:

- **File:** `Recca no Honoo - The Game (Japan).gba`
- **CRC32:** `B29BEE34`
- **MD5:** `ac593798dfb4a39c4502ba3ea9092680`
- **SHA-1:** `35FE535E24DDDE1428D359A95BF114B0968911E9`

*(Note: No ROM files are included in this repository. You must provide your own legal backup.)*

## How to Patch

1. Download the latest `.zip` release from the **Releases** section on the right.
2. Extract the `.bps` patch file.
3. Patch your clean ROM using [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js/) (web-based) or [Flips (Floating IPS)](https://www.romhacking.net/utilities/1040/) (desktop).

## Translation & Tooling Disclosure

A custom ROM analysis tool (**Rom Workbench**) was developed with AI assistance to manually inspect the ROM and locate pointer tables for both text and graphics. All Japanese text was initially translated into English using Gemini, and as a longtime fan of the series, I personally reviewed every single line afterward to verify consistency, phrasing, and accuracy to the source material. All bugs encountered during a full playthrough on real GBA hardware have been resolved.

## Changelog

- **v1.0** - Initial English release.
