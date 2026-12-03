# BalenaOS homebrew image to the BalenaCloud IoT DashBoard

* Download the CompuLab files from [this location](https://drive.google.com/drive/folders/1OA7pdioM4J1LePH2DhqBkG6SR_E3um0s)
* Download the BalenaOS configuration file only from https://dashboard.balena-cloud.com
```
  BalenaCloud IoT DashBoard 
  -> Add Device
  -> “Compulab IOT-GATE-iMX8PLUS 2GB or 4GB DRAM”
  -> “Download configuration file only”
```

* Turn the image into a block device:
```bash
loop_device=$(sudo losetup --show --find --partscan balena-image-iot-gate-imx8plus-20261203122304.balenaos-img)
```
* Mount the 1-st partition:
```bash
udisksctl mount --block-device "${loop_device}p1"
```
* Find the mounted boot partition and copy the downloaded configuration file
  into its root directory as `config.json`. Replace `~/Downloads/config.json`
  with the downloaded file's actual path:

```bash
boot_mount=$(findmnt --noheadings --output TARGET --source "${loop_device}p1") &&
    cp ~/Downloads/config.json "${boot_mount}/config.json"
```

* Unmount the 1-st partition:
```bash
udisksctl unmount --block-device "${loop_device}p1"
```
* Detach the loop device
```bash
sudo losetup --detach "${loop_device}"
```

* Prepare the device for deployment:
  * Power off the device.
  * Connect its micro-USB programming port (`PROG`, not the debug console port)
    to the Linux host using a data-capable USB cable.
  * Power on the device through its main DC input. With the programming cable
    connected, it enters Serial Download Protocol (SDP) mode. See the
    [CompuLab recovery instructions](https://mediawiki.compulab.com/w/index.php?title=IOT-GATE-IMX8PLUS_and_SBC-IOT-IMX8PLUS%3A_U-Boot%3A_Recovery).
  * Confirm that UUU detects the device:

```bash
sudo uuu -lsusb
```

* Run the deployment command matching the board's DRAM configuration. The `-d`
  flag is mandatory: the CompuLab bootloader resets during SPL DRAM discovery,
  and UUU must stay running to detect the device again and continue deployment.

  * d2d4:

    ```bash
    sudo uuu -d -v -b emmc_all flash.bin_iot-gate-imx8plus_d2d4 balena-image-iot-gate-imx8plus-20261203122304.balenaos-img
    ```

  * d1d8:

    ```bash
    sudo uuu -d -v -b emmc_all flash.bin_iot-gate-imx8plus_d1d8 balena-image-iot-gate-imx8plus-20261203122304.balenaos-img
    ```

* Wait for UUU to report that deployment completed successfully with no failed
  devices. UUU remains running in daemon mode; press `Ctrl+C` after successful
  completion to stop it before proceeding.

* Boot the device and check its cloud connection:
  * Power off the device and disconnect the USB programming cable so it can
    boot normally from eMMC.
  * Connect Ethernet to a network with DHCP and Internet access, then power on
    the device.
  * Open the fleet for which you downloaded `config.json` in the
    [balenaCloud dashboard](https://dashboard.balena-cloud.com). Allow a few
    minutes for first boot and provisioning, then confirm that the device
    appears in the fleet and its status becomes **Online**.
