# Redmi Note 9 Pro Max

**India · M2003J6B1I · `excalibur` · `miatoll` · ARM64 **

Unlock the bootloader, keep MIUI and add Magisk, or replace MIUI with one of four custom ROMs. Each download folder contains a `DOWNLOADS.txt` with source links and filenames. The examples use releases listed on **28 December 2026**.

> [!WARNING]
> **Unlocking and clean installation erase internal storage.** Make an off-phone backup and open a few files from it first. Keep your Xiaomi and Google sign-in details and two-factor recovery codes available. Never relock while a custom ROM, custom recovery or modified boot image is installed.

## Choose a route

Start with [Windows setup](#windows-setup), [device checks](#device-checks) and [unlocking](#unlock-the-bootloader). Then follow **one** row. You can install a custom ROM without rooting MIUI.

| Goal | Procedure | Google apps |
|---|---|---|
| Keep MIUI 14 and grant root selectively | [Root stock MIUI](#root-stock-miui) | Keep the stock apps |
| Install LineageOS 22.2 · Android 15 | [LineageOS](#lineageos-222) | Optional MindTheGapps 15 ARM64 |
| Install crDroid 13.2 · Android 17 | [crDroid](#crdroid-132) | Optional crDroid NikGApps 17 ARM64 |
| Install PixelOS 17.2 · Android 17 | [PixelOS](#pixelos-172) | Included |
| Install Project Infinity X 4.3 · Android 17 | [Infinity X](#project-infinity-x-43) | Choose GAPPS or VANILLA |
| Return to the India factory system | [Restore stock MIUI](#restore-stock-miui) | Stock apps |

[Downloads](#download-map) · [Checksums](#verify-downloads) · [OrangeFox](#orangefox-recovery) · [NetHunter](#kali-nethunter) · [Troubleshooting](#troubleshooting) · [GitHub files](#publishing-on-github)

## Download map

Download only the tools and packages needed for your route. Save them under `D:\Redmi Note 9 Pro Max` using the paths below. **Keep ROM and GApps ZIPs compressed.** Extract Platform Tools and Mi Unlock separately. Open the stock TGZ only as described in the MIUI sections.

| Destination | Files or download page |
|---|---|
| `Tools\` | [Google Platform Tools for Windows](https://dl.google.com/android/repository/platform-tools-latest-windows.zip) · [Mi Unlock](https://en.miui.com/unlock/download_en.html) · [Xiaomi USB driver guidance](https://developer.android.com/studio/run/oem-usb) · [7-Zip](https://www.7-zip.org/) |
| `Stock ROMs\` | [India Fastboot TGZ](https://bigota.d.miui.com/V14.0.2.0.SJXINXM/excalibur_in_global_images_V14.0.2.0.SJXINXM_20230410.0000.00_12.0_in_b0c86ab0b5.tgz) · [Build details](https://xmfirmwareupdater.com/miui/excalibur/stable/V14.0.2.0.SJXINXM/) · [All excalibur releases](https://xmfirmwareupdater.com/miui/excalibur/) |
| `Root\` | [Magisk APK from release assets](https://github.com/topjohnwu/Magisk/releases/latest) · [Magisk instructions](https://topjohnwu.github.io/Magisk/install.html) |
| `Custom ROMs\lineage-22.2\` | [LineageOS ROM and recovery](https://download.lineageos.org/devices/miatoll/builds) · [Variant 5](https://wiki.lineageos.org/devices/miatoll/variant5/) |
| `Custom ROMs\crDroid\` | [ROM ZIP](https://sourceforge.net/projects/crdroid/files/miatoll/13.x/crDroidAndroid-17.0-20261224-miatoll-v13.2.zip/download) · [Recovery IMG](https://sourceforge.net/projects/crdroid/files/miatoll/13.x/recovery/20261224-recovery.img/download) · [Device page](https://crdroid.net/miatoll/13) |
| `Custom ROMs\pixelos\` | [ROM ZIP](https://sourceforge.net/projects/pixelos-releases/files/seventeen/miatoll/PixelOS_miatoll-17.2-20261225-1308.zip/download) · [Recovery IMG](https://sourceforge.net/projects/pixelos-releases/files/seventeen/miatoll/recovery/recovery-miatoll_20261225_1308.img/download) · [Device page](https://pixelos.net/download/miatoll) |
| `Custom ROMs\projectinfinity-x\` | [GAPPS ZIP](https://sourceforge.net/projects/infinity-x/files/miatoll/17/gapps/Project_Infinity-X-4.3-miatoll-19.12.2026-GAPPS-OFFICIAL.zip/download) **or** [VANILLA ZIP](https://sourceforge.net/projects/infinity-x/files/miatoll/17/vanilla/Project_Infinity-X-4.3-miatoll-19.12.2026-VANILLA-OFFICIAL.zip/download) · [Device page](https://projectinfinity-x.com/downloads/miatoll) |
| `Custom ROMs\Gapps\` | [MindTheGapps 15 ARM64](https://github.com/MindTheGapps/15.0.0-arm64/releases/latest) · [crDroid standard 17](https://sourceforge.net/projects/crdroid/files/gapps/NikGapps-crdroid-official-arm64-17-20261126.zip/download) · [crDroid full 17](https://sourceforge.net/projects/crdroid/files/gapps/NikGapps-crdroid-full-official-arm64-17-20261126.zip/download) · [NikGApps catalogue](https://nikgapps.com/downloads) |
| `Custom ROMs\OrangeFox-recovery\` | [OrangeFox releases](https://orangefox.download/device/miatoll) · [Check compatibility first](#orangefox-recovery) |
| `Kali NetHunter\` | [Kali mobile catalogue](https://www.kali.org/get-kali/#kali-mobile) · [Edition overview](https://www.kali.org/docs/nethunter/) |

On SourceForge check the **actual filename**. A prominent project-wide download button can point to a different phone. If a release has expired, use the device page to find a new matched pair and read its current installation notes. Adjust every affected filename and checksum.

## Windows setup

### 1. Install ADB, Fastboot and USB drivers

1. Open the `Tools` folder included in this repository.
2. Run the **Minimal ADB and Fastboot** installer (`.exe`).
3. Complete the installation using the default installation location.
4. Install the provided USB drivers, if an installer is available.
5. In File Explorer, enable **View → Show → File name extensions**.
6. Restart Windows if required.

### 2. Configure ADB and Fastboot

Open **Command Prompt (CMD)** and run:

```bat
cd /d "D:\Redmi Note 9 Pro Max"
set "PATH=C:\Program Files (x86)\Minimal ADB and Fastboot;%PATH%"
where adb
where fastboot
adb version
fastboot --version
```

> **Note:** If the project or Minimal ADB and Fastboot is installed in a different location, modify the paths accordingly. Run the above commands in every new CMD window.

### 3. Connect the device in normal mode (ADB)

1. Open **Settings → About phone** on your Redmi Note 9 Pro Max.
2. Tap **MIUI version** seven times to enable Developer options.
3. Navigate to **Settings → Additional settings → Developer options**.
4. Enable **USB debugging**.
5. Connect the phone to the computer using a USB data cable.
6. Accept the **Allow USB debugging** prompt on the phone.
7. Run:

```bat
adb devices
```

Expected output:

```text
List of devices attached
XXXXXXXX    device
```

If the device shows as `unauthorized`, unlock the phone and accept the USB debugging authorization prompt.

### 4. Connect the device in Fastboot mode

Enter Fastboot mode using either of the following methods:

**Method 1 — Using ADB:**

```bat
adb reboot bootloader
```

**Method 2 — Using hardware buttons:**

1. Power off the phone.
2. Press and hold **Volume Down + Power** simultaneously.
3. Release the buttons when the FASTBOOT screen appears.
4. Connect the phone to the computer.

Verify the connection:

```bat
fastboot devices
```

Expected output:

```text
XXXXXXXX    fastboot
```

### 5. Fix ADB or Fastboot device detection issues

If the device is not detected in normal mode or Fastboot mode, manually install the USB driver using Windows Device Manager.

1. Connect the phone to the computer in the mode that is not being detected.
2. Press `Win + X` and select **Device Manager**.
3. Look for the connected device under:
   - Other devices
   - Android Device
   - Portable Devices
   - Universal Serial Bus devices
   - Unknown device
4. Right-click the relevant device, especially if it displays a yellow warning icon.
5. Select **Update driver**.
6. Select **Browse my computer for drivers**.
7. Click **Browse**.
8. Navigate to the USB driver folder provided inside the repository's `Tools` folder.
9. Enable **Include subfolders**.
10. Click **Next** and allow Windows to install the compatible driver.
11. Disconnect and reconnect the phone.

If the automatic driver selection fails:

1. Right-click the device again and select **Update driver**.
2. Select **Browse my computer for drivers**.
3. Select **Let me pick from a list of available drivers on my computer**.
4. Click **Have Disk**.
5. Browse to the appropriate USB driver `.inf` file inside the provided driver folder.
6. Select the compatible driver interface:
   - **Android ADB Interface** — Normal mode.
   - **Android Composite ADB Interface** — Normal mode with USB debugging.
   - **Android Bootloader Interface** — Fastboot mode.
7. Complete the installation.

> **Important:** ADB mode and Fastboot mode may require separate driver installations. Repeat the driver installation process in both modes if necessary. Only install trusted and compatible drivers.

### 6. Verify the connection again

For normal mode:

```bat
adb kill-server
adb start-server
adb devices
```

For Fastboot mode:

```bat
fastboot devices
```

If the device is still not detected:

- Try another USB data cable.
- Try another USB port, preferably a direct USB 2.0 port if available.
- Avoid USB hubs and adapters.
- Close Mi Flash, Mi Unlock and other applications that may interfere with the USB connection.
- Restart the computer and phone.
- Check whether the correct driver is installed in Device Manager.
- Consider using the latest [Android SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools) if the included Minimal ADB and Fastboot version causes compatibility issues.

> **WARNING:** Do not proceed with bootloader unlocking, rooting, recovery installation or ROM flashing until the device is successfully detected in the required mode.
The first result for each executable should be inside `Tools\platform-tools`. If Windows finds an old Minimal ADB or Mi Flash copy first, fix the path before continuing. The commands below are individual steps. Read the result of each command before running the next.

## Verify downloads

Use a trusted project page and compare the **entire** checksum for the exact filename. For example, check the PixelOS recovery like this.

```bat
certutil -hashfile "Custom ROMs\pixelos\recovery-miatoll_20261225_1308.img" SHA256
```
For LineageOS use the hashes on the selected build's download page. For files without a reference value here, check the publisher's release notes, signatures or file details. If a hash differs or the device or build is unclear, stop. Do not infer compatibility from size. Several different recovery images are exactly 128 MiB.

## Device checks

1. Confirm **Redmi Note 9 Pro Max India, M2003J6B1I** in About phone or on the original box. This guide does not cover the similarly named Redmi Note 9 Pro. Xiaomi stock packages use `excalibur`. The selected custom ROMs group compatible models under `miatoll`.
2. On MIUI, tap **Settings → About phone → MIUI version** seven times. Under **Additional settings → Developer options**, turn on **USB debugging**. On custom Android, tap **Build number** seven times and look under **System → Developer options**.
3. Unlock the screen, connect the phone and run `adb devices`. Approve this PC on the phone. Repeat until exactly one entry ends in `device`.

```bat
adb devices
adb shell getprop ro.product.device
adb shell getprop ro.build.version.incremental
adb shell getprop ro.build.version.release
adb shell getprop ro.boot.flash.locked
```

| Check | On the stock build used here |
|---|---|
| Product | `excalibur` |
| MIUI build | `V14.0.2.0.SJXINXM` |
| Android | `12` |
| Bootloader property | `1` usually means locked, `0` usually means unlocked. Confirm below. |

A custom ROM can report `miatoll` and a different Android version. Its Android version does not identify the installed Xiaomi firmware. The presence of a TGZ on the computer tells you nothing about the version running on the phone.

### Check Fastboot

Run this block from Android **before every new flashing session**. Wait for the Fastboot screen after the first command. If the phone is already in bootloader Fastboot, start at `fastboot devices`.

```bat
adb reboot bootloader
fastboot devices
fastboot getvar product
fastboot oem device-info
```

Expect one device and product `excalibur`. For a partition write, require an unlocked bootloader. Look for `Device unlocked: true` or confirm via MIUI's **Mi Unlock status** if the status command is unsupported. If the product differs or you cannot confirm the lock state, stop.

| Phone mode | How to enter it | How to recognise it |
|---|---|---|
| Bootloader Fastboot | Power off, then **Volume Down + Power** | `fastboot devices` shows a serial |
| Recovery | Power off, then **Volume Up + Power**. At the logo release Power and keep holding Volume Up | Check the recovery name before wiping |
| ADB sideload | Enter the recovery's sideload menu | `adb devices` shows `sideload` |

For a check only, run `fastboot reboot` to return to Android. Use `adb reboot bootloader` for these instructions. The similar `adb reboot fastboot` command can enter userspace fastbootd.

## Unlock the bootloader

**Already unlocked?** Skip this section. Unlocking allows partition changes. Root access is a separate choice.

1. Back up internal storage, messages and authenticator access. Confirm you can sign in to both accounts. Test calls, SMS, Wi-Fi and mobile data on stock MIUI before switching systems. For a clean ROM install, remove Google accounts through Settings after backing up.
2. Insert an active SIM. Sign in to the Xiaomi account that will be used on the PC. Enable **OEM unlocking** if available. In **Developer options → Mi Unlock status**, use **Add account and device** over mobile data and wait for confirmation.
3. Extract [Xiaomi Mi Unlock](https://en.miui.com/unlock/download_en.html) under `Tools`. Run `miflash_unlock.exe` and sign in with the **same Xiaomi account**. The [LineageOS instructions](https://lineageos.github.io/lineage_wiki/devices/miatoll/install/variant5/) also link [Mi Unlock 7.6.727.43](https://miuirom.xiaomi.com/rom/u1106245679/7.6.727.43/miflash_unlock_en_7.6.727.43.zip) if the older tool fails.
4. Enter bootloader Fastboot with **Volume Down + Power**. Connect the phone. In Mi Unlock, confirm **Unlock** only when ready to erase the device.
5. If Xiaomi gives a waiting period, follow the timer it actually shows. Keep the same account bound. There is no fixed seven-day guarantee.
6. After the reset, finish setup. Re-enable debugging and authorize the PC again. Repeat [Check Fastboot](#check-fastboot). Once unlocked, run `fastboot reboot` and finish the remaining preparation in Android.

See [Xiaomi's bootloader FAQ](https://www.mi.com/global/support/faq/details/KA-07238/). An unlocked or modified phone can lose access to some payment, work or streaming apps. Keep another way to access essential accounts.

## Root stock MIUI

This route keeps the installed system. If you plan to install a custom ROM, go directly to [Custom ROM preparation](#custom-rom-preparation).

### Get the original boot image

1. Read the installed MIUI build again. The following package is **only** for `V14.0.2.0.SJXINXM`. For any other version, use its exact [India Fastboot release](https://xmfirmwareupdater.com/miui/excalibur/). Stop if you cannot obtain a matching original.
2. On the [build page](https://xmfirmwareupdater.com/miui/excalibur/stable/V14.0.2.0.SJXINXM/), select **Download fastboot**. Save the TGZ in `Stock ROMs`. The incremental and recovery ZIPs are different packages.
3. Check the TGZ using the published MD5 for this release.

```bat
certutil -hashfile "Stock ROMs\excalibur_in_global_images_V14.0.2.0.SJXINXM_20230410.0000.00_12.0_in_b0c86ab0b5.tgz" MD5
```

Expected MD5 for this TGZ only — `b0c86ab0b581f32adcf491043d8f311c`.

4. Open the TGZ with 7-Zip, open the TAR inside, then locate `images\boot.img` under the firmware directory. Extract only `boot.img` into a fresh `Work\MIUI\` folder. Keep a separate untouched copy named with its build number. No Mi Flash run is needed for this step.
5. Get the official [Magisk APK](https://github.com/topjohnwu/Magisk/releases/latest) from **Assets**. Keep the versioned original and copy it to `Root\Magisk.apk`. Avoid using a previous `OG_boot.img` or `magisk_patched.img` unless its exact provenance is known. The procedure below creates a fresh patch.

### Patch on this phone

```bat
adb devices
adb install -r "Root\Magisk.apk"
adb push "Work\MIUI\boot.img" /sdcard/Download/MIUI-boot.img
```

If MIUI blocks installation over USB, copy the official APK to the phone and install it manually. Open Magisk. This procedure assumes **Ramdisk = Yes** and the verified MIUI `boot.img`. Stop if Magisk reports a different layout and check its [image selection guide](https://topjohnwu.github.io/Magisk/install.html).

1. On the Magisk card tap **Install → Patch firmware / image → Select from storage**. Some releases show **Select and Patch a File**.
2. Select `Download/MIUI-boot.img`. Leave **Recovery Mode** off. Start the patch and wait for success. Use this phone to make its own patch.
3. Find the **new** output name in Magisk's log. The following command helps distinguish it from older patches.

```bat
adb shell ls -lt /sdcard/Download/magisk_patched*
```

Replace `EXACT_FILENAME.img` with the complete new name. Keep the original file untouched.

```bat
adb pull "/sdcard/Download/EXACT_FILENAME.img" "Work\MIUI\patched.img"
dir "Work\MIUI\*.img"
```

### Write and test the patch

Make sure both files are nonempty. Run [Check Fastboot](#check-fastboot) and **stay in bootloader Fastboot**. Confirm the unlocked product and the build that supplied the image. Then write the boot partition only.

```bat
fastboot flash boot "Work\MIUI\patched.img"
```

Wait for successful sending and writing. If either fails, stop. After success run `fastboot reboot`. Open Magisk, finish any requested setup and let the phone restart if prompted. To test root, run the following and approve Shell access on the phone for this check.

```bat
adb shell su -c id
```

Look for `uid=0(root)`. Revoke the Shell grant in Magisk afterwards. No additional root checker or renamed Magisk ZIP is needed. After every system update, obtain the original image for the newly installed build before patching again.


## Custom ROM preparation

These are **clean installs** for switching systems. For a routine update on the same ROM, follow its updater instructions. Do not repeat a clean install just to update.

- [ ] Confirm the model, unlocked bootloader, working USB connection and backup. Remove Google accounts through Settings before a clean reset. Keep your credentials.
- [ ] Check the required Xiaomi firmware against the maintainer's instructions. LineageOS 22.2 for this model requires **`V14.0.2.0.SJXINXM`**. crDroid asks for the latest device firmware. If the firmware history is unknown, resolve it before wiping. See [LineageOS's firmware instructions](https://lineageos.github.io/lineage_wiki/devices/miatoll/fw_update/variant5/) and the [excalibur firmware listing](https://xmfirmwareupdater.com/firmware/excalibur/).
- [ ] Save the matching ROM, recovery and any optional GApps on your **PC**. Format Data removes files in the phone's Downloads folder. Keep the matching stock TGZ privately as a way back.
- [ ] Verify the filenames and checksums. Read the entire route once. If a new build changes the recovery, partitions or required firmware, follow its current instructions instead.
- [ ] Run [Check Fastboot](#check-fastboot) immediately before the selected recovery write. **Stay in Fastboot.** Only move to recovery once Fastboot reports a successful write.

| Chosen ROM | Recovery | When to format data for the clean install below |
|---|---|---|
| LineageOS | Lineage Recovery for the selected nightly | Before sideloading the ROM |
| crDroid | crDroid recovery from the same release | Before sideloading the ROM |
| PixelOS | Matching PixelOS recovery | After sideloading the ROM |
| Infinity X | Build confirmed by its maintainer | Follow its specific wipe list, then format after the ROM and any optional apps |

> [!IMPORTANT]
> A stock TGZ, a firmware-only package, a ROM ZIP, a boot image and a recovery image serve different purposes. Never sideload the stock TGZ or write a ZIP to a Fastboot partition. Do not reuse `recovery.img` across projects.

## LineageOS 22.2

**Android 15 · ARM64 · variant 5**  
[Device](https://wiki.lineageos.org/devices/miatoll/variant5/) · [Builds](https://download.lineageos.org/devices/miatoll/builds) · [Install guide](https://wiki.lineageos.org/devices/miatoll/install/variant5/) · [Guide mirror](https://lineageos.github.io/lineage_wiki/devices/miatoll/install/variant5/)

1. Under **28 December 2026** on the builds page, look for `lineage-22.2-20261228-nightly-miatoll-signed.zip` and `recovery.img`. Put both in `Custom ROMs\lineage-22.2\`. The nightly may rotate off the server. If so, use the ZIP and recovery from one available 22.2 date and change the ZIP name below. A different major version needs its own guide.
2. For Google services, download the phone ZIP from [MindTheGapps 15 ARM64](https://github.com/MindTheGapps/15.0.0-arm64/releases/latest) under **Assets**. Make a copy named `Custom ROMs\Gapps\lineage-15-arm64.zip`. For a Google-free installation skip this step and step 6.
3. Complete [Custom ROM preparation](#custom-rom-preparation). From Fastboot flash the Lineage recovery.

```bat
fastboot flash recovery "Custom ROMs\lineage-22.2\recovery.img"
```

After a successful write run `fastboot reboot recovery`. If unsupported, use **Volume Up + Power** to enter recovery directly. Confirm the **LineageOS** logo before proceeding.

4. **This erases internal storage.** Choose **Factory Reset → Format data / factory reset**. Confirm and wait for success. Return to the main menu.
5. Choose **Apply Update → Apply from ADB**. Check for `sideload`, then send the ZIP.

```bat
adb devices
adb -d sideload "Custom ROMs\lineage-22.2\lineage-22.2-20261228-nightly-miatoll-signed.zip"
```

Wait for the result on the phone. A signature error on the **ROM** means stop and get a verified official copy.

6. **Optional Google apps.** Before starting Android, choose **Apply Update → Apply from ADB** again. Send the verified add-on only.

```bat
adb -d sideload "Custom ROMs\Gapps\lineage-15-arm64.zip"
```

A third-party add-on can trigger a different signing-key warning. Check the exact package and the [LineageOS add-on instructions](https://lineageos.github.io/lineage_wiki/devices/miatoll/install/variant5/). Never treat a ROM signature failure as an add-on warning. The [Google apps guide](https://lineageos.github.io/lineage_wiki/gapps/) explains why installing after first boot can require another factory reset.

7. Select **Reboot system now** and complete the [first boot checks](#first-boot-checks).

## crDroid 13.2

**Android 17 · ARM64 · 24 December 2026**  
[Device](https://crdroid.net/miatoll/13) · [Installation](https://crdroid.net/miatoll/13/install) · [ROM archive](https://sourceforge.net/projects/crdroid/files/miatoll/13.x/) · [Recovery archive](https://sourceforge.net/projects/crdroid/files/miatoll/13.x/recovery/)

1. Place [`crDroidAndroid-17.0-20261224-miatoll-v13.2.zip`](https://sourceforge.net/projects/crdroid/files/miatoll/13.x/crDroidAndroid-17.0-20261224-miatoll-v13.2.zip/download) and [`20261224-recovery.img`](https://sourceforge.net/projects/crdroid/files/miatoll/13.x/recovery/20261224-recovery.img/download) in `Custom ROMs\crDroid\`. The commands preserve the date prefix. An older file called `crdroid.zip` could be a different build.
2. For Google apps, save [crDroid's standard Android 17 ARM64 ZIP](https://sourceforge.net/projects/crdroid/files/gapps/NikGapps-crdroid-official-arm64-17-20261126.zip/download) in `Custom ROMs\Gapps\`. The [full package](https://sourceforge.net/projects/crdroid/files/gapps/NikGapps-crdroid-full-official-arm64-17-20261126.zip/download) is an alternative only if supported and space permits. Use one package at most.
3. Complete [Custom ROM preparation](#custom-rom-preparation), then run this in Fastboot.

```bat
fastboot flash recovery "Custom ROMs\crDroid\20261224-recovery.img"
```

After a successful write, boot directly into recovery with **Volume Up + Power**. Confirm the **crDroid** logo. Letting stock MIUI boot in between can replace the new recovery.

4. **This erases internal storage.** Select **Factory Reset → Format data / factory reset**. Wait for completion, then select **Apply Update → Apply from ADB**.
5. Check for `sideload`, send the ROM, and wait for success on the phone.

```bat
adb devices
adb -d sideload "Custom ROMs\crDroid\crDroidAndroid-17.0-20261224-miatoll-v13.2.zip"
```

6. **Optional Google apps.** Before first boot, select **Apply Update → Apply from ADB** again. The example uses the standard package. Skip this step for a Google-free installation.

```bat
adb -d sideload "Custom ROMs\Gapps\NikGapps-crdroid-official-arm64-17-20261126.zip"
```

7. Once everything selected has installed successfully, choose **Reboot system now** and run the [first boot checks](#first-boot-checks).

## PixelOS 17.2

**Android 17 · 25 December 2026 · 13:08 build · Google apps included**  
[Device](https://pixelos.net/download/miatoll) · [Maintainer instructions](https://github.com/PixelOS-AOSP/official_devices/blob/seventeen/API/instructions/miatoll.md) · [Android 17 releases](https://sourceforge.net/projects/pixelos-releases/files/seventeen/miatoll/) · [Recovery files](https://sourceforge.net/projects/pixelos-releases/files/seventeen/miatoll/recovery/)

1. Save [`PixelOS_miatoll-17.2-20261225-1308.zip`](https://sourceforge.net/projects/pixelos-releases/files/seventeen/miatoll/PixelOS_miatoll-17.2-20261225-1308.zip/download) and [`recovery-miatoll_20261225_1308.img`](https://sourceforge.net/projects/pixelos-releases/files/seventeen/miatoll/recovery/recovery-miatoll_20261225_1308.img/download) in `Custom ROMs\pixelos\`. Check both [SHA-256 values](#verify-downloads). The separately listed [original boot image](https://sourceforge.net/projects/pixelos-releases/files/seventeen/miatoll/recovery/boot-miatoll_20261225_1308.img/download) is optional and has a different purpose.
2. Confirm the underlying Xiaomi firmware. This example assumes the required firmware is already installed. Some older links in the project instructions lead to an earlier Android directory. Use the recovery listed alongside this exact build.
3. Complete [Custom ROM preparation](#custom-rom-preparation). In Fastboot run the following.

```bat
fastboot flash recovery "Custom ROMs\pixelos\recovery-miatoll_20261225_1308.img"
```

After a successful write, run `fastboot reboot recovery`. Confirm the expected recovery. Follow the current maintainer screen labels if they differ. If you cannot identify the matching recovery, stop.

4. Enable sideload from **Advanced → Enable ADB Sideload**. On a recovery that labels this **Apply Update → Apply from ADB**, use the equivalent sideload option. Check for `sideload` and send the ROM.

```bat
adb devices
adb -d sideload "Custom ROMs\pixelos\PixelOS_miatoll-17.2-20261225-1308.zip"
```

5. Wait for **successful installation** on the phone. For this clean install the [device instructions](https://github.com/PixelOS-AOSP/official_devices/blob/seventeen/API/instructions/miatoll.md) put the format **after the ROM**. **This erases internal storage.** Select **Wipe → Format Data** and confirm as prompted. If the matching recovery uses a different reset menu, verify the equivalent action with the maintainer before confirming.
6. Reboot to System and run the [first boot checks](#first-boot-checks). **Skip separate GApps.**

## Project Infinity X 4.3

**Android 17 · 19 December 2026 build · miatoll**  
[Device](https://projectinfinity-x.com/downloads/miatoll) · [Flash guide](https://github.com/ProjectInfinity-X/official_devices/blob/17/flashguide/miatoll.txt) · [Release folders](https://sourceforge.net/projects/infinity-x/files/miatoll/17/) · [FAQ](https://projectinfinity-x.com/faq/) · [Maintainer contact](https://github.com/ProjectInfinity-X/official_devices/blob/17/devices/miatoll.json)

Choose **one** complete ROM for `Custom ROMs\projectinfinity-x\`.

| Edition | File | Google apps |
|---|---|---|
| GAPPS | [`Project_Infinity-X-4.3-miatoll-19.12.2026-GAPPS-OFFICIAL.zip`](https://sourceforge.net/projects/infinity-x/files/miatoll/17/gapps/Project_Infinity-X-4.3-miatoll-19.12.2026-GAPPS-OFFICIAL.zip/download) | Included. Skip add-ons. |
| VANILLA | [`Project_Infinity-X-4.3-miatoll-19.12.2026-VANILLA-OFFICIAL.zip`](https://sourceforge.net/projects/infinity-x/files/miatoll/17/vanilla/Project_Infinity-X-4.3-miatoll-19.12.2026-VANILLA-OFFICIAL.zip/download) | Leave Google-free or use an Android 17 ARM64 package approved for the build. |

> [!CAUTION]
> **Confirm the recovery before wiping.** The project's miatoll instructions give the flashing order without naming a specific recovery build. OrangeFox R12.0 stable FBEv2 lists Android 13–16. Its release notes do not confirm Android 17. Ask the [device support group](https://t.me/romsbysreechat) for the exact recovery filename, encryption support and required firmware for 4.3. Until confirmed, keep your working system.

Once confirmed, use the [maintainer's clean install sequence](https://github.com/ProjectInfinity-X/official_devices/blob/17/flashguide/miatoll.txt). The wipe and format steps erase data.

1. Follow [Custom ROM preparation](#custom-rom-preparation). Install the confirmed recovery by its own instructions, enter it directly and check its identity. Keep the ZIP on the PC, USB OTG or a separate microSD card. An internal copy can disappear during the wipe.
2. In recovery use its wipe menu for **Cache, Data, Metadata and Dalvik/ART Cache**, as specified by this device guide. If a required option is absent, stop and check the recovery version. Never substitute unrelated partitions or manual erase commands.
3. Install the chosen **single** ROM ZIP in recovery. Use **Install** from external storage or, only if the confirmed recovery offers ADB sideload, enable that mode and run the relevant command below. Wait for the phone to report success.

**GAPPS edition only**

```bat
adb -d sideload "Custom ROMs\projectinfinity-x\Project_Infinity-X-4.3-miatoll-19.12.2026-GAPPS-OFFICIAL.zip"
```

**VANILLA edition only**

```bat
adb -d sideload "Custom ROMs\projectinfinity-x\Project_Infinity-X-4.3-miatoll-19.12.2026-VANILLA-OFFICIAL.zip"
```

4. For VANILLA only, install your optional approved Google apps package now using the recovery's install menu or a new sideload session. Skip this for a Google-free setup.
5. After installation succeeds, choose **Format Data**, confirm and wait. Reboot to System and complete the [first boot checks](#first-boot-checks).

## OrangeFox recovery

[miatoll releases](https://orangefox.download/device/miatoll) · [Official installation guide](https://wiki.orangefox.tech/guides/installing_orangefox)

OrangeFox is a separate recovery. The official **R12.0 stable FBEv2** notes cover Android 13–16, exclude MIUI, HyperOS ports, FBEv1 and Android 12 or earlier, and require the **complete ZIP**. The existing loose `recovery.img` has no trustworthy build identifier in its name. Keep it separate from the other recovery downloads.

If a ROM maintainer confirms a compatible OrangeFox release, store the complete archive in `Custom ROMs\OrangeFox-recovery\`. Follow that release's installation instructions. When installing from a compatible TWRP-style recovery, use **Install** on the full OrangeFox ZIP, let it reboot into recovery and check touch and data access. Never send the ZIP to `fastboot flash recovery`. None of the first three ROM routes above requires OrangeFox.

## Kali NetHunter

[Kali mobile catalogue](https://www.kali.org/get-kali/#kali-mobile) · [NetHunter editions](https://www.kali.org/docs/nethunter/)

The separate `Kali NetHunter\` folder records the **NetHunter Generic** reference. NetHunter runs on top of Android. An ARM64 label alone does not confirm support for a specific kernel or custom ROM. Keep generic archives out of the ROM and recovery steps. Do not treat an arbitrary ZIP as a Magisk module.

## First boot checks

- [ ] Confirm the ROM name and Android version in **Settings → About phone**.
- [ ] Test calls, SMS, LTE, mobile data, Wi-Fi, Bluetooth, charging, fingerprint, camera and sensors before adding modifications.
- [ ] If Google apps were selected, open Play Store. Availability of Google apps alone does not guarantee device certification, Google Pay or a banking app will work.
- [ ] Save the build, recovery, source URLs and checksums privately. Revoke USB debugging authorizations or disable debugging when finished.

### Optional root after a custom install

Only consider this after the unmodified ROM works. A stock MIUI patch is unusable on a different ROM. Check the ROM maintainer's support policy and [Magisk's current image selection instructions](https://topjohnwu.github.io/Magisk/install.html). LineageOS does not provide support for root.

1. Get the original image for the **exact installed build**. LineageOS lists `boot.img` by build. PixelOS provides [`boot-miatoll_20261225_1308.img`](https://sourceforge.net/projects/pixelos-releases/files/seventeen/miatoll/recovery/boot-miatoll_20261225_1308.img/download) specifically for the December 25 release. For crDroid or Infinity X, confirm the image layout with the maintainer.
2. For example, inspect the unmodified crDroid ZIP from the project root.

```bat
tar -tf "Custom ROMs\crDroid\crDroidAndroid-17.0-20261224-miatoll-v13.2.zip" | findstr /i "boot.img init_boot.img vendor_boot.img payload.bin"
```

3. If the archive has a top-level `boot.img` and the device instructions confirm the boot partition as the Magisk target, extract only that original to a **new, build-specific folder**. If the archive has a different layout or only a payload, obtain the proper image or supported method before proceeding. Never rename a payload to `boot.img`.
4. For a confirmed boot-image installation, use the same on-phone [patch procedure](#patch-on-this-phone) with that build's own paths, fresh input and output names, and a separate backup. Replace **every** MIUI path, including the image sent to Fastboot. If the target is uncertain, leave the ROM unmodified.


## Restore stock MIUI

Use this only for a **full return to stock** on an unlocked, confirmed `excalibur`. If MIUI already works and you only want root, use [Root stock MIUI](#root-stock-miui). If the only recent change was a boot patch, first see [Undo a boot-only patch](#undo-a-boot-only-patch).

1. Check your backup, model, region and firmware history. Use the matching [India Fastboot TGZ](https://xmfirmwareupdater.com/miui/excalibur/stable/V14.0.2.0.SJXINXM/). Do not downgrade across rollback restrictions. If compatibility is unclear, stop.
2. Extract the TGZ and the TAR into a short local path without spaces, such as `D:\MIUI\excalibur`. Locate the folder that **directly contains** `images` and `flash_all.bat`. Select this parent folder later. Do not run the scripts by hand.
3. Use Xiaomi's [Fastboot Update guidance](https://new.c.mi.com/global/miuidownload/detail/guide/global/miuidownload/) to obtain Mi Flash from a trusted source. Open `XiaoMiFlash.exe`. **Mi Unlock** is a different utility.
4. Confirm [Fastboot identity and unlock](#check-fastboot). With the phone still in Fastboot, select the extracted parent folder in Mi Flash, click **Refresh** and match the single device serial.
5. **This erases all user data.** Choose **clean all** and double-check the choice immediately before flashing. Leave **clean all and lock** unselected. Click **Flash** only if the product, folder and action all match.
6. Keep power and USB connected until the tool finishes. If the result is an error, record it and stop. After success, start MIUI and verify the version, calls, SIM and Wi-Fi. Keep the bootloader unlocked for any further modifications.