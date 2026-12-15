# Game Boy (DMG / CGB) Hardware & SameBoy Core Architecture

A systems-level breakdown of the Nintendo Game Boy (DMG) and Game Boy Color (CGB) hardware architecture and how **SameBoy** (`Core/memory.c`, `Core/sm83_cpu.c`, `Core/display.c`, `Core/apu.c`) models it with cycle-level fidelity.

---

## 1. System Bus & Memory Map (`0x0000–0xFFFF`)

> **In plain English:** The Game Boy's CPU can only "see" 65,536 memory addresses (`0x0000` to `0xFFFF`) at once. To run big games, cartridges swap different chunks ("banks") of ROM and save RAM into fixed windows of that address space, while specific address ranges are wired directly to video memory, sprite tables, and hardware control registers.

The Sharp SM83 drives a **16-bit address bus** (64 KiB flat address space) and an **8-bit data bus**. There is no separate I/O port space (`IN`/`OUT`); all peripherals are **memory-mapped**.

| Address Range | Size | Region | Notes (DMG vs. CGB) |
| :--- | :--- | :--- | :--- |
| `0x0000–0x3FFF` | 16 KiB | **ROM0** (Fixed ROM Bank) | Always Bank `0` (except during boot ROM overlay `0x0000–0x00FF` on DMG or `0x0000–0x08FF` on CGB). |
| `0x4000–0x7FFF` | 16 KiB | **ROMX** (Switchable ROM Bank) | Bank `1..N` selected via the cartridge's Memory Bank Controller (MBC). |
| `0x8000–0x9FFF` | 8 KiB | **VRAM** (Video RAM) | Tile data + tile maps. DMG: 1 bank. CGB: 2 banks switched via `VBK` (`0xFF4F`, bit 0). |
| `0xA000–0xBFFF` | 8 KiB | **SRAM** (External Cartridge RAM) | Optional battery-backed save RAM or MBC3 RTC registers, gated by MBC RAM Enable. |
| `0xC000–0xCFFF` | 4 KiB | **WRAM0** (Work RAM Bank 0) | Fixed internal work RAM. |
| `0xD000–0xDFFF` | 4 KiB | **WRAMX** (Work RAM Bank 1 / Switchable) | DMG: fixed Bank 1. CGB: Banks `1–7` selected via `SVBK` (`0xFF70`, bits `0–2`; writing `0` maps Bank `1`). |
| `0xE000–0xFDFF` | 7,680 B | **Echo RAM** | Hardware mirror of `0xC000–0xDDFF` (same chip-select lines on the bus; discouraged by Nintendo). |
| `0xFE00–0xFE9F` | 160 B | **OAM** (Object Attribute Memory) | Holds 40 sprite entries × 4 bytes each (`Y`, `X`, `Tile`, `Flags`). |
| `0xFEA0–0xFEFF` | 96 B | **Prohibited / Unusable** | Unmapped; reads return `0xFF` (or OAM-corruption behavior on DMG), writes are ignored. |
| `0xFF00–0xFF7F` | 128 B | **I/O Registers** | Joypad, Serial, Timer, APU, PPU, DMA, CGB speed/palette/bank registers. |
| `0xFF80–0xFFFE` | 127 B | **HRAM** (High RAM) | Fast internal zero-page RAM; remains CPU-accessible during OAM DMA (`0xFF46`). |
| `0xFFFF` | 1 B | **IE** (Interrupt Enable) | Bitmask enabling VBlank, STAT, Timer, Serial, and Joypad interrupts. |

### Memory Bank Controllers (MBC1 / MBC3 / MBC5)

Cartridges exceed 32 KiB by placing a mapper chip on the cartridge PCB. Because ROM is read-only, **writes to `0x0000–0x7FFF` are intercepted by the MBC** as register writes rather than mutating ROM:

- **MBC1** (up to 2 MiB ROM / 32 KiB RAM):
  - `0x0000–0x1FFF`: **RAM Enable** (`0x0A` in lower 4 bits enables SRAM).
  - `0x2000–0x3FFF`: **5-bit ROM Bank** (`bits 0–4`). Writing `0x00` automatically translates to `0x01` (preventing Bank `0` from being mapped twice, which also skips banks `0x20`, `0x40`, `0x60` unless compensated).
  - `0x4000–0x5FFF`: **2-bit RAM Bank / Upper ROM Bank** (`bits 0–1`).
  - `0x6000–0x7FFF`: **Banking Mode** (`0` = ROM mode, `1` = RAM/advanced ROM mode where `0x0000–0x3FFF` and `0xA000–0xBFFF` also shift).
