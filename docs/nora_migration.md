# NORA migration — where these sources come from (2026-08-09)

This repository used to be the place the SPI HAL was edited. It is not any more.
Since the NORA migration it is a **published snapshot**: `src/` is filled from
the tree that is actually built and run on hardware, and this file records which
tree, which commit, and how the equality was checked.

## The chain

```
dsp-sonora audio board project        the tree that runs on hardware
  main = 91adb63
        |  vendored, byte-for-byte
        v
sulaolab/dspic33ak-hal-starter        MPLAB X project, 11 HAL modules
  refactor/nora-hal = b70982d
        |  published, byte-for-byte
        v
sulaolab/nora-hal-dspic33ak-spi       this repository
```

Direction matters: it used to run the other way (the starter vendored *from* the
standalone repos). It was reversed because only the board project exercises the
code on silicon, so it is the only place a fix can be validated before it is
published. A fix made here and not upstream would be a fork.

## What the two commits did

| commit | what |
|---|---|
| `b9632f2` | **rename only** — 3 files, all detected as R100 (100 % similarity). No byte of content changed, so the rename is reviewable on its own. |
| `5ec9ced` | **content refresh** — the 3 files replaced with the starter's bytes. |

### The rename mapping

| before | after | why |
|---|---|---|
| `src/dspic33ak_spi.h` | `src/nora_spi.h` | public header: no chip in the name |
| `src/dspic33ak_spi.c` | `src/nora_spi_dspic33ak.c` | backend: tagged |
| `src/dspic33ak_spi_reg.h` | `src/nora_spi_dspic33ak_reg.h` | backend-private register layer: tagged |

The tag is `_dspic33ak`, not `_dspic33a`. `dsPIC33A` is the *core* family name;
the file drives dsPIC33AK SFRs. A dsPIC33CK backend would be `_dspic33ck` — a
different silicon family (dsPIC33**C**), never shortened to `_dspic33c`.

## Proof of identity with the upstream tree

Git blob hashes, this repository at `5ec9ced` vs `dspic33ak-hal-starter` at
`b70982d`. Identical hash = identical bytes; git normalises EOLs into the blob on
both sides, so the CRLF working trees do not disturb the comparison.

| file | blob | bytes |
|---|---|---|
| `nora_spi.h` | `4ccd78e5a1da` | 9058 |
| `nora_spi_dspic33ak.c` | `e19e76182687` | 21676 |
| `nora_spi_dspic33ak_reg.h` | `2ca997235fcc` | 3140 |

**3 of 3 identical.**

## What actually changed in the content refresh

Method: take each new file, reverse the naming (`nora_` → `dspic33ak_`,
`NORA_` → `DSPIC33AK_`, and strip the `_dspic33ak` backend tag from the file
names), and diff against the pre-rename blob. Whatever is left is *not* naming.

**Nothing is left. 3 of 3 files reverse-normalise to their predecessors byte for
byte.** For this module the migration is a rename and only a rename: no
signature, no behaviour, no register access, not one line of logic differs from
what this repository published before.

## Hardware evidence

There is no build or test in this repository — it is sources only. The evidence is
the upstream project's: `dspic33ak-hal-starter`
`docs/nora_hal_migration_analysis.md` §11e records a PASS run of all 11 NORA-ised
modules on PKOB4 `020085204RYN000057` (dsPIC33AK512MPS512, Device ID `0xa77c`) on
2026-08-09.

Scope, stated plainly: SPI is exercised there as the transport to the on-board
SST26 serial flash (JEDEC ID read and flash access from the console), not by a
dedicated SPI unit test. Since the bytes are identical to the version this
repository published before, that run is a regression check on the rename rather
than new validation of the SPI logic.

## Consumer impact

* The public namespace changed from `dspic33ak_*` / `DSPIC33AK_*` to `nora_*` /
  `NORA_*` and **no compatibility aliases were added**. Call sites must be
  renamed; the substitution is purely textual.
* The `#include` names changed — see the rename mapping above.
* Nothing else. A consumer that applies the two textual substitutions and the
  new include names is done.
