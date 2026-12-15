# Game Boy (DMG/CGB) Hardware Architecture & SameBoy Core Breakdown

This document maps the Game Boy (DMG/CGB) hardware architecture directly to the `LIJI32/SameBoy` C core (`Core/`) that PuppetMon targets via WebAssembly.

---

## 1. System Bus & Memory Map (`0x0000–0xFFFF`)

### Plain-Language Summary
Every byte the CPU reads or writes passes through a single 16-bit address space (`0x0000–0xFFFF`) split into 4 KB pages, where ROM cartridge banks, video RAM, work RAM, sprite attributes, and hardware I/O registers each sit at fixed address windows.

### SameBoy Dispatch & Address Space

In `Core/memory.c`, `GB_read_memory(gb, addr)` and `GB_write_memory(gb, addr, value)` route every 16-bit bus access using the upper 4 bits (`addr >> 12`) through two 16-entry function-pointer tables (`read_map[16]` and `write_map[16]`):

| Page (`addr >> 12`) | Address Range | Region | Read / Write Handler |
|---|---|---|---|
| `0x0–0x3` | `0x0000–0x3FFF` | Fixed ROM Bank 0 (`rom0`) | `read_rom` / `write_mbc` |
| `0x4–0x7` | `0x4000–0x7FFF` | Switchable ROM Bank (`1..N`) | `read_mbc_rom` / `write_mbc` |
| `0x8–0x9` | `0x8000–0x9FFF` | Video RAM (8 KB DMG, 2×8 KB CGB via `VBK`) | `read_vram` / `write_vram` |
| `0xA–0xB` | `0xA000–0xBFFF` | External Cartridge SRAM / MBC RTC | `read_mbc_ram` / `write_mbc_ram` |
| `0xC` | `0xC000–0xCFFF` | Fixed Work RAM Bank 0 (4 KB) | `read_ram` / `write_ram` |
| `0xD` | `0xD000–0xDFFF` | Switchable Work RAM (`SVBK` 1–7 on CGB) | `read_banked_ram` / `write_banked_ram` |
| `0xE` | `0xE000–0xFDFF` | Echo RAM (mirrors `0xC000–0xDDFF`) | `read_ram` / `write_ram` |
| `0xF` | `0xFE00–0xFE9F` | OAM (Object Attribute Memory, 40 sprites × 4B) | `read_high_memory` / `write_high_memory` |
| `0xF` | `0xFEA0–0xFEFF` | Unusable / OAM-blocked region | `read_high_memory` / `write_high_memory` |
| `0xF` | `0xFF00–0xFF7F` | Memory-mapped I/O (`JOYP`, `STAT`, `LCDC`, APU, Timers) | `read_high_memory` / `write_high_memory` |
| `0xF` | `0xFF80–0xFFFE` | High RAM (HRAM, 127 bytes, DMA-safe) | `gb->hram[addr - 0xFF80]` |
| `0xF` | `0xFFFF` | Interrupt Enable (`IE`) | `gb->interrupt_enable` |

Two hardware edge cases enforced in `GB_read_memory` / `GB_write_memory` (`Core/memory.c`):
- **OAM DMA Bus Conflicts:** During active OAM DMA (`is_addr_in_dma_use`), accesses on the contended bus return or redirect toward the currently transferred byte (`gb->dma_current_src - 1`), while HRAM (`0xFF80–0xFFFE`) remains CPU-accessible.
- **Open Bus Decay:** Reads and writes on the main bus update `gb->data_bus` and reset `gb->data_bus_decay_countdown`, modeling floating bus capacitance when unmapped space is read.

### Memory Bank Controllers (MBC1 / MBC3 / MBC5)

Because cartridge ROM/RAM writes hit `write_mbc` (`Core/memory.c`) rather than mutating ROM, writes in `0x0000–0x7FFF` update controller registers and trigger `GB_update_mbc_mappings(gb)` (`Core/mbc.c`):

- **MBC1 (`GB_MBC1`):**
  - `0x0000–0x1FFF`: `mbc_ram_enable = (value & 0xF) == 0xA`.
  - `0x2000–0x3FFF`: 5-bit `bank_low`; `0x4000–0x5FFF`: 2-bit `bank_high`; `0x6000–0x7FFF`: `mode` bit.
  - `GB_update_mbc_mappings` forces `(mbc_rom_bank & 0x1F) == 0` up by `1` (the `0x00/0x20/0x40/0x60` -> `+1` quirk). In `mode == 1`, `bank_high` also shifts `mbc_rom0_bank` (`bank_high << 5`) and selects `mbc_ram_bank`.
