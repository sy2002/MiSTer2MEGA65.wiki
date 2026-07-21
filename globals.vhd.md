Every MiSTer2MEGA65 (M2M) core is built from the same handful of porter-editable
files, and two of them look, at first glance, like they do the same job: they
are both full of constants, they both have a `DO NOT TOUCH` region, and they
both live in `CORE/vhdl/`. Those two files are `config.vhd` and `globals.vhd`.
Beginners routinely put a setting in the wrong one, then wonder why the menu
ignores it or why synthesis fails. The confusion is worth clearing up once,
properly, because the two files are read by completely different machinery at
completely different times.

`config.vhd` is a table that the running firmware reads. It holds everything the
*user* sees and everything the on-screen menu *does*: the menu items, the help
screens, the reset behaviour, whether settings are saved to the SD card. The
companion article [[config.vhd Switches and Settings]] is entirely about it.

`globals.vhd` is different. It holds the hard, structural facts about your core —
the exact frequency of its clock, the size of its picture, the layout of its
memory, the identity of its devices, the coefficients of its audio filter. These
are not things a user toggles at runtime. They are things the *hardware* is built
around, decided once, frozen into the FPGA bitstream. And `globals.vhd` has one
property that no other file in M2M shares, which is the reason it deserves its
own article: it is read **twice by two different toolchains** — once by the FPGA
compiler that builds the hardware, and once by a shell script that builds the
QNICE firmware — so that both sides of the machine agree on the same numbers.

**`globals.vhd` is the single VHDL package where a porter declares the immutable, structural truths about a core — its clock speed, screen geometry, memory map, device IDs, ROM loaders and audio filter — and it is unique among M2M's files because those declarations are consumed at build time by two independent toolchains, keeping the FPGA hardware and the QNICE firmware locked to one source of truth.**

This article walks the file top to bottom, section by section, and dissects the
*real* `globals.vhd` of the three reference cores — the Commodore 64
(`C64MEGA65`), the Amiga 500 (`AExp`) and the Game Boy / Game Boy Color
(`gbc4mega65`) — to show what each constant actually controls and how far the
choices can range.

> **Who this is for.** You can read a VHDL `constant` declaration and you know
> roughly what "the FPGA bitstream" is. You do *not* need to know M2M's internals:
> every framework term (QNICE, the Shell, the OSM, ascal, HyperRAM windows, clock
> enables) is explained as it appears, with links to the deep-dive articles. If
> you have not yet met the framework at all, read [[1. What is MiSTer2MEGA65]]
> first.

---

# Part 1 — Two readers, one file

Before we touch a single constant, internalise the one idea that makes the whole
file make sense: **`globals.vhd` is consumed at build time; `config.vhd` is
consumed at run time.** Get that distinction and every "which file does this go
in?" question answers itself.

## 1.1 Build time versus run time

A VHDL `constant` is not a variable. It has no existence when the core is
running — it is a value the compiler substitutes *while it is turning your VHDL
into a circuit*. That compile step is called **elaboration**: the point where the
tool expands every entity, binds every `generic` (a compile-time parameter passed
into a hardware block, like a template argument), and works out how big each
memory has to be. By the time the bitstream exists, the constants are gone; only
the sized RAMs, wired-up devices and counters they produced remain.

`config.vhd` is the opposite. Its constants *are* compiled into the bitstream —
but into a small read-only memory (a "config ROM"). At **run time**, the QNICE
Shell — the framework's helper CPU running its menu-and-file-browser firmware;
see [[QNICE and the Shell ROM (m2m-rom.asm)]] — reads that ROM through a
device window and turns the values into live behaviour. That is why the sister
article can open with "`config.vhd` is a read-only table for the Shell." It is
data, read by software, while the machine runs.

So the two files answer two different questions:

| File | Answers the question | Read by | When |
| --- | --- | --- | --- |
| `globals.vhd` | *What is this core physically made of?* | the FPGA toolchain **and** the firmware build script | at build time |
| `config.vhd` | *What should the running core do and show?* | the QNICE Shell firmware | at run time |

The Ultimate Porting Guide compresses the same split into a single phrase worth
memorising: **`config.vhd` is everything the user sees; `globals.vhd` is
everything the hardware needs to know** (see [[The Ultimate MiSTer2MEGA65 Porting Guide]], Phase 7).

## 1.2 The "read twice" property

Here is the part that is genuinely special. `globals.vhd` is a VHDL file, so of
course Vivado (the FPGA toolchain) reads it. But it is *also* scraped, as plain
text, by `CORE/m2m-rom/make_rom.sh` — the script that assembles the QNICE Shell
ROM. That script uses `awk` to pull a few counts straight out of the VHDL source
and emit matching QNICE assembly, so the firmware reserves exactly as many
file-handle slots as the hardware has virtual drives, ROM loaders and so on. We
dissect that mechanism in detail in **Part 9**; for now just hold the picture:

```mermaid
flowchart TD
    G["CORE/vhdl/globals.vhd<br/>(compile-time constants)"]
    C["CORE/vhdl/config.vhd<br/>(runtime data table)"]

    G -->|"Vivado reads the VHDL"| V["Elaboration:<br/>binds generics, wires devices, sizes RAMs"]
    G -->|"make_rom.sh scans the text with awk"| M["Generated QNICE assembly:<br/>globals.asm, shell_fhandles.asm"]
    V --> HW["FPGA bitstream:<br/>sized RAMs, wired devices, clock counters"]
    M --> ROM["QNICE Shell ROM (built into the bitstream)"]

    C --> CROM["Config ROM in the bitstream"]
    CROM -->|"read over device 0x0002 while running"| SHELL["QNICE Shell firmware"]
```

The consequence is a discipline you will feel throughout the file: because two
toolchains read the same declarations, the two halves of the machine can never
disagree about how many drives exist or how big the cartridge pool is. There is
one source of truth, and it is this file.

## 1.3 A map of the file

Open any core's `globals.vhd` and you will find the same sections in the same
order. This article follows that order:

| Section (`globals.vhd`) | Constants | Covered in |
| --- | --- | --- |
| QNICE firmware | `QNICE_FIRMWARE*` | Part 2 |
| Clock speed(s) | `CORE_CLK_SPEED`, `BOARD_CLK_SPEED`, `QNICE_CLK_SPEED` | Part 3 |
| Video mode | `VGA_DX/DY`, `FONT_*`, `CHARS_*`, `VRAM_ADDR_WIDTH` | Part 4 |
| Video fitting | `VGA_STD_SYNC`, `HDMI_VIEW` | Part 5 |
| Audio filters | `audio_*` | Part 6 |
| Core devices | `C_DEV_*` | Part 7 |
| HyperRAM map | `C_HMAP_*` | Part 8 |
| Virtual drives + ROM/cartridge loaders | `C_VDNUM`, `C_VD_*`, `C_CRTROMS_*` | Part 9 |

Everything above the file's audio section is video- and system-facing; everything
below is QNICE- and memory-facing. Let us start at the top.

---

# Part 2 — The firmware switch: which brain boots

The very first constant block chooses which program the framework's helper CPU
runs. It is the simplest section in the file, which makes it the perfect place to
learn the pattern every later section repeats: *a constant in `globals.vhd`
becomes a `generic`, which sizes or wires a piece of hardware at elaboration.*

