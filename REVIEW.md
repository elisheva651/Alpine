# Alpine GPS: review before implementation

A review of [product.md](product.md) and [HW.md](HW.md) to find everything that is unclear, contradictory or undecided before implementation starts. Implementation does not start until every group below is closed.

## How this review works

- The questions are in four groups. The owner answers one group at a time.
- After each answer, the decision is written into [product.md](product.md) or [HW.md](HW.md), and the question is marked closed here with a one-line summary of the decision.
- When a group is closed, it is reviewed again for anything the answers changed or left open.
- Question numbers are kept as they are, even when questions are closed or removed, so that they can be referred to by number.
- New questions found along the way are added to the group they belong to, with the next free number.
- product.md and HW.md are the reference. This file only tracks the questions; where it and the reference files disagree, the reference files win and this file is corrected.

## Group A: conflicts in the material (closed)

| # | Question | Decision |
|---|----------|----------|
| A-1 | Which file is the reference? | product.md and HW.md. README only points to them and repeats nothing. |
| A-2 | No spare pins for sleep power switch, USB detection, charging detection | MCU changed to the Raspberry Pi Pico (original 2020 board): 26 pins. USB detection and battery voltage are built in. After later decisions (B-8, B-12) 24 pins are used and 2 are spare; the current allocation is in HW.md. |
| A-3 | Touch IRQ "wakes the device" vs "touch never wakes" | Touch never wakes the device. IRQ is used only while the screen is on. |
| A-4 | Battery wired straight to the power pin would get 5 V from USB | A one-way part between the charger unit's OUT+ and the Pico's VSYS pin (see A-7). |
| A-5 | Dashboard on every wake | Screen dims at the timeout, turns off 10 s later; a button press returns to the same screen. Dashboard only after deep sleep. |
| A-6 | One USB socket or two | One socket, the Pico's micro-USB, for charging and file transfer. One extra wire from the Pico's VBUS pin to the charger unit's input. |
| A-7 | Battery protection part: diode or transistor? | Transistor (P-channel MOSFET on an adapter board), gate to VBUS. Charger board IN− stays unconnected so its protection keeps working. Wiring in HW.md. |
| A-8 | Charger unit current: keep 1 A (resistor marked 122) or lower to about 0.4 A (3 kΩ)? | Keep 1 A. Fallback if copies get interrupted or the board runs hot in the case: swap to 3 kΩ. |

## Group B: behaviour that is not defined

**Buttons**

- [x] B-6. How does the user start and stop recording, re-centre the map, and pick the active plan? **Decision:** Select = next screen (short) and power off (3 s). Right = action inside a screen: start recording at once, stop after "Up = stop" confirmation; next value or open a line in settings (the active plan is a settings line). Map: hold Select 1–3 s to re-centre. Up + Down = touch on/off. Table in product.md section 2.
- [x] B-7. Does the button press that wakes the device also perform its action? **Decision:** it only wakes. Protection grows with cost: dimmed, any press; screen off, any press, back off after about 5 s without a second press; deep sleep, hold a button about 1 s. A button held over about 10 s is ignored until released. Recessed buttons added to the enclosure question (HW.md question 6).

**Power**

- [x] B-8. What is the difference between "powered off" and automatic deep sleep? **Decision:** powered off is deeper. A P-channel MOSFET on GP14 cuts power to the GPS, display and SD card (about 2–3 months instead of 3–6 weeks, estimated; slower first GPS fix afterwards). It wakes only by holding Select 3 s. Low battery also powers off. Deep sleep keeps everything powered for a fast resume. HW.md question 5 closed.
- [x] B-9. How long is the "longer period" before deep sleep, and is it a setting? **Decision:** a setting, 2 / 5 / 15 min, default 5 min. Left + Right together puts the device into deep sleep at once (only the screen turns off while recording).
- [x] B-10. If the user powers off while recording, does recording stop? Does it resume on wake? **Decision:** it saves and stops; the power-off hint warns "Recording will stop". It does not resume on wake. Recording stays in V1.
- [x] B-11. What wait for the first position after waking is acceptable? **Decision:** acceptable as it comes: about 1–5 s after a short deep sleep (GPS kept in backup mode), about 30 s after a long one, 30 s to minutes after powered off. "Searching…" and the last position with its age are shown meanwhile. No GPS refresh during deep sleep. product.md section 9.

- [x] B-47. How long must the device record on one charge, and does the 2000 mAh battery achieve it? **Decision:** requirement 2–3 hiking days without charging (about 30 h of recording, about 40 h with margin for cold and ageing). Keep the 2000 mAh 103450; power saving is required in V1 (product.md section 9). If the prototype measures under about 40 h, move to a larger battery. Do not charge below 0 °C.