- **MBC3 (`GB_MBC3`):**
  - `0x2000–0x3FFF` selects 7-bit ROM bank (`& 0x7F`, mapping `0 -> 1`).
  - `0x4000–0x5FFF` maps either SRAM bank `0–3` or sets `mbc3.rtc_mapped = value & 8` to expose Real-Time Clock registers (`0x08–0x0C`) at `0xA000–0xBFFF`.
- **MBC5 (`GB_MBC5`):**
  - Combines `rom_bank_low` (`0x2000–0x2FFF`) and `rom_bank_high` (`0x3000–0x3FFF`) into a 9-bit ROM bank index (`rom_bank_low | (rom_bank_high << 8)`) allowing bank `0` in `0x4000–0x7FFF` as well, plus 4-bit `ram_bank` (and optional rumble bit `3` on rumble carts).

---

## 2. SM83 CPU & Cycle-Accurate Timing

### Plain-Language Summary
The Sharp SM83 core steps through opcodes M-cycle by M-cycle, keeping timers, DMA, PPU, and APU synchronized on every bus read/write rather than catching up only at frame boundaries.

### Registers & Execution Loop

In `Core/gb.h`, CPU state lives in `GB_gameboy_t`'s register union:
- **16-bit / paired 8-bit registers:** `AF` (`A` accumulator + `F` flags: Zero, Subtract, Half-Carry, Carry), `BC`, `DE`, `HL`, `SP` (Stack Pointer), `PC` (Program Counter).
- **Interrupt Control:** `gb->ime` (Interrupt Master Enable, with delayed `ime_toggle` after `EI`), `IE` (`0xFFFF`, `gb->interrupt_enable`), and `IF` (`0xFF0F`, `gb->io_registers[GB_IO_IF]`).

In `Core/sm83_cpu.c`, `GB_cpu_run(gb)` handles:
1. **`STOP` / `HALT` states:** Including the DMG HALT bug (`!effective_ime && interrupt_queue` wakes without servicing the vector, setting `halt_bug` if triggered on entry so `PC` fails to increment on the next opcode fetch).
2. **Interrupt Dispatch (5 M-cycles):** Checks `interrupt_queue = IE & IF & 0x1F`. When `effective_ime && interrupt_queue`, the core performs two internal wait/PC cycles, pushes `PC >> 8` then `PC & 0xFF` onto `--SP`, re-evaluates `IE` mid-push (allowing an `IE` write to cancel or redirect the jump to `0x0000`), clears the winning bit in `IF`, clears `IME`, and jumps to `interrupt_bit * 8 + 0x40`:
   - Bit 0 (`0x0040`): **VBlank**
   - Bit 1 (`0x0048`): **STAT (LCD)**
   - Bit 2 (`0x0050`): **Timer**
   - Bit 3 (`0x0058`): **Serial**
   - Bit 4 (`0x0060`): **Joypad**
3. **Opcode Dispatch:** Fetches `opcode = cycle_read(gb, gb->pc++)` and calls `opcodes[opcode](gb, opcode)`.

### T-Cycle vs. M-Cycle Synchronization

While instructions take integer M-cycles (1 M-cycle = 4 DMG T-cycles at 4.194304 MHz, or 2× clock in CGB double-speed mode), bus accesses do not wait for an instruction to finish. CPU helpers call `GB_advance_cycles(gb, cycles)` (`Core/timing.c`) *between* sub-operations (`cycle_read`, `cycle_write`, and OAM/VRAM conflict helpers in `Core/sm83_cpu.c`):
- Timers (`timers_run`) and camera run at CPU clock speed.
- Double-speed alignment shifts `cycles <<= 1` when `!gb->cgb_double_speed` before feeding fixed-rate subsystems, advancing `cycles_since_last_sync` and VGM/APU clocks, while updating open-bus decay.

---

## 3. PPU (Pixel Processing Unit) Pipeline

### Plain-Language Summary
Every frame draws 144 visible scanlines plus 10 VBlank lines (`LY 0–153`), stepping through OAM search, FIFO pixel rendering, and HBlank per scanline while gating CPU access to VRAM and OAM.

### Scanline Timing & PPU Modes

From `Core/display.c`, each scanline takes `LINE_LENGTH = 456` T-cycles across `154` total lines (`144` active + `10` VBlank = `70,224` T-cycles/frame):

