# MMBasic App Launcher

**Version 0.45** — a graphical application launcher for the Colour Maximite 2, Pico Computer 3, PicoMite HDMI/USB and PicoCalc, written entirely in MMBasic.

MMBasic 8.00 brings a growing collection of loadable applications to the Colour Maximite 2 and PicoMite platforms, including classic computer emulators, games, programming environments and utilities. Instead of entering application paths, changing directories and typing launch commands manually, simply select an app, read its basic instructions and press Enter to launch it.

![MMBasic App Launcher v0.45](screenshots/launcher_v0.45.jpg)

## What's new since v0.33

- Dedicated compact user interface for the PicoCalc's 320 x 320 display, with automatic platform detection and a separate application information screen.
- The launcher itself also runs on a PicoCalc without PSRAM; applications requiring PSRAM are disabled rather than causing the launcher to exit.
- Integrated **Mystify Screensaver**, with automatic and manual activation, configurable animation settings and no PSRAM requirement.
- Persistent application start arguments and screen saver settings, saved to the SD card.
- Optional ZX81 / ZX80 and Nintendo Game Boy / Game Boy Color emulator entries for both application catalogues.
- Updated CMM2 catalogue for MMBasic 8.00.00RC7, including Atari ST, Text-to-Speech and Amiga IPF disk-image information.
- Optional CMM2 Welcome Software entry when the corresponding package is installed.

## Features

- One MMBasic program with automatic platform detection and platform-specific application catalogues.
- Keyboard-controlled graphical menu at 800 x 600 pixels on the CMM2, 640 x 480 pixels on PC3 and PicoMite HDMI/USB, and 320 x 320 pixels on the PicoCalc.
- Up to **45 menu entries on CMM2** and **33 on PicoMite**, including the MMBasic console and Mystify. The actual count depends on optional packages present on the SD card.
- Application descriptions, requirements, keyboard controls, resource checks and exit instructions.
- Automatic working-directory changes before starting applications.
- Editable, persistent start arguments, with examples where available.
- Wrap-around navigation, live date and time, and memory diagnostics.
- Optimised allocation of the application catalogue in PSRAM on supported PicoMite hardware, plus a special memory-saving launch procedure for CP/M.
- Automatic restoration of the launcher display and menu selection when an app returns normally.
- Optional automatic startup on power-up or reset on the CMM2.
- Direct access to the MMBasic command prompt.

## Supported platforms

| Platform | Firmware / catalogue target | SD card | Launcher resolution | Status |
| --- | --- | --- | --- | --- |
| Colour Maximite 2 G2V2 | MMBasic 8.00.00RC7 or later | A: | 800 x 600 | Tested platform |
| Colour Maximite 2 G1 / G3 | MMBasic 8.00.00RC7 or later | A: | 800 x 600 | Supported by design; not yet verified |
| Pico Computer 3 (PC3) | PicoMite 8.00.00RC7 or later | B: | 640 x 480 | Tested platform |
| PicoMite HDMI/USB (RP2350B) | PicoMite 8.00.00RC7 or later | B: | 640 x 480 | Tested platform |
| PicoMite HDMI/USB WEB | PicoMite 8.00.00RC7 or later | B: | 640 x 480 | Recognised; not yet verified |
| PicoCalc | PicoMite 8.00.00RC9 or later | B: | 320 x 320 | Launcher and Mystify tested on RP2350A without PSRAM; native app tests with PSRAM pending |

The CMM2 generation is configured manually in the BASIC source:

```basic
CONST GENERATION = 2
```

Set this to 1, 2 or 3 for the corresponding CMM2 hardware. Other platform detection is automatic.

For the PicoCalc, the launcher also reads the board name set with `OPTION PLATFORM`, using `MM.INFO$(PLATFORM)`. This allows it to recognise a PicoCalc whose firmware reports a generic device name such as `PicoMite RP2350A`.

The source includes a manual override for troubleshooting. Normally leave it at 0:

| PLATFORM_OVERRIDE | Platform |
| --- | --- |
| 0 | Automatic detection (default) |
| 1 | CMM2 |
| 2 | PC3 / PicoMite HDMI/USB |
| 3 | PicoCalc |

PicoMite VGA/PS2 and other firmware variants are not supported by this release.

## Requirements

- MMBasic 8.00 firmware for the particular hardware and a matching native application collection.
- An SD card with the original application directory structure, a keyboard and configured display.
- Working, enabled PSRAM on PC3 and the supported PicoMite HDMI/USB variants. On PicoCalc, PSRAM is required for native apps, but not for the launcher or Mystify.
- Audio and network configuration where required by the selected app.

Firmware and application downloads:

