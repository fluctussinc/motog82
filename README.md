# Motorola Moto G82 5G (`rhodep`) — Custom ROM Flashing Guide

[![Device](https://img.shields.io/badge/Device-Moto%20G82%205G-blue.svg)](#device-specifications)
[![Codename](https://img.shields.io/badge/Codename-rhodep-orange.svg)](#device-specifications)
[![SoC](https://img.shields.io/badge/SoC-Snapdragon%20695%205G-red.svg)](#device-specifications)
[![Partition](https://img.shields.io/badge/Partition-A%2FB%20(Seamless)-green.svg)](#important-notes)

A complete, step-by-step guide to unlocking the bootloader, flashing a custom recovery, and installing custom ROMs on the **Motorola Moto G82 5G (`rhodep`)**.

---

## ⚠️ Disclaimer

> **Proceed at your own risk!**
> * Unlocking your bootloader will **void your warranty** and **wipe all internal storage** (factory reset).
> * Always back up your important data (photos, contacts, internal storage) to a PC or cloud before starting.
> * Neither the ROM developers nor the maintainers of this guide are responsible for bricked devices, dead SD cards, or thermonuclear war.

## 🛠️ Prerequisites

Before proceeding, make sure you have the following ready:

1. **A Windows, Linux, or macOS PC** with a reliable USB cable.
2. **ADB & Fastboot Tools:** Download the latest [Android SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools).
3. **Motorola USB Drivers (Windows only):** Download and install [Motorola Device Manager](https://motorola-global-portal.custhelp.com/app/answers/detail/a_id/88481).
4. **Battery Level:** Ensure your phone is charged to at least **60%**.
5. **Required Files (ROM-specific):**
   * Custom ROM `.zip` package
   * Custom Recovery image (`boot.img` / `vendor_boot.img` / `recovery.img` — *check your ROM's thread*)
   * GApps package (if flashing a `Vanilla` build without pre-installed Google Apps)

---

## 🔓 Step 1: Unlock the Bootloader

> **Note:** Skip this step if your bootloader is already unlocked. Unlocking will erase all user data!

1. **Enable Developer Options & OEM Unlocking:**
   * Go to **Settings > About phone** and tap **Build number** 7 times until you see *"You are now a developer!"*.
   * Go to **Settings > System > Developer options**.
   * Toggle **OEM unlocking** ON and **USB debugging** ON.
2. **Boot into Fastboot Mode:**
   * Power off your Moto G82 completely.
   * Press and hold **Volume Down + Power** simultaneously until the Fastboot screen appears.
   * Connect your phone to the PC via USB.
3. **Get Your Unlock Data:**
   * Open a terminal/command prompt inside your `platform-tools` folder and verify connection:
     ```bash
     fastboot devices
     ```
   * Run the following command to retrieve your device unlock string:
     ```bash
     fastboot oem get_unlock_data
     ```
   * Copy the returned 5-line string and remove all spaces and `(bootloader)` prefixes so it forms a single continuous line.
4. **Request the Unlock Key:**
   * Visit the [Motorola Bootloader Unlock Portal](https://motorola-global-portal.custhelp.com/app/standalone/bootloader/unlock-your-device-a) and sign in with a Motorola/Google account.
   * Paste your formatted string and click **"Can my device be unlocked?"**.
   * If eligible, click **"Request Unlock Key"** at the bottom. You will receive a 20-character key via email.
5. **Unlock the Device:**
   * Run the unlock command twice using the key sent to your email:
     ```bash
     fastboot oem unlock YOUR_UNIQUE_KEY
     ```
   * Your device will wipe data and reboot with an unlocked bootloader. Complete the initial setup or reboot directly back to Fastboot mode.

---

## 💽 Step 2: Flash Custom Recovery

Because `rhodep` uses a **Virtual A/B** partition layout, recovery is bundled inside `boot` or `vendor_boot` depending on the ROM. **Always check your chosen ROM's release post for exact partition images.**

1. Boot your phone into **Fastboot Mode** (`Volume Down + Power`).
2. Place the recovery image(s) provided by your ROM maintainer into your `platform-tools` folder.
3. Flash the recovery image(s) via Fastboot:

``fastboot flash boot boot.img``

``fastboot flash dtbo dtbo.img``

``fastboot flash vendor_boot vendor_boot.img``

``fastboot reboot recovery``

   * **Usually you need to flash dtbo.img ,boot.img and vendor_boot.img for moto g82, flashing just the boot.img may lead to issues**
  
   * **Here is a recovery with wide ROM support** [recovery](https://github.com/fluctussinc/82recovery/)

**Reboot into Recovery using keys:**
   * Use the **Volume keys** on your phone to highlight **Recovery Mode**, then press the **Power button** to select it, or hold power + volume up button

---

## 🚀 Step 3: Flash the Custom ROM

Once inside your custom recovery (Custom Recovery / AOSP Recovery ):

1. **Format Data (Mandatory for Clean Flash):**
   * Navigate to **Factory Reset** > **Format data / factory reset** and confirm.
2. **Sideload the ROM:**
   * Go back to the main recovery menu and select **Apply Update** > **Apply from ADB**.
   * On your PC terminal, run:
     ```bash
     adb sideload path/to/rom-filename.zip
     ```
   * If the recovery says "Failed signature verification check continue anyways?" Select yes
   * Wait until the progress reaches `100%`.
3. **Optional Add-ons (GApps / Magisk / Firmware):**
   * *If your ROM requires a recovery reboot before flashing GApps:* Select **Advanced** > **Reboot to Recovery**, then select **Apply Update** > **Apply from ADB** again.
   * Sideload GApps (for Vanilla builds) or Magisk `.zip`:
     ```bash
     adb sideload path/to/gapps.zip
     ```
4. **Reboot to System:**
   * Return to the main recovery screen and tap **Reboot system now**.
   * The first boot may take **3–5 minutes**.

---

## 🔄 Updating Your Custom ROM (Dirty Flash)

To update an existing custom ROM to a newer build of the **same ROM**:

1. Reboot your phone into **Recovery Mode**.
2. Select **Apply Update** > **Apply from ADB**.
3. Sideload the updated ROM zip:
   ```bash
   adb sideload path/to/updated-rom.zip
   ```
4. *(If using GApps or Magisk on a Vanilla ROM)*: Reboot back to recovery and re-sideload your GApps / Magisk zip so they persist across the A/B slot switch.
5. Select **Reboot system now** (No data wipe required).

---

## ❓ Troubleshooting & FAQ

* **My device is stuck in a bootloop after flashing:**
  * Boot back into Recovery and perform a **Format data / factory reset**. Encryption mismatches are the #1 cause of bootloops.
* **Touchscreen isn't working in Recovery or ROM:**
  * Ensure you are on the **latest Android 13 stock firmware** base before flashing newer Android 14/15/16 custom ROMs. Outdated vendor firmware causes display/touch driver mismatches, usually it is caused by using wrong recovery, dtbo or vendor. Use the recovery provided by your ROM.
* **How do I return to Stock Firmware?**
  * Use Motorola's official [Software Fix (formerly RSA)](https://en-us.support.motorola.com/app/softwarefix) tool on Windows to automatically download and reflash stock firmware.

---

---

## 💀 Panik 

* **My device is bricked:**
  * Use this as a absolute last resort option, when your device refuses to shutdown or boot to fastboot
 
  * You need to open the back panel of your moto g82, then remove the plastic shield protecting the motherboard
  * Disconnect the battery and reconnect the battery then boot into fastboot
 
  * Please note I am **NOT** responsible if any damages occurs to your device during this process.
---

## Additional stuff

* **No command screen**
Sometimes when you boot to recovery and you see "no command" screen

- Hold power button for a second and click volume up and you'll enter recovery

* **Fix whatapp?**

* If you've followed other [guides](https://github.com/yashaswee-exe/AndroidGuides/wiki/Fix-WhatsApp-after-root-or-unlocking-bootloader) regarding fix to whatapp, try this if you are still unable to bypass the download whatapp from official source
* This is assuming you have play integrity and play integrity related modules installed. (Tricky store, always strong, pif inject,)
* If your ROM has built in spoofing like how evolutionX
* Go to tricky store addon in modules or if your ROM provides built in goto "Manage target apps"
* Select "Leaf" for whatsapp app and apply.

## 🔗 Useful Links

* [XDA Developers — Moto G82 5G Forum](https://xdaforums.com/f/moto-g82-5g.12605/)
* [Moto g82 Telegram community](https://t.me/motog825g)
* [Android SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools)
* [Motorola Bootloader Unlock Portal](https://motorola-global-portal.custhelp.com/app/standalone/bootloader/unlock-your-device-a)
