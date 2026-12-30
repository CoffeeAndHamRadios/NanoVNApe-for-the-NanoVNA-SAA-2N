# NanoVNApe-for-the-NanoVNA-SAA-2N

USE AT YOUR OWN RISK & MAKE SURE YOU INSTALL THE CORRECT VERSION

<img width="950" height="622" alt="image" src="https://github.com/user-attachments/assets/c2fb98cb-0eb4-42c1-9cfe-b09491aa1ac1" />

NanoVNApe for the NanoVNA SAA-2N

NanoVNApe is a touch-friendly, task-based interface for the Zeenko SAA-2N. It is added on top of the NanoVNA V2 firmware, so the original interface is still there in Expert mode.

Instead of menus, traces and formats, the SAA-2N starts on a home screen with one tile per job. Each tile walks you through that measurement and shows the results in large, labeled numbers.

> **Check your model first.** This firmware is only for the Zeenko SAA-2N with hardware V2_2, the GD32F303 processor and the 4 inch screen. Other NanoVNA V2 models look the same over USB, and this firmware won't work on them.

## What it does

- **Antenna:** SWR plot with the dip frequency, 2:1 bandwidth and impedance. Includes a movable marker, a Smith chart, and an All HF view that shows the best SWR on every HF band at once.
- **Cable:** loss at common frequencies, length and delay, and distance to fault, with a built-in coax list for velocity factor.
- **Insertion loss:** loss through filters, attenuators and other two-port devices, with minimum loss and 3 dB bandwidth.
- **R + jX:** resistance, reactance, equivalent L or C, and S11 phase, with a jump to X = 0.
- **Calibrate:** a step-by-step OPEN, SHORT, LOAD and THRU wizard for any amateur band from 160 m to 23 cm, or a custom range. Calibrations save to seven named slots, and the best match for a band loads by itself.
- **Settings:** touch setup, coax type, Dark or Light theme, and start screen.
- **Large, high-contrast keypads** for numbers and names in NanoVNApe.
- **Touch or buttons:** everything also works with the three buttons on top.
- **Expert mode:** the NanoVNA V2 interface with all its menus, one tap away.
- **Files on a computer:** the SAA-2N has no SD card, so NanoVNApe Companion saves screenshots, S1P and S2P files over USB.

## Files

| File | What it's for |
|---|---|
| `NanoVNApe-Flasher-for-SAA-2N-V0.X.html` | Installs the firmware from Chrome or Edge. The firmware is built into the page. |
| `NanoVNApe-for-SAA-2N-V0.X-Manual.pdf` | The full manual: installing, every screen, settings, troubleshooting and known limits. |
| `NanoVNApe-for-SAA-2N-Release-Notes.md` | What changed in each version, with the current file's checksum. |
| `NanoVNApe-Companion-for-SAA-2N-V0.X.html` | NanoVNApe Companion: shows the SAA-2N's screen live on a computer over USB. Click to tap the screen, save screenshots, and save S1P or S2P files. Open it from your disk in Chrome or Edge. This is a separate page from the Companion for the NanoVNA-H and H4. |
| `NanoVNApe-for-SAA-2N-V0.X.bin` | The firmware by itself. The Flasher already includes it. |
| `NanoVNApe-for-SAA-2N-V0.X.patch` | The source code, as a patch to the NanoVNA V2 firmware. Only needed to build the firmware yourself. |
| `NanoVNApe-for-SAA-2N-V0.X.zip` | All of the above in one download. |

## Installing

You need Chrome or Edge on a Mac, Windows or Linux computer, and a USB cable that carries data.

1. Download the Flasher page and open it from your disk.
2. Switch the SAA-2N off and connect it to the computer.
3. Hold **all three buttons on top** while you switch it on. This is update mode.
4. Click **Connect** and pick the NanoVNA.
5. Tick the box to confirm your model, then click **Install**.

The SAA-2N restarts into NanoVNApe. On a first install, touch setup runs once. Updating from an earlier NanoVNApe keeps your settings, touch setup and saved calibrations.

If an install is interrupted, put the SAA-2N back in update mode and install again. The part that handles updates is never overwritten.

**On Windows, if the NanoVNA isn't in the list,** Windows may have installed only part of a Cypress driver, without a COM port. Try these in order:

1. Go to **Settings > Windows Update > Advanced options > Optional updates > Driver updates** and install **Cypress - Ports** if it's there.
2. In Device Manager, right-click **USB to UART Adapter**, then choose **Update driver > Browse my computer > Let me pick from a list > USB Serial Device**.

Then unplug the SAA-2N, plug it back in, and restart the browser. The manual has more detail.

**To go back to the original firmware,** you need the maker's `.bin` file for your exact model, so get it before you switch. In the Flasher, choose **Use a different .bin file**. Going back hasn't been tested, and saved calibrations may not carry over.

For the 4 inch NanoVNA-H4, use [NanoVNApe for NanoVNA H4](https://github.com/CoffeeAndHamRadios/NanoVNApe-for-NanoVNA-H4). For the 2.8 inch NanoVNA-H, use NanoVNApe for NanoVNA H.

## Building from source

You need Linux with `git`, `make`, Python 3 and the `arm-none-eabi` GCC toolchain with newlib. The release was built with GCC 13.2.1.

```
git clone https://github.com/nanovna-v2/NanoVNA-V2-firmware.git
cd NanoVNA-V2-firmware
git checkout d9c768b
git submodule update --init --recursive
git apply "NanoVNApe-for-SAA-2N-V0.5.2.patch"
./build-saa2n.sh
```

Copy the patch into the `NanoVNA-V2-firmware` folder first, or give its full path. The result is `binary.bin`.

To make the Flasher and Companion pages after building:

```
python3 flasher/make.py 0.5.2
python3 companion/make.py 0.5.2
```

## License and credits

GPL version 3 or later. By TheSmokinApe.

Built on the [NanoVNA V2 firmware](https://github.com/nanovna-v2/NanoVNA-V2-firmware) by OwOComm, edy555 and contributors. The screens come from NanoVNApe V0.7 for the NanoVNA-H4, which is built on DiSlord's [NanoVNA-D](https://github.com/DiSlord/NanoVNA-D), based on edy555's original NanoVNA.
