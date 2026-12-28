---
title: "Seven-Dollar Satellite Listener - ESP32 Space Observatory"
type: discovery-brief
discovered: 2026-12-28
tools: [esp32-space-observatory, esp-sdr]
brief_url: ""
draft: false
---
# Seven-Dollar Satellite Listener - ESP32 Space Observatory

Discovery Brief · 2026-12-28

Judged as a home science build, and for what the idea behind it makes possible. Tags: Published = from the maker's own pages or another source checked today. Assumed = our judgment. Inferred = Claude's own answer, not yet confirmed. Nothing here was tested by us.

**Verdict · Shelf, both parts.** The satellite listener is real and worth building one day as a small science project. The bigger find is underneath it: a very common Wi-Fi chip can also act as a small listening radio.

## What it is

- **The board.** An ESP32 is a thumb-sized computer with Wi-Fi built in, sold for a few dollars and used in countless home gadgets. This project uses one version, the Seeed XIAO ESP32-C6 (about $5), plus a stick-on antenna (about $2). (Published)
- **The trick.** Normally the chip turns radio waves into Wi-Fi and throws the raw signal away. In September 2026 a team called ESPARGOS published a hidden route that hands the raw signal to software. Their program is ESP-SDR. Change the software and the same chip listens for something else. (Published)
- **What this project adds.** It listens for Starlink Direct to Cell, the Starlink service that talks to ordinary phones. Because that signal is made for phones, a phone-sized antenna is enough. (Published)
- **What it hears.** Each satellite's repeating "here I am" announcement, which carries a number that can be matched to a named satellite. Also the same kind of announcement from 4G and 5G towers. (Published)
- **What it does not do.** No internet access. No calls, messages or anyone's data. It never transmits. (Published)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| ESP32 Space Observatory (the satellite listener) | Shelf | A first maker board has been loaded from its guide, a computer that can run the decoder is at hand (Mac, Linux or Raspberry Pi), and there is a yes to about $7 in parts |
| ESP-SDR (the listening-radio program underneath) | Shelf | The first ESP32 board for any maker build is on the desk; then a test run |

## Where it fits

- Harness steps: s09, check for real. It is a cheap sense the stack does not have. It removes no current blocker. (Assumed)
- Blocks: b10, Electronics bench. (Assumed)
- Stack parts: `kids-ed` (a maker guide and a sky page). (Assumed)
- Shelf rows it joins: `web-serial` (a board talking to a web page), `sael-explainer-format` (the 3D page style). (Assumed)
- It would replace: nothing that runs today. (Assumed)

## What we could use it for

- **Now (Published):** the sky page at listentospace.com shows which satellites are passing over a place. It needs only a browser, no parts and no sign-up. These are predictions, not reception.
- **Later (Tech Scout, Inferred):**
  1. Afterward you could build a small receiver from a maker guide and watch an Explore sky page light up each satellite as the board hears it (`kids-ed`, `web-serial`, `sael-explainer-format`, s09).
  2. Afterward you could load ESP-SDR on a board bought for another build, see nearby Wi-Fi and Bluetooth as a live picture in the browser, then load that build's own program back (`web-serial`, `kids-ed`, b10). No extra purchase. This is the cheaper first taste.
  - Left out: using it as a measuring tool on the bench (it is not calibrated and listens in short snapshots).
- **Cannot:** GPS, aircraft, weather satellites, FM radio or Starlink's home internet signal; all are outside the chip's range. (Published)

**Use-case answers, Inferred:** (1) Who it is for: a family science build, not a work tool. (2) What counts as success: one real satellite heard and named from a window at home. (3) Public sharing: off.

## What we checked

- The project's README, firmware guide, safety page, hardware page, positioning page and issues; the ESP-SDR README and project page; two articles; one written review; the lab shelf; the maker records.
- **Age and following:** public since 2026-12-25, 511 stars. ESP-SDR has about 2,100. Free, under the GPL-3.0 licence. (Published)
- **Has anyone else done it?** Yes. One outside user, who has since contributed to the project, decoded seven satellite announcements with the ready-made file on 2026-12-26. A second runs it with his own larger antenna and an amplifier and is the first outside station on the public map. One written review said it found no outside confirmation; it does not mention the first report. (Published)
- **Computer side:** instructions cover Linux, Mac and Raspberry Pi. No Windows instructions were found in the README or firmware guide. The person with the Windows PC runs it on a Raspberry Pi and views the page from Windows. (Published)
- **Our boards:** the maker builds with electronics use other ESP32 versions, not the C6. The nearest one, the S3, has not decoded a satellite with this project. (Published for the S3; build records for ours)
- Tech Scout was seated in full mode on 2026-12-28.

