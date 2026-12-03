# BalenaOS homebrew image to the BalenaCloud IoT DashBoard

* Download configuration file only from https://dashboard.balena-cloud.com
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
udisksctl mount --block-device ${loop_device}p1
```
* Copy the downloaded conf file onto the “/media/../resin-boot/config.json”
* Unmount the 1-st partition:
```bash
udisksctl unmount --block-device ${loop_device}p1
```
* Detach the loop device
```bash
sudo losetup --detach ${loop_device}
```

* Issue the default deployment procedure:
  * d2d4
  ```bash
  sudo uuu -d -v -b emmc_all flash.bin_iot-gate-imx8plus_d2d4 balena-image-iot-gate-imx8plus-20261203122304.balenaos-img
  ```
    * d1d8
  ```bash
  sudo uuu -d -v -b emmc_all flash.bin_iot-gate-imx8plus_d1d8 balena-image-iot-gate-imx8plus-20261203122304.balenaos-img
  ```
