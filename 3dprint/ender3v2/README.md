# Creality Ender-3 V2

Personal printer configuration and firmware maintenance reference.

## Hardware

| Component | Specification |
|---|---|
| Printer | Creality Ender-3 V2 |
| Mainboard | Creality V4.2.2 (`BOARD_CREALITY_V422`) |
| MCU | STMicroelectronics STM32F103RCT6, ARM Cortex-M3, 72 MHz |
| MCU memory | 256 KiB flash, 48 KiB RAM |
| Display | DWIN, DMT48270C043_04WNZ11, 480 × 272 |
| Display UI | `DWIN_CREALITY_LCD` |
| Extruders | 1, 1.75 mm filament |
| Leveling | Manual, mechanical X/Y/Z endstops |
| Physical bed | 235 × 235 mm |
| Firmware build volume | 220 × 220 × 250 mm |
| Host | OctoPrint (tollerasp3m), USB serial, 115200 baud |
| Slicer | Cura |
| Driver configuration | TMC2208_STANDALONE on X/Y/Z/E0; actual driver chips not independently identified |
| Temperature sensors | Marlin type 1, hotend and bed |

## Firmware history

| | Previous | Current |
|---|---|---|
| Firmware | Creality V1.0.7 | Upstream Marlin 2.1.3 |
| Build timestamp | 2022-08-15 09:25:44 | 2026-11-26 21:38:24 |
| Installation and validation | Previously working | 2026-11-27–28 |
| Host Action Commands / Prompt Support / Emergency Parser | Disabled | Enabled |
| Long filename capability | Enabled | Disabled |

Upstream: https://github.com/MarlinFirmware/Marlin (tag `2.1.3`, commit `1f3bcf2`).

Example configurations: https://github.com/MarlinFirmware/Configurations (branch `release-2.1.3`; exact commit was not recorded).

Example directory: `config/examples/Creality/Ender-3 V2/CrealityV422/CrealityUI/`.

Build environment: `STM32F103RC_creality`; PlatformIO Core 6.2.0.

Original local build branch: `ender3v2-2.1.3`; final commit `ab232a9`.

Final artifact: `firmware-20261126-213847.bin` (reported as 133K by `ls -lh`). ELF size: text 136032, data 452, bss 11828 bytes. Estimated flash payload 136484 bytes; static RAM 12280 bytes.

The repository stores the two customized headers under `marlin/2.1.3/`, not a fork of Marlin. The original local build commit is a historical reference, not a commit guaranteed to exist in this repository.

## Changes from the official Ender-3 V2 example

| File | Setting | Example | Custom |
|---|---|---|---|
| platformio.ini | default_envs | mega2560 | STM32F103RC_creality |
| Configuration_adv.h | EMERGENCY_PARSER | disabled | enabled |
| Configuration.h | HEATER_0_MAXTEMP | 275 | 260 |
| Configuration.h | DEFAULT_KP | 28.72 | 25.80 |
| Configuration.h | DEFAULT_KI | 2.62 | 2.50 |
| Configuration.h | DEFAULT_KD | 78.81 | 66.64 |
| Configuration.h | DEFAULT_BED_KP | 462.10 | 198.96 |
| Configuration.h | DEFAULT_BED_KI | 85.47 | 38.80 |
| Configuration.h | DEFAULT_BED_KD | 624.59 | 680.25 |
| Configuration.h | DEFAULT_MAX_FEEDRATE | {500,500,5,25} | {300,300,5,25} |
| Configuration.h | DEFAULT_XJERK | 10.0 | 5.0 |
| Configuration.h | DEFAULT_YJERK | 10.0 | 5.0 |

Reasons: preserve known working PID parameters and motion limits; enable emergency command processing; limit temperatures for the original-style PTFE-lined hotend. With HOTEND_OVERSHOOT=15, the configured maximum target is 245 °C; this is not a recommendation to run PTFE continuously at that temperature.

The official example already enabled `HOST_ACTION_COMMANDS`, `HOST_PROMPT_SUPPORT`, `HOST_STATUS_NOTIFICATIONS`, EEPROM, SD support, DWIN Creality UI, and hotend/bed thermal protection. Keep these enabled. `POWER_LOSS_RECOVERY` is available but defaults to false. No probe or runout sensor is configured.

