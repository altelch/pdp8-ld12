# RX8E / RX01 Floppy Disk Controller

This document describes the standalone `Simulation/RX8E.dig` implementation of
the DEC RX8E (M8357) programmed-I/O interface for an RX01 diskette drive.

- PDP-8/I positive I/O bus, device code `75` octal, IOTs `6751`–`6757`
- No DMA/Data Break
- 128-byte controller sector buffer
- Internal 256,256-byte disk RAM (`77 tracks × 26 sectors × 128 bytes`)
- Command bit 6 selects 8-bit or 12-bit data transfers:
  - `1` = 8-bit mode (128 bytes per Fill/Empty transfer)
  - `0` = 12-bit mode (64 packed PDP-8 words per Fill/Empty transfer, 96 bytes)
- Linear byte address calculation:
  `Byte_Address = ((Track × 26) + (Sector - 1)) × 128 + Buffer_Pointer`

The controller is implemented as a synchronous RTL design in the same style as
`MC8i.dig`: registers, counters/adders, multiplexers, decoders, `RAMAsync`
blocks, and logic gates wired on the 20-unit schematic grid.

---

## Schematic Reading Guide

`Simulation/RX8E.dig` has an input rail on the left, an output rail on the
right, and two balanced body columns of numbered, titled functional sections
with explanatory notes. Read the left column top-to-bottom (sections 1–6),
then the right column top-to-bottom (sections 7–10):

1. **I/O ports, instruction decode & IOT events** — left input rail, direct
   split of bit-reversed `IR` (`IR_BASE_REV` / `IR_CMD_REV`), one reversed
   `0o573` (`675x`) base comparator plus the 3-bit `IOT_DECODE` selector
   (MC8i style), `XDR_PEND`, and IOT event pulses.
2. **Command register & function/mode decode** — `AC_STD` via `Bitrev`, `CMD`,
   and the one-hot `FN_*` function decoder (`CMD_MODE8` / `MODE12`).
3. **State register & one-hot state decode** — `STATE` register and the `ST_*`
   one-hot state decoder.
4. **Status registers & buffer pointer** — one 7-bit `FLAGS` register split
   into `DONE`, `ERROR`, `TR`, `IE`, `PARTIAL`, `XDR_PEND` and `COPY_PEND`,
   plus `BUFPTR` and pointer increment logic.
5. **Event conditions, pointer comparisons & sector/track** — XDR state
   events, pointer/limit checks, and `SECTOR`/`TRACK` latches.
6. **Sector buffer & 12-bit pack/unpack data path** — `DATA_REG`, packed-word
   assembly/reconstruction, `SECTOR_BUF` / `SECTOR_BUF_B`, and copy enables.
7. **Disk address calculation, bounds check & `COPY_PEND`** — 18-bit address
   arithmetic, validation, and copy-start delay equation.
8. **State transition logic** — Boolean next-state equations per `STATE` bit,
   ORed from one-hot `ST_*` terms, with final `LCD` (START) and `RESET`
   (IDLE) overrides.
9. **Flag, `PARTIAL`/pointer & interface next-state logic** — set/hold/clear
   Boolean equations for `DONE`, `ERROR`, `TR`, `PARTIAL`, pointer and `IFACE`
   updates.
10. **Bus interface, RDA/RDE, skip/IRQ & outputs** — `Bitrev` for `RX_out`,
    tri-state bus/RDE drivers, `RDA`, `IOS`, `IRQ`, and the right output rail.

Key sequential signals use descriptive names rather than numbered temporary
nets (`FN_*`, `ST_*`, `STATE_NORM_BIT*`, `DONE_SET`, `TR_CLEAR`, `BUF_WE_*`,
etc.). Single-sink cascades are wired directly inside each section; tunnels are
kept for cross-section nets and fan-out. Writer/read cycles and
`XDR_PEND`/`COPY_PEND` delays are called out in the section notes.

---

## 1. Interface and Registers

### 1.1 `Simulation/RX8E.dig` pins

**Inputs**

| Pin | Bits | Meaning |
|---|---:|---|
| `IR` | 12 | PDP-8 instruction register (LD12 internal bit order) |
| `IOP1_H` | 1 | IOT pulse 1 (`6751`, `6753`, `6755`, `6757`) |
| `IOP2_H` | 1 | IOT pulse 2 (`6752`, `6753`, `6756`, `6757`) |
| `IOP4_H` | 1 | IOT pulse 4 (`6754`–`6757`) |
| `~CLRIN` | 1 | System clear, active low |
| `AC` | 12 | PDP-8 accumulator (LD12 internal bit order) |
| `CLOCK_H` | 1 | PDP-8 clock |

