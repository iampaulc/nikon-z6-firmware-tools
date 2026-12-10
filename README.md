# Nikon Z 6 — Firmware Reverse Engineering & Ghidra 12.2 Decompilation

Complete Gen 2 container decryption (`0x20` digest + `0x20` spaces + 3-table XOR), CRC-16 (`0x1021`) verification, and **Ghidra 12.2 C decompilation (22099 functions)** for the **Nikon Z 6** (`Z_6_0380.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **PARTIAL (READ-ONLY)** — Gen 2 (`0x00..0x20` header digest unverified for re-signing)
- **Processor**: `ARM:LE:32:v7`
- **Firmware Tested**: `Z_6_0380.bin` (33.31 MB)
- **SHA-256**: `ff978ffdf77c58c0b861a06e16d432d5886969f3cdd05d62f6c8e82e8a4cea54`
- **Package CRC-16**: `0x3679` (OK)
- **Modules**: `ex1620_037000.bi`, `_tpj01_v140.bin`, `eg1620_038000.bi`, `vr1620_010200.bi`
- **Ghidra 12.2 Decompilation**: **22099 functions** exported (`decompiled/eg1620_038000.c.gz`).

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (`eg1620_038000.c.gz` + `functions_index.txt`) |
| `README.md` | Firmware summary, module map, and quick usage |

## Quick Usage

```bash
node open-camera-firmware.mjs info Z_6_0380.bin
node open-camera-firmware.mjs unpack Z_6_0380.bin unpacked/
```