- [Peter Mather's CMM2 releases](https://github.com/UKTailwind/CMM2V1.5/releases)
- [Peter Mather's PicoMite releases](https://github.com/UKTailwind/PicoMite/releases)

Use the matching CMM2 or PicoMite programs ZIP and consult its original `README.txt`, `GETTING_STARTED.txt` and App User Guide. The catalogue targets RC7 and later, with newer firmware and application builds required for some optional emulators. In particular, Game Boy on PicoMite requires RC9 or later.

**Important:** The launcher is portable BASIC code, but the native `.app` binaries are platform-specific. CMM2 and PicoMite app collections are not interchangeable. The firmware and app collections are not included in this repository.

### PSRAM and PicoCalc

To check whether the PicoMite firmware has recognised the module's PSRAM, enter:

```basic
PRINT MM.INFO(PSRAM SIZE)
MEMORY
```

On a PicoCalc without enabled PSRAM, the launcher displays **No PSRAM** in the header. The MMBasic Console and Mystify remain available; native apps and their dependent BASIC utilities cannot be launched. After installing a compatible PSRAM-equipped processor module, configure the correct PSRAM chip-select pin for that module in MMBasic.

The dedicated PicoCalc interface does not change the LCD configuration. Applications that require a 640-pixel-wide display cannot run on its internal 320 x 320 panel. The current launcher blocks BBC Micro, CP/M, TRS-80 and Maximite Orchestra for this reason. Apple II, ScummVM and the Neural Network examples are also conservatively disabled until their compatibility has been verified.

The catalogue provides PicoCalc-specific keyboard instructions for ZX81 and Game Boy. Tests with native apps on PSRAM-equipped PicoCalc hardware are still pending.

### WiFi support

cURL, Internet Radio and the ROM Download Manager require a WiFi-capable PicoMite firmware and an appropriate network configuration. They are marked incompatible on HDMI/USB firmware without WiFi and on the current non-WEB PicoCalc variant. WiFi-capable systems still need their network configured before using these applications.

## Installation

1. Extract the application collection for your platform directly into the root of the SD card, preserving its original directory structure.
2. Copy the launcher to the SD card root as `AppLauncher.bas`.
3. At the MMBasic command prompt, enter the appropriate command.

**Colour Maximite 2:**

```basic
RUN "A:/AppLauncher.bas"
```

**Pico Computer 3 / PicoMite HDMI/USB / PicoCalc:**

```basic
RUN "B:/AppLauncher.bas"
```

The launcher selects the appropriate catalogue and display layout. It does not change persistent MMBasic firmware options.

When updating from an earlier launcher version, replace only the launcher BASIC file. Keep the application directories, ROMs and saved configuration files on the SD card.

### Optional: automatic startup on the CMM2

Copy the supplied `AUTORUN.BAS` file to the root of the **CMM2** SD card. It contains:

```basic
RUN "A:/AppLauncher.bas"
```

Enable automatic startup at the command prompt:

```basic
OPTION AUTORUN ON
```

Reset or power-cycle the CMM2 to start the launcher automatically.

To disable automatic startup:

```basic
OPTION AUTORUN OFF
```

Back up any existing AUTORUN.BAS file before replacing it. The supplied autostart file is intended for the CMM2; these automatic startup instructions have not been verified on PicoMite platforms.

## Keyboard controls

| Key | Action |
| --- | --- |
| Up / Down | Select an application; wrap around at the beginning or end |
| Page Up / Page Down | Navigate one page at a time |
| Left / Right | Page navigation on PicoCalc |
| Home / End | First / last menu entry |
| Enter | Launch the selected application or start Mystify |
| F1 | Show full application information |
| F2 | Edit start arguments, or open Mystify settings when selected |
| F5 | Refresh the display and selected app's file checks |
| F6 | Show memory diagnostics |
| M | Show memory diagnostics on PicoCalc |
| Esc / F10 | Exit to the MMBasic command prompt |

On PicoCalc, the compact menu shows the selected application's status below the list. F1 opens a two-page information screen; use Left / Right to switch pages and Esc or Enter to return.

### Start arguments and persistent settings

F2 opens the argument editor for the selected loadable application. F3 copies the example, F4 clears the input, Backspace deletes a character, Enter saves the arguments to the SD card, and Esc cancels the changes.

For command-line utilities that require arguments, Enter first opens the argument editor when none have been supplied. After saving, press Enter again in the main menu to launch the utility.

The arguments are saved by executable path rather than menu position, so inserting or removing optional menu entries does not associate an argument with the wrong application.

| Platform | Configuration file |
| --- | --- |
| CMM2 | `A:/AppLauncher_CMM2.ini` |
| PC3 / PicoMite HDMI/USB / PicoCalc | `B:/AppLauncher_Pico.ini` |

Mystify settings are stored alongside the app arguments in the same configuration file. The launcher writes a temporary snapshot and retains a backup (`.bak`) of the previous configuration. The settings are restored when the launcher starts again.

If the same SD card is used on different supported PicoMite platforms, they share the PicoMite configuration file. Individual native apps may nevertheless require different arguments on different hardware.

### Mystify Screensaver

The classic polygon animation is based on the Mystify example from chapter 26 of Manfred Becker's MMBasic tutorial, *Mein erstes MMBasic Programm*.

Mystify is integrated into the launcher and appears directly below **MMBasic Console** on every supported platform. No separate program or additional data files are needed.

- The screen saver starts automatically after three minutes without keyboard activity in the main menu.
- Select Mystify Screensaver and press Enter to start it immediately.
- Press any ordinary key to return to the menu. The wake-up key is consumed, so it does not also launch an application or change the selection. MMBasic's system break and reset shortcuts retain their normal behaviour.
- The idle timer starts again after returning to the menu. The screen saver does not interrupt a running application or an open configuration dialog.
- The animation uses the existing display mode and local variables that are released when the screen saver ends. It does not require PSRAM.

Press F2 with the Mystify entry selected to configure the following parameters:

| Setting | Default | Range |
| --- | --- | --- |
| Start after | 3 minutes | 0–30 minutes (0 = automatic start off) |
| Figures | 2 | 1–4 |
| Trail | 5 | 1–10 |
| Speed | 10 | 1–20 |
| Frame delay | 50 ms | 10–150 ms (10 ms steps) |
| Background | Black | Black, dark blue or dark grey |

Use Up / Down to select a setting and Left / Right to change its value. F3 restores the defaults, Enter saves to the SD card, and Esc cancels.

## Applications

The right-hand information panel (or the F1 information screen on PicoCalc) shows the documented requirements, controls and exit procedure for each app. Yellow entries indicate platform limitations; the resource status also reports missing executables, ROMs or other selected files.

### Returning from an application

Many native applications return to the launcher when their own exit shortcut is used. For example, in the C64 emulator, Ctrl+Alt+Del resets the emulated computer, whereas Ctrl+Alt+End returns to the launcher. Different applications may use different procedures.

The MMBasic Console entry, Esc and F10 leave the launcher. Run it again from the command prompt, or reset the CMM2 if automatic startup is enabled.

### Optional application packages

The following entries appear only if the corresponding executable exists on the SD card, with its supporting files in the original folder:

- **CMM2 Welcome Software:** `A:/cmm2-welcome-1.0.3/welcome.bas` (CMM2 only). Starts as a separate BASIC program; run AppLauncher again after leaving it.
- **ZX81 / ZX80:** `zx81/zx81.app`. Keep the ROM headers and configuration file supplied with the package. F2 can be used to enter a `.p` program filename or the `-zx80` argument.
- **Nintendo Game Boy / Game Boy Color:** `gameboy/gameboy.app`. Requires the matching app build; on PicoMite, use RC9 or later and enabled PSRAM.

The updated CMM2 Amiga 500 emulator supports both ADF and IPF disk images. It still requires your own Kickstart 1.3 ROM. IPF images are read-only; use ADF if the game needs to write to the disk.

### CP/M on PC3 and PicoMite HDMI/USB

CP/M requires a contiguous block of 89 KB of SRAM. To free this memory, the launcher clears its variables before starting CP/M without arguments and restarts the launcher after CP/M exits. Press any key when prompted to return to the menu.

Unlike an ordinary app return, this resets the menu selection, but saved arguments and screen saver settings are reloaded from the SD card. Starting CP/M with additional arguments uses the normal launch procedure and may still fail if there is not enough contiguous SRAM. CP/M is not available on the current PicoCalc layout.

### ROMs and additional files

The launcher checks the presence of selected resource files, not their contents, integrity or licence status. Missing optional ROMs are warnings and do not necessarily prevent an app from running.

The ROM Download Manager entry starts the `roms.bas` utility supplied with the appropriate official application collection. It requires the corresponding network configuration and utilities. Use ROMs and game data only where you have permission to do so. As this is a separate BASIC program, run the launcher again when finished.

## Current status

Version 0.45 extends the original CMM2 App Launcher with persistent settings, the newer application catalogue, a dedicated PicoCalc interface and the integrated Mystify screen saver.

Previous launcher releases have been successfully tested on the CMM2 G2V2, Pico Computer 3 and PicoMite HDMI/USB (RP2350B). Extensive testing on the PC3 included classic computer emulators, games, MicroPython, BASIC examples and the ROM Download Manager. The SRAM issue previously encountered when starting CP/M on the PC3 was resolved for the default launch without arguments.

The launcher and Mystify have also been successfully tested on a PicoCalc with RP2350A and no PSRAM. A PSRAM-equipped PicoCalc will be tested separately with the native applications.

Not all applications, argument combinations, ROM checks, firmware revisions or hardware variants have been tested individually.

Bug reports and feedback are welcome. Please include the hardware and firmware variant, MMBasic firmware version, launcher version, app name (if relevant), and steps to reproduce the issue.

## Credits and license

MMBasic App Launcher by **Manfred Becker (ManiB)**.

Mystify is adapted from [Mein erstes MMBasic Programm](https://github.com/ManiBecker/MeinErstesMMBasicProgramm), chapter 26.

Thanks to Geoff Graham and Peter Mather for MMBasic and the Colour Maximite, and to Peter and all developers of the loadable applications. The app descriptions and controls are based on the documentation supplied with the CMM2 and PicoMite application collections and the subsequent emulator updates.

The launcher is provided under the MIT License (see [LICENSE](LICENSE)). It is an independent community project. The firmware, loadable apps, ROM manager, ROMs and game data are not included here and are subject to their own respective licenses.

Project updates: [Manfred's microcontroller blog](https://mikrocontroller.bplaced.net/wordpress/).
