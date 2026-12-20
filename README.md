# OpenI6S 2.3.0.3

OpenI6S is an OpenTX-based firmware for the FlySky FS-i6S (touch screen, APM32F072VBT6). It adds ELRS/CRSF on the SWD clock pad with no resistor removal, glowing power-button LEDs, USB joystick and USB backup.

Not affiliated with FlySky. Flash at your own risk.

## What works

- Boot, touch UI, EEPROM model storage, sticks and switches, internal FlySky module binding
- ELRS/CRSF on the SWCLK pad (PA14, USART2); rear buttons and KEY2 stay usable
- Power-button LEDs glow (PD10/PD11); Hardware menu option "Thr centr" for a spring-centred left stick (off by default)
- USB joystick and USB mass-storage backup
- Update from the touch menu (Bootloader item) over DFU
- Flight modes (5 modes, per-mode trims, switch selectable); the active mode name shows on the main screen next to the clock
- "Save settings" in the main-screen pop-up (tap the centre of the main screen): writes your settings immediately
- INAV Lite telemetry screen (Tools menu, or as a telemetry screen type) for INAV flight controllers over CRSF/ELRS telemetry
- Timer 1 is shown small at the top-right of the main screen
- Not included: Lua, GVARS, AFHDS 1 (the internal module speaks AFHDS 2A only)

## Files and checksums

| File | Purpose | SHA-256 (start…end) |
| --- | --- | --- |
| OpenI6S_2.3.0.3.bin | Current release (built with GNU arm-none-eabi-gcc, 125,596 bytes) | e69d6d75…61367a68 |
| OpenI6S_2.3.0.3_heli.bin | Heli version: same as above plus the Heli menu (126,560 bytes) | c2db952e…edbdb204 |
| OpenI6S_2.3.0.3_previous_clang.bin | Earlier build of 2.3.0.3 (no flight modes, Save settings or INAV) | 0d03d9b0…058f709a |
| i6s_port_2.3.0.3.patch | Source changes against OpenI6X commit 80bed13 (GPLv2) | 6f5fb6fc…90fd0d34 |

## Before you start

1. Check the board label reads FS_I6S_V3.2.
2. Back up the stock firmware (128 KB) and keep it safe; the first flash from a protected unit erases it.
3. Do not share the stock FlySky firmware; dump your own.

## First flash

**Unprotected radio (BOOT0 + DFU):**

1. Power off, jumper BOOT0 high and power on. The screen stays black; that is normal.
2. Open QMK Toolbox, load `OpenI6S_2.3.0.3.bin`, flash at 0x08000000.
3. Read the log lines above "Flash complete"; the tool prints it even when an erase was refused.
4. Remove the jumper and restart.

**Read-protected radio (new units), or any radio with an ST-Link:** DFU refuses erase and write on a read-protected unit, so use an ST-Link debugger. See the next section.

## First flash with an ST-Link USB debugger

You need an ST-Link V2 (the small USB dongle) and the free STM32CubeProgrammer from ST. Use STM32CubeProgrammer, not the older ST-LINK Utility: on this APM32 chip the Utility's mass erase fails, while CubeProgrammer works.

1. Open the radio and find the SWD pads on the board: SWDIO, SWCLK and GND. Solder thin wires, or hold pogo pins on the pads.
2. Connect the ST-Link: SWDIO to SWDIO, SWCLK to SWCLK, GND to GND. Power the radio from its own battery and do not connect the ST-Link 3.3 V pin while the radio is powered by its battery.
3. Plug the ST-Link into the PC and open STM32CubeProgrammer. At the top right choose **ST-LINK** as the interface, set the mode to **Normal** (or **Under reset** if it will not connect), the port to **SWD**, and click **Connect**.
4. A new radio is read-protected. Open the **OB** (Option Bytes) tab on the left, open **Read Out Protection**, set **RDP** to **AA** (level 0) and click **Apply**. This erases the stock firmware, so make sure you have kept a backup if you want one. The chip resets and may disconnect; click **Connect** again.
5. Open the **Erasing & Programming** tab (the icon with the pencil on a chip). Click **Browse** and choose `OpenI6S_2.3.0.3.bin`. Set **Start address** to `0x08000000`. Tick **Verify programming**. Do not tick "Full chip erase".
6. Click **Start Programming**. Wait for "File download complete" and "Download verified successfully".
7. Click **Disconnect**, remove the ST-Link wires and power the radio on. After this you can update from the touch menu with the Bootloader item, without any wires.

If the programmer cannot connect, try **Under reset** mode, check the GND wire, and try slower SWD speed. Once OpenI6S is running with ELRS on the SWD pad, the ST-Link can only attach under reset.

