<div align="center">
  <a href="https://www.suntekai.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-light.png">
      <img alt="SUNTEK Technology Co., Ltd." src="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-light.png" height="44">
    </picture>
  </a>

  <h1>SUNTEK RK Flash Studio for macOS</h1>

  <p>
    <strong>Official macOS Firmware Flashing &amp; Device Management Studio for SUNTEK Rockchip Commercial Terminals</strong> &middot; <em>Enjoy Smarter Service</em><br>
    Self-contained Universal 2 (<code>Apple Silicon</code> + <code>Intel</code>) desktop tool by <strong>SUNTEK Technology Co., Ltd.</strong>
  </p>

  <p>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Commercial_Utility-172A88?style=for-the-badge" alt="License"></a>
    <a href="https://github.com/SUNTEK-Official/suntek-rk-flash-studio/releases"><img src="https://img.shields.io/github/v/release/SUNTEK-Official/suntek-rk-flash-studio?style=for-the-badge&color=0D9488&label=Release" alt="Latest Release"></a>
    <img src="https://img.shields.io/badge/macOS-12.0%2B_Universal_2-2563EB?style=for-the-badge" alt="macOS Universal 2">
    <img src="https://img.shields.io/badge/Languages-14_Languages-18339F?style=for-the-badge" alt="14 Supported Languages">
    <a href="mailto:support@suntekai.com"><img src="https://img.shields.io/badge/Support-support%40suntekai.com-0B1437?style=for-the-badge" alt="Support"></a>
  </p>

  <p>
    <a href="#overview--guided-workflow">Overview</a> &nbsp;&bull;&nbsp;
    <a href="#key-features">Features</a> &nbsp;&bull;&nbsp;
    <a href="#official-downloads--sha-256-verification">Downloads</a> &nbsp;&bull;&nbsp;
    <a href="#quick-start-guide">Quick Start</a> &nbsp;&bull;&nbsp;
    <a href="#troubleshooting--faq">FAQ</a> &nbsp;&bull;&nbsp;
    <a href="#support">Support</a>
  </p>

  <img src="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/banner-product-family.webp" alt="SUNTEK Rockchip Commercial Terminals" width="100%">
</div>

---

## Overview & Guided Workflow

**SUNTEK RK Flash Studio** is the official macOS desktop workstation for upgrading, backing up, diagnosing, and servicing **SUNTEK Rockchip commercial terminals** over USB and LAN ADB. Designed for field engineers, distributors, service centers, and first-time operators, it packages Rockchip `Upgrade Tool v2.13` and Android `adb` inside a signed native macOS `.app` bundle with zero Homebrew, Python, or kernel driver setup required.

```mermaid
flowchart LR
    S1["1. Drop Firmware & Optional MD5"] --> S2["2. Connect USB (Auto Loader / MaskROM)"]
    S2 --> S3["3. Preview Plan & Protected Flash"]
    S3 --> S4["4. Post-Flash 5-Item ADB Acceptance"]
    S4 --> S5["5. Device Manager & Diagnostics"]
```

> [!NOTE]
> Application source code and proprietary servicing tools are the intellectual property of **SUNTEK Technology Co., Ltd.** This public repository hosts official documentation and SHA-256 verified signed macOS `.dmg` installers distributed exclusively via [**GitHub Releases**](https://github.com/SUNTEK-Official/suntek-rk-flash-studio/releases).

---

## Key Features

- **Native Universal 2 macOS Application**: Supports both **Apple Silicon** and **Intel** (`x86_64`) Macs running **macOS 12.0 (Monterey)** or newer, signed with an Apple Developer ID certificate in a compact **14.3 MiB** `.dmg`.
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

## Highlights in v1.1.0

- **Beginner Quick-Start & Dual Connection Cards**: Added a first-run 3-step quick-start modal and dual-scenario USB connection cards (**Normal Boot Auto-Loader** vs **Button MaskROM** with 10-second countdown timer).
- **MD5 Verifier & Read-Only Dry-Run**: Added optional streaming MD5 integrity verification and pre-flash Dry-Run summary before writing `update.img`.
- **5-Item Post-Flash Boot Acceptance & Reports**: Verifies Rockchip platform, Verified Boot / AVB, OS Build ID, Security Patch, and Storage Mount health over ADB and saves masked Markdown + JSON acceptance reports automatically.
- **ADB Device Manager & LAN Discovery**: Full APK management, visual file browser, screenshot/logcat tools, USB-to-Loader switching, and automatic macOS Bonjour wireless ADB discovery.
- **Apple Silicon USB Speed & MaskROM Guides**: Detects slow USB 1.1 negotiation, translates hardware errors (`Boot 471 DDR`, `Boot 472 USB`, `FlashInfo`, `IDBlock`), and protects sensitive partitions by default.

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
      <h3>SUNTEK RK Flash Studio v1.1.0 (macOS Universal 2)</h3>
      <p>Download the signed disk image and checksum manifest directly from the <a href="https://github.com/SUNTEK-Official/suntek-rk-flash-studio/releases/latest"><b>Latest GitHub Release</b></a>.</p>
      <ul>
        <li><code>SUNTEK-RK-Flash-Studio-1.1.0.dmg</code> &mdash; Signed macOS 12.0+ Universal 2 installer (Apple Silicon + Intel)</li>
        <li><code>SHA256SUMS.txt</code> &mdash; Official SHA-256 verification digest</li>
      </ul>
    </td>
  </tr>
</table>

Always verify the downloaded `.dmg` checksum in macOS Terminal before installation:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

### Installation

1. Double-click `SUNTEK-RK-Flash-Studio-1.1.0.dmg` to mount the disk image.
2. Drag **SUNTEK RK Flash Studio.app** into your **Applications** folder.
3. Launch **SUNTEK RK Flash Studio** from **Applications** (the UI automatically matches your macOS system language, or switch anytime via the sidebar globe menu).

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
<summary><b>macOS warns about opening an app downloaded from the Internet</b></summary>
<p>Always verify the <code>.dmg</code> with <code>shasum -a 256 -c SHA256SUMS.txt</code>. The application is Developer-ID signed; if macOS prompts on first launch from Downloads, copy it to <b>Applications</b> first and open it via Control-click &rarr; <b>Open</b>.</p>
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
