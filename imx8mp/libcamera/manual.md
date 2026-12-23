# Sony IMX libcamera integration

* Supported Devices:

|EB|Sensor|Available CSI interfcase|
|---|---|---|
|EB-EVCAMRPI|imx219, imx477, ov5647|csi1, csi2
|EB-EVCAMIQL|imx258, ar0830|csi1, csi2

## Environment EB-EVCAMRPI, csi1_imx477, csi2_imx219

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

## Environment EB-EVCAMRPI, csi1_imx219, csi2_ov5647

* get
```
fw_printenv fdtfile fdtofile
fdtfile=mcm-imx8pv2-libcamera-base.dtb
fdtofile=sbc-mcm8pv2-hdmi.dtbo mcm-imx8pv2-imx219-libcamera-csi1.dtbo mcm-imx8pv2-ov5647-libcamera-csi2.dtbo
```
* set
```
fw_setenv fdtfile mcm-imx8pv2-libcamera-base.dtb
fw_setenv fdtofile 'sbc-mcm8pv2-hdmi.dtbo mcm-imx8pv2-imx219-libcamera-csi1.dtbo mcm-imx8pv2-ov5647-libcamera-csi2.dtbo'
```

# libcamera

* Report the connected devices:
```
cam --list
Available cameras:
1: Internal front camera (/base/soc@0/bus@30800000/i2c@30ad0000/imx219_csi1@10)
2: Internal front camera (/base/soc@0/bus@30800000/i2c@30ae0000/ov5647_csi2@36)
```

# gst-launch commands
* Available camera devices:
  ```
  CAM1=/base/soc@0/bus@30800000/i2c@30ad0000/imx219_csi1@10
  CAM2=/base/soc@0/bus@30800000/i2c@30ae0000/ov5647_csi2@36
  ```
* Single Camera: CAM1/CAM2
  * 1080p preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name="$CAM1" \
    ! video/x-raw,width=1920,height=1080,format=NV12 \
    ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
    ! waylandsink sync=false
  ```
* Dual Camera Mode
  * Side-By-Side preview
  ```
  gst-launch-1.0 -e compositor name=mix background=black sink_0::xpos=0 \
    sink_0::width=960 sink_0::height=540 \
    sink_1::xpos=960 sink_1::width=960 sink_1::height=540 \
  ! 'video/x-raw,format=NV12,width=1920,height=540,framerate=15/1' \
  ! waylandsink sync=false libcamerasrc camera-name="$CAM1" \
  ! 'video/x-raw,format=NV12,width=1920,height=1080' \
  ! queue leaky=downstream max-size-buffers=3 max-size-bytes=0 max-size-time=0 \
  ! mix.sink_0 libcamerasrc camera-name="$CAM2" \
  ! 'video/x-raw,format=NV12,width=1920,height=1080' \
  ! queue leaky=downstream max-size-buffers=3 max-size-bytes=0 max-size-time=0 \
  ! mix.sink_1
  ```

## Environment EB-EVCAMIQL, csi1_imx258, csi2_imx258

* get
```
fw_printenv fdtfile fdtofile
fdtfile=mcm-imx8pv2-libcamera-base.dtb
fdtofile=sbc-mcm8pv2-hdmi.dtbo sbc-mcm8pv2-enet.dtbo sbc-mcm8pv2-enet1.dtbo mcm-imx8pv2-imx258-libcamera-csi1.dtbo mcm-imx8pv2-imx258-libcamera-csi2.dtbo
```
* set
```
fw_setenv fdtfile mcm-imx8pv2-libcamera-base.dtb
fw_setenv fdtofile 'sbc-mcm8pv2-hdmi.dtbo sbc-mcm8pv2-enet.dtbo sbc-mcm8pv2-enet1.dtbo mcm-imx8pv2-imx258-libcamera-csi1.dtbo mcm-imx8pv2-imx258-libcamera-csi2.dtbo'
```

# libcamera

* Report the connected devices:
```
cam --list
Available cameras:
1: Internal front camera (/base/soc@0/bus@30800000/i2c@30ad0000/imx258_csi1@10)
2: Internal front camera (/base/soc@0/bus@30800000/i2c@30ae0000/imx258_csi2@10)
```

# gst-launch commands
* csi1 imx258
  * 1080p preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name=/base/soc@0/bus@30800000/i2c@30ad0000/imx258_csi1@10 \
   ! video/x-raw,width=1920,height=1080,format=NV12 \
   ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
   ! waylandsink sync=false
  ```
