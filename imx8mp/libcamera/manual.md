# imx477

## Environment

* get
```
fw_printenv fdtfile fdtofile
fdtfile=mcm-imx8pv2-libcamera-base.dtb
fdtofile=sbc-mcm8pv2-hdmi.dtbo mcm-imx8pv2-imx477-libcamera-csi1.dtbo
```
* set
```
```

* csi1
  * 1080p preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name=/base/soc@0/bus@30800000/i2c@30ad0000/camera@1a \
    ! video/x-raw,width=1920,height=1080,format=NV12 \
    ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
    ! waylandsink sync=false
  ```
  * 4K preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name=/base/soc@0/bus@30800000/i2c@30ad0000/camera@1a \
    ! video/x-raw,width=3840,height=2160,format=NV12 \
    ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
    ! waylandsink sync=false
  ```
