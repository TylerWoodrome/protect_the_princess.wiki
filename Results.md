The finished game runs on the DE1-SoC with a VGA monitor and a PS/2 keyboard. All planned features work: the map, the cursor, buying and selling 4 characters, 6 balloon types, 15 rounds, money, castle health, and win and lose screens.

## Demo video

<!-- Replace VIDEO_ID with your YouTube video ID -->
[![Protect the Princess demo](https://img.youtube.com/vi/VIDEO_ID/0.jpg)](https://youtu.be/VIDEO_ID)

## Screenshots

**Start of the game:** the map, the castle and the cursor (yellow box)

![Empty map](https://raw.githubusercontent.com/TylerWoodrome/protect_the_princess/main/images/01_empty_map.jpg)

**Characters placed:** Knight (silver), Giant (brown), Wizard (purple) and Archer (green, next to the castle)

![Characters placed](https://raw.githubusercontent.com/TylerWoodrome/protect_the_princess/main/images/02_characters_placed.jpg)

**A round in progress:** balloons of several types following the road while characters attack

![Gameplay](https://raw.githubusercontent.com/TylerWoodrome/protect_the_princess/main/images/03_gameplay.jpg)

**Win screen:** all 15 rounds cleared, so the game freezes and the screen turns green

![Win screen](https://raw.githubusercontent.com/TylerWoodrome/protect_the_princess/main/images/04_win_screen.jpg)

**Lose screen:** castle health reached 0, so the game freezes and the screen turns red

![Lose screen](https://raw.githubusercontent.com/TylerWoodrome/protect_the_princess/main/images/05_lose_screen.jpg)

## Game content

| Metric | Value |
|---|---|
| Rounds | 15 |
| Balloons across all rounds | 294 (5 in round 1, up to 31 in round 15) |
| Balloons on the road at once | up to 16 |
| Characters on the map at once | up to 16 |
| Balloon types | 6 (1 to 6 layers) |
| Character types | 4 |
| Game update rate | 120 ticks per second |
| Display | 640 × 480 at 60 Hz, 12-bit color |

## FPGA resource usage

From the Quartus compilation report (Cyclone V 5CSEMA5F31C6):

![Quartus flow summary](https://raw.githubusercontent.com/TylerWoodrome/protect_the_princess/main/images/06_flow_summary.png)

| Resource | Used | Available | % |
|---|---|---|---|
| Logic (ALMs) | 3,491 | 32,070 | 11% |
| Registers | 1,952 | n/a | n/a |
| Pins | 93 | 457 | 20% |
| Block memory bits | 230,400 | 4,065,280 | 6% |
| DSP blocks | 17 | 87 | 20% |
| PLLs | 0 | 6 | 0% |

The block memory is used by the map image, exactly: 160 × 120 pixels × 12 bits = 230,400 bits. The whole game uses only about a tenth of the chip's logic, so there is plenty of room to add features.

*Note on timing:* the project has no timing-constraints (`.sdc`) file, so the Quartus Timing Analyzer assumed a default 1 ns clock and reported that timing was not met. The board's real clock is 50 MHz (20 ns), and the game runs correctly on hardware. Adding an `.sdc` file with `create_clock -period 20 [get_ports CLOCK_50]` would give a meaningful timing report.

## Problems we hit and how we fixed them

| Problem | Fix |
|---|---|
| The first version used mouse controls | Switched to a PS/2 keyboard with arrow keys, number keys, Enter, Space and Delete <!-- add your reason for switching --> |
| Keypresses were dropped or garbled | Rewrote `ps2_receiver.v` with a glitch filter on the PS/2 clock, parity and stop-bit checking, and a timeout that resyncs a broken frame |
| The cursor felt slow because every square needed its own key tap | Added hold-to-repeat: first step immediately, then after 0.3 s, then every 0.1 s |
| Characters' range was too rough when checked by grid square only | Changed to pixel-based range checks that count a balloon as soon as any part of its circle enters the range block |
| Characters wasted shots on balloons far from the castle | Each character now targets the balloon furthest along the road |
| Rounds 11–15 showed no number on the 7-segment display | Fixed the round display to show a tens digit for every round from 10 to 15 |
| We tried adding character upgrades and a range preview <!-- add what went wrong --> | Went back to an earlier version without those features, while keeping all 15 rounds |
| Quartus "undefined entity" and missing-file errors | Added every module and `map.mif` to the project and kept one shared, up-to-date copy of the files |