The PLA preheat preset was changed **at runtime in EEPROM**, not in the headers: `M145 S0 H200 B60 F255`, followed by `M500`.

## Verified runtime settings (M503)

| Setting | Value |
|---|---|
| M92 steps/mm X/Y/Z/E | 80 / 80 / 400 / 93 |
| M203 max feedrate (mm/s) | 300 / 300 / 5 / 25 |
| M201 max acceleration (mm/s²) | 500 / 500 / 100 / 1000 |
| M204 print/retract/travel acceleration | 500 / 500 / 1000 |
| M205 classic jerk X/Y/Z/E (mm/s) | 5 / 5 / 0.30 / 5 |
| M205 minimum segment time | 20000 µs |
| M205 minimum feed/travel speed | 0 / 0 |
| M206 home offsets | 0 / 0 / 0 |
| M301 hotend PID P/I/D | 25.80 / 2.50 / 66.64 |
| M304 bed PID P/I/D | 198.96 / 38.80 / 680.25 |
| M145 S0 PLA | H200 B60 F255 |
| M145 S1 second preset | H240 B70 F255 |
| M200 volumetric extrusion | Disabled, D1.75 |
| M256 LCD brightness | 250 |
| M413 power-loss recovery | Off |

Compared with V1.0.7, X/Y maximum acceleration decreased from 1000 to 500, retract acceleration from 800 to 500, and power-loss recovery is now disabled. The second preheat preset bed temperature changed from 100 to 70 °C. These are retained upstream defaults, not custom header edits.

## Rebuild the current version

Use Git and PlatformIO Core (VS Code extension or CLI). Run from the `ender3v2` directory, using a temporary workspace outside this repository:

```bash
CONFIG_DIR="$PWD/marlin/2.1.3"
WORK_DIR="$(mktemp -d)"
git clone --branch 2.1.3 --depth 1 https://github.com/MarlinFirmware/Marlin.git "$WORK_DIR/Marlin"
cp "$CONFIG_DIR/Configuration.h" "$CONFIG_DIR/Configuration_adv.h" "$WORK_DIR/Marlin/Marlin/"
cd "$WORK_DIR/Marlin"
pio run -e STM32F103RC_creality
pio run -e STM32F103RC_creality -t size
ls -lht .pio/build/STM32F103RC_creality/*.bin
```

The explicit `-e` argument replaces the local edit to `platformio.ini`. Preserve the generated binary outside `.pio` before cleaning or rebuilding. This recreates the configuration, but byte-identical builds are not guaranteed: toolchain/dependency versions and build timestamps can differ.

## Upgrade to a new Marlin release

1. Save current `M115` and `M503` output, the working firmware binary, and matching DWIN resources for rollback.
2. Select a stable Marlin tag and its matching Configurations release branch. Record exact commits for both repositories.
3. Clone both upstream repositories. Copy the new official Ender-3 V2 V4.2.2 CrealityUI example into Marlin's inner `Marlin/` directory.
4. Review the change table above and migrate each relevant customization. Do not copy old headers wholesale into a different Marlin release. Check for renamed options and changed defaults.
5. Verify the MCU environment, board, UI, thermal protection, temperature limits, endstops, driver configuration, serial settings and motion limits. Build and check flash/RAM usage.
6. Save the two new headers in a new version directory, update this README, and preserve the firmware artifact and upstream version references.
7. Flash and validate as described below.

## Flash the mainboard

Use a compatible FAT32 microSD card (small card preferred). Place only one firmware `.bin` in the root, with a filename not previously used for flashing. With printer powered off and USB disconnected, insert the card into the mainboard slot. Power on, let the update complete without interruption, power off, remove the card and restart. Reconnect OctoPrint and run `M115`.

Expected capabilities: `EMERGENCY_PARSER:1`, `HOST_ACTION_COMMANDS:1`, `PROMPT_SUPPORT:1`, `THERMAL_PROTECTION:1`, `EEPROM:1`, `SDCARD:1`.

## EEPROM initialization

With no print active, inspect `M503` first. Once any necessary previous settings have been recorded:

```gcode
M502
M145 S0 H200 B60 F255
M503
M500
```

Check values before saving. Restart and verify with `M503` again. `M502` resets runtime settings to compiled defaults; it does not preserve prior calibration overrides automatically. Do not execute the `M104` auto-temperature report line from M503 as part of a blind restore.

