# Alpine GPS: hardware

This file lists the hardware in the device and how it is connected. Product behaviour is described in [product.md](product.md).

Nothing in this file has been wired or tested yet. The pin allocation is a proposal.

## Parts list

| Part | Model | Role | Interface |
|------|-------|------|-----------|
| MCU | Raspberry Pi Pico (the original 2020 board, without wireless) | Runs the firmware. Dual Cortex-M0+ at 133 MHz, 264 KB RAM, 2 MB flash, micro-USB connector | — |
| GPS module | GEPRC GEP-M10-DQ (u-blox M10 GPS chip, with a compass and a pressure sensor on the same board) | Position, time, speed, GPS altitude | UART (TX/RX) |
| Pressure and temperature sensor | Separate chip on the GPS module: DPS310, or DPS368 in some batches, according to seller listings. On the board on hand, a small metal-lidded part with an air hole is visible next to the connector, which matches these chips; its marking is not readable in the photo. | Air pressure for altitude, and temperature (REVIEW.md B-46: chosen over the BMP388 board, which is kept as a spare) | I2C, on the module's D and C pins |
| Compass | Separate chip on the GPS module: QMC5883L. The chip on the board on hand is marked "5883", which matches. | Heading | Expected I2C, shared with the pressure sensor; to be confirmed |
| Accelerometer | GY-601N1 board, on hand. It carries two chips: the motion sensor (accelerometer and gyroscope, marked "AN LV4"; probably a BMI323, to be confirmed by reading its identity on the bench) and a small processor (GigaDevice GD32E230, marked "GD E230F8") that reads the sensor and calculates angles itself. It also has a small light. | Senses which way is down, so the firmware can correct the compass heading when the device is tilted (REVIEW.md B-12) | Its own two wires, GP2 and GP3, not shared with the GPS module (see below). Powered through its own switch (next row). |
| Accelerometer power switch | P-channel MOSFET, same type and adapter board as the battery switch, with a 100 kΩ pull-up | Cuts power to the GY-601N1 in deep sleep and when powered off, because its processor and light use current all the time. While recording, the firmware can also cut it whenever the screen is off, since the compass is only needed while the screen is on. | Source to 3V3, drain to the GY-601N1's VCC, gate to GP26 (off unless the firmware drives GP26 low) |
| Display | TFT 240x320, SPI. Driver chip ILI9341 or ST7789 (not yet identified) | Main screen | SPI: SCK, MOSI, CS, DC, RST, backlight |
| Touch | Resistive touch layer on the display board (touch chip expected XPT2046; to be confirmed) | Touch input | SPI, shared with the display, plus CS and IRQ |
| Storage | SD card adapter and 64 GB card | Plans and recorded tracks. Settings are kept in the Pico's flash, not on the card. The firmware reads both card formats, exFAT (64 GB and larger cards, as sold) and FAT32 (32 GB and smaller), so no card ever has to be formatted (REVIEW.md B-30). exFAT support in the chosen SD card library to be confirmed when the firmware is written. | SPI: SCK, MOSI, MISO, CS |
| Charger | TP4056 board with protection. It has its own micro-USB connector, which is not used. | LiPo charging; overcharge and overdischarge protection | Input from the Pico's VBUS pin; output to the battery |
| Battery | 103450 LiPo, 3.7 V, 2000 mAh (7.4 Wh), on hand, with a small protection board under its tape and a 2-pin plug. A 802035 LiPo (550 mAh) is also on hand; it is too small for the trip requirement but can be used for bench tests. | Power source (REVIEW.md B-47: kept, with power saving in the firmware; if the prototype measures under about 40 h of recording, move to a larger flat LiPo of the same type) | Through the battery switch to the Pico's VSYS pin; see [Power](#power) |
| Battery switch | P-channel MOSFET (for example DMG2305UX), on a SOT-23 to DIP adapter board so it can be soldered by hand | Connects the battery to the Pico when USB is unplugged, and disconnects it when USB is plugged in, so USB power never flows into the battery | Drain to the charger board's OUT+ pad, source to VSYS, gate to VBUS |
| Peripheral power switch | P-channel MOSFET, same type and adapter board as the battery switch | Cuts the 3.3 V supply to the GPS module, display and SD card when the device is powered off (product.md section 9). Stays on in deep sleep. | Source to the Pico's 3V3 pin, drain to the 3.3 V of the GPS module, display and SD card, gate to GP14 with a 100 kΩ pull-up to 3V3 (off unless the firmware drives GP14 low) |
| Buttons | 5 tactile buttons | Up, Down, Left, Right, Select | GPIO |

