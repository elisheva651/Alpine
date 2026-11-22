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

**V1.** The device has two ways of input: five physical buttons (Up, Down, Left, Right, Select) and a touch screen.

An interactive illustration of the screens and buttons is in [design/screen-simulator.html](design/screen-simulator.html) (open it in a browser). It follows this file; where they differ, this file wins and the simulator is corrected.

### Buttons

The buttons are the primary input. Every function of the device can be reached with the buttons alone, because a touch screen can fail or get stuck in the field.

Select changes screens and powers the device off. Inside a screen, Right is the "do it" button: it starts an action, opens a line or moves to the next value.

| Button | Effect |
|--------|--------|
| Select, short press (under 1 s) | Next screen. Acts when the button is released. |
| Select, held | At 1 s a hint appears: "Keep holding: Power off", with a countdown. At 3 s the device powers off. Released before 3 s: nothing happens, except on the map screen, where it re-centres (see [section 5](#5-plans-and-the-map-screen)). |
| Up and Down together | Touch on / off, from any screen |
| Left and Right together | Sleep now, from any screen: deep sleep immediately, without waiting for the deep sleep time. While recording, only the screen turns off, because recording keeps the GPS on. |

On each screen:

| Screen | Up / Down | Left | Right |
|--------|-----------|------|-------|
| Dashboard | Nothing | Nothing | Nothing |
| Map | Pan the map | Pan the map | Pan the map |
| Track | Nothing | Nothing | Start recording. While recording: asks "Stop recording? Up = stop". Any other button, or 5 s with no press, keeps recording. |
| Settings | Move between lines | Previous value | Next value. On a line that opens a screen (compass calibration, touch calibration, firmware update): opens it. Inside it, Left goes back. |

### Touch

Touch is a convenience on top of the buttons. The touch layer is pressure-sensitive, so it works with gloves and wet fingers; it is less precise than a phone screen, so on-screen controls are large.

- The user can turn touch off and on at any time during normal use, using the buttons.
- There are two ways to do this: pressing Up and Down together, from any screen, and a line in the settings screen.
- While touch is off, the device ignores the touch screen completely, and the screen shows a small indicator that touch is off.
- The touch on/off state is kept across sleep and power cycles.
- A touch screen that is stuck (reporting a constant press) does not block the buttons and does not keep the device awake.
- Touching the screen does not wake the device from sleep; only a button does. This prevents accidental wake-ups in a backpack.

**Open.** What each touch gesture does on each screen. Zooming the map in and out is a candidate use for touch.

The screens, in order:

1. Dashboard
2. Map
3. Track
4. Settings

The dashboard is shown when the device wakes from deep sleep. When only the screen was dimmed or off, the device returns to the screen it was on.

## 3. Dashboard

**V1.** Shows, on one screen:

| Value | Source and notes |
|-------|------------------|
| Altitude | Barometric, corrected by GPS. See [section 4](#4-altitude-pressure-and-temperature). |
| Barometric pressure | Pressure sensor |
| Temperature | Sensor inside the device. See [section 4](#4-altitude-pressure-and-temperature). |
| Compass heading | Degrees and cardinal direction (N, NE, E, ...), relative to true north and marked "T" (for example "47°T NE"). See [True north](#true-north). Correct however the device is tilted: an accelerometer corrects the compass for tilt (see [HW.md](HW.md)). |
| Speed | GPS |
| Latitude and longitude | GPS |
| Time | GPS |
| GPS fix quality and satellite count | GPS |
| Battery level | Battery voltage |

A value from GPS is never shown as current when there is no fix, and never as a zero value. Without a fix:

| Value | Shown as |
|-------|----------|
| Latitude and longitude | The last known position, greyed, with "No GPS fix" and its age (for example "last fix 12 min ago") |
| Position marker on the map | A hollow or grey marker at the last known position, with the same age line. No marker if there has been no fix since waking from deep sleep. |
| Speed | Unavailable |
| Time | Keeps running from the device's own clock once GPS has set it. Unavailable only if it has never been set. |
| Altitude | Still shown, from the pressure sensor. See [section 4](#4-altitude-pressure-and-temperature). |
| GPS fix quality and satellite count | "No fix", with the number of satellites in view |

### Compass calibration

**V1.** Parts inside the case (battery, screen, screws) disturb the compass in a fixed way. Calibration measures this and corrects for it: the user turns the device slowly through every direction, tilting, rolling and turning it round, for about 20–30 seconds, until a progress bar is full.

- The calibration is opened from its line in the settings screen, at any time.
- Until a calibration has been completed once, each wake from deep sleep and each power-on shows "Compass not calibrated. Calibrate now? Right = start" over the dashboard. Any other button means "later", until the next wake. Waking a dimmed or switched-off screen does not show it.
- A calibration counts as complete only when the bar is full. Left stops it; then nothing is saved and the prompt comes back at the next wake.
- Until the compass is calibrated, the heading on the dashboard is shown in orange with "not calibrated".
- The result is kept in the device itself, like the settings, so it survives power-off and a replaced SD card.
- Calibrating again is needed only when something inside the case changes, for example after replacing the battery, or when the device has been magnetised, for example by lying next to a strong magnet.
- **The device offers recalibration by itself.** The strength of the Earth's magnetic field is almost constant within a region. If the corrected compass reading stays clearly stronger or weaker than at calibration for a while, the device shows "Compass may need calibrating. Calibrate now? Right = start" over the current screen (any other button: later), and the heading shows "check calibration" until the reading is normal again or a calibration is completed. A short disturbance, such as passing a car or a metal railing, does not trigger it. The threshold and the time are set during testing.

### True north

**V1.** A compass points to magnetic north, but maps are drawn to true north (the direction of the North Pole). The angle between the two, the declination, depends on the place and changes slowly over the years: about 2–3° in the Alps today (to be confirmed per area), much more in some other parts of the world. The heading and the map arrow are shown relative to true north.

- The device works out the declination itself, from the current or last known GPS position and the date, using the World Magnetic Model: a free, standard model of the Earth's magnetic field, built into the firmware as a small table. No setting and no plan are needed, and it works anywhere.
- Someone comparing the heading with an ordinary hand compass will see a difference equal to the declination. This is expected; the "T" next to the heading shows that it is true north.
- **Maintenance:** the World Magnetic Model is renewed about every 5 years. The current one, WMM2025, is valid until the end of 2029; the next is expected in December 2029. When a new model is published, the table in the firmware is updated and a firmware update is released (see REVIEW.md B-33). An old model keeps working; it only becomes slowly less accurate, by a fraction of a degree per year.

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
- Shows a marker at the current GPS position and an arrow for the compass heading. The arrow's position comes from GPS and its direction from the tilt-corrected compass, corrected to true north like the map, so it points the right way also when the user stands still.
- The map follows the current position.
- The direction buttons pan the map. Panning stops the following, and the map stays where the user left it, so they can look at something for as long as they want.
- Holding Select for 1 to 3 seconds and releasing it re-centres the map on the current position and turns following back on. The map does not return by itself.
- If the current position is outside the plan's map, the screen says so and shows in which direction the map lies.
- If there is no GPS fix, the map can still be viewed and panned. The marker and age line follow the rules in [section 3](#3-dashboard).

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
- Recording is started and stopped on the track screen with Right (see [section 2](#2-screens-and-navigation)). Starting is immediate; stopping asks for confirmation.
- While recording, a REC mark is shown on every screen.
- Recording continues while the screen is off.
- Powering off (holding Select for 3 s) while recording saves everything recorded so far and stops the recording. While recording, the hint that appears at 1 s also says "Recording will stop". When the device is turned on again it is not recording; the user starts again with Right on the track screen.
- The track screen shows live figures: distance, elapsed time, total ascent, total descent and average speed.
- The track screen shows a simple line plot of the track so far.
- The recorded file stays valid if the device loses power or the battery runs out during recording.

## 8. Settings

**V1.** The following settings are available and are kept across power cycles. They are stored in the device itself, not on the SD card, so they survive a missing or replaced card:

| Setting | Values |
|---------|--------|
| Backlight brightness | Adjustable |
| Screen timeout (time until the screen dims; it turns off 10 s later) | 15 s / 30 s / 60 s / never |
| Deep sleep after (time with no button press until deep sleep, when not recording) | 2 min / 5 min / 15 min. Default 5 min. |
| Units | Metric / imperial |
| GPS update rate | Adjustable |
| Track logging interval | 1 s / 5 s / 10 s |
| Active plan | Any plan on the SD card |
| Touch | On / off |

## 9. Power

### Sleep and wake

**V1.**

- The screen dims after the screen timeout with no button press, and turns off 10 seconds later. With the timeout set to 15 s, the screen dims at 15 s and turns off at 25 s.
- After the "deep sleep after" time with no button press (a setting, default 5 min), the device goes into deep sleep, unless a track is being recorded.
- The user can also put the device into deep sleep at once by pressing Left and Right together, for example after checking the way for the next hour.
- Touching the screen never wakes the device.

**Waking.** The press that wakes the device only wakes it; it does nothing else, so nothing happens before the user has seen the screen. Waking is protected against stray presses in a pocket or backpack, more strongly the more the wake costs:

| State | How to wake | Then |
|-------|-------------|------|
| Screen dimmed | Any button | Same screen as before |
| Screen off (device awake, for example while recording) | Any button | Same screen as before. If no second button press follows within about 5 s, the screen turns off again, so a stray press costs only a few seconds of screen. |
| Deep sleep | Hold any button for about 1 s. A shorter press does nothing. | Dashboard |
| Powered off | Hold Select for 3 s. Other buttons do nothing. | Dashboard |

**Stuck buttons.** A button held for more than about 10 s is ignored until it is released, so something pressing on it in a backpack cannot keep the device awake. Powering off still works, because it happens at 3 s.
- Holding Select for 3 seconds powers the device off.

**Deep sleep and powered off are different states.**

| | Deep sleep | Powered off |
|---|---|---|
| Starts | Automatically, after a period with no button press, or at once with Left and Right together; never while recording | When the user holds Select for 3 s, or at low battery |
| Meant for | A break: the user will look again soon | The end of the day, or storage between trips |
| GPS, display, SD card | Asleep but powered. The GPS keeps its satellite data, so the next fix is fast. | Power cut. The first GPS fix afterwards is slower (about 30 s to a few minutes outdoors). |
| Battery use (estimate, to be measured) | About 3–6 weeks on a full battery | About 2–3 months on a full battery |
| Wake | Hold any button for about 1 s | Hold Select for 3 s |

### First GPS fix after waking

**V1.** Until the GPS has a fix, the screen shows "Searching…" and the last known position with its age (see [section 3](#3-dashboard)). Expected waits outdoors, to be measured on the device:

| Situation | Typical wait |
|-----------|--------------|
| Woken from deep sleep after less than about 2–4 hours | About 1–5 s |
| Woken from deep sleep after longer | About 25–35 s |
| Turned on after powered off | About 30 s to a few minutes |

Under trees or in a deep valley it takes longer. The GPS is not woken during deep sleep to keep its data fresh; battery life comes first.

### Low battery

**V1.**

- A low-battery warning is shown at about 3.5 V.
- At about 3.4 V the device closes any track file being recorded and powers off.

### Battery life targets

**V1. Requirement:** the device can be trusted for **2–3 hiking days without charging**, with normal use: recording about 10 hours a day with the screen on about 20% of the time, and powered off at night. That is about 30 hours of recording, plus a margin, because a lithium battery gives less in the cold and as it ages. The typical trip is a hut-to-hut hike, where some huts have electricity and others do not. A user who wants more can charge from a power bank, also while using the device (see [Charging](#charging)).

The targets below are with the 2000 mAh battery. They are goals, not measured values. Estimated range for recording: about 26 h without power saving, about 58 h with it (REVIEW.md B-47), so power saving is required in V1:

- While recording, the GPS uses its power-save mode where the logging interval allows it (5 s and 10 s).
- The MCU rests between tasks instead of running all the time.
- The accelerometer is switched off whenever the screen is off.
- Lights on the modules that stay on all the time are removed if measuring shows they matter.

Battery life is measured on the prototype. If recording lasts less than about 40 hours, a larger battery is used.

**V1.** The battery must not be charged below 0 °C; the user charges indoors (see [HW.md](HW.md)).

| Usage | Target |
|-------|--------|
| Screen always on, GPS active | 16–25 hours |
| Screen on about 20% of the time, GPS always on (recording a track) | 40–50 hours |
| Deep sleep with occasional wake | Days to weeks |
| Powered off | Months |

### Charging

**V1.**

- The device has one USB port (micro-USB). It is used for both charging and file transfer.
- The battery is charged over USB.
- The device can be used while it charges.
- While USB is plugged in, the battery level cannot be measured. The device shows that it is on USB power instead of a battery level.

**Open.** Showing the charging state (charging or full) on screen. It depends on a hardware question in [HW.md](HW.md).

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
| 7 | Is the charging state (charging or full) shown on screen? | Section 9 |
| 8 | What each touch gesture does on each screen (candidate: zooming the map) | Sections 2, 5 |
