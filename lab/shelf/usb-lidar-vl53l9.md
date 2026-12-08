---
tool: USB LiDAR VL53L9
does: "Open (MIT) 34 x 30 mm USB-C board joining ST's VL53L9CX 3D depth sensor (54 x 42 zones, 5 cm to 8.8 m) and a motion sensor, streaming about 35 depth frames a second in a documented format to a Web Serial browser app with a live point cloud, recording and a no-board replay mode; KiCad files, firmware and production files published"
verdict: shelf
verdict_note: "new single-maker board; needs the electronics bench and fabrication to make one"
come_back_when: "b10 (Electronics bench) is scoped, or a kids-ed or measuring job wants a small 3D depth sensor; a replay-only test first if someone's recording can be found (none ships in the repository), and a board only once b14 prices it and Charles says yes to that figure"
blocks: [10, 14]
brief: usb-c-lidar-vl53l9
report: depth-sensor-usb-lidar-vl53l9
reviewed: 2026-12-08
draft: false
gives: [a live 3D point cloud in the browser, depth frames as documented numbers, recorded sessions that replay with no board, board tilt from a motion sensor]
needs_beside: [the board made from the open files, an ST-Link programmer to flash it, a computer with desktop Chrome or Edge, indoor light]
waits_on: [b10, b14, web-serial]
stack_parts: [kids-ed, family-players, s09, b10, b14]
reusable_idea: "Give a sensor a documented stream format and a replay mode, so software can be written and checked against recordings before any hardware is on the desk"
could_unlock: "Afterward you could have a kids-ed explainer show a child their own room as a live 3D point cloud from a thumb-sized sensor plugged into a laptop, and have Claude read the saved recordings as numbers to measure a room or an object (kids-ed, family-players, web-serial, s09), once b10 puts a board on the desk and Charles says yes to its price; joined with a phone's own motion tracking it could become a cheap room scanner (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (no board, no recording, not priced) · Tested: a decoder written from the published packet format read a made-up stream correctly and rejected damaged packets; real distances need ST's library (depth-sensor-usb-lidar-vl53l9 report)
- 2026-12-01 · Shelf · Discovery, unattended (usb-c-lidar-vl53l9)