## 2.1 QNICE, in one paragraph

M2M has no ARM chip and no Linux — unlike MiSTer, everything runs in the FPGA. To
replace the services MiSTer offloads to its Linux host (the menu, the file
browser, disk mounting, settings), M2M embeds a small 16-bit soft-CPU called
**QNICE** and runs firmware on it called the **Shell**. QNICE's program lives in
an on-chip **Block ROM** (a small FPGA memory whose contents are loaded from a
file when the bitstream is built). The whole subsystem has its own article,
[[QNICE and the Shell ROM (m2m-rom.asm)]]; here we only care about *which file*
fills that ROM.

## 2.2 The two choices

```vhdl
constant QNICE_FIRMWARE_MONITOR   : string  := "../../../M2M/QNICE/monitor/monitor.rom";    -- debug/development
constant QNICE_FIRMWARE_M2M       : string  := "../../../CORE/m2m-rom/m2m-rom.rom";         -- release

-- Select firmware here
constant QNICE_FIRMWARE           : string  := QNICE_FIRMWARE_M2M;
```

(`globals.vhd:29-33`, identical in all four repos.) Two candidate paths are
named, and `QNICE_FIRMWARE` picks one:

- **`QNICE_FIRMWARE_M2M`** points at `m2m-rom.rom`, the release Shell — the
  self-contained firmware that draws the menu and browses files. This is the
  default, and what a shipping core always uses.
- **`QNICE_FIRMWARE_MONITOR`** points at `monitor.rom`, the bare QNICE **Monitor**
  (QNICE's minimal built-in operating system). You select it only while developing
  the firmware *itself*: with the Monitor in the ROM you can push new QNICE code
  into RAM over the JTAG serial console and iterate without re-running synthesis.
  The two-switch development loop this enables is explained in
  [[QNICE and the Shell ROM (m2m-rom.asm)]], Part 3.

## 2.3 How the string becomes hardware

Follow the constant and you see the whole "constant to hardware" pattern in
miniature. `QNICE_FIRMWARE` is handed to the QNICE SoC as a generic
(`M2M/vhdl/qnice_wrapper.vhd:198`):

```vhdl
   QNICE_SOC : entity work.QNICE
      generic map (
         G_FIRMWARE              => QNICE_FIRMWARE,
```

which passes it down to the Block ROM as the *file to read at elaboration*
(`M2M/vhdl/QNICE/qnice.vhd:296-303`):

```vhdl
   rom : entity work.BROM
      generic map (
         FILE_NAME            => G_FIRMWARE
      )
```

Inside `block_rom.vhd`, that file name is read *while the bitstream is being
built* and its lines become the ROM's initial contents — there is no runtime
load. So `QNICE_FIRMWARE` is a genuinely structural decision: it selects, at
build time, which program is physically baked into the FPGA. Change the constant,
and you must rebuild the bitstream for it to take effect.

Note the pattern, because Parts 3–9 are all variations on it: a `globals.vhd`
constant flows into a `generic map`, and the `generic` shapes hardware during
elaboration. Keep `QNICE_FIRMWARE` at `QNICE_FIRMWARE_M2M` unless you are
actively debugging the Shell.

---

# Part 3 — Clock speeds: announce, do not generate

The next block declares the core's clock frequencies. This is the section that
trips up the most porters, because of one counter-intuitive fact:

> **`globals.vhd` does not *make* any clock. It only *announces*, to the exact
> Hertz, a frequency that is generated elsewhere.**

The clock itself is produced by an **MMCM** (Xilinx "Mixed-Mode Clock Manager" —
the FPGA block that synthesises one frequency from another) inside
`CORE/vhdl/clk.vhd`. `CORE_CLK_SPEED` is merely a number that *records* what that
MMCM was told to produce, so that counters elsewhere in the design know the true
rate. If `clk.vhd` and this constant disagree, the constant is simply wrong, and
timing drifts. The wider clocking story — the MMCM, the domains, and crossing
between them — is the subject of [[Clocking and Clock Domain Crossing]]; §1.4
there is specifically about hitting the frequency to the Hertz.

## 3.1 The three system constants

```vhdl
-- @TODO: Your core's clock speed
constant CORE_CLK_SPEED       : natural := 54_000_000;   -- @TODO YOURCORE expects 54 MHz

-- System clock speed (crystal that is driving the FPGA) and QNICE clock speed
-- !!! Do not touch !!!
constant BOARD_CLK_SPEED      : natural := 100_000_000;
constant QNICE_CLK_SPEED      : natural := 50_000_000;   -- a change here has dependencies in qnice_globals.vhd
```

(`globals.vhd:44-49`.) Only `CORE_CLK_SPEED` is yours to set. `BOARD_CLK_SPEED`
(the 100 MHz crystal driving the FPGA) and `QNICE_CLK_SPEED` (50 MHz) are marked
`Do not touch` for good reason, explained below.

## 3.2 Where `CORE_CLK_SPEED` flows, and why exactness matters

`CORE_CLK_SPEED` announces the frequency of `main_clk`, the clock your core runs
on. The framework feeds the number into two of its own blocks, and hands it to
your core as a port.

Inside the framework it sizes time-based counters. The joystick debouncer
(`M2M/vhdl/framework.vhd:506-509`) receives it as `CLK_FREQ` so that its
"how long must the input be stable" counter measures real milliseconds; the
keyboard scanner receives it as `clk_main_speed_i` (`framework.vhd:557-560`) to
derive its scan and repeat timing. The keyboard block even documents *why the
constant exists* (`M2M/vhdl/controllers/M65/matrix_to_keynum.vhdl:179-184`):

```vhdl
  -- The clock_frequency of the system is not changing very often. At some cores that switch between
  -- PAL and NTSC, it is for example changing. Therefore we can do the following math combinatorially
  -- as long as we constrain it correctly in the XDC file ...
  -- As long as the core only uses one clock frequency, then Vivado will be able to treat everything
  -- here as constants and optimize away any logic ...
```

Your core also receives it, as the `clk_main_speed_i` port on `entity main`
(`CORE/vhdl/main.vhd:26-28`). In the template's demo core this port is declared
but unused — the democore has no derived clocks. Real cores use it, and the C64
shows exactly why exactness "down to the actual Hertz" is not a stylistic nicety.

**The drift mechanism, concretely.** A retro core often has to synthesise a slow
clock enable from a fast clock. (A **clock enable**, or CE, is a one-cycle "tick"
that gates a fast clock down to a slower effective rate, instead of making a
second real clock.) The clean way to make an *exact* average tick rate is a
fractional accumulator: every fast cycle you add the target rate, and whenever the
sum overflows the announced clock speed you emit a tick and subtract. The C64 does
precisely this to run its 1541 disk drive
(`C64MEGA65/CORE/vhdl/main.vhd:2145-2172`, abridged):

```vhdl
   -- 16 MHz chip enable ... Uses a counter to compensate for clock drift,
   -- because the input clock is not exactly at 32 MHz
   msum    := clk_main_speed_i;
   nextsum := iec_dce_sum + 16000000;
   ...
     if nextsum >= msum then
       iec_dce_sum  <= nextsum - msum;
       iec_drive_ce <= '1';
```

This emits, on average, exactly `16_000_000` ticks for every `clk_main_speed_i`
fast cycles. If `clk_main_speed_i` does not equal the real MMCM output, that ratio
is off by the same error — and the 1541's timing shifts enough to break
fastloaders. That is the whole reason the reference cores announce deliberately
odd, non-round numbers:

```vhdl
constant CORE_CLK_SPEED       : natural := 28_375_000;   -- AExp: the MMCM's real output (-5.6 ppm vs ideal)
constant CORE_CLK_SPEED       : natural := 33_556_548;   -- gbc4mega65: real output (+63 ppm vs ideal)
```

(`AExp/CORE/vhdl/globals.vhd:49`; `gbc4mega65/CORE/vhdl/globals.vhd:50`.) Those
are not the datasheet-ideal frequencies; they are what each core's `clk.vhd`
actually produces, transcribed to the Hertz. **ppm** here means parts per
million — the tiny residual error between the MMCM's real output and the ideal
target. When you retune `clk.vhd`, you must update this constant to match.

The C64 also shows the multi-speed pattern: it declares both a PAL and an NTSC
frequency and selects one, because switching region changes the master clock
(`C64MEGA65/CORE/vhdl/globals.vhd:47-50`):

```vhdl
constant CORE_CLK_SPEED_PAL   : natural := 31_527_778;   -- Will lead to a C64 clock of 985,243 Hz
constant CORE_CLK_SPEED_NTSC  : natural := 32_727_264;
constant CORE_CLK_SPEED       : natural := CORE_CLK_SPEED_PAL;
```

## 3.3 The two "do not touch" clocks

`BOARD_CLK_SPEED` (100 MHz) is consumed where the framework must convert
milliseconds to cycles: the reset manager uses it to time the long-press
threshold that triggers a full reset (`M2M/vhdl/reset_manager.vhd:86`), and the
HyperRAM arbiter uses it for its fairness timing (`framework.vhd:685-690`). It is
the physical crystal frequency; changing the number without changing the board
would just make every derived duration wrong.

`QNICE_CLK_SPEED` (50 MHz) carries the warning `a change here has dependencies in
qnice_globals.vhd`. The reason is that the *same* number is declared a second time
inside the QNICE SoC's own package (`M2M/vhdl/QNICE/qnice_globals.vhd:16`), and
other constants there are hand-tuned to it — most sharply the UART baud divisor:

```vhdl
constant UART_DIVISOR          : natural  := 27; -- ... as long as we are using SLOW_CLOCK with 50 MHz
```

`27` is correct only at 50 MHz. Change `QNICE_CLK_SPEED` and you silently corrupt
the 115200-baud JTAG debug console and every other 50 MHz-derived timing —
including the virtual-drive write-back timer, which measures its two-second
anti-thrashing delay as `2 * QNICE_CLK_SPEED` clock cycles
(`M2M/vhdl/vdrives.vhd:345-348`). Leave both of these alone.

## 3.4 One core adds a fourth: `VIDEO_CLK_SPEED`

The Game Boy core declares one more clock constant that the template does not
have (`gbc4mega65/CORE/vhdl/globals.vhd:52-54`):

```vhdl
-- lcd.v runs at exactly twice the machine clock on both clock-generator legs.
constant VIDEO_CLK_SPEED      : natural := 2 * CORE_CLK_SPEED;
```

It exists purely as a convenience for the video-fitting section we reach in
Part 5: the Game Boy's pixel clock is twice its machine clock, and one of the
video helpers needs to be told that pixel-clock frequency. It is a good
illustration of the file's philosophy — when a core needs another exact number,
it declares one, right next to the clock it is derived from. Nothing stops you
adding your own; the framework only *requires* the three system constants above.

---

# Part 4 — The picture, and the canvas the menu is drawn on

The video section declares how big the core's picture is — and, through the same
numbers, how big the on-screen menu's character grid is. The **OSM** (On-Screen
Menu) is the overlay the Shell draws on top of your core's picture: the menu, the
file browser, the help screens. It is not a bitmap; it is a grid of fixed-size
character cells, and `globals.vhd` is where that grid's dimensions are decided.

