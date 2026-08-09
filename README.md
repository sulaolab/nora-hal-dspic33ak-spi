# nora-hal-dspic33ak-spi

**NORA-HAL** — *Native On-chip Resource Assistant*

Small, readable blocking SPI master HAL for Microchip dsPIC33AK devices — part of
**NORA-HAL**, a HAL family whose public API is namespaced `nora_*` / `NORA_*`.

> Want to run it on hardware first?
> Start with [dspic33ak-hal-starter](https://github.com/sulaolab/dspic33ak-hal-starter),
> which vendors validated snapshots of the NORA-HAL repositories and
> provides a ready-to-build MPLAB X project for the dsPIC33AK Curiosity board.

> **This repository is a published snapshot, not the development tree.** Every
> file under `src/` is byte-identical to its counterpart in
> `dspic33ak-hal-starter`, which is in turn byte-identical to the audio-board
> project that runs these sources on hardware. Fixes flow *into* here from that
> validated tree — see [docs/nora_migration.md](docs/nora_migration.md).

This project is intended as a compact alternative to large generated driver code.
The goal is not to hide everything behind a framework, but to provide a simple
driver that is easy to read, test, modify, and adapt.

## Naming

The public API is `nora_*` / `NORA_*`. It replaces the `dspic33ak_*` /
`DSPIC33AK_*` namespace this repository used before 2026-08, and **there are no
compatibility aliases** — a consumer moving to this version renames its call
sites. For this module the rename is the *only* change: reverse-normalising the
new sources reproduces the previous ones byte for byte, so no signature, no
behaviour and no register access differs.

The chip name survives in exactly two places, both deliberate:

* **Implementation file names** carry a backend tag: `nora_spi_dspic33ak.c` is
  the dsPIC33AK backend of the processor-neutral `nora_spi.h`. A second
  processor would add `nora_spi_<tag>.c` beside it, not a second header.
* **Backend-private identifiers** inside those files (register-layer macros and
  statics), which no caller sees.

The tag is `_dspic33ak`, the device family this backend actually drives — not
`_dspic33a`, which is the *core* family name (dsPIC33A) and one level too
coarse. A dsPIC33CK backend would be tagged `_dspic33ck`: a different silicon
family (dsPIC33**C**), and never abbreviated to `_dspic33c`.

## Status

Current validation target:

* Device: dsPIC33AK512MPS512
* Compiler: XC-DSC
* DFP: Microchip dsPIC33AK-MP DFP 1.3.185 or compatible
* Tested SPI instance: SPI4
* Tested peripheral: SST26 external SPI NOR flash
* Mode / clock: SPI mode 0, 8-bit, 12.5 MHz SCK (PBCLK 100 MHz, BRG = 3)

All SPI instances exposed by the selected dsPIC33AK device header can be driven
through the same code path; the register table adapts automatically to whichever
instances the device header defines. Hardware validation has been performed on
SPI4 with an SST26 external SPI NOR flash.

Confirmed operations on the validation target:

* Blocking single-byte full-duplex transfer
* Blocking buffer transfer / write / read
* Shift-register drain before chip-select de-assert
* SST26 JEDEC ID read, status/config read
* SST26 chip erase, page program (~100 KB), and full read-back verify
* Extended (`_ex`) APIs returning explicit results with a polling timeout
* Status snapshot, last-result query, error clear

## Design policy

This driver is intentionally small.

* Normal API is blocking and simple.
* Extended (`_ex`) API adds explicit result codes and a polling timeout.
* No XC-DSC / DFP bitfield structures are exposed in the public API.
* Device-specific register symbols are isolated in a small pointer table.
* The SPI register table is built from `#if defined(SPInCON1)` presence tests,
  so it adapts to the device without device-name conditionals.
* This HAL owns only the SPI module registers. Chip-select, WP/RESET, PPS
  routing, and pin/GPIO setup belong to the board / device layer.
* This HAL is CMSIS-agnostic: no `ARM_DRIVER_*` / `ARM_SPI_*` symbols and no
  CMSIS-Driver headers. A CMSIS-Driver wrapper can map the result/status types
  onto the CMSIS API in a separate layer.

## Scope

In scope:

* Master mode, 8-bit, blocking polling
* SPI mode 0/1/2/3
* Baud rate (BRG) configuration
* SPI instance selection (SPI1 / SPI2 / SPI3 / SPI4 as present on the device)

Out of scope (not handled here):

* DMA / interrupt-driven transfer
* TDM frame / audio streaming (kept independent from any audio SPI driver)
* 16/24/32-bit transfer
* Multi-client bus arbitration / RTOS locking
* Chip-select / WP / RESET lines and PPS / GPIO pin setup (board/device layer)

## Files

```text
src/
  nora_spi_dspic33ak.c
  nora_spi.h
  nora_spi_dspic33ak_reg.h
```

`nora_spi_dspic33ak_reg.h` is the only place that references the raw SPI SFRs
(`SPIxCON1` / `SPIxSTAT` / `SPIxBRG` / `SPIxBUF`) as bit masks; the driver body
drives any instance through a pointer table.

## Basic usage

```c
#include "nora_spi.h"

static nora_spi_handle_t s_spi;

void app_spi_init(void)
{
    const nora_spi_config_t cfg = {
        .instance          = NORA_SPI_INST_4,
        .peripheralClockHz = 100000000u,   /* SPI peripheral clock (Hz) */
        .targetSckHz       = 12500000u,    /* desired SCK (Hz)          */
        .mode              = NORA_SPI_MODE_0,
    };

    /* NOTE: PPS routing and the chip-select / WP / RESET GPIO must be set up by
     * the board/device layer before/around the bus is used. This HAL configures
     * only the SPI module registers. */
    (void)nora_spi_init(&s_spi, &cfg);
}
```

A simple device transaction (caller controls chip-select):

```c
my_cs_assert();
(void)nora_spi_transfer8(&s_spi, 0x9F);     /* JEDEC ID command */
uint8_t mfr = nora_spi_transfer8(&s_spi, 0x00);
uint8_t typ = nora_spi_transfer8(&s_spi, 0x00);
uint8_t id  = nora_spi_transfer8(&s_spi, 0x00);
nora_spi_wait_done(&s_spi);                 /* shifter idle before CS high */
my_cs_deassert();
(void)mfr; (void)typ; (void)id;
```

## Simple vs extended API

Simple blocking API (wait forever, `bool` / sentinel returns):

* `nora_spi_transfer8()`
* `nora_spi_transfer()`  — `tx` and/or `rx` may be NULL
* `nora_spi_write()`     — transmit, discard RX
* `nora_spi_read()`      — clock out a dummy byte, capture RX
* `nora_spi_wait_done()` — wait shifter idle, drain a pending overflow

Extended API (`_ex`): same operations, but they return `nora_spi_result_t`
and take a polling `timeoutCount` (`0` == wait forever, matching the simple API):

* `nora_spi_transfer8_ex()`
* `nora_spi_transfer_ex()`
* `nora_spi_write_ex()`   — `len > 0` with NULL `tx` returns `INVALID_ARG`
* `nora_spi_read_ex()`    — `len > 0` with NULL `rx` returns `INVALID_ARG`
* `nora_spi_wait_done_ex()`

The simple APIs are thin wrappers over the `_ex` APIs with `timeoutCount == 0`,
so both paths share one implementation.

State queries:

* `nora_spi_get_status()`      — read-only snapshot (no hardware access)
* `nora_spi_get_last_result()`
* `nora_spi_clear_error()`     — clear the sticky overflow flag and last result

## Result codes

```c
NORA_SPI_RESULT_OK
NORA_SPI_RESULT_ERROR
NORA_SPI_RESULT_INVALID_ARG
NORA_SPI_RESULT_NOT_INITIALIZED
NORA_SPI_RESULT_UNSUPPORTED
NORA_SPI_RESULT_BUSY
NORA_SPI_RESULT_TIMEOUT
NORA_SPI_RESULT_OVERFLOW
```

`nora_spi_init()` returns `false` (and records the result in the handle) on
a NULL config, an instance not present on the device, an out-of-range mode, or a
zero clock value.

## Instance selection

`nora_spi_init()` can initialize any SPI instance that exists in the
selected device header and has an entry in the internal register table.

The table is indexed by `NORA_SPI_INST_1` .. `NORA_SPI_INST_4`.
If a requested instance is not present on the target device, initialization
fails and `NORA_SPI_RESULT_UNSUPPORTED` is recorded in the handle.

This HAL does not know board-level ownership. If a board uses a given SPI
instance for audio, TDM, another device, or another driver, the application or
board layer must avoid that conflict.

## Timeout cleanup

For the `_ex` APIs, `timeoutCount` is a bounded count of status-polling
iterations (`0` == wait forever). If the RX-ready wait times out after the byte
was written to `SPIxBUF`, the driver drains a late RX byte and clears a pending
overflow so the next transaction does not read stale data. The returned result
stays `TIMEOUT`; any overflow seen during cleanup is recorded in the handle.

## Device mapping

The SPI register table in `nora_spi_dspic33ak.c` is the only place that references
`SPI1CON1` / `SPI2CON1` / `SPI3CON1` / `SPI4CON1`. Each row is emitted only when
the device header defines that instance's SFRs, so the table tracks the silicon
automatically and the driver body stays device-neutral.

## Notes

* `BRG = peripheralClockHz / (2 * targetSckHz) - 1`, clamped to the 13-bit field.
  The achieved SCK is reported back in `handle.actualSckHz`.
* SPI mode maps to `CKP = CPOL` and `CKE = !CPHA` on dsPIC33AK; the HAL does the
  mapping.
* `nora_spi_deinit()` clears the module ON bit (if initialized) and resets
  the handle state.
* This HAL is the SPI *bus* layer only; chip-select, WP/RESET, and PPS/pin setup
  are intentionally left to the board / device driver.
* This repository does not include Microchip DFP header files.

## License

MIT No Attribution License (MIT-0). See [LICENSE](LICENSE).

Attribution is appreciated but not required.
