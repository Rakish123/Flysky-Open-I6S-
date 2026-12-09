# Flysky-Open-I6S-
Open I6S Firmware for FSI6S Radio 
# OpenI6S 2.3.0.3

OpenI6S is an OpenTX-based firmware for the FlySky FS-i6S (touch screen, APM32F072VBT6). It adds ELRS/CRSF on the SWD clock pad with no resistor removal, glowing power-button LEDs, USB joystick and USB backup.

Not affiliated with FlySky. Flash at your own risk.

## What works

- Boot, touch UI, EEPROM model storage, sticks and switches, internal FlySky module binding
- ELRS/CRSF on the SWCLK pad (PA14, USART2); rear buttons and KEY2 stay usable
- Power-button LEDs glow (PD10/PD11); Hardware menu option "Thr centr" for a spring-centred left stick (off by default)
- USB joystick and USB mass-storage backup
- Update from the touch menu (Bootloader item) over DFU
- Not included: flight modes, Lua, GVARS (flash is 98% full)

## Files and checksums

| File | Purpose | SHA-256 (start…end) |
| --- | --- | --- |
| OpenI6S_2.3.0.3.bin | Current release | 0d03d9b0…058f709a |
| i6s_port_2.3.0.3.patch | Source changes (GPLv2) | 4eee4dec…5f827fc7 |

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

**Read-protected radio (new units):** DFU refuses erase and write. Use an ST-Link with STM32CubeProgrammer: Option Bytes tab, set RDP to AA (level 0), then Program & Verify at 0x08000000 without "Erase chip". Use STM32CubeProgrammer, not the older ST-LINK Utility: on this APM32 chip the Utility's mass erase fails, while CubeProgrammer flashes it fine.

## Touch navigation

The FS-i6S has no menu keys, so the touch screen replaces them. Gestures work anywhere on the screen.

| Gesture | Action |
| --- | --- |
| Tap the top strip, or swipe up | Up |
| Tap the bottom strip, or swipe down | Down |
| Tap the left strip, swipe left, or touch with two fingers | Back / exit |
| Tap the right strip, or swipe right | Right (next page, or open an item) |
| Tap the centre | Enter / select / edit a value |
| Hold the centre (about 0.25 s) | Long Enter: model menu from the main screen |
| Hold the right strip | Radio settings from the main screen |
| Hold the top or bottom strip on the main screen | Statistics / telemetry screens |
| Hold a strip in a menu | Key repeat (for fast value changes) |

Screen layout for taps: top and bottom quarters are the Up and Down strips; the left third is Back; the right quarter is Right; the area in between is Enter.

**Editing values:** tap the centre to edit, then Up/Down (tap or swipe) to change the value, then tap the centre again to confirm. Hold Up or Down to change fast.

**Editing names:** an on-screen keyboard appears. The top strip of the keyboard switches between ABC, abc and 123, moves the cursor with < and >, and OK finishes. Tap the letters directly.

**Touch trims:** on the main screen the trim bars along the screen edges can be tapped (left and right edges for the vertical trims, bottom corners for the horizontal trims), and held for repeat. Turn this on under Radio Setup > "Touch trims". "Trim lock" in the same menu prevents accidental trim touches.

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

Based on OpenTX and OpenI6X, released under GPLv2. The source changes are in `i6s_port_2.3.0.3.patch` and in this repository.