## 4.1 `VGA_DX` and `VGA_DY` — the OSM canvas

```vhdl
constant VGA_DX               : natural := 720;
constant VGA_DY               : natural := 576;
```

(`globals.vhd:59-60`.) The template comment calls these "the size of the core's
target output post scandoubler." That description is a useful first
approximation, but the Amiga core's comment states the more precise truth
(`AExp/CORE/vhdl/globals.vhd:61-73`): `VGA_DX`/`VGA_DY` are **the OSM canvas** —
the pixel rectangle the firmware lays all its overlay content into — *not* a
measured video active area. (A **scandoubler** is the logic that doubles a retro
core's ~15 kHz line rate to the ~31 kHz a VGA monitor expects; "post
scandoubler" only *happens* to equal the canvas when a core's doubled output and
its chosen canvas are the same size.)

Why does the distinction matter? Because this single pair of constants feeds
*both* output pipelines and is used inside each one purely to size the OSM.
`framework.vhd:865-876` passes `VGA_DX`/`VGA_DY` into one `av_pipeline`, which
fans them into the analog path and the digital path alike; each ends at
`vga_osm.vhd`, which derives its character grid from them and only ever draws
inside the `VGA_DX × VGA_DY` box. The digital (HDMI) path additionally carries a
hard constraint you must respect (`M2M/vhdl/av_pipeline/digital_pipeline.vhd:287-291`):

```vhdl
hdmi_shift <= hdmi_video_mode.H_PIXELS - integer(G_VGA_DX);
```

With the 720-wide HDMI modes, `H_PIXELS = 720`, so pinning `VGA_DX = 720` makes
this shift zero. A *larger* `VGA_DX` drives `hdmi_shift` negative into a `natural`
port and breaks the HDMI overlay. This is exactly why the Amiga core pins
`VGA_DX` to 720 and warns against enlarging it. The deep treatment of both
pipelines is in [[Video Pipeline]] (§2.5 on the clock enables tied to this
canvas, §3.4 on the four-file wiring map).

## 4.2 `FONT_*` and the derived grid

```vhdl
constant FONT_FILE            : string  := "../font/Anikki-16x16-m2m.rom";
constant FONT_DX              : natural := 16;
constant FONT_DY              : natural := 16;

constant CHARS_DX             : natural := VGA_DX / FONT_DX;
constant CHARS_DY             : natural := VGA_DY / FONT_DY;
constant CHAR_MEM_SIZE        : natural := CHARS_DX * CHARS_DY;
constant VRAM_ADDR_WIDTH      : natural := f_log2(CHAR_MEM_SIZE);
```

(`globals.vhd:89-97`.) `FONT_DX`/`FONT_DY` are the size of one character cell, so
dividing the canvas by the cell size gives the grid. The derived constants then
cascade:

```
VGA_DX / FONT_DX  ->  CHARS_DX        (columns)
VGA_DY / FONT_DY  ->  CHARS_DY        (rows)
CHARS_DX * CHARS_DY ->  CHAR_MEM_SIZE (total cells)
f_log2(CHAR_MEM_SIZE) -> VRAM_ADDR_WIDTH (address bits)
```

