# Printer and materials: the figures (fabrication)

Figures the brief's lines point to. Each row names the page it came from; pages opened 2026-12-09 through a summarising fetch, some from stored copies. Re-check a figure on its page before a part depends on it. Nothing here is measured on Charles's own printer yet.

## The printer (Bambu Lab P1S Combo, delivered August 2025; Bambu Studio on the PC)
- Build volume 256 x 256 x 256 mm; Bambu Studio defaults to 250 mm printable height. [us.store.bambulab.com/products/p1s]
- Enclosed body (plastic and glass), activated carbon filter, chamber camera. [same]
- Hot end up to 300 C; bed up to 100 C; ships with a 0.4 mm stainless steel nozzle. [same]
- Maker's rating for this printer: ideal PLA, PETG, TPU, PVA, PET, ABS, ASA; capable PA, PC. [same]
- The Combo includes one multi-spool feeder (AMS); up to 16 colours with four units. [same]

## Materials (Bambu filament guide table: wiki.bambulab.com/en/general/filament-guide-material-table)
| Material | Nozzle | Drying | Enclosure | Heat | Impact | Through the AMS |
|---|---|---|---|---|---|---|
| PLA | 190-240 C | recommended, 55 C for 8 h | not required | 2 of 5; not for places about 50 C or hotter | 2 of 5 | yes |
| PETG | 240-270 C | recommended, 70 C for 8 h | open works, enclosed more recommended | 3 of 5 | 3 of 5 | yes |
| TPU | 200-250 C | required, 70 C for 8 h, stored with desiccant | either | 1 of 5 | 5 of 5 | no for soft grades |
| ABS / ASA | 240-280 C | recommended, 80 C for 8 h | enclosed recommended | 3 of 5 | 3 of 5 | yes |
| PC | 260-290 C | required, 80 C for 8 h | enclosed recommended | 4 of 5 | 4 of 5 | yes |
- TPU by hardness: 77D and 55D feed through the AMS; 95A to 80A print but may fail in the AMS; 75A and softer are not for Bambu printers. [wiki.bambulab.com/en/knowledge-sharing/tpu-printing-guide]
- PETG HF: listed as water and UV resistant, tougher than PLA, must be dried before use (65 C for 8 h in a drying oven). [bambulab.com/en/filament/petg-hf]
- With PLA, the table says to remove the upper glass cover when the bed is above 45 C; opening the door and lid helps overhangs only for PLA, PETG and TPU. [filament guide table; common-print-quality-problem]

## Fit and size
- Starting hole compensation by material: 0.05 mm PLA, 0.1 mm ABS or PETG, 0.15 mm nylon; method is print a test, measure with calipers, repeat. [wiki.bambulab.com/en/knowledge-sharing/3d-prints-shrinkage]
- Hole compensation example: a hole 0.5 mm small is compensated by 0.25 mm; it applies to every hole in the part. [wiki.bambulab.com/en/software/bambu-studio/xy-hole-contour-compensation]
- Cut-and-join tolerance for split parts: 0.15 to 0.3 mm. [wiki.bambulab.com/en/bambu-studio/manual/3d-print-large-files]
- Adafruit Feather case: snap tolerance 0.3 mm as one named value, case wall 1.5 mm, 3 mm mounting holes for M2.5 screws, three solid walls, 0.2 mm layers, 20 percent infill, PLA. [learn.adafruit.com/3d-printed-case-for-adafruit-feather]
- Adafruit PyGamer case: no supports, parts print as laid, 0.2 mm layers, translucent top face about 1 mm (about six layers). [learn.adafruit.com/pygamer-snapfit-case/3d-printing]
- Seams: the maker suggests three wall loops. [common-print-quality-problem]

## Not known yet
- This printer's own clearance for a snap fit or a sliding fit (the measured printer profile; R&D setup TH-727).
- Whether a printed wall holds water, and with how many walls.
- Which spools the lab holds today.
