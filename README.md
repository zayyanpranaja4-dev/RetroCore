# RetroCore

**Old Machines, New Pocket.**

RetroCore is an Android app for running classic DOS and early Windows on your phone, without root.

> **Status: alpha (1.0.0-alpha.9.3).** The DOSBox Pure engine is experimental.

## Features

**Home**
- Each machine is a ringed planet, with its last screen wrapped around it in 3D
- Drag the planet in any direction, tap it for a 3D bounce, swipe beside it to switch machines
- Starfield background with drifting solar system planets
- Search, and animated action sheets for adding and managing machines

**Emulator**
- Landscape view with 4:3, Full and Pixel display modes
- Touchpad-style mouse: tap to click, two-finger tap for right click, long press to drag
- Arrow keys, Esc, Enter and the on-screen keyboard on movable toolbars
- Save and resume a running machine

**Machines and files**
- Windows version detected from the files (best guess), with a manual override
- Floppy images inside a ZIP are unpacked automatically
- An installed Windows boots automatically
- Duplicate, export and import machines (`.rcvm`)

**Personalisation**
- Auto, light and dark modes, color themes and multiple languages

## Supported files

| Format | Typical use |
|---|---|
| `.zip`, `.dosz` | DOS programs, Windows folders, setup files or floppy images |
| `.iso`, `.chd` | CD images |
| `.img`, `.ima` | Floppy images |
| `.vhd` | Hard disk images |
| `.exe` | Single DOS programs |

`.7z` is not supported; extract it first.

## Quick start

1. Tap **+** and choose **New machine**.
2. Tap **Add file** and pick your ZIP.
3. Tap **Start**.

To try DOS without any file, tap **+** and choose **Try DOS**.

## Known limitations

- The mouse does not work in Windows 1.x: the engine has no serial mouse
- Some Windows programs may show "Cannot run"
- Unpacking disk images resets that machine's saved changes
- No QEMU, Linux, Windows XP or disk swapping yet

## Requirements

Android 8.0 or newer, ARM64 only. The 3D planet needs Android 13 or newer.

## Building

The source is stored in `RetroCore-part1.zip` and extracted by the workflow.

1. Open **Actions → Build APK → Run workflow**.
2. Download the **RetroCore** artifact.

Signed updates use the `SIGNING_KEY` and `SIGNING_PASSWORD` repository secrets.

## Legal

No Windows or DOS files are included. Use media you legally own.

## Credits and license

Created by **Yanzz** ([GitHub](https://github.com/zayyanpranaja4-dev), [TikTok](https://www.tiktok.com/@yanxz221)), with help from Claude (Anthropic) since Alpha 1.

Emulation by [DOSBox Pure](https://github.com/schellingb/dosbox-pure), licensed under GPL-2.0.
