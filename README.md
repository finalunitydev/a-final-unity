# A Final Unity

A native Windows port of *Star Trek: The Next Generation - A Final Unity* (1995). The original DOS game runs here without DOSBox, rebuilt in C++ and SDL2 to play the way the original does.

## Download

Get the newest installer from [Releases](../../releases). Versions marked **Pre-release** are release candidates for testing.

## Install

1. Run `afu-setup-<version>.exe`. It installs to `Program Files\A Final Unity` and needs administrator rights.
2. Start **A Final Unity** from the Start menu. The version shows in the window title.

To update, run the newer installer over the old one. You don't need to uninstall first.

## Saved games

- Saves are kept in `%APPDATA%\AFU\saves`. Reinstalling, updating or uninstalling never removes them.
- The Start menu has a **Saved games folder** shortcut that opens this folder.
- **Original DOS saves:** copy `SAVEGAME.1` to `SAVEGAME.9` (and `SAVEGAME.IDX`, if you have it) into the saves folder. They show up in the game's load list.

## Requirements

Windows 10 or 11, 64-bit.

## Reporting problems

Open an [issue](../../issues) and include:
- the version from the window title;
- what you did;
- what happened, and what the original game does in the same place (if you know).

A saved game from just before the problem helps a lot.
