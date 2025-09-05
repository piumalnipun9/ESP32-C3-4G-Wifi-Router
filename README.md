# ESP32-C3-4G-Wifi-Router

## Overview
ESP32-LTE-Router is an open-source project to build a **DIY Pocket Wi-Fi Router**.  
It combines an **ESP32-C3 chip** (Wi-Fi AP + MCU) with a **4G LTE modem** to create a fully portable router.  
Users can connect devices to the Wi-Fi hotspot, while internet connectivity is provided through the LTE modem.

---

## Features
- ESP32-C3 provides a **2.4 GHz Wi-Fi Access Point**.
- 4G LTE modem ( SIM7600 ) provides internet access.
- SIM card slot for mobile network connectivity.
- **Custom PCB antennas**:
  - PCB trace/chip antenna for Wi-Fi.
  - Wideband LTE antennas (MAIN + AUX).
- **Battery powered** with charging and regulation circuitry.
- Open-source hardware and firmware.

---

## Hardware
- **ESP32-C3** chip (Wi-Fi controller + NAT/DHCP).
- **LTE modem module** (via UART).
- **Power system**:
  - Li-ion battery.
  - DC-DC converters for 3.3 V (ESP32) and 3.8–4.0 V (LTE modem).
- **Antennas**:
  - Wi-Fi: PCB antenna.
  - LTE: Chip/whip antennas with u.FL connectors.
---

