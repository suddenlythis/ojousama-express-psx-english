# Installing Ojousama Express, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Ojousama Express (Japan)** (SLPS-01495 (Disc 1) and SLPS-01496 (Disc 2)), the Redump version.

## What you need

- The Japanese game as in the Redump version. The files that get patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Ojousama Express (Japan) (Disc 1).bin` | 658,301,280 bytes | `a672e6135f6e1b0d232da02594368d80ff42868c` |
  | `Ojousama Express (Japan) (Disc 2).bin` | 660,483,936 bytes | `6751e363ad7aca154e2d5ea776c11dba7c1b2aaf` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator such as DuckStation, or a console that runs disc images. Patch both discs. The game asks for the other disc once, at the end of day 9. Change the disc with the emulator's change disc option, or open the lid on a console, and press Circle.

## What is in the zip

| File | What it is |
|---|---|
| `OjousamaExpress-EN-v1.0-Disc1.xdelta` | The patch for Disc 1 |
| `OjousamaExpress-EN-v1.0-Disc2.xdelta` | The patch for Disc 2 |
| `Ojousama Express (English) (Disc 1).cue` | Goes next to the patched file |
| `Ojousama Express (English) (Disc 2).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher for Disc 1

1. Original file = your `Ojousama Express (Japan) (Disc 1).bin`
2. XDelta patch = `OjousamaExpress-EN-v1.0-Disc1.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Ojousama Express (English) (Disc 1).bin`.

### With the command line

```
xdelta3 -d -s "Ojousama Express (Japan) (Disc 1).bin" "OjousamaExpress-EN-v1.0-Disc1.xdelta" "Ojousama Express (English) (Disc 1).bin"
```

### With Delta Patcher for Disc 2

1. Original file = your `Ojousama Express (Japan) (Disc 2).bin`
2. XDelta patch = `OjousamaExpress-EN-v1.0-Disc2.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Ojousama Express (English) (Disc 2).bin`.

### With the command line

```
xdelta3 -d -s "Ojousama Express (Japan) (Disc 2).bin" "OjousamaExpress-EN-v1.0-Disc2.xdelta" "Ojousama Express (English) (Disc 2).bin"
```

Patch every file the same way. The `.cue` of your dump still works once the new file names are written into it.

To check the result, the patched files must be:

| File | Size | SHA-1 |
|---|---|---|
| `Ojousama Express (English) (Disc 1).bin` | 658,301,280 bytes | `778495efa843167612e1300c70fba60c46950b7a` |
| `Ojousama Express (English) (Disc 2).bin` | 660,483,936 bytes | `c9869d803a9d58c989ac032c87ee3a58bdf4db78` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