- **MBC3** (up to 2 MiB ROM / 32 KiB RAM + Real-Time Clock):
  - `0x0000–0x1FFF`: RAM & RTC Enable (`0x0A`).
  - `0x2000–0x3FFF`: **7-bit ROM Bank** (`1–127`, `0` maps to `1`).
  - `0x4000–0x5FFF`: `0x00–0x03` selects SRAM bank; `0x08–0x0C` maps an **RTC register** (Seconds, Minutes, Hours, Day Low, Day High/Control) into `0xA000–0xBFFF`.
  - `0x6000–0x7FFF`: **RTC Latch** — writing `0x00` followed by `0x01` snapshots the live RTC counters into latched registers for tear-free reads.
- **MBC5** (up to 8 MiB ROM / 128 KiB RAM, common in CGB titles like Pokémon Gold/Silver/Crystal):
  - `0x2000–0x2FFF`: Lower 8 bits of ROM bank (`0–255`; Bank `0` *is* selectable here).
  - `0x3000–0x3FFF`: 9th bit of ROM bank (`bit 0`), supporting up to 512 banks.
  - `0x4000–0x5FFF`: 4-bit RAM bank (`0–15`; bit 3 also drives the rumble motor on rumble carts).

### SameBoy Memory Routing (`Core/memory.c`)

SameBoy routes all CPU and peripheral accesses through `GB_read_memory(gb, addr)` and `GB_write_memory(gb, addr)` (while debuggers use `GB_safe_read_memory` to inspect state without triggering hardware side effects or watchpoints):

1. **Region & Mode Dispatch:** `GB_read_memory` / `GB_write_memory` decode the upper nibble/page of the 16-bit address, enforce PPU access restrictions (VRAM is locked returning `0xFF` during PPU Mode 3; OAM is locked during Modes 2 and 3), and route `0xE000–0xFDFF` directly to WRAM.
2. **OAM DMA (`0xFF46`):** Writing `XX` to `0xFF46` copies 160 bytes from `0xXX00–0xXX9F` into `0xFE00–0xFE9F` over **160 M-cycles** (640 T-cycles). During OAM DMA, the CPU is restricted to HRAM (`0xFF80–0xFFFE`) on DMG, which SameBoy models cycle-accurately.
3. **CGB HDMA / GDMA (`0xFF51–0xFF55`):** Supports General-Purpose DMA (halting CPU for instant block transfer to VRAM) and HBlank DMA (transferring 16 bytes per HBlank scanline).
4. **Hooks & Callbacks:** SameBoy's memory functions also invoke registered read/write callbacks and debugger watchpoints, making `GB_read_memory` / `GB_write_memory` the single authoritative choke point for both hardware side effects and future Puppet Mon state-injection hooks.

---

## 2. SM83 CPU & Cycle-Accurate Timing (`Core/sm83_cpu.c`)

> **In plain English:** The Game Boy's brain is a custom 8-bit processor (the Sharp SM83) running at ~4.19 MHz. Every instruction takes a precise number of clock ticks, and SameBoy steps the PPU, APU, and timers *during* each instruction—not just between instructions—so mid-instruction hardware tricks work identically to real silicon.

### Register File

