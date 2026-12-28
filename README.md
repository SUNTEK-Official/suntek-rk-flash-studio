<div align="center">
  <a href="https://www.suntekai.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-light.png">
      <img alt="SUNTEK Technology Co., Ltd." src="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-light.png" height="44">
    </picture>
  </a>

  <h1>SUNTEK RK Flash Studio (macOS &amp; Windows)</h1>

  <p>
    <strong>Official macOS &amp; Windows Firmware Flashing &amp; Device Servicing Release for SUNTEK Rockchip Commercial Terminals</strong> &middot; <em>Enjoy Smarter Service</em><br>
    Includes the self-contained Universal 2 (<code>Apple Silicon</code> + <code>Intel</code>) macOS Studio app and the official Windows Rockchip driver &amp; flashing bundle by <strong>SUNTEK Technology Co., Ltd.</strong>
  </p>

  <p>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Commercial_Utility-172A88?style=for-the-badge" alt="License"></a>
    <a href="https://github.com/SUNTEK-Official/suntek-rk-flash-studio/releases"><img src="https://img.shields.io/github/v/release/SUNTEK-Official/suntek-rk-flash-studio?style=for-the-badge&color=0D9488&label=Release" alt="Latest Release"></a>
    <img src="https://img.shields.io/badge/macOS-12.0%2B_Universal_2_(Notarized)-2563EB?style=for-the-badge" alt="macOS Universal 2">
    <img src="https://img.shields.io/badge/Windows-10_%2F_11_(Included_in_Release)-0078D4?style=for-the-badge" alt="Windows Included in Release">
    <img src="https://img.shields.io/badge/Languages-14_Languages-18339F?style=for-the-badge" alt="14 Supported Languages">
    <a href="mailto:support@suntekai.com"><img src="https://img.shields.io/badge/Support-support%40suntekai.com-0B1437?style=for-the-badge" alt="Support"></a>
  </p>

  <p>
    <a href="#overview--guided-workflow">Overview</a> &nbsp;&bull;&nbsp;
    <a href="#key-features">Features</a> &nbsp;&bull;&nbsp;
    <a href="#official-downloads--sha-256-verification">Downloads</a> &nbsp;&bull;&nbsp;
    <a href="#quick-start-guide">Quick Start</a> &nbsp;&bull;&nbsp;
    <a href="./docs/SUNTEK-Rockchip-Windows-Firmware-Upgrade-SOP-EN.pdf">Windows Guide (PDF)</a> &nbsp;&bull;&nbsp;
    <a href="#troubleshooting--faq">FAQ</a> &nbsp;&bull;&nbsp;
    <a href="#support">Support</a>
  </p>

  <img src="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/banner-product-family.webp" alt="SUNTEK Rockchip Commercial Terminals" width="100%">
</div>

