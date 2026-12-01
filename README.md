# fujifilm-x-t30-ii-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-T30-II** (`FWUP0029.DAT`, v2.04).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-T30-II** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0029.DAT` (v2.04, 50.09 MB) |
| **Container Type** | Type 6 |
| **Support Status** | **READ-ONLY (XP5 Signed Setup Envelope)** |
| **SHA-256** | `723220a2c3781fa10585b1ed173a4df89aefe6208880f96fca97527bf398862c` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0x1021000` | `0x129c168` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x600274.bin` | `0x600274` | 32-bit | `0x1e12000` | `0x1e21588` | 1 | `decompiled/stream_01_0x600274.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0029.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0029.DAT
node open-camera-firmware.mjs unpack FWUP0029.DAT unpacked/
```