`f_log2` (from the QNICE tools package, `use work.qnice_tools.all` at
`globals.vhd:14`) returns the number of address bits needed to index that many
words — the smallest `i` with `2**i >= CHAR_MEM_SIZE`. That single number,
`VRAM_ADDR_WIDTH`, is the one that actually reaches hardware from this group: it
sizes the two OSM **VRAM**s (the overlay's *screen RAM*, one word per character
cell — one instance clocked for the analog read side, one for the HDMI side) at
`av_pipeline.vhd:648-691`, and trims the QNICE address bus that writes into them.
`CHARS_*` and `CHAR_MEM_SIZE` are intermediates; the framework recomputes its own
copies locally where it needs them.

Picture the whole relationship for the template's 720×576 canvas:

```
VGA_DX = 720 px  (= 45 x FONT_DX)
<--------------------------------------->
+-----------------------------------------+
| +--+ +--+ +--+                    +--+  |
| |  | |  | |  |   . . .            |  |  |
| +--+ +--+ +--+                    +--+  |
|                                         |
|   45 x 36 = 1620 character cells,       |
|   each FONT_DX x FONT_DY = 16 x 16 px   |
|                                         |
|   . . .                                 |
+-----------------------------------------+

VGA_DY = 576 px  =  36 x FONT_DY   (the box height, top to bottom)

CHARS_DX = VGA_DX / FONT_DX = 720 / 16 = 45
CHARS_DY = VGA_DY / FONT_DY = 576 / 16 = 36
```

## 4.3 The three cores, by the numbers

Every reference core keeps `FONT_DX = FONT_DY = 16`, so the grid is just the
canvas divided by 16:

| Core | `VGA_DX × VGA_DY` | Character grid | `VRAM_ADDR_WIDTH` |
| --- | --- | --- | --- |
| template / Amiga | 720 × 576 | 45 × 36 | 11 |
| C64 | 720 × 540 | 45 × 33 | 11 |
| Game Boy | 512 × 448 | 32 × 28 | 10 |

Two details reward a second look. The C64's height, 540, is not a multiple of 16:
`540 / 16 = 33.75`, truncated to 33 rows, so the bottom twelve raster lines fall
outside the last full menu row — a deliberate choice explained in that core's
comment. And the Game Boy's smaller 512 × 448 canvas is the only one whose cell
count drops below 1024, taking `VRAM_ADDR_WIDTH` down to 10; every 720-wide core
lands on 11.

## 4.4 A compact font: an 8×8 strike in a 16×16 cell

`FONT_DX`/`FONT_DY` describe the logical *cell*; the bitmap actually stored in the
ROM is a separate matter called the **strike**. The framework's default strike is
a true 16×16 (`Anikki-16x16-m2m.rom`). The Game Boy and Amiga cores instead point
`FONT_FILE` at a compact 8×8 strike while keeping the 16×16 cell
(`gbc4mega65/CORE/vhdl/globals.vhd:101`, `AExp/CORE/vhdl/globals.vhd:78`):

```vhdl
constant FONT_FILE            : string  := "../font/Anikki-8x8-m2m.rom";
constant FONT_DX              : natural := 16;
constant FONT_DY              : natural := 16;
```

This only works with a matching OSM renderer that expands each native 8×8 glyph
into the 16×16 cell as a 2×2 block at full size, and renders the smaller integer
cell sizes (15 down to 8 pixels) with sharpened bilinear coverage — so the menu
stays crisp at reduced cell sizes, without the blockiness a downscaled 16×16
strike would show. That renderer is *not* part of the stock framework: the
upstream `M2M/vhdl/av_pipeline/vga_osm.vhd` reads a 16×16 strike and nothing else.
The Game Boy and Amiga cores get the 8×8 behaviour by carrying a modified
`vga_osm.vhd` in their own `M2M/` copy — the "AExp OSM Scaling renderer", flagged
as a deviation in each core's `doc/m2m/exceptions.md`. So a compact font is a
two-part change: point `FONT_FILE` at the 8×8 strike *and* swap in the scaling
renderer; with the stock renderer an 8×8 strike renders as garbage. The Game Boy
uses this to fit its menu into its smaller 512×448 canvas; the Amiga adopts the
same compact strike at the full 720×576 canvas. If you are not changing the OSM font, leave
all three constants at their template values.

---

# Part 5 — Shaping the picture on the wire

Two optional records let a core reshape how its picture reaches the monitor —
one for analog VGA, one for digital HDMI. Both ship in the template at
backward-compatible defaults that do nothing, so a core that ignores them behaves
exactly as it always did. When a core *does* set them, they solve real
display-compatibility problems. The Game Boy core exercises both, and is our
worked example throughout this part. The full pipeline mechanics live in
[[Video Pipeline]]; here we focus on the two `globals.vhd` records that steer
them.

## 5.1 `VGA_STD_SYNC` — relabelling the analog sync pulses

```vhdl
constant VGA_STD_SYNC         : vga_sync_reshaper_cfg_t := C_VGA_SYNC_RESHAPER_OFF;
```

(`globals.vhd:69`.) To understand this you need three terms. Every video line and
frame is bracketed by a **sync pulse** — a brief `HS` (horizontal) or `VS`
(vertical) signal that tells the monitor "new line" / "new frame." Each pulse has
a **width** (how long it lasts) and a **polarity** (whether its active level is
high or low). Some monitors *classify* an incoming signal — deciding whether to
treat it as a sharp PC "VGA" source or a softened consumer-TV source — purely from
the width-and-polarity *signature* of these pulses.

That classification is the problem `VGA_STD_SYNC` solves. It configures an
optional **sync reshaper** that, in Standard-VGA mode only, rewrites the `HS`/`VS`
pulse widths and polarities to a chosen profile **while leaving the raster
geometry and frame timing completely untouched** — same edges, same line and
frame periods, only the pulse shape relabelled. The default,
`C_VGA_SYNC_RESHAPER_OFF`, is an exact wire-through: when it is selected the
reshaper logic is not even synthesised.

To switch it on you build a config from a preset and a clock, using the helper in
`video_modes_pkg.vhd`:

```vhdl
constant VGA_STD_SYNC : vga_sync_reshaper_cfg_t :=
   make_vga_sync_reshaper_cfg(C_VGA_SYNC_DMT_640X480_60, VIDEO_CLK_SPEED);
```

`make_vga_sync_reshaper_cfg(preset, video_clk_hz)` takes a **DMT** preset (VESA
"Display Monitor Timings" — the standard PC-monitor timing tables) that gives the
pulse widths in *pixels at a reference pixel clock*, and converts the horizontal
width into a count of *your* video-clock cycles. That is why it needs the pixel
clock: the pulses are measured in the video clock domain, so it must be told that
frequency. Three DMT presets ship — `C_VGA_SYNC_DMT_640X480_60`,
`C_VGA_SYNC_DMT_800X600_60`, `C_VGA_SYNC_DMT_1024X768_60`.

