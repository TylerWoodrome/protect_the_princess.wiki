## Goal

Build a complete, playable tower defense game on an FPGA using only Verilog hardware design. The game had to:

- draw a 640×480 game screen on a VGA monitor in real time,
- read a PS/2 keyboard for player input,
- move many enemies (balloons) along a fixed road at the same time,
- let the player buy, place and sell defenders that find and attack balloons on their own,
- track money, castle health and rounds, and show them on the board's LEDs and 7-segment displays,
- end with a clear win or lose state.

## Why this is hard in hardware

In software, a game like this is a loop: read input, update every object, redraw the screen. On an FPGA, none of that exists.

- **There is no frame buffer to draw into.** The VGA signal needs a new pixel color every 40 ns (25 MHz). The color of every pixel has to be *computed on the fly* from the game state as the screen is scanned. Every balloon, character, cursor and grid line is checked for every pixel.
- **Everything runs in parallel.** Up to 16 balloons and 16 characters all exist at once as hardware. Deciding *which* balloon a character should attack has to be built as a state machine that scans through them.
- **Timing comes from counters.** Movement speed, attack cooldowns, key-repeat delays and blinking displays all come from counting clock cycles of the 50 MHz board clock.
- **Input arrives as a serial protocol.** The keyboard sends 11-bit frames on its own clock. The design has to receive, check and decode them, including two-byte "extended" codes for the arrow keys and "break" codes for key releases.
- **Limited resources.** Multipliers, memory and logic on the chip are finite, so drawing math (for example, round balloons) had to be written to avoid large multipliers.

## Scope

- One map ("Map 1", a winding road) on a 20 × 15 grid of 32 × 32-pixel squares
- 4 defender types with different range, damage, attack speed and cost
- 6 balloon types (red, blue, green, yellow, pink, black) with 1 to 6 layers
- 15 rounds of increasing difficulty
- Money, buying and selling, castle health, and win and lose screens
