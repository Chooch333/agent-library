---
title: "Thumb-Sized USB-C 3D Depth Sensor - USB LiDAR VL53L9"
type: rd-report
brief: usb-c-lidar-vl53l9
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [usb-lidar-vl53l9]
report_url: ""
clips:
  - env: Cloud workspace, packet decoder on a made-up stream
    anchor: decoder
    file: packet_decoder_result.json
clips_home: "/mnt/project-files/lab-outputs/depth-sensor-usb-lidar-vl53l9/ (decoder script written from the published format, and its result)"
draft: true
---
# Thumb-Sized USB-C 3D Depth Sensor

## USB LiDAR VL53L9 (open board by Remi De Coster) · ST VL53L9CX sensor

**Test problem:** Study whether Claude can read this board's depth stream from its published description alone, before any board is made, and what still stands between a recording and real distances.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

A 34 by 30 mm USB-C board carrying ST's VL53L9CX depth sensor (54 by 42 zones, 5 cm to 8.8 m, a 55° by 42° view), a motion sensor and a small microcontroller. It streams about 35 depth frames a second and motion data 120 times a second over USB serial to a browser app (TypeScript and Three.js, joined with Web Serial) that shows a live point cloud and can record and replay sessions (Published, brief 2026-12-01). KiCad board files, firmware and the app are MIT; ST's depth-processing library inside the app is under ST's own licence and may only be used with ST sensors (Published). It is new: validated in November 2026; the repository now shows 257 stars and 24 forks, no releases and no sample recording (Published, repository page as fetched today).

### How it runs

- **Where:** plugged into a computer with desktop Chrome or Edge, or anything that reads a serial port (Published).
- **Subscription cost:** none (Published).
- **Cost to make one:** not priced: no board is sold, and the maker says they are "exploring" selling assembled ones; one user's whole setup is cited at under about $50 of hardware (Published). Flashing needs an ST-Link programmer (Published).
- **How Claude controls it:** single-letter commands (`L` depth on/off, `I` motion on/off, `C` calibration, `V` device info) and a documented packet stream (Published).
- **Needs:** the board made from the open files (blocks 10 and 14), an ST-Link, indoor light (Published, brief).

## 02 Findings

From the README's packet table alone, Claude wrote a decoder that reads the stream correctly: on a made-up one-second stream (35 depth frames, 110 motion samples, about 526 KB) it kept all 143 good packets, rejected both packets we deliberately damaged by their checksum, skipped junk bytes, and did it in 2 milliseconds (Tested). The made-up stream's size matches the README's stated ~520 kB/s, so the published figures hang together (Tested). The gap is the next step: a depth frame is 14,842 raw bytes, and turning it into distances needs ST's processing library, which runs inside the app under ST's licence; that step was not tried (Published for the library; not tested). There is still no recording to replay, so the brief's replay test stays waiting. Verdict stays **Shelf**: no board on a desk, no recording, and the board unpriced.

**143 / 143** good packets decoded, 2 / 2 damaged ones rejected (Tested)

**~526 KB** per second of stream, against ~520 kB/s published (Tested)

**14,842** raw bytes per depth frame, needing ST's library to become distances (Published)

### Inputs the workflow must supply

- A recording from someone with a board, or the board itself (made from the open files and flashed with an ST-Link).
- The browser app or ST's library to turn raw frames into distances.
- Desktop Chrome or Edge for the live view.

### Harness the Total Harness project needs to build

- The decoder as a small reader that saves frames and motion samples from a recording.
- A depth step: run the app's replay and read its distances out, rather than re-creating ST's library.

## 03 Experiment parameters

With no board and no recording available, we tested the one thing that needs neither: whether the published stream format is complete enough to write a working reader from.

**Test input:** the packet table in the board's README (20-byte header with sync bytes, type, version, sequence, microsecond time and length; payload; CRC-32 checksum; little-endian).

**The test:** write a decoder from that table; build a made-up one-second stream to the same layout (35 depth frames of 14,842 bytes, motion samples of 24 bytes, one byte damaged inside a depth frame, junk bytes inserted); decode it.

**Capabilities tested:** the format's completeness; checksum rejection; recovery after junk; speed.

**Not tested, because:** no recording ships with the repository and no board exists here, so the app's replay mode and real depth values were not tried; the app was not built, since it would mean installing a small outside project's packages; ST's depth library was not run; packet type numbers and the motion payload size were our placeholders, as the README names the types without numbers in the part read.

**Output:** a JSON result with packet counts and timing.

**Settings:** 35 depth frames and 110 motion samples in one second; random payload bytes.

**Machines and versions:** the cloud workspace (Ubuntu 24.04, Python 3.13, standard library only).

**What we measured:** packets kept, packets rejected, decode time, stream size.

**Side checks:** stream size against the published rate (Tested).

**Saved test files:** `/mnt/project-files/lab-outputs/depth-sensor-usb-lidar-vl53l9/packet_decoder_test.py` and `packet_decoder_result.json`.

## 04 Results by test environment

### Cloud workspace, packet decoder on a made-up stream

Ubuntu 24.04 · Python 3.13 · **Verdict: Shelf**

Output: `packet_decoder_result.json`

- **Time:** 0.002 s to decode one second of stream (Tested).
- **Cost:** $0 (Tested).
- **Quality:** 143 of 143 good packets kept; 2 of 2 damaged packets rejected; junk skipped (Tested). Real depth values not reached.
- **Verdict:** Shelf.
- **Verdict note:** the stream format is complete enough to read without the board's own tools, but distances still need ST's library or the app's replay, and no recording exists to replay. Come back when block 10 is scoped or a kids explainer or measuring job wants a depth sensor; a recording from a board owner first, then a board once block 14 prices it and the figure gets a yes.

## 05 Use cases

### Now

- Nothing running; the decoder is ready for a recording (Tested on made-up data).

### Later

- A kids explainer that shows a child their room as a live 3D point cloud (Assumed, from the brief).
- Claude reading a saved recording as numbers to measure a wall or an object (Assumed).

### Cannot

- Map a room by itself: the motion sensor drifts and it is not a mapping system (Published, brief).
- Work well in direct sunlight (Published, brief).
- Be reached from a cloud session; it is a USB device (Assumed).

## 06 Requirements check

| Requirement | Answer | Path |
|---|---|---|
| arch-renders, family-arcade, game-dev | **Not this tool's job** | None takes sensor input (Assumed). Shelf with a when, not Never. |

## 07 Risks and cover

- **Distances depend on ST's licensed library.** Cover: use it only with this ST sensor, inside the app (Published).
- **No board for sale and no price.** Cover: price it under block 14 before any order (Published for the maker's note).
- **Credit unclear between the post and the repository.** Cover: treat the repository as the source (Assumed, from the brief).

## 08 If adopted

- **What gets built:** the reader for recordings; a depth step through the app's replay; later a point-cloud explainer.
- **Dollars:** not priced; one user cites under about $50 of hardware, plus an ST-Link (Published).
- **Your hours:** about 15 minutes to plug in and make a recording, once a board exists (Assumed, from the brief).
- **Proof of done:** a room recording plays back and Claude reports the distance to a wall within a few centimetres of a tape measure.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Thumb-Sized USB-C 3D Depth Sensor - USB LiDAR VL53L9 (usb-c-lidar-vl53l9), 2026-12-01.
- github.com/RemiFM/USB-LiDAR-VL53L9 — packet format, commands, licences, stars, cost note, read 2026-12-08 (the fetched copy of the page was dated 2026-11-30).
- Test result: `packet_decoder_result.json`, 2026-12-08.
