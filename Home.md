# Tango FPGA

Tango FPGA is a set of FPGA cores, a framework and firmware for the **Sipeed Tang Console 138K**. These pages are the
guides: setting up the board, using the menus, and building cores.

## Guides

- [Installing the firmware](Installing-the-firmware): install the Tango firmware on the board from your web browser.
- [Flashing the firmware](Flashing-the-firmware): install the firmware from the command line, without the web installer.

## Developers

- [Porting a core](Porting-a-core): port an FPGA core, for example a MiSTer core, to Tango FPGA.
- [Core interface reference](Core-interface-reference): the ports, options, menu entries and build switches the
  framework offers a core.

## Components

Each component's README covers it in full:

- [firmware-tango](https://github.com/Tango-FPGA/firmware-tango): the firmware for the board's BL616 microcontroller.
- [sys-tango](https://github.com/Tango-FPGA/sys-tango): the framework every Tango core is built on.
- [menu-tango](https://github.com/Tango-FPGA/menu-tango): the launcher, the core the firmware loads from the SD card at power-on.
- [flasher-tango](https://github.com/Tango-FPGA/flasher-tango): the [Firmware Installer](https://tango-fpga.github.io/flasher-tango/) web page.

The text of these pages is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
