# Sony IMX libcamera integration

* Supported Devices:

|EB|Sensor|Available CSI interfcase|
|---|---|---|
|EB-EVCAMRPI|imx219, imx477, ov5647|csi1, csi2
|EB-EVCAMIQL|imx258, imx662, imx678, ar0830|csi1, csi2

## Environment EB-EVCAMRPI, csi1_imx662, csi2_imx662
The highest mode currently exposed is 1920×1080, tested at approximately 59.8 fps per sensor.<br>
Use 59/1 because 60/1 currently fails negotiation. A fixed 10 ms exposure prevents automatic exposure from reducing the frame rate.<br>

* Set boot environment
```
fw_setenv fdtfile mcm-imx8pv2-libcamera-base.dtb
fw_setenv fdtofile 'sbc-mcm8pv2-hdmi.dtbo mcm-imx8pv2-imx662-libcamera-csi1.dtbo mcm-imx8pv2-imx662-libcamera-csi2.dtbo'
```
# libcamera
* Report the connected devices:
```
cam --list
Available cameras:
1: Internal front camera (/base/soc@0/bus@30800000/i2c@30ad0000/imx662_csi1@1a)
2: Internal front camera (/base/soc@0/bus@30800000/i2c@30ae0000/imx662_csi2@1a)
```
# gst-launch commands
* Available cameras:
  ```
  CAM1=/base/soc@0/bus@30800000/i2c@30ad0000/imx662_csi1@1a
  CAM2=/base/soc@0/bus@30800000/i2c@30ae0000/imx662_csi2@1a
  ```
* CAM1:
  ```
  gst-launch-1.0 -e \
    libcamerasrc camera-name="$CAM1" exposure-time-mode=manual exposure-time=10000 \
    ! video/x-raw,format=NV12,width=1920,height=1080,framerate=59/1 \
    ! queue ! waylandsink sync=false
  ```
* CAM2:
  ```
  gst-launch-1.0 -e \
    libcamerasrc camera-name="$CAM2" exposure-time-mode=manual exposure-time=10000 \
    ! video/x-raw,format=NV12,width=1920,height=1080,framerate=59/1 \
    ! queue ! waylandsink sync=false
  ```
* Side-by-side, using the hardware compositor:
  ```
  gst-launch-1.0 -e imxcompositor_g2d name=mix \
    sink_0::xpos=0 sink_0::width=960 sink_0::height=1080 sink_0::keep-ratio=true \
    sink_1::xpos=960 sink_1::width=960 sink_1::height=1080 sink_1::keep-ratio=true \
    ! video/x-raw,format=RGBx,width=1920,height=1080,framerate=30/1 \
    ! waylandsink sync=false \
    libcamerasrc camera-name="$CAM1" exposure-time-mode=manual exposure-time=10000 \
    ! video/x-raw,format=NV12,width=960,height=540,framerate=30/1 \
    ! queue leaky=downstream max-size-buffers=1 max-size-bytes=0 max-size-time=0 ! mix.sink_0 \
    libcamerasrc camera-name="$CAM2" exposure-time-mode=manual exposure-time=10000 \
    ! video/x-raw,format=NV12,width=960,height=540,framerate=30/1 \
    ! queue leaky=downstream max-size-buffers=1 max-size-bytes=0 max-size-time=0 ! mix.sink_1
  ```

## Environment EB-EVCAMRPI, csi1_imx678, csi2_imx678
The current limits are 3856×2180 at 30 fps on CAM1, and 3856×2180 at 25 fps on CAM2.

* Set boot environment
  ```
  fw_setenv fdtfile mcm-imx8pv2-libcamera-base.dtb
  fw_setenv fdtofile 'sbc-mcm8pv2-hdmi.dtbo mcm-imx8pv2-imx678-libcamera-csi1.dtbo mcm-imx8pv2-imx678-libcamera-csi2.dtbo'
  ```

# libcamera
* Report the connected devices:
  ```
  cam --list
  Available cameras:
  1: Internal front camera (/base/soc@0/bus@30800000/i2c@30ad0000/imx678_csi1@1a)
  2: Internal front camera (/base/soc@0/bus@30800000/i2c@30ae0000/imx678_csi2@1a)
  ```
# gst-launch commands
* Available cameras:
  ```
  CAM1=/base/soc@0/bus@30800000/i2c@30ad0000/imx678_csi1@1a
  CAM2=/base/soc@0/bus@30800000/i2c@30ae0000/imx678_csi2@1a
  ```
* This brief warm-up avoids the current stale timing after switching from cropped mode to full resolution:
  ```
  prime_full()
  {
      gst-launch-1.0 -q libcamerasrc camera-name="$1" \
        ! video/x-raw,format=NV12,width=3856,height=2180 \
        ! identity eos-after=2 ! fakesink sync=false
  }
  ```
* CAM1 — maximum resolution, 30 fps:
   ```
   prime_full "$CAM1" &&
   gst-launch-1.0 -e libcamerasrc camera-name="$CAM1" \
      ! video/x-raw,format=NV12,width=3856,height=2180,framerate=30/1 \
      ! queue ! waylandsink sync=false
   ```
* CAM2 — maximum resolution, 25 fps:
   ```
   prime_full "$CAM2" &&
   gst-launch-1.0 -e libcamerasrc camera-name="$CAM2" \
      ! video/x-raw,format=NV12,width=3856,height=2180,framerate=25/1 \
      ! queue ! waylandsink sync=false
  ```
