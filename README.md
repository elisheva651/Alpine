# Alpine GPS

Standalone hiking GPS device. It shows your position on maps you load yourself, displays altitude, compass heading and pressure, and records your track. It sleeps most of the time and wakes on a button press, so you don't have to pull out your phone on a hike.

This file is the only starting point for the project: the hardware on hand and what the product should do. No firmware exists yet, and nothing below has been tested on the hardware.

## Hardware

| Part | Model | Role | Interface |
|------|-------|------|-----------|
| MCU | Waveshare RP2040-Zero | Dual Cortex-M0+ @ 133 MHz, 264 KB RAM, 2 MB flash, USB-C | — |
| GPS | GEPRC u-blox M10 module | Position, time, speed; module also carries a magnetometer and a barometer | UART (TX/RX) for GPS; sensor interface to be verified (see below) |
| Display | TFT 240x320, SPI | Main screen. Driver chip is ILI9341 or ST7789 (not yet identified) | SPI: SCK, MOSI, CS, DC, RST, backlight |
| Storage | SD card adapter + 64 GB card | Maps, tracks, settings | SPI: SCK, MOSI, MISO, CS |
| Charger | TP4056 with protection | LiPo charging, overcharge/overdischarge protection | Between USB input and battery |
| Battery | 103450 LiPo, 3.7 V, 2000 mAh (7.4 Wh) | Power source | Via TP4056 to the RP2040-Zero VSYS pin |
| Input | 5 tactile buttons | Up / Down / Left / Right / Select | GPIO |

### Hardware limits that shape the design

- **264 KB RAM.** A full 240x320 16-bit frame is 153.6 KB, so a full framebuffer plus a map image will not fit.
- **2 MB flash.** Room for firmware only; all user data has to live on the SD card.
- **No wireless.** No WiFi or Bluetooth. Files get on and off the device over USB or by removing the SD card.
- **20 header pins** are available on the RP2040-Zero.

### Power

```
USB (TP4056) ──→ LiPo 3.7 V (3.0–4.2 V) ──→ RP2040-Zero VSYS pin
                                                 │
                                          ME6211 LDO (onboard)
                                                 │
                                             3.3 V rail → MCU, GPS, TFT, SD
```

- The onboard ME6211 LDO accepts 2–6 V in and outputs 3.3 V.
- Battery voltage can be measured on an ADC pin through a resistor divider (for example 100K/100K, which halves the voltage).

### Proposed pin allocation (never wired or verified)

| Pin | Function |
|-----|----------|
| GP0, GP1 | UART0 TX/RX to GPS module |
| GP2 | SPI0 SCK (shared: TFT + SD) |
| GP3 | SPI0 MOSI (shared: TFT + SD) |
| GP4 | SPI0 MISO (SD card) |
| GP5 | TFT CS |
| GP6 | SD card CS |
| GP7 | TFT DC |
| GP8 | TFT RST |
| GP9 | TFT backlight (PWM) |
| GP10–GP14 | Buttons: Up, Down, Left, Right, Select |
| GP26 (ADC0) | Battery voltage via divider |
| GP15, GP27, GP28, GP29 | Spare |

### Hardware questions to settle first

- **Which display driver chip** is on the TFT: ILI9341 or ST7789.
- **How the magnetometer and barometer are reached.** On GEPRC M10 modules these are usually separate chips on their own I2C pads (SDA/SCL), not readable through the GPS UART. Check the pads on the module. If they are I2C, two of the spare pins are needed for them.
- **Which sensor chips** are on the module (commonly a QMC5883L magnetometer and a BMP280 or DPS310 barometer).
- **TP4056 board connector** (micro-USB or USB-C) and whether charging is done through it or through the RP2040-Zero's USB-C.
- **USB plug-in detection.** Whether the RP2040-Zero exposes VBUS to a GPIO for detecting a connected cable.
- **Enclosure.** 3D printed or an off-the-shelf project box.

## Desired capabilities

### Dashboard

The default screen on wake. Shows:

- Altitude
- Compass heading (degrees and cardinal direction)
- Barometric pressure
- Speed
- Latitude and longitude
- Time (from GPS)
- GPS fix quality and satellite count
- Battery level

### Map

- Shows the current position on a map image the user supplied, with a marker for position and an arrow for heading.
- The d-pad pans the map; one button re-centers on the current position.
- Maps are prepared on a computer (by a separate companion tool) from any map image plus the GPS coordinates of its corners, then copied to the SD card.
- Several maps can be stored on the card.

### Track recording

- Records the hike as a standard GPX file on the SD card, one file per day.
- Each point has latitude, longitude, altitude and timestamp. Barometric altitude is preferred over GPS altitude.
- The logging interval is configurable (1 s / 5 s / 10 s).
- Shows live stats: distance, elapsed time, total ascent, total descent, average speed.
- Shows a simple breadcrumb plot of the track so far.
- Recording is started and stopped from the device, and keeps running while the screen is off.

### Settings

- Backlight brightness
- Sleep timeout (15 s / 30 s / 60 s / never)
- Units (metric / imperial)
- GPS update rate
- Track logging interval
- Settings are kept across power cycles.

### Power

- The screen turns off after a short period without button presses.
- After a longer period, the device goes into deep sleep with the GPS off, unless a track is being recorded.
- Any button press wakes the device.
- Holding Select for 3 seconds powers the device off (deep sleep).
- Low-battery warning at about 3.5 V; forced sleep at about 3.4 V.

Battery life targets with the 2000 mAh cell:

| Usage | Target |
|-------|--------|
| Screen always on, GPS active | 16–25 hours |
| Screen on about 20% of the time, GPS always on (tracking) | 40–50 hours |
| Deep sleep with occasional wake | Days to weeks |

### File transfer

- Plugging the device into a computer over USB exposes the SD card as a USB drive, for copying maps on and tracks off.
- The device shows a "USB connected" screen while plugged in and returns to normal operation when unplugged.

### Navigation

- Five buttons only: Up, Down, Left, Right, Select.
- Select moves between screens; the direction buttons act within the current screen.
