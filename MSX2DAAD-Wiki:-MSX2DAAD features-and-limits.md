[[Go back to Index|Home]]

***

## Index

- [DAAD V2 / V3 support](#daad-v2--v3-support)
- [Picture creation](#picture-creation)
- [Graphical screen modes limitations](#graphical-screen-modes-limitations)
- [Management of paletted screen modes](#management-of-paletted-screen-modes)
- [Image transparency](#image-transparency)
- [Creating your first adventure disk](#creating-your-first-adventure-disk)
- [Several adventures in the same disk](#several-adventures-in-the-same-disk)
- [Using `msx2menu.com`](#using-msx2menucom)
- [Condacts partially or not implemented](#condacts-partially-or-not-implemented)

***

## DAAD V2 / V3 support

**MSX2DAAD v3.0.0** loads both **DAAD V2** and **DAAD V3** DDB databases. The runtime auto-detects the DDB version on load — there is no separate binary per DDB version. The default build (`-DDAADV3`) enables V3-specific behaviour; on a V2 DDB the engine simply does not exercise the V3 code paths.

V3 changes that are relevant to authors:

- **Three new native condacts**: `XMES` (120, external text by 16-bit offset), `INDIR` (122, runtime second-argument patching) and `SETAT` (124, set/clear/toggle a single attribute bit). On V2 DDBs they are inert.
- **Flag 53 (`fOFlags`) now carries parser/object bits**: `F53_DOALLNONE`, `F53_ALTFLAGS`, `F53_NOPRONOUN`, `F53_PREPFIRST`, `F53_UNRECWRD`. See the [Flag 53 bitmasks reference](MSX2DAAD-Wiki:-DAAD-Condacts:-a-quick-reference#daad-v3--flag-53-bitmasks-foflags).
- **`PAUSE 0`** behaves like a blocking `GETKEY` (V2: pauses for 256/50 secs).
- **`SYNONYM`** does **not** mark `DONE` (V2: does). This enables the classic V3 inventory-shortcut idiom.
- **`EXTERN`** is a no-op (V3 deprecates MALUVA externs at engine level). Use `XMES` for external texts; there is no V3-native replacement for `XSAVE`/`XLOAD`.

The release notes for v3.0.0 list the full set of V3 fixes (parser `F53_UNRECWRD` injection, `SYNONYM`/`PARSE` `isDone` overriding, etc.).

***

## Picture creation

Pictures are authored as standard MSX `.SCx` files (`.SC5`, `.SC6`, `.SC7`, `.SC8`, `.SCA` for SC10, `.SCC` for SC12) and converted to MSX2DAAD's chunked image container with **`bin/imgwizard.php`** (current version **1.4.2**).

The current canonical command is **`cx[l]`** (chunked V2 format with V9938 streaming). The legacy `c`/`cl`/`s` commands still exist but are now marked **DEPRECATED** and emit a warning — new pictures should use `cx`/`cxl` (msx2daad >= 3.0.0).

Per-picture chunk layout produced by `cx[l]`:

| Chunk | Purpose |
| :--- | :--- |
| `INFO` | Picture metadata: pixelType (BP2 / BP4 / BD8 / SCC YJK / SCA YJK+YAE), paletteType (GRB332/GRB333), chipsetType (V9938/V9958) |
| `PALETTE` | 16-colour GRB palette (paletted modes only: SC5/6/7) |
| `V9938Cmd` | Pre-built 15-byte V9938 command word(s) — HMMC for opaque, LMMC AND + LMMC OR pair for transparent |
| `V9938CmdData` | Compressed pixel payload, streamed in slices ≤ 2040 bytes; one of four codecs: RAW (0), RLE (1), ZX0 (3) |
| `FIXEDIMG` | *Optional* — global X/Y offsets for fixed-position graphics (UI frames, decoration), emitted by `--fixed=X,Y` |
| `CLS` / `PAUSE` | Control chunks (clear screen / wait) |

Compressors:

| ID | Codec | Notes |
| :---: | :--- | :--- |
| 0 | RAW | No compression; useful for already-compact data |
| 1 | RLE | Custom run-length encoding |
| 2 | Pletter | Pletter5 with VRAM-sink decoder (`pletter2Data`) **_[DEPRECATED]_** |
| 3 | ZX0 | ZX0 standard with VRAM-sink decoder (`dzx0vram`); often the smallest for monochrome / sparse data |

Each `V9938CmdData` chunk decompresses into a VRAM scratch zone at `0x1D400` (`VRAM_DECOMP_SCRATCH`, capped at 11264 uncompressed bytes per chunk).

You can opt out of unused decoders at compile time with `-DCOMPRESSOR_{RAW,RLE,PLETTER,ZX0}` — the engine only links the decoders you enable, trimming the `.com` size.

***

## Graphical screen modes limitations

| Mode | Resolution | Colours | Palette | Notes |
| :---: | :---: | :---: | :--- | :--- |
| SC5 | 256×212 | 16 | GRB333, settable | Best balance for paletted adventures |
| SC6 | 512×212 | 4 | GRB333, settable | High-res paletted, 2 bits/pixel |
| SC7 | 512×212 | 16 | GRB333, settable | Highest paletted resolution |
| SC8 | 256×212 | 256 | Fixed GRB332 | No palette ops; standard EGA-like colours |
| SC10 (SCA) | 256×212 | 12.5K YJK + 16 paletted | GRB333 (paletted overlay) | Per-pixel A flag selects YJK vs paletted |
| SC12 (SCC) | 256×212 | 19268 YJK | None | Pure YJK, no palette, no paletted overlay |

Build the engine for one of these modes via `-DSCREEN=5|6|7|8|10|12` in `CXXFLAGS`.

***

## Management of paletted screen modes

For paletted modes (SC5/6/7) the engine maintains a 16-colour RAM palette mirror. The `PALETTE` chunk of every picture refreshes both the VDP palette and this mirror, so subsequent `GFX 10` (Get Palette) calls return correct values after an image load.

For the V9938's GRB333 conversion, the colour byte order is **G-R-B** (3 bits each, R/G in the high byte and B in the low). The `PAPER`/`INK`/`BORDER` condacts on SC5/6/7 use the **current picture's palette index** — you cannot pass an absolute RGB value, only an index 0-15.

On SC8 the colour value is a fixed GRB332 byte (standard EGA-like palette); `PAPER`/`INK`/`BORDER` accept the byte directly. SC12 has no palette concept at all.

`GFX 9` (Set Palette) and `GFX 10` (Get Palette) read/write a 4-byte data block at the offset given by the `param` argument: `[palette_no, R(0-255), G(0-255), B(0-255)]`. Only the top 3 bits of each component are used by the V9938.

***

## Image transparency

`cx[l] --transparent-color=N` produces a transparent picture by emitting **two `V9938Cmd` passes**:

1. **LMMC | AND** with a mask buffer: full-bits (`0xFF`) for transparent pixels, `0x00` for visible.
2. **LMMC | OR** with the image buffer: pixel colour for visible, `0x00` for transparent.

This works on **SC5/6/7/8** for paletted/packed-pixel sources.

For **SC10 (`.SCA`)**, transparency uses the per-pixel **A flag** (YJK+YAE bit 3) instead of the LMMC mask:

| Pixel | mask | image |
| :--- | :---: | :---: |
| `A=0` (YJK background) | `0xFF` | `0x00` (preserve dest) |
| `A=1`, idx == N (transparent) | `0xFF` | `0x00` (preserve dest) |
| `A=1`, idx ≠ N (visible) | `0x07` | `byte & 0xF8` (preserve dest's bits 2-0 to keep YJK chroma sharing) |

The `0x07` mask is critical: YJK groups four horizontally-adjacent pixels share the K/J chroma in the lower bits of three of them, so a naïve `0x00` mask would corrupt chroma on YJK neighbours of paletted sprites. **SC12 (pure YJK)** does **not** support transparency — there is no A flag to repurpose.

Older `c`/`cl` commands still accept `--transparent-color=N` but emit the deprecation warning and use the legacy single-pass path; convert to `cx`/`cxl` for new work.

***

## Creating your first adventure disk

The `dsk/` directory of the source tree is the canonical example: drop `DAAD.DDB` (compiled with DRC), the converted `*.IM*` images, the font (`FONT.IM*`) and `MSXDOS.SYS`/`COMMAND.COM` next to the `msx2daad_<lang>_<screen>.com` binary you want to use renamed to `msx2daad.com`, plus an `AUTOEXEC.BAT` that launches it.

The Makefile `make package` target produces 14 ready-to-ship `.com` variants under `package/` (EN/ES × SC5/6/7/8/10/12 + transcript builds for SC8). Pick the one matching your screen mode and language.

Use `make disk` to wrap the contents of `dsk/` into a `game.dsk` floppy image (and a `game.rom` cartridge image via dsk2rom).

***

## Several adventures in the same disk

A single disk can host more than one adventure: each adventure lives in its own subdirectory with its own `DAAD.DDB`, images, font and `msx2daad.com`. A small front-end menu (`msx2menu.com`) launched from `AUTOEXEC.BAT` lets the player pick which one to load.

If you use `XMESSAGE` / `XMES` to externalise texts, every adventure must ship its own `TEXTS.XDB` (renamed from the `0.XMB` produced by DRC).

***

## Using `msx2menu.com`

`msx2menu.com` is a minimal launcher distributed with the release packages. It scans a configuration file in the disk root listing entries `<title> <subdir> <com_file>` and presents them as a numbered menu; the chosen entry `cd`'s into the subdirectory and execs the corresponding `.com`.

This is the recommended pattern for multi-adventure disks because each adventure remains self-contained (its own DDB, fonts, images, transcripts).

***

## Condacts partially or not implemented

The following condacts are accepted by the engine but currently behave as no-ops or with reduced functionality on MSX2DAAD v3.0.0:

| Condact | Status on MSX2DAAD |
| :--- | :--- |
| `CALL address` | **Not implemented** — silent no-op. The semantics are platform-specific (Z80 `call` to a DDB-relative address) and require a custom userland that the standard `.com` does not link. |
| `EXTERN value routine` | **V3**: full no-op (V3 spec deprecates MALUVA externs). **V2**: emulates MALUVA routines 0 (XPICTURE), 1 (XSAVE), 2 (XLOAD), 3 (XMES), 7 (XUNDONE) only — custom user externs cannot be added. |
| `SFX value1 value2` | Implemented as direct PSG register write (default behaviour). Custom `#sfx` linkage extensions are not supported. |
| `GFX 11`, `GFX 12` | Reserved IDs (color cycling start/stop) — **not implemented**, no-op. |
| `GFX 13`, `GFX 14` | Reserved IDs (animation playback / loop) — **not implemented**, no-op. |
| `MOUSE option` | Mouse driver is implemented but uses a simplified state machine; the original spec hooks for hypercard-style click regions are **not** wired up. |
| `XPART num` | Not used in MSX2DAAD (no AUTOLOAD-by-part mechanism on MSX). |

Conversely, the following were *unimplemented* in earlier MSX2DAAD releases and are now **fully working** in v3.0.0:

- `GFX 7` / `GFX 8` (Text Write to Phys / Back) on every screen mode (SC5/6/7/8/10/12).
- `GFX 9` / `GFX 10` (Set/Get Palette) on every paletted mode (SC5/6/7/8 — SC12 is intentionally a no-op).
- `XMES` (V3 native, condact 120) and the V3-native `INDIR` and `SETAT`.
- Spanish enclitic pronoun parsing (`COGERLO`, `DAMELA`, etc.) for verbs of 6 chars or longer.
