![alt text](https://raw.githubusercontent.com/sh123/esp32_loraprs/master/images/diagram.png)

# Description
Amateur radio ESP32 based LoRa KISS Bluetooth/BLE/USB/TCPIP modem + APRS-IS RX/TX iGate server over WiFI + digipeater + Codec2 DV modem (in conjunction with Android application)

# Features
Can be used in two modes, mode seleciton is done by changing `cfg.IsClientMode` or `CFG_IS_CLIENT_MODE` define in `config.h`:
- **LoRa APRS KISS client over Bluetooth/BLE/USB/TCPIP**, WiFi and iGate are switched off, mobile or portable usage (/M, /P)
  - you need to use **APRSDroid** application (https://aprsdroid.org) or iOS aprs.fi official application, connect to the modem using bluetooth, data will be re-transmitted through the LoRa radio, this is similar to APRSDroid micromodem - https://unsigned.io/micromodem/, received data will be sent back to the APRSDroid using bluetooth
  - by having two APRSDroid clients you can not only send your position, but also **send and receive APRS messages**
  - it is also possible to use **other KISS APRS clients** over Bluetooth serial, just use `rfcomm` on Linux to setup serial over Bluetooth and put up AX25 interface with `kissattach`, then use any existing Linux APRS clients, such as `xastir`, see section below for alternative Linux usage
  - Different transports could be used:
    - *Bluetooth*, enabled when `cfg.BtName/CFG_BT_NAME` is not empty
    - *BLE*, enabled when `cfg.BtEnableBle/CFG_BT_USE_BLE` is set to `true`, mode needs to be used with iOS applications, such as official aprs.fi APRS iOS client
    - *USB*, enabled when `cfg.UsbSerialEnable/CFG_USB_SERIAL_ENABLE` is set to `true`
    - *TCPIP*, enabld when `cfg.KissEnableTcpIp/CFG_KISS_TCP_IP` is set to `true`
- **LoRa APRS iGate RX/TX server over WiFi + Digipeater**, stationary usage at home
  - **RF to APRS-IS gating**, it will connect to your WiFI and will forward received APRS positions from RF LoRa into the APRS-IS network, it also reports client signal level, by appending it into the APRS comment, so you can see your signal reports in different locations (could be enabled or disabled from config). This way, it is also possible to setup portable iGate by connecting to your mobile phone's hotspot and provide power from the phone USB port by using USB-OTG cable
  - **APRS-IS to RF gating**, it is possible to enable it together with the filter in the config, so APRS-IS data will be forwarded to RF
  - **RF digirepating** for `WIDEn-n` new style paths
  - **Beaconing**, own station periodic beacon announcement to APRS-IS and RF
  - if `cfg.BtName` is NOT set to empty string then server mode also allows to connect with KISS bluetooth client and use it simulatenously with iGate functionality, e.g. when stationary at home and want to use DV Codec2 Walkie-Talkie voice communication

# Voice over LoRa  
Modem could also be used for **LoRa Codec2 digital voice DV communication**
  - just install [Codec2 Walkie-Talkie](https://github.com/sh123/codec2_talkie) on you Android phone, pair with the modem and you can communicate with each other by using digital voice [Codec2](http://www.rowetel.com/?page_id=452), also modem can be controlled from this application (frequency change, bandwidth, spreading factor, etc)
