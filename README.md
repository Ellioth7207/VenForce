<div align="center">
  <img src="https://i.postimg.cc/4xz59sqr/ven.png" alt="VenForce" width="100%">
</div>

<div align="center">

<a href="https://sfl.gl/lKXNCFDD"><img src="https://img.shields.io/badge/Download-TapHere-0A84FF?style=for-the-badge&logo=android&logoColor=white" alt="Download VenForce" height="45" style="border:2px solid #0A84FF;border-radius:8px;padding:2px;"></a>
<a href="https://t.me/Vennec"><img src="https://img.shields.io/badge/Telegram-@VENNEC-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Support Channel" height="45" style="border:2px solid #0A84FF;border-radius:8px;padding:2px;"></a>

![Version](https://img.shields.io/badge/version-15.0-0A84FF?style=flat-square)
![Android](https://img.shields.io/badge/Android-10%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Status](https://img.shields.io/badge/status-stable-34C759?style=flat-square)

</div>

<hr>

## Table of Contents

- [Overview](#overview)
- [Highlights](#highlights)
- [Module Information](#module-information)
- [Compatibility](#compatibility)
- [Root and Non-Root Support](#root-and-non-root-support)
- [VenAI](#venai)
- [WebUI](#webui)
- [Configuration](#configuration)
- [Installation](#installation)
- [Safe Mode and Recovery](#safe-mode-and-recovery)
- [Repository Structure](#repository-structure)
- [Changelog](#changelog)
- [Attribution and Redistribution Policy](#attribution-and-redistribution-policy)
- [Link Policy](#link-policy)
- [Disclaimer](#disclaimer)
- [Credits](#credits)

## Overview

VenForce is a lightweight, universal system module designed to improve performance, responsiveness, and stability across a wide range of Android devices and chipset configurations. It applies a set of system-level optimizations automatically at boot, and provides a WebUI for live configuration and management on supported manager applications.

Version 15.0 adds **VenAI**, a small on-device daemon that protects the system from crash loops and adapts memory and I/O behaviour to the current workload. It runs entirely locally and uses no network.

## Highlights

- System-level performance and responsiveness tuning
- Adaptive display refresh-rate handling
- Network stack and memory management tuning
- **VenAI Guardian:** detects SystemUI crash loops and rolls tweaks back automatically
- **VenAI Tuner:** adaptive memory and I/O profiles based on pressure, temperature, and battery
- ROM-aware OEM handling (HyperOS/MIUI, ColorOS/realme UI, Vivo, Transsion)
- WebUI control panel that works with and without root
- Game Driver management per app
- Broad manager compatibility
- Small footprint: a single lightweight local daemon, no network access

## Module Information

| Field | Value |
| --- | --- |
| Name | VenForce |
| Module ID | `ven_force` |
| Version | 15.0 |
| Version Code | 1230 |
| Author | [@vennec](https://t.me/Vennec) |
| Status | Stable |
| WebUI | Supported (root and non-root) |
| Minimum Android | 10 (API 29) |

## Compatibility

VenForce detects the active manager at install time and adapts accordingly. Supported managers:

| Manager | Notes |
| --- | --- |
| Magisk | Including Kitsune and Alpha builds |
| KernelSU | |
| KernelSU Next | |
| APatch | |
| MamboSU | |
| KOWSU | |
| SukiSU | |
| AXManager / fOxygen | For No Root Method |

Devices reporting an API level below 29 (Android 10) are flagged as unsupported during installation.

## Root and Non-Root Support

Both rooted and non-rooted devices are supported. Root is recommended for the full feature set.

| Capability | Root | Non-Root (AXManager) |
| --- | :---: | :---: |
| WebUI (device info, battery, storage) | ✅ | ✅ |
| Resolution and density, animation scale | ✅ | ✅ |
| Game Driver (Android 10–16) | ✅ | ✅ |
| HyperOS/MIUI Enhancer | ✅ | ✅ ¹ |
| Compositor selection | ✅ | ✅ ² |
| Display / SurfaceFlinger and refresh-rate tuning | ✅ | ✅ ³ |
| Early-boot SurfaceFlinger stage | ✅ | ❌ |
| Kernel (VM, scheduler), I/O, and network tuning | ✅ | ❌ |
| VenAI Guardian (SystemUI crash protection) | ✅ | ✅ |
| VenAI Tuner (adaptive profiles) | ✅ | ❌ |

¹ Applied through the MIUI/HyperOS system service. Properties under `ro.*` still require root.
² Without root only `debug.composition.type` can be written. `persist.*` requires root.
³ Where the ROM permits it for the shell user.

The WebUI shows the detected mode (Root, ADB shell, or Preview only) on the Home tab.

## VenAI

VenAI is a local daemon started by `service.sh`. It does not use the network and sends no data anywhere. It is an adaptive controller, not a language model.

### Guardian

- Watches `com.android.systemui` for crashes during the first 20 minutes after the tweaks are applied.
- Three SystemUI crashes within 180 seconds count as a crash loop.
- On a crash loop it restores the saved settings and kernel values, writes a report to `crash_report.txt`, and raises the safe level (see [Safe Mode and Recovery](#safe-mode-and-recovery)).

### Tuner

The Tuner selects one of three fixed profiles using memory, I/O, and CPU pressure (PSI), battery temperature, battery level, and screen state. It learns from the outcome of each choice and stores the result in `ai.q`, so decisions improve across boots. It requires root and a kernel with PSI support; without PSI it disables itself and the Guardian keeps running.

| Profile | `vfs_cache_pressure` | `dirty_ratio` | `dirty_background_ratio` | Intent |
| --- | :---: | :---: | :---: | --- |
| Efficient | 80 | 20 | 8 | Idle, screen off, hot, or low battery |
| Balanced | 60 | 15 | 10 | Default, same values as 14.0 |
| Responsive | 40 | 12 | 6 | Sustained memory or I/O pressure |

Rule-based limits always apply: battery temperature of 43 °C or higher, or battery at 15% or lower while not charging, forces Efficient. The Responsive profile is never used while the device is hot or idle.

Gains depend on the device and are modest, because the Tuner only adjusts VM and I/O parameters.

## WebUI

VenForce ships with a WebUI for managers that support the WebUI interface.

| Section | Function |
| --- | --- |
| Home | Device information, access mode, battery (voltage, current, power), storage |
| Features → Game Driver | Enable the updatable Game Driver for selected apps. Not supported on Android 17 and above |
| Features → Resolution | Change size and density with orientation and range checks; the result is read back and verified |
| Features → Animation | System animation scale (0×–2×), verified after applying |
| Features → Compositor | CPU, GPU, C2D, or Default |
| Features → HyperOS/MIUI Enhancer | Fix FPS limit, unlock Performance mode, unlock device feature restrictions. Status is read from the system, and the buttons are disabled on other ROMs |
| Settings | Theme, language (19 languages), donation, Telegram channel |

The WebUI reports a failure when the ROM or access level blocks a change instead of showing a false success.

## Configuration

Options live in `config.prop`. Each takes `0` or `1`, defaults to `1`, and is read on the next boot.

| Key | Controls |
| --- | --- |
| `SF_TUNING` | SurfaceFlinger timing properties |
| `REFRESH_TUNING` | Refresh-rate settings, including OEM-specific keys |
| `KERNEL_TUNING` | VM and scheduler parameters |
| `IO_TUNING` | Block-device queue parameters |
| `NET_TUNING` | TCP and network core parameters |
| `LOG_TUNING` | Disables window and display debug logging |
| `AI_ENGINE` | VenAI Tuner |
| `GUARDIAN` | VenAI Guardian |

Runtime data is kept in `/data/adb/venforce/` (or a fallback directory on non-root setups):

| File | Purpose |
| --- | --- |
| `venforce.log` | Module log |
| `settings.bak` | Original system settings, restored on uninstall or rollback |
| `kernel.orig` | Original kernel values from the current boot |
| `ai.q` | Tuner learning data |
| `safe_level` | Current safe level |
| `crash_report.txt` | Last Guardian crash report |

## Installation

1. Download the latest VenForce release from the link above.
2. Open a compatible manager, or AXManager on non-root devices (see Compatibility).
3. Flash the module ZIP.
4. Reboot the device.
5. Open the WebUI from your manager app to configure the module.

Installing an update resets the safe level so the new version gets a clean attempt. The Tuner's learning data is kept.

## Safe Mode and Recovery

| Safe level | Effect |
| --- | --- |
| 0 | Normal operation |
| 1 | Display and UI-adjacent tweaks are disabled (SurfaceFlinger, refresh rate, logging, audio, OEM settings). Kernel, I/O, and network tuning continue |
| 2 | VenForce applies nothing |

The Guardian raises the level automatically after a SystemUI crash loop. If a bootloop occurs during early boot, the early stage disables itself after three consecutive boots that fail to complete.

To try again, delete `/data/adb/venforce/safe_level` or reinstall the module. If SystemUI still crashes on a specific ROM, please send `venforce.log` and `crash_report.txt` to the support channel.

## Repository Structure

```text
VenForce/
├── META-INF/
│   └── com/
│       └── google/
│           └── android/
│               ├── update-binary
│               └── updater-script
├── webroot/
│   └── index.html
├── customize.sh
├── module.prop
├── config.prop
├── post-fs-data.sh
├── service.sh
├── ven_ai.sh
├── uninstall.sh
└── ven.png
```

## Changelog

### 15.0

**VenAI**
- Added the Guardian: SystemUI crash-loop detection with automatic rollback and crash reports
- Added the Tuner: adaptive memory and I/O profiles with learning that persists across boots
- Added `AI_ENGINE` and `GUARDIAN` options to `config.prop`

**SystemUI crash fixes**
- Removed `cmd statusbar tracing`, `ime tracing`, and `cmd window tracing size` calls that reached SystemUI directly
- OEM refresh-rate keys are now written only on a detected matching ROM; on custom ROMs only existing keys are touched
- Tweaks now wait until SystemUI is up and stable
- Added safe levels 1 and 2 with a reset on update

**Scripts**
- Fixed `customize.sh` overwriting the installer's `MODPATH` and exiting early
- Removed a possible 32-bit overflow in the SurfaceFlinger timing calculation
- Settings restore on uninstall can no longer stop partway through
- Original kernel values are saved for rollback

**WebUI**
- Detects root or ADB shell mode and adapts commands, so every feature works without root where Android allows it
- Results are read back and verified after applying
- Battery falls back to `dumpsys battery`; storage is read through `df -Pk`
- Compositor gained a Default option
- HyperOS/MIUI Enhancer status is read from the system and restricted to HyperOS/MIUI
- Graphics Driver replaced by Game Driver only

### 14.0-stable-fix

- optimization improvements
- WebUI improvements
- Script improvements
- Stability improvements
- Compatibility improvements

## Attribution and Redistribution Policy

Re-uploading, mirroring, or redistributing VenForce is permitted under the following terms.

**Attribution is required.** Every redistribution must clearly and visibly credit the original source:

> Source: @vennec

This attribution must not be removed, hidden, or replaced.

**Not permitted:**

- Claiming VenForce as original work
- Removing, hiding, or replacing the `@vennec` attribution
- Presenting an unofficial build as an official VenForce release
- Removing the original source or download information
- Changing, shortening, redirecting, or hiding the official links without authorization
- Using modified links in a way that misleads users about the project's origin

## Link Policy

Official links associated with VenForce (download, source, and release links) must not be changed, replaced, shortened, redirected, or hidden without prior written permission from [Telegram : @ellioth7207](https://github.com/ellioth7207). This applies to links in redistribution posts and repackaged copies of the module alike.

## Disclaimer

VenForce modifies Android system behavior. The author assumes no responsibility for bootloops, system instability, data loss, device malfunction, incompatibility with specific devices, conflicts with other modules, or any other damage resulting from use of this module. Install and use at your own risk.

## Credits

| Role | Handle |
| --- | --- |
| Development and maintenance | [@vennec](https://t.me/Vennec) |
| Link authorization | [@ellioth7207](https://t.me/ellioth7207) |

<hr>

<p align="center"><sub>Copyright ©VENNEC . All attribution and link‑policy terms above apply to any redistribution of this project.</sub></p>

<div align="center">

<a href="https://i.ibb.co.com/TxNqw4c4/qr-ID1026576754000-03-09-26-1788411437-1788411438034.jpg"><img src="https://img.shields.io/badge/Donate-QRIS-FF9500?style=flat-square" alt="Donate" style="border:2px solid #0A84FF;border-radius:8px;padding:2px;"></a>

</div>
