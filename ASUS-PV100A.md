# PV100A - Yocto 2.5 Kernel 4.14.98
## Flash image
* **ASUS PV100A - Yocto 2.5 BSP flash image SOP**  
ref: [PE100A Yocto 2.5 - Flash image](https://github.com/ASUS-IPC/ASUS-IPC/wiki/ASUS-PE100A#flash-image)
## Build image SOP
* **ASUS PV100A - Yocto 2.5 BSP build SOP**  
ref: [PE100A Yocto 2.5 - Build image SOP](https://github.com/ASUS-IPC/ASUS-IPC/wiki/ASUS-PE100A#build-image-sop)


&nbsp;


# LTE module function
## LTE module wakeup function

* **For PV100A**
* **Wakeup by SMS and RING**
* To enable the wakeup function of your LTE module, click the weston-terminal icon in the upper left corner of your screen, and type the first command below when prompted:

    * **Enable wakeup function**
        ```
        mm_cli set-wakeup 1
        ```
    * **Disable wakeup function**
        ```
        mm_cli set-wakeup 0
        ```


&nbsp;


# G-sensor enable/disable
1. **G-Sensor disable**
    ```
    Open adb shell or Terminal
    $ /MCU_test_tool/gsensor_test disable
    PASS
    ````
2. **G-Sensor enable**
    ````
    Open adb shell or Terminal
    $ /MCU_test_tool/gsensor_test enable
    PASS
    ````
3. **G-Sensor read**
    ````
    Open adb shell or Terminal
    $ /MCU_test_tool/gsensor_test read
    (x1, y2, z3)
    (x2, y2, z2)
    ...
    ````


&nbsp;


# Thermal sensor detect
1. **SOC Thermal Sensor**
    * **Check CPU Zone:**
        ```
        Open adb shell or Terminal
        CPU thermal:
        # cat /sys/class/thermal/thermal_zone0/temp
        38157 (about 38.157 'C)
        ```
2. **MCU Thermal sensor**
    * **Main Board near USB connector:**
        ```
        Open adb shell or Terminal
        $ /MCU_test_tool/sensor_read 1
        --> tempture = 43.000 Degrees C, Completion code = 0x00
        ```
    * **Near LTE component:**
        ```
        Open adb shell or Terminal
        $ /MCU_test_tool/sensor_read 2
        --> tempture = 42.000 Degrees C, Completion code = 0x00
        ```
    * **Near WiFi component:**
        ```
        Open adb shell or Terminal
        $ /MCU_test_tool/sensor_read 3
        --> tempture = 39.000 Degrees C, Completion code = 0x00
        ```


&nbsp;

