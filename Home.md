**A tower defense game built entirely in hardware: Verilog on a Terasic DE1-SoC FPGA, with VGA video output and PS/2 keyboard controls.**

ECE 287 Final Project. Team: **Tyler Woodrome** and **Lucas Simpson**

---

## Demo video

<!-- Replace VIDEO_ID with the YouTube video ID (the part after "v=" or after "youtu.be/") -->
[![Protect the Princess demo](https://img.youtube.com/vi/-zJtx1m-hdE/0.jpg)](https://youtu.be/-zJtx1m-hdE)

*Click the image to watch the demo on YouTube.*

---

## What it is

Balloons travel along a winding road toward the princess's castle. The player moves a cursor with the arrow keys and places four kinds of defenders on the grass beside the road: a **Giant**, a **Knight**, a **Wizard** and an **Archer**. The defenders attack balloons automatically. Every balloon that reaches the castle costs it health. Survive all **15 rounds** to win.

![Gameplay](https://raw.githubusercontent.com/TylerWoodrome/protect_the_princess/main/images/03_gameplay.jpg)

The whole game is digital logic: state machines, counters, a ROM and combinational drawing logic. No processor and no software are involved.

---

## Contents

1. [[Problem Description]]: what we set out to build, and why it is hard in hardware
2. [[Background]]: tower defense games, VGA, PS/2 keyboards, the DE1-SoC
3. [[Design]]: how the system is built, module by module, and how to extend it
4. [[Results]]: what works, screenshots, FPGA resource usage, problems we solved
5. [[Conclusion]]
6. [[Citations]]

**Source code:** all files are in the [main repository](https://github.com/TylerWoodrome/protect_the_princess).

## Quick start

1. Open `protect_princess.qpf` in Intel Quartus Prime (we used 23.1 Lite).
2. Make sure `map.mif` is in the same folder as the `.v` files.
3. Compile, then program the DE1-SoC with `output_files/protect_princess.sof`.
4. Connect a VGA monitor and a PS/2 keyboard. Press **KEY0** to reset, then **Space** to start round 1.

| Key | Action |
|---|---|
| Arrow keys | Move the cursor one square (hold to repeat) |
| 1 / 2 / 3 / 4 | Pick Giant / Knight / Wizard / Archer |
| Enter | Buy the picked character and place it on the cursor's square |
| Delete or Backspace | Sell the character on the cursor's square for 2/3 of its price |
| Space | Start the next round |
| KEY0 (board button) | Reset / start a new game |
