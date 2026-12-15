# Game Boy (DMG / CGB) Hardware & SameBoy Architecture Notes

Notes from inspecting the pinned SameBoy core (`Core/memory.c`, `Core/sm83_cpu.c`, `Core/display.c`, `Core/apu.c`, `Core/joypad.c`) to understand how memory, CPU stepping, rendering, and I/O interact before hooking into emulator state.

---

## 1. System Bus & 16-Bit Memory Map (`0x0000–0xFFFF`)

The Game Boy uses a unified 16-bit address space (64 KB) with memory-mapped I/O—there are no separate `IN`/`OUT` port instructions. Every CPU or DMA memory access passes through SameBoy's central bus handlers (`GB_read_memory` and `GB_write_memory`), which decode the upper address bits and dispatch to the corresponding subsystem.

| Address Range | Region | Size | Notes & SameBoy Handling |
| :--- | :--- | :--- | :--- |
| `0x0000–0x3FFF` | ROM Bank 0 (Fixed) | 16 KB | Permanently mapped to bank `0x00` (unless overridden by MBC1 multicart/advanced banking). Holds interrupt vectors (`0x0040–0x0060`) and cartridge header (`0x0100–0x014F`). |
| `0x4000–0x7FFF` | Switchable ROM Bank | 16 KB | Mapped dynamically by the cartridge's Memory Bank Controller (MBC). |
| `0x8000–0x9FFF` | Video RAM (VRAM) | 8 KB | Tile data (`0x8000–0x97FF`) and BG/Window tile maps (`0x9800–0x9FFF`). CGB switches between two 8 KB banks via `VBK` (`0xFF4F`). Locked to CPU during PPU Mode 3. |
| `0xA000–0xBFFF` | External Cartridge SRAM | 8 KB | Battery-backed save RAM on the cartridge PCB. Disabled by default until unlocked via MBC register writes. |
| `0xC000–0xCFFF` | Work RAM Bank 0 (WRAM) | 4 KB | Fixed internal system RAM. |
| `0xD000–0xDFFF` | Switchable WRAM Bank | 4 KB | Fixed to Bank 1 on DMG; switchable across Banks 1–7 on CGB via `SVBK` (`0xFF70`). |
| `0xE000–0xFDFF` | Echo RAM | 7.5 KB | Hardware mirror of `0xC000–0xDDFF` caused by incomplete address line decoding on the motherboard (`addr & 0x1FFF`). SameBoy redirects reads/writes directly to WRAM. |
| `0xFE00–0xFE9F` | OAM (Sprite Attribute Table) | 160 B | Stores 40 sprite entries (4 bytes each: Y, X, tile index, flags). Locked during PPU Modes 2 and 3; usually populated via OAM DMA (`0xFF46`). |
| `0xFEA0–0xFEFF` | Unusable / Prohibited | 96 B | Returns `0xFF` (or OAM corruption triggers on DMG during Mode 2). |
| `0xFF00–0xFF7F` | Hardware I/O Registers | 128 B | Control registers for Joypad, Serial, Timer, APU, PPU, and CGB speed/bank switching. |
| `0xFF80–0xFFFE` | High RAM (HRAM) | 127 B | Fast internal CPU scratchpad RAM; remains accessible during OAM DMA transfers when ROM/WRAM buses are occupied. |
| `0xFFFF` | Interrupt Enable (`IE`) | 1 B | Bitmask enabling individual hardware interrupts. |

### Memory Bank Controllers (MBC1 / MBC3 / MBC5) & Bus Routing
Cartridges exceed the 32 KB ROM window by placing an MBC chip on the cartridge board. Writes to `0x0000–0x7FFF` do not modify ROM; instead, the MBC intercepts the address bus and latches bank numbers:

* **MBC1:** Supports up to 2 MB ROM / 32 KB RAM. Writing `0x0A` to `0x0000–0x1FFF` enables SRAM. Writing to `0x2000–0x3FFF` selects the lower 5 bits of the ROM bank (translating `0x00` to `0x01`). Writing to `0x4000–0x5FFF` sets a 2-bit upper ROM bank or RAM bank depending on the banking mode bit (`0x6000–0x7FFF`).
* **MBC3:** Supports up to 2 MB ROM / 32 KB RAM plus a Real-Time Clock (RTC). Writing `0x00–0x7F` to `0x2000–0x3FFF` selects the full 7-bit ROM bank directly, while `0x4000–0x5FFF` selects either SRAM banks `0x00–0x03` or maps RTC registers (`0x08–0x0C`) into `0xA000–0xBFFF`.
* **MBC5:** Supports up to 8 MB ROM / 128 KB RAM with no bank-0 translation quirk (`0x00` maps cleanly to bank 0). Uses `0x2000–0x2FFF` for the lower 8 bits of the ROM bank and `0x3000–0x3FFF` for the 9th bit.
* **SameBoy Routing (`GB_read_memory` / `GB_write_memory`):** SameBoy indexes a jump/handler table using the top bits of the 16-bit address (`addr >> 12` or `addr >> 8`). Cartridge regions delegate to active MBC callbacks (`mbc_read` / `mbc_write`), while `0xFF00–0xFFFF` dispatches through register-specific read/write switch handlers that enforce read-only bits, side-effect resets (like writing to `DIV`), and PPU mode access locks.

---

## 2. Sharp SM83 CPU & Cycle-Accurate Timing

The Game Boy CPU is a Sharp SM83 core (a hybrid between the Intel 8080 and Zilog Z80, lacking Z80 shadow registers and `IX`/`IY` index registers).

### Registers
* **16-bit Pairs:** `AF` (Accumulator + Flags), `BC`, `DE`, `HL` (general/memory pointer), `SP` (Stack Pointer), `PC` (Program Counter).
* **Flags (`F` register upper nibble):** Bit 7 `Z` (Zero), Bit 6 `N` (Subtract/BCD), Bit 5 `H` (Half-Carry from bit 3 to 4), Bit 4 `C` (Carry). Lower 4 bits are hardwired to `0`.

### T-Cycle vs. M-Cycle Stepping
* **Base Clock:** `4.194304 MHz` on DMG (`8.388608 MHz` in CGB double-speed mode).
* **T-Cycles vs. M-Cycles:** One **M-cycle** (machine cycle) consists of **4 T-cycles** (clock ticks) in normal speed (2 T-cycles in CGB double speed). Every memory read/write takes 1 M-cycle.
* **SameBoy Stepping:** Rather than executing an entire multi-cycle instruction atomically and advancing peripherals afterward, SameBoy advances hardware timers, PPU, and APU on every M-cycle (`GB_advance_cycles`) right before/after bus accesses. This ensures mid-instruction reads (such as polling `STAT` or `LY` during a 4-M-cycle instruction) observe exact hardware state.

### Interrupt Vectoring (`IME`, `IE`, `IF`)
1. **Flags:** `IF` (`0xFF0F`) holds pending interrupt requests; `IE` (`0xFFFF`) masks which sources are enabled; `IME` (Interrupt Master Enable) is an internal CPU flip-flop toggled by `EI` (delayed by 1 instruction), `DI`, and `RETI`.
2. **Priority & Dispatch:** When `IME == 1` and `(IE & IF & 0x1F) != 0`, the CPU executes a 5-M-cycle interrupt dispatch sequence: clears `IME`, clears the highest-priority pending bit in `IF`, pushes `PC` onto `SP`, and jumps to the corresponding vector:
   * **Bit 0 — VBlank (`0x0040`):** Highest priority; fires at `LY = 144`.
   * **Bit 1 — LCD STAT (`0x0048`):** Coincidence (`LY == LYC`) or PPU mode transitions.
   * **Bit 2 — Timer (`0x0050`):** Fires on `TIMA` (`0xFF05`) overflow, reloading `TMA` (`0xFF06`).
   * **Bit 3 — Serial (`0x0058`):** Fires after 8-bit serial transfer completion.
   * **Bit 4 — Joypad (`0x0060`):** Lowest priority; fires on high-to-low button transition.

---

## 3. PPU (Pixel Processing Unit) Pipeline

The PPU renders a `160 × 144` pixel frame at ~`59.7275 Hz` (`70,224` T-cycles per frame).

