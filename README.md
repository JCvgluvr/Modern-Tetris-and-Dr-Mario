![Modern Tetris & Dr. Mario](images/header.png)

# Modern Tetris & Dr. Mario

A ROM hack that brings the SNES game *Tetris & Dr. Mario* up to date: hold, hard drop, ghost pieces, 7-bag, T-spins, new modes, new music, a computer opponent for Mixed Match and battery saves. Every gameplay feature has its own setting, so you can play it fully modern, with the original rules, or anywhere in between.

**[Download the latest release](https://github.com/JCvgluvr/Modern-Tetris-and-Dr-Mario/releases/latest)**

The release is an IPS patch only. No ROM is included.

## The most important changes

### Modern Tetris

![Tetris with hold, ghost piece and modern colors](images/1-tetris.png)

- **Hold**, **hard drop** and a **ghost piece**
- **7-bag**, 14-bag or 35-bag piece order, or the original randomizer
- **SRS rotation** and **T-spins**, with back-to-back, combo and perfect clear bonuses
- Faster soft drop and modern piece colors
- **C-TYPE**, a new three-minute score attack for one player, two players or VS.COM

### Modern Dr. Mario, with Flash rules

![Dr. Mario Flash with glowing viruses](images/2-dr-mario-flash.png)

- **Flash**: clear the three glowing viruses to win, alone, against a friend or against the computer
- Hold, hard drop, ghost capsule, faster soft drop and extra wall kicks
- A color-blind setting that marks the capsules

### Mixed Match against the computer

![Mixed Match against the computer](images/3-mixed-match-vs-com.png)

- **VS.COM** for Mixed Match, with three opponents
- Every Tetris and Dr. Mario setting works here too

### A setting for everything

![The Tetris options page](images/4-options.png)

- **CLASSIC**, **MODERN** and **CUSTOM** presets, with separate settings for each game
- Settings and high scores are saved
- **MORE OPTIONS** opens Nintendo's own option menu, which is hidden in the original game: controller setup, computer level, sound test and input test

### New music

- Tetris: the third song from NES Tetris
- Dr. Mario: Sneeze, based on "Que Que" from *Dr. Mario 64*
- Mixed Match: two new mixes, Tetris Theme A with Fever and Theme B with Chill
- Random music in all three games

**What does "Y PREVIEW" mean?** On the game setup screens, press **Y** to hear the song you picked before you start. It plays until you start the game, press Y again, move to another menu screen or press B.

## New controls

| Button | What it does |
|---|---|
| L or R | Hold |
| Up | Hard drop |
| Y (setup screens) | Preview the music |
| X + A (while paused) | Restart |
| Y + A (while paused) | Back to the main menu |

The Tetris and Dr. Mario settings are under **OPTIONS** on each game's menu. For Mixed Match, choose **OPTION**, then press **SELECT**.

## How to patch

1. Get a clean *Tetris & Dr. Mario (USA)* ROM: 1,048,576 bytes, CRC32 `6C852EF3`, SHA-1 `940e7f557e1dbadfdb38190975a2c4e1f712cb3f`.
2. Apply `modern-tetris-dr-mario.ips` with Floating IPS (Flips), Lunar IPS or another IPS patcher.
3. Play it in an SNES emulator or on a compatible flashcart.

> **Save files:** the original game had no battery save. If your emulator already has a `.srm` file for this game, do not reuse it. Let the patched game make its own.

The hack was tested in Mesen 2 and RetroArch. It has not been tested on real SNES hardware.

## Found a bug?

Please report it on the **[issues page](https://github.com/JCvgluvr/Modern-Tetris-and-Dr-Mario/issues)**. Check the known behavior in the included `README.txt` first, then tell me:

- Emulator (and version) or hardware
- Which game and mode you were playing
- Your preset, or the settings you changed
- What you were doing and what happened
- Whether you can make it happen again
- A screenshot or video, if you have one

Please don't upload ROMs.

## Credits

Created and directed by **JCVGLUVR**.

Thanks to superbusti, Mode8fx, PJ Barnes, Jace, Total Yosh, KingBobbyG, winternebs, Sour, and the many people behind the tools and research this hack relied on. The full list is in `CREDITS_AND_SPECIAL_THANKS.txt` in the download.

Generative AI was used extensively throughout development. All gameplay decisions and final testing were directed and approved by JCVGLUVR. I am not a hacker or programmer, nor do I claim to be!

*This is an unofficial, non-commercial fan project. Tetris and Dr. Mario belong to their respective rights holders. No affiliation or endorsement is implied.*
