We built **Protect the Princess**, a complete tower defense game that runs entirely as digital hardware on a DE1-SoC FPGA. The game draws a 640 × 480 VGA display pixel by pixel from the game state, reads a PS/2 keyboard through our own receiver and decoder, moves up to 16 balloons along a winding road, and runs up to 16 defenders that find and attack targets on their own. A round-controller state machine runs 15 increasingly difficult rounds, and the board's LEDs and 7-segment displays show castle health, money and the current round.

This document covered:

- **Problem:** why a real-time game is challenging without a processor or frame buffer
- **Background:** tower defense games, VGA timing, the PS/2 protocol and the DE1-SoC
- **Design:** every module, the round state machine, the hitscan attack system, and a guide to extending the game
- **Results:** working gameplay, win and lose screens, resource usage (about 11% of the FPGA's logic), and the problems we solved along the way

## What we learned

- Drawing graphics "on the fly", deciding each pixel's color as the screen is scanned, instead of drawing into memory
- Designing state machines that share work across many clock cycles, like the character attack scan
- Receiving a real serial protocol reliably, including synchronizing to the clock and filtering glitches
- Keeping a design tunable with lookup tables and named constants, so balancing the game doesn't require rewriting logic

## Future work

- Character upgrades and a visible range preview
- More maps, selectable at the start
- An on-screen display for money, health and the round number, instead of only the board's LEDs and displays
- Sprite art for characters and balloons
- Sound through the board's audio output
- A timing-constraints (`.sdc`) file for proper timing analysis
