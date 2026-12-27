# Troubleshooting

## Installing

**Windows says "Windows protected your PC".** The installer is not signed. Check its
SHA-256 as the [README](../README.md) says, then choose **More info** and **Run
anyway**.

## Choosing the game files

**"Jurassic War was not found".** Choose the folder that holds the files `_PWAR01.TRC`
to `_PWAR14.TRC`, or the folder above it. A disc image has to be opened first: in
Windows, double-click an `.iso` file and choose the new drive.

**Files are missing.** The message names them. The copy is not complete: copy the
files again from your CD.

**Not the version this game needs.** Only the English version 1.05E works. The demo
does not.

**A file is damaged.** It has the right size but not the right contents. Copy it again
from your CD, and clean the disc if it happens again.

**Not enough free space.** Free some space on the drive Windows keeps your user folder
on, usually C:, and try again. The setup needs about 400 MB.

**The files could not be saved.** Check the free space, and that your security program
does not stop the game from writing to its folder.

**I chose the wrong copy, or the game asks for the files again.** Use **Choose the game
files again** in the Start menu. Saved games stay.

## Playing

**The game does not start, or the window stays black.** Update your graphics driver.
The game needs OpenGL 3.3.

**It is slow.** Press F9 to go from Ultra to Classic.

**No sound.** Look at both volumes in the options (F4), then at Windows' volume mixer.

**Something else.** Open an issue on this repository. Say what you did, what happened,
your Windows version and the game's version. Please don't attach files of the original
game, or `game_files.pck`.
