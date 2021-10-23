| Category | Config name | config.h name | Description |
|----------|-------------|---------------|-------------|
| General | IsClientMode | CFG_IS_CLIENT_MODE | `true` - enable normal/client mode, `false` - run in APRS iGate mode |
| LoRa | LoraFreq | CFG_LORA_FREQ | LoRa module frequency in Hz |
| LoRa | LoraBw | CFG_LORA_BW | LoRa module bandwidth in Hz|
| LoRa | LoraSf | CFG_LORA_SF | Spreading factor from 6 up to 12 |
| Lora | LoraCodingRate | CFG_LORA_CR | Coding rate from 5 up to 8|
| Lora | LoraSync | 0x34 | Sync word |
| Lora | LoraPower | CFG_LORA_PWR | Module output power in dBm |
| Lora | LoraEnableCrc | CFG_LORA_ENABLE_CRC | `true` - enable CRC check, `false` - disable CRC check |
| Lora | LoraPinSs | CFG_LORA_PIN_SS | SS/CS module pin number |
| Lora | LoraPinRst | CFG_LORA_PIN_RST | RST module pin number |
| Lora | LoraPinDio0 | CFG_LORA_PIN_DIO0 | DIO0 module pin number |
| Lora | LoraPinDio1 | CFG_LORA_PIN_DIO1 | DIO1 module pin number |
| Lora | LoraUseIsr | CFG_LORA_USE_ISR | `true` - enable ISR for RX, `false` - use polling (only for arduino-LoRa library) |
| Lora | LoraUseCad | CFG_LORA_USE_CAD | `true` - enable carrier sense (only for RadioLib library), `false` - disable carrier sense |
| APRS | AprsHost | "rotate.aprs2.net"  | APRS-IS host |
| APRS | AprsPort | 14580  | APRS-IS port |
| APRS | AprsLogin | CFG_APRS_LOGIN  | Your callsign for APRS-IS login |
| APRS | AprsPass | CFG_APRS_PASS  | Your callsign passphrase for APRS-IS login |
| APRS | AprsFilter | CFG_APRS_FILTER | |
| APRS | AprsRawBeacon | CFG_APRS_RAW_BKN | |
| APRS | AprsRawBeaconPeriodMinutes | 20  | |
| APRS | EnableSignalReport | true | |
| APRS | EnablePersistentAprsConnection | CFG_PERSISTENT_APRS | |
| APRS | EnableRfToIs | CFG_RF_TO_IS | |
| APRS | EnableIsToRf | CFG_IS_TO_RF | |
| APRS | EnableRepeater | CFG_DIGIREPEAT | |
| APRS | EnableBeacon | CFG_BEACON | |
| USB | UsbSerialEnable | CFG_USB_SERIAL_ENABLE | |
| BT | BtName | CFG_BT_NAME | |
| BT | BtEnableBle | CFG_BT_USE_BLE | |
| WiFi | WifiEnableAp | CFG_WIFI_ENABLE_AP | |
| WiFi | WifiSsid | CFG_WIFI_SSID | |
| WiFi | WifiKey | CFG_WIFI_KEY | |
| Freq | EnableAutoFreqCorrection | CFG_FREQ_CORR | |
| Freq | AutoFreqCorrectionDeltaHz | CFG_FREQ_CORR_DELTA | |
| KISS | KissEnableExtensions | CFG_KISS_EXTENSIONS | |
| KISS | KissEnableTcpIp | CFG_KISS_TCP_IP | |
| PTT | PttEnable | CFG_PTT_ENABLE | |
| PTT | PttPin | CFG_PTT_PIN | |
| PTT | PttTxDelayMs | CFG_PTT_TX_DELAY_MS | |
| PTT | PttTxTailMs | CFG_PTT_TX_TAIL_MS | |