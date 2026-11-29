# Skin change (Skinchange)

[Русский](README.md) · **English**

An Android app that switches the skins of the **iGO** navigator (Primo, NextGen, Pioneer AVIC and other builds) with one tap. There can be 2 to 4 skins; their number and the button names are set in `sys.txt`.

**Latest version: [2.2.3](https://github.com/Neoss75/Skinchange/releases/tag/v2.2.3)** — download [Skinchange-2.2.3.apk](https://github.com/Neoss75/Skinchange/releases/download/v2.2.3/Skinchange-2.2.3.apk) · [all versions](https://github.com/Neoss75/Skinchange/releases)

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/main.png" width="180" alt="Main screen: two navigators with icons, the active skin and the skin buttons"><br>Main screen</td>
    <td align="center"><img src="docs/screenshots/switching.png" width="180" alt="The skin button fills up while switching"><br>Switching</td>
    <td align="center"><img src="docs/screenshots/settings.png" width="180" alt="Settings: navigators and options"><br>Settings</td>
    <td align="center"><img src="docs/screenshots/navigator.png" width="180" alt="Navigator settings: iGO folder, system folder picker, package"><br>Navigator</td>
  </tr>
  <tr>
    <td align="center" colspan="3"><img src="docs/screenshots/landscape.png" width="420" alt="Landscape mode, second navigator"><br>Landscape mode</td>
    <td align="center"><img src="docs/screenshots/help.png" width="180" alt="Help: head units without a folder picker"><br>Help</td>
  </tr>
</table>

The screenshots show the Russian interface; the app is also in English.

## Features

- **One tap to switch the skin:** 2 to 4 skins, the button names come from `sys.txt`.
- **Several navigators:** up to 4 iGO builds on one device, each with its own folder and skins. Pick the navigator with the buttons at the top of the main screen; they show the app icons.
- **Colours per skin:** every skin number has its own colours, and the screen blends into them after a switch.
- **Animations:** a moving background, progress on the button while switching, a wave and sparks after it. They work even when the system animations are off (as on many head units); they can be turned off in the settings.
- **Details card:** the iGO folder, what was read from `sys.txt`, the chosen navigator app.
- **In-app help:** how to prepare the folders, `save.ch` and `sys.txt`.
- **Landscape layout** for head units.
- **Head units without the system folder picker:** on Android 10 and older the app finds iGO folders on the internal storage, memory cards and USB drives by itself, or takes a typed path. The navigator settings show whether the device has the picker.
- **Launch iGO or close the app** after a switch — optional.

## How it works

The active skin lives in the `save` and `ux` folders. The other skins wait in numbered folders:

```
IGO/
├── sys.txt         ← number of skins and button names
├── save/           ← active skin, its save.ch says skin_1
├── ux/
├── save_2/         ← skin 2, its save.ch says skin_2
├── ux_2/
├── save_3/
├── ux_3/
├── save_4/
└── ux_4/
```

The app learns which skin is active from `save.ch`: it says `skin_1`, `skin_2`, `skin_3` or `skin_4`. Every skin has its own `save.ch`, which moves with its folder.

Switching, for example, from 1 to 3 renames `save` and `ux` to `save_1` and `ux_1`, and `save_3` and `ux_3` become `save` and `ux`.

If `save.ch` is in `ux` rather than in `save`, only the `ux` folder is switched.

### Setup in sys.txt

Add a `[skin_changer]` section to `sys.txt` in the iGO folder:

```ini
[skin_changer]
skin_quantity = 4
skin_1 = "Day"
skin_2 = "Night"
skin_3 = "Winter"
skin_4 = "Contrast"
```

- **`skin_quantity`** — how many buttons to show: 2, 3 or 4.
- **`skin_1` … `skin_4`** — the button labels. Quotes are optional. Without a name the button says “Skin N”.
- The app neither reads nor changes the other sections of `sys.txt`.
- UTF-8, UTF-16 and Windows-1251 encodings all work.

Without a `[skin_changer]` section, the number of buttons comes from the `save_N` and `ux_N` folders found.

The button of the active skin is white with a check mark. If the folders of a skin are missing, its button is translucent, disabled and says “Folders not found”.

### Safety

- **Rollback on failure.** If a rename fails, the steps already done are undone, so the folders are never left half-renamed.
- **No overwriting.** The app never touches existing folders: if a folder with the needed name already exists, the switch is not made.

## Requirements

- **Android 5.0 or newer.**
- **An iGO folder prepared for switching skins,** with the structure described above.

## Installation and setup

1. Download the latest APK from the [releases page](https://github.com/Neoss75/Skinchange/releases/latest) and install it.
2. Open **Settings → Navigators**, tap a navigator and choose the **iGO folder** — the one that holds `sys.txt`, `save` and `ux`. You can also choose the **Navigator package** and set a name there.
   On head units without the system folder picker (Android 10 and older) the app asks for storage access and lists the iGO folders it found; you can also type the path, for example `/storage/sdcard1/iGO`. Whether the device has the picker is shown in the navigator settings under **“System folder picker”**.
3. If you have several iGO builds, add the others: **Settings → Navigators → Add navigator**.
4. If needed, turn on:
   - **“Close the app after switching”**;
   - **“Launch iGO after switching”** — opens the app of the navigator whose skin was switched.
5. On the main screen, pick the navigator (if there are several) and tap the skin you want.

Switch skins while iGO is closed: the navigator reads the skin when it starts.

## Building

You need JDK 17 and the Android SDK (platform 35).

```bash
./gradlew assembleDebug
```

```bash
./gradlew testDebugUnitTest lintDebug
```

The APK appears in `app/build/outputs/apk/debug/`. For a release build, set your own signing config in `app/build.gradle.kts`.

## What's new in 2.2.3

- **More reliable rollback on failure:** if one undo step fails, the others are still made, so everything that can be restored is. A folder is never renamed to a name that is already taken.

## What's new in 2.2.2

- **Fixed a crash when choosing the iGO folder** on head units without the system folder picker.
- **Choosing the folder without the system picker:** on Android 10 and older — a list of the iGO folders found (internal storage, memory cards, USB drives) or a typed path. On Android 11 and newer the app explains why no folder can be chosen.
- **“System folder picker” in the navigator settings,** right below the iGO folder.
- **New help section** “Head units without a folder picker”.

## What's new in 2.2.1

- **Navigator icons:** the navigator buttons on the main screen and the “Navigator” row show the icon of the chosen iGO app.

## What's new in 2.2

- **New interface** in Material 3 style: a coloured background per skin, pill buttons, a Details card, a landscape layout.
- **Animations** and switching progress on the button; they can be turned off in the settings.
- **Several iGO navigators** in one app. The 2.1 settings (folder and package) become the first navigator automatically.
- **Help** about the features and setup.

## What's new in 2.1

- **2 to 4 skins** instead of three fixed ones; folders and markers are numbered: `save_2`, `skin_2` and so on.
- **The number and names of the buttons** are set in the `[skin_changer]` section of `sys.txt`.
- **The old scheme** with `default_skin`, `pongo_skin`, `alt_skin` and the `ux_pongo`/`ux_alt` folders is no longer supported: rename the folders and markers to the new scheme.

## What's new in 2.0

Version 2.0 is rewritten in Kotlin for modern Android:

- **Access to the iGO folder:** through the system folder picker, so everything works on Android 10+ too.
- **Reliability:** a skin switch is rolled back on failure and never overwrites existing folders.
- **Fixed** crashes when no path is set or `save.ch` is not found.

Version 2.0 is signed with a different key than 1.x, so it cannot be installed over it: uninstall 1.x and install 2.0.

## License

[MIT](LICENSE)