The GPS module's connector has six pins, marked D, C, R, T, V, G: I2C data (SDA) and clock (SCL) for the compass and pressure sensor, UART receive and transmit for the GPS chip, power, and ground. The module has two small lights, PWR (always on while powered) and PPS (blinks once a second with a fix). The PWR light draws current all the time, also in deep sleep; how much is to be measured. The antenna side must face up.

The GPS chip, the pressure sensor and the compass are three separate chips on one board. The GPS chip does not read the other two; the MCU reads each of them and combines the results in firmware.

**Why an accelerometer.** A compass chip gives a correct heading only when it is held flat, because the Earth's magnetic field slopes down into the ground. Held tilted towards the face, as a handheld usually is, the heading can be off by tens of degrees. The accelerometer tells the firmware how the device is tilted, so it can cancel the tilt out (a "tilt-compensated compass"). For this to work, the accelerometer and the compass must be mounted with their axes lined up, or the firmware must know how they are turned relative to each other. The GPS module and the GY-601N1 are both mounted flat, antenna side up, with their axes lined up.

**Why the GY-601N1 has its own switch and its own wires.** The processor on the board runs all the time it has power, which costs a few mA (estimate, to be measured), so the board is switched off in deep sleep and when powered off. It is not on the GPS module's I2C wires because, while it is off, those wires stay at 3.3 V (the GPS module stays powered in deep sleep) and could feed it power through its pins. On its own wires, the Pico sets GP2 and GP3 low together with the switch, so nothing reaches it. Whether the firmware reads the motion sensor directly or the angles calculated by the board's processor is decided once the board's documentation is found (open question 7): two programs talking to the same sensor at once would corrupt each other's readings.

The MCU was changed from a Waveshare RP2040-Zero to the Pico. The Pico has separate pins for USB power and battery power, which makes a single USB port possible; it detects the USB cable and measures the battery voltage without using header pins; and it has 26 GPIO pins on the board edge instead of 20.

## Display board pins

The TFT board has 14 pins on one side and 4 on the other. The screen and the touch layer are both used; no second MCU is needed.

| Board pins | Wired? | Notes |
|------------|--------|-------|
| VCC, GND | Yes | Power |
| CS, RESET, DC, SDI (MOSI), SCK, LED | Yes | The screen itself: 6 MCU pins |
| SDO (MISO) | No | Only needed to read data back from the screen, which the firmware does not do |
| T_CLK, T_DIN, T_DO | Yes | Touch data. Joined to the same SCK, MOSI and MISO wires as the screen and SD card, so they use no extra MCU pins. |
| T_CS | Yes | Selects the touch chip: 1 MCU pin |
| T_IRQ | Yes | Signals that the screen is being touched: 1 MCU pin. While the screen is on, the MCU reads the touch chip only when this signal arrives, instead of checking constantly. It does not wake the device from sleep; only a button does. |
| 4 SD card pins | No | The separate SD adapter is used. The slot on the display board is an alternative and would use the same number of MCU pins. |

The touch layer is the pressure-sensitive (resistive) kind, so it works with gloves and wet fingers. The touch chip is expected to be an XPT2046; to be confirmed.

## Limits that shape the design

- **264 KB RAM.** A full 240x320 16-bit frame is 153.6 KB, so a full framebuffer plus a map image does not fit. The screen has to be drawn in parts.
- **2 MB flash.** Holds the firmware and the settings (a small block, written only when a setting changes). Plans and tracks live on the SD card.
- **No wireless.** No WiFi or Bluetooth. Files move over USB or by removing the SD card.
- **26 GPIO pins** on the board edge (GP0 to GP22, GP26, GP27, GP28). The design uses 24 (including GP14 and GP26 for the power switches) and leaves 2 spare.
- **The temperature sensor is inside the device,** so it reads warmer than the outside air.

