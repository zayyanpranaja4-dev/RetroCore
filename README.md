# RetroCore

**Power Up the Past.**

RetroCore is an Android app for running classic DOS and early Windows, without root.

> **Status: alpha.** The DOSBox Pure engine is experimental.

## Features

- Virtual machine library with 19 DOS and Windows profiles
- DOSBox Pure engine with a touchpad-style mouse and on-screen keys
- ZIP, floppy, ISO and disk import
- Duplicate, export and import of machines
- Themes and multiple languages

## Not yet

QEMU, resolution settings, disk swapping and save states.

## Build

Open **Actions → Build APK → Run workflow**, then download the **RetroCore** artifact. The source is stored in `RetroCore-bagian1.zip` and is extracted by the workflow.

## Booting

- **DOS:** press Start, then *Go to Command Line*.
- **Windows 3.x (untested):** put all setup files into one ZIP, import it with *ZIP*, press Start and run `SETUP.EXE`.

No Windows or DOS files are included. Use media you legally own.

## Credits and license

Created by [Yanzz](https://github.com/zayyanpranaja4-dev), with help from Claude (Anthropic) since Alpha 1.

Emulation by [DOSBox Pure](https://github.com/schellingb/dosbox-pure), licensed under GPL-2.0.
