# Fabrication and assembly quotes

Use two-layer, 1.6 mm FR-4, 1 oz copper, with all SMT on the top side. The board geometry is 70 × 45 mm for the controller and 165 × 126 mm for the keybed. The folders contain drill, Gerber, top paste, parts, and top placement data. Use each board's own fabrication ZIP in the quote.

| Board | Fabrication | SMT assembly |
| --- | --- | --- |
| Mainboard | [Gerber and drill ZIP](mainboard/tonnetz-v0.1-mainboard-gerbers.zip) | [Parts](mainboard/PCBA-parts.csv) · [Placement](mainboard/placements-top.csv) |
| Keybed | [Gerber and drill ZIP](keybed/tonnetz-v0.1-keybed-gerbers.zip) | [Parts](keybed/PCBA-parts.csv) · [Placement](keybed/placements-top.csv) |

Start with two assembled quantities and note any bare-board minimums. Check the component orientation and exact part matches in the vendor preview before submitting an order.

The full BOM includes the hand-soldered parts. For SMT quotes, use the PCBA parts list and top placement export. The optional mainboard pull-ups R7 and R8 are DNP with the Adafruit OLED. The OLED module, its short 4-wire cable, knobs, magnet/key hardware, and mechanical supports are separately purchased. Source the 2×8 Samtec parts and the PK-15-N key, fit a physical sample, and hand-solder the dock, SWD header and push encoder. Match J1 and J3 to their exact v0 footprints. JLC/LCSC part substitutions are quote-time decisions. The regulator option, switch pole assignments, connector drawing and Hall sensor polarity should be checked against the purchased parts.

Use the following comparison for the same two complete units and delivery address.

| Option | Include in quote | Delivered quote |
| --- | --- | --- |
| Hand assembly | Two bare-PCB orders, top stencils, distributor parts, spares, paste and shipping | Pending |
| Hybrid | Mainboard SMT PCBA, bare keybeds, keybed stencil, keybed distributor parts, spares, paste and shipping | Pending |
| Full SMT PCBA | SMT assembly on both boards, two sets of assembly charges, unmatched parts, shipping | Pending |

For every option, add applicable taxes and the same display, dock and key mechanism costs. Track the hot plate as a reusable tool. At DigiKey's reference price, 100 DRV5053OAQDBZRQ1 parts cost $62.24 and cover two populated boards plus ten spares. JLC's published Economic setup plus its in-house stencil is $9.71 per design, before extended part fees, PCB production and parts. About 600 joints across two keybeds add about $1 in SMT placement at the published rate. A shipped stencil has separate pricing. [DigiKey sensor pricing](https://www.digikey.com/en/products/detail/texas-instruments/DRV5053OAQDBZRQ1/9685708) · [JLC assembly pricing](https://jlcpcb.com/help/article/pcb-assembly-price) · [JLC standalone stencils](https://jlcpcb.com/help/article/extra-charge-for-stencil)

For the hybrid build, measure the usable hot-plate surface against the 165 × 126 mm keybed and verify temperature at both ends of a bare board. If the entire surface follows the paste profile, stencil the top side, reflow the sensors and muxes, inspect the joints, then fit the through-hole connector. If the plate has an uneven or insufficient heated area, quote keybed SMT assembly.
