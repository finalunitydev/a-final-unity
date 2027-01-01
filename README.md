# A Final Unity

A multi-platform native port of *Star Trek: The Next Generation - A Final Unity* (1995). It runs without DOSBox, currently on Windows, Mac, Linux (including Steam Deck), Android and iPhone/iPad.

## Our mission

To recreate *Star Trek: The Next Generation - A Final Unity* (1995) as an identical copy in a new engine, and to make it playable on as many platforms as possible.

Today the only way to play the original is inside a DOS emulator such as DOSBox. That means finding and mounting a CD image, editing configuration files, and tuning the emulated speed by hand until the game neither crawls nor races. Even then the 1995 game's own crashes and freezes are still there, and there is no practical way to play on a phone or tablet. This port needs none of that: install it and play. It runs natively on Windows, Mac, Linux, Android and iOS.

**What this project is:**
- **An identical copy.** Every scene, conversation, puzzle and battle is checked against the original game running side by side. If ours plays differently, we treat it as a bug.
- **The original art, sound and story,** exactly as they shipped in 1995.
- **The original's bugs fixed.** Crashes, freezes, dead ends and glitches in the 1995 game, such as pops in the audio, are repaired, so a playthrough can always be finished. Everything that worked in the original is left exactly as it was.

**What this project is not:**
- It is not a remake or a remaster.
- It is not an AI-upscaled, AI-"enhanced" version of the game. No regenerated graphics, no new voices, no added features beyond what a platform needs, such as touch controls. We are not interested in making an AI slop version of a game we love.

This is a fan project. It is not affiliated with or endorsed by the owners of Star Trek or the original game.

## Download

Get the newest version from [Releases](../../releases). Versions marked **Pre-release** are release candidates for testing. Each download is about 620 MB.

## Install on Windows

The installer is not signed, so Windows does not know who made it and warns you before it runs. Get it only from the Releases page here. The checksums and virus scan results are in the release notes.

1. Download `afu-setup-<version>.exe`. If the browser says the file is not commonly downloaded, choose to keep it (in Edge: the **...** menu next to the download, then **Keep**).
2. Run it. If a blue **Windows protected your PC** window appears, click **More info**, then **Run anyway**.
3. Windows asks whether to allow an app from an **unknown publisher** to make changes. Click **Yes**. The game installs to `Program Files\A Final Unity`, which needs administrator rights: if your Windows account is not an administrator, Windows asks for an administrator's name and password instead.
4. Start **A Final Unity** from the Start menu. The version shows in the window title.

If there is no **Run anyway** button, Smart App Control may be on (Windows 11: **Windows Security > App & browser control**). It blocks unsigned apps.

To update, run the newer installer over the old one. You don't need to uninstall first.

## Install on Mac

Needs macOS 11 or newer, on an Intel or Apple-silicon Mac.

1. Download `A-Final-Unity-<version>-mac.zip` and unzip it.
2. Move **A Final Unity** to your Applications folder.
3. Open it. The app is not signed by Apple, so macOS blocks the first launch. Open **System Settings > Privacy & Security**, scroll down, and click **Open Anyway** next to the message about A Final Unity. After that it opens normally.

To update, replace the app in Applications with the new one. Your saves stay where they are.

## Install on Linux and Steam Deck

Needs a 64-bit x86 Linux (Ubuntu 22.04 or newer, or similar).

1. Download `A-Final-Unity-<version>-x86_64.AppImage`.
2. Make it runnable: right-click it, **Properties > Permissions > Allow executing file as program**, or run `chmod +x A-Final-Unity-*.AppImage`.
3. Double-click it to start.

**Steam Deck:** in Desktop Mode do steps 1-2, then in Steam choose **Add a Game > Add a Non-Steam Game**, browse to the AppImage and add it. It then starts from Game Mode.

To update, replace the AppImage with the new one. Your saves stay where they are.

## Install on Android

Needs Android 7 or newer on a 64-bit phone or tablet, and about 1.4 GB of free space.