**Video:** [How to flash the firmware](PASTE_YOUR_VIDEO_LINK_HERE)

## Touch navigation

The FS-i6S has no menu keys, so the touch screen replaces them. Gestures work anywhere on the screen.

| Gesture | Action |
| --- | --- |
| Tap the top strip, or swipe up | Up |
| Tap the bottom strip, or swipe down | Down |
| Tap the left strip, swipe left, or touch with two fingers | Back / exit |
| Tap the right strip, or swipe right | Right (next page, or open an item) |
| Tap the centre (in menus) | Enter / select / edit a value |
| Double-tap the centre of the main screen | Pop-up: Save settings, Reset, Statistics (a single tap does nothing there) |
| Hold the centre (about 0.25 s) | Long Enter: model menu from the main screen |
| Hold the right strip | Radio settings from the main screen |
| Tap the right strip, with the cursor on the top (page-title) row of a menu | Next page |
| Hold the right strip, with the cursor on the top row of a menu | Previous page |
| Hold the top or bottom strip on the main screen | Statistics / telemetry screens |
| Hold a strip in a menu | Key repeat (for fast value changes) |

Screen layout for taps: top and bottom quarters are the Up and Down strips; the left third is Back; the right quarter is Right; the area in between is Enter.

**Editing values:** tap the centre to edit, then Up/Down (tap or swipe) to change the value, then tap the centre again to confirm. Hold Up or Down to change fast.

**Editing names:** an on-screen keyboard appears. The top strip of the keyboard switches between ABC, abc and 123, moves the cursor with < and >, and OK finishes. Tap the letters directly.

**Touch trims:** the trim bars are along the screen edges (left and right edges for the vertical trims, bottom corners for the horizontal trims). To avoid accidental changes, **hold a trim bar for about 2 seconds**: it beeps and its marker turns solid black. For 3 seconds after your last touch you can then tap the bar (or hold it to repeat) to change the trim; the touch area for the selected bar is larger. After 3 seconds without touching it deselects by itself, and any other touch cancels it. A quick tap on an unselected trim bar does nothing. Turn this on under Radio Setup > "Touch trims"; "Trim lock" in the same menu blocks all touch trim changes.

## Main screen

Double-tap the centre of the main screen for the pop-up: Save settings, Reset and Statistics. Settings are also saved when you power off with the soft button; the "zzz" screen can last up to about 5 seconds while that happens, so wait for the radio to switch off completely.

## Flight modes

Open the Model menu and go to the Flight modes page. FM0 is the default mode. Give FM1 to FM4 a name and a switch position; the lowest-numbered active mode wins. Each mode can have its own trims, and mix lines can be limited to a flight mode.

## Heli version

`OpenI6S_2.3.0.3_heli.bin` is a separate build for helicopter models. It is identical to the main release (flight modes, Save settings, INAV Lite) and adds the **Heli** page to Model setup: swash type, collective/cyclic/elevator mixing and swash ring. Flash it the same way as the main firmware. Models and settings carry over between the two builds. Test with servos only, before it goes into a real helicopter. Use flight modes for idle-up.

## Later updates

Open the touch menu and choose Bootloader, then flash the new .bin with QMK Toolbox. No jumper needed.

## ELRS wiring

Connect the module signal (for example R9M S.Port) to the SWCLK pad. No resistor removal. An ST-Link cannot attach while ELRS runs; use connect-under-reset or the Bootloader menu item.

## Spring-centred left stick

Hardware menu, "Thr centr". Off by default (stick lowered). When on: the dead zone also applies to the throttle stick, the power-on throttle warning is skipped, and throttle trim works around the centre. Recalibrate the left stick at its centre after switching it on.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| Black screen with jumper fitted | The DFU loader is running; remove the jumper |
| "Flash complete" but old firmware | Erase was refused (read protection); see read-protected steps |
| dfu-util does nothing useful | Use dfu-util 0.11 (QMK Toolbox), not the 0.7 copy in Companion |
| Touch dead after flashing | Wrong build; reflash a known good .bin via BOOT0 |
| ST-Link cannot connect | ELRS owns the SWD pin; connect under reset |

## Credits and licence

Based on OpenTX and OpenI6X, released under GPLv2. The source changes are in `i6s_port_2.3.0.3.patch` and in this repository. The release .bin is built with the GNU Arm compiler by GitHub Actions (`build-i6s.yml`, job `flight-modes`).

The repository holds only the changed files; apply them over OpenI6X commit 80bed13 ("Github releases publish fix").