**The Game Boy example.** Its scandoubled 512 × 448 raster is timing-close to a
consumer-TV format, so some VGA monitors mistake it for TV and engage overscan
instead of a crisp pixel-exact display. The core defeats that
(`gbc4mega65/CORE/vhdl/globals.vhd:74-79`) by relabelling the syncs with the
VESA 640×480@60 signature — 96-pixel `HS` at 25.175 MHz, negative polarity — so
the monitor classifies the input as PC VGA. Note it passes `VIDEO_CLK_SPEED`
(the pixel clock, twice the machine clock — recall Part 3.4), not
`CORE_CLK_SPEED`, precisely because the pulses are counted in the video clock.
See [[Video Pipeline]] §4.5 for how the reshaper sits in the analog path.

## 5.2 `HDMI_VIEW` — fitting the HDMI picture, and sizing it

```vhdl
constant HDMI_VIEW            : hdmi_view_cfg_t := C_HDMI_VIEW_LEGACY;
```

(`globals.vhd:86`.) HDMI is fixed-resolution: the framework's polyphase scaler
**ascal** always fills a standard mode such as 720p, so the core's picture has to
be fitted into a rectangle inside that frame. `HDMI_VIEW` describes that
rectangle. It actually holds *two* fits plus a set of sizes:

- `UNCROPPED` — the fit used while the menu's zoom/crop toggle is **off**;
- `CROPPED` — the fit used while it is **on**;
- `CROPPED_SIZES` — four rational fractions that can further shrink the cropped
  rectangle at runtime.

The default, `C_HDMI_VIEW_LEGACY`, reproduces M2M's historical per-mode placement
exactly (pixel-for-pixel), so upgrading the framework changes nothing until you
opt in. You build a non-default view with:

```vhdl
constant HDMI_VIEW : hdmi_view_cfg_t :=
   make_hdmi_view_cfg(uncropped_fit, cropped_fit, cropped_sizes);
```

The fit presets are aspect-ratio descriptors: `C_HDMI_FIT_LEGACY`,
`C_HDMI_FIT_FULL_FRAME`, and the aspect family `C_HDMI_FIT_1_1`, `C_HDMI_FIT_4_3`,
`C_HDMI_FIT_5_4`, `C_HDMI_FIT_8_7`, `C_HDMI_FIT_10_9`, `C_HDMI_FIT_16_9`. Crucially
the fit describes the *physical* picture shape, so the framework derives the right
rectangle even for HDMI modes with non-square encoded pixels (720×480 and 720×576
are 4:3 despite their pixel counts). The size fractions come from
`make_hdmi_scale(numerator, denominator)` — a fraction of at most 1 (a value
above 1 is a compile-time error) — with `C_HDMI_SCALE_FULL` meaning 1/1, i.e.
100%. Your core drives a 2-bit output, `qnice_hdmi_view_size_o`, that selects
which of the four `CROPPED_SIZES` slots is active; it applies only to the cropped
view. When every slot is full size, the framework elides the selector logic
entirely at elaboration.

**The Game Boy example.** Its "Aspect Ratio & Size" menu is built entirely from
this one record (`gbc4mega65/CORE/vhdl/globals.vhd:87-94`):

```vhdl
constant HDMI_VIEW            : hdmi_view_cfg_t :=
   make_hdmi_view_cfg(
      C_HDMI_FIT_4_3,
      C_HDMI_FIT_10_9,
      (0 => C_HDMI_SCALE_FULL,
       1 => make_hdmi_scale(9, 14),
       2 => make_hdmi_scale(4, 5),
       3 => C_HDMI_SCALE_FULL));
```

Read it against the menu:

- **UNCROPPED = 4:3** — the whole Super Game Boy canvas fitted to a 4:3
  television ("Super Game Boy Style", zoom/crop off).
- **CROPPED = 10:9** — the borderless 160 × 144 handheld LCD, whose real aspect is
  10:9 (zoom/crop on).
- **CROPPED_SIZES** — three visible handheld sizes: Full (slot 0, 1/1), Small
  (slot 1, 9/14 ≈ 64%), Medium (slot 2, 4/5 = 80%). Slot 3 is a safe full-size
  fallback.

Blowing a 160 × 144 handheld picture up to fill a 720p screen is overwhelming;
the smaller fractions re-create the modest size of the original device. The menu
item drives `qnice_zoom_crop_o` (crop on/off) and `qnice_hdmi_view_size_o` (which
size slot), and the framework precomputes every rectangle at elaboration so the
runtime hardware is just a multiplexer. [[Video Pipeline]] §5.1 walks the crop,
the fit and the sizes through the pipeline end to end.

---

# Part 6 — Audio filters

The last of the AV constants is a block of audio-filter coefficients:

```vhdl
constant audio_flt_rate : std_logic_vector(31 downto 0) := std_logic_vector(to_signed(7056000, 32));
constant audio_cx       : std_logic_vector(39 downto 0) := std_logic_vector(to_signed(4258969, 40));
constant audio_cx0      : std_logic_vector( 7 downto 0) := std_logic_vector(to_signed(3, 8));
constant audio_cx1      : std_logic_vector( 7 downto 0) := std_logic_vector(to_signed(2, 8));
constant audio_cx2      : std_logic_vector( 7 downto 0) := std_logic_vector(to_signed(1, 8));
constant audio_cy0      : std_logic_vector(23 downto 0) := std_logic_vector(to_signed(-6216759, 24));
constant audio_cy1      : std_logic_vector(23 downto 0) := std_logic_vector(to_signed( 6143386, 24));
constant audio_cy2      : std_logic_vector(23 downto 0) := std_logic_vector(to_signed(-2023767, 24));
constant audio_att      : std_logic_vector( 4 downto 0) := "00000";
constant audio_mix      : std_logic_vector( 1 downto 0) := "00"; -- 0 - no mix, 1 - 25%, 2 - 50%, 3 - 100% (mono)
```

(`globals.vhd:194-203`.) These describe a **biquad** — a second-order IIR (Infinite Impulse Response) filter, i.e. one whose output feeds back on itself,
the standard building block for a gentle low-pass on retro audio. The `cx*`
constants are its feed-forward (numerator) taps, the `cy*` its feedback
(denominator) taps, `audio_flt_rate` sets the filter's sample-rate accumulator,
`audio_att` an attenuation, and `audio_mix` how much of the opposite channel is
blended in — `"00"` is full stereo, `"11"` fully mono, as the inline comment
records.

You do not invent these numbers. As the section header says, you copy them from
the MiSTer core you are porting — specifically its `sys/sys_top.v`. The framework
feeds the whole block straight into the imported MiSTer filter module
(`M2M/vhdl/av_pipeline/av_pipeline.vhd:318-349` wiring `audio_flt_rate`, `audio_cx`,
`audio_cx0..2`, `audio_cy0..2`, `audio_att`, `audio_mix` into `i_audio_out`,
whose Verilog ports in `audio_out.v` match these exact bit widths). The Porting
Guide covers where to find the values in a MiSTer core in Phase 7.

One per-core wrinkle is instructive. The template, the C64 and the Game Boy all
carry `audio_cx1 = 2`; the Amiga core sets `audio_cx1 = 3`, restoring the binomial
`(1, 3, 3, 1)` taps of MiSTer's own `sys_top.v` and noting in its comment that the
`= 2` value looks like a template typo (`AExp/CORE/vhdl/globals.vhd:186-194`). It
is a small reminder that these coefficients are per-core data to be checked
against your MiSTer source, not framework furniture to be left untouched.

---

# Part 7 — Device IDs: how the core talks to QNICE

