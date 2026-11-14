# Alpine GPS: product behaviour

This file describes what the product does, from the user's point of view. It is the reference for all firmware and tool development and is updated whenever a behaviour is decided or changed. Hardware is described in [HW.md](HW.md).

Nothing in this file has been implemented or tested yet.

Each item is marked with its status:

| Mark | Meaning |
|------|---------|
| **V1** | Required in the first version |
| **Future** | Planned, not in the first version |
| **Open** | Not decided yet; see [Open questions](#open-questions) |

## 1. What the product is

A standalone handheld device for hiking. It shows the hiker's position on a prepared hiking plan (a map with the planned route), shows altitude, pressure, temperature, compass heading and GPS position, and records the track walked. The hiker does not need a phone.

The product has two parts:

- **The device**, carried on the hike.
- **The plan tool**, a web page or similar interactive tool used at home on a computer to prepare hiking plans. Plans are then copied to the device's SD card.

### Principles

1. **Battery life comes first.** The device is used where it cannot be recharged. It sleeps whenever it is not being looked at, and every feature is judged by what it costs in power. Longer is always better; the targets are in [section 9](#9-power).
2. **Preparation happens at home, not on the trail.** Anything that needs typing, internet or a large screen is done in the plan tool. On the trail the device only displays and records.
3. **Easy for a non-technical user.** No installing software, no running scripts, no entering coordinates by hand.
4. **No wireless.** The device has no WiFi or Bluetooth. Files move over USB or by removing the SD card.

## 2. Screens and navigation

**V1.** The device has five buttons: Up, Down, Left, Right and Select.

- Select moves to the next screen.
- The direction buttons act within the current screen.
- Holding Select for 3 seconds powers the device off.

The screens, in order:

1. Dashboard
2. Map
3. Track
4. Settings

The dashboard is shown whenever the device wakes.

## 3. Dashboard

**V1.** Shows, on one screen:

| Value | Source and notes |
|-------|------------------|
| Altitude | Barometric, corrected by GPS. See [section 4](#4-altitude-pressure-and-temperature). |
| Barometric pressure | Pressure sensor |
| Temperature | Sensor inside the device. See [section 4](#4-altitude-pressure-and-temperature). |
| Compass heading | Degrees and cardinal direction (N, NE, E, ...) |
| Speed | GPS |
| Latitude and longitude | GPS |
| Time | GPS |
| GPS fix quality and satellite count | GPS |
| Battery level | Battery voltage |

When there is no GPS fix, values that depend on GPS are shown as unavailable, not as stale or zero values.

## 4. Altitude, pressure and temperature

### Altitude

**V1.** The displayed altitude is calculated from air pressure, because it is smoother and more precise over short distances than GPS altitude. Air pressure also changes with the weather, which would make the altitude drift, so the device corrects it:

- While the GPS has a good fix, the device continuously adjusts the barometric altitude towards the GPS altitude. The user does nothing.
- Without a GPS fix, the device keeps using the last correction.
- The adjustment is gradual, so a single poor GPS reading does not make the displayed altitude jump.

**Open.** Manual entry of a known altitude (for example from a trail sign) as an optional extra correction.

### Temperature

**V1.** The temperature shown is measured inside the device. It can read a few degrees above the outside air, because of heat from the electronics, a hand or a pocket. It is an approximate value and is presented as such. There is no separate outside-air sensor.

### Pressure

**V1.** The pressure shown is the measured pressure at the device's location, not converted to sea level.

## 5. Plans and the map screen

### What a plan is

**V1.** A hiking plan is a folder prepared by the plan tool and copied to the SD card. It contains:

- The map of the hike area, already positioned on Earth, so the device needs no alignment by the user.
- The planned route, as a line.

Several plans can be stored on the card. The user chooses the active plan on the device.

### Map screen

**V1.**

- Shows the map of the active plan with the planned route drawn on it.
- Shows a marker at the current GPS position and an arrow for the compass heading.
- The direction buttons pan the map.
- One button action re-centres the map on the current position.
- If the current position is outside the plan's map, the screen says so and shows in which direction the map lies.
- If there is no GPS fix, the map can still be viewed and panned, and the screen states that the position is unknown.

**Open.** Zoom levels.

## 6. The plan tool

**V1.** An interactive tool, used on a computer at home, that prepares a plan. It is not part of the device firmware. The intended flow:

1. The user opens the tool. Nothing has to be installed.
2. The user loads a route as a GPX file exported from any route-planning site, or draws the route on a map in the tool.
3. The user presses one button to export. The tool fetches the map for the area around the route and writes the plan folder.
4. The user copies the plan folder to the device's SD card.

**Open.** The exact form of the tool, the map source it uses, and the plan folder format. These are defined later.

## 7. Track recording

**V1.**

- Records the hike as a standard GPX file on the SD card, one file per day.
- Each point has latitude, longitude, altitude and time. The altitude is the corrected barometric altitude from [section 4](#4-altitude-pressure-and-temperature).
- The logging interval is configurable: 1 s, 5 s or 10 s.
- Recording is started and stopped from the device.
- Recording continues while the screen is off.
- The track screen shows live figures: distance, elapsed time, total ascent, total descent and average speed.
- The track screen shows a simple line plot of the track so far.
- The recorded file stays valid if the device loses power or the battery runs out during recording.

## 8. Settings

**V1.** The following settings are available and are kept across power cycles:

| Setting | Values |
|---------|--------|
| Backlight brightness | Adjustable |
| Screen-off timeout | 15 s / 30 s / 60 s / never |
| Units | Metric / imperial |
| GPS update rate | Adjustable |
| Track logging interval | 1 s / 5 s / 10 s |
| Active plan | Any plan on the SD card |

## 9. Power

### Sleep and wake

**V1.**

- The screen turns off after the screen-off timeout with no button press.
- After a longer period with no button press, the device goes into deep sleep with the GPS off, unless a track is being recorded.
- Any button press wakes the device and shows the dashboard.
- Holding Select for 3 seconds powers the device off (deep sleep).

### Low battery

**V1.**

- A low-battery warning is shown at about 3.5 V.
- At about 3.4 V the device closes any track file being recorded and goes to sleep.

### Battery life targets

**V1.** With the 2000 mAh battery. These are goals, not measured values.

| Usage | Target |
|-------|--------|
| Screen always on, GPS active | 16–25 hours |
| Screen on about 20% of the time, GPS always on (recording a track) | 40–50 hours |
| Deep sleep with occasional wake | Days to weeks |

### Charging

**V1.**

- The battery is charged over USB.
- The device can be used while it charges.

**Open.** Charging through a single USB-C port that is also used for file transfer, and showing the charging state on screen. Both depend on hardware questions in [HW.md](HW.md).

## 10. File transfer

**V1.**

- When the device is plugged into a computer over USB, the SD card appears on the computer as a USB drive. Plans are copied on and recorded tracks are copied off.
- While plugged in, the device shows a "USB connected" screen.
- When unplugged, the device returns to normal operation.

## 11. Future features

| Feature | Description |
|---------|-------------|
| Progress against the plan | Distance walked and remaining along the route, distance off route, remaining ascent |
| The user's own map pictures | Using a scanned or photographed map as the plan's map, positioned in the plan tool by clicking matching points |
| Aligning a map on the device | Marking "I am here" on a map picture in the field, as a fallback when a plan was not prepared in the tool |

## Open questions

| # | Question | Affects |
|---|----------|---------|
| 1 | Is manual entry of a known altitude wanted, in addition to the automatic GPS correction? | Section 4 |
| 2 | Is drawing the planned route line on the map part of V1 (as written), or only the map and position? | Section 5 |
| 3 | Does the map need zoom levels? | Sections 5, 6 |
| 4 | Form of the plan tool: a web page hosted online, or a page stored on the device's SD card | Section 6 |
| 5 | Which map source the plan tool uses, and its usage rules | Section 6 |
| 6 | Plan folder format | Sections 5, 6 |
| 7 | Single USB-C port for charging and data; charging state on screen | Section 9 |
