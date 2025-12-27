# TWRP device tree for OnePlus Ace 6 (KTM)

This project is a customized version of the TWRP device tree for OnePlus Ace 6 (KTM), based on [https://github.com/kmiit/twrp_device_oplus_sm87xx](https://github.com/kmiit/twrp_device_oplus_sm87xx). 
It features updated dependencies and has had unnecessary services removed.

## How to Build

1.  **Set up the build environment:**

    ```shell
    mkdir twrp && cd twrp
    repo init --depth=1 -u https://github.com/TWRP-Test/platform_manifest_twrp_aosp.git -b twrp-16.0
    repo sync
    ```

2.  **Clone the device tree:**

    ```shell
    git clone --depth=1 https://github.com/xdatk/twrp_device_oneplus_ktm device/oneplus/ktm
    ```

3.  **Build the recovery image:**

    ```shell
    source build/envsetup.sh
    lunch twrp_ktm
    make recoveryimage
    ```

    If the build is successful, the recovery image will be located at `out/target/product/ktm/recovery.img`.

## Features

- [X] ADB
- [X] Display
- [X] Decryption
- [X] Fastbootd
- [X] Flashing
- [X] MTP
- [X] Sideload
- [X] Touch
- [X] USB OTG
- [X] Vibrator

## How to Flash

1.  **Reboot to bootloader:**

    ```shell
    adb reboot bootloader
    ```

2.  **Flash the recovery image:**

    For devices with a dedicated recovery partition:
    ```shell
    fastboot flash recovery recovery.img
    ```

    For devices with A/B partitions:
    ```shell
    fastboot flash recovery_a recovery.img
    fastboot flash recovery_b recovery.img
    ```

3.  **Reboot to recovery:**

    ```shell
    fastboot reboot recovery
    ```