- **Mode 2 — OAM Scan (`80` T-cycles, `LY 0–143`):** Scans the 40 OAM entries (`object_t`: `y, x, tile, flags`), collecting up to 10 visible sprites on the line into `visible_objs` while blocking CPU OAM access (`oam_read_blocked`, `oam_write_blocked`).
- **Mode 3 — Pixel Transfer / Drawing (`172+` T-cycles, variable by `SCX % 8`, sprites, and window):** Locks both OAM and VRAM (`vram_read_blocked`, `vram_write_blocked`, plus CGB palettes) while pushing pixels to the screen.
- **Mode 0 — HBlank (`~204` remaining T-cycles, shorter when Mode 3 stretches):** Releases OAM/VRAM locks and optionally triggers a 16-byte CGB HBlank HDMA block (`hdma_on_hblank`).
- **Mode 1 — VBlank (`LY 144–153`, `4,560` T-cycles):** Sets `IF` bit 0 (`VBlank`), calls `GB_display_vblank`, and leaves VRAM/OAM unlocked for game updates.

`GB_STAT_update(gb)` (`Core/display.c`) updates `STAT` bit 2 (`LY == LYC` via `ly_for_comparison`) and computes a unified `stat_interrupt_line` from bits `3` (Mode 0), `4` (Mode 1), `5` (Mode 2), and `6` (`LY=LYC`); `IF` bit 1 fires strictly on a **rising edge** (`stat_interrupt_line && !previous_interrupt_line`), preserving hardware STAT blocking.

### Pixel FIFO, Tile Maps & Priority

- Background and Window 2bpp tile rows are decoded into `gb->bg_fifo` 8 pixels at a time by `fifo_push_bg_row(&gb->bg_fifo, lower, upper, palette, bg_priority, flip_x)`.
- Sprites encountered at `lcd_x` stall the background FIFO and merge into `gb->oam_fifo` via `fifo_overlay_object_row`, keeping non-zero pixels ordered by OAM/X priority.
- Mixing pops 1 pixel from `bg_fifo` and `oam_fifo` per dot:
  - Color `0` in `oam_fifo` is transparent (BG wins).
  - On DMG, OAM `OBJ-to-BG Priority` bit hides non-zero BG colors `1–3` behind BG; on CGB, BG attribute priority and `LCDC.0` master-priority bit interact before final palette lookup into `gb->screen`.

---

## 4. APU (Audio Processing Unit) & Joypad I/O

### Plain-Language Summary
Four synthesized sound channels are clocked by a 512 Hz `DIV`-derived frame sequencer, while controller buttons are read by driving column select lines on register `0xFF00` (`P1`/`JOYP`).

### APU Channels & Frame Sequencer

SameBoy synthesizes 4 stereo-panned channels (`NR50` master volume, `NR51` L/R routing, `NR52` master enable):
1. **Channel 1 (`GB_SQUARE_1`):** Pulse wave with duty cycle (`NR11`), volume envelope (`NR12`), frequency sweep (`NR10`), and length counter.
2. **Channel 2 (`GB_SQUARE_2`):** Pulse wave with duty, envelope, and length counter (no sweep).
3. **Channel 3 (Wave):** 32×4-bit programmable Wave RAM (`0xFF30–0xFF3F`) with output level shift (`NR32`).
4. **Channel 4 (Noise):** 15-bit/7-bit LFSR (`GB_noise_channel`) with polynomial clock divider and envelope.

Instead of a standalone timer, bit 4 (or bit 5 in CGB double-speed) falling edges of `DIV` call `GB_apu_div_event(gb)` (`Core/apu.c`) at **512 Hz**, incrementing `gb->apu.div_divider`:
- **256 Hz (`(div_divider & 1) == 1`):** Steps all 4 channel length counters (`pulse_length`), silencing channels on zero.
- **128 Hz:** Clocks Channel 1 frequency sweep.
- **64 Hz (`(div_divider & 7) == 7` / envelope clock):** Clocks volume envelopes on Channels 1, 2, and 4.

### Joypad Matrix Polling (`0xFF00` / `P1`)

The 8 buttons share 4 active-low data bits (`0–3`) multiplexed by active-low select bits `4` (directions) and `5` (buttons) in `JOYP` (`0xFF00`). In `Core/joypad.c`, `GB_update_joyp(gb)` inspects `(JOYP >> 4) & 3`:
- `2` (`P14 = 0`): Outputs Right, Left, Up, Down on bits `0–3` (and forces opposing D-pad pairs apart unless `illegal_inputs_allowed` is set).
- `1` (`P15 = 0`): Outputs A, B, Select, Start on bits `0–3`.
- `0` (both lines low): Wired-AND of directions and action buttons; `3` returns `0x0F` (unless SGB multiplayer ID is read).

Any high-to-low transition (`1 -> 0`) on bits `0–3` raises `IF` bit 4 (`0x10`, Joypad interrupt) and can wake the SM83 from `STOP` mode (`Core/sm83_cpu.c`).
