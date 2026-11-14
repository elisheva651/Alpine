# Alpine GPS: hardware

This file lists the hardware in the device and how it is connected. Product behaviour is described in [product.md](product.md).

Nothing in this file has been wired or tested yet. The pin allocation is a proposal.

## Parts list

| Part | Model | Role | Interface |
|------|-------|------|-----------|
| MCU | Waveshare RP2040-Zero | Runs the firmware. Dual Cortex-M0+ at 133 MHz, 264 KB RAM, 2 MB flash, USB-C connector | — |
| GPS module | GEPRC GEP-M10 (u-blox M10 GPS chip); exact version to be confirmed | Position, time, speed, GPS altitude | UART (TX/RX) |
| Pressure and temperature sensor | Separate chip on the GPS module (commonly DPS310 or BMP280); to be confirmed | Air pressure for altitude, and temperature | Expected I2C (SDA/SCL pads on the module); to be confirmed |
| Compass | Separate chip on the GPS module (commonly QMC5883L); to be confirmed | Heading | Expected I2C, shared with the pressure sensor; to be confirmed |
| Display | TFT 240x320, SPI. Driver chip ILI9341 or ST7789 (not yet identified) | Main screen | SPI: SCK, MOSI, CS, DC, RST, backlight |
| Storage | SD card adapter and 64 GB card | Plans, recorded tracks, settings | SPI: SCK, MOSI, MISO, CS |
| Charger | TP4056 board with protection | LiPo charging; overcharge and overdischarge protection | Between USB power input and battery |
| Battery | 103450 LiPo, 3.7 V, 2000 mAh (7.4 Wh) | Power source | Through the TP4056 board to the RP2040-Zero VSYS pin |
| Buttons | 5 tactile buttons | Up, Down, Left, Right, Select | GPIO |
| Battery measurement | Resistor divider (for example 100K/100K, which halves the voltage) | Lets the MCU read the battery voltage | ADC pin |

The GPS chip, the pressure sensor and the compass are three separate chips on one board. The GPS chip does not read the other two; the MCU reads each of them and combines the results in firmware.

## Limits that shape the design

- **264 KB RAM.** A full 240x320 16-bit frame is 153.6 KB, so a full framebuffer plus a map image does not fit. The screen has to be drawn in parts.
- **2 MB flash.** Room for firmware only. All user data lives on the SD card.
- **No wireless.** No WiFi or Bluetooth. Files move over USB or by removing the SD card.
- **20 header pins** are available on the RP2040-Zero.
- **The temperature sensor is inside the device,** so it reads warmer than the outside air.

## Power

```
USB power ──→ TP4056 ──→ LiPo 3.7 V (3.0–4.2 V) ──→ RP2040-Zero VSYS pin
                                                          │
                                                   ME6211 LDO (onboard)
                                                          │
                                                      3.3 V rail → MCU, GPS module, TFT, SD
```

- The onboard ME6211 LDO accepts 2–6 V in and outputs 3.3 V.
- Battery voltage is measured on an ADC pin through the resistor divider.
- The goal is one USB-C port for both charging and file transfer. Whether the RP2040-Zero's USB-C connector can also feed the TP4056 is an open question below.

## Proposed pin allocation

| Pin | Function |
|-----|----------|
| GP0, GP1 | UART0 TX/RX to the GPS chip |
| GP2 | SPI0 SCK (shared by TFT and SD card) |
| GP3 | SPI0 MOSI (shared by TFT and SD card) |
| GP4 | SPI0 MISO (SD card) |
| GP5 | TFT CS |
| GP6 | SD card CS |
| GP7 | TFT DC |
| GP8 | TFT RST |
| GP9 | TFT backlight (PWM) |
| GP10–GP14 | Buttons: Up, Down, Left, Right, Select |
| GP26 (ADC0) | Battery voltage through the divider |
| Two of GP15, GP27, GP28, GP29 | I2C SDA/SCL to the pressure sensor and compass, if they are I2C |
| Remaining two of GP15, GP27, GP28, GP29 | Spare |

## Open questions

| # | Question | Why it matters |
|---|----------|----------------|
| 1 | Which exact GEP-M10 version is on hand, and does it carry a pressure sensor and a compass? | Without a pressure sensor there is no pressure, temperature or barometric altitude, and a sensor has to be added to the parts list. |
| 2 | Which sensor chips are on the module, and are they reached over I2C pads? | Decides the driver and uses two spare pins. |
| 3 | Which display driver chip is on the TFT: ILI9341 or ST7789? | Decides the display driver. |
| 4 | Does the TP4056 board have micro-USB or USB-C, and can charging go through the RP2040-Zero's USB-C connector instead? | Decides whether the device has one port or two. |
| 5 | Can the MCU detect that a USB cable is plugged in, and that the battery is charging? | Needed for the "USB connected" screen and a charging indicator. |
| 6 | Can the GPS module, display and SD card be fully powered down from the MCU in deep sleep? | They are on the 3.3 V rail permanently in the current design, which limits sleep battery life. |
| 7 | Enclosure: 3D printed or an off-the-shelf box? | Size, button layout, and how much the temperature reading is affected. |
