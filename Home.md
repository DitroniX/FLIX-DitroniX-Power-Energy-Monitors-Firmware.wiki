# FliX Firmware

<!-- ditronix-project-overview -->
FliX provides configurable firmware and bring-up examples for supported DitroniX energy-monitoring boards.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Code docs](https://docs.ditronix.net/code/FLIX-DitroniX-Power-Energy-Monitors-Firmware/) · [Project updates](https://docs.ditronix.net/projects/flix/Updates) · [Discussions](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Project at a glance

| What it offers | Details |
| --- | --- |
| Boards | Select the hardware profile for the fitted board and meter variant. |
| Metering | ATM90E32/ATM90E36-related examples and calibration settings. |
| Development | Bring-up testing and reusable interface examples. |
| Use | Adapt the source and enabled features to the intended installation. |
<!-- /ditronix-project-at-a-glance -->

### Current sensing and calibration

Choose the hardware profile for the fitted meter. Each board’s CT and Rogowski guides cover the input settings. The firmware guides include the standard **100 A / 50 mA reference** and the **100–500 A CT** register and readout examples.

- **IPEM SIX** · [CT Clamps](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E32AS firmware example values](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32AS-firmware-example-values) · [100–500 A CT firmware table](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32AS-firmware-example-values#high-current-ct-clamps-100500-a)
- **IPEM Plus** · [CT Clamps](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values) · [100–500 A CT firmware table](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#high-current-ct-clamps-100500-a)
- **IPEM NB-IoT** · [CT Clamps](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values) · [100–500 A CT firmware table](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#high-current-ct-clamps-100500-a)
- **IPEM PiHat / PiHat Lite** · [CT Clamps](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values) · [100–500 A CT firmware table](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values#high-current-ct-clamps-100500-a)

**FliX**, is an Integrated Firmware Development Code for DitroniX Power Energy Monitor SDK Boards.

The **FliX** firmware currently supports the below board variants:

-   **IPEM IoT Power Energy Monitor**
    -   IPEM32E-M90E32-INT \| ESP32-WROOM-32E ATM90E32 AT24C64
    -   IPEM32UE-M90E32-EXT \| ESP32-WROOM-32UE ATM90E32 AT24C64
    -   IPEM32E-M90E36-INT \| ESP32-WROOM-32E ATM90E36 AT24C64
    -   IPEM32UE-M90E36-EXT \| ESP32-WROOM-32UE ATM90E36 AT24C64
-   **IPEC IoT Power Energy Controller**
    -   IPEC32E-M90E32-INT \| ESP32-WROOM-32E ATM90E32 MSP4728 AT24C64
    -   IPEC32UE-M90E32-EXT \| ESP32-WROOM-32UE ATM90E32 AT24C64
-   **IPEX-1 IoT Power Energy Controller Expansion**
    -   IPEX1-ACS758-ADS1115 \| ACS758 ADS1115 PCA9685