**Compass and altitude**

- [x] B-12. There is no accelerometer, so the compass is only correct when the device is held flat. Acceptable, or add one (I2C only, no new pins)? **Decision:** add an accelerometer, so the heading and the map arrow are correct when the device is tilted, including when standing still. The GY-601N1 on hand is used, on its own wires (GP2, GP3) and its own power switch (GP26), off in deep sleep and when powered off. How it is read is HW.md question 7; fallback is a plain accelerometer board.
- [x] B-46. Which pressure sensor: the DPS310 on the GPS module or the BMP388 board on hand? **Decision:** the DPS310 on the GPS module (GEP-M10-DQ); nothing extra to wire. The BMP388 is kept as a spare.
- [x] B-13. The compass needs calibrating by the user (rotating the device). Where does that flow live? **Decision:** a settings line, at any time. Until a calibration has been completed once, every wake from deep sleep and every power-on asks "Calibrate now? Right = start" (any other button: later). Incomplete calibrations are not saved; the heading shows "not calibrated" until done. The device also offers recalibration by itself when the measured field strength stays clearly off for a while. product.md section 3.
- [x] B-14. Magnetic north or true north? The map arrow needs true north; the plan tool could store the local correction in the plan. **Decision:** true north, marked "T". The device calculates the declination itself from the GPS position and the date with the built-in World Magnetic Model; no plan or setting needed. The model is renewed about every 5 years (next expected December 2029), and the firmware is updated with it. product.md section 3.
- [x] B-15. What does the altitude show before the first GPS correction, or after weeks asleep when the stored correction is stale? **Decision:** never corrected: "—" until the first good GPS fix. Correction older than about 3 hours: altitude greyed with "~". At the first good fix after waking the altitude jumps straight to the corrected value; after that the adjustment is gradual. The correction is kept in the device with its time. product.md section 4.

**Time, units, language**

- [x] B-16. GPS time is UTC and there is no time zone setting. How does the device know local time, and which clock decides "one file per day"? **Decision:** a time zone setting, UTC−12 to UTC+14 in 15-minute steps, default UTC+2; summer time is changed by hand. "One file per day" follows the local date; times inside the GPX file stay in UTC. A time zone carried by the plan is Future. product.md sections 3, 7, 8, 11.
- [x] B-17. Which coordinate format: decimal degrees, degrees-minutes-seconds, or a local grid? **Decision:** decimal degrees with five decimal places (about 1 m), for example 46.55370° N, 8.56120° E. A coordinate format setting (degrees-minutes-seconds, local grids) is Future. product.md sections 3, 11.
- [x] B-18. Does "imperial" change temperature and pressure too, or only distance, altitude and speed? **Decision:** one setting changes everything. Metric: m, km, km/h, °C, hPa. Imperial: ft, mi, mph, °F, inHg. product.md section 8.
- [x] B-19. Is the interface English only? **Decision:** English only in V1. Texts are kept in one place in the firmware so translations can be added later (Future). Plan names can contain accented Latin letters (ü, é, ô); other alphabets are not displayed in V1. product.md sections 2, 11.

**Recording**

- [x] B-20. Stopping and starting again on the same day: same file or a new one? What about a hike that crosses midnight? **Decision:** same local date, same file; each start adds a new part (GPX track segment). A recording running at midnight stays in the file it started in; the next start after midnight opens the new day's file. The track screen figures cover the whole day's file. product.md section 7.
- [x] B-21. What is recorded with no GPS fix: nothing, or a gap? **Decision:** no point is written without a fix. A loss under about 1 minute continues the line; a longer loss starts a new part in the file. On the device the stretch without a fix is drawn as a grey dashed straight line, so it is seen as "not measured". Distance counts that straight line; ascent and descent stay correct (pressure sensor). The track screen shows "No GPS fix: track paused". product.md section 7.
- [x] B-22. Is elapsed time wall time or moving time? Standing still also adds false distance from GPS jitter unless filtered. **Decision:** the track screen shows both: Elapsed (all recording time today) and Moving (only above about 1 km/h), with Distance, Ascent and Descent; no average speed there. Distance is added only while moving; ascent and descent ignore changes under about 3 m; the file is not filtered. On the dashboard, Right or a touch on the speed switches it from current speed (white) to an average counted from that moment, only while moving (coloured), and back. Deep sleep or power-off ends the averaging. product.md sections 2, 3, 7.
- [x] B-23. Should the recorded track also be drawn on the map screen, over the planned route? **Decision:** yes. Today's track is drawn on the map: planned route red and dashed, walked track blue and solid (colours later changed by B-50), a stretch without a GPS fix grey and dashed. It stays after recording stops, until a new day's file starts. The device draws from a thinned copy kept in memory; the file keeps every point. product.md sections 5, 7.
- [x] B-24. Why is "GPS update rate" a user setting separate from the logging interval, and what values does it take? **Decision:** the setting is removed; the device chooses the rate itself (once a second with the screen on; following the logging interval, with power-save mode, when recording with the screen off). The track logging interval (1 / 5 / 10 s) stays as the user's one setting. product.md sections 8, 9.

