
***

# 📱 Tecno Camon 20 - Tecno CK6n
<!-- e!-- e.g. Google Pixel 6a - bluejay.g. Google Pixel 6a - bluejay -->

Tecno camon 20 working with every GSI!

<!-- 
Important device info most people should know.

Device Info (arch, VNDK support):

**System-as-root | VNDK   | ARM64**

Hardware status summary or important caveats:

- X doesn't work, but everything else does...
- Y might not boot if...
- Z breaks Y, so...

If someone maintains presets for your device, you can tell people how to apply those. https://github.com/TrebleDroid/treble_presets
-->

## 📃 Steps to install

* Step 1 adb reboot bootloader
* Step 2 fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
* Step 3 fastboot reboot fastboot
* Step 4 fastboot delete-logical-partition product_a-cow
* Step 5 fastboot delete-logical-partition product_a
* Step 6 fastboot delete-logical-partition system_ext_a
* Step 7 fastboot erase system_a
* Step 8 fastboot erase system
* Step 9 fastboot flash system <gsi-of-choice.img>
* Step 10 Then navigate to the "Enter Recovery" option using volume keys and go into it using the power button.
* Step 11 Click on wipe data (don't worry if it seems stuck it is just rewriting the values with zeros) and when it it done reboot!
* Step 12 ENJOY!!!
<!-- 
Most modern devices follow the generic procedure using fastboot.

fastboot flash system system-arm64-aonly-gapps-su.img
fastboot -w
fastboot reboot

Include useful info! For example: try aga.
-->

## ⚙️ Hardware support

| Component                 | Status |      Comment                                              |
|---------------------------|--------|-----------------------------------------------------------|
| Camera                    | ✅    | Fully working!                                 |
| Speaker / Mic             | ✅    | Fully working!                                 |
| SIM / Mobile Data / Voice | ✅    | Fully working!                                 |
| Bluetooth                 | ✅    | Fully working!                                 |
| VoLTE / VoWiFi / WiFi     | ✅    | Fully working!                                 |
| Literally Everything.      | ✅    | Fully working!                                 |

<!-- 
It's best to include as many components as you can, especially device-specific features like flip-cameras, fans, folding, etc. 

Common components may include: Camera, SIM / Mobile Data / Voice, Speaker / Mic, Bluetooth, NFC, VoLTE, Auxiliary Cameras, Wi-Fi, Sensors.

People are not interested in what works, so put what doesn't work first.
-->

Tested By: VarrowsOnTop - Tecno Camon 20-Tecno CK6n(PK), Firmware Version @ 1/24/2025


<!-- Additional information that some people might find useful or non-critical issues.

- X feature doesn't work...
- Y might be disabled if...
- Install Z if you want...
--> 

---

Template created by @zguithues and @hackintosh5