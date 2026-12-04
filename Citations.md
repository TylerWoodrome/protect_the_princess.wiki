## Code

All Verilog modules in this project were written by our team (Tyler Woodrome and Lucas Simpson), with help from an AI assistant (see **AI assistance** below):

| File | Author |
|---|---|
| `protect_princess.v` | Team |
| `vga_controller.v` | Team |
| `ps2_receiver.v` | Team |
| `keyboard_decoder.v` | Team |
| `balloon.v` | Team |
| `characters.v` | Team |
| `map_rom.v` / `map.mif` | Team |

### AI assistance

We used **Claude** (Anthropic), an AI assistant, throughout the project. It helped us write and debug much of the Verilog (including the PS/2 receiver, the keyboard decoder, balloon movement, character attacks and the round controller), fix Quartus compile errors, and draft this wiki. Our team designed the game, chose the features and balance, tested everything on the DE1-SoC, and made the final decisions.

- Claude: <https://claude.ai>

Example of AI-assisted code: the glitch filter in `ps2_receiver.v`, added to fix dropped and garbled keypresses:

```verilog
// clock must hold its new level for 200 cycles (4 us) to count
if(clk_sync[1] != clk_clean) begin
    if(filt_cnt == 8'd200) begin
        clk_clean <= clk_sync[1];
        filt_cnt  <= 0;
    end else
        filt_cnt <= filt_cnt + 1'b1;
end else
    filt_cnt <= 0;
```

## Design references and ideas

| What | Used for | Link |
|---|---|---|
| Bloons Tower Defense (Ninja Kiwi) | Inspiration for layered balloons that change color as they are hit | <https://en.wikipedia.org/wiki/Bloons_Tower_Defense> |
| Tower defense genre | Overall game concept | <https://en.wikipedia.org/wiki/Tower_defense> |
| VGA 640×480 @ 60 Hz timing | Porch and sync values in `vga_controller.v` | <http://tinyvga.com/vga-timing/640x480@60Hz> |
| PS/2 protocol (Adam Chapweske) | Frame format, parity and scan codes for `ps2_receiver.v` and `keyboard_decoder.v` | <https://www.burtonsys.com/ps2_chapweske.htm> |
| Terasic DE1-SoC manual | Pin assignments and board peripherals | <https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=836> |
| Intel Quartus .mif format | Loading the map image into ROM | <https://www.intel.com/content/www/us/en/programmable/quartushelp/current/index.htm#reference/glossary/def_mif.htm> |
| ECE 287 course examples (Dr. Peter Jamieson) | Report format and past project examples | <http://www.drpeterjamieson.com/teaching.html> |

### Highlighted code based on references

VGA timing constants in `vga_controller.v`, taken from the standard 640×480 @ 60 Hz timing table:

```verilog
localparam H_VISIBLE = 640, H_FRONT = 16, H_SYNC = 96, H_BACK = 48;
localparam V_VISIBLE = 480, V_FRONT = 10, V_SYNC = 2,  V_BACK = 33;
```

PS/2 frame check in `ps2_receiver.v`, based on the PS/2 frame format (start bit 0, odd parity, stop bit 1):

```verilog
if(shift_reg[0] == 1'b0 &&          // start bit is 0
   dat_sync[1]  == 1'b1 &&          // stop bit is 1
   ^shift_reg[9:1] == 1'b1)         // odd parity
```

Scan codes in `keyboard_decoder.v`, from the PS/2 Set 2 scan-code table:

```verilog
8'h75: up_pressed    <= !break_code_seen;   // up arrow (E0 75)
8'h5A: enter_pressed <= !break_code_seen;   // Enter
8'h16: num1_pressed  <= !break_code_seen;   // 1
8'h29: space_pressed <= !break_code_seen;   // Space
```