**Map and plan**

- [x] B-25. Does the map follow the position automatically, and return to following after the user pans? **Decision:** it follows; panning stops following until the user re-centres (hold Select 1–3 s). No automatic return, so the user can look at something as long as they want.
- [x] B-26. Is the map always north-up? **Decision:** always north-up. The map never turns, so the planned direction and the way already walked stay where the hiker saw them; the arrow shows which way the hiker faces. A small "N" marks north. Heading-up is not planned. product.md section 5.
- [x] B-27. Does a plan hold one route or several (multi-day)? Does it include named points such as huts and water? **Decision:** a plan holds one or more route lines, all drawn the same (a multi-day trip can be one plan or one plan per day; variants and side trips work the same way). A plan also holds named points taken from the route file: one marker style, name cut to about 12 letters, up to about 50 per plan (to be confirmed with the plan format, C-35). ("All drawn the same" later changed by B-54: a plan is organised by days.) Different symbols per kind of point are Future. product.md sections 5, 6, 11.
- [ ] B-28. What ground area and detail do you expect? A 20 km route at readable topographic detail is a large image, which makes zoom levels and the folder format more or less forced.

**Failures and USB**

- [ ] B-29. What happens with no SD card, a full card, or a corrupt plan? Does the dashboard still work?
- [ ] B-30. A 64 GB card comes formatted as exFAT, and Windows will not reformat it to FAT32 from its menus. Should the firmware support exFAT so the user never formats anything?
- [ ] B-31. A wall charger and a computer both put power on the USB socket. Should the device show "USB connected" only when a computer mounts it, and keep working normally on a charger?
- [ ] B-32. Does recording stop when a computer mounts the card? It has to, technically.
- [ ] B-33. How does a non-technical user update the firmware, or is that out of scope for V1?
- [ ] B-34. The resistive touch layer needs a calibration step. Is a one-time calibration screen acceptable?

**Found during the review**

- [x] B-43. HW.md kept settings on the SD card, so a missing card would lose them. **Decision:** settings are kept in the Pico's flash.
- [x] B-44. How are GPS values shown without a fix? **Decision:** last position greyed with "No GPS fix" and its age; hollow marker on the map; speed unavailable; time continues from the device clock. Table in product.md section 3.
- [x] B-45. Is track recording in V1? **Decision:** yes. It was briefly moved to Future and then restored: recording is a key feature, and the hardware is planned to support it. Battery life while recording is B-47.

