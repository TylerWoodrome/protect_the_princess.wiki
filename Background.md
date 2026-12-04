## Tower defense games

In a tower defense game, enemies follow a fixed path toward something the player has to protect. The player cannot attack directly. Instead, they spend money to place defenders ("towers") next to the path, and those defenders attack automatically. Defeating enemies earns more money, so the player keeps building up their defense as later waves get harder.

Our game takes its balloon idea from the *Bloons Tower Defense* series. Balloons have several colored layers, and each hit peels off layers until the balloon pops.

- Tower defense genre: <https://en.wikipedia.org/wiki/Tower_defense>
- Bloons Tower Defense: <https://en.wikipedia.org/wiki/Bloons_Tower_Defense>

## The DE1-SoC board

The Terasic DE1-SoC holds an Intel Cyclone V FPGA (5CSEMA5F31C6). We used:

- the **50 MHz clock** (`CLOCK_50`)
- the **VGA DAC and port** for video
- the **PS/2 port** for the keyboard
- **LEDR9–LEDR0** for castle health
- **HEX5–HEX0** 7-segment displays for the round number and money
- push-button **KEY0** for reset

Board page and manuals: <https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=836>

## VGA (640 × 480 at 60 Hz)

A VGA monitor draws the screen one pixel at a time, left to right and top to bottom. At 640×480 and 60 Hz:

- The pixel clock is **25 MHz**. We make it by enabling logic every other cycle of the 50 MHz clock.
- Each line is 800 pixel-times long: 640 visible, plus a front porch (16), a horizontal sync pulse (96) and a back porch (48).
- Each frame is 525 lines long: 480 visible, plus a front porch (10), a vertical sync pulse (2) and a back porch (33).
- During the visible area, the design outputs an 8-bit red, green and blue value for the current pixel.

Timing reference: <http://tinyvga.com/vga-timing/640x480@60Hz>

## PS/2 keyboard

A PS/2 keyboard sends data to the FPGA on two lines, **clock** and **data**, and the keyboard generates the clock (about 10–16.7 kHz). Each byte comes in an **11-bit frame**:

| Bit | 0 | 1–8 | 9 | 10 |
|---|---|---|---|---|
| Meaning | start (0) | data, least significant bit first | odd parity | stop (1) |

Data is read on the **falling edge** of the PS/2 clock. Keys send **scan codes** (Set 2):

- Pressing a key sends its *make code*. For example, Enter is `5A`.
- Releasing a key sends `F0` and then the make code (the *break code*).
- Arrow keys and Delete are "extended" keys. They put `E0` in front, for example `E0 75` for the up arrow.

PS/2 protocol article (Adam Chapweske): <https://www.burtonsys.com/ps2_chapweske.htm>

## Memory initialization files (.mif)

Quartus can fill on-chip memory (ROM) with data from a `.mif` file when the design is compiled. We stored the map background image in `map.mif`: 19,200 entries of 12-bit color (160 × 120 pixels, scaled up 4× on screen).

Intel documentation on .mif files: <https://www.intel.com/content/www/us/en/programmable/quartushelp/current/index.htm#reference/glossary/def_mif.htm>
