---
title: "Thumb-Sized USB-C 3D Depth Sensor - USB LiDAR VL53L9"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [usb-lidar-vl53l9]
brief_url: ""
draft: false
---
# Thumb-Sized USB-C 3D Depth Sensor - USB LiDAR VL53L9

Discovery Brief · 2026-12-01 · written unattended by the first look (no chat, no questions)

From a shared X post, a video post read from its caption only: this brief never describes what the video shows. The caption describes a 34 × 30 mm USB-C board joining ST's VL53L9CX depth sensor and a motion sensor, streaming about 35 depth frames a second to a browser app, with the KiCad design, firmware and production files all available and "source in the replies". The replies were not seen. The post credits Laan Labs; the open repository that matches every figure in the caption is by Remi De Coster, and its README lists Laan Labs as a user of the board. So the match is Assumed. Tags: Published = from the maker's own pages or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **b10 (Electronics bench) is scoped, or a kids-ed or measuring job wants a small 3D depth sensor; a replay-only test first if someone's recording can be found (none ships in the repository), and a board only once b14 prices it and Charles says yes to that figure.** Nothing in the tech itself stops Claude using it: the design, firmware and browser app are open, the data format is documented, and the app replays recordings with no board attached.

## What it is

- **The board:** a 34 × 30 mm USB-C device with four M3 mounting holes. It carries ST's VL53L9CX direct time-of-flight depth sensor (54 × 42 zones, 5 cm to 8.8 m, 55° × 42° view), a 6-axis motion sensor (LSM6DSV16BX) and an STM32C5 microcontroller. (Published: repository README)
- **What it sends:** about 35 depth frames a second and motion data at 120 Hz over USB serial, in a documented binary format with a checksum on every packet (about 520 kB/s). Single-letter commands start and stop it. (Published)
- **The browser app:** TypeScript and Three.js, connects with Web Serial (Chrome and Edge only), shows a live point cloud, depth map, top view and board tilt; records sessions to a file and plays them back, and has a replay mode with no board. Depth is worked out in the browser. A small Python checker also reads the stream. (Published: application README)
- **Files:** a KiCad 10 project with Gerbers, parts list and placement files; firmware built with TinyUSB. Flashing needs an ST-Link programmer. (Published)
- **Licence:** MIT for the board, firmware and app. ST's depth-processing library inside the app is under ST's own licence (SLA0111): it may only be used with ST sensors. (Published)
- **Status:** marked "Validated"; work began July 2026 and the validated firmware and demo app landed on 2026-11-12. (Published: commit history)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| USB LiDAR VL53L9 (board, firmware, browser app) | Shelf | b10 is scoped or a kids-ed or measuring job wants a depth sensor; a replay test if a recording is found; a board on b14's price and Charles's yes |

## Where it fits

- Harness steps: s09 Check for real (a depth picture of a room or object that Claude can read as numbers). (Assumed)
- Blocks: b10 Electronics bench (flashing and testing the board), b14 Fabrication and parts accounts (ordering the board made and assembled from the open files). (Assumed)
- Stack parts: `kids-ed` (a live point-cloud explainer in the browser, like the shelf row `web-serial` already pictures for boards), `family-players` (a scanning project to do together). (Assumed)
- It leans on the shelf row `web-serial`: the browser app is a Web Serial page. (Published)
- It would replace: nothing that runs today. (Assumed)

## What we could use it for

- **Now (Inferred):** nothing running. Claude could read the documented format today and load the browser app in replay mode once it has a recording; the repository ships none (checked 2026-12-01).
- **Later (Tech Scout, Inferred):** (1) a kids-ed explainer built on the web-serial work, where a child points the board at the room and sees a live 3D point cloud (kids-ed, family-players); (2) a first measuring tool for s09: Claude reads a saved recording as numbers and reports a distance or a size; (3) with a phone's own motion tracking, as one user showed, a small room scanner whose scans could be checked against a model drawn in pascal-editor. Left out: putting it on a moving robot, which needs a mapping system none of these rows has.
- **Cannot:** be reached from a cloud session: it is a USB device on a person's computer, and Web Serial needs desktop Chrome or Edge (Published for the browser; Assumed for the cloud). Map a room by itself: the motion sensor's heading drifts and it is not a mapping system, by its users' own words (Published). Work well in direct sunlight: 940 nm depth sensors of this kind are disturbed by it (Published: a reader comment on the sensor's launch article).

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Claude writes the page that reads it; a person plugs it in. (2) Which job: a small depth sensor for a kids-ed explainer or a measuring helper. (3) Build or buy: no ready-made board is sold; it would be ordered made from the open files once b10 and b14 exist.

