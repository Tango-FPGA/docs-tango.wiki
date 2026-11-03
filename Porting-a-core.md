This page shows you how to port an FPGA core to Tango FPGA. It is for developers who know MiSTer: how its `emu`
module, `hps_io` and `CONF_STR` work. It describes sys-tango `20261027`, firmware-tango `20261103-2`,
arcade-template-tango `20261028` and the console template core `Console_Template`. The signal-by-signal details are
on the [Core interface reference](Core-interface-reference).

## What Tango is

Tango runs on the **Sipeed Tang Console 138K**, a board with a Gowin GW5AST-138 FPGA and a BL616 microcontroller.
The work is split the way MiSTer splits it between its ARM and its FPGA:

- **The BL616 firmware** ([firmware-tango](https://github.com/Tango-FPGA/firmware-tango)) owns the SD card. It loads
  FPGA images, reads `.mra` files and ROM zips, draws the menus and saves settings. It plays the part of MiSTer's
  Main_MiSTer.
- **The launcher** is an FPGA core of its own, `/menu.bin` on the card. It lists the cores and starts the one you
  pick.
- **The framework** ([sys-tango](https://github.com/Tango-FPGA/sys-tango)) is Tango's `sys/`. It holds the board top,
  HDMI output at 1280 x 720, the SPI link to the BL616, the on-screen menu overlay, the two USB-A host ports, the
  scaler and the build scripts.
- **Your core** is a module named `tango_core`. The framework instantiates it, as MiSTer's `sys_top` instantiates
  `emu`.

When you pick a core in the launcher, the firmware loads that core's bitstream from the card into the FPGA over
JTAG. The new core then has the whole FPGA, with the framework built in. The firmware reads the core's `CONF_STR`
over the link, builds its menu, and sends it options, files and pad maps.

## What you need

On Linux (x86-64):

- **Gowin EDA** V1.9.11.03, the IDE with `gw_sh`. It needs a licence that covers the GW5AST-138 and its DDR3 Memory
  Interface IP.
- **`GOWIN_HOME`** set to the installation directory, the one that holds `IDE/`. The default is `~/gowin`. The build
  takes Gowin's `PLL_INIT` and the DDR3 IP from there; neither is in sys-tango.
- **Python 3** for the build tools.
- **GHDL 4** with `--synth`, if your core has VHDL. GHDL 4.1.0 made the netlists sys-tango ships.

The full list is in the sys-tango README, [Building](https://github.com/Tango-FPGA/sys-tango#building). You need the
**BL616 SDK** only to change the firmware itself, never to port a core; the
[firmware-tango README](https://github.com/Tango-FPGA/firmware-tango#building-from-source) lists it.

## Start from a template

Two templates are ready to fork. Each has sys-tango as a git submodule at `sys/`, a build script and a working core.

| Template | Start from it for | It shows |
|---|---|---|
| [console-template-tango](https://github.com/Tango-FPGA/console-template-tango) | console and computer cores, which load files from a menu | a test picture through the scaler, options, a file load, a pad, the Video page |
| [arcade-template-tango](https://github.com/Tango-FPGA/arcade-template-tango) | arcade cores, which start from an `.mra` | a ROM download, DIP switches, NVRAM save and restore, screen rotation |

1. Copy the template to a new repository, `<core>-tango`, and start a fresh history.
2. Keep `sys/` as the sys-tango submodule. In a fresh clone, run `git submodule update --init`.
3. Replace the template's core file with your own `module tango_core`.
4. Copy the template's card build script and set its name and file list.

The submodule commit your core records is the framework version it is built with. To take a newer framework, run
`git -C sys pull`, rebuild, test, and commit the new pointer.

## From emu to tango_core

A MiSTer core's `emu` maps onto `tango_core` almost signal for signal. Start your file like this:

```verilog
module tango_core (
    `include "tango_core_ports.vh"
);
```

| In the MiSTer core | In the Tango core |
|---|---|
| `module emu` with `` `include "sys/emu_ports.vh" `` | `module tango_core` with `` `include "tango_core_ports.vh" `` |
| `hps_io #(.CONF_STR(CONF_STR)) hps_io (...)` | Delete it. `joystick_0/1`, `status`, `ioctl_*`, `ps2_key` and `OSD_STATUS` are ports of `tango_core`. Drive `status_menumask` and `ioctl_wait`. Add `tango_conf_rom #(.CONF_STR(CONF_STR))` on `conf_addr` / `conf_char` |
| `clk_sys` from the core's PLL | Drive the output `CLK_SYS` with that clock. Every `hps_io`-style port is in it |
| Its PLL (Intel `altera_pll`) on `CLK_50M` | A Gowin PLL on `CLK_50M`, with `PLL_INIT` |
| Video into MiSTer's scaler: `CLK_VIDEO`, `CE_PIXEL`, `VGA_*`, `VIDEO_ARX/ARY` | The same ports, with the scaler build options |
| `AUDIO_L/R` | The same, in `CLK_PIX` |
| `SDRAM_*` | The same names, with the build option `TANGO_SDRAM` |
| `sd_*`, `img_*` | The same names, with the build option `TANGO_SD` |

The `tango_conf_rom` line is:

```verilog
tango_conf_rom #(.CONF_STR(CONF_STR)) u_conf (.clk(CLK_PIX), .addr(conf_addr), .q(conf_char));
```

`tango_conf_rom` is the one framework module a core instantiates itself. sys-tango's `tango_cdc.v` also has
`tango_cdc_word`, a handshake that carries a multi-bit value from one clock to another; your core may use it.

## The menu string

Write your `CONF_STR` as on MiSTer. The firmware's parser follows MiSTer's format, with these limits:

- **Entry 0 is your core's name.** The firmware uses it for the menu title, `games/<name>/`, `saves/<name>/` and
  `config/<name>.CFG`. `MENU` is the launcher's name.
- **Length:** up to 4095 bytes. The string is held in logic, not in block RAM.
- **Supported:** `O`/`o`, `T`/`t`, `R`/`r`, `P#` pages, `F` file loads, `FS` with a save file, `DIP`, `-` lines,
  the `H`/`h`/`D`/`d` prefixes, `J`/`J1`, `jn`, `V` and `v`.
- **Shown but not working:** `S#` (mount an image) shows its row, but picking it says **Not available yet**. `C`
  (cheats) is always greyed.
- **Ignored:** `jp`, `I`, `DEFMRA`, the `C` flag of an `F` entry, and the `Addr` field of an `F` entry. Option
  values `[ARC1]` and `[ARC2]` are skipped.

On the scaler path, the framework owns the standard Video entries. Do not write your own Aspect ratio, Scale or
Scanlines entries. Put `` `TANGO_VIDEO_CONF `` in your `CONF_STR`, or `` `TANGO_VIDEO_CONF_P("P1") `` to place them on
page 1, and build with `TANGO_VIDEO_OPTS=1`. Never pass `""` as the page prefix: an empty string is a NUL byte, and
the firmware stops reading there.

End the string with a version entry. The build defines `BUILD_DATE` as `"v<yymmdd>"`:

```verilog
"V,",`BUILD_DATE
```

The full syntax is on the [Core interface reference](Core-interface-reference#conf_str-entries).

## Status bits

The option word reaches your core as `status[127:0]`, decoded exactly as on MiSTer.

- `status[0]` is the soft reset. The firmware sets it while it applies the saved options at core start, then
  clears it.
- With `TANGO_VIDEO_OPTS`, the framework owns `status[127:118]`. Keep your own entries below bit 118, and read
  none of those bits in your RTL.
- One option is at most 9 bits wide.
- The whole word crosses into `CLK_SYS` at once, so a multi-bit option never arrives half-written.
- **Save settings** writes the word to `/config/<name>.CFG` (`<name>_v<N>.CFG` with a `v,N` entry). It is loaded the
  next time the core starts.

## Loading files

An `F` entry opens a file browser in `/games/<name>/`. The firmware streams the chosen file into your core through
`ioctl_download`, `ioctl_index`, `ioctl_wr`, `ioctl_addr` and `ioctl_dout`, as `hps_io` does. A `.zip` file opens
as a folder, and the file inside it is sent the same way.

- **Use `F1` to `F9`**, and compare `ioctl_index[5:0]` with the digit. An `F` with no digit, or `F0`, gets its menu
  position + 1 instead.
- The firmware adds 64 x the position of the file's extension in the entry. The index travels in one byte, so
  `ioctl_index[15:8]` is always 0.
- Hold `ioctl_wait` high while you are busy. The framework buffers 2048 bytes and stops the BL616 when the buffer
  is full, so nothing is lost.
- The size is not announced first. If you need it, take the last `ioctl_addr` + 1 when `ioctl_download` falls.
- **Do not boot from block RAM initial contents.** They do not survive on this FPGA. A MiSTer core that boots from
  a `.mif` or hex-initialised ROM must load that ROM through `ioctl` instead, and hold the machine in reset until
  it has arrived.

An `FS` entry also gives the file a save: `/saves/<name>/<rom>.sav`, served to your core's block-device ports
(`TANGO_SD`) on drive 0, as MiSTer's backup-RAM saves.

## Arcade cores and .mra files

An arcade game is an `.mra` file in `/_Arcade/` and a core in `/_Arcade/cores/`. When you pick the `.mra`, the
firmware:

1. finds the core named by its `<rbf>`: `Arcade-<rbf>_<YYYYMMDD>.bin` or `<rbf>_<YYYYMMDD>.bin`, the greatest name
   winning;
2. builds the ROM from the zip files the `.mra` names, in `/games/mame/` or `/_Arcade/mame/`, checks its md5, and
   sends it at index 0;
3. sends the DIP switch word at index 254 (8 bytes, little-endian), when the `.mra`'s `<switches>` has `<dip>`
   entries;
4. sends 8 bytes at index 255 from the `.mra`'s `<cheats>` block, read the way `<switches>` is, when that block has
   `<dip>` entries;
5. sends the saved NVRAM at the `.mra`'s `<nvram index>`, when a saved file exists.

MiSTer also uses index 255, for the list of cheat codes chosen on its cheats page. Tango has no cheats page, so the
`<cheat>` entries of a MiSTer `.mra` are not sent.

**Only `<rom index="0">` is sent.** If the MiSTer core takes other `<rom>` indices (for example a decryption key at
index 1), move that data into index 0 or into a file the core loads some other way. A `<rom>` that uses
`<interleave>`, gives a `<part>` its own `zip=`, or has more than 160 `<patch>` entries is refused, and no ROM is
sent.

**Save (NVRAM):** build with `TANGO_IOCTL_UPLOAD=1` and answer the upload direction (`ioctl_upload`, `ioctl_rd`,
`ioctl_din`) at your NVRAM index. The firmware reads it back into `/config/nvram/<game>.nvm` on **System** >
**Save settings** and **Reset settings**, on **Reboot**, and when you load another core. The limit is 2048 bytes.

**ROM data never goes into the core or your repository.** Everything the game needs, PROMs included, comes from the
user's ROM zips through the `.mra` at run time. Ship your own `.mra` when the MiSTer one relies on data built into
the MiSTer core.

The arcade template shows every step with a 16-byte inline ROM, an 8-byte DIP word and an 8-byte NVRAM.

## Memory

| Memory | Size | How a core uses it |
|---|---|---|
| Block RAM | in the FPGA | Your own RAMs. Load contents through `ioctl`, not initial values |
| SDRAM module | 32 MB (W9825G6KH) | With `TANGO_SDRAM=1`: your own controller drives the pins, as on MiSTer. With `TANGO_NES_SDRAM=1`: two byte ports into the framework's controller |
| DDR3 | 1 GB | The scaler's frame buffers (`TANGO_VIDEO_DDR3`) and screen rotation. Not available for your core's own data |

Which combination you can use depends on where the scaler keeps its frames:

- **Scaler in the DDR3** (`TANGO_VIDEO_ASCAL=1 TANGO_VIDEO_DDR3=1`): the SDRAM is free. This is what both templates'
  card builds use. Add `TANGO_SDRAM=1` if your core has its own SDRAM controller.
- **Scaler in the SDRAM** (`TANGO_VIDEO_ASCAL=1` alone): the framework owns the SDRAM. Your core can use ports A and B
  (`TANGO_NES_SDRAM=1`) but not the pins.
- **Your controller serves the scaler too** (`TANGO_ASCAL_EXT=1` with `TANGO_SDRAM=1`): for a core whose game memory
  must share one controller with the frame buffers. The details are in the sys-tango README,
  [A core that owns the SDRAM](https://github.com/Tango-FPGA/sys-tango#a-core-that-owns-the-sdram).

MiSTer's `DDRAM_*` port is not offered to cores. The SDRAM module's `CKE` pin is not connected on this board.

## Clocks and PLLs

The framework gives your core:

- `CLK_50M`: the 50 MHz board oscillator, for your own PLLs;
- `CLK_PIX`: 74.25 MHz, the 720p pixel clock;
- `RESET`: high while the pixel PLL is not locked. It is asynchronous to your clock, so synchronise it.

You make everything else yourself, and you choose `CLK_SYS`. It may simply be `CLK_PIX`, as in both templates.

- **Every PLL on this FPGA needs `PLL_INIT`** to lock. Wrap your PLL primitive with it, as the framework's
  `sys/board/console138k/pll_*.v` files do. The build already adds Gowin's `pll_init.v` from `GOWIN_HOME`, so do not
  add a copy of your own.
- Reuse the MiSTer core's clock frequencies where you can, so that the timing stays the original's.
- **Write a core SDC** for your clocks and pass it to `build_core.sh`. Declare each clock with `create_clock` on a
  net (`get_nets`) or on a primitive's output pin (`get_pins`), as the board SDCs do. Inside the build your core is
  `u_sys/u_core`, so a PLL output pin is `[get_pins {u_sys/u_core/<path to your PLL primitive>/CLKOUT0}]`.
- **Your SDC carries the build's only `set_clock_groups` line.** Copy the board SDC's line whole, on one line, and
  add one group for your related clocks; the line is on the
  [Core interface reference](Core-interface-reference#clock-constraints). When the framework's
  SDRAM controller is built (the scaler in the SDRAM, or `TANGO_NES_SDRAM`), the line must name `clk_sdram` too:
  as a group of its own, or, if your core uses ports A and B, in your core's group with the `set_max_delay` lines
  the sys-tango README gives in [Timing constraints](https://github.com/Tango-FPGA/sys-tango#timing-constraints).
  `build_core.sh` drops the board's own line and refuses a core SDC that has none. In
  Gowin, a `set_clock_groups` with two or more groups makes every clock it does not list asynchronous to all
  others, and a later line cannot undo that.
- Cross between your clocks and the framework's only through a synchroniser, a handshake or an asynchronous FIFO.

## Video

Two video paths exist:

- **The scaler** (`TANGO_VIDEO_ASCAL=1`): your core outputs MiSTer's emu video ports at its native resolution, and
  TEMLIB's ascal, the scaler MiSTer uses, scales it to 720p. Frames are triple-buffered, so your frame rate does not
  need to be 60 Hz. **New ports use this path.**
- **The beam** (no video option): your core colours the 720p beam itself. It gets `VID_CX` / `VID_CY` and returns
  the colour on `VID_RGB` two `CLK_PIX` clocks later.

On the scaler path:

- **`CE_PIXEL` must keep pulsing through the horizontal and vertical blanking**, and `VGA_HS`, `VGA_VS` and
  `VGA_DE` must change only on `CE_PIXEL` clocks. ascal reads sync only on CE, so a core that pulses CE only in the
  picture never starts a frame.
- **Set the input size.** `TANGO_VIDEO_ASCAL_MAXW` and `TANGO_VIDEO_ASCAL_MAXH` default to 256 x 240. The console
  template sets `TANGO_VIDEO_ASCAL_MAXW` to 384, the arcade template to 288.
- With `TANGO_VIDEO_OPTS=1`, output your native shape on `VIDEO_ARX/ARY` (what the menu calls Original) and tie
  `VIDEO_SCALE` and `VGA_SL` to 0. The framework applies Aspect ratio, Scale and Scanlines.
- The screen stays black until your core has sent a whole frame.
- `TANGO_VIDEO_F1=1` adds `VGA_F1` for interlaced video.

**Rotation for arcade cores:** build with `TANGO_VIDEO_ROTATE=1` (it needs `TANGO_VIDEO_DDR3=1`). Your core draws the
picture unrotated, and the Video page gets a Rotation entry: Normal, CW, CCW. The Scale entry then offers Normal and
V-Integer only, as MiSTer's arcade cores have no Scale entry. Details: sys-tango README,
[Rotation](https://github.com/Tango-FPGA/sys-tango#rotation).

**Native frame rate:** `TANGO_VSYNC_ADJUST=1` runs the HDMI output at your core's own frame rate, as MiSTer's
`vsync_adjust`. Details: sys-tango README,
[Native-rate video](https://github.com/Tango-FPGA/sys-tango#native-rate-video-vsync_adjust).

## Audio

- `AUDIO_L` and `AUDIO_R` are 16-bit signed samples in `CLK_PIX`. The framework samples them at 48 kHz for HDMI.
- If your audio is in another clock, carry it into `CLK_PIX` yourself, for example with `tango_cdc_word`.
- There is no `AUDIO_S`. A core with unsigned audio converts it.
- With `TANGO_VIDEO_PROC` or `TANGO_AUDIO_FILTER`, MiSTer's audio filter, its DC blocker and the stereo mix are
  applied. Drive `AUDIO_MIX` (0 none, 1 25%, 2 50%, 3 mono).

## Pads and keyboards

- `joystick_0` is the pad on USB-A2, `joystick_1` the pad on USB-A1. Bits 0-3 are right, left, down, up.
- **Copy the MiSTer core's `J` line.** Bit 4 onwards are your buttons in the order the `J` line names them. The
  firmware offers **Define buttons** with those names, and gives a pad with no saved map a default map from them,
  as MiSTer's `map_joystick` does. A core with no `J` line gets the fixed order A, B, X, Y, L, R, Select, Start in
  bits 4-11.
- Both words read 0 while the menu is open. `OSD_STATUS` is high then, if you want to pause the core.
- The menu opens when you release **Start** + **Select**. Until then your core sees both buttons pressed, as on
  MiSTer.
- USB keyboards reach the core as MiSTer's `ps2_key`. **F12** and the Menu key open the menu and never reach the
  core.

## VHDL through GHDL

Give Gowin a Verilog netlist made by GHDL, not the VHDL itself. Gowin's VHDL front end builds ascal wrongly without
any warning: on the board the picture is squeezed to three quarters of its width. GHDL's netlist of the same file is
right, and the framework uses it. Use the same method for your core's VHDL.

1. Run `ghdl --synth --out=verilog` on your units, with fixed generics: a netlist has none.
2. Check that the RAMs came out as RAMs, and record the GHDL version and source hashes in the netlist's header.
3. Put the same netlist in your simulation and your build.

sys-tango's `ascal_ghdl/gen.sh` does all three for ascal, and is a working example.

Replace Intel-only primitives too, such as an Intel dual-port RAM, with portable code.

## Building and the timing gate

Each template's build script calls the framework's `sys/board/console138k/build_core.sh` with the build options as
environment variables. The console template's card build is:

```
build/build_template_vproc.sh
```

It runs Gowin, then the **STA gate**, `sys/build_tools/sta_gate.py`. A build passes only when:

- no endpoint has a setup or hold violation;
- every clock meets its constraint;
- the worst setup slack is at least +0.10 ns;
- logic and block RAM use are at most 98%.

Builds with the framework's SDRAM controller (the scaler in the SDRAM, or `TANGO_NES_SDRAM`) are an exception. Their
SDC declares `clk_sdram` faster than it runs, and the gate checks it at its real 96 MHz. When every clock meets that,
the gate prints the setup-violated count and the worst slack but does not fail on them. Both templates' card builds
have the scaler in the DDR3, so all four rules apply to them. The template scripts run the gate a second time
themselves: if you copy one and build with the framework's SDRAM controller, give its `sta_gate.py` call
`--relax clk_sdram:96.0`, as the console template's `build/build_template_ascal.sh` does.

**Never put a build that failed the gate on a card.** A build that closes with less than +0.10 ns has worked in the
tool and failed on the board.

The template scripts archive each build in `bitstreams/`, with the `.bin` that goes on the card, and add `_STA-FAIL`
to the name when the gate failed. The Gowin output itself is `build/out/<name>/impl/pnr/<name>.fs`.

### When the gate fails

- **Placement changes with the build date.** The date is part of `CONF_STR`, so a different date gives a different
  netlist and placement. Build again with another `TANGO_BUILD_DATE=<yymmdd>`. The same date rebuilds the same
  bitstream.
- `TANGO_SYN_RETIME=1` turns on Gowin's retiming, timing-driven synthesis, maximum place-and-route effort and hold
  fixing. It changes no logic.
- `TANGO_EXTRA_CST=<file>` adds placement constraints (`INS_LOC` lines only).
- If a crossing fails, check your SDC first: a clock missing from the `set_clock_groups` line, or a missing
  `set_max_delay` on a crossing that should be bounded rather than cut.

## Putting the core on the card

| Core type | File on the card | Its files |
|---|---|---|
| Console or computer | `/_Console/<Name>_<YYYYMMDD>.bin` | `/games/<Name>/` |
| Arcade | `/_Arcade/cores/Arcade-<rbf>_<YYYYMMDD>.bin`, and the `.mra` in `/_Arcade/` | ROM zips in `/games/mame/` |

The launcher lists `<Name>_<YYYYMMDD>.bin` as `<Name>` with its date code. Use your `CONF_STR` entry 0 as `<Name>`:
the file browser, saves and settings follow entry 0, not the file name. The console template's name is
`Console_Template`, so its card file is `Console_Template_<YYYYMMDD>.bin` and its files go in
`/games/Console_Template/`.

The other folders the firmware uses are in the firmware-tango README,
[The SD card](https://github.com/Tango-FPGA/firmware-tango#the-sd-card).

Then check on the board: the picture, **Start** + **Select** opens the menu, an option changes the core, a file
loads, and **System** > **Reboot** returns to the launcher.

## Debug builds

Keep debug overlays and test aids behind a build define, off by default. The framework's own debug build works
this way: `TANGO_DBG=1` draws the link's state as blocks at the top left of the picture, and the default is 0.
`TANGO_PRESET_STATUS` and `TANGO_VPROC_PRESET` are for testing over JTAG without the firmware. Leave all three out of
the build you release.

## Licences

- **sys-tango is MIT**, except five files derived from MiSTer, which are GPL. `tango_video_geo.v` is in every build
  with a video path, so in practice **every Tango bitstream is a combined work under the GNU GPL**: GPL-2.0-or-later
  with an MIT or GPL-2.0-or-later core, GPL-3.0 with a GPL-3.0 core. The sys-tango README,
  [Licence](https://github.com/Tango-FPGA/sys-tango#licence), has the list.
- **A MiSTer core keeps its licence.** Copying MiSTer HDL into your core makes that part GPL.
- **Attribution:** keep upstream headers, record the upstream commit, and list every file you changed in a
  `NOTICE`. Mark your edits inside upstream files so they are easy to find.
- **Nothing of Gowin's is in sys-tango.** `PLL_INIT` and the DDR3 IP come from the builder's own Gowin installation
  and keep Gowin's terms.
- **Never distribute ROMs**, in the repository or in the bitstream. MiSTer's filter, gamma and shadow-mask files are
  not redistributed either: users get them from MiSTer-devel.
- The console template is GPL-2.0-or-later, the arcade template MIT. Write your own `NOTICE` when you replace the
  template's code.

## Differences from MiSTer

- The firmware runs on a BL616, not Linux on an ARM. It owns the SD card; a core never drives the card.
- Two pads only (`joystick_0`, `joystick_1`). No `joystick_2..5`, analogue sticks, paddles, spinners or mouse. No
  USB hubs.
- No `status_set`, RTC or `TIMESTAMP`.
- No `DDRAM_*` for a core's own use.
- No `LED_*`, `BUTTONS`, `UART`, `USER_IO`, `ADC` or `AUDIO_S` ports. A core cannot add pins of its own beyond the
  SDRAM module's.
- Disk images (`S` entries) cannot be mounted yet. `FS` saves work.
- No cheats page, and no cheat codes at index 255.
- An `.mra` sends only `<rom index="0">`, the DIP word, the `<cheats>` word described above and the NVRAM.
  `<interleave>` is not supported.
- `ioctl_index` is one byte wide.
- Block RAM initial contents do not survive on this FPGA.
- Every PLL needs `PLL_INIT`.
- VHDL goes through GHDL.
- **Start** + **Select** on a pad opens the menu, as well as **F12**.

## Porting a core that is not a MiSTer core

A core written for FPGA Companion, or for another Tang board, has a shell of its own around the emulated machine.
Keep the machine unchanged and replace the shell:

| The core has | Replace it with |
|---|---|
| The modules that talk to the FPGA Companion firmware: its MCU link, system control, HID, OSD and SD card | Nothing: the framework's link answers the BL616 |
| An XML menu | A MiSTer `CONF_STR`. Each XML list becomes an `O[..]` field |
| Its own SD card reader or loader | An `F` entry and `ioctl` |
| A boot ROM in block RAM initial contents | A file loaded through `ioctl`, with the machine held in reset until it arrives |
| Its own HDMI output and video timing | The scaler path (`CE_PIXEL`, `VGA_*`) |
| Its pin file | The board's constraints. Your core gets no pins of its own |
| Its PLL | The same frequencies, with `PLL_INIT` |

Things to add yourself:

- **Default option values.** MiSTer options start at 0, and `CONF_STR` has no defaults. Rotate each list so its
  default is value 0, and undo the rotation in the core.
- **Entries for hardware Tango does not have** (DB9 ports, numeric keypads, mice, paddles): drop them.
- **Button names:** a `J1` line, so the firmware can map pads.

## Known limits

- One board only: the Tang Console 138K.
- Disk images (`S` entries), cheats, extra pins and a core's own DDR3 traffic are not available.
- The build is documented for Gowin EDA V1.9.11.03 on Linux x86-64 only.
- This page is written from the released source. Build switches that no released core uses have not been tested on
  the board for this page.