From here down, the file is about the QNICE side of the machine — the devices and
memory the Shell reaches into. The first of these sections gives each of your
core's peripherals a number.

## 7.1 What a device ID is

QNICE reaches every memory-mapped peripheral through one small aperture. It writes
a 16-bit **device ID** to select *which* peripheral, writes a 16-bit window number
to select which 4096-word slice, and then reads or writes the data window at
address `0x7000`; the hardware forms the real address as `window * 4096 + offset`.
A device ID is therefore a *selector*, not an address. The full model, with
worked register-level examples, is the subject of [[Devices]] (§2.2 and §2.3);
this article only covers *declaring* the IDs.

## 7.2 The reserved-versus-core rule

The ID space is split down the middle:

- IDs **`0x0000`–`0x00FF`** are **framework-reserved**. They are decoded inside
  `M2M/vhdl/qnice_wrapper.vhd` — the VRAM (`0x0000`/`0x0001`), the config ROM
  (`0x0002`), the ascal scaler (`0x0003`), HyperRAM (`0x0004`), I2C (`0x0005`),
  the RTC (`0x0006`) and SysInfo (`0x00FF`) — and consumed before the access ever
  reaches your core.
- IDs **`0x0100` and above** fall through to your core's own device bus
  (`qnice_dev_id_i` / `qnice_dev_data_o` on `entity MEGA65_Core`), where you decode
  them.

Nothing checks this boundary — it is a convention protected by the fact that the
framework simply grabs the low IDs first. A core device declared at, say,
`0x0004` would be silently shadowed by the framework's HyperRAM device and never
see a single access. So the rule is: **your device IDs must start at `0x0100`.**
The three cores obey it exactly:

```vhdl
-- C64 (nine devices)                              -- gbc4mega65 (two devices)
constant C_DEV_C64_RAM    : ... := x"0100";        constant C_DEV_GB_CART : ... := x"0100";
constant C_DEV_C64_VDRIVES: ... := x"0101";        constant C_DEV_GB_BIOS : ... := x"0101";
constant C_DEV_C64_MOUNT  : ... := x"0102";
constant C_DEV_C64_CRT    : ... := x"0103";        -- AExp (four devices)
constant C_DEV_C64_PRG    : ... := x"0104";        constant C_DEV_AMIGA_KICK : ... := x"0100";
...                                                 constant C_DEV_AMIGA_CHIP : ... := x"0101";
```

(`C64MEGA65/CORE/vhdl/globals.vhd:85-93`; `gbc4mega65/…:129,134`;
`AExp/…:106-118`.)

## 7.3 From an ID to a wired device

Declaring the constant is half the job; the other half is decoding it in
`mega65.vhd`. The template shows the shape — a `case` on `qnice_dev_id_i` with a
sentinel default (`CORE/vhdl/mega65.vhd:452-453`):

```vhdl
-- make sure that this is x"EEEE" by default and avoid a register here by having this default value
qnice_dev_data_o     <= x"EEEE";
```

`x"EEEE"` is the framework's universal "nothing was selected" marker — see it in
a debug read and you know the ID did not match. A real core replaces the template's
demo branch with its own. The C64 wires `C_DEV_C64_RAM` straight to the QNICE side
of the C64's main-RAM dual-port memory (`C64MEGA65/CORE/vhdl/mega65.vhd:948-954`):

```vhdl
when C_DEV_C64_RAM =>
   qnice_c64_ramx_addr        <= qnice_dev_addr_i(15 downto 0);
   qnice_c64_ramx_we          <= qnice_dev_we_i;
   qnice_c64_ramx_d_to        <= qnice_dev_data_i(7 downto 0);
   qnice_dev_data_o           <= x"00" & qnice_c64_ramx_d_from;
```

Those signals are port B of a `dualport_2clk_ram` whose QNICE side is set to the
falling clock edge (`FALLING_B => true`) — because QNICE reads and writes on the
falling edge, an invariant every QNICE-shared memory must honour. This is how the
Shell can peek and poke the emulated C64's RAM: a device ID, decoded to a RAM's
second port.

One convention makes this safe. QNICE's data input is a wired-OR of *every*
device's data-out, so a device that is not selected must drive all zeros, or it
would corrupt an unrelated read. The `x"EEEE"` default above is the visible form of
that rule at the core boundary. [[Devices]] §3 and §4 walk the whole "add a
device" procedure — pick an ID, add storage, add the decode branch, inspect it
from QNICE — step by step.

---

# Part 8 — The HyperRAM memory map

If your core needs more memory than the FPGA's on-chip block RAM can give it, it
uses **HyperRAM** — the 8 MB external RAM chip that is the framework's only large
memory. The core reaches it as one master on a shared arbiter (the scaler and
QNICE are the other two); the whole subject, from the HyperBus protocol up to the
`hr_core_*` port contract, is [[HyperRAM for Beginners]]. This section is only
about the constants that *partition* that 8 MB — the `C_HMAP_*` map.

## 8.1 Windows, and the template's near-empty map

```vhdl
constant C_HMAP_M2M           : std_logic_vector(15 downto 0) := x"0000";     -- Reserved for the M2M framework
constant C_HMAP_DEMO          : std_logic_vector(15 downto 0) := x"0200";     -- Start address reserved for core
```

(`globals.vhd:103-104`.) The map is expressed "in units of 4kW" — windows of 4096
**words**. HyperRAM is 16-bit and word-addressed, so one window is 4096 × 2 =
8192 bytes = 8 kB. `C_HMAP_M2M = x"0000"` reserves the bottom of memory for the
framework (chiefly ascal's HDMI framebuffer); `C_HMAP_DEMO = x"0200"` marks where
the core's region *would* begin. The template's demo core does not touch HyperRAM
at all, so `C_HMAP_DEMO` is only a reservation — the map comes alive only in a core
that actually uses the memory.

## 8.2 A window number is a base address

The idiom that turns a window number into a usable base address appears in every
core that uses HyperRAM: take the low ten window bits and append twelve zero bits
(multiply by 4096) to get a word address, and pass it to the memory-backed device
as a base it adds to every incoming offset. The C64 cartridge staging area, for
example (`C64MEGA65/CORE/vhdl/mega65.vhd:1119-1122`):

```vhdl
i_sw_cartridge_wrapper : entity work.sw_cartridge_wrapper
   generic map (
      G_BASE_ADDRESS => C_HMAP_CRT(9 downto 0) & X"000"
   )
```

Inside the wrapper that base is simply added to the Shell's window-relative
address, so each region lands in its own slice of the 8 MB. That is all a
`C_HMAP_*` constant is: the base window of one region, chosen so the regions do
not overlap.

## 8.3 The C64 map, guards and all

The C64 is the richest example, because it packs three independent uses — a
simulated cartridge (SIMCRT), a mounted disk image, and a simulated RAM Expansion
Unit (SIMREU) — into HyperRAM, and it separates them with **guard** windows
(`C64MEGA65/CORE/vhdl/globals.vhd:117-122`):

```
+--------------------+-------------------+-------------------+---------------------------------------------------+
| window (8 KB each) | region constant   | size              | purpose                                           |
+--------------------+-------------------+-------------------+---------------------------------------------------+
| 0x0000-0x01FF      | C_HMAP_M2M        | 512 win / 4 MB    | framework: ascal HDMI framebuffer + Shell scratch |
| 0x0200-0x0359      | C_HMAP_CRT        | 346 win / 2.70 MB | SIMCRT cartridge pool (.crt image)                |
| 0x035A-0x03BD      | C_HMAP_VD0        | 100 win / 800 KB  | drive 8 disk-image staging (one D81)              |
| 0x03BE-0x03BE      | C_HMAP_VD0_GUARD  | 1 win / 8 KB      | guard: absorbs a spill past VD0                   |
| 0x03BF-0x03FE      | C_HMAP_REU        | 64 win / 512 KB   | SIMREU expansion RAM                              |
| 0x03FF-0x03FF      | (REU burst guard) | 1 win / 8 KB      | guard: absorbs the last REU burst                 |
+--------------------+-------------------+-------------------+---------------------------------------------------+
total: C_HMAP_SIZE = 0x0400 = 1024 windows = 8 MB
```

The guards exist because a HyperRAM burst can occasionally spill one window past a
region's end (the root cause is still an open research question in that core's
issue tracker). Rather than risk one region corrupting the next, each region is
followed by slack or an explicit unused 8 kB guard window. It is a defensive
layout choice, encoded entirely in these constants.

