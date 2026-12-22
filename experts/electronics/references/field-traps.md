# Field traps

What the maker lab's builds hit or caught, one line each. Inferred unless a line says it was seen on a real board. A seat checks the part's own page before relying on one.

- **Short reads on a secure connection** (ESP32 Arduino core 3.1.1): a read returns -1 when nothing has arrived yet, and `readBytes` stops there. Wait until data arrives, the connection closes, or a time limit passes; a short read is not the end. (Library source, 2026-12-21; EB-1006)
- **Matrix Portal S3**: use Adafruit Protomatter. The other common panel library reports Wi-Fi failing on this board (its discussion 258). Remove the amber tape from the power posts first (Adafruit's Prep page). (EB-1006)
- **"How long ago" sums**: read the clock again after talking to a slow part, or the sum can wrap below zero. (EB-1006)
- **ESP32-S3 buzzer and camera**: both can want the same timer clock. Set the timer's clock source before the first tone, or the camera won't start. (EB-1017)
- **Two I2C parts with one factory address**: rename one from the guide with only that part plugged in, and refuse if the new address is taken. (EB-1017)
- **Continuous-turn servo**: it has a dead band around its center. Scale speed from the edge of the band, and cut the signal to stand still. (EB-1017)
- **USB-C to USB-C leads**: they wake a board only if it has 5.1k resistors on both CC lines. Read the schematic before the lead goes on a parts list. (EB-1017)
- **A camera as the only sensor**: a few dark windows in a white stage tell empty, on the way, home and two at once. (EB-1017)
