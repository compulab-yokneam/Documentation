# Sony IMX libcamera integration

## Environment csi1_imx477, csi2_imx219

* get
```
fw_printenv fdtfile fdtofile
fdtfile=mcm-imx8pv2-libcamera-base.dtb
fdtofile=sbc-mcm8pv2-hdmi.dtbo mcm-imx8pv2-imx477-libcamera-csi1.dtbo mcm-imx8pv2-imx219-libcamera-csi2.dtbo
```
* set
```
fw_setenv fdtfile mcm-imx8pv2-libcamera-base.dtb
fw_setenv fdtofile 'sbc-mcm8pv2-hdmi.dtbo mcm-imx8pv2-imx477-libcamera-csi1.dtbo mcm-imx8pv2-imx219-libcamera-csi2.dtbo'
```

# libcamera

* Report the connected devices:
```
cam --list
Available cameras:
1: Internal front camera (/base/soc@0/bus@30800000/i2c@30ad0000/imx477_csi1@1a)
2: Internal front camera (/base/soc@0/bus@30800000/i2c@30ae0000/imx219_csi2@10)
```

# gst-launch commands
* csi1 imx477
  * 1080p preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name=/base/soc@0/bus@30800000/i2c@30ad0000/imx477_csi1@1a \
    ! video/x-raw,width=1920,height=1080,format=NV12 \
    ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
    ! waylandsink sync=false
  ```
  * 4K preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name=/base/soc@0/bus@30800000/i2c@30ad0000/imx477_csi1@1a \
    ! video/x-raw,width=3840,height=2160,format=NV12 \
    ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
    ! waylandsink sync=false
  ```
* csi2 imx219
  * 1080p preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name=/base/soc@0/bus@30800000/i2c@30ae0000/imx219_csi2@10 \
   ! video/x-raw,width=1920,height=1080,format=NV12 \
   ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
   ! waylandsink sync=false
  ```
