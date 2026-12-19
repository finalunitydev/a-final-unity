# A Final Unity

A multi-platform native port of *Star Trek: The Next Generation - A Final Unity* (1995). It runs without DOSBox, currently on Windows and Mac.

## Download

Get the newest version from [Releases](../../releases). Versions marked **Pre-release** are release candidates for testing.

## Install on Windows

1. Run `afu-setup-<version>.exe`. It installs to `Program Files\A Final Unity` and needs administrator rights.
2. Start **A Final Unity** from the Start menu. The version shows in the window title.

To update, run the newer installer over the old one. You don't need to uninstall first.

## Install on Mac

Needs macOS 11 or newer, on an Intel or Apple-silicon Mac.

1. Download `A-Final-Unity-<version>-mac.zip` and unzip it.
2. Move **A Final Unity** to your Applications folder.
3. Open it. The app is not signed by Apple, so macOS blocks the first launch. Open **System Settings > Privacy & Security**, scroll down, and click **Open Anyway** next to the message about A Final Unity. After that it opens normally.

To update, replace the app in Applications with the new one. Your saves stay where they are.

## Saved games

| | Windows | Mac |
|---|---|---|
| Saves folder | `%APPDATA%\AFU\saves` | `~/Library/Application Support/AFU/saves` |
| How to open it | paste the path into the File Explorer address bar | in Finder, **Go > Go to Folder** and paste the path |

Updating or reinstalling never removes saves.

**Original DOS saves:** copy `SAVEGAME.1` to `SAVEGAME.9` (and `SAVEGAME.IDX`, if you have it) into the saves folder. They show up in the game's load list.

## Reporting problems

Open an [issue](../../issues) and include:
- the version from the window title, and whether you're on Windows or Mac;
- what you did;
- what happened, and what the original game does in the same place (if you know).

A saved game from just before the problem helps a lot.
