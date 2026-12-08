# Zenith+ (v2.2.0 · Build 122)

Lightweight 1.41 MB native .NET Windows 10 & 11 (x64) hardware bottleneck auditor, per-driver ETW DPC profiler, frame-time benchmark, and reversible gaming PC tuning utility.

- **Website & Direct Download:** https://zenithplus.pages.dev
- **Direct EXE (`Zenith+.exe`, 1,441 KB):** https://zenithplus.pages.dev/downloads/Zenith+.exe
- **SHA-256 (`v2.2.0 Build 122`):** `3FEBA75BE0E2E18518D46EF9CDC4490A4813EFF31029ED0FE1DE0AF8E14B246F`
- **Discord Community & Free Keys:** https://discord.gg/yyUXQWvp4G
- **Free Browser Tools:** [Mouse Polling Rate & Jitter Tester](https://zenithplus.pages.dev/mouse-polling-rate-test/) · [Blur Busters VRR FPS Cap Calculator](https://zenithplus.pages.dev/vrr-fps-cap-calculator/)

## Free Diagnostic Mode (No Key or Account Required)
Download and run `Zenith+.exe` directly — all diagnostic and benchmark tools work free out of the box with zero unsigned kernel drivers and zero DLL injection (safe with Riot Vanguard, Easy Anti-Cheat, BattlEye, and Ricochet):

- **9-Point Hardware & BIOS Audit:** Verifies GPU PCIe link width (x16 vs degraded x8), dual-channel RAM & XMP/EXPO rate, NVMe SMART health/temp/wear, motherboard BIOS release date (flagging pre-0x129/0x12B Intel 13th/14th Gen and early AM5 BIOS), mixed-Hz multi-monitor DWM risk, GPU/chipset driver ages, USB mouse root hub isolation, and pagefile placement.
- **Built-In Per-Driver DPC/ISR Blame Profiler:** Traces NT kernel DPC/ISR latency via native ETW (`SystemInterruptProviderGuid`) and maps spikes directly to `.sys` drivers (`nvlddmkm.sys`, `amdkmdag.sys`, `dxgkrnl.sys`, `tcpip.sys`, `HDAudBus.sys`).
- **Raw Mouse Polling Rate & USB Jitter Tester:** Live 5-second Win32 `WM_INPUT` polling check (125–8000 Hz).
- **60-Second Zero-Injection ETW Proof Capture & 3D Benchmark:** Captures Before/After Avg FPS, 1% lows, 0.1% lows, and frame time (ms) with monochrome Proof Card PNG export.
- **Sanitized Copy PC Report:** Copies hardware, BIOS, and top DPC driver metrics (zero personal info or license data).

## Reversible System Tuning (Free Keys in Discord)
Optional tweaking, debloating, and 13 competitive game presets activate via free keys in Discord (instant auto-approved 1-day trial; 2 invites = 7-Day Pro; 5 = 30-Day Pro + VIP; 10 = Permanent Lifetime):

- Hardware-matched tuning for AMD Ryzen (including Dual-CCD X3D), Intel Hybrid, NVIDIA RTX, AMD Radeon, and Intel Arc.
- Automatic pre-edit backup of every registry value, power plan, service, and game config with 1-click **Undo Everything**.
- 13 reversible game configs (Fortnite, VALORANT, CS2, Roblox, Apex Legends, Warzone, Marvel Rivals, R6 Siege, Overwatch 2, Rust, Tarkov, Rocket League, Minecraft Java G1GC JVM tuning) with optional Blur Busters VRR frame cap.
- SHA-256 checksum-verified self-updater (`version.json`).

## Verify Your Download (PowerShell)
```powershell
(Get-FileHash "$env:USERPROFILE\Downloads\Zenith+.exe" -Algorithm SHA256).Hash
# Expected (v2.2.0 Build 122): 3FEBA75BE0E2E18518D46EF9CDC4490A4813EFF31029ED0FE1DE0AF8E14B246F
```
