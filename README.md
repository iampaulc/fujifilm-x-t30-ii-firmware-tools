# Fujifilm X-T30-II — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-T30-II** (Unknown, Type 6) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **READ-ONLY (XP5 Signed Setup Envelope)**
- **Firmware Tested**: `FWUP0029.DAT` (v2.04, 50.09 MB)
- **SHA-256**: `723220a2c3781fa10585b1ed173a4df89aefe6208880f96fca97527bf398862c`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0x1021000` | `0x129c168` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x600274.bin` | `0x600274` | 32-bit | `0x1e12000` | `0x1e21588` | 1 | `decompiled/stream_01_0x600274.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0029.DAT
node open-camera-firmware.mjs unpack FWUP0029.DAT unpacked/
```
