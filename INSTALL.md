# Installing the Culdcept Expansion Plus English translation (v1.0)

The download contains only the changes to the game's disc image, not the game. You need your own
disc image of Culdcept Expansion Plus (Japan), the Redump version.

## What you need

- The Redump version of **Culdcept Expansion Plus (Japan)** (product code SLPM-86658,
  [redump.org/disc/44738](http://redump.org/disc/44738/)): one `.cue` and one `.bin` file (a single
  data track), as Redump catalogues it.
- The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Culdcept - Expansion Plus (Japan).bin` | 408,497,712 bytes | `b174d5cbc6b55ec0718ae0aa490855ea2d4997fe` |

  With any other file the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web
  browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator, such as DuckStation.

## What is in the zip

| File | What it is |
|---|---|
| `CuldceptExpansionPlus-EN-v1.0.xdelta` | The patch |
| `Culdcept Expansion Plus (English).cue` | The cue sheet for the patched image |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Culdcept - Expansion Plus (Japan).bin`
2. XDelta patch = `CuldceptExpansionPlus-EN-v1.0.xdelta`
3. Tick Backup original file in the settings, then Apply patch.
4. Rename the patched file to `Culdcept Expansion Plus (English).bin` and put
   `Culdcept Expansion Plus (English).cue` from the zip next to it.

### With the command line

```
xdelta3 -d -s "Culdcept - Expansion Plus (Japan).bin" CuldceptExpansionPlus-EN-v1.0.xdelta "Culdcept Expansion Plus (English).bin"
```

Then put `Culdcept Expansion Plus (English).cue` from the zip next to the result.

Open `Culdcept Expansion Plus (English).cue` in your emulator.

### Check the result

The patched file is 408,497,712 bytes, with this SHA-1 checksum:

| File | SHA-1 after patching |
|---|---|
| `Culdcept Expansion Plus (English).bin` | `e016dde1610bdc9573d8ddfd64698bbffd14bbd3` |

## After patching

Make new players. A player saved with the Japanese game has a kana name, which the English version
cannot show. An emulator save state made on the Japanese game keeps the old program and text in
memory, so boot the game fresh instead. Saves on a memory card work.

