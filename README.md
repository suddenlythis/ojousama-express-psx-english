# Ojousama Express (PS1) English translation v1.0

An unofficial fan translation patch for **Ojousama Express** (Ojousama Express / お嬢様特急).
It contains only the changes to the game's files, not the game. You need your own copy of
**Ojousama Express (Japan)** (SLPS-01495 (Disc 1) and SLPS-01496 (Disc 2)), the Redump version.

Ojousama Express is a romance adventure game from MediaWorks, released in Japan in 1998 for the PlayStation on two discs, from an original story by Satoru Akahori. You ride a luxury express that runs only once, the whole length of Japan in fifteen days with a day's stop in every city, choose which car to visit and get to know the thirteen young women on board. Between the scenes there are coin games in the game car, a guidebook of the cities on the line and a mobile phone. This release has the full game in English.

The Vega is a special express that will run only once, from the north of Hokkaido to the south of Kyushu, with a full day's stop in every city on the way. Shuji boards it with a ticket for the whole trip and finds the train full of young women, each making the journey for a reason of her own. Over fifteen days of dining cars, sleeper compartments, station stops and coin games he gets to know them, and one of them may come to mean more to him than the trip itself.

**[Download the patch (v1.0)](https://github.com/suddenlythis/ojousama-express-psx-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen, with the logo redrawn in English and the English credit above the copyright line.">
</p>

## Progress

Version 1.0: the whole game in English, from the story and the endings to the menus, the minigames, the guidebook, the maps, the posters and the staff roll.

| Area | Status | Details |
|---|---|---|
| English text system | Done | A proportional 13-pixel font replaces the Japanese font, with the code that lays out the lines and a dictionary that packs the longer English text into the room the Japanese took |
| Story | Done | All 28,000 lines of the script, every heroine, every day of the trip and the endings |
| Menus and system text | Done | The title menu, the command ring, the car menu, config, name entry, save and load, the memory card messages and the disc change prompts |
| Minigames | Done | The slot, poker, derby and blackjack games in the game car, their text, graphics and code |
| Pictures with text | Done | The title logo, the guidebook, the calendar, the rail map, the town maps, the station signs, the posters and the event pictures with readable text |
| Staff roll | Done | The staff roll after the ending, redrawn in English |
| Tested on | DuckStation | |

## About the game

| | |
|---|---|
| Released | 30 July 1998, Japan only |
| Genre | Adventure |
| Players | 1 |
| Publisher | MediaWorks |
| Developer | MediaWorks |
| Original story | Satoru Akahori |
| Character design | Masahide Yanagisawa |
| Platform | PS1 |
| Product code | SLPS-01495 (Disc 1) and SLPS-01496 (Disc 2) |

It was never released outside Japan.

The Vega is a special express that will run only once, from the north of Hokkaido to the south of Kyushu, with a full day's stop in every city on the way. Shuji boards it with a ticket for the whole trip and finds the train full of young women, each making the journey for a reason of her own. Over fifteen days of dining cars, sleeper compartments, station stops and coin games he gets to know them, and one of them may come to mean more to him than the trip itself.

## Screenshots

| | |
|---|---|
| ![The title menu.](screenshots/02_title_menu.png) | ![The config screen, where the host explains the controls.](screenshots/03_config.png) |
| ![Entering the hero's name.](screenshots/04_name_entry.png) | ![The first lines of the game, on the platform before boarding the Vega.](screenshots/05_first_dialogue.png) |
| ![Shuji meets Seina in the corridor. The poster on the wall is redrawn in English.](screenshots/06_meeting.png) | ![Seina, the first of the heroines.](screenshots/07_seina.png) |
| ![The command ring in the sleeping car, showing the day and the time of day.](screenshots/08_command_ring.png) | ![Changing cars: the whole train, from the locomotive to the observation car.](screenshots/09_car_menu.png) |
| ![The calendar of the trip.](screenshots/10_calendar.png) | ![The rail map, with the Vega's line and the next station's arrival and departure times.](screenshots/11_rail_map.png) |
| ![The message speed setting in the config screen.](screenshots/12_config_text.png) | ![The game car, with the choice to play the coin games.](screenshots/13_game_car.png) |
| ![The four coin games: slot, poker, derby and blackjack.](screenshots/14_minigame_select.png) | ![Placing bets in the derby game.](screenshots/15_derby.png) |

## How to patch

Short version: patch your `Ojousama Express (Japan) (Disc 1).bin` and `Ojousama Express (Japan) (Disc 2).bin` with the `.xdelta` files and open the result
in a PlayStation emulator such as DuckStation, or a console that runs disc images. Patch both discs. The game asks for the other disc once, at the end of day 9. Change the disc with the emulator's change disc option, or open the lid on a console, and press Circle.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## About this translation

- Names are given name first, as in Shuji Toba, and the characters keep the Japanese suffixes san, kun and chan, because who uses which one for whom matters to the story.
- Elena's mangled proverbs are rebuilt as English malapropisms.
- The player's name is up to seven letters for each of the two names.

## What is in English

- All 28,000 lines of the script, every heroine, every day of the trip and the endings.
- The title menu, the command ring, the car menu, config, name entry, save and load, the memory card messages and the disc change prompts.
- The slot, poker, derby and blackjack coin games.
- The title logo, redrawn in English.
- The guidebook, the calendar, the rail map, the town maps and the station signs.
- The posters and the event pictures with readable text.
- The staff roll.
- The save file title shown by the memory card manager.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- A proportional English font replaces the Japanese font, with new code that lays out the lines and a dictionary that packs the text, so the English fits in the room the Japanese took.
- The title logo was redrawn in English in the style of the original.
- The pictures with text listed above were redrawn in English in the style of the originals.
- The speaker name box is a little wider, for the longer English names.
- The title screen has the English credit above the copyright line.

## Not translated

- The voices. The spoken lines stay in Japanese, with the English in the text window.
- Small signs far off in the painted scenery, and the fine print on some posters.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-24 | First release. The whole game in English on both discs. |

---

This is an unofficial, non-commercial fan work. Ojousama Express and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
