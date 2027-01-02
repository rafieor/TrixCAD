# TrixCAD

**TrixCAD** is a self-contained native Windows x64 EDA Studio (**.NET 10 + WebView2**) for **Multi-Sheet Schematics**, **Dual-View Cross-Probing**, **Matrix Perfboard / Stripboard PCBs**, **KiCad-Style 2L/4L Custom 45° PCBs**, **SPICE Simulation, Virtual Bench Instruments & Oscilloscope**, **Full-Screen MCU Firmware Studio (USB COM Serial Monitor, Plotter, Logic Analyzer, GPIO Live & Upload)**, and **3D PBR / 4K Studio / Printable Case Studio**.

🌐 **Official Website & Download:** https://rafieor.github.io/TrixCAD/  
📦 **Latest Windows Releases:** https://github.com/rafieor/TrixCAD/releases/latest

## Highlights (v7.1.0)
- **190 Built-in THT, SMD/LCSC & Industrial/Robotics Parts** with dedicated 3D models & datasheet specs (`ESP32-P4`, `STM32H743`, `RPi Zero 2W`, `LoRaWAN SX1262`, `TMC2209`, `BLDC ESC 30A`, `BMS 4S LiFePO4`, `MPPT Solar CN3791`, `Isolated RS485`, `CAN-FD`, `JST-XH`, `GX16`, `0603/0805/SOIC/QFN/LQFP/USB-C/WROOM`) — **100% Offline**.
- **Prompt-to-PCB Auto-Builder & Multi-Sheet Schematic:** Describe a circuit to auto-place parts, wire 3.3V-safe rails & buses, auto-route, and generate firmware — plus `Power / MCU / IO` sheets, Net Labels, and **Dual-View Live Cross-Probing**.
- **Matrix & Custom 2L/4L 45° PCB Router:** 0-Jumper AI Auto-Solver + GPIO Pin-Swap, Custom Outlines (`Rect / Circle / Heart / L-Shape`), Custom Copper Pour Zones (`5V / 3V3 / Keepout`), Image/Logo-to-Silkscreen (`F.SilkS`), PCB Panelizer (`V-Cut / Mouse-Bites + Fiducials`), Thermal Heatmap, Diff Pair 90Ω analyzer, and clickable DRC **Jump-to-Error**.
- **Virtual Bench Instruments, SPICE MNA & 1-Click ERC `Fix All`:** 2-Probe Digital Multimeter (V/Ω/Continuity/mA), Programmable Bench PSU (0–24 V CV/CC/SHORT), Function Generator, 4-channel SPICE Oscilloscope, EE Calculators, and Macro Script Runner (JS).
- **Full-Screen `5. Firmware` Studio & HIL USB Sync:** Real USB COM Port Serial Monitor (TX, DTR Reset, Timestamps, Log Export), Multi-Channel Serial Plotter, Saleae-style Logic Analyzer (`I2C / SPI / UART`), Live GPIO Dashboard, **1-Click `arduino-cli` Installer**, Verify (`✓`), and Upload (`→`).
- **3D PBR Studio, 4K Render & Mechanical Exports:** 2560×1440 Studio PNG export, Exploded View, 3D Clearance Checker, Sliding/M3 Screw 3D Case Studio, plus **Gerber `.zip`**, **KiCad `.kicad_pcb`**, **CPL**, **`.STEP` AP214**, **`.GLB`**, **`.STL`**, **`.DXF`**, **Interactive HTML BOM**, and **Shareable Interactive Viewer**.
- **Self-Contained Windows x64 (49.8 MB):** Runs out-of-the-box on Windows 10/11 with **0 runtime prerequisites**, signed by `rafieor`, with Project Snapshots, 60s Auto-Save Recovery, and 1-Click In-App Auto-Update.

## Download & Install (Windows 10/11 x64)
1. Download **`TrixCAD-Setup-7.1.0.exe`** (49.84 MB Installer) or **`TrixCAD.exe`** (49.82 MB Portable) from [Releases](https://github.com/rafieor/TrixCAD/releases/latest).
2. Verify file integrity against `SHA256SUMS.txt`.
3. Existing installations receive automatic **1-Click In-App Updates**.

## License & Intellectual Property
**Copyright © 2026 Rafi Suryaputra Susanto (rafieor). All Rights Reserved.**  
TrixCAD is proprietary software. Source code is maintained privately. See [LICENSE](LICENSE), [NOTICE](NOTICE), and [SECURITY.md](SECURITY.md).
