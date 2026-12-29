# TrixCAD

**TrixCAD** is a self-contained native Windows x64 EDA Studio (**.NET 10 + WebView2**) for **Multi-Sheet Schematics**, **Matrix Perfboard / Stripboard PCBs**, **KiCad-Style 2L/4L Custom 45° PCBs**, **SPICE Simulation & Virtual Oscilloscope**, **Full-Screen MCU Firmware Studio (USB COM Serial Monitor, Plotter, GPIO Live & Upload)**, and **3D PBR / Printable Case Studio**.

🌐 **Official Website & Download:** https://rafieor.github.io/TrixCAD/  
📦 **Latest Windows Releases:** https://github.com/rafieor/TrixCAD/releases/latest

## Highlights (v5.2.0)
- **176 Built-in THT & SMD/LCSC Parts** with dedicated 3D models (full ESP32/ESP32-S3/C3/C6/H2/ESP8266 family, Arduino, Pico W, STM32, Teensy, 0603/0805/SOIC/QFN/LQFP/USB-C/WROOM SMD packages with LCSC codes) — **100% Offline**.
- **Multi-Sheet Schematic & Net-Label Auto-Wiring:** Power / MCU / IO sheets, orthogonal routing, and KiCad-style Net Labels.
- **Matrix & Custom 2L/4L 45° PCB Router:** 0-Jumper AI Auto-Solver + GPIO Pin-Swap, Custom Outlines (`Rect / Circle / Heart / L-Shape`), IPC-2152 Thermal Heatmap, Diff Pair 90Ω analyzer, and JLCPCB DRC.
- **1-Click ERC `Fix All` & SPICE MNA Solver:** Automatic hardware repair (5V→3.3V overvoltage, ESP32 G12 strapping, missing decoupling caps/resistors, power trace width) + 4-channel SPICE Oscilloscope & EE Calculators.
- **Full-Screen `5. Firmware` Studio:** Real USB COM Port Serial Monitor (with TX, DTR Hardware Reset, Timestamps & Log Export), Real-Time Multi-Channel Serial Plotter (Grafik), Live GPIO Pin Dashboard, Auto-Format, Verify (`✓`), and Upload (`→`) via `arduino-cli` or Virtual MCU Sim.
- **3D PBR Studio, Exploded View & Mechanical Exports:** 3D Collision/Clearance Checker, Sliding/M3 Screw 3D Case Studio, plus **Gerber `.zip`**, **KiCad `.kicad_pcb`**, **Pick & Place CPL**, **ISO 10303-21 `.STEP` AP214**, **`.GLB`**, **`.STL`**, **Laser-Cut `.DXF`**, and **Interactive HTML BOM**.
- **Self-Contained Windows x64 (49.8 MB):** Runs out-of-the-box on Windows 10/11 with **0 runtime prerequisites**, signed by `rafieor`, with 1-Click In-App Auto-Update.

## Download & Install (Windows 10/11 x64)
1. Download **`TrixCAD-Setup-5.2.0.exe`** (49.8 MB Installer) or **`TrixCAD.exe`** (49.8 MB Portable) from [Releases](https://github.com/rafieor/TrixCAD/releases/latest).
2. Verify file integrity against `SHA256SUMS.txt`.
3. Existing installations receive automatic **1-Click In-App Updates**.

## License & Intellectual Property
**Copyright © 2026 Rafi Suryaputra Susanto (rafieor). All Rights Reserved.**  
TrixCAD is proprietary software. Source code is maintained privately. See [LICENSE](LICENSE), [NOTICE](NOTICE), and [SECURITY.md](SECURITY.md).