## Power

```
Micro-USB on the Pico
   │
   ├──→ VBUS pin ──→ TP4056 input ──→ LiPo 3.7 V (3.0–4.2 V) ──→ battery switch ──┐
   │                                                                              │
   └──→ diode on the Pico ────────────────────────────────────────────────────────┤
                                                                                  ↓
                                                                              VSYS pin
                                                                                  │
                                                                        regulator on the Pico
                                                                                  │
                                                                 3.3 V rail → MCU, GPS module, TFT, SD
```

- **One USB port.** The Pico's micro-USB connector is used for both charging and file transfer. The TP4056 board is fed from the Pico's VBUS pin, which carries the USB 5 V. The TP4056 board's own micro-USB connector is not used.
- **USB plugged in:** the Pico runs from USB power through its onboard diode. The battery switch's gate sees 5 V from VBUS and switches off, so the battery is cut off from the Pico and is only being charged, by the TP4056.
- **USB unplugged:** the gate drops to 0 V, the battery switch turns on, and the Pico runs from the battery.
- **The battery must not be wired straight to the VSYS pin.** Without the battery switch, plugging in USB would put about 4.7 V onto the LiPo, bypassing the charger.
- **Why a transistor and not a diode.** This arrangement is the one in the Pico datasheet. A diode would also work, but it takes about 0.3 V at all times: roughly 8% of battery life, and the battery voltage measured on VSYS would read low by an amount that changes with load. The transistor loses almost nothing, so the battery reading stays accurate.

### Wiring

```
                       USB cable
                           │
   ┌───────────────────────▼──────────────────────┐
   │               Raspberry Pi Pico              │
   │  VBUS (pin 40)    VSYS (pin 39)  GND (pin 38)│
   └──────┬────────────────────▲──────────────┬───┘
          │                    │ S            │
          ├─────────────────── G   P-MOSFET   │
          │                    │ D            │
          │                    │              │
   ┌──────▼──────┬─────────────┴───┬──────────▼───┐
   │     IN+     │      OUT+       │     OUT−     │   IN− : not connected
   │          Charger unit (TP4056 module)        │
   │     B+                              B−       │
   └──────┬───────────────────────────────┬───────┘
          │                               │
      battery +                       battery −
```

| From | To |
|------|----|
| Pico VBUS (pin 40) | Charger board IN+, and the battery switch gate (G) |
| Pico GND (pin 38) | Charger board OUT− |
| Charger board OUT+ | Battery switch drain (D) |
| Battery switch source (S) | Pico VSYS (pin 39) |
| Battery + | Charger board B+ |
| Battery − | Charger board B− |
| Charger board IN− | Nothing |

- **Charger board IN− stays unconnected.** On these boards IN− is joined to B−, and the board's battery protection switch (short circuit, battery nearly empty) sits between B− and OUT−. The Pico's GND is joined to the USB ground, so connecting both IN− and OUT− to it would bridge around the protection switch and disable it. With IN− unconnected, the charging current returns through OUT− and the protection keeps working.
- **Check the charger board before wiring,** with a multimeter on continuity mode: IN− to B− should beep, and B− to OUT− should not. Not yet checked on the board on hand.
- **Check the transistor's leg order** (G, S, D) in its datasheet or on the adapter board before soldering.
- **Charging current: 1 A,** as set on the TP4056 board on hand (its programming resistor is marked 122, 1.2 kΩ). A full charge takes about 3 hours. With the device running, it draws about 1.1 A from USB: fine for a wall charger, but more than a computer USB port is built for (0.5 A for USB 2, 0.9 A for USB 3). On most computers this still works. If a port cuts out, the device keeps running from the battery, but a file copy in progress is interrupted and may have to be repeated. If this happens in testing, or the board gets too hot inside the case (it turns about 1.3 W into heat while charging), replace the resistor with 3 kΩ (marked 302) for about 0.4 A and a charge time of about 6 hours.
- **Do not charge the battery below 0 °C.** Charging a lithium battery in the cold damages it and can make it unsafe. The TP4056 board has no temperature protection, so this is up to the user: charge indoors, for example in a hut, not in a freezing tent or outside.
- **Regulator.** The Pico's onboard regulator accepts 1.8–5.5 V in and outputs 3.3 V. It holds 3.3 V over the battery's whole range.
- **USB detection.** The Pico reads the USB 5 V line on internal pin GP24. No header pin or extra part is needed.
- **Peripheral power switch.** In deep sleep the GPS module, display and SD card stay powered and are put to sleep by commands; the GPS keeps its satellite data for a fast fix. When powered off, GP14 turns the switch off and they get no power. Before that, the firmware must set every pin wired to them (SPI, UART, CS, DC, RST, backlight) to input or low; a pin left high would feed them power through the pin and defeat the switch.
- **Battery voltage.** The Pico measures the VSYS voltage, divided by three, on internal pin GP29. No external divider is needed. While USB is plugged in, VSYS carries USB power, so the battery voltage cannot be read; the device shows that it is on USB power instead.

