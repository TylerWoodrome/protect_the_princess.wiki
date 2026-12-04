This page explains how the game is built, so that a classmate could pick up the project and extend it. All source files are in the [repository](https://github.com/TylerWoodrome/protect_the_princess).

## Overview

```mermaid
flowchart LR
    KB[PS/2 keyboard] --> RX[ps2_receiver.v]
    RX -->|scan codes| DEC[keyboard_decoder.v]
    DEC -->|keys held| TOP

    subgraph TOP[protect_princess.v - top level]
        CUR[Cursor and character pick]
        RC[Round controller FSM]
        ECON[Money, health, game tick]
        DRAW[Pixel drawing logic]
    end

    RC -->|send balloon| BAL[balloon.v x16]
    BAL -->|positions, layers| CHR[characters.v]
    CHR -->|hit, damage| BAL
    BAL --> ECON
    CHR --> DRAW
    BAL --> DRAW
    ROM[map_rom.v + map.mif] --> DRAW
    DRAW -->|RGB| VGA[vga_controller.v]
    VGA --> MON[VGA monitor]
    ECON --> LED[LEDR: health / HEX: money and round]
```

| File | What it does |
|---|---|
| `protect_princess.v` | Top level: connects everything, and holds the cursor, money, health, round controller and all the drawing logic |
| `vga_controller.v` | Generates 640×480 at 60 Hz VGA timing and reports which pixel (x, y) is being drawn |
| `ps2_receiver.v` | Receives 11-bit PS/2 frames and outputs checked 8-bit scan codes |
| `keyboard_decoder.v` | Turns scan codes into "key is held down" signals |
| `balloon.v` | One balloon: follows the road, takes damage, pops or reaches the castle (16 copies) |
| `characters.v` | Keeps the list of placed characters and runs their attacks |
| `map_rom.v` + `map.mif` | ROM holding the background image (grass, road, castle) |
| `protect_princess.qsf` | Pin assignments for the DE1-SoC |

## The screen grid

The 640×480 screen is split into a **20 × 15 grid of 32 × 32-pixel squares**. Because 32 is a power of two, the square that any pixel is in comes straight from its bits, with no division needed:

```verilog
wire [4:0] g_col = x[9:5];   // column 0-19
wire [3:0] g_row = y[8:5];   // row 0-14
wire [4:0] in_x  = x[4:0];   // 0-31 inside the square
wire [4:0] in_y  = y[4:0];
```

A **track table** marks which squares are road or castle, so the player cannot place characters there. There is one 20-bit row per grid row, and bit 0 is the left column:

```verilog
track_row[ 2] = 20'b00000000000000111111;   // road enters on the left
track_row[ 3] = 20'b11100000000000100000;   // castle = columns 17-19
...
```

![Empty map](https://raw.githubusercontent.com/TylerWoodrome/protect_the_princess/main/images/01_empty_map.jpg)

## Map background (`map_rom.v`)

The map art is a 160 × 120 image with 12-bit color (4 bits each of red, green and blue), stored in on-chip ROM and loaded from `map.mif`. Each image pixel is drawn as a 4 × 4 block on screen, so the ROM address is:

```verilog
wire [14:0] map_addr = y[9:2] * 15'd160 + x[9:2];
```

Grid lines are drawn on the first pixel row and column of every square, using the map's own color at 3/4 brightness, so they look like soft shadows instead of hard black lines.

## Keyboard input (`ps2_receiver.v`, `keyboard_decoder.v`)

**`ps2_receiver.v`**
1. Passes the PS/2 clock and data through two flip-flops each, to sync them to the 50 MHz clock.
2. **Glitch-filters** the PS/2 clock: a new level only counts after it has held steady for 200 cycles (4 µs). This fixed dropped and garbled keypresses we saw early on.
3. On each falling edge of the filtered clock, shifts in one bit.
4. After 11 bits, checks the start bit, the stop bit and odd parity, then outputs the scan code with a one-clock `scan_ready` pulse.
5. If no edge arrives for 0.5 ms partway through a frame, it resets and waits for the next frame.

**`keyboard_decoder.v`** remembers whether the last byte was `F0` (release). For each key it uses, it sets a *held* signal on the make code and clears it on the break code. `E0` prefixes are ignored, since the byte after them identifies the key.

In the top level, held signals become one-clock **tap** pulses (`held & ~held_last_clock`). Holding an arrow key auto-repeats: the first step happens immediately, the second after 0.3 s, and after that one step every 0.1 s.

## Game tick

A counter divides the 50 MHz clock into a **game tick 120 times per second** (every 416,667 clocks). All movement, cooldowns and spawn gaps are counted in ticks. When the game is won or lost, the tick stops, which freezes everything on screen.

## Balloons (`balloon.v`)

There are 16 copies of `balloon.v`, so up to **16 balloons can be on the road at once**. Each balloon:

- waits off the road until the round controller pulses `start`,
- moves along **8 waypoints** (the centers of the road's corner squares), 1 pixel at a time, so it always lands exactly on each corner. The full road is 1,232 pixels long,
- has **layers**: each hit removes `hit_damage` layers, its color always shows its outer layer, and it pops at 0 layers,
- **slows down as it loses layers.** Speed is stored in eighths of a pixel per tick, so it can move at fractional speeds.

| Type | Layers | Speed (px/tick) | Time to cross the map |
|---|---|---|---|
| Red | 1 | 1.25 | ~8.2 s |
| Blue | 2 | 1.5 | ~6.8 s |
| Green | 3 | 1.75 | ~5.9 s |
| Yellow | 4 | 2.0 | ~5.1 s |
| Pink | 5 | 2.25 | ~4.6 s |
| Black | 6 | 2.5 | ~4.1 s |

Balloons are drawn as circles with a radius of 10 pixels. The circle test `dx² + dy² ≤ 100` only uses 4-bit numbers, so it needs no large multipliers. Right after a hit, a balloon's outline flashes thick and yellow.

## Characters (`characters.v`)

Up to 16 characters can be placed. Each one is stored in a *slot* holding its column, row, type, cooldown and attack-flash timer.

| # | Character | Color | Cost | Range | Damage (layers) | Cooldown |
|---|---|---|---|---|---|---|
| 1 | Giant | Brown | $100 | 1 tile (3×3 block) | 1 to **every** balloon in range | 1.25 s |
| 2 | Knight | Silver | $200 | 1 tile (3×3 block) | 2 | 0.25 s |
| 3 | Wizard | Purple | $300 | 2 tiles (5×5 block) | 3 | 0.75 s |
| 4 | Archer | Green | $250 | Whole map | 4 | 2.0 s |

![Characters placed](https://raw.githubusercontent.com/TylerWoodrome/protect_the_princess/main/images/02_characters_placed.jpg)

**How attacking works ("hitscan"):** on every game tick, a small state machine steps through each character slot. For each slot, it checks all 16 balloons, one per clock. That is at most 16 × 16 = 256 clocks, far less than the 416,667 clocks between ticks. If any part of a balloon is inside the character's range block and its cooldown is done, the balloon is hit right away. There is no projectile travel time, and shots never miss.

- **Targeting:** each character hits the balloon in range that is **furthest along the road**, the one closest to the castle. The Giant is the exception: it hits *every* balloon in its range at once.
- **Selling** removes a character by moving the last slot into the gap, so the list stays packed. The removal waits until the attack scan finishes, so a slot never moves while it is being read.
- A character flashes white for 0.1 s when it attacks.

## Round controller (state machine in `protect_princess.v`)

```mermaid
stateDiagram-v2
    [*] --> READY
    READY --> SEND: Space pressed
    SEND --> SEND: send next balloon (after gap)
    SEND --> CLEAR: all balloons for the round sent
    CLEAR --> READY: road empty, round < 15 (round + 1)
    CLEAR --> WON: road empty, round = 15
    WON --> [*]
```

- **READY:** waiting between rounds. The round number blinks on HEX5–HEX4.
- **SEND:** sends this round's balloons, weakest type first. A new balloon goes out only after the round's gap time has passed, a balloon slot is free, and the last balloon has moved away from the entrance.
- **CLEAR:** waits until every balloon has popped or reached the castle.
- **WON:** the game freezes and the screen is tinted green.

Rounds are defined in two lookup tables, so difficulty is easy to change:

```verilog
// How many of each balloon a round sends: {black, pink, yellow, green, blue, red}
4'd1:  wave_of = {4'd0, 4'd0, 4'd0, 4'd0, 4'd1,  4'd4};    // 5 balloons
...
4'd15: wave_of = {4'd15, 4'd12, 4'd4, 4'd0, 4'd0, 4'd0};   // 31 balloons

// Game ticks between balloons: 90 (0.75 s) in round 1, down to 34 (about 0.28 s) in rounds 10-15
```

## Money, health and displays

- **Money** starts at **$450**. Every layer knocked off a balloon pays **$2** (`MONEY_PER_LAYER`), even if the balloon later reaches the castle. Selling refunds 2/3 of the price. Money is shown on **HEX3–HEX0**, converted to decimal with the double-dabble (shift-and-add-3) method.
- **Castle health** starts at **20**. A balloon that reaches the castle takes away as many points as it has layers left. Health is shown on **LEDR9–LEDR0**, 2 points per LED: on means 2 points, blinking means 1 point, off means 0.
- At **0 health** the game freezes and the screen is tinted red.

## Drawing (pixel by pixel)

For every pixel, the top level decides its color by checking layers from the top down:

1. **Cursor:** a 4-pixel box with a black rim, in the picked character's color, or **red** if you can't place there (road, square taken, or not enough money)
2. **Character:** a colored block in the middle of its square, white while attacking
3. **Balloon outline**, then **balloon fill**
4. **Grid line**
5. **Map background** from the ROM

Finally, the whole picture is tinted red (lost) or green (won) if the game is over. Each 4-bit color is stretched to the VGA's 8 bits by repeating it (`A` becomes `AA`).

## How to extend the project

| You want to… | Change this |
|---|---|
| Make the game easier or harder | `wave_of` and `gap_of` tables, `START_MONEY`, `START_HEALTH` in `protect_princess.v` |
| Change rewards | `MONEY_PER_LAYER` in `protect_princess.v` |
| Rebalance a character | `range_for`, `damage_for`, `cooldown_for` in `characters.v`, and `cost_of` / `refund_of` in `protect_princess.v` |
| Change balloon speed or colors | `speed_for` and the color `case` in `balloon.v` |
| Add a 5th character | Add a type `3'd5` to the stat functions in `characters.v`, add its cost, refund, color and cursor color in `protect_princess.v`, and map a key to it. `num5_held` is already decoded in `keyboard_decoder.v` |
| Add more rounds | Raise `LAST_ROUND` and widen `round` beyond 4 bits if you go past 15 |
| Make a new map | Redraw `map.mif`, update the `track_row` table, and update the waypoints in `balloon.v` |

**Testing tip:** holding **KEY3** adds $1,000 per clock (up to $9,999), so you can try characters without grinding money. Remove this before a final build.
