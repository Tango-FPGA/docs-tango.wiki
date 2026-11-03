This page shows how to install `firmware-tango` on the BL616 microcontroller of the **Sipeed Tang Console 138K**
from the command line, without the web installer. It is for anyone who cannot use Chrome or Edge, or who prefers
Bouffalo Lab's flash tool. The steps follow the **Installing** section of the
[firmware-tango README](https://github.com/Tango-FPGA/firmware-tango#installing). The easier way, from a web browser,
is on [Installing the firmware](Installing-the-firmware).

## What you need

- The Tang Console 138K and a USB-C cable that carries data, to connect it to your computer.
- Bouffalo Lab's flash tool, **`BLFlashCommand`**. It is in the Bouffalo SDK, in the folder
  `tools/bflb_tools/bouffalo_flash_cube/` (for example in [MiSTle-Dev's SDK](https://github.com/MiSTle-Dev/bouffalo_sdk)).
  The commands on this page use its Linux build, `BLFlashCommand-ubuntu`.
- **`firmware-tango_<datecode>.bin`** from the newest release on the
  [firmware-tango Releases page](https://github.com/Tango-FPGA/firmware-tango/releases), for example
  `firmware-tango_20261103-2.bin`. The same file is in the repository's `releases/` folder.
- **`bl616_fpga_partner_Console.bin`**, the **FPGA Partner** image. It is Sipeed's firmware and is not part of any Tango
  release. Get it from [FPGA Companion](https://github.com/MiSTle-Dev/FPGA-Companion): the file
  `src/bl616/bl616_fpga_partner/bl616_fpga_partner_Console.bin` in the repository, or `bl616_fpga_partner_console60k.bin`
  from FPGA Companion release v1.4.29, which is the same file under another name. Check that it is 110,992 bytes and
  that its SHA-256 checksum is
  `38e45f62965548c3e0efbf1048f48d28f45bb06b746a589ccba0ce7c801d6190`. It is the same file that the web installer
  downloads from Sipeed as its "Sipeed debugger file".

## What gets written

The BL616's flash holds two images:

| Address | Image | What it does |
|---|---|---|
| `0x0` | the FPGA Partner (`bl616_fpga_partner_Console.bin`) | Keeps the board's USB debugger (JTAG and UART for a computer) working, and starts the firmware at `0x40000`. |
| `0x40000` | `firmware-tango` (`firmware-tango_<datecode>.bin`) | The Tango firmware. |

Write both images unless you know that `0x0` already holds this FPGA Partner image (the checksum above). In that case
only `0x40000` needs writing.

Writing `0x0` replaces the BL616's factory firmware. To go back to it later, you need Sipeed's factory image and
instructions (see [Going back to Sipeed's firmware](#going-back-to-sipeeds-firmware)). If you want a copy of what the
BL616 holds now, save one first: see
[Saving a copy of the flash (optional)](#saving-a-copy-of-the-flash-optional).

## Update mode

1. Unplug every cable that powers the board: the **FPGA** USB-C port and any power supply. The HDMI cable can stay.
   While anything powers the board, the BL616 is already running and ignores the **BOOT** button.
2. Hold the **BOOT** button. It is on the underside of the board, next to the **MCU** USB-C port.
3. Plug the USB cable from your computer into the **MCU** USB-C port.
4. Let go of **BOOT**.
5. Check that the computer shows a USB device named `Bouffalo CDC DEMO` (USB ID `349b:6160`) with a serial port. On
   Linux the port is `/dev/ttyACM0`, `/dev/ttyACM1` and so on. If the computer shows `SIPEED USB Debugger` instead, the
   board is not in update mode: start again at step 1.

![The BOOT button on the underside of the board, next to the MCU USB-C port](images/boot-button.png)

## Saving a copy of the flash (optional)

Before you write anything, you can save the BL616's whole flash (4 MB) to a file on your computer. With the board in
update mode, run this, with your port and the file name you want:

    BLFlashCommand-ubuntu --interface=uart --baudrate=2000000 --port=/dev/ttyACM0 --chipname=bl616 --cpu_id= \
        --flash --read --start=0x0 --len=0x400000 --file=bl616_backup.bin

This only reads the flash; it changes nothing on the board. On the board it took about five seconds, and the file
holds the whole 4 MB, with the installed firmware at `0x40000`.

## Writing the images

1. Put both images in one folder.
2. In the same folder, create a file named `flash_console138k.ini` with this text:

       [cfg]
       # 0: no erase, 1: programmed section erase, 2: chip erase
       erase = 1
       skip_mode = 0x0, 0x0
       boot2_isp_mode = 0

       [official]
       filedir = ./bl616_fpga_partner_Console.bin
       address = 0x0

       [custom]
       filedir = ./firmware-tango_<datecode>.bin
       address = 0x40000

   In `[custom]`, replace `<datecode>` with the date code in the name of the firmware file you downloaded, for example
   `filedir = ./firmware-tango_20261103-2.bin`. To write only the firmware, leave out the `[official]` section.
3. From that folder, run the flash tool. Replace `/dev/ttyACM0` with the port your computer gave the board:

       BLFlashCommand-ubuntu --interface=uart --baudrate=2000000 --port=/dev/ttyACM0 --chipname=bl616 --cpu_id= \
           --config=flash_console138k.ini

4. When the tool has finished, unplug the USB cable to power the board off.

## Checking the install

1. Plug the board into the computer again, through the **MCU** port, without holding **BOOT**. It now shows up as
   `SIPEED USB Debugger`, and JTAG works as before.
2. Unplug the computer from the **MCU** port. The firmware does not start while a computer is connected there.
3. Put a microSD card with the launcher (`menu.bin`) in the board. The
   [firmware-tango README](https://github.com/Tango-FPGA/firmware-tango#the-sd-card) shows what goes on the card.
4. Power the board from its **FPGA** USB-C port or a power supply. The launcher appears on the HDMI screen.

## Which firmware is running

1. In the launcher, press **Start** + **Select** on a controller, or **F12** on a keyboard. This opens
   **System Settings**. Its top line shows `Firmware g<hash>`, followed by the firmware's build date and time.
2. Pick **About**. Under `TangoFPGA.com` it shows `Tango FPGA v<yymmdd> (g<hash>)`.

`v<yymmdd>` is the firmware's build date, and `g<hash>` is the commit it was built from. Each release lists its id in
its release notes on the [firmware-tango Releases page](https://github.com/Tango-FPGA/firmware-tango/releases). A
core's menu shows the same line under **System**, then **About**, with the core's name and version below it.

- `-dirty` after the hash means the image was built from source that differed from that commit.
- `Tango FPGA (build unknown)` means the image was not built with the firmware's `build.sh`.

## Going back to Sipeed's firmware

The FPGA Partner at `0x0` replaces the factory firmware of the BL616. Tango does not include Sipeed's factory
firmware. To go back to it, get the factory image and its instructions from Sipeed.

## Known trouble

- **The computer shows `SIPEED USB Debugger`, not `Bouffalo CDC DEMO`.** The board was powered while you plugged it
  in, or **BOOT** (on the underside) was not held. Unplug every cable, including the **FPGA** USB-C and any power
  supply, and start again.
- **The computer shows no new USB device, or reports that the device did not accept an address.** Check that the cable
  is in the **MCU** port, not the **FPGA** port, then repeat the update mode steps.
- **The launcher does not appear after flashing.** Check that no computer is connected to the **MCU** USB-C port: with
  a computer there, the BL616 stays the computer's USB debugger and does not read the card. Check also that
  `/menu.bin` is on the card. If the card also holds an old `/menu.fs`, the firmware loads that file first; remove it.

## Known limits

- `BLFlashCommand` also has builds for Windows and macOS. On Windows the tool is `BLFlashCommand.exe` and the port is a
  `COM` port. These builds have not been tested with Tango.
- On the board, `BLFlashCommand` has been tested reading the flash and writing the firmware at `0x40000`. Writing the
  FPGA Partner at `0x0` with it has not been tested with Tango; the web installer writes the same two images.