## Proposed pin allocation

| Pin | Function |
|-----|----------|
| GP0, GP1 | UART0 TX/RX to the GPS chip |
| GP2, GP3 | Data wires to the GY-601N1 accelerometer: I2C1 SDA/SCL, or a serial port made by the Pico's PIO if its processor is read instead (open question 7) |
| GP4, GP5 | I2C0 SDA/SCL to the pressure sensor and compass on the GPS module |
| GP6–GP10 | Buttons: Up, Down, Left, Right, Select |
| GP11 | SD card CS |
| GP12 | Touch CS |
| GP13 | Touch IRQ |
| GP14 | Peripheral power switch for the GPS module, display and SD card (low = on) |
| GP15 | Charging state from the TP4056 board, if it is wired (open question 4) |
| GP16 | SPI0 MISO (SD card and touch) |
| GP17 | TFT CS |
| GP18 | SPI0 SCK (shared by TFT, touch and SD card) |
| GP19 | SPI0 MOSI (shared by TFT, touch and SD card) |
| GP20 | TFT DC |
| GP21 | TFT RST |
| GP22 | TFT backlight (PWM) |
| GP26 | Accelerometer power switch (low = on) |
| GP27, GP28 | Spare |

Pins inside the Pico, not on the header:

| Pin | Function |
|-----|----------|
| GP23 | Regulator power-saving mode |
| GP24 | USB detection |
| GP25 | Onboard LED |
| GP29 (ADC3) | Battery voltage (VSYS divided by three) |

## Open questions

| # | Question | Why it matters |
|---|----------|----------------|
| 1 | ~~Which exact GEP-M10 version is on hand, and does it carry a pressure sensor and a compass?~~ **Answered:** GEP-M10-DQ, which carries both (seller listings; to be confirmed on the board). | Without a pressure sensor there is no pressure, temperature or barometric altitude, and a sensor has to be added to the parts list. |
| 2 | Which sensor chips are on the module, and are they reached over I2C pads? | Decides the driver. |
| 3 | Which display driver chip is on the TFT: ILI9341 or ST7789? | Decides the display driver. |
| 4 | Is the charging state wanted on screen? | It needs one wire soldered to the TP4056 board's charging-light pad, to GP15. USB detection alone needs nothing. |
| 5 | ~~Can the GPS module, display and SD card be fully powered down from the MCU?~~ | **Decided (REVIEW.md B-8):** yes, with the peripheral power switch on GP14, used when powered off. |
| 6 | Enclosure: 3D printed or an off-the-shelf box? | Size, button layout, and how much the temperature reading is affected. The Pico is 51 × 21 mm. Buttons should sit slightly below the surface or inside a raised rim, so they are not pressed by accident in a pocket or backpack. A small pinhole over the Pico's BOOTSEL button, so it can be pressed with a paperclip for a firmware update when the device does not start (REVIEW.md B-33); it should be sealed against rain, for example by a thin flexible cover. |
| 7 | How is the GY-601N1 read: the motion sensor directly over I2C, or the angles from its processor (which protocol)? How much current does it draw? | Needs the board's documentation and a bench test. If its processor cannot be kept from disturbing the sensor and its protocol cannot be found, or its current is high, the fallback is a plain accelerometer board without a processor. |