## What we checked

The saved post caption (a video post: caption only). Read today: the USB-LiDAR-VL53L9 repository (README, application README, file list and commit history, through the GitHub connector), the Laan Labs GitHub page and lab site, CNX Software's article on the VL53L9CX (mass production from July 2026; ST has not published the chip price; ST's X-NUCLEO-53L9A1 board is $100), the Rau7han VL53L9-UNO-Q-LiDAR repository, and two built-in searches. The board is a single maker's open project, validated two weeks ago, with two outside users so far. Tech Scout was seated on this brief on 2026-12-01 (full mode, run in the filing session itself rather than a separate helper) and wrote the "Later" line and the shelf row's `could_unlock`.

## What else does this job

- **ST's own X-NUCLEO-53L9A1 board** ($100) with ST's tools: the maker's own route, needs a development board under it. (Published)
- **A phone's built-in LiDAR** (recent iPhone Pro models) with a scanning app: no new hardware for room scans. (Assumed)
- **Smaller ST depth sensors** (8 × 8 zones and fewer) on ready-made carrier boards from hobby shops: cheaper, far coarser. (Published: reader comment on the launch article)
- What Claude does today without it: nothing; no depth sensing runs.

## What others are building with it

1. **Laan Labs:** joined the board with an iPhone and ARKit for live 3D scanning, with meshing, coloured point clouds and a scan of a whole apartment, on under about $50 of hardware (the board's README, not Laan Labs' own page). Shown working: a video, linked from the board's README; not watched. https://github.com/RemiFM/USB-LiDAR-VL53L9 (Published)
2. **Rau7han, VL53L9-UNO-Q-LiDAR:** firmware changes and a native dashboard running the board on an Arduino UNO Q, measured at about 35 to 36 frames a second, with photos; written with a DIY Projects Labs tutorial. It says the heading drifts and "this is not SLAM". Shown working: photos and stated test figures. https://github.com/Rau7han/VL53L9-UNO-Q-LiDAR (Published)

## Requirements check

- arch-renders: not this tool's job. (Assumed)
- family-arcade and game-dev: not this tool's job; the games take no sensor input. (Assumed)

Serving no listed speed run is a reason for Shelf with a when, never Never.

## Risks and cover

- **Who made it:** the post credits Laan Labs, the files are Remi De Coster's; the post's own source link was not seen. Cover: treat the repository as the source and check the replies before any order. (Assumed)
- **New and from one maker:** validated on 2026-11-12, no releases yet. Cover: replay mode first, then one board. (Published for the date)
- **Licence split:** the processing library is ST-only; fine for this sensor, not reusable elsewhere. (Published)
- **Cost unknown:** ST has not published the sensor price and the board's total has not been priced today. Cover: price it under b14 before anything is ordered; nothing is bought without Charles's yes. (Published for ST; Assumed for cover)
- **Laser near eyes:** the sensor uses an invisible infrared emitter; ST's parts of this kind are normally eye-safe class 1, not checked today. (Assumed)

## If adopted

What gets built: a page, built on the existing Web Serial work, that shows the board's live point cloud and lets Claude read a saved recording as numbers; later, a small scanning or measuring explainer for kids-ed. Dollars: not priced today (board fabrication, the sensor and an ST-Link programmer). His hours: plugging in and holding the board for a short recording, about 15 minutes (Assumed). Proof of done: a recording of a room made with the board plays back in the page, and Claude reports the distance to a wall from it within a few centimetres of a tape measure.

## Test run, if we do one

- The one test problem: in replay mode, with no board, load the app and have Claude read the documented frame format and report distances from a recording.
- Input: the published app and its replay mode. No sample recording ships in the repository (its app folder holds only the board model, checked 2026-12-01), so a recording has to come from someone who has a board.
- Variants worth comparing: the browser app against the Python checker for reading frames.
- Questions only a test can settle: does replay mode run in a cloud workspace browser; how hard the ST processing library makes reading depth outside the app; how a real board behaves indoors versus by a window.
- Run place: the chat workspace (replay only; a real board needs a person's computer with Chrome or Edge).

## Sources

- The shared X post's caption, saved by the Post Reader
- github.com/RemiFM/USB-LiDAR-VL53L9 (README, application README, commits) — read 2026-12-01
- github.com/laanlabs — read 2026-12-01
- labs.laan.com — read 2026-12-01
- cnx-software.com/2026/06/22/st-vl53l9cx-direct-time-of-flight-3d-lidar-supports-5cm-to-9m-range-2-3k-zones-resolution — read 2026-12-01
- github.com/Rau7han/VL53L9-UNO-Q-LiDAR — read 2026-12-01