## DWIN display update

The mainboard update initially produced missing icons and clipped labels. The matching Marlin display resource archive was used:

`Configurations/config/examples/Creality/Ender-3 V2/LCD Files/DWIN_SET.tar.gz`

Extract it and copy the complete `DWIN_SET` folder to the root of a FAT32 microSD card with 4096-byte clusters. The Marlin source (`Marlin/src/lcd/dwin/common/dwin_set.h`) references icon set `7.ICO`; the package contains `3.ICO`, `4.ICO` and `7.ICO`.

Power off and disconnect USB. Open the display rear cover and insert the card in the **display's own slot**, not the mainboard slot. Power on. A successful observed update showed blue, then orange. Power off, remove the card and restart. All icons were restored.

A previous attempt using the 8 GB card did not restore icons. The successful attempt used a different 1 GB card with verified 4096-byte clusters. The exact cause of the original failure was not isolated.

### macOS SD card formatting

Back up the card first. These commands erase the selected partition. Identify the correct external disk and substitute its identifiers; never assume disk2 is still the card.

```bash
diskutil list
diskutil unmountDisk /dev/disk2
sudo newfs_msdos -F 32 -c 8 -v FIRMWARE /dev/rdisk2s1
diskutil mount /dev/disk2s1
sudo dd if=/dev/rdisk2s1 bs=512 count=1 2>/dev/null | hexdump -C | head -n 4
```

For a 512-byte-sector card, boot sector offsets 0x0B–0x0C should contain `00 02` and 0x0D should contain `08`: 512 bytes × 8 sectors = 4096 bytes per cluster. `diskutil info` reported 512 even when the boot sector proved 4096. Formatting a partition preserves the existing partition scheme; check MBR separately if needed.

```bash
cp -R /tmp/DWIN_SET /Volumes/FIRMWARE/
dot_clean -m /Volumes/FIRMWARE/DWIN_SET
ls -la /Volumes/FIRMWARE/DWIN_SET
diskutil eject /dev/disk2
```

## Validation checklist

Completed on 2026-11-28 (unless otherwise noted):

- [x] Mainboard boots; M115 reports Marlin 2.1.3 and expected host capabilities.
- [x] DWIN graphics and menus work.
- [x] EEPROM settings persist after restart.
- [x] M105 reports plausible ambient temperatures (hotend ~22.5 °C, bed ~22.2 °C).
- [x] M119: each mechanical endstop reports TRIGGERED when pressed and open when released.
- [x] G28 X, G28 Y, G28 Z and full G28 work correctly.
- [x] M140 S60 and M104 S200: stable bed/hotend temperatures; initial hotend overshoot approximately 4–5 °C.
- [x] Manual bed leveling validated with a print started from the display/SD card.
- [x] OctoPrint received `//action:notification Bed Heating...` and an interactive `M0 Stop` / Continue dialog.
- [x] Calibration cube printed successfully through OctoPrint.
- [ ] Dedicated emergency-stop, display-initiated pause and cancellation tests (not performed).

For future upgrades, validate sensors and endstops before moving or heating. Test homing under supervision, then heating and a small centered print. Turn heaters off after tests (`M104 S0`, `M140 S0`).

## Rollback

Original Creality package downloaded from https://www.creality.com/pages/download-ender-3-v2:
`Ender-3 V2_HW_V4.2.2_SW_V1.0.7_202200811`.

The top-level mainboard `.bin` was shown as 171 KB. It is the rollback candidate; its exact MCU compatibility and binary identity with the original installed firmware were not independently verified. Do not use the unrelated display `Firmware.bin` as mainboard firmware.

If needed, flash the verified compatible previous binary using a new filename and the same SD procedure. Restore the matching original DWIN_SET if the display graphics are incompatible with the older mainboard firmware. Reinitialize EEPROM as appropriate, restore saved settings, and repeat validation. Rollback itself was not tested.

## Deferred calibration work

- Determine safe usable XY area (220 × 220 vs 235 × 235 mm). Cura and OctoPrint remain configured at 235 × 235 mm, while firmware is 220 × 220 mm. Avoid files exceeding firmware limits until resolved.
- Optional PID autotuning and motion/print-quality optimization, separately from firmware maintenance.
- Review long filename support if SD printing requires it.