1. On the phone, download `A-Final-Unity-<version>-android.apk`.
2. Open it. Android asks you to allow installs from your browser or file manager the first time: allow it, then tap **Install**. The app is not from a store, so Play Protect may warn you. Choose **Install anyway**.
3. Start **A Final Unity**. The first start unpacks the game files, which takes a few minutes.

The game starts whichever way you hold the phone and turns with it; sideways gives the bigger picture. A controller can be used together with touch.

Touch controls (still being improved):

| Touch | Does |
|---|---|
| Tap | left click; a tap that just misses a small target hits it |
| Hold a finger while the crew walks (away missions) | run until you lift it |
| Hold a finger while the crew stands (away missions) | walk action: walk there, running until you lift it; other actions: the action icon appears above your finger, and lifting it acts there |
| Drag | aim: the pointer moves above your finger, and lifting the finger clicks |
| Drag a list, text or the inventory bar | scroll it |
| Tap another inventory item while holding one (away missions) | swap them |
| Press and hold an item in the inventory bar (away missions) | pick it up; it shows above your finger |
| Drag an item along the inventory bar onto another | combine them |
| Drag a power bar in Engineering or the phaser bar in Tactical | slide it |
| Slide up or down on the transporter console (Normal and Hard) | beam down, once the team is on the pads |
| Swipe on the open tricorder | up or down: turn the page; sideways: next or previous reading |
| Double tap during a film, the logo, the legal screen or the credits | skip it (same as Esc) |
| Double tap while a tune or a spoken line holds up the game | skip it |
| Tap while someone speaks | skip the line; dragging or holding a finger does not skip it |
| Double tap, or a second tap while the crew walks (away missions) | run |
| Two-finger tap | Esc; on away missions: puts back the item you hold, or closes an open menu or line |
| Hold one finger, then tap or swipe with a second (away missions) | change the action (look, use, talk, walk) |
| Drag a held item to the inventory bar (away missions) | put it back |
| Three-finger tap | voice filter: off, soft or strong (starts at soft) |
| Swipe up from the bottom edge | leaves the app, as in any app; the game ignores it |
| Back button | Esc (opens the options menu, closes the comm port's list and boxes that have no Cancel button) |

To update, install the newer APK over the old one. Your saves stay. When you uninstall the app, Android 10 and newer asks whether to keep the app data: say yes to keep your saves.

## Install on iPhone and iPad (sideload, untested)

The iPhone version is not in the App Store and is not signed, so you sign it yourself with your own (free) Apple ID. You need a Windows PC or a Mac and a USB cable. On Windows, first install iTunes and iCloud from Apple's website (not the Microsoft Store versions).

1. Download `A-Final-Unity-<version>-ios-unsigned.ipa` to the computer.
2. Install **Sideloadly** (or **AltStore** with AltServer) on the computer, plug in the iPhone and tap **Trust** on the phone.
3. In Sideloadly, drag the `.ipa` in, enter your Apple ID and click **Start**. A spare Apple ID is a good idea.
4. On the iPhone: **Settings > General > VPN & Device Management**, tap your Apple ID and tap **Trust**.
5. On iOS 16 or newer: **Settings > Privacy & Security > Developer Mode**, turn it on and let the phone restart.
6. Start **A Final Unity**.

With a free Apple ID the app stops opening after 7 days. Run Sideloadly again with the same Apple ID to renew it, and your saves stay. AltStore renews by itself over Wi-Fi when AltServer runs on the computer. Deleting the app deletes its saves. You can copy them out from the **Files** app, under **On My iPhone** (or **On My iPad**) **> A Final Unity > AFU > saves**.

Touch controls are the same as on Android. Two fingers tap = Esc, because there is no Back button.

## Playing with a controller

An Xbox-style controller works on every platform, and the Steam Deck's own controls work the same way. The controller moves the mouse pointer:

| Control | Does |
|---|---|
| Left stick | move the pointer |
| Right stick | move the pointer slowly, for small targets; in Tactical: steer the ship |
| D-pad | move the pointer one step; in a list: move the choice or scroll it; in a reply list: go from reply to reply; on the open tricorder: turn the page or the reading; on the Computer screen: go from topic to topic; in Engineering and Tactical: change the tab; over a slider: move it |
| A | left click (hold to drag); on a row of the save list on Android, Steam Deck and Windows handhelds: open the on-screen keyboard |
| B | right click; on away missions: put back the item you hold; closes the comm port's list and boxes that have no Cancel button |
| X, Start or Back | Esc (opens the options menu) |
| Y | on away missions: next team member; when typing a save name: save |
| RT / LT (away missions) | next / previous action (look, use, talk, walk) |
| RB / LB (away missions) | take the next / previous inventory item into your hand |
| Hold a stick pressed in (away missions) | run |
| A twice while the crew walks (away missions) | run |
| A twice on a tactic (Tactical) | engage it |
| RT / LT (Tactical) | faster / slower |
| LB / RB (Tactical) | roll the ship |
| Press the right stick (Tactical) | stop the ship |

When you type a save name, B deletes a letter and Y saves. On Android, Steam Deck and Windows handhelds, A on a row of the list opens the on-screen keyboard.

On Steam Deck, ROG Ally, Legion Go and MSI Claw the game starts in full screen. F11 switches between window and full screen, and the game remembers your choice.

## Window

Drag an edge or corner to resize the window. It keeps the shape of the picture, so no black bars appear.

- **F11** (or Alt+Enter): full screen and back.
- **Shift+F11** (Windows and Linux): hide or show the title bar and border. Without them, hold **Alt** and drag with the left mouse button to move the window, and drag its outer edge to resize it.

The game remembers the size, the place and both choices. To allow any window shape, with black bars, close the game and set `KeepShape=0` in `afu.ini` (in the `AFU` folder that also holds `saves`).

## Mouse

On away missions, double-click to make the team run to where you clicked. A right click changes the action (look, use, talk, walk); with an item in hand it only puts the item back.

The wheel scrolls reply lists, texts and other lists. On away missions, away from any list, it changes the action (look, use, talk, walk). The 1995 game had no wheel support and no double click to run; these are deliberate additions.

## Dialogue text

The text of spoken lines starts turned off. To read along, open the options menu (Esc) and click **TEXT**. The game remembers your choice.

## Saved games

| | Windows | Mac | Linux |
|---|---|---|---|
| Saves folder | `%APPDATA%\AFU\saves` | `~/Library/Application Support/AFU/saves` | `~/.local/share/AFU/saves` |
| How to open it | paste the path into the File Explorer address bar | in Finder, **Go > Go to Folder** and paste the path | in the file manager, press Ctrl+L and paste the path |

Updating or reinstalling never removes saves. On Android the saves are inside the app and cannot be opened from a file manager. On iPhone and iPad they are in the Files app under **On My iPhone** (or **On My iPad**) **> A Final Unity > AFU > saves**, and deleting the app deletes them.

**Original DOS saves:** you can go on playing saves from the 1995 game.

1. In the folder where the DOS game is installed (with DOSBox: inside the folder you use as drive C), open the `SAVEGAME` folder.
2. Copy `SAVEGAME.1` to `SAVEGAME.9`, as many as you have, into the saves folder above. Copy `SAVEGAME.IDX` too: it holds the names of the saves. Without it they still load, but show as "Save Game 1", "Save Game 2" and so on.
3. Start the game, press Esc and open the load list. These saves are marked **DOS**.

- **Your saves from this version are safe.** They have other file names (`SAVEGAME_NATIVE.1` and so on, with their own names list), so copying DOS files in never changes them.
- **A DOS save is missing from the list?** It only shows when the same slot has no save from this version. Rename the DOS file to a free number, for example `SAVEGAME.1` to `SAVEGAME.7`. The name in the list may then be wrong, but the save loads the same.
- **Adding saves from a second DOS install?** If Windows asks to replace a file, give one of the two a free number first, or the older one is lost. Replacing `SAVEGAME.IDX` only changes the names shown for DOS saves.
- Once a DOS save is loaded, save it again in the game. It is then a normal save of this version, and the DOS file stays as it was.

## Reporting problems

Open an [issue](../../issues) and include:
- the version from the window title, and whether you're on Windows, Mac, Linux, Android or iPhone/iPad;
- what you did;
- what happened, and what the original game does in the same place (if you know).

A saved game from just before the problem helps a lot.
