# NanoVNApe for SAA-2N release notes

NanoVNApe is a touch-friendly, task-based interface for the Zeenko SAA-2N (hardware V2_2, GD32F303, 4 inch screen). Its screens come from NanoVNApe V0.7 for the NanoVNA-H4, running on the NanoVNA V2 firmware (commit `d9c768b`). By TheSmokinApe. GPL, version 3 or later.

The newest release is first. Each one includes everything before it. Updating keeps your settings, touch setup and saved calibrations.

---

## V0.5.3 (30 December 2026)

### Added

- **|Z| and its angle at the marker**, for example `|Z| 54.0Ω  16°`. It's at the bottom right of the plot on the R + jX screen, and above the impedance on the Smith chart. Plus is inductive, minus is capacitive. This matches NanoVNApe V0.7.2 for the NanoVNA-H4.

Checked in the simulator, not yet on a real SAA-2N.

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe-for-SAA-2N-V0.5.3.bin` | `de91a2f1b7c03d0aa371f8e2b5df1adada1917ebc4733a57ffd89be073b13ec7` |

Size: 153,092 bytes of the 155,648 available.

---

## V0.5.2 (29 December 2026)

### Fixed

- After calibrating, saving or recalling in Expert, NanoVNApe could go back to the slot you had loaded by hand before. Doing any of these in Expert now clears that choice.
- Deleting the slot in use left its calibration running, and it was used ahead of the slot you had loaded by hand. The hand-loaded one now comes first.

### Added

- Help for Windows computers that don't list the NanoVNA, in the manual, the Flasher and the Companion. The V0.4.1 notes wrongly said that no driver is ever needed.

### Known limits

- Cable length reads "too long" from roughly 80 to 105 m, depending on the coax type.
- All HF readings near 1.8 MHz can take a few seconds to settle.

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe-for-SAA-2N-V0.5.2.bin` | `881fbbf7710f551869eef769c5fb14c277c2a6716d7a1def7995891c298f5926` |

Size: 152,820 bytes of the 155,648 available.

---

## V0.5.1 (28 December 2026)

### Changed

- When you pick a band, the narrowest saved calibration that covers it is now used. Before, a wide one that happened to be in use was kept, so a 20 m calibration was skipped after using Cable.
- **Load** still lets you choose. The one you load is used for every band it covers, until you load another, calibrate again or switch off.

---

## V0.5 (28 December 2026)

### New: NanoVNApe Companion for SAA-2N

- Shows the SAA-2N's screen live on a computer, in NanoVNApe and in Expert. Click the screen to tap it.
- **Save PNG** saves a picture of the screen. **Save S1P** and **Save S2P** save the sweep with its calibration applied.
- Runs in Chrome or Edge from the one HTML file. It needs V0.5 or later on the SAA-2N.
- This is a separate page from the Companion for the NanoVNA-H and H4, because the SAA-2N uses a different USB link.

### Changed

- The Python flashing script is no longer included. NanoVNApe Flasher replaces it.

---

## V0.4.1 (28 December 2026)

### New

- **NanoVNApe Flasher:** install from Chrome or Edge on a Mac, Windows or Linux computer, with no Python to set up. Some Windows computers need a driver first (see the manual). The firmware is built into the page. It turns down files made for other units, and checks how much was written before it says Done.
- **Manual:** a PDF with pictures of every main screen.

### Changed

- When Cable needs a calibration, it now says what's missing, for example "Your calibration stops at 30.00 MHz". It used to ask for THRU even when the range was the problem.

---

## V0.4 (28 December 2026)

- **Cable:** length, delay and loss from 1 to 201 MHz, with a choice of coax types or a custom velocity factor.
- **Faults:** distance to an open, a short or a poor spot.
- **Ins. loss:** loss through a device, with its 3 dB bandwidth.
- **R + jX:** resistance and reactance across a band, plus a phase view.
- Fixed: a time domain view or electrical delay set in Expert could change NanoVNApe's readings.

## V0.3.1 (28 December 2026)

- Taps are steadier: each one is read several times, and a brief loss of contact no longer drops it.
- Larger back buttons, and a tap that just misses a button now counts.
- Ham bands are much easier to see in the plots, in both themes.

## V0.3 (28 December 2026)

- **Calibrate:** a step-by-step wizard, with 7 saved calibrations you can name.
- **Antenna:** SWR, 2:1 bandwidth, impedance and Smith chart.
- **All HF:** 1.8 to 30 MHz on one screen.
- **Custom range** with a large keypad.
- Fixed: a calibration that isn't saved is no longer applied to frequencies it wasn't made for.

## V0.2 (28 December 2026)

- Home screen, settings, coax list, dark and light themes, touch and button control, and switching to and from Expert.

## Recovery test V0.1 (28 December 2026)

- Automatic return to update mode after a freeze or crash, and the finger-on-the-screen ways into touch setup and update mode.
