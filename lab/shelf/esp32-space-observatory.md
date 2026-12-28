---
tool: ESP32 Space Observatory
does: "Listen-only program for a $5 ESP32-C6 board and a $2 sticker antenna that hears and names Starlink phone-service satellites from a window, with a live 3D sky page"
verdict: shelf
verdict_note: "a real, cheap science build; needs its own board and a computer that can run the decoder"
come_back_when: "A first maker board has been loaded from its guide, a computer that can run the decoder is at hand (Mac, Linux or Raspberry Pi), and there is a yes to about $7 in parts"
blocks: [10]
brief: esp32-space-observatory
report:
reviewed: 2026-12-28
draft: false
gives: [names of satellites heard overhead, phone tower announcements, a live sky page, a no-hardware demo]
needs_beside: [a Seeed XIAO ESP32-C6, a sticker antenna, a window with a view of the sky, a Mac or Linux computer or Raspberry Pi]
waits_on: [web-serial, b10, "a Mac, Linux computer or Raspberry Pi at hand", "price: $7 one time"]
stack_parts: [kids-ed, s09, b10]
reusable_idea: "Listen for a signal that was designed for ordinary phones, and add up many weak looks in software instead of buying a bigger antenna"
could_unlock: "Afterward you could build a small receiver from a kids-ed maker guide and have an Explore sky page light up each satellite as the board hears it, every pass checked against open orbit data (kids-ed, web-serial, sael-explainer-format, s09), once b10 has a board loaded and read back from a page and a computer that runs the decoder is at hand (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-28 · Shelf · Discovery (esp32-space-observatory)
