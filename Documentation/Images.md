# Supplied Images

The `Images/` directory contains prebuilt memory images in Digital `v2.0 raw`
hex format. A 4K PDP-8 image contains 4096 words; `basic8k.hex` contains
8192 words (field 0 and field 1) and requires the MC8i memory extension.

## Starting an Image in Digital

1. Open `Simulation/Panel.dig` in Digital.
2. Select the image under **Edit -> Circuit specific settings -> Advanced:
   Preload program memory at startup**, or replace the preload file path in
   `Simulation/Panel.dig`.
3. Start the machine from the front panel:
   - Press **S** (Stop).
   - Press **CLR**.
   - Set the **SR** switches to the image's start address (octal).
   - Press **LD_PC** to load the program counter with the SR value.
   - Set the **SR** switches to the value required by the program (see below).
   - Press **C** (Continue).

The current `Simulation/Panel.dig` preloads
`../Images/os8_bootstrap.hex` and loads `RX01_DISK` from
`../Images/os8_rx.rx01` through the `romContent` setting.
`Simulation/PDP-8.dig` preloads `../Images/basic8k.hex` when opened directly.

Interactive programs expect lines terminated with Enter/CR. With the current
keyboard mapping, LF is converted to CR.

---

## MAINDEC Diagnostics

| Image | Purpose | Start (octal) | SR setting (octal) | Success indication |
|---|---|---:|---:|---|
| `d01b-pb.hex` | **MAINDEC-8I-D01B Instruction Test 1** — basic processor instruction test | `0200` | `7777` | Teletype bell |
| `d02b-pb.hex` | **MAINDEC-8I-D02B Instruction Test 2 / 2B** — DCA, auto-indexing, indirect addressing, and interrupts | `0201` | `7777` (also passes with `0000`) | Teletype bell after the test loops |
| `d04b-pb.hex` | **MAINDEC-08-D04B JMP test** | `0200` | `4000` | Prints `04` |
| `d05b-pb.hex` | **MAINDEC-08-D05B JMS test** | `0200` | `4000` | Prints `05` |
| `d07b-pb.hex` | **MAINDEC-08-D07B ISZ test** | `0037` | `4000` | Prints `07` |
| `maindec-08-d1gd-1.hex` | **MAINDEC-08-D1GD-1 Extended Memory Control test** — CDF/RDF, CIF/RIF, RMF, interrupts, field memory access, and auto-indexing across fields | `0200` | `0007` for 32K / 8 fields | Teletype bell after all tests; then restarts at `0200` |
| `maindec-08-d1ha-pb.hex` | **MAINDEC-08-D1HA Extended Memory Address test** — extended-memory field/address test using MC8i | `0200` | `0000` | Enter test limits at `TEST LIMITS` (e.g. `0,1`); no `BAD`/error lines or error halts |

### D1GD switch setting

The MC8i memory-extension fetch and IOT behavior is documented by the
flowcharts [LD12-Fetch-Flowchart-MC8i.svg](LD12-Fetch-Flowchart-MC8i.svg)
and [LD12-Exec-IOT-MC8i.svg](LD12-Exec-IOT-MC8i.svg).

After starting D1HA (`0200`, SR `0000`), it prints `TEST LIMITS` and waits
for a field/address test limit. Enter a range such as `0,1` for fields 0–1
(followed by CR). It then prints `SETUP SR` and the `FIELD / OCTAL ADR. /
GOOD / BAD / TEST` results table. This is the companion diagnostic to D1GD
for the MC8i memory-extension option.

The D1GD test reads SR bits 0–2 (front-panel switches SR9–SR11) as the number
of extended 4K fields present, up to 7. For the LD12 with MC8i and 32K
(field 0 plus fields 1–7), use:

```text
SR = 0007
```

Leave SR bit 3 (switch SR8) = 0 for the LD12, as required by the test header
for non-8I machines. The test clears and tests all configured fields and takes
noticeably longer than the smaller instruction tests.

If a diagnostic loops or halts without reaching its pass indication, the
usual case is an incorrect start address or SR switch setting. Check the
address loaded into `PC` before pressing **C**.

---

## Languages

### Focal-1969 — `focal8.hex`

A 4K implementation of DEC's FOCAL-1969 interactive language.

- **Start address:** `0200`
- **SR while running:** `0000`
- **Requirements:** 4K PDP-8; no MC8i required

At startup it asks two configuration questions. Answer `NO` to both:

```text
SHALL I RETAIN LOG, EXP, ATN ?:NO
SHALL I RETAIN SINE, COSINE ?:NO
PROCEED.
```

The `*` prompt is then ready. Example:

```text
*TYPE 2+2
=    4.0000*
```

### BASIC-8K — `basic8k.hex`

The 8K BASIC interpreter configured for the MC8i memory extension. The image
contains both field 0 and field 1, so the MC8i field registers/memory
extension must be working.

- **Start address:** `1000`
- **SR while running:** `0000`
- **Requirements:** MC8i memory extension and 8K (field 0 + field 1)

On a successful boot it prints:

```text
READY.
```

Example session:

```text
PRINT 2+2
 4
```

If only 4K/field 0 is loaded, BASIC will not boot correctly and typically
reports a syntax error at line 0.

---

## Games

### CHEKMO-II Chess — `CHEKMO.hex`

A 4K chess program for the PDP-8.

- **Start address:** `0200`
- **SR while running:** `0000`
- **Requirements:** 4K PDP-8

After boot it prints:

```text
CHEKMO-II
W. YOUR MOVE?
```

Enter chess commands at the `W. YOUR MOVE?` prompt. For example, `BD` displays
the current board:

```text
BR BN BB BQ BK BB BN BR
BP BP BP BP BP BP BP BP
-- ** -- ** -- ** -- **
** -- ** -- ** -- ** --
-- ** -- ** -- ** -- **
** -- ** -- ** -- ** --
WP WP WP WP WP WP WP WP
WR WN WB WQ WK WB WN WR
```

The program then returns to `W. YOUR MOVE?` for the next command/move.

---

## OS/8 RX01 Disk Image

`Images/os8_rx.rx01` is a raw 256,256-byte OS/8 RX01 disk image
(77 tracks × 26 sectors × 128 bytes, OS/8 VERSION 3Q). It is used with the
RX8E disk controller in `Simulation/RX8E.dig` and the RX01 bootstrap loader;
see [RX8E](RX8E.md) for the controller, bootstrap, and verification details.

The bootstrap loader is supplied as `Images/os8_bootstrap.hex` for the Panel
program-memory preload. In the Panel, pulse `CLR_TTY` (which asserts `~CLRIN`)
after pressing `S`, then press `CLR`, load `PC=0033`, and continue at `C`.

The unmodified image boots to the OS/8 prompt on the MC8i/RX8E LD12 simulation
and `DIR` reports the expected layout:

```text
BUILD .SV  33           HELP  .SV   8           BASIC .UF   4
...
  36 FILES IN  437 BLOCKS -    1 FREE BLOCKS
```

---

## Image Summary

| Category | Images |
|---|---|
| Diagnostics | `d01b-pb.hex`, `d02b-pb.hex`, `d04b-pb.hex`, `d05b-pb.hex`, `d07b-pb.hex`, `maindec-08-d1gd-1.hex`, `maindec-08-d1ha-pb.hex` |
| Languages | `focal8.hex`, `basic8k.hex` |
| Games | `CHEKMO.hex` |
