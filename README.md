<div align="center">

# Galaxy on Fire 2 FULL HD — Android 32-bit

**Galaxy on Fire 2 FHD for Android devices that run 32-bit apps.**

[![Discord](https://dcbadge.limes.pink/api/server/N4F4aMQ6XP?style=flat)](https://discord.com/invite/N4F4aMQ6XP)
[![X (Twitter)](https://img.shields.io/twitter/follow/KiritoJPK?style=flat&logo=x)](https://twitter.com/KiritoJPK)
[![Downloads](https://img.shields.io/github/downloads/KiritoJPK/GOF2-FHD-Android/total)](https://github.com/KiritoJPK/GOF2-FHD-Android/releases)
[![Release](https://img.shields.io/github/release/KiritoJPK/GOF2-FHD-Android)](https://github.com/KiritoJPK/GOF2-FHD-Android/releases/latest)
[![4PDA](https://img.shields.io/badge/-4PDA_GOF2-0854C1)](https://4pda.to/forum/index.php?showtopic=483666)

**[⬇ Download the latest release](https://github.com/KiritoJPK/GOF2-FHD-Android/releases/latest)**

If you liked the project and would like to help me keep it going with a donation, I would be very grateful. [![Ko-fi](https://img.shields.io/badge/Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/kiritojpk) or [![Wise](https://img.shields.io/badge/Wise-222222?logo=wise&logoColor=9FE870)](https://wise.com/pay/me/jailsonr127)

</div>

## About

Galaxy on Fire 2 FHD for Android is a fan-made retexturing and enhancement project. It uses the original assets from the macOS, Windows and iPhone versions to bring the Android game closer to them, with interface changes and no FPS limit.

This version runs the original 32-bit game directly, with no emulation. A small extra library, `libgof2mods.so`, is loaded next to the game and applies the fixes and additions of the [64-bit project](https://github.com/KiritoJPK/GOF2-FHD-Android-64-bit) when the game starts. Many recent phones can no longer run 32-bit apps; on those, use the 64-bit version.

## Features

### Graphics
- Full HD textures from the PC and Mac versions
- Bloom and Motion blur options, as on iOS
- PC shader effects, hangars and bars without the reflection of the system's sky, and no more lines on buttons and dialogue windows
- A larger flight HUD
- Hangar robots and Vossk bar robots from the first version of the game

### Controls
- **Gamepad:** steering, weapons, boost, docking and the HUD buttons in flight, with an on-screen cursor in the menus
- **Keyboard and mouse:** the macOS key layout, strafing with A/D, mouse steering in flight, and the mouse wheel in menus and in the hangar
- Better accelerometer and smoother star map dragging
- Dragging the joystick off the edge of the screen no longer makes the ship spin out of control

### Gameplay
- **Supernova Challenge**, the iOS score mode
- **Easy and Hard difficulty** restored
- Game over screen, skip button in the prologue, and the About page moved to Options
- Credit store removed; credit purchases give nothing
- Screenshots saved to the gallery and to `GOF2/pictures`

### Performance and audio
- The original game code runs directly on the processor
- Game time aligned to the screen for smoother motion
- The audio plays straight from the OBB or the APK, with no extraction

### Settings menu
The menu that opens before the game lets you choose:
- **Frame rate:** 30 FPS, 60 FPS or VSync
- **Economy:** Default, Android or Custom (see below)
- **Screen scale:** the render resolution, from 50% to 150%

## Requirements

- A device with an **ARM** processor that can run **32-bit apps** (armeabi-v7a)
- **Android 4.4** or newer

## Installation

The game data can be inside the APK or in a separate OBB file.

- **APK with the data:** just install the APK.
- **APK + OBB:** install the APK, then copy the `main.*.obb` file to
  `Android/obb/net.fishlabs.gof2hdallandroid2012/`

When the game audio inside the OBB is compressed, the first start extracts it once while a message says *"Extracting the game audio, please wait"*. Later starts skip this step.

## Economy

The game includes two types of economy:

- **Default economy:** the prices of the macOS, Windows and iPhone versions.
- **Android economy:** much higher costs for some equipment and for the resources needed by blueprints.

There is also a **Custom** option for modders: any `.bin` file placed in `GOF2/mods/bin` (in the root of the device storage) replaces the game's own file. Files that are not there come from the default economy. Custom needs the "All files access" permission, which the menu asks for.

> [!WARNING]
> Only load saves made with the economy that is currently selected. A save from another economy will be full of bugs.

## Building

`libgof2mods.so` builds on Windows with `gof2mods32/build_armv7.bat`. It needs the Android SDK with **NDK 27.2.12479018** and **CMake 3.22.1**.

The script copies the library to `GOF2FHD_2.0.16_32bits/lib/armeabi-v7a`, the apktool project of the game. The game libraries are not included: copy `libgof2hdaa.so`, `libfmodex.so` and `libfmodevent.so` from the game APK to the same folder, then build the APK with apktool.

To put the game data inside the APK, copy the `47947_GOF2CONTENT_ETC` folder to `GOF2FHD_2.0.16_32bits/unknown/` and run `make_unknownfiles.bat` before building, so the audio is stored without compression.

Every change on top of the original game can be turned on or off in `gof2mods32/src/bridge_features.h`, and `CHANGELOG.md` describes each one.

## Reporting bugs

Found a bug? Open an [issue](https://github.com/KiritoJPK/GOF2-FHD-Android/issues/new) or tell us on [Discord](https://discord.com/invite/N4F4aMQ6XP). Please check the [open issues](https://github.com/KiritoJPK/GOF2-FHD-Android/issues) first, in case it was already reported.

To help us fix it, include:

- **Device** model and **Android version**
- **Game version** (the release you installed) and whether you use the APK alone or APK + OBB
- **What happened** and **what you expected**
- **Where** it happened (station, system, mission or menu) and the **steps** to make it happen again
- Whether it happens **every time** or only sometimes
- A **screenshot or video**, if you can

If the game crashes or freezes, also say what you were doing right before it.

## Screenshots

![Screenshot](https://github.com/user-attachments/assets/a5b8a78d-f85f-4caf-82ef-aee520710c75)
![Screenshot](https://github.com/user-attachments/assets/a2a45302-811d-4f49-88f1-85f0400afca1)

## Credits

- Many of the included modifications came from 4PDA community projects created by **Dhаmpir, atang, Droid378, leningroz, Ворон, Ravenstal, meng00701, Bibifire, Pb-207** and **KrYcHokE**. Thank you!

---

<sub>This is a non-commercial fan project and is not affiliated with FISHLABS or Deep Silver. Galaxy on Fire 2 and its assets belong to their respective owners.</sub>
