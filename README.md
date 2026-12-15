# TEG Robotics

Robotics / Coding / AI curriculum materials for The Tribal School, Ratanakiri (Grades 6–12, English + Khmer).

## Lessons

| Module | Topic | Student game |
|---|---|---|
| M4 | Buttons & Serial Monitor (smart chicken-coop door) | [Coop Door Quest v2](M4-buttons-serial/coop-door-quest-v2.html) |

## Coop Door Quest v2 (M4)

A single HTML file that works offline. Open it in Chrome or Edge.

- **Quizzes and games**: inputs/outputs, wiring, HIGH/LOW, setup vs loop, bug hunt, Serial Monitor, servo, distance, toggle, speed round.
- **Wiring Workbench**: connect the button, resistor, LED, servo and ultrasonic sensor to the Arduino, check, then power on and test.
- **Block Coder** (Grades 6–9): blocks run on a virtual Arduino and show the real C++.
- **Code Lab** (Grades 10–12): type real Arduino C++, verify, upload to a virtual Arduino, pass mission tests.
- **Teacher dashboard** (🔒 Teacher, PIN protected): student status, stars grid, top mistakes, CSV export.

### Collecting student progress
- **Online**: this copy already sends every answer to the TEG Google Sheet (no setup on student laptops). The teacher enters the secret Sheet read key once in Teacher → Data & Sync, then presses "Pull from sheet" to see the whole class.
- **Offline**: students tap "Send progress" and send the code (e.g. on Telegram), or save a backup file on each laptop. Import them in Data & Sync.

Pins: button 2, LED 13, servo 9, ultrasonic Trig 6 / Echo 7. The smart door challenge uses servo pin 3 (change `CHAL_SERVO` in the file).
