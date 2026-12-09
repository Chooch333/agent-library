# electronics: figures

Every figure the brief's lines point to, beside the page it was read on (all read 2026-12-09). A figure here is a pointer's cache, not the source: open the page before relying on it, and open the product page for the exact part.

## Espressif ESP32 (classic chip)
- Download mode: GPIO0 held low on reset enters the serial bootloader; GPIO2 must be floating or low to enter it. GPIO12 driven high sets the flash voltage to 1.8 V instead of 3.3 V; GPIO15 low silences boot messages. (esptool, Boot Mode Selection)
- GPIO0 is "generally not recommended for other functions". GPIO voltage tolerance 3.6 V; above it, a voltage divider. (ESP-FAQ, hardware design)
- GPIO34 to 39: input only, no software pull-up or pull-down. GPIO6 to 11 and 16 to 17: usually tied to the module's flash and PSRAM, not for other use. ADC2 pins cannot be used while Wi-Fi is on; use an ADC1 pin. (ESP-IDF, GPIO page)
- Failed loads: remove devices from GPIO pins and retry; breadboards can short the flash pins; poor cable, brownout, port held by another program, board not reset into download mode. (esptool, Troubleshooting)
- Manual download mode: hold BOOT, press RESET (or EN) once. Drivers: CP210x or FTDI, per the board's guide; find the port in Windows Device Manager by unplugging and replugging. (ESP-IDF, Establish Serial Connection)
- Arduino core: supports the ESP32, C3, C5, C6, H2, P4, S2, S3 families; installed through the boards manager. (Arduino-ESP32, Getting Started)
- Adafruit's Feather with this chip: all logic 3.3 V, pins not 5 V safe; regulator 500 mA peak, about half drawn by the chip; use a known-good data-sync cable. (Adafruit, HUZZAH32 Feather guide)

## Raspberry Pi
- Pico: VBUS pin 40 (5 V from USB); VSYS pin 39 (2 V to 5 V in); 3V3(OUT) pin 36; three 12-bit ADC inputs; LED on GP25 (plain) or on the radio chip via WL_GPIO0 (wireless). (Pico-series documentation)
- Pico loading: hold BOOTSEL while plugging in, the board mounts as RPI-RP2 (Pico) or RP2350 (Pico 2), drag the UF2 on; separate UF2 for Pico, Pico W, Pico 2, Pico 2 W. (MicroPython documentation)
- Raspberry Pi computers: pins run at 3.3 V and are not 5 V tolerant; up to 16 mA per pin and 50 mA across all pins. (Computers documentation, GPIO)

## Adafruit learning guides
- Soil sensor (capacitive, STEMMA): readings about 200 (very dry) to 2000 (very wet), about 300 to 500 in soil, varying with how packed the soil is; cannot be calibrated to a true value. Resistive probes oxidise, gold-plated ones included. (STEMMA soil sensor guide)
- DC motor from a pin: transistor as the switch, diode across the motor; a motor can draw 1000 mA, more than a USB port supplies. (Arduino Lesson 13, DC Motors)
- Servos: separate 5 to 6 V supply on the driver's V+; do not use the Arduino 5 V pin; capacitor of about 100 µF per servo as a start; ground must be connected. (16-channel PWM servo driver guide)
- NeoPixels: 500 to 1000 µF capacitor across power; 300 to 500 ohm resistor on the data line; ground connected first; signal at least 70 percent of the pixel supply, else a level shifter; up to 60 mA per pixel at full white, 20 mA per pixel as a sizing rule; grounds common across supplies. (NeoPixel Überguide, Powering NeoPixels)
- Breadboards: five-hole rows; the two rail pairs are not joined; a gap in the printed red and blue lines means a split rail. (Breadboards for Beginners)