**Outputs**

| Pin | Bits | Meaning |
|---|---:|---|
| `RX_out` | 12 | Tri-state data bus contribution to `INPUT-BUS` (LD12 bit order) |
| `RDE` | 1 | Active-low tri-state read-data enable; idle is high via pull-up |
| `RDA` | 1 | Active-low clear-AC strobe for `LCD` and 12-bit XDR reads |
| `IOS` | 1 | Active-low skip request (`STR`, `SER`, `SDN`) |
| `IRQ` | 1 | Active-high interrupt request (`IE & DONE`) |
| `DONE`, `ERROR`, `TR`, `IE` | 1 | Status outputs |
| `STATE` | 4 | FSM state |
| `CMD` | 8 | Command register |
| `BUFPTR` | 7 | Sector-buffer pointer |
| `PARTIAL` | 1 | 12-bit packed-word phase (even/odd byte pair) |
| `SECTOR`, `TRACK` | 8 | Latched sector/track address |
| `IFACE` | 8 | Interface/status/error register |

### 1.2 Bit ordering and `Bitrev.dig`

The LD12 CPU internal `IR`, `AC`, and `INPUT-BUS` use a bit order reversed
relative to standard PDP-8 words. `IR` is handled directly at the input: one
splitter extracts the reversed 9-bit base (`IR_BASE_REV`, bits 0–8) and the
reversed 3-bit command (`IR_CMD_REV`, bits 9–11). The base comparator therefore
checks `0o573`, which is `0o675` with its 9 bits reversed, and the `IOT_DECODE`
output names are ordered by the 3-bit-reversed selector index so each command
still lands on its normal `IOT_*` net.

`RX8E.dig` uses `Simulation/Bitrev.dig` in two places:

- `AC → AC_STD` before command/status/fill/track data extraction;
- `RX_OUT_STD → RX_out` after the 12-bit bus multiplexer, so the tri-state
  output drives the LD12 `INPUT-BUS` in the CPU's internal bit order.

All command bits, status values, 12-bit data words, and byte values described
below are therefore in standard PDP-8 logical bit order at the controller pins
after these conversions.

### 1.3 IOT instructions

The controller decodes `6751`–`6757` directly from the reversed `IR` input
split (base compare `0o573` + bit-reversed 3-bit command selector).

| IOT | Mnemonic | Pulse used | Operation |
|---|---|---|---|
| `6751` | `LCD` | `IOP1_H` | Clears `DONE`/`ERROR`/`TR`; loads the low 8 bits of `AC` into `CMD`; loads `IE` from AC bit 5; clears `AC` via `RDA`; enters `START` state to dispatch the command |
| `6752` | `XDR` | `IOP2_H` | Data-register transfer: fill/empty buffer byte or packed 12-bit word, sector/track address handshake, or read interface/status byte into `AC` with `RDE` |
| `6753` | `STR` | `IOP2_H` | If `TR=1`, asserts `IOS` (skip) and clears `TR` |
| `6754` | `SER` | `IOP4_H` | If `ERROR=1`, asserts `IOS` and clears `ERROR` |
| `6755` | `SDN` | `IOP1_H` | If `DONE=1`, asserts `IOS` and clears `DONE` on the same `IOP1_H`/CP0 edge |
| `6756` | `INTR` | `IOP4_H` | Sets `IE` from AC bit 11 (least-significant AC bit) |
| `6757` | `INIT` | `IOP4_H` | Resets FSM, clears `TR`/`ERROR`/`IE`, resets `BUFPTR=0` and `PARTIAL=0`, sets `DONE=1` |

The `SDN` clear uses `IOP1_H` (the first IOT pulse) rather than the final pulse,
so a polled `SDN` that sees `DONE=1` skips and clears that `DONE` in the same
CPU microcycle. A `DONE` that arrives after the sampling edge remains set for
the next poll.

### 1.4 Command register (`LCD`)

The `LCD` command byte is loaded from the low 8 bits of `AC`.