> [!IMPORTANT]
> **Both macOS and Windows Tools Are Bundled in Every Release**: Each [**GitHub Release**](https://github.com/SUNTEK-Official/suntek-rk-flash-studio/releases/latest) distributes **both** the Developer-ID signed &amp; Apple-Notarized macOS Universal 2 installer (`.dmg`) **and** the Windows Rockchip driver &amp; flashing bundle (`.zip`), verified together in `SHA256SUMS.txt`.

---

## Overview & Guided Workflow

**SUNTEK RK Flash Studio** is the official macOS desktop workstation for upgrading, backing up, diagnosing, and servicing **SUNTEK Rockchip commercial terminals** over USB and LAN ADB, paired with the official Windows Rockchip `DriverAssistant` &amp; `RKDevTool` package for Windows workstations. Designed for field engineers, distributors, service centers, and first-time operators, the macOS edition packages Rockchip `Upgrade Tool v2.13` and Android `adb` inside a signed &amp; Apple-notarized native macOS `.app` bundle with zero Homebrew, Python, or kernel driver setup required.

```mermaid
flowchart LR
    S1["1. Drop Firmware & Optional MD5"] --> S2["2. Connect USB (Auto Loader / MaskROM)"]
    S2 --> S3["3. Preview Plan & Protected Flash"]
    S3 --> S4["4. Post-Flash 5-Item ADB Acceptance"]
    S4 --> S5["5. Device Manager & Diagnostics"]
```

> [!NOTE]
> Application source code and proprietary servicing tools are the intellectual property of **SUNTEK Technology Co., Ltd.** This public repository hosts official documentation and SHA-256 verified macOS `.dmg` and Windows `.zip` packages distributed exclusively via [**GitHub Releases**](https://github.com/SUNTEK-Official/suntek-rk-flash-studio/releases).

---

## Key Features

- **Native Universal 2 macOS Application**: Supports both **Apple Silicon** and **Intel** (`x86_64`) Macs running **macOS 12.0 (Monterey)** or newer, signed with an Apple Developer ID certificate in a compact **15.1 MiB** `.dmg`.
- **Zero-Install Self-Contained Runtime**: Native Rockchip `Upgrade Tool v2.13` and Android Platform-Tools `adb` are embedded inside the application bundle — no kernel drivers, Python runtime, or Homebrew packages required.
- **14 Built-in Languages (Auto-Detect & Live Switching)**: Automatically matches the macOS system language or switches live from the sidebar globe menu or **Settings** (`Cmd + ,`) across **14 languages**:
  - `English` (`en`), `Simplified Chinese` (`zh-Hans`), `Traditional Chinese` (`zh-Hant`), `Spanish` (`es`), `French` (`fr`), `German` (`de`), `Russian` (`ru`), `Portuguese` (`pt`), `Italian` (`it`), `Romanian` (`ro`), `Turkish` (`tr`), `Polish` (`pl`), `Dutch` (`nl`), and `Indonesian` (`id`).
- **Beginner-Friendly Onboarding & Dual-Scenario Connection Guide**:
  - Built-in 3-step first-run onboarding walkthrough (always re-openable from **Quick-Start Guide**).
  - Dual-scenario USB guide: **Scenario A (Normal Boot)** switches booted Rockchip ADB devices to Loader with one click; **Scenario B (Brick / No Boot)** walks through button-triggered **MaskROM** entry with an interactive **10-Second Countdown Timer**.
- **Strict Hardware & Firmware Safety Guards**:
  - Parses `update.img` (`RKFW` / `RKAF`), `parameter.txt`, sparse images, and embedded Loader versions offline; alerts on **SoC chip mismatch** and supports optional streaming **MD5 verification** (file or pasted hex).
  - Supports read-only **Dry-Run** plan preview and pre-flash USB conflict detection (`Android Studio`, `Parallels Desktop`, `VMware`, `VirtualBox`, `hdc`, `scrcpy`, stale `upgrade_tool`), plus **USB 1.1 Full-Speed** cable/hub warnings.
  - Protects factory calibration/boot partitions (`security`, `vendor_storage`, `private`, `idblock`) and enforces a `< 0x2000` IDBlock LBA guard in Daily Mode, isolating full erase (`ef`), raw LBA access, and low-level Loader operations inside a session-locked **Danger Zone**.
- **Partition Manager, Batch Profiles & Firmware Unpacker**: Read live GPT partition tables, back up (`rl`) or selectively flash partitions, save/load **JSON batch profiles**, and extract partitions from `update.img` offline.
- **Built-in ADB Device Manager & 5-Item Boot Acceptance**:
  - Manage apps (`.apk` drag-and-drop install, uninstall, clear data), browse/transfer device files, capture screenshots/logcat, and discover wireless ADB devices automatically via **macOS Bonjour (`dnssd`) & LAN scan**.
  - Run non-destructive RockUSB/ADB hardware diagnostics and **5-Item Post-Flash Boot Acceptance** with auto-saved Markdown + JSON reports (serial numbers automatically masked).

---

## Highlights in v1.2.5

- **Reliable RK3576 MaskROM Flashing on macOS**: Eliminates USB re-enumeration timing failures in MaskROM mode by detecting active RAM MiniLoader sessions, assembling SHA-256-verified `RKNS` IDBlocks, and flashing GPT, primary/backup IDBlocks, and all firmware partitions cleanly without double-sending Boot.
- **Native Android Sparse Partition Support**: Automatically detects Android sparse images (`0xED26FF3A`, such as `super.img`) and passes partition sector counts during single-partition, batch, and raw LBA flashing.
- **Guarded Erase-and-Flash Workflow**: Adds an opt-in **Erase Full Flash Before Upgrading (`ef`)** option with mandatory `ERASE-FLASH` confirmation, auto-recovery from MaskROM re-enumeration races, and automatic reset back to off after completion.
- **Clearer Error Diagnostics & Flash-Mode Status**: Surfaces actionable diagnostics for MaskROM USB re-enumeration interruptions and sparse partition sizing, and clarifies the top-bar ADB selector while in MaskROM / Loader mode across all 14 languages.
- **Apple Notarization & Unified Windows Bundle**: Every GitHub Release ships Apple-Notarized **SUNTEK RK Flash Studio** (`1.2.5`) alongside `SUNTEK-RK-Flash-Tools-Drivers-Windows.zip` and `SHA256SUMS.txt`.

---

## Official Downloads & SHA-256 Verification

<table>
  <tr>
    <td align="center" width="32%">
      <a href="https://www.suntekai.com">
        <img src="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/banner-product-family.webp" alt="SUNTEK Rockchip Commercial Terminals" width="240">
      </a>
    </td>
    <td>
      <h3>SUNTEK RK Flash Studio v1.2.5 (macOS &amp; Windows)</h3>
      <p>Download both platform packages and the unified checksum manifest directly from the <a href="https://github.com/SUNTEK-Official/suntek-rk-flash-studio/releases/latest"><b>Latest GitHub Release</b></a>.</p>
      <table>
        <thead>
          <tr>
            <th>Asset Filename</th>
            <th>Platform</th>
            <th>Contents</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><code>SUNTEK-RK-Flash-Studio-1.2.5.dmg</code></td>
            <td>macOS 12.0+ (Apple Silicon &amp; Intel)</td>
            <td>Signed &amp; Apple-Notarized <b>SUNTEK RK Flash Studio.app</b></td>
          </tr>
          <tr>
            <td><code>SUNTEK-RK-Flash-Tools-Drivers-Windows.zip</code></td>
            <td>Windows 10 / 11 (x64 &amp; x86)</td>
            <td>Step 1: DriverAssistant v5.13 &amp; Step 2: RKDevTool v3.28 (English)</td>
          </tr>
          <tr>
            <td><code>SUNTEK-Rockchip-Windows-Firmware-Upgrade-SOP-EN.pdf</code></td>
            <td>Windows 10 / 11</td>
            <td>Illustrated Windows Firmware Upgrade SOP (<a href="./docs/SUNTEK-Rockchip-Windows-Firmware-Upgrade-SOP-EN.pdf">PDF</a>)</td>
          </tr>
          <tr>
            <td><code>SHA256SUMS.txt</code></td>
            <td>macOS &amp; Windows</td>
            <td>Unified SHA-256 checksum manifest for all release files</td>
          </tr>
        </tbody>
      </table>
    </td>
  </tr>
</table>

Always verify downloaded package checksums against `SHA256SUMS.txt` before installation:

```bash
# macOS Terminal
shasum -a 256 -c SHA256SUMS.txt
```

```powershell
# Windows PowerShell
Get-FileHash .\SUNTEK-RK-Flash-Tools-Drivers-Windows.zip -Algorithm SHA256
```

### macOS Installation

1. Double-click `SUNTEK-RK-Flash-Studio-1.2.5.dmg` to mount the disk image.
2. Drag **SUNTEK RK Flash Studio.app** into your **Applications** folder.
3. Launch **SUNTEK RK Flash Studio** from **Applications** (the interface automatically matches your macOS system language, or switch anytime via the sidebar globe menu).

### Windows Installation &amp; Step-by-Step Guide

> For the complete illustrated procedure (ADB soft-switch vs. hardware Bootkey entry, firmware metadata checks, progress log milestones, and brick recovery), download the **[Windows Firmware Upgrade Guide (PDF)](./docs/SUNTEK-Rockchip-Windows-Firmware-Upgrade-SOP-EN.pdf)**.

1. Download `SUNTEK-RK-Flash-Tools-Drivers-Windows.zip`, verify its SHA-256 hash, and extract it to a local folder.
2. Extract `Step 1 - DriverAssistant_v5.13.zip` and run `DriverInstall.exe` as Administrator (**Install Driver**; click **Uninstall Driver** first when upgrading older drivers).
3. Extract `Step 2 - RKDevTool_v3.28_English.zip`, run `RKDevTool.exe`, switch to **Upgrade Firmware**, enter **Loader** mode (via ADB `Switch` or hardware Bootkey), load the extracted `.img` file, and click **Upgrade**.

---

## Quick Start Guide

1. **Step 1 — Drop Firmware**: Drag your official Rockchip `update.img` package onto the **Firmware Upgrade** drop zone. Check the detected SoC chip ID and optionally verify the package MD5.
2. **Step 2 — Connect Terminal (Choose A or B)**:
   - **Device Boots Normally**: Connect via USB, allow USB Debugging on screen if prompted, keep **Auto-Switch ADB to Loader** enabled (or click **To Loader** in the top bar).
   - **Device Cannot Boot**: Unplug USB and power off completely, hold the **Recovery / MaskROM** button, plug in USB + power for 3–5 seconds (or follow the built-in **MaskROM 10s** countdown guide).
3. **Step 3 — Preview & Start Flashing**: Optionally click **Dry-Run Preview** to inspect the plan, then click **Start Firmware Upgrade** and wait for `100%` completion (do not unplug USB or sleep your Mac).
4. **Step 4 — Post-Flash 5-Item Acceptance**: Once the terminal reboots into Android with ADB connected, click **ADB Post-Check** to run the 5-point boot verification and save an acceptance report.
5. **Step 5 — Manage Devices**: Use the **Device Manager** tab over USB or LAN to install `.apk` packages, transfer files, capture screenshots, or collect logcat diagnostics.

---

## Troubleshooting & FAQ

<details>
<summary><b>The Mac does not detect the terminal when connected directly to a USB-C port</b></summary>
<p>On Apple Silicon Macs, some Rockchip MaskROM/Loader USB PHY handshakes require a <b>USB-C to USB-A hub + USB-A-to-C data cable</b> rather than a direct C-to-C cable. Also close any USB-polling apps listed under <b>Env &amp; History</b> (such as <code>Parallels Desktop</code>, <code>Android Studio</code>, or <code>hdc</code>).</p>
</details>

<details>
<summary><b>The device shows as Booted ADB in the top bar, but flashing says no RockUSB device found</b></summary>
<p>Flashing requires <b>Loader</b> or <b>MaskROM</b> mode. Keep <b>Auto-Switch ADB to Loader</b> checked or click <b>To Loader</b> in the top bar to reboot the connected ADB terminal into RockUSB Loader mode (~5–10 seconds).</p>
</details>

<details>
<summary><b>Wireless LAN ADB discovery returns "No route to host"</b></summary>
<p>Open macOS <b>System Settings &rarr; Privacy &amp; Security &rarr; Local Network</b>, enable <b>SUNTEK RK Flash Studio</b>, then click <b>Restart ADB Server</b> in the error banner so the ADB daemon inherits Local Network permission.</p>
</details>

<details>
<summary><b>macOS asks to confirm opening an app downloaded from the Internet</b></summary>
<p>Always verify the <code>.dmg</code> with <code>shasum -a 256 -c SHA256SUMS.txt</code>. The application and <code>.dmg</code> are Developer-ID signed, Apple-notarized, and stapled; copy <b>SUNTEK RK Flash Studio.app</b> to <b>Applications</b> and confirm <b>Open</b> on first launch.</p>
</details>

---

## Support

- **Technical Support & Service**: [support@suntekai.com](mailto:support@suntekai.com)
- **Official Website**: [www.suntekai.com](https://www.suntekai.com)

---

<div align="center">
  <img src="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/banner-about-factory.webp" alt="SUNTEK Smart Manufacturing Facility" width="100%">
  <br><br>
  <strong>SUNTEK Technology Co., Ltd.</strong> &mdash; <em>Smart Commercial Terminal Hardware Manufacturer Since 2010</em><br>
  <sub>80+ Export Countries &middot; 5,000,000+ Terminals Shipped &middot; ISO 9001 / ISO 27001 / CE / RoHS</sub>
</div>