## What else does this job

- **An RTL-SDR stick (about $30):** the established hobby listening radio. It picks up aircraft, weather satellite pictures and FM, which this cannot. It cannot reach this Starlink signal. For breadth, it is the better buy. (Published)
- **A satellite-tracking web page:** shows what is overhead with no parts, but hears nothing. (Published)
- What Claude does today without it: draws predicted passes from public orbit data. No live radio of any kind. (Assumed)

## What others are building with it

1. **Justin Mclean, ESP32 Tower Compare** (December 2026): a handheld that compares three phone companies' signals where you stand, and logs Starlink passes. Code and method published; not seen working. https://github.com/justinmclean/esp32-tower-compare (Published)
2. **ESPARGOS** (September 2026): eight of these chips working together to find the direction a signal comes from, now for any signal in the Wi-Fi band. These are ESP-SDR's own makers, so this is a maker's claim. https://espargos.net/espsdr/ (Published)
3. **C5VRX** (August 2026): a related chip used as a live video receiver for drones; described as unreliable at range. https://www.rtl-sdr.com/various-projects-independently-find-hidden-sdr-capabilities-in-esp32-microcontrollers/ (Published)

## Requirements check

- maker-build: yes, as a future build through "New build:". It is low voltage and has few parts. Running day and night needs its own yes under the shop rules. (Assumed)
- arch-renders, revit-model-states, family-arcade, game-dev: not this tool's job. (Assumed)

## Risks and cover

- **It can reveal where you live.** The project's own test placed a receiver within 17 to 130 km from its private log. The project also says a public listing can narrow a location over time. Cover: sharing stays off (it is off by default), and logs or screenshots with coordinates never go on a public page. (Published)
- **The decoder may not run on a Windows PC.** Cover: settle which computer first, before buying. (Published for the missing instructions)
- **It relies on an undocumented part of the chip.** Cover: use the ready-made file, which pins the versions that work. (Published)
- **Some window glass blocks the signal.** Cover: try another window or one slightly open. (Published as a user's tip, not measured)
- **Licence:** free to use at home. Putting the program on a public page means offering its source too. (Published)
- **Rules on listening differ by country,** and the project tells users to check their own. (Published)

## If adopted

What gets built: a maker guide and one Explore sky page that lights up satellites as they are heard, with a pretend mode for anyone without a board. Dollars: about $7 before shipping and tax, more if a Raspberry Pi has to be bought (not priced). Hours: one evening for a first reception (Assumed). Proof of done: one satellite heard from a window at home and matched to its name.

## Test run, if we do one

- The one test problem: hear and name one Starlink satellite from a window.
- Input: one XIAO ESP32-C6, one sticker antenna, a data USB cable, one supported computer.
- Variants worth comparing: the sticker antenna against the board's own small antenna; and, on a board already bought for another build, ESP-SDR's browser view.
- Questions only a test can settle: does it work through the windows at home; can the decoder run on Windows; does the browser loading button work.
- Run place: the chat workspace for the no-hardware demo only. Real reception needs a person's computer with the board plugged in.

## Sources

- github.com/Keven-Crick/esp32-space-observatory (README, firmware guide, SECURITY, OPTIONAL_HARDWARE, POSITIONING, issues 1, 5, 13, 14), read 2026-12-28
- listentospace.com, read 2026-12-28
- github.com/ESPARGOS/esp-sdr and espargos.net/espsdr, read 2026-12-28
- rtl-sdr.com, article of 2026-10-01; hackaday.com, article of 2026-10-03, read 2026-12-28
- github.com/RueClaw/public-data, review of 2026-12-27, read 2026-12-28
- github.com/justinmclean/esp32-tower-compare, read 2026-12-28
