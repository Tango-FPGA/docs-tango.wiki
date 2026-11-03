This page lists what the Tango framework offers a core: its ports, the option word, the `CONF_STR` entries the
firmware understands, file transfers, pads, audio and video, and the build switches. It is the reference for
[Porting a core](Porting-a-core). It describes sys-tango `20261027` and firmware-tango `20261103-2`. The ports are
declared in `sys/tango_core_ports.vh`; their meanings are MiSTer's (`hps_io` and the `emu` ports).

## The core module

Your top module is `tango_core`, with the framework's port list:

```verilog
module tango_core (
    `include "tango_core_ports.vh"
);
```

The board top instantiates the framework, and the framework instantiates `tango_core` as `u_sys/u_core`. A build
option (below) adds or swaps port groups. Directions are from the core's side.

## Clocks and reset

| Port | Width | Dir | Clock | Meaning |
|---|---|---|---|---|
| `CLK_50M` | 1 | in | | The 50 MHz board oscillator, for your own PLLs |
| `CLK_PIX` | 1 | in | | 74.25 MHz, the 720p pixel clock (74.5875 or 75.6 MHz with `TANGO_HDMI_PLL`) |
| `RESET` | 1 | in | asynchronous | High while the pixel PLL is not locked. Synchronise it into your clock |
| `CLK_SYS` | 1 | out | | Your system clock. Every `hps_io`-style port below is in it. It may be `CLK_PIX` |

## Menu, options and files

| Port | Width | Dir | Clock | Meaning |
|---|---|---|---|---|
| `status` | 128 | in | `CLK_SYS` | The option word: the `CONF_STR` `O`/`T`/`R` bits. `status[0]` is the soft reset |
| `status_menumask` | 16 | out | `CLK_SYS` | The bits the `CONF_STR` `H`/`h`/`D`/`d` prefixes test |
| `OSD_STATUS` | 1 | in | `CLK_SYS` | High while the menu is shown |
| `conf_addr` | 12 | in | `CLK_PIX` | Address into your `CONF_STR`. Connect to `tango_conf_rom` |
| `conf_char` | 8 | out | `CLK_PIX` | The byte at `conf_addr`, from `tango_conf_rom` |
| `ioctl_download` | 1 | in | `CLK_SYS` | High while a file is being sent |
| `ioctl_index` | 16 | in | `CLK_SYS` | Which file (below). Bits `[15:8]` are always 0 |
| `ioctl_wr` | 1 | in | `CLK_SYS` | One pulse per byte |
| `ioctl_addr` | 27 | in | `CLK_SYS` | Byte offset of `ioctl_dout`: 0, 1, 2, ... |
| `ioctl_dout` | 8 | in | `CLK_SYS` | The byte |
| `ioctl_wait` | 1 | out | `CLK_SYS` | High holds the next byte back. The framework buffers 2048 bytes; nothing is lost |

`tango_conf_rom` holds the string in logic and answers two `CLK_PIX` clocks after the address:

```verilog
tango_conf_rom #(.CONF_STR(CONF_STR)) u_conf (.clk(CLK_PIX), .addr(conf_addr), .q(conf_char));
```

The string may be up to 4095 bytes. `status` changes as a whole word: the framework holds the word and flips a
toggle, and `CLK_SYS` takes the word when it sees the toggle, so an option never arrives half-written.

## Pads and keyboard

| Port | Width | Dir | Clock | Meaning |
|---|---|---|---|---|
| `joystick_0` | 32 | in | `CLK_SYS` | The pad on USB-A2 |
| `joystick_1` | 32 | in | `CLK_SYS` | The pad on USB-A1 |
| `ps2_key` | 11 | in | `CLK_SYS` | A keyboard event, as MiSTer's |

**Joystick bits:**

| Bit | With a `J` entry | Without a `J` entry |
|---|---|---|
| 0 | Right | Right |
| 1 | Left | Left |
| 2 | Down | Down |
| 3 | Up | Up |
| 4 + i | the i-th button the `J` entry names | 4 A, 5 B, 6 X, 7 Y, 8 L, 9 R, 10 Select, 11 Start |
| higher | 0 | 0 |

- Both words read 0 while the menu is open.
- The firmware can swap the two ports' words, as MiSTer's joyswap.
- With a `J` entry, a pad with no saved map gets MiSTer's default guess from the button names: for example "A",
  "Jump" or "Fire" maps to the pad's A, "Start" to Start, "Coin" to R. **Define buttons** changes it.

**`ps2_key`:** `[7:0]` the PS/2 set-2 code, `[8]` extended (E0), `[9]` pressed, `[10]` toggles on every event.
Keys typed while the menu is open go to the menu. **F12** and the Menu key never reach the core.

## Video: the 720p beam

Without a video build option, your core colours the beam:

| Port | Width | Dir | Clock | Meaning |
|---|---|---|---|---|
| `VID_CX` | 12 | in | `CLK_PIX` | Beam x, 0..1649 (visible 0..1279) |
| `VID_CY` | 11 | in | `CLK_PIX` | Beam y, 0..749 (visible 0..719) |
| `VID_RGB` | 24 | out | `CLK_PIX` | `{R,G,B}` for (`VID_CX`, `VID_CY`) of two clocks earlier |

The totals change with `TANGO_HDMI_HTOTAL` / `_VTOTAL`.

## Video: the scaler

With `TANGO_VIDEO_ASCAL=1` the beam ports are replaced by MiSTer's emu video ports:

| Port | Width | Dir | Clock | Meaning |
|---|---|---|---|---|
| `CLK_VIDEO` | 1 | out | | Your video clock |
| `CE_PIXEL` | 1 | out | `CLK_VIDEO` | One pixel per clock where high. **Keeps pulsing through the horizontal and vertical blanking** |
| `VGA_R`, `VGA_G`, `VGA_B` | 8 each | out | `CLK_VIDEO` | The pixel |
| `VGA_HS`, `VGA_VS` | 1 each | out | `CLK_VIDEO` | Positive sync. Change only on `CE_PIXEL` clocks. The `VGA_VS` rise ends a frame |
| `VGA_DE` | 1 | out | `CLK_VIDEO` | `~(HBlank \| VBlank)`. Changes only on `CE_PIXEL` clocks |
| `VGA_SL` | 2 | out | | Scanlines: 0 none, 1 25%, 2 50%, 3 75%. 0 with `TANGO_VIDEO_OPTS` |
| `VIDEO_ARX`, `VIDEO_ARY` | 13 each | out | | Aspect ratio, or with bit 12 set the picture size in pixels. With `TANGO_VIDEO_OPTS`: your native shape ("Original") |
| `VIDEO_SCALE` | 3 | out | | 0 Normal, 1 V-Integer, 2-4 HV-Integer. 0 with `TANGO_VIDEO_OPTS` |
| `VIDEO_CROP_SIZE` | 12 | out | | `video_freak`'s crop size, 0 = none |
| `VIDEO_CROP_OFF` | 5 | out | | `video_freak`'s crop offset, -16..15 |
| `HDMI_FREEZE` | 1 | out | | Keep showing the last frame |
| `HDMI_WIDTH`, `HDMI_HEIGHT` | 12 each | in | | 1280 and 720 |
| `VGA_F1` | 1 | out | `CLK_VIDEO` | With `TANGO_VIDEO_F1`: the interlace field |

With `TANGO_ASCAL_EXT=1` your SDRAM controller also serves the scaler's Avalon master. All of these are in
`ASCAL_AVL_CLK`:

| Port | Width | Dir | Meaning |
|---|---|---|---|
| `ASCAL_AVL_CLK` | 1 | out | The clock of the scaler's Avalon side: your memory clock |
| `ascal_avl_address` | 29 | in | 64-bit word address |
| `ascal_avl_write`, `ascal_avl_read` | 1 each | in | Command |
| `ascal_avl_writedata` | 64 | in | Write beat |
| `ascal_avl_burstcount` | 8 | in | Beats in the burst |
| `ascal_avl_byteenable` | 8 | in | Byte enables |
| `ascal_avl_readdata` | 64 | out | Read beat |
| `ascal_avl_readdatavalid` | 1 | out | Read beat valid |
| `ascal_avl_waitrequest` | 1 | out | High: the command or beat is not taken this clock |

The protocol and the memory window are in the sys-tango README,
[A core that owns the SDRAM](https://github.com/Tango-FPGA/sys-tango#a-core-that-owns-the-sdram).

## Audio

| Port | Width | Dir | Clock | Meaning |
|---|---|---|---|---|
| `AUDIO_L`, `AUDIO_R` | 16 each | out | `CLK_PIX` | Signed samples, taken at 48 kHz |
| `AUDIO_MIX` | 2 | out | any (quasi-static) | With `TANGO_AUDIO_FILTER` or `TANGO_VIDEO_PROC`: stereo mix, 0 none, 1 25%, 2 50%, 3 mono |

There is no `AUDIO_S`.

## Optional port groups

**File upload, `TANGO_IOCTL_UPLOAD=1`** (MiSTer's upload direction, for NVRAM saves). It shares `ioctl_addr` and
`ioctl_index` with the download; the two are never active at once.

| Port | Width | Dir | Clock | Meaning |
|---|---|---|---|---|
| `ioctl_upload` | 1 | in | `CLK_SYS` | An upload is active |
| `ioctl_rd` | 1 | in | `CLK_SYS` | Pulse: the framework samples `ioctl_din` two clocks later, then advances `ioctl_addr` |
| `ioctl_din` | 8 | out | `CLK_SYS` | Your byte at `ioctl_addr` |
| `ioctl_upload_req` | 1 | out | `CLK_SYS` | Present, not acted on. Tie to 0 |
| `ioctl_upload_index` | 8 | out | `CLK_SYS` | Present, not acted on. Tie to 0 |

One upload is at most 2048 bytes. `ioctl_wait` pauses it too.

**Block device, `TANGO_SD=1`** (`TANGO_SD_VDNUM=1..4` drives, default 1). MiSTer's `hps_io` block-device ports,
512-byte blocks, 8-bit data, all in `CLK_SYS`:

| Port | Width | Dir | Meaning |
|---|---|---|---|
| `img_mounted` | VDNUM | in | One clock: drive d's image changed (size 0 = ejected) |
| `img_readonly` | 1 | in | The image is read-only |
| `img_size` | 64 | in | Image size in bytes |
| `sd_lba[d]` | 32 per drive | out | Block address |
| `sd_blk_cnt[d]` | 6 per drive | out | Blocks - 1 |
| `sd_rd`, `sd_wr` | VDNUM each | out | Read / write request |
| `sd_ack` | VDNUM | in | High for the whole transfer |
| `sd_buff_addr` | 14 | in | Byte address in the block buffer |
| `sd_buff_dout` | 8 | in | Byte read from the card |
| `sd_buff_din[d]` | 8 per drive | out | Byte to write to the card |
| `sd_buff_wr` | 1 | in | Write strobe for `sd_buff_dout` |

In firmware-tango `20261103-2` only `FS` save files use these ports, on drive 0. `S` entries cannot mount an image
yet.

**SDRAM pins, `TANGO_SDRAM=1`** (MiSTer's emu names; your own controller):

| Port | Width | Dir | Note |
|---|---|---|---|
| `SDRAM_CLK` | 1 | out | |
| `SDRAM_CKE` | 1 | out | Not connected on this board (tied high on the module) |
| `SDRAM_A` | 13 | out | |
| `SDRAM_BA` | 2 | out | |
| `SDRAM_DQ` | 16 | inout | |
| `SDRAM_DQML`, `SDRAM_DQMH` | 1 each | out | |
| `SDRAM_nCS`, `SDRAM_nCAS`, `SDRAM_nRAS`, `SDRAM_nWE` | 1 each | out | |

The module is a W9825G6KH: 32 MB, 16-bit, 4 banks x 8192 rows x 512 columns.

**Two byte ports into the framework's SDRAM controller, `TANGO_NES_SDRAM=1`** (with `TANGO_VIDEO_ASCAL`):

| Port | Width | Dir | Clock | Meaning |
|---|---|---|---|---|
| `addrA`, `addrB` | 22 each | out | `CLK_SYS` | Byte address (banks 0 and 1) |
| `oeA`, `oeB` | 1 each | out | `CLK_SYS` | Read request |
| `weA`, `weB` | 1 each | out | `CLK_SYS` | Write request |
| `dinA`, `dinB` | 8 each | out | `CLK_SYS` | Write data |
| `doutA`, `doutB` | 8 each | in | `clk_sdram` | Read data, held until that port's next read |
| `clkref` | 1 | out | `CLK_SYS` | High for one clock per slot |
| `sdram_busy` | 1 | in | | High during power-up initialisation |

The request rules, the latency and the SDC lines these ports need are in the sys-tango README,
[The shared SDRAM controller](https://github.com/Tango-FPGA/sys-tango#the-shared-sdram-controller).

## The option word

| Bits | Used by | What |
|---|---|---|
| `status[0]` | your core | Soft reset. The firmware sets it while it applies saved options at core start |
| `status[117:1]` | your core | Your `O`/`T`/`R` entries |
| `status[127:126]` | framework (`TANGO_VIDEO_OPTS`) | Aspect ratio: Original, Full Screen, 4:3, 16:9 |
| `status[125:124]` | framework | Scale: Normal, V-Integer, Narrower HV-Integer, Wider HV-Integer. With `TANGO_VIDEO_ROTATE`: Normal, V-Integer |
| `status[123:122]` | framework | Scanlines: None, 25%, 50%, 75% |
| `status[121:120]` | framework | Reserved |
| `status[119:118]` | framework | Rotation: Normal, CW, CCW (only with `TANGO_VIDEO_ROTATE`) |

With `TANGO_VIDEO_OPTS`, your `CONF_STR` and your RTL stay clear of `status[127:118]`, even the reserved bits.
Without it, the whole word is yours.

**Save settings** writes the 16-byte word to `/config/<name>.CFG`, or `/config/<name>_v<N>.CFG` when the
`CONF_STR` has a `v,N` entry. The firmware loads it at core start.

## CONF_STR entries

Entries are separated by `;`. Entry 0 is the core's name, entry 1 is empty (`"MyCore;;"`), and the menu starts at
entry 2. The table shows what firmware-tango `20261103-2` does with each entry.

| Entry | Syntax | On Tango |
|---|---|---|
| Option | `O[hi:lo],Name,V0,V1,...` or `O[b],...` | Shown with its current value. **A**: next value; **L** / **R** (keys **-** / **=**): previous / next |
| Trigger | `T[b],Name` | Pulses the bit: 1, then 0 |
| Reset | `R[b],Name` | Pulses the bit, then closes the menu |
| Old bit form | `O`, `T`, `R` + one or two of `0-9`, `A-V` (bits 0-31); `o`, `t`, `r` add 32 | As above |
| Page link | `P#,Title` | Opens page `#` (1-9) |
| Page prefix | `P#` before an entry | Puts the entry on page `#` |
| File | `F[S][C][#],EXT[,Text]` | `Text *.EXT` or `Load *.EXT`; opens the file browser in `/games/<name>/` |
| File with save | `FS...` | As `F`, then mounts `/saves/<name>/<rom>.sav` on drive 0 (`TANGO_SD`) |
| Mount | `S#,EXT[,Text]` | Shown; picking it says **Not available yet** |
| Cheats | `C[,Text]` | Always greyed |
| DIP switches | `DIP` | **DIP Switches** page, when the `.mra` has switches |
| Text | `-` or `-,Text` | A blank line, or a centred text line |
| Hide | `H#` / `h#` before an entry | Hidden while `status_menumask[#]` is 1 / 0 (`#` = 0-9, A-F) |
| Grey | `D#` / `d#` before an entry | Greyed while `status_menumask[#]` is 1 / 0 |
| Buttons | `J,Name,...` or `J1,Name,...` | Your button names: joystick bits 4 and up, **Define buttons**, the default map |
| Button defaults | `jn,Name,...` | Names used for the default map instead of the `J` names |
| Version | `V,text` | Shown in **About**. Use `"V,",`BUILD_DATE` |
| Config version | `v,N` | The saved options file becomes `<name>_v<N>.CFG` |
| Ignored | `jp`, `I,...`, `DEFMRA,...`, unknown entries | Not shown |

- **Prefix order:** `H`/`h`/`D`/`d` first, then `P#`, then the entry.
- **Option width:** at most 9 bits. A range `[hi:lo]` needs at least two bits.
- **Values:** an empty value, `[ARC1]` and `[ARC2]` are skipped. A value out of range shows value 0.
- **`F` details:** the `C` flag is parsed but has no effect, and a third field (`Addr`) is not used. The browser also
  shows `.zip` files and opens them as folders.
