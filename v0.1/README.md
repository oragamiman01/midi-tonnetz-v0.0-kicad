# MIDI Tonnetz v0.1

The 45-key prototype uses one controller and one keybed. A 2×8 through-hole header and socket join the boards coplanar. Power down before docking or separating them. Play from a dedicated 5 V USB-C charger and send notes over 3.5 mm TRS MIDI Type A. Use the mainboard alone for computer-powered USB DFU.

| Deliverable | Files |
| --- | --- |
| KiCad mainboard | [Project](mainboard/tonnetz-v0.1-mainboard.kicad_pro) · [Schematic](mainboard/tonnetz-v0.1-mainboard.kicad_sch) · [PCB](mainboard/tonnetz-v0.1-mainboard.kicad_pcb) |
| KiCad keybed | [Project](keybed/tonnetz-v0.1-keybed.kicad_pro) · [Schematic](keybed/tonnetz-v0.1-keybed.kicad_sch) · [PCB](keybed/tonnetz-v0.1-keybed.kicad_pcb) |
| Mechanical | [Mated fit model](mechanical/mated-fit.sc) · [Keybed model](mechanical/keybed.sc) · [Mainboard model](mechanical/mainboard.sc) · [1:1 paper template](mechanical/keybed-print-1to1.svg) · [Key coordinates and wiring](mechanical/key-centers.csv) |
| Fabrication and assembly | [Mainboard BOM](fabrication/mainboard/BOM.csv) · [Keybed BOM](fabrication/keybed/BOM.csv) · [Quote and assembly notes](fabrication/README.md) |
| Bench bring-up | [Procedure and measurement log](BENCH.md) |

Use the `firmware-v0.1` target in the companion `midi-proto-c` workspace. The baseline OLED is the Adafruit #4440 128×32. Turn the encoder to preview a layout and push it to apply. Note-off uses the note saved when a key was pressed. Layouts that assign multiple physical keys to one MIDI pitch send one attack and release it when the last corresponding key comes up.

## Mechanical datum

The 19 mm triangular lattice follows the image. The crop uses 45 of the 51 bold outlines and drops the four unlabeled positions and the upper two positions that cross the right edge. Its two coordinate axes point 18.5° up-right and 41.5° down-right in the top view. Key 01 is at (12.8, 24.8) mm from the upper-left board corner, with Y down. IDs run along each staggered row. Each bank contains 15 keys, assigned by physical region. The CSV carries both the stable key ID and the current bank and channel.

The keybed is 165 × 126 mm and the mainboard is 70 × 45 mm, each 1.6 mm thick. The mainboard is centered along the keybed's lower straight edge with a nominal 2.6 mm PCB edge gap. The SolidCraft assembly includes clearance envelopes for the dock, display, encoder, and plugs. The DXFs carry the perimeter only. The KiCad board mounting footprints and SolidCraft holes share the same coordinates. Print the template at 100%, verify the 50 mm scale bar, and check a representative magnet and guide at full key travel before fabrication. The 17 mm across-flats template is a clearance assumption.

Use a common backplate with standoffs or a fixture with rigid guides to carry connector insertion force and keep the two PCBs coplanar. Fit and check the physical Samtec pair and the Bourns mounting tabs before releasing the boards. The header's recommended connector family and the PCB pad pitch were checked. The physical engagement depth and hardware stack-up remain bench checks. [Samtec header drawing](https://suddendocs.samtec.com/catalog_english/tsw_th.pdf) · [Samtec socket drawing](https://suddendocs.samtec.com/prints/ssw-1xx-xx-xxx-x-xx-xxx-xx-mkt.pdf) · [Bourns encoder drawing](https://www.bourns.com/data/global/pdfs/PEC11R.pdf)

## Dock pinout

The table numbers are PCB logical pins, ordered left to right by column when both boards lie top-up with the keybed above the mainboard. Confirm each column of the actual mating pair by continuity. Remove the physical male post at logical position 15 and insert a PK-15-N plug in the matching physical socket cavity. Confirm that all other pins mate before applying power. Use a pin-1 mark and the fitted key to establish the same orientation on replacement boards.

| Column | Odd pin, closest PCB land row to seam | Even pin, inner PCB land row |
| --- | --- | --- |
| 1 | 1 · GND | 2 · 3V3 |
| 2 | 3 · GND | 4 · 3V3 |
| 3 | 5 · GND | 6 · SEL0 |
| 4 | 7 · SEL1 | 8 · SEL2 |
| 5 | 9 · GND | 10 · SEL3 |
| 6 | 11 · GND | 12 · ADC0 |
| 7 | 13 · GND | 14 · ADC1 |
| 8 | 15 · KEY | 16 · ADC2 |

Mux select uses PB4–PB7. ADC0, ADC1 and ADC2 use PA0, PA1 and PA4. The three muxes are enabled permanently and address 15 is tied to ground in each bank. The controller's PB3 scan marker is on TP1 with ground on TP2. The keybed test points are TP1 GND, TP2 3V3, TP3–TP6 SEL0–SEL3, and TP7–TP9 ADC0–ADC2. The display header is GND, 3V3, SDA (PA10), SCL (PA9). Encoder A, B, and switch are PA5, PA6 and PA7.
