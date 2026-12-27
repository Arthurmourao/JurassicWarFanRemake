<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Jurassic War Fan Remake, an unofficial fan project">
</p>

<p align="center">
  <b>The 1996 DOS strategy game Jurassic War, remade for today's Windows from your own copy.</b>
</p>

<p align="center">
  <a href="https://github.com/Arthurmourao/JurassicWarFanRemake/releases/latest"><img src="assets/download.svg" width="330" alt="Download for Windows"></a>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#old-school-by-default">Tweaks</a> ·
  <a href="docs/controls.md">Controls</a> ·
  <a href="docs/troubleshooting.md">Troubleshooting</a> ·
  <a href="docs/changelog.md">Changelog</a>
</p>

> [!IMPORTANT]
> **This is an unofficial fan project, not affiliated with the original developers or
> publisher.** It contains none of the original game's files: **you need your own copy
> of Jurassic War.** Please don't ask here where to get one.

## What you need

- **Your own copy of Jurassic War**, the English DOS version **1.05E**, on CD or in a
  folder
- **Windows 10 or 11, 64-bit**, with a graphics card that supports OpenGL 3.3
- About 550 MB of free disk space

## Install

1. **Download** the installer from the
   [latest release](https://github.com/Arthurmourao/JurassicWarFanRemake/releases/latest).
2. **Run it.** It needs no administrator rights. It isn't signed, so Windows may warn
   you: [check the file](#check-your-download) first.
3. **Start the game and choose the folder of your copy.** The game makes its pictures,
   sounds, music, films and maps from it, on your computer. Your copy isn't changed and
   nothing is sent anywhere.
4. **Play.** The setup is only needed once.

More in [Installing and first start](docs/installing.md).

## Old school by default

The game starts with the **classic graphics and the original's rules**. The remake's
own tweaks are there if you want them, and **every one of them starts off**.

| Tweak | What it changes | Where to turn it on | Default |
|---|---|---|:---:|
| **Better AI** | Smarter units and computer opponents, on every side | Options > Enhancements | Off |
| **Save confirmation** | Shows "Game saved." after you save | Options > Enhancements | Off |
| **HD graphics** | Smooths the original's pictures for modern screens | Options > Enhancements, or F9 | Off |
| **Ultra (remaster)** | HD plus moving water, wind in the trees, light from spells, and clouds | Options > Enhancements, or F9 | Off |

- **Options** is on the title screen, or press **F4** during a mission.
- **F9** during a mission, or the **Graphics** button in the options, goes through
  Classic, HD and Ultra.
- Mix them as you like. The only link is that Ultra needs HD, so turning Ultra on turns
  HD on too.
- Better AI applies **from the next mission**. The others change at once.
- Your choices are remembered.

Ultra here uses the HD pictures made from your copy. It has no separate Ultra textures.

### What Better AI does

- **Finds the way:** units plan a route round obstacles instead of following walls.
- **Helps out:** units on guard come when a friend nearby is hit, and hand spare weapons
  and shields to friends without any.
- **Looks after itself:** units pick up food sooner and drink the potion that fits the
  wound. Healers also heal friends who aren't fighting.
- **Fights better:** units choose their targets more carefully, attack a building from
  any side, and give up on enemies they can't reach.
- **Plays the computer's side better:** its groups gather before they attack, go for the
  nearest target and retreat away from danger.

It changes the balance, for you and for your opponents.

## Known limits

- **An early version**, 0.1.0, tested on one computer so far. Not every mission has been
  played from start to end.
- **No multiplayer.**
- **The original's saved games can't be loaded.** The remake has its own.
- **Only the English version 1.05E** is accepted.

See [Known limits and differences from the original](docs/limits.md).

## Documentation

| Page | What is in it |
|---|---|
| [Installing and first start](docs/installing.md) | Setup, where files are kept, uninstalling |
| [Controls and shortcuts](docs/controls.md) | Mouse and keyboard |
| [Features and options](docs/features.md) | The campaign, the options and the tweaks |
| [Known limits and differences](docs/limits.md) | What is missing, and what is not like the original |
| [Troubleshooting](docs/troubleshooting.md) | When something doesn't work |
| [Changelog](docs/changelog.md) | What changed in each version |

## Check your download

The SHA-256 of `JurassicWarFanRemake-Setup-0.1.0.exe` (28.9 MB) is:

```
48422de4700f16baa4180db82e0f22341b9bf723c4d3ce3221b8c0ef86cca264
```

To see your file's, open PowerShell in the folder you downloaded it to:

```powershell
Get-FileHash .\JurassicWarFanRemake-Setup-0.1.0.exe
```

If it is the same (capital letters don't matter) and Windows says "Windows protected
your PC", choose **More info**, then **Run anyway**. If it differs, delete the file.

## Notices

Jurassic War and its art, sound, music and texts belong to their owners. This project
does not distribute them. The banner on this page was drawn for this project.

The remake is made with the Godot Engine. The licences of the engine and of the
libraries in it are in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