* Dual side-by-side — CAM1 left, CAM2 right:
  ```
  gst-launch-1.0 -e \
    compositor name=mix background=black \
      sink_0::xpos=0 sink_1::xpos=1920 \
    ! video/x-raw,format=NV12,width=3840,height=1080,framerate=30/1 \
    ! waylandsink sync=false \
    libcamerasrc camera-name="$CAM1" \
    ! video/x-raw,format=NV12,width=1920,height=1080,framerate=30/1 \
    ! queue leaky=downstream max-size-buffers=3 max-size-bytes=0 max-size-time=0 \
    ! mix.sink_0 \
    libcamerasrc camera-name="$CAM2" \
    ! video/x-raw,format=NV12,width=1920,height=1080,framerate=25/1 \
    ! queue leaky=downstream max-size-buffers=3 max-size-bytes=0 max-size-time=0 \
    ! mix.sink_1
  ```
## Environment EB-EVCAMRPI, csi1_imx477, csi2_imx219

* Set boot environment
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
* Available cameras:
  ```
  CAM1=/base/soc@0/bus@30800000/i2c@30ad0000/imx477_csi1@1a
  CAM2=/base/soc@0/bus@30800000/i2c@30ae0000/imx219_csi2@10
  ```
* csi1 imx477
  * 1080p preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name="$CAM1" \
    ! video/x-raw,width=1920,height=1080,format=NV12 \
    ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
    ! waylandsink sync=false
  ```
  * 4K preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name="$CAM1" \
    ! video/x-raw,width=3840,height=2160,format=NV12 \
    ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
    ! waylandsink sync=false
  ```
* csi2 imx219
  * 1080p preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name="$CAM2" \
   ! video/x-raw,width=1920,height=1080,format=NV12 \
   ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
   ! waylandsink sync=false
  ```

## Environment EB-EVCAMRPI, csi1_imx219, csi2_ov5647

* Set boot environment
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
* Available cameras:
  ```
  CAM1=/base/soc@0/bus@30800000/i2c@30ad0000/imx219_csi1@10
  CAM2=/base/soc@0/bus@30800000/i2c@30ae0000/ov5647_csi2@36
  ```
* Single CAM1 or CAM2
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
* Set boot environment
  ```
  fw_setenv fdtfile mcm-imx8pv2-libcamera-base.dtb
  fw_setenv fdtofile 'sbc-mcm8pv2-hdmi.dtbo mcm-imx8pv2-imx258-libcamera-csi1.dtbo mcm-imx8pv2-imx258-libcamera-csi2.dtbo'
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
* Available cameras:
  ```
  CAM1='/base/soc@0/bus@30800000/i2c@30ad0000/imx258_csi1@10'
  CAM2='/base/soc@0/bus@30800000/i2c@30ae0000/imx258_csi2@10'
  ```
* Single imx258 on csi1 or csi2
  * 1080p preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name="$CAM1" af-mode=continuous \
   ! video/x-raw,width=1920,height=1080,format=NV12 \
   ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
   ! waylandsink sync=false
  ```
* csi1 imx258 + csi2 imx258
  * side-by-side preview
  ```
  gst-launch-1.0 -e \
    compositor name=mix background=black \
      sink_0::xpos=0   sink_0::width=960 sink_0::height=540 \
      sink_1::xpos=960 sink_1::width=960 sink_1::height=540 \
    ! 'video/x-raw,format=NV12,width=1920,height=540,framerate=15/1' \
    ! waylandsink sync=false \
    libcamerasrc camera-name="$CAM1" af-mode=continuous \
    ! 'video/x-raw,format=NV12,width=1920,height=1080' \
    ! queue leaky=downstream max-size-buffers=3 max-size-bytes=0 max-size-time=0 \
    ! mix.sink_0 \
    libcamerasrc camera-name="$CAM2" af-mode=continuous \
    ! 'video/x-raw,format=NV12,width=1920,height=1080' \
    ! queue leaky=downstream max-size-buffers=3 max-size-bytes=0 max-size-time=0 \
    ! mix.sink_1
  ```

## Environment EB-EVCAMIQL, csi1_ar8030, csi2_ar803
* Set boot environment
  ```
  fw_setenv fdtfile mcm-imx8pv2-libcamera-base.dtb
  fw_setenv fdtofile 'sbc-mcm8pv2-hdmi.dtbo mcm-imx8pv2-ar0830-libcamera-csi1.dtbo mcm-imx8pv2-ar0830-libcamera-csi2.dtbo'
  ```
# gst-launch commands
* Available cameras
  ```
  CAM1=/base/soc@0/bus@30800000/i2c@30ad0000/ar0830_csi1@36
  CAM2=/base/soc@0/bus@30800000/i2c@30ae0000/ar0830_csi2@36
  ```
* Single ar0803 on csi1 or csi2
  * 1080p preview
  ```
  gst-launch-1.0 -e libcamerasrc camera-name=$CAM1" \
   ! video/x-raw,width=1920,height=1080,format=NV12 \
   ! queue max-size-buffers=3 max-size-bytes=0 max-size-time=0 leaky=downstream \
   ! waylandsink sync=false
  ```
* csi1 ar0830 + csi2 ar0830
  * side-by-side preview
  ```
  gst-launch-1.0 -e compositor name=mix background=black \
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