- **The framework's Video entries:** `` `TANGO_VIDEO_CONF `` expands to the Aspect ratio, Scale and Scanlines entries
  (and Rotation with `TANGO_VIDEO_ROTATE`). `` `TANGO_VIDEO_CONF_P("P1") `` puts them on page 1. Never pass `""`.
- `BUILD_DATE` is defined by the build as `"v<yymmdd>"`. `sys/build_tools/confstr_expand.py <core.v>` prints your
  string with its macros expanded.

## File indices

**`F` entries:** `ioctl_index` = the entry's digit, or its menu position + 1 when it has no digit or has `F0`, plus
64 x the position (from 0) of the file's extension in `EXT`. The index is one byte, so from the fifth extension on
the extension part is lost. Use `F1` to `F9` and compare `ioctl_index[5:0]`.

**Arcade cores (`.mra`):**

| Index | Direction | What |
|---|---|---|
| 0 | download | The ROM: the `.mra`'s `<rom index="0">`, assembled from the zips, md5 checked first. Other `<rom>` indices are not sent |
| 254 | download | The DIP switch word, 8 bytes little-endian, when the `.mra`'s `<switches>` has `<dip>` entries |
| 255 | download | 8 bytes from the `.mra`'s `<cheats>` block, read the way `<switches>` is, when that block has `<dip>` entries |
| `<nvram index>` | download | The saved NVRAM, `/config/nvram/<game>.nvm`, when it exists, at most 2048 bytes |
| `<nvram index>` | upload | The NVRAM read back on **Save settings**, **Reset settings**, **Reboot** or loading another core (`TANGO_IOCTL_UPLOAD`) |

MiSTer uses index 255 for the list of cheat codes chosen on its cheats page. Tango has no cheats page, and the
`<cheat>` entries of a MiSTer `.mra` are not sent. A `<rom>` that uses `<interleave>`, gives a `<part>` its own
`zip=`, or has more than 160 `<patch>` entries is refused, and nothing is sent at index 0.

## Build switches

A core's build script passes these to `sys/board/console138k/build_core.sh` as environment variables:

```
TANGO_VIDEO_ASCAL=1 TANGO_VIDEO_OPTS=1 TANGO_OUT=build/out \
    sys/board/console138k/build_core.sh tango_mycore138 build/mycore.sdc rtl/tango_core_mycore.v rtl/...
