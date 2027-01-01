# Changelog

## v0.45 — 2027-01-01

Feature release: PicoCalc support, persistent settings, new applications and an integrated screen saver. This release consolidates the changes introduced in development versions v0.34 through v0.45.

### Added

- Added dedicated PicoCalc support with a compact single-column menu for its 320 x 320 display, a two-page application information screen, Left/Right page navigation and M for memory diagnostics.
- Added support for running the launcher on a PicoCalc without PSRAM. Native applications and dependent BASIC utilities are disabled when PSRAM is unavailable; the MMBasic console and Mystify remain accessible.
- Integrated the Mystify screen saver, based on the animation example from chapter 26 of the MMBasic tutorial. It starts automatically after three minutes of inactivity in the main menu and returns to the previous menu selection on any ordinary key press.
- Added a Mystify menu entry for manual activation with Enter and configuration with F2. The idle timeout, number of figures, trail length, speed, frame delay and background colour are configurable. Automatic activation can also be disabled.
- Added persistent application start arguments and Mystify settings. Settings are saved to the platform-specific configuration files `A:/AppLauncher_CMM2.ini` and `B:/AppLauncher_Pico.ini`, with a backup of the previous configuration. Arguments are associated with executable paths rather than menu positions.
- Added an optional CMM2 Welcome Software entry for `cmm2-welcome-1.0.3/welcome.bas`.
- Added optional ZX81/ZX80 and Nintendo Game Boy/Game Boy Color emulator entries for CMM2 and PicoMite, including requirements, controls and start argument information. These entries appear when their executables are present. Game Boy on PicoMite requires RC9 or later and PSRAM.

### Changed

- Updated the CMM2 application catalogue for MMBasic 8.00.00RC7, including Atari ST, Text-to-Speech and updated Amiga ADF/IPF disk-image instructions.
- Moved the launcher version into the title bar and updated the firmware target displayed below it.
- Expanded the catalogues to up to 45 menu entries on CMM2 and 33 on PicoMite, depending on the installed optional packages.
- Added compatibility checks for the PicoCalc's display, PSRAM and WiFi capabilities. Applications requiring a 640-pixel-wide display are disabled; additional apps with unverified PicoCalc compatibility are conservatively disabled.
- Reload saved arguments and screen saver settings when restarting the launcher after the memory-saving CP/M launch procedure.

### Fixed

- Resolved the crash when launching the CMM2 Welcome Software by leaving the launcher before starting the separate BASIC program.
- Fixed PicoCalc platform detection when the firmware reports a generic device name such as `PicoMite RP2350A`, by also checking the configured platform name.
- Fixed an MMBasic variable-name error in the Mystify screen saver.

### Verified

- The CMM2 Welcome Software was successfully launched and exited after the revised launch procedure.
- Persistent application arguments were successfully tested.
- Successfully tested the launcher and integrated Mystify screen saver on a PicoCalc with RP2350A and no PSRAM.
- CMM2 G2V2, Pico Computer 3 and PicoMiteHDMIUSB (RP2350B) were verified with earlier launcher releases. Testing of native applications on a PSRAM-equipped PicoCalc is still pending.
- CMM2 G1, CMM2 G3 and PicoMiteHDMIUSBWEB remain unverified.

### Documentation

- Updated the README for v0.45, including platform and firmware requirements, PicoCalc limitations, persistent settings, Mystify configuration, new emulator entries and the current hardware test status.

## v0.33 — 2026-12-22

Cross-platform release: MMBasic App Launcher now supports the CMM2 and selected PicoMite platforms.

### Added

- Extended automatic platform detection to PicoMiteHDMIUSB (including RP2350B) and PicoMiteHDMIUSBWEB.
- Added platform-specific WiFi compatibility checks. cURL, Internet Radio and the ROM Download Manager are marked as unavailable on PicoMiteHDMIUSB without WiFi.
- Added a PSRAM availability check before allocating the application catalogue on PicoMite.

### Verified

- Successfully tested on Colour Maximite 2 G2V2, Pico Computer 3 (PC3) and PicoMiteHDMIUSB (RP2350B).
- CMM2 G1, CMM2 G3 and PicoMiteHDMIUSBWEB have not yet been tested.

### Documentation

- Renamed the project from CMM2 App Launcher to MMBasic App Launcher.
- Updated the README with platform-specific installation instructions, requirements, keyboard controls and compatibility information.

## v0.32 — 2026-12-22

Development build: menu improvements and CP/M memory fix.

- Added wrap-around navigation: Up on the first entry selects the last entry, and Down on the last entry selects the first.
- Added a live date and time display in the upper-right corner, updated while the menu is idle.
- Added a memory-saving launch procedure for CP/M on the PicoMite: release launcher variables to make room for the required contiguous 89 KB of SRAM before starting CP/M without arguments.
- Restart the launcher after leaving CP/M through this special launch procedure. The menu selection and stored arguments are reset; launching CP/M with arguments may still encounter memory limitations.
- Successful testing on the Pico Computer 3, including the default CP/M launch.

## v0.31 — 2026-12-22

Development build: PicoMite SRAM optimisation.

- Fixed a variable-name conflict between `platform` and `platform$` by renaming the string variable to `platform_name$`.
- Consolidated the application catalogue into one large string array to allow automatic allocation in PSRAM, reducing internal SRAM usage.
- Switch to MODE 1 before launching native PicoMite apps to free additional memory; restore the graphical menu mode after an app returns.
- Added F6 to display MMBasic memory diagnostics.
- Successfully launched numerous emulators, games, MicroPython and BASIC examples on the Pico Computer 3. The ROM Download Manager was also tested successfully.
- CP/M still required a larger contiguous SRAM block; addressed in v0.32.

## v0.30 — 2026-12-21

Development build: initial Pico Computer 3 support.

- Added automatic detection of the CMM2 and PicoMitePC3 firmware.
- Added a separate catalogue for the PicoMite 8.00.00RC7 application collection with 30 menu entries: 25 native applications, four BASIC programs and the MMBasic console.
- Retained the 39-entry CMM2 catalogue for the CMM2 8.00.00RC5 application collection.
- Adapted the graphical layout to 640 x 480 on the PicoMite, while preserving the 800 x 600 CMM2 layout.
- Added platform-specific SD card paths (A: on CMM2, B: on PicoMite), working-directory handling and RUN argument handling.
- Added F1 for full application information.
- Added BASIC examples for neural networks and SQL to the PicoMite catalogue.
- Initial hardware testing identified a variable-name conflict and insufficient internal SRAM for many PicoMite apps; addressed in subsequent development builds.

## v0.20 — 2026-12-20

First planned public development release.

- Expanded the information panel with descriptions, requirements, keyboard controls and exit instructions.
- Added selected ROM and resource file checks.
- Added the ROM Download Manager entry.
- Added optional start arguments and examples.
- Added Page Up/Down, Home/End, F2, F5 and F10 controls.
- Added hardware generation information and a configurable generation setting.
- Prepared the display mode for the web browser and restored the launcher display on return.
- Added optional automatic startup using AUTORUN.BAS.

## v0.10 — 2026-12-20

Initial working prototype.

- Graphical two-column menu with 37 loadable apps and the MMBasic console.
- Cursor-key navigation, launch with Enter and exit with Esc.
- Automatic working-directory changes and app file checks.
- Successfully tested C64 launch and return on a CMM2 G2V2.
