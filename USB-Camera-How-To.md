### USB Camera HAL

AOSP external USB camera HAL in following link is enabled on ARPi build.

[https://source.android.com/devices/camera/external-usb-cameras](https://source.android.com/devices/camera/external-usb-cameras)

Currently YV12 pixel format is not yet supported by ARPi, Then camera HAL is modified to use RGBA_8888 format.

[https://github.com/android-rpi/hardware_arpi/tree/arpi-10/camera](https://github.com/android-rpi/hardware_arpi/tree/arpi-10/camera)

Recording will not work. Only preview and JPEG-capture are working.


### Sample App

Android legacy camera API could be tested with following sample app :

[https://github.com/android-rpi/RpCamera](https://github.com/android-rpi/RpCamera)