```

The arguments are the output name, your core's SDC (or `-` for none), then your core's HDL files. `build_core.sh`
writes the switches as `` `define ``s into a file compiled first. It stops with a message on many combinations that
cannot work, and the framework refuses others when it is compiled; keep to the **Needs** column. Without a switch,
the build is as without the feature.

| Switch | Needs | What it does |
|---|---|---|
| `TANGO_VIDEO_ASCAL=1` | | MiSTer's emu video ports and the scaler, frames in the SDRAM. The framework owns the SDRAM |
| `TANGO_VIDEO_ASCAL_MAXW=`, `_MAXH=` | `TANGO_VIDEO_ASCAL` | Largest active picture (default 256 x 240) |
| `TANGO_VIDEO_DDR3=1` | `TANGO_VIDEO_ASCAL`; not `TANGO_ASCAL_EXT` or `TANGO_DBG` | The scaler's frames in the DDR3; the SDRAM is free |
| `TANGO_VIDEO_OPTS=1` | `TANGO_VIDEO_ASCAL` | The framework's Video page in `status[127:118]` |
| `TANGO_VIDEO_ROTATE=1` | `TANGO_VIDEO_DDR3` | Screen rotation for arcade cores; Rotation entry; arcade Scale entry |
| `TANGO_VIDEO_PROC=1` | `TANGO_VIDEO_ASCAL` | MiSTer's polyphase filters, gamma and shadow masks; implies `TANGO_AUDIO_FILTER`; adds `AUDIO_MIX` |
| `TANGO_AUDIO_FILTER=1` | | MiSTer's audio filter, DC blocker, stereo mix and volume; adds `AUDIO_MIX` |
| `TANGO_VIDEO_F1=1` | `TANGO_VIDEO_ASCAL` | Adds `VGA_F1`; interlaced input is woven, Scanlines off while interlaced |
| `TANGO_ASCAL_EXT=1` | `TANGO_VIDEO_ASCAL`, `TANGO_SDRAM`; not `TANGO_NES_SDRAM` | Your SDRAM controller serves the scaler (`ascal_avl_*`) |
| `TANGO_SDRAM=1` | not with the scaler in the SDRAM (unless `TANGO_ASCAL_EXT`); not `TANGO_NES_SDRAM` | The SDRAM pins (`SDRAM_*`) for your own controller |
| `TANGO_NES_SDRAM=1` | `TANGO_VIDEO_ASCAL`; not `TANGO_SDRAM` | Two byte ports into the framework's SDRAM controller |
| `TANGO_SD=1` [`TANGO_SD_VDNUM=1..4`] | | The block-device ports |
| `TANGO_IOCTL_UPLOAD=1` | | The upload ports |
| `TANGO_VSYNC_ADJUST=1` [`TANGO_VSYNC_DEFAULT=0\|1`] | `TANGO_VIDEO_ASCAL` and `TANGO_VIDEO_PROC` or `TANGO_AUDIO_FILTER` | HDMI output at the core's own frame rate; the default mode at power-up (1 native) |
| `TANGO_HDMI_HTOTAL=1626..1720`, `TANGO_HDMI_VTOTAL=740..790` | both together | The HDMI raster's totals (default 1650 x 750) |
| `TANGO_HDMI_VIC=0\|4` | | The AVI InfoFrame's VIC (default 4) |
| `TANGO_HDMI_PLL=745875\|75600` | | Pixel clock 74.5875 or 75.6 MHz instead of 74.25 MHz |
| `TANGO_HDMI_RETUNE=1` | `TANGO_VSYNC_ADJUST`, `TANGO_HDMI_PLL` | Pixel clock switched at core start between the preset and 74.25 MHz |
| `TANGO_BUILD_DATE=<yymmdd>` | | The date in `BUILD_DATE` (default today). Also changes placement |
| `TANGO_SYN_RETIME=1` | | Gowin's retiming, timing-driven synthesis, maximum place-and-route effort, hold fixing |
| `TANGO_EXTRA_CST=<file>` | | Placement constraints, `INS_LOC` lines only |
| `TANGO_DBG=1` | not `TANGO_VIDEO_DDR3` | Debug build: the link's state as blocks at the top left. Off by default |
| `TANGO_PRESET_STATUS=<hex>` | | The option word at power-up, for tests over JTAG without the firmware |
| `TANGO_VPROC_PRESET="<args>"` | `TANGO_VIDEO_PROC` or `TANGO_AUDIO_FILTER`, `TANGO_FILTERS_ROOT` | A compiled-in filter load, for tests over JTAG without the firmware |
| `TANGO_ASCAL_SRC=vhdl` | `TANGO_VIDEO_ASCAL` | Build the scaler from VHDL with Gowin instead of the GHDL netlist. Not recommended |
| `TANGO_VIDEO_FB=1` | | An earlier block-RAM frame buffer path. New cores use `TANGO_VIDEO_ASCAL` |
| `TANGO_OUT=<dir>` | | Output folder (`<dir>/<name>/impl/pnr/<name>.fs`) |
| `GOWIN_HOME=<dir>` | | The Gowin installation, the folder that holds `IDE/` (default `~/gowin`) |