### Scanline Timing (`LY 0–153`) & PPU Modes
Each frame consists of **154 scanlines**, each taking exactly **456 T-cycles** (`114` M-cycles):
* **Visible Scanlines (`LY 0–143`):**
  * **Mode 2 — OAM Scan (`80` T-cycles):** PPU scans `0xFE00–0xFE9F` (2 T-cycles per sprite) and buffers up to **10 sprites** whose Y-range intersects `LY`. OAM is locked from CPU reads/writes.
  * **Mode 3 — Drawing / Pixel Transfer (`172–289` T-cycles):** PPU fetches tile data from VRAM and pushes pixels to the LCD. Duration varies depending on fine scroll (`SCX % 8`), window activation, and sprite stalls. Both VRAM and OAM are locked.
  * **Mode 0 — HBlank (`87–204` T-cycles):** Pads the remainder of the 456 T-cycle scanline. VRAM and OAM are unlocked for CPU updates.
* **Vertical Blank (`LY 144–153`):**
  * **Mode 1 — VBlank (`4,560` T-cycles across 10 lines):** Triggered when `LY` hits `144`, raising the VBlank interrupt. Games use this window for bulk OAM DMA and tile map updates.

### Tiles, Layers & Pixel FIFO Output
* **Tile Encoding:** Tiles are `8 × 8` pixels stored as **16 bytes** (2 bytes per row, 2 bits per pixel = 4 color indices `0–3`).
* **Layers & Priority:**
  * **Background (BG):** `32 × 32` tile map (`256 × 256` px) scrolled via `SCX`/`SCY`.
  * **Window:** Non-scrolling overlay anchored at `(WX - 7, WY)` that overrides BG pixels once triggered on a scanline.
  * **Objects (Sprites):** `8 × 8` or `8 × 16` tiles; color `0` is transparent. On DMG, sprite priority is ordered by smaller X-coordinate (then OAM index); on CGB, OAM index strictly determines priority.
* **Pixel FIFO & Framebuffer:** SameBoy models the hardware dual-FIFO pipeline (Background FIFO + Sprite FIFO). When the BG FIFO holds >8 pixels, the PPU shifts out 1 pixel per T-cycle, mixes in any overlapping sprite pixel (checking priority and transparency), maps the 2-bit color ID through `BGP`/`OBP0`/`OBP1` (or CGB palette RAM `BGPD`/`OBPD`), and writes the final RGB value into the host framebuffer.

---

## 4. APU (Audio Processing Unit) & Joypad I/O

### APU Channels & Frame Sequencer
Enabled via bit 7 of `NR52` (`0xFF26`), the APU mixes four stereo-panned channels (`NR51`) through master volume controls (`NR50`):
1. **Channel 1 (Pulse + Sweep):** Square wave with programmable duty cycle (`12.5%`, `25%`, `50%`, `75%`), volume envelope, length timer, and hardware frequency sweep unit.
2. **Channel 2 (Pulse):** Identical to Channel 1 without the frequency sweep unit.
3. **Channel 3 (Wave):** Plays custom 4-bit samples from 16-byte Wave RAM (`0xFF30–0xFF3F`, 32 samples total) with output level shifting (`0%`, `100%`, `50%`, `25%`).
4. **Channel 4 (Noise):** Uses a 15-bit (or 7-bit) Linear Feedback Shift Register (LFSR) clocked by a programmable divisor to generate pseudo-random white/metallic noise.
* **Frame Sequencer:** A `512 Hz` clock (derived from bit 4 of the system `DIV` timer falling edge) steps an 8-stage counter that clocks **Length counters** (`256 Hz`), **Sweep** (`128 Hz`), and **Volume Envelopes** (`64 Hz`).

### Joypad Matrix Polling (`0xFF00` / `P1`)
The 8 buttons are wired as a `2 × 4` active-low matrix (`0` = pressed, `1` = released) mapped to register `P1` (`0xFF00`):
* **Select Lines (CPU writes):** Bit 4 = `0` selects D-pad (`Right`, `Left`, `Up`, `Down`); Bit 5 = `0` selects Action buttons (`A`, `B`, `Select`, `Start`).
* **Input Lines (CPU reads bits `0–3`):** Games write `0x20` to `0xFF00` (pulling P14 low), wait a few NOPs for voltage settling, read the lower nibble for directions, then write `0x10` (pulling P15 low) and read again for buttons. SameBoy updates the active matrix state on host key events and fires the Joypad interrupt (`0x0060`) whenever any selected bit transitions from `1` to `0`.
