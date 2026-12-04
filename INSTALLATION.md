# Installation guide

## Requirements

- Unlocked bootloader
- Redmi 13C / POCO C65
- ADB and Fastboot
- Complete backup of your personal data
- ROM ZIP, boot.img and dtbo.img from the same release

## Clean installation

1. Reboot into the bootloader:

   adb reboot bootloader

2. Flash the provided images:

   fastboot flash boot boot.img
   fastboot flash dtbo dtbo.img

3. Reboot into recovery:

   fastboot reboot recovery

4. Select Factory Reset and Format Data.

5. Select Apply Update > Apply from ADB.

6. Sideload the ROM:

   adb sideload voltage-6.4-gale-20261203-2323-UNOFFICIAL.zip

7. Reboot into the system.

## Google Apps

This is a Vanilla build.
Compatible Android 17 ARM64 GApps may be installed before
the first system boot. GApps compatibility is not yet tested.

## Important

- Clean installation erases personal data.
- Do not relock the bootloader.
- Do not mix images from different releases.
- Installation procedure and device compatibility are pending beta testing.
