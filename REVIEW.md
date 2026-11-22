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
| A-2 | No spare pins for sleep power switch, USB detection, charging detection | MCU changed to the Raspberry Pi Pico (original 2020 board): 26 pins, 21 used, 5 spare. USB detection and battery voltage are built in. |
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
- [ ] B-15. What does the altitude show before the first GPS correction, or after weeks asleep when the stored correction is stale?

**Time, units, language**

- [ ] B-16. GPS time is UTC and there is no time zone setting. How does the device know local time, and which clock decides "one file per day"?
- [ ] B-17. Which coordinate format: decimal degrees, degrees-minutes-seconds, or a local grid?
- [ ] B-18. Does "imperial" change temperature and pressure too, or only distance, altitude and speed?
- [ ] B-19. Is the interface English only?

**Recording**

- [ ] B-20. Stopping and starting again on the same day: same file or a new one? What about a hike that crosses midnight?
- [ ] B-21. What is recorded with no GPS fix: nothing, or a gap?
- [ ] B-22. Is elapsed time wall time or moving time? Standing still also adds false distance from GPS jitter unless filtered.
- [ ] B-23. Should the recorded track also be drawn on the map screen, over the planned route?
- [ ] B-24. Why is "GPS update rate" a user setting separate from the logging interval, and what values does it take?

**Map and plan**

- [x] B-25. Does the map follow the position automatically, and return to following after the user pans? **Decision:** it follows; panning stops following until the user re-centres (hold Select 1–3 s). No automatic return, so the user can look at something as long as they want.
- [ ] B-26. Is the map always north-up?
- [ ] B-27. Does a plan hold one route or several (multi-day)? Does it include named points such as huts and water?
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

## Group C: open questions that must be closed before implementation

- [ ] C-35. Map source, plan tool form, plan folder format (product.md questions 4–6). These define the interface between the device and the plan tool. Most free map tile services forbid bulk downloading, so the source decides whether the tool can work as described.
- [ ] C-36. Route drawing in the plan tool is a large feature. Can V1 accept GPX import only?
- [ ] C-37. Zoom levels (product.md question 3) and touch gestures (question 8): in or out for V1?
- [ ] C-38. Manual altitude entry (product.md question 1): in or out for V1?

## Group D: project

- [ ] D-39. Is this one device for the owner, or something others will build or use? Changes calibration, error handling and documentation.
- [ ] D-40. Bench checks only possible with the hardware: GPS module version and sensors (HW.md questions 1–2), display driver chip (question 3). Question 1 decides whether barometric altitude exists at all.
- [ ] D-41. Which goes first, the device firmware or the plan tool? Suggestion: firmware, with hand-made test plans, once the plan folder format is fixed.
- [ ] D-42. Preferred toolchain? Suggestion: C/C++ on the Pico SDK, with the logic testable on a PC.
