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
- **The plan tool**, a web page or similar interactive tool used on a computer or a phone to prepare hiking plans, at home or while travelling. Plans are then copied to the device's SD card.

### Principles

1. **Battery life comes first.** The device is used where it cannot be recharged. It sleeps whenever it is not being looked at, and every feature is judged by what it costs in power. Longer is always better; the targets are in [section 9](#9-power).
2. **Preparation happens at home, not on the trail.** Anything that needs typing, internet or a large screen is done in the plan tool. On the trail the device only displays and records.
3. **Easy for a non-technical user.** No installing software, no running scripts, no entering coordinates by hand.
4. **No wireless, fully offline.** The device has no WiFi or Bluetooth and never needs internet or a phone signal. Everything it shows (map, route, points) is stored on its SD card, and its position comes from satellites, which work anywhere. Files move over USB or by removing the SD card.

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
| Dashboard | Nothing | Nothing | Switches the speed between current and average (see [section 3](#3-dashboard)) |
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

**V1.** Touching the speed on the dashboard switches it between current and average, the same as Right (see [section 3](#3-dashboard)).

**V1. Touch calibration.** The touch layer reports raw numbers that differ a little from screen to screen, so the device learns once how they match the screen: the user touches 3 crosses shown one after the other (a fingernail is most precise). The result is kept in the device itself, like the settings.

- It is asked for at power-on until it has been done once, before the compass calibration prompt.
- Any button skips it, because a faulty touch layer must not lock the user out. The device then uses built-in default values, measured on the screen on hand when the firmware is written, and asks again at the next power-on.
- It is not repeated on a schedule: a resistive touch layer stays stable for the life of the device. A settings line, "Touch calibration", repeats it when taps land in the wrong place, for example after the screen is replaced, after a hard knock, or after years of use. Whether cold shifts it enough to matter is to be checked in winter testing.

**Open.** What other touch gestures do on each screen. Zooming the map in and out is a candidate use for touch.

### Language

**V1.** The interface is in English only. The texts are short and are kept in one place in the firmware, so that translations can be added later without changing the screens. Plan names can contain accented Latin letters (for example ü, é, ô), because Alpine place names need them; names in other alphabets are not displayed correctly.

### Screen order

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
| Speed | GPS. Current speed, or an average the user starts; see [Speed: current and average](#speed-current-and-average). |
| Latitude and longitude | GPS. Shown in decimal degrees with five decimal places (about 1 m), for example 46.55370° N, 8.56120° E: the format phones, map sites and rescue services use. |
| Time | GPS, shown as local time according to the time zone setting (see [section 8](#8-settings)) |
| GPS fix quality and satellite count | GPS |
| Battery level | Battery voltage |

A value from GPS is never shown as current when there is no fix, and never as a zero value. Without a fix:

| Value | Shown as |
|-------|----------|
| Latitude and longitude | The last known position, greyed, with "No GPS fix" and its age (for example "last fix 12 min ago") |
| Position marker on the map | A hollow or grey marker at the last known position, with the same age line. No marker if there has been no fix since waking from deep sleep. |
| Speed | Unavailable |
| Time | Keeps running from the device's own clock once GPS has set it. Unavailable only if it has never been set. |
| Altitude | Still shown, from the pressure sensor; greyed with "~" if its correction is old. See [section 4](#4-altitude-pressure-and-temperature). |
| GPS fix quality and satellite count | "No fix", with the number of satellites in view |

### Speed: current and average

**V1.** The speed normally shows the current speed, in white. The user can switch it to an average, to measure their pace over a stretch:

- Pressing Right on the dashboard, or touching the speed, switches to the average. The value is shown in colour with the label "AVG SPEED", and is counted from that moment.
- Pressing Right or touching the speed again switches back to the current speed. The next average starts from zero.
- The average counts only the time the device is moving (faster than about 1 km/h, adjusted in testing), so a stop to drink or rest does not lower it.
- It works with or without a recording.
- Averaging needs the GPS, and it does not keep the device awake. Going into deep sleep or powering off ends it, and the speed is back to current at the next wake. During a recording the GPS stays on, so averaging continues while the screen is off.
- Without a GPS fix the average holds its value and continues when the fix returns.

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

The correction only follows the weather, not the user's height, so climbing or descending while the device sleeps does not make it wrong. It does become old when the weather changes. The device keeps the correction, with the time it was last updated, in the device itself, and shows how far the altitude can be trusted:

| Correction | Altitude shown as |
|------------|-------------------|
| Updated less than about 3 hours ago | Normal |
| Older than about 3 hours (for example after a night powered off) | Greyed, with "~" in front, until the first good GPS fix |
| Never made (first use, or the stored correction was lost) | "—" until the first good GPS fix, because the error can be 100–200 m or more |

At the first good GPS fix after waking, the altitude goes straight to the corrected value and the "~" disappears; the user does not watch it creep. From then on the adjustment is gradual, as above. The 3-hour limit is adjusted during testing.

**Open.** Manual entry of a known altitude (for example from a trail sign) as an optional extra correction.

### Temperature

**V1.** The temperature shown is measured inside the device. It can read a few degrees above the outside air, because of heat from the electronics, a hand or a pocket. It is an approximate value and is presented as such. There is no separate outside-air sensor.

### Pressure

**V1.** The pressure shown is the measured pressure at the device's location, not converted to sea level.

## 5. Plans and the map screen

### What a plan is

**V1.** A hiking plan is a folder prepared by the plan tool and copied to the SD card. It contains:

- The map of the hike area, already positioned on Earth, so the device needs no alignment by the user. The map is the one the plan tool fetches, screenshots the user took of a map app, or both (see [section 6](#6-the-plan-tool)). Where a screenshot covers an area, it is shown instead of the fetched map; the fetched map fills the rest.
- The planned route, as one continuous line from the start of the hike to its end. A variant or a side trip (a summit detour, a bad-weather alternative) is a separate side line.
- Days. A plan is organised by days (Day 1, Day 2, …), the same way as in the plan tool. A day is a stretch of the route with its own start and end: the plan stores the route once, and the place on it where each day starts and ends. Each day starts where the one before ended, so the days follow each other along the route without gaps. The device is for hiking: a day is walked, or at most cycled, and the device treats both the same. Stretches between days by car, bus, train or cable car are Future (section 11). Day 1 does not have to start at the beginning of the route, nor the last day end at its end, because a route file or a screenshot rarely starts exactly where the hike starts; the route outside the days is drawn like the rest of the route. Moving a start or an end changes the days without changing the route. A one-day hike is a plan with one day. Screenshots and the fetched map belong to the whole plan, not to a day. The user can change the days on the trail (see below). On the map all days are drawn the same (see [Map screen](#map-screen)).
- Named points, such as a hut, a spring, a pass or a junction to watch for. They come from the route file loaded into the plan tool; nothing is typed on the device. A plan holds up to about 50 points (to be confirmed when the plan format is defined).

Several plans can be stored on the card. The user chooses the active plan on the device.

### Choosing the day

**V1.** The user chooses which day of the plan is the active day ("today") by hand, in the settings. The device does not guess it from the position or the date, and does not ask in the morning; the choice is made quick instead.

- "Day" is the first line of the settings screen, and the settings screen always opens on it, so no scrolling is needed. From the dashboard it takes three presses of Select to reach it.
- Left and Right change the day at once, one press per day, with no confirmation and no extra screen. The value stops at Day 1 and at the last day; it does not wrap around.
- The line shows where the day ends, not only its number, for example "Day 2 of 4 › Refuge Elena": the name of the named point where the day ends, "Route end", or the distance along the route when the end is not at a named point. The user can see the right day is chosen without opening anything.
- The map screen shows the active day in a corner ("Day 2 of 4"), so a day not changed in the morning is noticed on the map.
- The active day is kept through sleep and power-off. Choosing another plan starts at Day 1. A plan with one day shows "Day 1 of 1" and cannot be changed.
- The active day is the day "Today ends at" changes (below), and the day the map shows as the current one.

**Future.** Touching the day label on the map to step to the next day. Not in V1 because touch can be off, and a touch in the wrong place could change the day unnoticed.

### Changing the days on the trail

**V1.** The user can end a day earlier or later than planned, on the device, without the plan tool.

- A settings line, "Today ends at", right below the "Day" line, shows where the active day ends.
- Selecting it opens a list of the places ahead on the route: the named points and the planned day ends, in route order. Each shows the distance along the route from the current position and, when the route carries heights, the height gain. The planned end is marked. The last entry, "End here", ends the day at the current position.
- Choosing a place moves today's end there, and the next day starts from it. Ending a day earlier than planned can add a new last day, which ends where the last planned day ended. Ending it past the next day's end removes that day, and the later days are renumbered.
- The plan on the card is not changed. The device keeps the changed days alongside it, through sleep and power-off, and a "Reset days to plan" line brings back the days as planned.

### Map screen

**V1.**

- Shows the map of the active plan with the planned route drawn on it, as a magenta dashed line. Magenta is almost never used on hiking maps, so the route stays distinct also on a screenshot whose trails are already red, blue or green.
- Draws every day of the plan the same way, magenta and dashed: the active day is not highlighted, so the whole route stays equally clear, including past the end of today. A small marker labelled "Day 1 end", "Day 2 end", … shows where each day ends. Which day is active is shown by the day label (below).
- Shows the plan's named points, each as a marker with its name next to it. All points use the same marker. A name longer than about 12 letters is cut short.
- Shows the track walked today (the same one as on the track screen, see [section 7](#7-track-recording)) as a black solid line, so the user sees where they left the planned route and can find the way back along their own track. A stretch walked without a GPS fix is a grey dashed line. The track stays on the map after recording stops, until a new day's file is started.
- Every line the device draws, the position marker and the heading arrow have a thin white edge, so they stand out on any map background, light or dark.
- Shows a marker at the current GPS position and an arrow for the compass heading. The arrow's position comes from GPS and its direction from the tilt-corrected compass, corrected to true north like the map, so it points the right way also when the user stands still.
- The map is always north-up, like a paper map, and never turns. This is the least confusing for a hiker: where they plan to go and where they came from stay in the same place on the screen whichever way they turn, and the names printed on the map stay upright. The arrow shows which way the hiker faces. A small "N" in the corner marks north.
- The map follows the current position.
- The direction buttons pan the map. Panning stops the following, and the map stays where the user left it, so they can look at something for as long as they want.
- Holding Select for 1 to 3 seconds and releasing it re-centres the map on the current position and turns following back on. The map does not return by itself.
- Shows the active day in a corner, for example "Day 2 of 4" (see [Choosing the day](#choosing-the-day)).
- If the current position is outside the plan's map, the screen says so and shows in which direction the map lies.
- With no SD card, no plan or a damaged plan, the screen says so (see [section 7](#sd-card-missing-full-or-damaged)).
- If there is no GPS fix, the map can still be viewed and panned. The marker and age line follow the rules in [section 3](#3-dashboard).

**V1. Map detail.** The map is shown in close-up detail: one screen shows about 0.4 × 0.5 km of ground, about 2 m per screen pixel, comparable to a 1:10,000 map (OpenStreetMap zoom level 16 at Alpine latitudes). Chosen by trying three levels on a real map in the screen simulator; it showed trails, bends, huts and lakes most clearly. The plan's map is prepared at this detail. A plan stays small for the SD card: about 30 MB for a 20 km route with 1 km of map on each side, about 150 MB for a 100 km trek (estimates).

**V1. Map area.** The plan holds map only in a band along the route (side lines included), not a whole rectangle. The user chooses the width in the plan tool, per plan: 0.5, 1 or 3 km on each side of the route, default 1 km. 1 km covers the usual detours, side trips and nearby huts; 3 km is for remote treks where a descent into the next valley may be needed. Screenshots extend the map wherever they reach beyond the band. Outside the map the device still shows the position, the route and the track, and says in which direction the map lies (see the map screen, below). A screenshot made at less detail is enlarged to fit, and looks less sharp than the fetched map.

**Open.** Zoom levels: whether the user can also zoom out to see further ahead (C-37). In close-up one screen shows only about 5 to 10 minutes of walking.

## 6. The plan tool

**V1.** An interactive tool that prepares a plan. It is not part of the device firmware. It works on a computer and on a phone screen, so a plan can also be changed while travelling, for example the evening before a hike. Preparing a plan needs an internet connection, to fetch the map. The intended flow:

1. The user opens the tool, on a computer or a phone. Nothing has to be installed.
2. The user loads a route as a GPX file exported from any route-planning site, or draws the route on a map in the tool. Named points saved in the file (huts, water, junctions) and every route line in it are taken into the plan.
3. Optionally, the user adds screenshots of a map app they trust (see below).
4. The user chooses how wide a band of map to take around the route (0.5, 1 or 3 km on each side, default 1 km; see [section 5](#5-plans-and-the-map-screen)) and presses one button to export. The tool fetches the map for that band, in close-up detail, and writes the plan folder.
5. The user copies the plan folder to the device's SD card.

**V1. Screenshots as the map.** Besides the map the tool fetches, the user can add screenshots of any map app or site, so the device shows the map they are used to (trail colours, huts, signposts). A plan can have several screenshots, for example one after another along a long route.

- **Any size.** A screenshot from a phone, a tablet or a computer is accepted, upright or sideways.
- **Crop.** The user drags a frame around the part that is map, leaving out the app's own bars, buttons and search box.
- **Place on Earth.** Each screenshot is placed on the tool's map, which gives its position, scale and turn; this is why the size of the screenshot does not matter. There are two ways, described below, and the user can switch between them at any time while placing a screenshot.
- **Overlaps.** Where screenshots overlap, the one added last is shown.
- The lines the map app drew on the screenshot are only part of the picture. The route the device draws still comes from the route file or the tool's drawing (step 2).

**V1. The tool's map.** The map shown in the tool, for finding the area, placing screenshots and drawing the route, is OpenTopoMap: a free topographic map made from OpenStreetMap data, with contour lines, trails, peaks and huts. A satellite view can be switched on instead, because it can show the ground where a map has little detail. The standard OpenStreetMap map is not used: it showed less detail in mountains, and its servers refused the prototype's requests. OpenTopoMap runs on volunteer servers; its usage rules for the tool are to be confirmed. This is the map the user looks at in the tool; which map goes to the device is part of open question 5.

**V1. Finding the area on the tool's map.**

- A search box on the map finds a place by name (a village, a peak, a hut) and moves the map there. Searching happens when the user presses Enter or Go, not while typing. The free OpenStreetMap search service allows this kind of light use (its usage rules to be confirmed when the tool is built).
- A "my location" button moves the map to where the user is, if the browser allows it.
- The tool remembers the area the user last worked on, in that browser, and opens there.
- A new screenshot appears in the middle of the map as the user sees it at that moment; the map does not jump elsewhere. So the user first moves the map to the area, then adds the screenshot.

**V1. Placing by hand.** The screenshot is shown see-through over the tool's map. The user drags it, and resizes and turns it (two fingers on a phone, a corner handle or the mouse wheel on a computer), until its trails lie on the trails of the tool's map, then confirms. Buttons turn it by 1°, make it level, and bring it to the middle of the map.

**V1. Placing by points.** The screenshot opens in a panel beside the map, where it can be zoomed (two fingers, mouse wheel or buttons) and moved, so a place can be tapped precisely.

- The user taps a recognisable place on the screenshot (a summit, a hut, a junction, a lake), then the same place on the map. This makes one matched point. Up to 8 points per screenshot.
- After 2 points the screenshot is placed. From the 3rd point on, the tool checks the points against each other: each point shows how far it is from where the others put it, and a point more than about 30 m off is marked red so the user can correct or remove it. Points far apart give the best result.
- From the 3rd point on, the tool also proposes the map place: as soon as the user taps the screenshot, a pin appears on the map where the tool expects that place. The user confirms it, drags it, or taps the right place on the map.
- A point can be moved by dragging its pin on the map, or removed.

**V1. Fit suggestion.** The tool can suggest a better placement by comparing the lines of the screenshot with the lines of the tool's map (trails, roads, rivers, shorelines, contour lines), ignoring colours, names and symbols.

- The user asks for it with a "Suggest a better fit" button. It is available in both ways of placing. When placing by points it is available after 2 matched points, and the tool recommends matching 2 points first, because then the suggestion only needs to correct small errors and is more reliable. When placing by hand it works only if the screenshot is already roughly in place.
- The tool never moves the screenshot by itself. It shows the suggestion with how far it would move, turn and resize the screenshot, and how sure the tool is. A switch shows either the user's placement or the suggestion, never both at once, with a clear label on the map saying which one is shown. The user chooses "Use suggestion" or "Keep mine". When the suggestion is used, the matched points move with the screenshot.
- If the lines do not match clearly, the tool says so and suggests nothing, rather than guess. If the user's placement already matches, it says that too.
- The comparison works only against OpenTopoMap. On the satellite view it is not offered, because edges in a photo (trees, rock, shadow) are not map lines and gave confident wrong answers in testing.
- The screenshot itself is never changed by the comparison; only where it sits.
- Tested so far only on generated test pictures, not on real screenshots: placements 10 to 290 m off were brought back to within about 2 to 6 m, a screenshot of a different area got no suggestion, and a correct placement was left alone. To be confirmed on real screenshots, which carry the app's labels, buttons and drawn lines.

**V1. Days in the tool.** The user marks on the route where each day starts and where it ends, day by day; each day starts where the one before ended (stretches by car, bus, train or cable car between days are Future). Without a route file the user marks the route in the tool (how is C-36), and while tapping its points can make any point the start or the end of a day, so the route and the days are marked in one pass. A day can also be added from the list of days, the first day included: for the first day the user taps where it starts and then its way; a later day starts where the last one ended, and the user then marks its way, or taps its end on the route when route is left after the last day. The tool shows the days as Day 1, Day 2, … with the stretch of route each one covers; a start or an end can be moved later. A route file with several lines gives one day per line. Screenshots are not attached to a day: they are the map of the whole plan, whichever days they cover.

A working prototype of this section is [design/plan-tool-simulator.html](design/plan-tool-simulator.html). Where it and this file differ, this file wins.

In V1 a plan reaches the device through a computer, with the device plugged in by USB (see [section 10](#10-file-transfer)), or by putting the SD card in a card reader. A plan made on a phone therefore needs a computer or a card reader to reach the device; a direct connection between phone and device is Future.

**Open.** The exact form of the tool, the map source it uses, and the plan folder format. These are defined later.

## 7. Track recording

**V1.**

- Records the hike as a standard GPX file on the SD card, one file per day. The day is the local date, according to the time zone setting, and the file is named by it. The times inside the file are in UTC, as the GPX standard requires, so any program that opens the track shows them correctly.
- Stopping and starting again on the same local date continues that day's file. Each start adds a new part to the file (a GPX "track segment"), so a map program shows one track with a gap where the device was not recording, and nothing has to be joined at home.
- Midnight does not cut a recording. A recording that is running at midnight stays in the file it started in; the next recording started after midnight goes into the new day's file.
- Each point has latitude, longitude, altitude and time. The altitude is the corrected barometric altitude from [section 4](#4-altitude-pressure-and-temperature).
- The logging interval is configurable: 1 s, 5 s or 10 s.
- **Without a GPS fix no point is written.** The file contains only positions the GPS really measured. While recording without a fix, the track screen shows "No GPS fix: track paused"; the REC mark stays on.
  - A loss shorter than about 1 minute (adjusted in testing): the track continues as one line.
  - A longer loss: the next point starts a new part in the file, so a map program at home shows a gap.
  - On the device, the stretch walked without a fix is drawn as a grey dashed straight line, from the last point before the loss to the first point after it. The different line shows that this stretch was not measured. A break where recording was stopped is left empty.
  - Distance counts that straight line, the shortest the stretch can have been. Ascent and descent stay correct during the loss, because altitude comes from the pressure sensor.
- Recording is started and stopped on the track screen with Right (see [section 2](#2-screens-and-navigation)). Starting is immediate; stopping asks for confirmation.
- While recording, a REC mark is shown on every screen.
- Recording continues while the screen is off.
- Powering off (holding Select for 3 s) while recording saves everything recorded so far and stops the recording. While recording, the hint that appears at 1 s also says "Recording will stop". When the device is turned on again it is not recording; the user starts again with Right on the track screen.
- The track screen shows live figures: distance, elapsed time, moving time, total ascent and total descent. They cover the whole of the day's file: after a break they continue from where they were instead of starting from zero.
  - **Elapsed** is all the time spent recording that day, including standing still.
  - **Moving** is only the time the device is moving faster than about 1 km/h (adjusted in testing). It is the figure to compare with the walking times on trail signs, which do not include breaks.
  - **Distance** is added only while moving. A GPS position wanders by a few metres when the device is still, and this must not add distance during a stop.
  - **Ascent and descent** count a change only once it passes about 3 m (adjusted in testing), so sensor noise on flat ground does not add up to false climbing.
  - There is no average speed on the track screen; the dashboard has one that the user starts and stops (see [section 3](#3-dashboard)).
  - The filtering applies only to these figures. Every measured point is written to the file as it is.
- The track screen shows a simple line plot of the day's track so far. The same track is drawn on the map screen (see [section 5](#5-plans-and-the-map-screen)).
- A full day at one point per second is about 36,000 points, more than the device can hold in memory. For drawing, the device keeps a thinned copy of the day's track (fewer points on straight stretches). The file on the card keeps every point.
- The recorded file stays valid if the device loses power or the battery runs out during recording.

### SD card missing, full or damaged

**V1.** The device always starts and works without the SD card: the settings and the compass calibration are kept in the device itself. The dashboard (position, heading, altitude, pressure, temperature, speed) works normally.

- **No card, or no plan on it.** The map screen says "No SD card" or "No plan on the card". The other screens work normally.
- **No recording without a card.** The track screen says "No SD card: cannot record", and Right does not start a recording. So a missing card is seen before the hike, on the track screen. There is no backup store inside the device (Future, section 11).
- **Card removed or failing while recording.** Recording stops and the screen says "SD card removed: recording stopped". The track is written to the card in small pieces every few seconds, so what was recorded up to then is kept and at most the last few seconds are lost. When a card is back, the user starts recording again with Right; on the same local date it continues the day's file (see above).
- **Card full.** Recording stops and the screen says "Card full: recording stopped". With a 64 GB card this is practically impossible: a day's track is under 1 MB.
- **Damaged plan.** In the settings, a plan the device cannot read is shown as "damaged" and cannot be chosen. If the active plan is damaged, the map screen says "Plan can't be read: prepare it again in the plan tool". The other screens work normally.

## 8. Settings

**V1.** The following settings are available and are kept across power cycles. They are stored in the device itself, not on the SD card, so they survive a missing or replaced card:

| Setting | Values |
|---------|--------|
| Day | Day 1 to the last day of the active plan. The first line; the settings screen opens on it (see [section 5](#choosing-the-day)). |
| Backlight brightness | Adjustable |
| Screen timeout (time until the screen dims; it turns off 10 s later) | 15 s / 30 s / 60 s / never |
| Deep sleep after (time with no button press until deep sleep, when not recording) | 2 min / 5 min / 15 min. Default 5 min. |
| Units | Metric / imperial. One setting changes every value shown. Metric: metres, kilometres, km/h, °C, hPa. Imperial (the units used in the United States): feet, miles, mph, °F, inHg (inches of mercury). Recorded GPX files are always in metres, as the standard requires. |
| Time zone | UTC−12 to UTC+14, in 15-minute steps. Default UTC+2 (Alpine summer time). GPS gives the time without a time zone, so the user sets it here; there is no automatic change for summer time, the user moves the setting by one hour. |
| Track logging interval | 1 s / 5 s / 10 s. Also the user's battery control for the GPS while recording: a longer interval gives a longer battery life (see [section 9](#9-power)). |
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

- The device chooses by itself how often the GPS works out a position; there is no setting for it. With the screen on: once a second, so the map and the speed feel live. Recording with the screen off: the GPS follows the track logging interval, and uses its power-save mode where the interval allows it (5 s and 10 s).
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
- The device can be used while it charges from a wall charger or a power bank: all screens, sleep and recording work as usual, so it can be charged from a power bank on the trail while recording. Only a computer takes the device into file transfer (see [section 10](#10-file-transfer)).
- While USB is plugged in, the battery level cannot be measured. The device shows that it is on USB power instead of a battery level.

**Open.** Showing the charging state (charging or full) on screen. It depends on a hardware question in [HW.md](HW.md).

## 10. File transfer

**V1.**

- When the device is plugged into a computer over USB, the SD card appears on the computer as a USB drive. Plans are copied on and recorded tracks are copied off.
- Any SD card works as it comes from the shop, small or large (the device reads both card formats, FAT32 and exFAT). The user never formats a card.
- **Computer or charger.** The device tells a computer from a charger by itself, with nothing to press. A computer "talks" to the device over the cable's data wires within about a second of being plugged in (the USB handshake); a wall charger or a power bank only gives power. Power with a handshake: a computer, and the card goes to it. Power without a handshake: a charger, and the device works normally while charging. A computer that is asleep or switched off gives no handshake, so the device only charges until it wakes. A charge-only cable (one without data wires) cannot carry the handshake, so the drive does not appear; a normal data cable is needed. To be confirmed on the board.
- While a computer has the card, the device shows a "USB connected" screen.
- **A computer plugged in while recording.** The recording wins: the device and the computer cannot use the card at the same time, and a recording never stops without the user choosing it. The device keeps recording, charges, and shows "Computer connected. Recording continues. Up = pause and connect".
  - Up pauses the recording, saves everything so far, and the drive appears on the computer.
  - Any other button closes the message and recording continues; the computer then only charges the device. Stopping the recording on the track screen later also makes the drive appear.
  - A press on a dimmed or dark screen only wakes it and does nothing else (section 9), so Up pressed by accident in a pack cannot pause the recording. Up acts only while the message is on a lit screen.
  - When the computer is unplugged after such a pause, the device asks "Resume recording? Right = resume"; any other button leaves it paused. Resuming continues the day's file as a new part, and the figures continue (section 7). A recording the user stopped on the track screen is not offered for resuming.
- When unplugged, the device returns to normal operation.

### Firmware update

**V1.** The user can install new firmware without tools and without installing anything, for example the renewed World Magnetic Model expected in December 2029 (section 3), or a fix.

- A settings line, "Firmware update", asks for confirmation and restarts the device in update mode. The device then appears on the computer as a USB drive named RPI-RP2. The user drags the new firmware file (a .uf2 file) onto it; the device installs it and restarts by itself.
- **Backup: a pinhole.** If a broken update stops the device from starting, the settings line cannot be reached. A small hole in the case lets the user press the Pico's own update button (BOOTSEL) with a paperclip while plugging in the cable, which gives the same RPI-RP2 drive. The update mode is built into the Pico's chip and cannot be erased, so the device cannot be left unusable by a bad update.
- Settings and the compass calibration are kept through an update: the firmware keeps them in a part of the memory that an update does not overwrite. To be confirmed when the firmware is written.
- Nothing on the SD card is touched by an update.

## 11. Future features

| Feature | Description |
|---------|-------------|
| Progress against the plan | Distance walked and remaining along the route, distance off route, remaining ascent |
| Scanned or photographed paper maps | Using a scan or a photograph of a paper map as the plan's map. Screenshots of map apps are V1 (section 6); a photograph also needs its tilt and lens bending corrected. |
| Plans from a phone to the device | Sending a plan from a phone straight to the device: by cable (the device appears on the phone as a USB drive), or wirelessly, which needs a board with WiFi (Raspberry Pi Pico W) and changes principle 4 |
| Symbols for named points | A different marker for each kind of point (hut, water, pass, summit) instead of one marker for all |
| Other languages | The interface in languages other than English. Left-to-right languages (German, French, Italian) first; right-to-left languages need mirrored screens and are a larger step. |
| Coordinate format setting | Showing the position in degrees, minutes and seconds, or in a national map grid (for example the Swiss grid), to match paper maps |
| Time zone from the plan | The plan tool writes the time zone of the hike area into the plan, and the device uses it instead of the setting while that plan is active |
| Fit suggestion by a trained recognition model | A ready-made model that finds matching places between two different-looking maps, so the tool could place a screenshot from a rougher start, or with no start at all. It is a large download and slow on a phone. The V1 fit suggestion (section 6) compares lines and needs a rough placement first. |
| Travel stretches between days | A stretch of the plan covered by car, bus, train or cable car, between two days or inside one, shown differently from the route and not counted as walked. In V1 the days follow each other without gaps and are walked or cycled. |
| Recording without the SD card | A small backup store inside the device (the Pico's own memory, about 1 to 2 days of track in a compact form) used when the card is missing or fails; the track is moved to the card as a normal day file when a card is back. |
| Aligning a map on the device | Marking "I am here" on a map picture in the field, as a fallback when a plan was not prepared in the tool |

## Open questions

| # | Question | Affects |
|---|----------|---------|
| 1 | Is manual entry of a known altitude wanted, in addition to the automatic GPS correction? | Section 4 |
| 2 | Closed (REVIEW.md B-23, B-50): the planned route is drawn on the map in V1, magenta and dashed. See section 5. | Section 5 |
| 3 | Does the map need zoom levels? | Sections 5, 6 |
| 4 | Form of the plan tool: a web page hosted online, or a page stored on the device's SD card. It must work on a phone screen (REVIEW.md B-48). | Section 6 |
| 5 | Which map source the plan tool uses, and its usage rules | Section 6 |
| 6 | Plan folder format | Sections 5, 6 |
| 7 | Is the charging state (charging or full) shown on screen? (REVIEW.md B-57) | Section 9 |
| 8 | What each touch gesture does on each screen (candidate: zooming the map). Decided so far: touching the speed on the dashboard (section 3). | Sections 2, 5 |
| 9 | Closed (REVIEW.md B-56): how the device shows the days of a plan. See section 5. | Sections 5, 6 |
