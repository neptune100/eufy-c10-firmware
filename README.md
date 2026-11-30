# eufy C10 (T2292) — Firmware Notes

Reverse-engineering / interoperability notes for the **eufy Robot Vacuum Auto-Empty C10**
(model **T2292**, board `CRL_C10_V04`), in the spirit of [Valetudo](https://valetudo.cloud/),
[linux-chenxing](https://linux-chenxing.org/) and [OpenIPC](https://openipc.org/).

**Documentation only.** This repo contains no firmware images, no proprietary binaries, and no
device secrets (keys, certificates, serials, MACs, Wi-Fi or account data are excluded). It is for
local-control and security research on hardware you own.

👉 **[Read the notes](https://neptune100.github.io/eufy-c10-firmware/)** (GitHub Pages)

## At a glance
| | |
|---|---|
| SoC | SigmaStar **SSC9211D** — Pioneer3, dual Cortex-A7, 64 MB in-package DDR2 |
| Flash | 128 MB SPI-NAND |
| OS | U-Boot 2015.01 → Linux 4.9.84 |
| Debug UART | `ttyS0`, 115200 8N1, 3.3 V, prompt `SigmaStar #` (header by U10, T133/T134) |
| Nav sensor | GD32F130G8U6 (Cortex-M3) + VI5300 dToF @120 Hz; 3irobotix RevoLDS |
| Userland | `cloud_cli` (Tuya/eros DP agent) · `everest-server` (main app) · `systemApp` (IPC broker) |

## Contents
- `index.html` — the notes (hardware, UART, boot chain, MTD map, userland architecture, cloud/OTA, extraction routes, references)

Names (eufy / Anker / SigmaStar / Tuya) are used for identification only and imply no affiliation.