The C64 also derives its maximum cartridge size *from the map itself* rather than
as a second, forgettable constant (`C64MEGA65/CORE/vhdl/globals.vhd:129-130`):

```vhdl
constant C_CRT_MAX_SIZE          : natural :=
   (to_integer(unsigned(C_HMAP_VD0)) - to_integer(unsigned(C_HMAP_CRT))) * 8192;  -- = 2,834,432
```

So retuning `C_HMAP_CRT` or `C_HMAP_VD0` automatically retunes the ceiling — and,
as we will see in Part 9.3, that same ceiling is exported to the QNICE firmware so
the Shell can reject an oversized cartridge. The Amiga core maps its floppy image
similarly (`C_HMAP_ADF_DF0`); the Game Boy core keeps its cartridge in block RAM
and so has only `C_HMAP_M2M`. [[HyperRAM for Beginners]] §5.5 walks the same map
from the memory side.

---

# Part 9 — Drives, loaders, and the code that reads this file twice

The last section of `globals.vhd` declares the core's virtual drives and its
ROM/cartridge loaders. It is also where the file's defining property finally pays
off: the *counts* declared here are scraped out of the VHDL by the firmware build
script, so the QNICE Shell reserves exactly the resources the hardware provides.
We cover the constants first, then the script that reads them.

## 9.1 Virtual drives

A **virtual drive** is a disk image the Shell mounts and serves to your core's
disk controller as if it were a real drive — buffered as a RAM disk, with lazy
write-back to the SD card. The engine is `vdrives.vhd`; the constants that size it
are three (`globals.vhd:122-128`, template values):

```vhdl
type vd_buf_array is array(natural range <>) of std_logic_vector;
constant C_VDNUM              : natural := 3;                                          -- amount of virtual drives; maximum is 15
constant C_VD_DEVICE          : std_logic_vector(15 downto 0) := C_DEV_DEMO_VD;        -- device number of vdrives.vhd device
constant C_VD_BUFFER          : vd_buf_array := (  C_DEV_DEMO_NOBUFFER,
                                                   C_DEV_DEMO_NOBUFFER,
                                                   C_DEV_DEMO_NOBUFFER,
                                                   x"EEEE");                           -- Always finish the array using x"EEEE"
```

`C_VDNUM` is the number of drives; it sizes every port vector of `vdrives.vhd`
through its `VDNUM` generic. `C_VD_DEVICE` is the device ID the engine answers on,
and `C_VD_BUFFER` lists, one per drive, the device that buffers that drive's image
— closed, like every array in this file, with the `x"EEEE"` terminator. `C_VD_DEVICE`
and `C_VD_BUFFER` are not wired into `vdrives.vhd`; they are handed to the Shell
through the SysInfo device (`0x00FF`) — the small read-only framework device that publishes build-time facts like these to the firmware — so it knows which devices to talk to. The
runtime side of virtual drives is covered in [[Devices]] §11.

The template ships **three demo drives** — pointed at a dummy device, connected to
nothing — purely so a fresh checkout can demonstrate the file browser. Real cores
set their own count:

- **C64**: `C_VDNUM = 1` — one real drive 8, buffered by `C_DEV_C64_MOUNT` in the
  HyperRAM `C_HMAP_VD0` window from Part 8.
- **Amiga** and **Game Boy**: `C_VDNUM = 0`. The Amiga turns vdrives off because
  Minimig's floppy does not speak the mount protocol vdrives implements — it
  streams `.adf` images through its own engine instead; the Game Boy simply has no
  disk drives. Both use the "not in use" recipe the file documents: `C_VDNUM = 0`,
  `C_VD_DEVICE = x"EEEE"`, `C_VD_BUFFER = (x"EEEE", x"EEEE")`.

## 9.2 Cartridge and ROM loaders

The framework can stream files from the SD card into your core — either on demand
from the menu, or automatically before the core starts. Five type constants
classify each load (`globals.vhd:138-145`):

```vhdl
constant C_CRTROMTYPE_DEVICE     : std_logic_vector(15 downto 0) := x"0000";  -- target: a QNICE device
constant C_CRTROMTYPE_HYPERRAM   : std_logic_vector(15 downto 0) := x"0001";  -- target: HyperRAM
constant C_CRTROMTYPE_SDRAM      : std_logic_vector(15 downto 0) := x"0002";  -- @TODO/RESERVED for future R4 boards
constant C_CRTROMTYPE_MANDATORY  : std_logic_vector(15 downto 0) := x"0003";  -- auto-load: fatal if missing
constant C_CRTROMTYPE_OPTIONAL   : std_logic_vector(15 downto 0) := x"0004";  -- auto-load: skip if missing
```

The first three name a *target* (a QNICE device, HyperRAM, or the not-yet-supported
SDRAM); the last two name a *mode* for automatic loads. They feed two arrays:

**Manual loads** (`C_CRTROMS_MAN`, count `C_CRTROMS_MAN_NUM`) are triggered by the
user picking a file in the menu. Each entry is a *pair* — a target type and a
device ID or HyperRAM window. **Automatic loads** (`C_CRTROMS_AUTO`, count
`C_CRTROMS_AUTO_NUM`) run before the core leaves reset; each entry is a *quad* —
type, target, mandatory-or-optional, and the start offset of its filename within
the concatenated `C_CRTROMS_AUTO_NAMES` string. The mandatory/optional distinction
is exactly what it sounds like: at load time the Shell skips a missing *optional*
file, but a missing *mandatory* file prints the filename and halts with a fatal
error, so the core never starts.

The three cores span the whole design space:

- **C64** — two manual loaders (a `.prg` program loader and a `.crt` cartridge
  loader, both DEVICE-targeted) and three optional automatic ROMs (the JiffyDOS
  replacements for the C64, 1541 and 1581), so a user without JiffyDOS still boots
  on the stock Kernal.
- **Amiga** — one manual loader for the `.adf` floppy image and one *mandatory*
  automatic ROM, the Kickstart: the Amiga cannot run without it, so a missing
  `kick.rom` is fatal by design. This is the framework's canonical use of
  `C_CRTROMTYPE_MANDATORY`.