The SM83 is a hybrid between Intel 8080 and Zilog Z80 (lacking Z80's `IX`/`IY` and shadow registers, adding `LD [HLI]/[HLD]`, `LDH`, and `SWAP`):

- **16-bit / paired 8-bit registers:**
  - `AF`: `A` (Accumulator) + `F` (Flags: bit 7 `Z` Zero, bit 6 `N` Subtract, bit 5 `H` Half-Carry, bit 4 `C` Carry; bits `0–3` are always `0`).
  - `BC`, `DE`, `HL`: General-purpose 8-bit pairs or 16-bit pointers (`HL` is the primary memory pointer).
  - `SP`: 16-bit Stack Pointer (grows downward).
  - `PC`: 16-bit Program Counter.

### Interrupts (`IME`, `IE`, `IF`) & Vectoring

Interrupts are controlled by three flags/registers:

- **`IME` (Interrupt Master Enable):** Internal CPU flip-flop (not memory-mapped). Cleared by `DI` and interrupt entry; set by `RETI` immediately and by `EI` **after a 1-instruction delay** (so the instruction immediately following `EI` executes before interrupts can fire).
- **`IE` (`0xFFFF`):** Bitmask of enabled interrupt sources.
- **`IF` (`0xFF0F`):** Bitmask of pending interrupt requests.

When `IME == 1` and `(IE & IF & 0x1F) != 0`, the highest-priority pending bit (lowest bit index) is serviced over **5 M-cycles** (20 T-cycles): 2 wait M-cycles, push `PC` high/low to stack, clear the corresponding `IF` bit and `IME`, and jump to the fixed vector:

| Priority | Bit | Source | Vector |
| :--- | :--- | :--- | :--- |
| 1 (Highest) | 0 | **VBlank** | `0x0040` |
| 2 | 1 | **LCD STAT** | `0x0048` |
| 3 | 2 | **Timer** (`TIMA` overflow) | `0x0050` |
| 4 | 3 | **Serial** (8-bit transfer complete) | `0x0058` |
| 5 (Lowest) | 4 | **Joypad** (pin high-to-low edge) | `0x0060` |

> **HALT Quirk:** When `HALT` executes with `IME == 0` and `(IE & IF & 0x1F) != 0`, the CPU exits HALT immediately without servicing the interrupt and triggers the **HALT bug** (failing to increment `PC` on the next instruction fetch, reading the next byte twice).

### T-Cycle vs. M-Cycle Stepping

- **T-cycles (Clock cycles):** Base oscillator ticks at **4.194304 MHz** (4,194,304 Hz) on DMG, or **8.388608 MHz** in CGB Double-Speed mode (`KEY1` `0xFF4D`).
- **M-cycles (Machine cycles):** `1 M-cycle = 4 T-cycles` (**1.048576 MHz** normal, **2.097152 MHz** double-speed). Every SM83 bus read, write, or internal ALU step takes 1 M-cycle (instructions take 1 to 6 M-cycles).
- **Why SameBoy steps sub-instruction:** A 4-M-cycle instruction like `LD A, [HL]` or `LDH [0xFF40], A` performs its memory access on a specific M-cycle. SameBoy advances the PPU, DMA, Timer (`DIV`/`TIMA`), and APU on **every M-cycle / T-cycle tick** rather than batching cycles after an instruction completes. That ensures mid-scanline raster effects (e.g., changing `SCX` or `LCDC` right before Mode 3 ends) land on the exact pixel column they would on hardware.

---

## 3. PPU (Pixel Processing Unit) Pipeline (`Core/display.c`)

> **In plain English:** The Game Boy draws the `160×144` screen one horizontal line at a time, top to bottom. While a line is being drawn, the CPU is locked out of video memory; between lines (HBlank) and after all 144 lines are finished (VBlank), the game safely updates graphics for the next frame.

### Frame & Scanline Timing (`LY` `0xFF44`)

- **Resolution:** `160 × 144` pixels.
- **Scanlines:** `LY` runs from `0` to `153` (**154 total scanlines**):
  - `LY 0–143`: Visible scanlines.
  - `LY 144–153`: **VBlank** (10 dummy scanlines).
- **Timing:** Each scanline is **456 T-cycles** (114 M-cycles). One full frame = `154 × 456 = 70,224 T-cycles` (**~59.7275 Hz**). Note that in CGB Double-Speed mode, the PPU still runs at the base 4.19 MHz dot clock!

### PPU Modes (`STAT` `0xFF41`, bits `0–1`)

On each visible scanline (`LY 0–143`), the PPU cycles through Modes **2 → 3 → 0**:

1. **Mode 2 — OAM Scan (80 T-cycles):** Scans all 40 entries in OAM (`0xFE00–0xFE9F`) at 2 T-cycles per sprite, selecting up to **10 sprites** whose `Y` range intersects `LY` (8×8 or 8×16 depending on `LCDC.2`). OAM is locked to the CPU.
2. **Mode 3 — Drawing / Pixel Transfer (172–289+ T-cycles):** Pushes 160 pixels to the LCD. Base length is 172 T-cycles, extended by `SCX % 8` fine-scroll discard, Window activation, and per-sprite fetch penalties. Both **VRAM and OAM** (and CGB palette RAM) are locked to the CPU.
3. **Mode 0 — HBlank (87–204 T-cycles):** Remainder of the 456 T-cycle scanline (`456 - 80 - Mode3_duration`). VRAM and OAM are unlocked; CGB HDMA transfers 16 bytes here.
4. **Mode 1 — VBlank (4,560 T-cycles across `LY 144–153`):** Fires the VBlank interrupt (`0x0040`) at `LY = 144`. All video memory is freely accessible.

### Tile Data, Maps, Layers & Pixel FIFO

- **Tile Format (2bpp planar):** Each `8×8` tile is **16 bytes** (2 bytes per row: low bitplane + high bitplane, yielding color indices `0–3`).
- **Tile Data Addressing (`LCDC.4`):**
  - `1`: Unsigned `0x8000–0x8FFF` (tiles `0–255`).
  - `0`: Signed `0x8800–0x97FF` (tiles `-128..127` centered at `0x9000`).
- **Tile Maps:** Two `32×32` tile index grids (`256×256` px) at `0x9800–0x9BFF` and `0x9C00–0x9FFF`. On CGB, VRAM Bank 1 at the same addresses stores per-tile **attribute bytes** (palette `0–7`, VRAM bank `0/1`, X/Y flip, BG-to-OAM priority).
- **Layers & Priority:**
  - **Background (BG):** Scrolled by `SCX` (`0xFF43`) and `SCY` (`0xFF42`), wrapping around the `256×256` map.
  - **Window:** Non-wrapping overlay positioned at `(WX - 7, WY)` (`0xFF4B`, `0xFF4A`) using an internal **window line counter** that increments only on scanlines where the window is actually rendered.
  - **Sprites (OBJ):** Up to 10 per scanline. Priority on DMG is determined by smallest `X` coordinate (then OAM index); on CGB, strictly by **OAM index** (unless `OPRI` `0xFF6C` selects DMG-style priority). Color `0` is always transparent.
- **Pixel FIFO & Framebuffer Output:** During Mode 3, SameBoy's `Core/display.c` models the hardware **Pixel FIFO** (separate BG/Window FIFO and OBJ FIFO fed by 8-pixel fetchers). On each dot, one pixel is popped from the BG/Window FIFO and mixed with any overlapping OBJ pixel according to priority flags and `BGP`/`OBP0`/`OBP1` (DMG) or 15-bit RGB555 palette RAM (CGB), writing the final RGB pixel into the `160×144` output framebuffer.

---

## 4. APU (Audio Processing Unit) & Joypad I/O (`Core/apu.c`, `Core/joypad.c`)

> **In plain English:** The Game Boy synthesizes retro chiptune audio live from four simple sound generators (two square-wave channels, one custom wave channel, and one noise generator), while controller buttons are read by energizing half the button grid at a time and checking which wires drop to zero.

### APU Channels & Frame Sequencer (`Core/apu.c`)

All 4 channels are controlled via `0xFF10–0xFF26` (plus Wave RAM at `0xFF30–0xFF3F`) and mixed into stereo left/right outputs via `NR50` (`0xFF24` master volume) and `NR51` (`0xFF25` channel panning), gated globally by `NR52` (`0xFF26`):

1. **Channel 1 (Pulse A):** Square wave with selectable duty cycle (12.5%, 25%, 50%, 75%), **frequency sweep** (`NR10`), length timer, and volume envelope.
2. **Channel 2 (Pulse B):** Square wave with duty cycle, length timer, and volume envelope (no sweep).
3. **Channel 3 (Wave):** Plays 32 4-bit samples from **Wave RAM** (`0xFF30–0xFF3F`) with 4 volume shift levels (`0%`, `100%`, `50%`, `25%`).
4. **Channel 4 (Noise):** Uses a **15-bit (or 7-bit) Linear Feedback Shift Register (LFSR)** clocked by a polynomial divider + volume envelope for percussion/static effects.

- **Frame Sequencer (512 Hz):** Clocked by falling edges of bit 4 (or bit 5 in CGB double-speed) of the CPU's `DIV` counter (`0xFF04`). It steps through an 8-phase cycle (`0–7`) driving:
  - **Length Counters** at **256 Hz** (steps `0, 2, 4, 6`)
  - **CH1 Frequency Sweep** at **128 Hz** (steps `2, 6`)
  - **Volume Envelopes** at **64 Hz** (step `7`)

### Joypad Matrix Polling (`0xFF00` / `P1` / `JOYP`)

The 8 physical buttons are wired in a **2×4 active-low matrix** (`0` = pressed/selected, `1` = released/unselected):

| Bit | Name | Purpose |
| :--- | :--- | :--- |
| `5` | `P15` (Select Action) | Write `0` to poll `Start` (bit 3), `Select` (bit 2), `B` (bit 1), `A` (bit 0). |
| `4` | `P14` (Select D-Pad) | Write `0` to poll `Down` (bit 3), `Up` (bit 2), `Left` (bit 1), `Right` (bit 0). |
| `3–0` | `P13–P10` (Input) | Read-only button states (`0` = pressed). |

Games write `0x20` (select D-pad) or `0x10` (select Action), wait a few cycles for signal stabilization, and read `0xFF00` multiple times to debounce. Any **high-to-low (`1 → 0`)** transition on `P10–P13` for a selected row sets bit 4 of `IF` (`0xFF0F`), triggering the **Joypad interrupt (`0x0060`)**—commonly used to wake the CPU from `STOP` or `HALT`.