| Bit | Meaning |
|---:|---|
| 0 | GO (stored; LCD starts dispatch regardless of this bit; DEC software uses bit 0 as don't-care) |
| 1–3 | Function select |
| 4 | Unit select (stored in `CMD`; this implementation models the single disk RAM / drive 0) |
| 5 | Interrupt enable (also loaded into `IE` by `LCD`; settable by `INTR`) |
| 6 | Mode select: `1` = 8-bit transfers, `0` = 12-bit packed transfers |
| 7 | Ignored (stored in `CMD`, not used) |

| Function | Name | Behaviour |
|---:|---|---|
| `000` | Fill Buffer | `TR=1`; 8-bit mode: each `XDR` writes one byte from AC to `SECTOR_BUF[ptr]`, advances `ptr`; after 128 bytes `DONE=1`. 12-bit mode: each `XDR` writes a full 12-bit word packed into bytes 0–95; after 64 words `DONE=1` |
| `001` | Empty Buffer | `TR=1`; each `XDR` reads data to AC via `RDE`; 8-bit mode reads 128 bytes and ORs into AC; 12-bit mode reads 64 packed words (bytes 0–95), asserts `RDA` to clear AC, and stops after word 63 |
| `010` | Write Sector | `TR=1`; first `XDR` stores sector (masked to 7 bits, valid range 1–26), second stores track (valid range 0–76); copies 128-byte buffer to disk RAM; sets `DONE=1`. In 12-bit mode disk bytes 96–127 are written as zero |
| `011` | Read Sector | As above, but copies 128 bytes from disk RAM to `SECTOR_BUF`; sets `DONE=1` |
| `100` | Set Media Density | No-op; `DONE=1` |
| `101` | Read Status | Loads `IFACE = 0x80` (drive ready), `DONE=1`; `XDR` returns `IFACE` via `RDE` |
| `110` | Write Deleted Data | Treated identically to Write Sector |
| `111` | Read Error Register | Loads `IFACE = 0x00`, `DONE=1`; `XDR` returns `IFACE` via `RDE` |

If `TRACK > 76` or `SECTOR < 1` or `SECTOR > 26` at the second address
handshake, `ERROR` and `DONE` are set and no disk transfer is performed.

The sector address input is masked to 7 bits: bit 7 of the AC sector byte is
forced to zero when `SECTOR` is latched. Thus a software sector value of
`0211` octal (`137` decimal) is masked to `011` octal, i.e. sector 9, and is
valid.

### 1.5 12-bit packed sector data

The sector buffer is always 128 bytes, but in 12-bit mode only bytes 0–95 are
used by Fill/Empty transfers: 64 twelve-bit words are packed into 96 bytes in
the standard PDP-8/RX01 order:

| Word | Sector-buffer bytes | Bit placement |
|---:|---|---|
| even word `2k` | byte `3k` | bits `[11:4]` |
| even word `2k` | byte `3k+1` bits `[7:4]` | bits `[3:0]` |
| odd word `2k+1` | byte `3k+1` bits `[3:0]` | bits `[11:8]` |
| odd word `2k+1` | byte `3k+2` | bits `[7:0]` |

For word 0, for example, `B0 = W0[11:4]` and `B1[7:4] = W0[3:0]`. Word 1 then
places `W1[11:8]` in `B1[3:0]` and `W1[7:0]` in `B2`. Sixty-four words occupy
exactly 96 bytes (`64 × 1.5`).

- A 12-bit `Fill Buffer` writes the high byte, then the shared nibble/next
  byte using an internal `PARTIAL` phase flag; the pointer advances by one or
  two byte positions as the phase alternates.
- A 12-bit `Empty Buffer` reconstructs the 12-bit word from the current byte
  and the following byte. It reads word 0 from bytes 0–1, word 1 from bytes
  1–2, and so on through word 63 from bytes 94–95. After the 64th word,
  `BUFPTR` advances past 95 and the FSM completes with `DONE=1`.
- On a 12-bit `Write Sector`, disk bytes 96–127 are explicitly written as
  zero (`WR_ZERO` when `MODE12=1` and `BUFPTR > 95`). Read Sector still copies
  the complete 128-byte sector into the buffer.
- In 8-bit mode (`CMD` bit 6 = 1), Fill/Empty transfer all 128 bytes and Write
  Sector writes all 128 bytes without tail zeroing.

### 1.6 Buffer read/bus timing and RDA/RDE

`XDR` is captured into a registered `XDR_PEND` flag on the `IOP2_H` edge.
State and buffer updates that depend on a stable XDR operand occur on the
following clock using `XDR_PEND`. `RDE` and the tri-state `RX_out` bus driver
are enabled by `XDR_CYCLE = XDR_EVT | XDR_PEND`, keeping read data valid from
the IOP edge through CP2.

`RDE` is active-low tri-state: it is driven low only while `XDR_READ` is
active and is pulled high at the top level when idle. The 12-bit output is
converted through `Bitrev.dig` and driven onto `INPUT-BUS` only during
`XDR_READ`.

`RDA` is active-low. It is asserted for:

- every `LCD` instruction (clearing AC before the next operation), and
- a 12-bit `Empty Buffer` or 12-bit status/error `XDR` read, so AC is cleared
  before `RDE` loads the 12-bit word.

In 8-bit mode, Empty Buffer and status/error reads intentionally do **not**
assert `RDA`; the 8-bit data is ORed into AC by the CPU, matching normal
PDP-8 8-bit IOT read behavior.

---

## 2. FSM State Diagram and Truth Table

### 2.1 State diagram

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> START : LCD
    START --> FILL : func=000
    START --> EMPTY : func=001
    START --> GETSEC : func=010/011/110
    START --> IDLE : func=100/101/111 (set DONE / status)
    FILL --> FILLWR : XDR (8-bit)
    FILL --> FILL12_A : XDR (12-bit)
    FILLWR --> FILLADV
    FILLADV --> FILL : ptr != 127
    FILLADV --> IDLE : ptr == 127 (DONE)
    FILL12_A --> FILL12_B
    FILL12_B --> FILL : not last word
    FILL12_B --> FILL12_DONE : last word
    FILL12_DONE --> IDLE : DONE
    EMPTY --> EMPTYADV : XDR (8-bit)
    EMPTY --> EMPTY : XDR (12-bit, more words)
    EMPTY --> IDLE : XDR (12-bit, last word, DONE)
    EMPTYADV --> EMPTY : ptr != 127
    EMPTYADV --> IDLE : ptr == 127 (DONE)
    GETSEC --> GETTRK : XDR (sector)
    GETTRK --> GETTRK : XDR (track valid, COPY_PEND set)
    GETTRK --> IDLE : XDR (track invalid, ERROR+DONE)
    GETTRK --> RDWR : COPY_PEND (valid, read)
    GETTRK --> WRWR : COPY_PEND (valid, write)
    RDWR --> RDADV
    RDADV --> RDWR : ptr != 127
    RDADV --> IDLE : ptr == 127 (DONE)
    WRWR --> WRADV
    WRADV --> WRWR : ptr != 127
    WRADV --> IDLE : ptr == 127 (DONE)
    FILL --> IDLE : INIT or LCD
    EMPTY --> IDLE : INIT or LCD
    GETSEC --> IDLE : INIT or LCD
    GETTRK --> IDLE : INIT or LCD
    RDWR --> IDLE : INIT or LCD
    RDADV --> IDLE : INIT or LCD
    WRWR --> IDLE : INIT or LCD
    WRADV --> IDLE : INIT or LCD
```

The write-state encodings directly form the RAM write-enable phases
(`FILLWR`, `FILL12_A`, `FILL12_B`, `RDWR`, `WRWR`, `FILLADV`,
`EMPTYADV`, `RDADV`, `WRADV`), so buffer/disk writes occur only while the
corresponding state is stable for the full clock cycle.

### 2.2 FSM transition truth table

| Current state | Condition | Next state | Actions |
|---|---|---|---|
| any | `RESET` (`INIT` or `~CLRIN=0`) | `IDLE` | `DONE=1`, `ERROR=0`, `TR=0`, `IE=0`, `BUFPTR=0`, `PARTIAL=0`, `CMD=0`, `XDR_PEND=0`, `COPY_PEND=0` |
| any | `LCD_EVT=1` | `START` | `CMD<=AC[7:0]`, `DONE=0`, `ERROR=0`, `TR=0`, `BUFPTR=0`, `PARTIAL=0`, `IE<=AC[5]` |
| `START` | `func=001` (Empty) | `EMPTY` | `TR=1`, `DONE=0` |
| `START` | `func=000` (Fill) | `FILL` | `TR=1`, `DONE=0` |
| `START` | `func=010/011/110` | `GETSEC` | `TR=1`, `DONE=0` |
| `START` | `func=100/101/111` | `IDLE` | `DONE=1`, `TR=0`; status/error loads `IFACE` |
| `FILL` | `xdr_fill_evt=1`, 8-bit | `FILLWR` | `DATA_REG` was captured on the XDR edge; writes `DATA_REG[7:0]` |
| `FILL` | `xdr_fill_evt=1`, 12-bit | `FILL12_A` | `DATA_REG<=AC` on the XDR edge; packs full 12-bit word |
| `FILLWR` | always | `FILLADV` | write `SECTOR_BUF[ptr]<=DATA_REG[7:0]` |
| `FILLADV` | `ptr==127` | `IDLE` | `DONE=1`, `TR=0`, `ptr=0` |
| `FILLADV` | `ptr!=127` | `FILL` | `ptr++`, `TR=1` |
| `FILL12_A` | always | `FILL12_B` | write first packed byte, advance pointer/phase |
| `FILL12_B` | last word (`PARTIAL=1`, `ptr=95`) | `FILL12_DONE` | write second byte, complete packed transfer |
| `FILL12_B` | otherwise | `FILL` | write second byte, advance pointer, `TR=1` |
| `FILL12_DONE` | always | `IDLE` | `DONE=1`, `TR=0`, `ptr=0` |
| `EMPTY` | `xdr_empty_evt=1`, 8-bit | `EMPTYADV` | drive `SECTOR_BUF[ptr]` on `RX_out`, assert `RDE` low |
| `EMPTY` | `xdr_empty_evt=1`, 12-bit, not last | `EMPTY` | drive packed 12-bit word, assert `RDA`, advance pointer by 1/2, toggle `PARTIAL`, keep `TR=1` |
| `EMPTY` | `xdr_empty_evt=1`, 12-bit, last | `IDLE` | drive word 63, assert `RDA`, `DONE=1`, `TR=0`, `ptr=0` |
| `EMPTYADV` | `ptr==127` | `IDLE` | `DONE=1`, `TR=0`, `ptr=0` |
| `EMPTYADV` | `ptr!=127` | `EMPTY` | `ptr++`, `TR=1` |
| `GETSEC` | `XDR_EVT=1` | `GETTRK` | `SECTOR<=mask7(AC[7:0])`, `TR=1` |
| `GETTRK` | `XDR_EVT=1`, valid, `func=read` | `GETTRK` | `TRACK<=AC[7:0]`, `COPY_PEND<=1`, `TR=0` |
| `GETTRK` | `XDR_EVT=1`, valid, `func=write` | `GETTRK` | `TRACK<=AC[7:0]`, `COPY_PEND<=1`, `TR=0` |
| `GETTRK` | `XDR_EVT=1`, invalid | `IDLE` | `ERROR=1`, `DONE=1`, `TR=0` |
| `GETTRK` | `COPY_PEND=1`, no XDR, `func=read` | `RDWR` | `COPY_PEND<=0`, `ptr=0`, `TR=0`, `DONE=0` |
| `GETTRK` | `COPY_PEND=1`, no XDR, `func=write` | `WRWR` | `COPY_PEND<=0`, `ptr=0`, `TR=0`, `DONE=0` |
| `RDWR` | always | `RDADV` | write `SECTOR_BUF[ptr]<=DISK_RAM[addr]` |
| `RDADV` | `ptr==127` | `IDLE` | `DONE=1`, `ptr=0` |
| `RDADV` | `ptr!=127` | `RDWR` | `ptr++` |
| `WRWR` | always | `WRADV` | write `DISK_RAM[addr]<=DISK_D` (BUF_Q, or zero for tail bytes 96–127 in 12-bit mode) |
| `WRADV` | `ptr==127` | `IDLE` | `DONE=1`, `ptr=0` |
| `WRADV` | `ptr!=127` | `WRWR` | `ptr++` |

### 2.3 Flag/control truth table

| Signal | Set condition | Clear condition | Default |
|---|---|---|---|
| `TR` | `START` fill/empty/read/write; `XDR` in `GETSEC`; not-last fill/empty progress; 12-bit empty continuation | `LCD`, `STR`, `GETTRK` XDR, fill/empty XDR start, copy completion, `ADDR_ERR`, reset/`INIT`, 12-bit fill/empty completion | hold |
| `ERROR` | `ADDR_ERR` at `GETTRK` | `LCD`, `SER`, reset/`INIT` | hold |
| `DONE` | `START` density/status/error; fill/empty/copy completion; `ADDR_ERR`; reset/`INIT` | `LCD`, `SDN` (on `IOP1_H`) | hold |
| `IE` | `INTR` (`AC[11]`); `LCD` (`AC[5]`) | reset/`INIT` | hold |
| `PARTIAL` | toggled by 12-bit fill second byte and 12-bit empty XDR | `RESET`, `LCD`, `GETTRK` XDR, `ADDR_ERR` | hold |
| `XDR_PEND` | `XDR_EVT` (`6752` + `IOP2_H`) | next clock / reset | 0 |
| `COPY_PEND` | valid `GETTRK` XDR edge | `COPY_START`, `LCD`, reset | 0 |

### 2.4 `STR` / `SER` / `SDN` skip logic

```text
IOS_ACTIVE = (IR == 6753 AND TR)
           OR (IR == 6754 AND ERROR)
           OR (IR == 6755 AND DONE)
IOS        = NOT(IOS_ACTIVE)   ; active low, same convention as TTY-Logic
```

The clear actions use the selected IOT pulse for each instruction:

- `STR` (`6753`): clears `TR` on `IOP2_H`;
- `SER` (`6754`): clears `ERROR` on `IOP4_H`;
- `SDN` (`6755`): clears `DONE` on `IOP1_H`/CP0.

The combinational `IOS` condition is sampled by the CPU while the relevant
flag is still set, and the clear happens on the selected pulse edge.

---

## 3. Digital Component Breakdown

The generated `Simulation/RX8E.dig` contains the following blocks:

### 3.1 Address/control decoders and bit-order conversion

- Two `Bitrev.dig` blocks: `AC_STD` and `RX_OUT_STD`/`RX_out`. `IR` is split
  directly in reversed order at the input (`IR_BASE_REV`, `IR_CMD_REV`).
- One 9-bit `Comparator` for the reversed `675x` base (`IR_BASE_REV == 0o573`);
  a 3-bit `IOT_DECODE` demultiplexer selects commands 1–7 from `IR_CMD_REV`
  with outputs ordered to match the reversed selector.
- `IOT` event gates from `IOP1_H`, `IOP2_H`, `IOP4_H`:
  `LCD_EVT`, `XDR_EVT`, `STR_EVT`, `SER_EVT`, `SDN_EVT`, `INTR_EVT`, `INIT_EVT`.
- `NOT(~CLRIN) OR INIT_EVT = RESET`.
- `XDR_PEND` flag bit and `XDR_CYCLE = XDR_EVT OR XDR_PEND`.
- 3-bit `FUNC_DECODE` demultiplexer decodes `CMD[1:3]` into one-hot
  `FN_*` selects; `CMD[6]` is `MODE8`, inverted to `MODE12`.

### 3.2 Registers

| Register | Bits | Purpose |
|---|---:|---|
| `CMD` | 8 | Current command/function/unit/IE/mode |
| `STATE` | 4 | Controller FSM state (16 states) |
| `FLAGS` | 7 | Packed flag register: bit0 `DONE`, bit1 `ERROR`, bit2 `TR`, bit3 `IE`, bit4 `PARTIAL`, bit5 `XDR_PEND`, bit6 `COPY_PEND` |
| `BUFPTR` | 7 | 0–127 sector-buffer byte pointer |
| `PARTIAL` | 1 | Split bit from `FLAGS`: 12-bit even/odd packed-word phase |
| `DATA_REG` | 12 | Captured full fill word; 8-bit path uses low byte |
| `SECTOR` | 8 | Latched sector address (bit 7 masked to 0, valid 1–26) |
| `TRACK` | 8 | Latched track address (valid 0–76) |
| `IFACE` | 8 | Status/error register (`0x80` or `0x00`) |
| `XDR_PEND` | 1 | Split bit from `FLAGS`: registered one-cycle XDR event |
| `COPY_PEND` | 1 | Split bit from `FLAGS`: delayed start of copy after address |

### 3.3 Storage

- **`SECTOR_BUF`** — `RAMAsync`, `AddrBits=7`, `Bits=8` (128 × 8-bit).
- **`SECTOR_BUF_B`** — second `RAMAsync`, 128 × 8-bit, written with the same
  data/write pulse at the same address; during 12-bit Empty reads its address
  is `BUFPTR+1`, allowing adjacent-byte access for packed-word reconstruction.
- **`RX01_DISK`** — `EEPROMDualPort`, `AddrBits=18`, `Bits=8`
  (262,144 addresses; used range 0–256,255 bytes = 77 × 26 × 128), labeled
  `RX01_DISK`. In `Panel.dig` its content is loaded from
  `../Images/os8_rx.rx01` via the `romContent` circuit setting.

### 3.4 Address calculation and validation

```text
TRACK_18      = zero_extend(TRACK, 18)
SECTOR_18     = zero_extend(SECTOR, 18)
SECTOR_M1     = SECTOR_18 - 1
TRACK_OFF_36  = TRACK_18 * 3328        ; 26 * 128
SECTOR_OFF_36 = SECTOR_M1 * 128
DISK_ADDR     = low18(TRACK_OFF_36) + low18(SECTOR_OFF_36) + zero_extend(BUFPTR, 18)
```

Implemented with `BitExtender`/zero-extend splitters, `Sub` 18-bit, two
`Mul` 18-bit blocks, two `Splitter` 36→18+18 truncation blocks, and two
`Add` 18-bit blocks. `SECTOR` is latched through a 7-bit mask, so bit 7 of the
AC sector byte is discarded.

Address validation compares the latched/masked sector against `1..26` and the
incoming track byte against `0..76`. Failure asserts `ERROR` and `DONE` and
returns the FSM to `IDLE` without starting a sector copy.

### 3.5 Data path and bus interface

- `DATA_REG` captures the full 12-bit `AC_STD` on the raw XDR event in
  `FILL`; the 8-bit path uses `DR_LO8`.
- `BUF_D` selection: `DATA_REG` low byte for 8-bit Fill; packed first/second
  byte for 12-bit Fill (`FILL12_A`/`FILL12_B`); `DISK_Q` for Read Sector.
- `BUF_WE` = `FILLWR OR FILL12_A OR FILL12_B OR RDWR`.
- `DISK_WE` = `WRWR`.
- `DISK_D` = `BUF_Q`, except in 12-bit mode when `BUFPTR > 95`, where it is
  forced to zero (`WR_ZERO`).
- `EMPTY12_EVEN`/`EMPTY12_ODD` merge adjacent buffer bytes with `PARTIAL`
  selecting even/odd reconstruction; `EMPTY_BUS` selects 12-bit or 8-bit data
  according to `MODE8`.
- `IFACE_12`/`BUFQ_12` zero-extended to 12 bits; 12-bit `BUS_MUX` selects
  `IFACE` for status/error reads or the Empty Buffer data path.
- 12-bit `Driver` drives `RX_out` only when `XDR_READ=1`; a 1-bit `Driver`
  drives active-low `RDE` only during `XDR_READ`.
- `RDA = NOT(LCD_EVT OR (XDR_READ_EVT AND MODE12))` active-low clear-AC
  strobe, where `XDR_READ_EVT` covers Empty Buffer and status/error XDR reads.
- `IOS = NOT(IOS_ACTIVE)` active-low skip output.
- `IRQ = IE AND DONE` (optional interrupt output).

### 3.6 Timing details

- **No rotational latency.** Read/Write Sector transfers take `128 × 2` FSM
  clocks (copy state + pointer-advance state). 8-bit Fill/Empty use
  `FILLWR`/`FILLADV` and `EMPTY`/`EMPTYADV`; 12-bit Fill uses
  `FILL12_A`/`FILL12_B`/`FILL12_DONE`; 12-bit Empty updates pointer and phase
  in `EMPTY` directly, completing after word 63.
- **`XDR_PEND`** delays state/data updates until after the IOT pulse, keeping
  RDE/read data valid through CP2.
- **`COPY_PEND`** delays the GETTRK → RDWR/WRWR transition by one clock so
  `TRACK`/`SECTOR` and the calculated disk address are stable before the first
  RAM copy cycle. Without this delay the first copied byte could be read/written
  at the previous address.
- **`SDN` timing** uses `IOP1_H`/CP0 for the DONE clear, matching the CPU's
  skip sampling in the same microcycle and avoiding loss of a newly arriving
  DONE.

### 3.7 Integration notes

The controller is integrated in `Simulation/PDP-8.dig` as an `RX8E.dig`
subcircuit on the PDP-8 positive I/O bus:

- `RX_out` drives the shared `INPUT-BUS` as a tri-state source.
- `RDE` connects to the shared `RDE` net; LD15 provides the pull-up so idle
  `RDE` is high.
- `RDA` is active-low; top-level `RDA_RX` is combined with TTY `RDA_TTY` by an
  `And` gate to form the shared `RDA` net used by LD16.
- `IOS` is active-low; the top-level skip path uses a 3-input `NAnd` adding
  `IOS_RX8E` alongside the printer and keyboard skip requests.
- `IRQ` and the debug/status outputs are available for probing; the standard
  RX01 OS/8 bootstrap loader runs polled and does not require interrupts.
- `Panel.dig` preloads the CPU with `../Images/os8_bootstrap.hex` and loads
  the named `RX01_DISK` EEPROM from `../Images/os8_rx.rx01`. To boot OS/8 from
  the Panel: press `S`, pulse `CLR_TTY` (drives `~CLRIN` low to reset RX8E),
  press `CLR`, set `SR=0033`, press `LD_PC`, set `SR=0000`, and press `C`.

---

## 4. Verification

### 4.1 Disk image layout

The raw image is byte-addressed as:

```text
Byte_Address = (Track * 26 + (Sector - 1)) * 128 + Buffer_Pointer
```

A raw RX01 image is 256,256 bytes (`77 × 26 × 128`), with no extra header; if a
disk tool adds metadata, strip it before loading the 256,256-byte payload into
`RX01_DISK`.

For Track 1, Sector 1:

```text
Base = (1 * 26 + (1 - 1)) * 128 = 26 * 128 = 3328 decimal = 0o6400
```

The boot sector occupies bytes `0o6400`–`0o6477` (128 bytes). The supplied
OS/8 image is `Images/os8_rx.rx01`, size 256,256 bytes, with SHA-256
`8c20d14ea99218328ecfa7c07157b7f7bc21336111ecf26c251edc13ec12abcb`.

### 4.2 Standard 32-word DEC RX01 bootstrap loader

The standard RX8E/RX01 32-word ROM bootstrap occupies PDP-8 locations
`0022`–`0061` octal. The bootstrap uses `LCD 0006` (12-bit read sector) and
`LCD 0002` (12-bit Empty Buffer); it relies on the 96-byte packed-word 12-bit
mode, not the 8-bit path.

| Addr | Value | Meaning |
|---:|---:|---|
| `0022` | `6755` | `SDN` (wait for Done) |
| `0023` | `5022` | `JMP 0022` |
| `0024` | `7126` | `STL RTL` (form read command) |
| `0025` | `1060` | `TAD UNIT` |
| `0026` | `6751` | `LCD` |
| `0027` | `7201` | `CLA IAC` (AC = 1 = sector 1) |
| `0030` | `4053` | `JMS LOAD` (send sector) |
| `0031` | `4053` | `JMS LOAD` (send track 1) |
| `0032` | `7104` | `CLL RAL` (AC = 2 = Empty Buffer) |
| `0033` | `6755` | `SDN` |
| `0034` | `5054` | `JMP 0054` |
| `0035` | `6754` | `SER` |
| `0036` | `7450` | `SNA` |
| `0037` | `7610` | `SKP CLA` |
| `0040` | `5046` | `JMP 0046` |
| `0041`–`0045` | `7402` | error `HLT` |
| `0046` | `6751` | `LCD` (Empty Buffer) |
| `0047` | `4053` | `JMS LOAD` (get data word) |
| `0050` | `3002` | `DCA 2` (self-modified destination) |
| `0051` | `2050` | `ISZ 0050` (advance destination) |
| `0052` | `5047` | `JMP 0047` |
| `0053` | `0000` | `LOAD, 0` |
| `0054` | `6753` | `STR` |
| `0055` | `5033` | `JMP 0033` |
| `0056` | `6752` | `XDR` |
| `0057` | `5453` | `JMP I LOAD` |
| `0060` | `7004` | `UNIT` constant (drive 0) |
| `0061` | `6030` | `KCC` |

With the 12-bit path enabled (command bit 6 = 0), `LCD 0006` reads Track 1
Sector 1 into the controller buffer, and `LCD 0002` empties 64 packed words to
the boot destination.

### 4.3 OS/8 compatibility

The original compatibility limitation (command bit 6 ignored, 8-bit-only
transfers) is resolved by the `MODE8`/`MODE12` path, the 64-word 12-bit
pack/unpack logic, and `RDA` clearing for 12-bit reads. The bootable OS/8
`Images/os8_rx.rx01` image now boots to the OS/8 prompt with the standard
RX01 bootstrap, and its `DIR` block counts match the SIMH reference result.
