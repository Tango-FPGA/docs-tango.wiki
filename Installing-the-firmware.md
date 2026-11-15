This page is for anyone setting up a **Sipeed Tang Console 138K** for Tango FPGA. It shows you how to install the
firmware from a web page, the Firmware Installer, once before first use and again for each update.

## What you need

- The Tang Console 138K.
- A USB-C cable that carries data. Some cables only charge.
- A desktop or laptop computer with Chrome or Edge. You need no other software.
- A microSD card with the launcher on it: the newest `menu_<date>.bin` from the menu-tango repository's
  [`releases/` folder](https://github.com/Tango-FPGA/menu-tango/tree/main/releases), copied to the card as `/menu.bin`.
  The [firmware-tango README](https://github.com/Tango-FPGA/firmware-tango#the-sd-card) shows what else goes on the card.

## The two files

1. Open the [Firmware Installer](https://tango-fpga.github.io/flasher-tango/) in Chrome or Edge.
2. In box 1, click **Get it from Sipeed for me**. This downloads Sipeed's program for the board's USB debugger.
3. In box 2, click **Get it from GitHub for me**. This downloads the newest Tango firmware from the firmware-tango
   repository's [`releases/` folder](https://github.com/Tango-FPGA/firmware-tango/tree/main/releases), and box 2 shows
   its version.

If you already have a file, click **choose the file yourself instead**.

## Update mode

1. Unplug every cable that powers the board: the **FPGA** USB-C port and any power supply. The HDMI cable can stay.
2. Hold the **BOOT** button. It is on the underside of the board, next to the **MCU** USB-C port.
3. Plug the USB cable from your computer into the **MCU** USB-C port.
4. Let go of **BOOT**.

![The BOOT button on the underside of the board, next to the MCU USB-C port](images/boot-button.png)

## Installing

1. Click **Connect**.
2. In the list that opens, pick **Bouffalo CDC DEMO** and confirm.
3. Click **Install**. It takes a few seconds.
4. Wait until the page says **Installed**. Do not unplug the board before that.

## Starting the launcher

1. Unplug the USB cable.
2. Put the microSD card in the board.
3. Power the board from its **FPGA** USB-C port. Leave the **MCU** port empty: while a computer is connected there,
   the board stays a USB debugger and does not read the card.
4. The launcher appears on the HDMI screen.

To check the version, press **Start** + **Select** on a controller, or **F12** on a keyboard. This opens
**System Settings**. Its top line shows `Firmware g<hash>`, followed by the firmware's build date and time, and
**About** shows `Tango FPGA v<yymmdd> (g<hash>)`. `g<hash>` is the commit of the
[firmware-tango repository](https://github.com/Tango-FPGA/firmware-tango) that the firmware was built from.

## Known trouble

- **The board is not in the list.** It is not in update mode. Unplug every cable, then hold **BOOT** (on the
  underside) while you plug in the **MCU** cable.
- **The launcher does not appear.** Check that nothing is plugged into the **MCU** port, and that `/menu.bin` is on
  the card.
- **A download fails.** Download the file yourself from the link the installer shows (for the firmware, the
  firmware-tango `releases/` folder), then click **choose the file yourself instead**.

## Privacy

Your files stay on your computer, and the installer uploads nothing. It downloads from Sipeed or GitHub only when you
click their buttons.

If you share the installer's log in public, for example in a GitHub issue, delete the `BootInfo` line first. It
holds your chip's identifier.

## Known limits

- Firefox and Safari cannot run the installer: they have no Web Serial. Use Chrome or Edge, or install without the
  installer: see [Flashing the firmware](Flashing-the-firmware).
- The installer has been tested with Chrome on Linux. Windows and macOS have not been tested yet.

The command-line method and the flash layout are on [Flashing the firmware](Flashing-the-firmware) and in the
[firmware-tango README](https://github.com/Tango-FPGA/firmware-tango#installing).