Leave `TANGO_DBG`, `TANGO_PRESET_STATUS` and `TANGO_VPROC_PRESET` unset for a build you release.

The two templates' card builds use:

| Template | Switches |
|---|---|
| console-template-tango | `TANGO_VIDEO_ASCAL=1 TANGO_VIDEO_DDR3=1 TANGO_VIDEO_OPTS=1 TANGO_VIDEO_PROC=1 TANGO_VIDEO_ASCAL_MAXW=384 TANGO_VSYNC_ADJUST=1 TANGO_VSYNC_DEFAULT=0` |
| arcade-template-tango | `TANGO_VIDEO_ASCAL=1 TANGO_VIDEO_DDR3=1 TANGO_VIDEO_OPTS=1 TANGO_VIDEO_PROC=1 TANGO_VIDEO_ASCAL_MAXW=288 TANGO_IOCTL_UPLOAD=1 TANGO_VIDEO_ROTATE=1` |

## Clock constraints

The board SDC declares `clk` (50 MHz), `clk27`, `clk_pix` (74.25 MHz), `clk_ser` (371.25 MHz), `clk48`, `spi_sck`
and `clk_audio`. A core with clocks of its own passes an SDC as the second argument of `build_core.sh`. That SDC
carries the build's only `set_clock_groups -asynchronous` line: the board SDC's line, copied whole on one line, with
one `-group` of your own added at the end. The board SDC's line is:

```
set_clock_groups -asynchronous -group [get_clocks {clk}] -group [get_clocks {clk27}] -group [get_clocks {clk_ser clk_pix}] -group [get_clocks {clk48}] -group [get_clocks {spi_sck}] -group [get_clocks {clk_audio}]
```

Keep it on one line: `build_core.sh` finds and extends the line that starts with `set_clock_groups`.

When the framework's SDRAM controller is built (the scaler's frames in the SDRAM, or `TANGO_NES_SDRAM`), the line
must also name `clk_sdram`: add `-group [get_clocks {clk_sdram}]`, or, for a core that uses ports A and B, put
`clk_sdram` in your core's group and add the `set_max_delay` lines from the sys-tango README,
[Timing constraints](https://github.com/Tango-FPGA/sys-tango#timing-constraints). DDR3 builds add `memory_clk` and
`clk_x1` to the line themselves.

## Not provided

- `joystick_2` to `joystick_5`, analogue sticks, paddles, spinners, `ps2_mouse`, keyboards behind a hub.
- `status_set`, `RTC`, `TIMESTAMP`.
- `DDRAM_*` for a core's own use.
- `LED_*`, `BUTTONS`, `UART`, `USER_IO`, `ADC`, `AUDIO_S`.
- Pins of a core's own, apart from the SDRAM module's (`TANGO_SDRAM`).

This page is written from the released source. Build switches and ports that no released core uses have not been
tested on the board for this page.