- [x] B-48. Should the device get WiFi, so plans can be added without a cable (raised by the owner during B-27)? It needs a different MCU board (Raspberry Pi Pico W) and changes principle 4, "No wireless". **Decision:** no wireless in V1; the Pico stays. The plan tool must work on a phone as well as a computer, so a plan can be changed while travelling. A direct connection between phone and device (by cable or wireless) is Future; in V1 a plan reaches the device through a computer, or with the SD card in a card reader. product.md sections 1, 6, 11.
- [x] B-49. Can the user load screenshots of a map app (any size) into the plan tool as the plan's map (raised by the owner after B-27)? **Decision:** yes, in V1, alongside the fetched map. Any size; the user crops away the app's bars and buttons and places each screenshot on the tool's map (how: B-51, B-52); several per plan, the last added on top where they overlap; the fetched map fills the rest. The device route still comes from the route file. Scans and photos of paper maps stay Future. product.md sections 5, 6, 11.
- [x] B-50. Screenshots already carry red, blue and green lines, the colours the device used for its route and track. Which colours should the device draw in? **Decision:** planned route magenta and dashed, walked track black and solid, no-fix stretch grey and dashed; every line, the position marker and the arrow get a thin white edge. product.md section 5.
- [x] B-51. How is a screenshot placed on Earth: by hand or by matching points (raised by the owner after B-49, tried in design/plan-tool-simulator.html)? **Decision:** both, and the user can switch while placing. By hand: see-through over the tool's map, drag, resize and turn. By points: the screenshot opens beside the map and can be zoomed; the user matches up to 8 places, 2 place it, from the 3rd the tool checks the points (more than about 30 m off is marked red) and proposes the map place of each new point for the user to confirm. product.md section 6.
- [x] B-52. Can the tool predict how a screenshot should sit, once it is roughly placed (raised by the owner)? **Decision:** yes, in V1, as a "Suggest a better fit" button that compares the lines of both maps near the user's placement. It never moves the screenshot by itself: a switch shows either the user's placement or the suggestion, labelled, and the user chooses "Use suggestion" or "Keep mine". The tool recommends matching 2 points first; it says so when it finds no clear fit; it is not offered on satellite pictures. Tested only on generated pictures so far, to be confirmed on real screenshots. A trained recognition model is Future. product.md sections 6, 11.
- [x] B-53. How does the user get the tool's map to the hike area (raised by the owner while trying the simulator)? **Decision:** a place search by name, a "my location" button, and the tool opens on the area last worked on. A new screenshot appears in the middle of the map as the user sees it. The search service's usage rules are to be confirmed. product.md section 6.
- [x] B-54. Is a plan organised by days (screenshots and route lines grouped as Day 1, Day 2, …, the owner's original idea for the tool), and does the device show the days? **Decision:** yes, in the tool and on the device: the device matches the tool. Each day has its own screenshots, route lines and named points (later changed by B-56: days are stretches of one route, screenshots belong to the plan); a one-day hike is a plan with one day. This changes B-27, where all lines were drawn the same. How the device shows the days is B-56. product.md sections 5, 6.
- [x] B-55. Which map does the plan tool show (raised while trying the simulator)? **Decision:** OpenTopoMap, with a satellite view the user can switch to. The standard OpenStreetMap map is dropped: less mountain detail, and its servers refused the prototype's requests. The fit suggestion (B-52) works against OpenTopoMap only. OpenTopoMap's usage rules are to be confirmed; the map that goes to the device stays part of C-35. product.md section 6.
- [ ] B-56. How does the device show the days of a plan: which day is shown, how the user changes it, and how the other days' lines and screenshots appear? **Decided so far:** the route is one continuous line and a day is a stretch of it with its own start and end, so days can be changed by moving a start or an end (raised by the owner: ending a day earlier or later than planned on the trail). A day usually starts where the one before ended but can start further on; the stretch between is not walked (bus, cable car), and Day 1 need not start at the route's beginning (raised by the owner while trying the simulator: a screenshot or trace rarely starts exactly where the day starts). Screenshots belong to the whole plan, not to a day; this changes B-54. In V1 the user moves today's end on the device with "Today ends at": a list of the named points and day ends ahead, with distance along the route and height gain when the route has heights, plus "End here"; the next day starts from it, days are added or removed as needed, the plan on the card is unchanged, and "Reset days to plan" undoes it. Still open: how the active and other days are drawn, and what moving today's end does to a not-walked stretch. product.md sections 5, 6, open question 9.

## Group C: open questions that must be closed before implementation

- [ ] C-35. Map source, plan tool form, plan folder format (product.md questions 4–6). These define the interface between the device and the plan tool. Most free map tile services forbid bulk downloading, so the source decides whether the tool can work as described. Inputs from B-48: the tool must work on a phone screen; a plan as a single file is easier to handle on a phone than a folder; changing only the route and points of a plan, without downloading the map again, would help when travelling.
- [ ] C-36. Route drawing in the plan tool is a large feature. Can V1 accept GPX import only? Inputs from trying the simulator: the owner often has only screenshots, no GPX file, so the route has to be drawn in the tool; tapping every bend is too much work. The simulator now tries "Follow trails": the user taps the start, each junction where they choose a way, and the end, and BRouter (a free route planner on OpenStreetMap paths, brouter.de) finds the trail between taps, with heights. BRouter's usage rules are to be confirmed, and trails missing from OpenStreetMap cannot be followed.
- [ ] C-37. Zoom levels (product.md question 3) and touch gestures (question 8): in or out for V1?
- [ ] C-38. Manual altitude entry (product.md question 1): in or out for V1?

## Group D: project

- [ ] D-39. Is this one device for the owner, or something others will build or use? Changes calibration, error handling and documentation.
- [ ] D-40. Bench checks only possible with the hardware: GPS module version and sensors (HW.md questions 1–2), display driver chip (question 3). Question 1 decides whether barometric altitude exists at all.
- [ ] D-41. Which goes first, the device firmware or the plan tool? Suggestion: firmware, with hand-made test plans, once the plan folder format is fixed.
- [ ] D-42. Preferred toolchain? Suggestion: C/C++ on the Pico SDK, with the logic testable on a PC.
