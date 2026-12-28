# RetroCore

**Old Machines, New Pocket.**

RetroCore is an Android app for running classic DOS and early Windows, without root.

> **Status: alpha (1.0.0-alpha.9.2).** The DOSBox Pure engine is experimental.

## Features

- Orbit home: each machine is a ringed planet, with its last screen wrapped around it in 3D
- Installed Windows in a ZIP boots automatically
- Movable emulator toolbars
- Save and resume a running machine
- Disk images inside a ZIP are unpacked automatically
- Choose the system yourself when detection is wrong
- DOSBox Pure engine in landscape, with arrow keys and on-screen keyboard
- Touchpad-style mouse: tap to click, two-finger tap for right click, long press to drag
- Windows version detected from ZIP files (best guess)
- Display modes: 4:3, Full and Pixel
- Duplicate, export and import machines (`.rcvm`)
- Auto, light and dark modes, color themes and multiple languages

## Supported files

| Format | Typical use |
|---|---|
| `.zip`, `.dosz` | DOS programs, Windows folders or setup files |
| `.iso`, `.chd` | CD images |
| `.img`, `.ima` | Floppy images |
| `.vhd` | Hard disk images |
| `.exe` | Single DOS programs |

`.7z` is not supported; extract it first.

## Quick start

- **DOS:** create a machine, press **Start**, then choose *Go to Command Line*.
- **Windows:** add one ZIP containing an installed Windows folder (`WIN.COM`) or the setup files (`SETUP.EXE`). Extract `.img` disks before zipping.

## Known limitations

- The mouse does not work in Windows 1.x: the engine has no serial mouse
- Some Windows programs may show "Cannot run"
- No Linux, Windows XP or QEMU yet
- No disk swapping

## Requirements

Android 8.0 or newer, ARM64 devices only.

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