* csi2 imx258
  * 1080p preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name=/base/soc@0/bus@30800000/i2c@30ae0000/imx258_csi2@10 \
   ! video/x-raw,width=1920,height=1080,format=NV12 \
   ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
   ! waylandsink sync=false
  ```
* csi1 imx258 + csi2 imx258
  * side-by-side preview
  ```
  CAM1='/base/soc@0/bus@30800000/i2c@30ad0000/imx258_csi1@10'
  CAM2='/base/soc@0/bus@30800000/i2c@30ae0000/imx258_csi2@10'

  gst-launch-1.0 -e \
    compositor name=mix background=black \
      sink_0::xpos=0   sink_0::width=960 sink_0::height=540 \
      sink_1::xpos=960 sink_1::width=960 sink_1::height=540 \
    ! 'video/x-raw,format=NV12,width=1920,height=540,framerate=15/1' \
    ! waylandsink sync=false \
    libcamerasrc camera-name="$CAM1" \
    ! 'video/x-raw,format=NV12,width=1920,height=1080' \
    ! queue leaky=downstream max-size-buffers=3 max-size-bytes=0 max-size-time=0 \
    ! mix.sink_0 \
    libcamerasrc camera-name="$CAM2" \
    ! 'video/x-raw,format=NV12,width=1920,height=1080' \
    ! queue leaky=downstream max-size-buffers=3 max-size-bytes=0 max-size-time=0 \
    ! mix.sink_1
  ```

## Environment EB-EVCAMIQL, csi1_ar8030, csi2_ar803

* get
```
fw_printenv fdtfile fdtofile
fdtfile=mcm-imx8pv2-libcamera-base.dtb
fdtofile=sbc-mcm8pv2-hdmi.dtbo sbc-mcm8pv2-enet.dtbo sbc-mcm8pv2-enet1.dtbo mcm-imx8pv2-ar0830-libcamera-csi1.dtbo mcm-imx8pv2-ar0830-libcamera-csi2.dtbo
```
* set
```
fw_setenv fdtfile mcm-imx8pv2-libcamera-base.dtb
fw_setenv fdtofile 'sbc-mcm8pv2-hdmi.dtbo sbc-mcm8pv2-enet.dtbo sbc-mcm8pv2-enet1.dtbo mcm-imx8pv2-ar0830-libcamera-csi1.dtbo mcm-imx8pv2-ar0830-libcamera-csi2.dtbo'
```
* csi1 ar0830
  * 1080p preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name=/base/soc@0/bus@30800000/i2c@30ad0000/ar0830_csi1@36 \
   ! video/x-raw,width=1920,height=1080,format=NV12 \
   ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
   ! waylandsink sync=false
  ```
* csi2 ar0830
  * 1080p preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name=/base/soc@0/bus@30800000/i2c@30ae0000/ar0830_csi2@36 \
   ! video/x-raw,width=1920,height=1080,format=NV12 \
   ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
   ! waylandsink sync=false
  ```
* csi1 ar8030 + csi2 ar0830
  * side-by-side preview
  ```
  CAM1=/base/soc@0/bus@30800000/i2c@30ad0000/ar0830_csi1@36
  CAM2=/base/soc@0/bus@30800000/i2c@30ae0000/ar0830_csi2@36
  exec gst-launch-1.0 -e compositor name=mix background=black \
    sink_0::xpos=0 sink_0::width=960 sink_0::height=540 \
    sink_1::xpos=960 sink_1::width=960 sink_1::height=540 \
    ! video/x-raw,format=NV12,width=1920,height=540,framerate=15/1 \
    ! waylandsink sync=false \
    libcamerasrc camera-name="$CAM1" \
    ! video/x-raw,format=NV12,width=1920,height=1080 \
    ! queue leaky=downstream max-size-buffers=3 max-size-bytes=0 max-size-time=0 \
    ! mix.sink_0 \
    libcamerasrc camera-name="$CAM2" \
    ! video/x-raw,format=NV12,width=1920,height=1080 \
    ! queue leaky=downstream max-size-buffers=3 max-size-bytes=0 max-size-time=0 \
    ! mix.sink_1
  ```
