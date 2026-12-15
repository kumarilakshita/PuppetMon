# Game Boy (DMG/CGB) Architecture: a SameBoy-based breakdown

**Author:** @iampranshusethi
**Source studied:** [SameBoy v1.0.5](https://github.com/LIJI32/SameBoy/tree/v1.0.5), mainly `Core/memory.c`, `Core/mbc.c`, `Core/sm83_cpu.c`, `Core/timing.c`, `Core/display.c`, `Core/apu.c`, `Core/joypad.c`, `Core/gb.h`.
No SameBoy files were modified; this is documentation only.

Each section starts with a one-line **In plain words** summary, then the technical detail.

---

## 1. System bus and memory map (`0x0000–0xFFFF`)

> **In plain words:** the CPU sees one list of 65,536 numbered boxes. Some boxes are the game cartridge, some are video memory, some are work RAM, and some are control switches for the hardware. Which "real" chip answers depends only on the address.

The SM83 has a 16-bit address bus and an 8-bit data bus, so the whole machine is one flat 64 KiB space:

| Range | Size | What lives there | SameBoy read / write handler |
|---|---|---|---|
| `0x0000–0x3FFF` | 16 KiB | ROM bank 0 (fixed, but remappable on MBC1 large-ROM mode) | `read_rom` / `write_mbc` |
| `0x4000–0x7FFF` | 16 KiB | Switchable ROM bank `1..N` | `read_mbc_rom` / `write_mbc` |
| `0x8000–0x9FFF` | 8 KiB | VRAM: tile data `0x8000–0x97FF`, tile maps `0x9800–0x9FFF` (CGB: 2 banks via `VBK`) | `read_vram` / `write_vram` |
| `0xA000–0xBFFF` | 8 KiB | External cartridge SRAM (or MBC3 RTC registers) | `read_mbc_ram` / `write_mbc_ram` |
| `0xC000–0xCFFF` | 4 KiB | WRAM bank 0 | `read_ram` / `write_ram` |
| `0xD000–0xDFFF` | 4 KiB | WRAM bank 1 (CGB: banks 1–7 via `SVBK`) | `read_banked_ram` / `write_banked_ram` |
| `0xE000–0xFDFF` | ~7.5 KiB | Echo RAM: a mirror of `0xC000–0xDDFF` | `read_ram` / `read_banked_ram` |
| `0xFE00–0xFE9F` | 160 B | OAM: 40 sprites × 4 bytes (Y, X, tile, attributes) | inside `read_high_memory` / `write_oam` |
| `0xFEA0–0xFEFF` | 96 B | Unusable (model-specific return values) | inside `read_high_memory` |
| `0xFF00–0xFF7F` | 128 B | Memory-mapped I/O registers (`JOYP`, `DIV`, `TIMA`, `IF`, `LCDC`, `STAT`, `LY`, NRxx sound, …) | `read_high_memory` / `write_high_memory` |
| `0xFF80–0xFFFE` | 127 B | HRAM (fast, usable during OAM DMA) | `gb->hram[addr - 0xFF80]` |
| `0xFFFF` | 1 B | `IE`: Interrupt Enable | `gb->interrupt_enable` |

### How SameBoy routes an access

`GB_read_memory(gb, addr)` and `GB_write_memory(gb, addr, value)` (`Core/memory.c`) don't use a long `if` chain. They index a **16-entry function-pointer table by the top nibble of the address**:

```c
uint8_t data = read_map[addr >> 12](gb, addr);   // GB_read_memory
write_map[addr >> 12](gb, addr, value);          // GB_write_memory
```

`read_map` sends `0x0–0x3` to `read_rom`, `0x4–0x7` to `read_mbc_rom`, `0x8–0x9` to `read_vram`, `0xA–0xB` to `read_mbc_ram`, `0xC`/`0xE` to `read_ram`, `0xD` to `read_banked_ram` and `0xF` to `read_high_memory`. `read_high_memory` then splits the last 4 KiB by finer ranges: `< 0xFE00` echo RAM, `< 0xFF00` OAM (returning `0xFF` while OAM is blocked by the PPU or an active DMA), `< 0xFF80` I/O, and the rest HRAM/`IE`. This makes the common path one shift and one indirect call, and it is also where SameBoy reproduces hardware quirks such as the DMG **OAM corruption bug** (`GB_trigger_oam_bug_read`).

### Memory Bank Controllers (MBCs)

The CPU can only see 32 KiB of ROM at a time, so cartridges carry an MBC chip. **Writes** into the ROM area don't change ROM: they are commands to the MBC. In SameBoy every write to `0x0000–0x7FFF` goes to `write_mbc`, which updates the controller's registers, and `GB_update_mbc_mappings` (`Core/mbc.c`) then recomputes `gb->mbc_rom_bank`, `gb->mbc_rom0_bank` and `gb->mbc_ram_bank`.

| Write range | MBC1 | MBC3 | MBC5 |
|---|---|---|---|
| `0x0000–0x1FFF` | RAM enable (`value & 0xF == 0xA`) | RAM + RTC enable | RAM enable (`value == 0x0A`) |
| `0x2000–0x3FFF` | `bank_low` (5 bits) | ROM bank (7 bits; 8 on MBC30) | `0x2000–0x2FFF`: ROM bank low 8 bits; `0x3000–0x3FFF`: bit 8 |
| `0x4000–0x5FFF` | `bank_high` (2 bits) | RAM bank `0–3`, or RTC register `0x08–0x0C` | RAM bank (0–15) |
| `0x6000–0x7FFF` | banking `mode` | latch RTC (write 0 then 1) | — |

Key behaviours visible in `GB_update_mbc_mappings`:

- **MBC1:** `rom_bank = bank_low | (bank_high << 5)`. In mode 1, `bank_high` also selects the RAM bank and remaps bank 0 (`mbc_rom0_bank = bank_high << 5`). Writing bank 0 maps bank **1**, the classic MBC1 "bank 0 → 1" rule, so banks `0x20/0x40/0x60` are unreachable in the upper window. MBC1M multicarts (`GB_MBC1M_WIRING`) shift by 4 instead of 5.
- **MBC3:** `rom_bank = mbc3.rom_bank & 0x7F` (full byte on MBC30), and bank 0 becomes 1. When `ram_bank` has bit 3 set (`rtc_mapped`), `0xA000–0xBFFF` reads the real-time clock instead of SRAM.
- **MBC5:** `rom_bank = rom_bank_low | (rom_bank_high << 8)`, a 9-bit bank number (up to 8 MiB). Unlike MBC1/3, **bank 0 is allowed** in the switchable window.

---

## 2. SM83 CPU and cycle-accurate timing

> **In plain words:** the CPU is a simple 8-bit processor that reads one instruction after another. Every memory access takes a fixed slice of time, and SameBoy moves the rest of the console forward by exactly that much after each access, which is why games that rely on precise timing still work.

### Registers

| Register | Width | Use |
|---|---|---|
| `A`, `F` (`AF`) | 8+8 | Accumulator; flags in the upper nibble of `F`: **Z** (zero), **N** (subtract), **H** (half-carry), **C** (carry) |
| `B C`, `D E`, `H L` | 8 each, or 16 as pairs | General purpose; `HL` is the main pointer register (`[HL]` operands) |
| `SP` | 16 | Stack pointer (stack grows downwards) |
| `PC` | 16 | Program counter |

The SM83 is close to the Z80/8080 but drops the `IX/IY` index registers, the shadow registers and the separate I/O space. I/O is memory-mapped at `0xFF00+`, with fast `LDH [0xFF00+n], A` forms.

### Decoding and execution

`Core/sm83_cpu.c` holds a 256-entry table `static opcode_t *opcodes[256]`. `GB_cpu_run` fetches the opcode at `PC` and calls `opcodes[opcode](gb, opcode)`; `0xCB` dispatches to a second table of bit operations. The very common `LD r, r'` instructions are pre-generated with macros, one function per register pair, to avoid decoding at runtime.

### T-cycles vs M-cycles

- **T-cycle:** one tick of the 4.194304 MHz master clock (8.388608 MHz in CGB double-speed).
- **M-cycle:** one machine cycle = **4 T-cycles**, the time of one memory access. Every instruction takes a whole number of M-cycles (`NOP` = 1, `LD A,[HL]` = 2, `CALL nn` = 6).

SameBoy is accurate at the **sub-instruction** level: it doesn't run a whole instruction and then charge its total cost. Each memory access inside an instruction goes through `cycle_read` / `cycle_write`, which first flush pending time to the rest of the system. `GB_advance_cycles` (`Core/timing.c`) then steps the timer (`timers_run`), OAM/HDMA DMA, the PPU (`GB_display_run`) and the APU by that many cycles. Because of this, a write to a PPU register lands on the exact T-cycle the hardware would see it, and mid-scanline raster effects render correctly. Double speed is handled in `GB_advance_cycles` by doubling cycles for the other components when `cgb_double_speed` is off.

### Interrupts (`IME`, `IE`, `IF`)

| Bit | Source | Vector |
|---|---|---|
| 0 | VBlank (PPU enters line 144) | `0x0040` |
| 1 | STAT / LCD (mode or `LY == LYC` conditions selected in `STAT`) | `0x0048` |
| 2 | Timer (`TIMA` overflow) | `0x0050` |
| 3 | Serial transfer complete | `0x0058` |
| 4 | Joypad (a selected button line goes high → low) | `0x0060` |

- **`IF` (`0xFF0F`)**: request bits, set by hardware (`gb->io_registers[GB_IO_IF]`).
- **`IE` (`0xFFFF`)**: enable mask (`gb->interrupt_enable`).
- **`IME`**: master enable flip-flop (`gb->ime`), set by `EI` (one instruction late, tracked with `ime_toggle`) or `RETI`, and cleared by `DI` or by taking an interrupt.

Each time `GB_cpu_run` starts, it computes `interrupt_queue = IE & IF & 0x1F`. If `IME` is set and the queue is non-zero, it performs the **5 M-cycle dispatch**: two idle cycles, push the high byte of `PC`, push the low byte, then jump. The lowest set bit wins, its `IF` bit is cleared, and `PC = 0x40 + 8 * bit`. SameBoy even models the edge case where the second push lands on `IF` itself (`SP == 0xFF10`) and cancels the interrupt, jumping to `0x0000`. `HALT` wakes on `IE & IF` even when `IME` is off; in that case it continues without jumping to a vector (and the DMG **HALT bug** repeats the next byte).

---

## 3. PPU (Pixel Processing Unit) pipeline

> **In plain words:** the screen is drawn one line at a time, left to right, like a printer. For each line the PPU first finds which sprites are on it, then pushes pixels out one by one, then rests briefly before the next line. After 144 visible lines it rests for 10 more lines (VBlank), which is when games safely update graphics.

### Frame timing

- Screen: **160 × 144** pixels (`WIDTH`, `LINES` in `Core/display.c`).
- One line = **456 T-cycles**; one frame = **154 lines** (`VIRTUAL_LINES = LCDC_PERIOD / LINE_LENGTH`) = 70,224 T-cycles ≈ **59.7 Hz**.
- `LY` (`0xFF44`) counts `0–153`. Lines `0–143` are visible; `144–153` are **VBlank**.

### PPU modes (`STAT` bits 0–1)

| Mode | Name | Duration | What the PPU does | CPU access |
|---|---|---|---|---|
| 2 | OAM scan | 80 T | Scans all 40 OAM entries; picks up to **10 sprites** whose Y range covers `LY` | OAM blocked |
| 3 | Drawing | 172–289 T (variable) | Fetches tiles and pushes pixels to the LCD | OAM + VRAM blocked |
| 0 | HBlank | rest of the 456 T | Idle; CGB HDMA runs here | Free |
| 1 | VBlank | 10 lines (4560 T) | Idle; VBlank interrupt at line 144 | Free |

`GB_display_run` is a state machine stepped by the cycles that `GB_advance_cycles` hands it. When the mode changes it sets `gb->mode_for_interrupt` and calls `GB_STAT_update`, which raises the STAT interrupt only on a **rising edge** of the combined condition (mode 0/1/2 sources plus `LY == LYC`). That edge rule is why "STAT blocking" behaves like real hardware.

Mode 3 has a variable length because the fetcher stalls: discarding `SCX & 7` pixels at the start of the line, starting the window, and fetching each sprite all add cycles.

### Tiles, maps and layers

- **Tile data** (`0x8000–0x97FF`): 384 tiles of 8×8 pixels, 2 bits per pixel, 16 bytes per tile (two bitplanes per row). `LCDC` bit 4 picks unsigned addressing from `0x8000` or signed addressing from `0x9000`.
- **Tile maps** (`0x9800` and `0x9C00`): 32×32 tile indices. `LCDC` bits 3 and 6 choose the map for the background and the window. On CGB, VRAM bank 1 holds per-tile attributes (palette, bank, flip, priority).
- **Background**: scrolled by `SCX`/`SCY`, and wraps around.
- **Window**: an unscrolled second layer positioned with `WX - 7` and `WY`, with its own internal line counter.
- **Sprites (objects)**: from OAM, 8×8 or 8×16 (`LCDC` bit 2), max 10 per line.

### Pixel FIFO

The real PPU doesn't draw a line from a framebuffer copy. It streams pixels through **two 8-pixel FIFOs**, and SameBoy models them directly (`GB_fifo_t bg_fifo, oam_fifo` in `gb.h`, `GB_FIFO_LENGTH 8` in `display.h`):

1. A **fetcher** reads the tile number, then the low and high bitplane bytes, and pushes 8 background pixels with `fifo_push_bg_row` (handling X-flip and the CGB palette/priority bits).
2. When a sprite's X position is reached, the fetcher pauses and its row is merged into the object FIFO with `fifo_overlay_object_row`.
3. Each dot, one pixel is popped from each FIFO (`fifo_pop`) and **mixed**: object colour 0 is transparent; the object's "behind BG" attribute lets BG colours 1–3 win; on DMG the sprite with the lower X wins, on CGB the lower OAM index wins. The result goes through `BGP`/`OBP0`/`OBP1` (or CGB palette RAM) and is written to `gb->screen`.

### OAM DMA

Writing `XX` to `DMA` (`0xFF46`) copies `XX00–XX9F` into OAM over 160 M-cycles. During the copy most of the bus is unavailable, so games run their DMA routine from HRAM. In SameBoy, reads of OAM during an active DMA return `0xFF`, as shown in `read_high_memory` above.

---

## 4. APU (Audio Processing Unit) and joypad I/O

> **In plain words:** the Game Boy has four tiny sound generators: two beepers, one that plays a short custom waveform, and one that makes noise. A shared clock tick tells each of them when to fade, shorten or slide their notes. The buttons are read through one register that the game has to ask, half the buttons at a time.

### The four channels (`NR10–NR52`, `0xFF10–0xFF26`, wave RAM `0xFF30–0xFF3F`)

| Channel | SameBoy index | Sound | Controls |
|---|---|---|---|
| 1: Pulse + sweep | `GB_SQUARE_1` | Square wave, 4 duty cycles (12.5 / 25 / 50 / 75 %) | Frequency sweep (`NR10`), length, volume envelope |
| 2: Pulse | `GB_SQUARE_2` | Square wave | Length, volume envelope (no sweep) |
| 3: Wave | `GB_WAVE` | Plays 32 × 4-bit samples from wave RAM | Length, output level 0 / 100 / 50 / 25 % |
| 4: Noise | `GB_NOISE` | Pseudo-random noise from an **LFSR** (15-bit, or 7-bit "metallic" mode) | Length, envelope, clock divider/shift |

The noise channel's LFSR feedback in SameBoy is `(lfsr ^ (lfsr >> 1) ^ 1) & 1` (`lfsr_feedback` in `Core/apu.c`), shifted in on each noise clock. `NR50`/`NR51` set master volume and route each channel to the left/right output, and `NR52` turns the whole APU on or off.

### Frame sequencer

The APU's "slow" clock is driven by the **DIV** register (`GB_apu_div_event`): every tick increments `gb->apu.div_divider` at 512 Hz, and the low bits decide what gets clocked:

| Condition in SameBoy | Rate | Clocks |
|---|---|---|
| `(div_divider & 1) == 1` | 256 Hz | **Length** counters: a channel turns off when its length runs out |
| `(div_divider & 3) == 3` | 128 Hz | **Sweep** on channel 1 |
| `(div_divider & 7) == 7` | 64 Hz | **Volume envelopes** on channels 1, 2 and 4 |

Because it is tied to `DIV`, a game writing to `DIV` (which resets it) can shift the sequencer, and SameBoy reproduces that.

### Joypad matrix (`JOYP` / `P1`, `0xFF00`)

The eight buttons are wired as a **2 × 4 matrix**:

- Bit 4 low → read the **D-pad** (Right, Left, Up, Down on bits 0–3).
- Bit 5 low → read the **buttons** (A, B, Select, Start on bits 0–3).
- Bits 0–3 are **active-low**: `0` means pressed.

A game polls by writing `0x20` or `0x10` to `0xFF00` and reading the low nibble back, usually several times to let the lines settle. `GB_update_joyp` (`Core/joypad.c`) rebuilds the low nibble from the selected group(s) using `get_input`, which also models **key bounce** (`key_bounce_timing`). If any selected line goes from 1 to 0, it sets bit 4 of `IF`, the **joypad interrupt** (vector `0x0060`), which is also what wakes the CPU from `STOP`.

---

## 5. Why this matters for PuppetMon

PuppetMon's stream effects ("give Pikachu 1 HP", "swap the A/B buttons", "freeze the player") come down to the parts above:

- **Memory edits** (HP, money, items) are writes into **WRAM/HRAM**. They must go through SameBoy's bus (`GB_write_memory` / the memory callbacks), not raw pointers, so banked WRAM (CGB `SVBK`) and MBC SRAM stay consistent.
- **Input effects** (inverted controls, button lock) belong at the **joypad** layer (`GB_set_key_state` before `GB_update_joyp`), so the game still sees a believable `JOYP` value and joypad interrupt.
- **Timing-sensitive effects** should be applied between frames (VBlank, `LY == 144`), when games themselves update state, to avoid tearing or half-updated values.
