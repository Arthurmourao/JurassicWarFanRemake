# Installing and first start

## Install

Run `JurassicWarFanRemake-Setup-0.1.0.exe`. It installs for your Windows user only, so
it asks for no administrator rights, and puts these in the Start menu:

- **Jurassic War Fan Remake**: the game
- **Choose the game files again**: repeats the first-start step
- the uninstaller

The installer is not signed. The [README](../README.md) says how to check it.

## First start

1. Have your own copy of Jurassic War ready: the English DOS version 1.05E. It can be
   the CD, or a folder on your disk.
2. Start the game. It asks for the folder of your copy.
3. Choose the folder that holds the files `_PWAR01.TRC` to `_PWAR14.TRC`, with
   **Browse...** or by typing it. A folder above it works too.
4. Press **Set up the game**. The game checks the files, then makes its own from them.
   This took 18 to 35 seconds on a fast computer; expect longer on a slower one or
   from a CD.

You can cancel at any time and start again. Your copy is only read, never changed, and
is not needed again afterwards.

## Where things are kept

Press Windows + R and open:

```
%APPDATA%\Godot\app_userdata\Jurassic War Fan Remake
```

- `game_files.pck` (about 270 MB) and `game_files.cfg`: made from your copy. Please
  don't share them, since they hold the original game's art and sound.
- your saved games and settings

## Choosing the files again

Use **Choose the game files again** in the Start menu. The files in use are replaced
only when the new ones are complete. Saved games stay.

## Uninstalling

Use Windows' **Installed apps**, or the uninstaller in the Start menu. It removes the
game and the files made from your copy. Your saved games and settings stay; to remove
them too, delete the folder above.
