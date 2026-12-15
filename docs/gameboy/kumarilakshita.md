# Game Boy (DMG/CGB) Hardware Architecture — A SameBoy Walkthrough

Contributor: kumarilakshita
Reference codebase: [SameBoy](https://github.com/LIJI32/SameBoy) (pinned fork)
Scope: memory map, CPU, timers, PPU, APU, interrupts, and how SameBoy wires it all together. Written for systems-curious contributors, not as a layman's summary.

## 1. The 16-bit System Bus and Memory Map (`0x0000`–`0xFFFF`)

The original Game Boy (DMG) and Game Boy Color (CGB) expose a flat 64 KiB address space to the CPU (the SM83, a Sharp SM83/LR35902 — an Intel 8080/Z80-like core with 8-bit data and a 16-bit address bus). Everything — ROM, RAM, registers, hardware — hangs off this one bus.

| Range | Region | Notes |
|---|---|---|
| `0x0000–0x3FFF` | Cartridge ROM bank 0 | Boot ROM overlay at `0x0000–0x00FF` before boot completes |
| `0x4000–0x7FFF` | Cartridge ROM bank N | Banked via MBC; fixed `0x4000` window + switchable upper window |
| `0x8000–0x9FFF` | VRAM (8 KiB) | Tile/sprite/BG data; on CGB split into two 4 KiB banks |
| `0xA000–0xBFFF` | External SRAM | Cartridge save RAM; on CGB up to 512 banks of 8 KiB |
| `0xC000–0xCFFF` | WRAM bank 0 | 4 KiB |
| `0xD000–0xDFFF` | WRAM banks 1–7 (CGB) | Banked WRAM; DMG mirrors bank 0 |
| `0xE000–0xFDFF` | Echo RAM | Mirror of `0xC000–0xDDFF`; writes propagate to WRAM |
| `0xFE00–0xFE9F` | OAM | 160-byte Object Attribute Memory (sprites) |
| `0xFEA0–0xFEFF` | Unusable / unusable high | Reads return `$FF`/open bus, writes ignored |
| `0xFF00–0xFF7F` | I/O registers | PPU, timer, serial, joypad, sound, DMA, interrupts |
| `0xFF80–0xFFFE` | HRAM | 127-byte high-speed RAM |
| `0xFFFF` | IE register alias / interrupt enable | `IE` (`0xFFFF`) is the master interrupt-enable byte |

### Memory Bank Controllers (MBC1 / MBC2 / MBC3 / MBC5 / HuC-1 / TAMA5)

Cartridges ship with an MBC chip that translates CPU addresses into physical ROM/RAM. The MBC sits between the bus and the cartridge silicon; the CPU only ever sees the flat map above.

- **MBC1**: 5-bit ROM bank + 2-bit RAM bank (or upper ROM bits). Banking applies to the `0x4000` window; `0x0000` window mode-dependent. Supports RAM enable/disable.
- **MBC2**: 4-bit ROM banking, built-in 512-byte RAM. Only lower nibble of `0x2000–0x3FFF` writes registers values.
- **MBC3**: Adds a **real-time clock** (RTC) with latch registers at `0x6000–0x7FFF`, plus up to 16 RAM/ROM banking.
- **MBC5**: 9-bit ROM banking + 4-bit RAM banking — the most common in late-era games.
- **HuC-1 / TAMA5**: MBC1-compatible / MBC3-compatible variants with extra IR comms and RTC features.

### How SameBoy routes accesses

SameBoy's `GB_read_memory` / `GB_write_memory` (in `gb.c`) is the single funnel for every CPU access. On a read it:

1. Handles the boot-ROM overlay (`< 0x100` while boot ROM mapped).
2. Routes `0x0000–0x7FFF` through the active MBC (`GB_get_cartridge` bank math).
3. Routes `0x8000–0x9FFF` to `video_ram` (with CGB bank select), `0xA000–0xBFFF` to `external_ram` (with MBC bank + RAM enable), `0xC000–0xFDFF` to `wram` (with bank + echo handling), `0xFE00–0xFE9F` to `oam`, and `0xFF00–0xFF7F` / `0xFF80–0xFFFE` / `0xFFFF` to I/O, HRAM and IE respectively.

Writes take the same path but also trigger side effects: writes to `0xFF46` kick DMA, writes to `0xFF04–0xFF07` configure the timer, writes to `0xFF40+` reconfigure the PPU mid-frame, and MBC register writes (`0x0000–0x7FFF` in banking mode) mutate bank state. SameBoy keeps the fast path branch-predictable because the SM83 issues a memory access on almost every instruction — this function is one of the hottest in the emulator.

## 2. SM83 CPU

- 8-bit accumulator (`A`) + 8-bit `F` flags register (`Z`, `N`, `H`, `C`), 16-bit `BC`, `DE`, `HL`, `SP`, `PC`.
- ~500 opcodes including `CB`-prefixed bit/shift/rotate instructions.
- Instruction timing is **cycle-accurate**: most instructions take 4 T-cycles (1 T = 4 master-clock periods ≈ 1.05 MHz effective CPU ≈ 4.19 MHz crystal). `SameBoy` counts T-cycles and steps subsystems at their own rates.
- HALT bug behavior, `DI`/`EI` delay (`EI` takes effect after the next instruction), and the `0xFF` boot-ROM registers are all emulated for compatibility.

## 3. Timer (`DIV`/`TIMA`/`TMA`/`TAC`, `0xFF04–0xFF07`)

Driven by the same 4.194304 MHz clock:

- `DIV` (`0xFF04`) increments every 256 cycles; writing resets it.
- `TAC` selects the timer input frequency (1024, 256, 64, or 16 master clocks per increment) and enables it.
- `TIMA` (`0xFF05`) increments on each selected edge; on overflow it reloads from `TMA` (`0xFF06`) and sets the Timer interrupt flag (`IF` bit 2).
- The TIMA write glitch (writing during an active increment can lose the increment) is emulated.

## 4. PPU — Picture Processing Unit (`0xFF40–0xFF4B`, VRAM, OAM)

Two largely different pipelines:

### DMG PPU
- 160×144 pixels, 8×8 tiles, BG + 40-sprite OB layer, 4-shade palettes (`BGP`/`OBP0`/`OBP1`).
- Mode timing per scanline: OAM search → pixel transfer → HBlank. STAT (`0xFF41`) exposes mode + LY coincidence + sources for IRQ.
- The "STAT blocking" bug (mode bits don't update during Mode 3) is emulated.

### CGB PPU
- Same resolution but **8×8 and 8×16 sprites**, two 4 KiB VRAM banks, BG/OBJ tile map + attribute tables for per-tile palette, priority, flip, and VRAM bank (`VBK` `0xFF4F`, `BCPS`/`BCPD` `0xFF68–69`).
- CGB adds a DMA-ish "general purpose" VRAM access restriction during Mode 3.

SameBoy models the PPU as a state machine driven by `ppu_cycles`, rendering scanlines into a framebuffer and raising VBlank (`IF` bit 0) at line 144 plus LY-compare (`IF` bit 1) when `LYC == LY`.

## 5. APU — Audio Processing Unit (`NR10`–`NR52`, `0xFF10–0xFF3F`)

- **4 channels**: CH1/CH2 pulse (square) with sweep/envelope, CH3 wave (arbitrary 32-sample 4-bit waveform in `0xFF30–0xFF3F`), CH4 noise (LFSR).
- Frame sequencer (~512 Hz) clocks length/sweep/envelope; DAC enable gates channels.
- SameBoy synthesizes PCM directly (`audio.c`) with per-channel + master volume, feeding SDL/OpenAL depending on frontend.

## 6. Interrupts

- `IE` (`0xFFFF`) master enable; `IF` (`0xFF0F`) pending flags: VBlank, LY-compare, Timer, Serial, Joypad.
- On `EI` + a pending+enabled bit, the CPU jumps to the fixed vector (`0x40`, `0x48`, `0x50`, `0x58`, `0x60`), pushes `PC`, clears the `IF` bit, and masks further interrupts until `RETI`.
- Serial (`SB`/`SC` `0xFF01–0xFF02`) shifts 8 bits at 8192/512 kHz internally; SameBoy exposes link-cable emulation in some builds.

## 7. DMA and Misc I/O

- **OAM DMA** (`0xFF46`): writing a byte starts a ~160-cycle blind copy of 160 bytes from the chosen `0xXX00` page into OAM; the CPU stalls. SameBoy schedules it on the cycle grid.
- **HRAM DMA** (`0xFF51–0xFF55`, CGB): HDMA auto-incrementing block copy from ROM to HRAM.
- **Joypad** (`0xFF00`): row-select + 4-button/4-d-pad read; SameBoy maps keyboard/gamepad input.
- **Boot ROM**: `0x0000–0x00FF` initial 256 bytes overlay real ROM until `bootrom_done`; registers `0xFF50` (disable), `0xFF51–55` (HDMA) live there on DMG.

## 8. Save States and Timing Model

SameBoy serializes CPU regs, memory, MBC state, PPU/APU/timer state into a save-state struct (`state` serialization in `savestate.c`), so emulation can suspend/resume deterministically. The core loop steps the CPU by T-cycles and advances each subsystem by the cycles it consumed — this is why SameBoy can hit cycle accuracy without a single global "frame" tick.

## TL;DR

The Game Boy is a memory-mapped microcontroller: one 64 KiB bus, an MBC translating ROM/RAM windows, a cycle-driven PPU/APU/timer, and a tiny interrupt controller. SameBoy's job is to make every one of those reads/writes and every T-cycle land exactly where hardware would put it.
