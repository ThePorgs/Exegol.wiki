# Alfa AWUS036NH

An alfa AWUS036NH dongle can be used for Wifi attacks. In order to use it, connect it to your computer and start Exegol with the `--privileged` option.
Bear in mind this option is dangerous and it can allow privilege escalation from the Exegol container to your machine. Use it with caution. I didn't manage to find how to share that specific device without granting privileged permissions.

```bash
exegol --privileged start
```

# Proxmark3

A proxmark device can be used for RFID and NFC hacking.
Exegol is coming with a proxmark3 client compiled for chinese clones like [this one](https://www.aliexpress.com/item/32808141763.html).
In order to use a proxmark3 device, connect it to your computer and make sure it can be accessed through `/dev/ttyACM0`.

```bash
(host) $ sudo dmesg -wH

[  +1.888138] usb 1-3: new full-speed USB device number 12 using xhci_hcd
[  +0.151476] usb 1-3: New USB device found, idVendor=9ac4, idProduct=4b8f, bcdDevice= 1.00
[  +0.000003] usb 1-3: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[  +0.000002] usb 1-3: Product: proxmark3
[  +0.000002] usb 1-3: Manufacturer: proxmark.org
[  +0.000002] usb 1-3: SerialNumber: iceman
[  +0.002350] cdc_acm 1-3:1.0: ttyACM0: USB ACM device
```

Once the proxmark device is physically connected to the computer, you can create/start a container with device sharing with the following command: `exegol --device /dev/ttyACM0 start`
The proxmark3 client can then be started.

```bash
(exegol) $ proxmark3 --port /dev/ttyACM0

[=] Session log /root/.proxmark3/logs/log_20201222.txt
[=] Using UART port /dev/ttyACM0
[=] Communicating with PM3 over USB-CDC


  ██████╗ ███╗   ███╗█████╗ 
  ██╔══██╗████╗ ████║╚═══██╗
  ██████╔╝██╔████╔██║ ████╔╝
  ██╔═══╝ ██║╚██╔╝██║ ╚══██╗
  ██║     ██║ ╚═╝ ██║█████╔╝       Iceman ☕
  ╚═╝     ╚═╝     ╚═╝╚════╝    ❄️ bleeding edge

  https://github.com/rfidresearchgroup/proxmark3/

[=] Creating initial preferences file
[=] Saving preferences...
[+] saved to json file /root/.proxmark3/preferences.json
QStandardPaths: XDG_RUNTIME_DIR not set, defaulting to '/tmp/runtime-root'

 [ Proxmark3 RFID instrument ]

 [ CLIENT ]
  client: RRG/Iceman/master/v4.9237-2514-gad2592016 2020-12-15 18:09:00
  compiled with GCC 10.2.0 OS:Linux ARCH:x86_64

 [ PROXMARK3 ]
  firmware.................. PM3OTHER

```

# ACR122U

An ACR122U reader can be used to attack NFC tags.
Exegol comes with tools like libnfc, mfcuk, mfoc, libnfc-crypto1-crack that can be used with this device.
In order to use it, connect it to your computer and find where the device is mapped.

```bash
(host) $ sudo dmesg -wH

[  +4.480988] usb 1-3: new full-speed USB device number 14 using xhci_hcd
[  +0.151607] usb 1-3: New USB device found, idVendor=072f, idProduct=2200, bcdDevice= 2.14
[  +0.000009] usb 1-3: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[  +0.000006] usb 1-3: Product: ACR122U PICC Interface
[  +0.000004] usb 1-3: Manufacturer: ACS

(host) $ lsusb | grep ACR122

Bus 001 Device 014: ID 072f:2200 Advanced Card Systems, Ltd ACR122U
```

In the previous example, the bus number is `001` and device number is `014` meaning the device can be accessed through `/dev/bus/usb/001/014`. This can be verified with the following operation.

```bash
(host) $ udevadm info --name=/dev/bus/usb/001/014

[...]
E: ID_VENDOR_FROM_DATABASE=Advanced Card Systems, Ltd
E: ID_MODEL_FROM_DATABASE=ACR122U
[...]
```

Once the device is physically connected to the computer, you can create/start a container with device sharing with the following command: `exegol --device /dev/bus/usb/ start` or by supplying the specific access `exegol --device /dev/bus/usb/001/014 start`.

```bash
(exegol) $ nfc-scan-device -v

nfc-scan-device uses libnfc 1.7.1
1 NFC device(s) found:
- ACS / ACR122U PICC Interface:
    acr122_usb:001:014
chip: PN532 v1.6
[...]
```

# Crazyradio PA (nRF24LU1+)

A crazyradio PA (based on Nordic's nRF24LU1+ transceiver) can be used for mousejacking with tools like LOGITacker, mousejack and jackit.
In order to use it, connect it to your computer and find where the device is mapped.

```bash
(host) $ sudo dmesg -wH

[  +2.297874] usb 1-3: new full-speed USB device number 16 using xhci_hcd
[  +0.150978] usb 1-3: New USB device found, idVendor=1915, idProduct=0102, bcdDevice= 0.01
[  +0.000013] usb 1-3: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[  +0.000008] usb 1-3: Product: Research Firmware
[  +0.000008] usb 1-3: Manufacturer: RFStorm

(host) $ lsusb

[...]
Bus 001 Device 016: ID 1915:0102 Nordic Semiconductor ASA Research Firmware
[...]
```

In the previous example, the bus number is `001` and device number is `016` meaning the device can be accessed through `/dev/bus/usb/001/014`. This can be verified with the following operation.

```bash
(host) $ udevadm info --name=/dev/bus/usb/001/014

[...]
E: ID_MODEL=Research_Firmware
[...]
E: ID_VENDOR_FROM_DATABASE=Nordic Semiconductor ASA
[...]
```

Once the device is physically connected to the computer, you can create/start a container with device sharing with the following command: `exegol --device /dev/bus/usb/ start` or by supplying the specific access `exegol --device /dev/bus/usb/001/014 start`.

```bash
(exegol) $ nrf24-scanner.py --verbose 

[2020-12-22 13:22:05.289]  Using channels 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83
[2020-12-22 13:22:05.314]  Entered promiscuous mode
[2020-12-22 13:22:05.315]  Tuned to 2
[2020-12-22 13:22:05.416]  Tuned to 3
[...]
```

# April Brother nRF52840

A nRF52840 based dongle can be used for mousejacking with tools like munyfying, LOGITacker. In order to use it, connect it to your computer and find where the device is mapped.

```
in progress, I need to receive my dongle to test it
```