- **Game Boy** — one manual cartridge loader and two optional automatic entries
  that write the *same* BIOS device from two accepted filenames (the BIOS is also
  baked into the bitstream, so both are optional).

Two idioms are worth calling out. First, the filename table is built by
concatenation, with each start offset computed from the running VHDL `'length` of
the preceding names (`C64MEGA65/CORE/vhdl/globals.vhd:205-214`) — a neat way to
keep names and offsets in lock-step. Second, a manual loader targeting a device
uses `C_CRTROMTYPE_DEVICE`, and the Amiga's comment warns *not* to use
`C_CRTROMTYPE_HYPERRAM` for a manual load: the manual path expects the target to
answer a small control/status handshake, and the raw HyperRAM device has no
responder, so the Shell would hang. Route a manual HyperRAM load through a device
that bridges to HyperRAM itself. The runtime loaders are detailed in [[Devices]]
§8 (manual) and §10 (automatic).

## 9.3 One file, two toolchains — `make_rom.sh`

Now the payoff promised in Part 1. `CORE/m2m-rom/make_rom.sh` — the script that
assembles the QNICE Shell ROM — does not parse VHDL. It scrapes three counts out
of `globals.vhd` with `awk` and code-generates matching QNICE assembly, so the
firmware's tables are sized from the very same declarations Vivado compiles:

```mermaid
flowchart LR
    G["CORE/vhdl/globals.vhd<br/>C_VDNUM, C_CRTROMS_MAN_NUM,<br/>C_CRTROMS_AUTO_NUM"]
    G -->|awk| A1["globals.asm<br/>VDRIVES_MAX .EQU ...<br/>CRTROM_MAN_MAX .EQU ..."]
    G -->|awk| A2["shell_fhandles.asm<br/>one .BLOCK per drive/loader"]
    G -->|awk| A3["shell_fh_ptrs.asm<br/>.DW pointer tables"]
    A1 --> ASM["assembled into m2m-rom.rom"]
    A2 --> ASM
    A3 --> ASM
```

The scrape itself is one `awk` line per count (`CORE/m2m-rom/make_rom.sh:35`):

```bash
awk '/constant C_VDNUM/ {gsub(/.*:=|;.*/, "", $0); split($0, a, " "); val=a[1]; if (val+0 == 0) val=1; printf("VDRIVES_MAX                 .EQU %s\n", val)}' ../vhdl/globals.vhd >> globals.asm
```

It matches the `constant C_VDNUM` line, strips everything up to `:=` and from `;`
onward, and takes the number. Note the clamp `if (val+0 == 0) val=1`: a count of
zero becomes one, because the firmware always reserves at least one file-handle
slot. That is why the Amiga and Game Boy, with `C_VDNUM = 0`, still generate
`VDRIVES_MAX .EQU 1`. For the template's `C_VDNUM = 3` the generated
`globals.asm` reads:

```
VDRIVES_MAX                 .EQU 3
CRTROM_MAN_MAX              .EQU 1
CRTROM_AUT_MAX              .EQU 1
```

and `shell_fhandles.asm` gets one `.BLOCK` of file-handle storage per drive and
per manual loader, with `shell_fh_ptrs.asm` holding the pointer tables that index
them. These three files carry a `DO NOT MANUALLY EDIT` banner for exactly this
reason: they are regenerated from `globals.vhd` on every ROM build.

The C64 pushes the idea further. Its own `make_rom.sh` adds a block that reads the
*hex* `C_HMAP_CRT` and `C_HMAP_VD0` bases, recomputes the cartridge ceiling from
Part 8, and exports it as assembler constants:

```
C64_CRT_MAX_SIZE_HI         .EQU 0x002B
C64_CRT_MAX_SIZE_LO         .EQU 0x4000
```

The Shell then compares an incoming `.crt` against these before loading it. So a
single edit to the HyperRAM map propagates all the way through: the VHDL constant
`C_CRT_MAX_SIZE`, the `awk` in `make_rom.sh`, the generated `.EQU`, and the
firmware's size check can never drift out of agreement — because there is one
source of truth, and it is this file. That is the whole reason `globals.vhd`
exists as a distinct thing, and the note it should end on.

---

## The three cores at a glance

Reading the same file across three very different machines is the fastest way to
see how wide its choices range. Every value below is from the core's real
`CORE/vhdl/globals.vhd`:

| | template (demo) | C64 | Amiga (AExp) | Game Boy (gbc) |
| --- | --- | --- | --- | --- |
| `CORE_CLK_SPEED` | 54.000 MHz | 31.527778 / 32.727264 MHz (PAL/NTSC) | 28.375 MHz | 33.556548 MHz |
| OSM canvas | 720 × 576 (45 × 36) | 720 × 540 (45 × 33) | 720 × 576 (45 × 36) | 512 × 448 (32 × 28) |
| HyperRAM | reserved only | SIMCRT + drive 8 + SIMREU, with guards | ADF floppy image | none (cartridge in block RAM) |
| Virtual drives | 3 (demo) | 1 (drive 8) | 0 (own ADF engine) | 0 (no drives) |
| Automatic ROMs | none | 3 × JiffyDOS (optional) | Kickstart (mandatory) | GBC BIOS (optional) |
| Notable extras | baseline defaults | `C_CRT_MAX_SIZE` self-derived from the map | `audio_cx1 = 3` binomial; 8×8 font strike | `VGA_STD_SYNC` + `HDMI_VIEW` sizes; `VIDEO_CLK_SPEED` |

The framework template sits at the neutral centre — one clock, a full-size font, no
memory, three demo drives, every optional record at its bypass default. Each real
core is that same file, filled in for the machine it emulates.

---

## Where to go next

`globals.vhd` is the *what-the-hardware-is* half of configuring a core. These
articles cover the neighbours it touches:

- [[config.vhd Switches and Settings]] — its sister file: everything the user
  sees and the Shell does, read at run time rather than build time.
- [[Clocking and Clock Domain Crossing]] — where `CORE_CLK_SPEED` comes from
  (the MMCM in `clk.vhd`, §1.4) and how the framework crosses between clock
  domains.
- [[Devices]] — the runtime mechanics behind `C_DEV_*`: the 4k-window model, the
  reserved-vs-core ID space, and a step-by-step "add a device."
- [[HyperRAM for Beginners]] — the memory behind `C_HMAP_*`, from the HyperBus
  protocol to the `hr_core_*` contract (§5.5 is the map itself).
- [[Video Pipeline]] — where `VGA_DX/DY` (§2.5), `VGA_STD_SYNC` (§4.5) and
  `HDMI_VIEW` (§5.1) are consumed on their way to the screen.
- [[QNICE and the Shell ROM (m2m-rom.asm)]] — the `QNICE_FIRMWARE` switch and the
  Monitor development loop (§3.3), and the firmware that reads this file's counts.
- [[On‐Screen‐Menu (OSM)]] — how a menu item declared in `config.vhd` connects
  back to the device IDs and outputs declared here.
- [[The Ultimate MiSTer2MEGA65 Porting Guide]] — the full porter journey; Phase 7
  is the primary `globals.vhd` editing step.
