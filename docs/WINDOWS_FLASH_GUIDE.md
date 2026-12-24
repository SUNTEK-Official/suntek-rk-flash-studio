# SUNTEK Rockchip Terminal Windows Firmware Upgrade Guide (SOP)

> **Target Devices**: SUNTEK Rockchip Commercial Terminals (e.g., RK3576 / FA10 series)
> **Host OS**: Windows 10 / Windows 11 (`x64` / `x86`; Windows ARM64 is not supported by `rockusb.sys`)
> **Official Package**: `SUNTEK-RK-Flash-Tools-Drivers-Windows.zip` from [GitHub Releases](https://github.com/SUNTEK-Official/suntek-rk-flash-studio/releases/latest) (bundles `DriverAssistant v5.13` and `RKDevTool v3.28 English`)
> **Printable PDF**: [SUNTEK-Rockchip-Windows-Firmware-Upgrade-SOP-EN.pdf](./SUNTEK-Rockchip-Windows-Firmware-Upgrade-SOP-EN.pdf)

---

## 1. Prerequisites

1. **Download & Verify the Official Tool Bundle**
   - Download `SUNTEK-RK-Flash-Tools-Drivers-Windows.zip` and `SHA256SUMS.txt` from the latest [GitHub Release](https://github.com/SUNTEK-Official/suntek-rk-flash-studio/releases/latest).
   - Verify the SHA-256 digest in PowerShell and extract the archive to a **local disk folder** (avoid network shares `\\` or deeply nested non-ASCII paths):
     ```powershell
     Get-FileHash .\SUNTEK-RK-Flash-Tools-Drivers-Windows.zip -Algorithm SHA256
     ```
2. **Prepare the Firmware Image**
   - Extract the target firmware archive locally to obtain the full Rockchip upgrade image (`*.img`, e.g., `SUNTEK_RK3576_update.img`).
   - Confirm that the firmware target SoC (e.g., `RK3576`) matches the terminal being serviced.
3. **Cable & Workstation Checklist**
   - Use a reliable **USB data cable** (USB-A to USB-A / OTG cable) connected directly to a rear motherboard USB-A port on the PC.
   - Close any applications that may intercept USB devices (VMware / VirtualBox USB passthrough, `Android Studio`, `hdc`, or other Rockchip flashing utilities).
   - Connect **only one** target terminal at a time during flashing.

---

## 2. Step 1 — Install Official Rockchip USB Driver (First-Time Setup)

1. Extract `Step 1 - DriverAssistant_v5.13.zip`.
2. Right-click **`DriverInstall.exe`** and select **Run as administrator**.
3. Click **Install Driver** and wait for the confirmation dialog.
   - If an older Rockchip driver was previously installed, click **Uninstall Driver** first, then click **Install Driver**.

> [!WARNING]
> Always keep the official WHQL-signed `rockusb.sys` driver. **Do not replace it with WinUSB via Zadig**, or `RKDevTool` will fail to detect the terminal.

---

## 3. Step 2 — Launch RKDevTool & Enter Loader Mode

1. Extract `Step 2 - RKDevTool_v3.28_English.zip` and launch **`RKDevTool.exe`**.

   ![Launch RKDevTool.exe](./images/01-rkdevtool-folder.jpg)

2. Switch to the **`Upgrade Firmware`** tab at the top of the window.
3. Put the terminal into **Loader** mode using **Option A** or **Option B** depending on device state:

### Option A: Terminal Boots Normally (ADB Software Switch — Recommended)

1. On the terminal, open **Settings → About device**, scroll to the bottom, and tap **Build number** 7 times until Developer Mode is enabled.
2. Go back, open **Settings → System → Developer options**, and enable **USB debugging**.
3. Connect the PC to the terminal's **OTG port** using the USB data cable. If the terminal displays an **"Allow USB debugging?"** prompt, check *Always allow* and tap **Allow**.
4. Confirm that the bottom status bar in `RKDevTool` displays **`Found One ADB Device`**, then click **`Switch`**.
5. Verify that the right-hand log outputs `Switch Rockusb Start` → `Switch Rockusb Success` and the bottom status bar changes to **`Found One LOADER Device`**.

   ![Confirm Found One LOADER Device](./images/02-loader-device-ready.jpg)

### Option B: Terminal Cannot Boot or USB Debugging Is Off (Hardware Bootkey Entry)

1. **Power off** the terminal completely and connect the USB data cable between the PC and the terminal's **OTG port**.
2. **Press and hold** the terminal's **Bootkey / Recovery button** (e.g., the white Bootkey button on the external harness for FA10).
3. While holding the button, **power on** the terminal.
4. Watch the bottom status bar of `RKDevTool` and **release the button only after** it displays **`Found One LOADER Device`** (or **`Found One MASKROM Device`**).

---

## 4. Step 3 — Load Firmware & Start Full Upgrade

1. On the **`Upgrade Firmware`** tab, click **`Firmware`** and select the extracted target firmware `.img` file.

   ![Click Firmware to select image](./images/03-click-firmware-btn.jpg)

2. Wait a few seconds for header inspection to complete, and verify the parsed metadata matches your target device:
   - **`Fw Ver`**: Target firmware version (e.g., `14.0.00`)
   - **`Loader Ver`**: Embedded loader version (e.g., `1.100`)
   - **`Chip Info`**: Target SoC (e.g., `RK3576`)
   - **`Firmware`**: Selected `.img` path

   ![Verify metadata and click Upgrade](./images/04-firmware-loaded-upgrade.jpg)

3. Click **`Upgrade`** to begin flashing. The right-hand log pane will progress through the following stages in order:
   ```text
   Test Device Start       -> Test Device Success
   Check Chip Start        -> Check Chip Success
   Get FlashInfo Start     -> Get FlashInfo Success
   Prepare IDB Start       -> Prepare IDB Success
   Download IDB Start      -> Download IDB Success
   Download Firmware Start -> Download Firmware(4%)... -> Download Firmware(100%)...
   Download Firmware Success
   ```

   ![Flashing in progress](./images/05-flashing-progress.jpg)

> [!CAUTION]
> **Do not unplug the USB cable, disconnect power, or let the PC enter sleep/hibernation** while flashing is in progress. Interrupting a write operation can leave partitions corrupted.

---

## 5. Step 4 — Automatic Reboot & Verification

1. Once the log pane displays **`Download Firmware Success`**, the upgrade is complete and the terminal will reboot automatically.
   - The bottom status bar changing to **`No Devices Found`** during reboot is expected.

   ![Flash completed successfully](./images/06-flash-success.jpg)

2. First boot after a full upgrade typically takes **1–3 minutes**. Wait until the Android home screen loads before disconnecting cables.
3. On the terminal, open **Settings → About device → Build number** and verify that the firmware version matches the target release.

---

## 6. Recovery & Troubleshooting

### Recovery After Interrupted / Failed Upgrade

If flashing fails, hangs, or the device cannot boot after an interrupted upgrade, recover via hardware force-entry:

1. **Disconnect power** completely from the terminal.
2. **Press and hold** the **Bootkey / Recovery button** (e.g., the white Bootkey button on the external harness) and **reconnect power**.
3. Wait until `RKDevTool` displays **`Found One LOADER Device`** or **`Found One MASKROM Device`**, then release the button.
4. Repeat **Step 3** (re-select the `.img` file and click **`Upgrade`**).

### Common Issues

| Symptom | Likely Cause | Resolution |
| :--- | :--- | :--- |
| Status stays `No Devices Found` | Driver missing / Code 28, wrong USB port, charge-only cable, or VM USB capture | 1. Re-run `DriverInstall.exe` (`DriverAssistant v5.13`) as Administrator;<br>2. Open **Device Manager** and confirm `Rockusb Device` appears without a yellow warning icon;<br>3. Verify the cable is plugged into the terminal's **OTG port** and try a shorter data cable on a rear PC USB-A port;<br>4. Close VMware / VirtualBox USB passthrough. |
| Shows `Found One ADB Device`, but `Switch` fails or hangs | USB Debugging RSA prompt not accepted on screen, or another `adb` process holds the device | Accept the **"Allow USB debugging?"** dialog on the terminal, or switch directly to **Option B (Hardware Bootkey Entry)**. |
| `Firmware` button fails to parse image | Compressed archive (`.zip`/`.7z`) selected instead of `.img`, corrupted file, or network path | Extract the `.img` file first, verify its MD5/SHA-256 checksum, and move it to a short local disk path (e.g., `D:\Firmware\`). |
| `Check Chip Fail` | Firmware SoC does not match the connected hardware | Stop immediately and verify you have downloaded the official firmware package built for the terminal's exact SoC. |

---

**Technical Support**: [support@suntekai.com](mailto:support@suntekai.com) · [www.suntekai.com](https://www.suntekai.com)
