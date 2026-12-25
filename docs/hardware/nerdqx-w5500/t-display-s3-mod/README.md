# NerdQX T-Display-S3 GPIO4-Mod v1.0

A small hardware mod for the **LilyGO T-Display-S3 (without touch)** that brings **GPIO4** out to **header pin 9**, so it can be used as **SCLK** for a W5500 Ethernet module on the **NerdQX**.

> **Important:** The mod only makes sense together with
> 1. the [NerdQX W5500-SPI-Adapter v1.1](../adapter/), and
> 2. firmware with W5500 support for the NerdQX (SCLK = GPIO4, MOSI = GPIO12, MISO = GPIO16, CS = GPIO21).
>
> See the [overview](../README.md) for how the parts fit together.

## Documents

| File | Content |
|---|---|
| [`NerdQX_T-Display-S3_GPIO4-Mod_v1.0_EN.pdf`](NerdQX_T-Display-S3_GPIO4-Mod_v1.0_EN.pdf) | Circuit, part locations, steps, cleaning notes, checklist (English) |
| [`NerdQX_T-Display-S3_GPIO4-Mod_v1.0_DE.pdf`](NerdQX_T-Display-S3_GPIO4-Mod_v1.0_DE.pdf) | Same in German |

## Why GPIO4?

On the NerdQX, GPIO2 is used for the temperature multiplexer, so it is not available as SCLK. GPIO4 is the only remaining pin that the firmware does not use and that can be reached with a simple mod. On the stock T-Display-S3 it measures the battery voltage (`BAT_ADC`) and is not routed to the header.

## What changes

| Part | Value | Connection | Action | Reason |
|---|---|---|---|---|
| R2 | 100 kΩ | BAT – GPIO4 | **remove** | otherwise pulls SCLK to about half the battery voltage |
| C13 | 10 nF | GPIO4 – GND | **remove** | too much load for SCLK |
| R4 | 100 kΩ | GPIO4 – GND | **keep** | pull-down for SCLK |
| Wire | – | GPIO4 – header pin 9 | **add** | pin 9 is NC on both the T-Display-S3 and the NerdQX board |

The part names come from the LilyGO schematic; they are not printed on the board. The photos show board version V1.3 (25-9-12). Compare the part locations if yours is a different version.

**Limitations**

- The battery voltage can no longer be measured.
- The touch version is not suitable: it uses GPIO16 and GPIO21 for the touch controller.

## Steps

Orientation as in the photos, with the `T_Display_S3` print readable.

1. Power the device off and disconnect all connectors.
2. Desolder **R2** (top) and **C13** (middle). **R4** (bottom) stays.
3. Solder a thin insulated **solid-core** wire (not stranded) to the free **right-hand** pads of R2 and C13. Both belong to GPIO4.
4. Run the wire to **pin 9** on a short path and solder it there. This is the NC pin right next to 13, counted from the 3V end.
5. Clean the solder joints if needed (see below), then go through the checklist.

## Photos

| Before | Parts to remove | After |
|---|---|---|
| ![Before](photos/v1.0_01_before.jpg) | ![Parts to remove](photos/v1.0_02_parts_to_remove.jpg) | ![After](photos/v1.0_03_after.jpg) |

Middle photo: yellow crosses = remove R2 and C13, red line = new wire to pin 9.

## Be careful when cleaning with isopropyl alcohol (IPA)

- Power the device off and disconnect all connectors first.
- Never spray or pour IPA onto the board, and do not immerse the board.
- Only dab the solder joints with a slightly damp cotton swab and pick up the residue with a dry one right away.
- Hold the board with the display facing up and clean from below, so that nothing runs towards the display.
- Keep clear of the display edge, buttons and connectors.
- Let it dry completely before reassembly, without hot air.

## Check before powering up

| Measurement | Expected |
|---|---|
| Pin 9 – GND | about 100 kΩ (R4) |
| Pin 9 – right-hand side of R4 | continuity |
| Pin 9 – neighbouring pins (13 and NC) | no continuity |
| Pin 9 – 3V | no continuity |
| Wire – part "N1VSL" below it | no continuity |

## License

© 2026 PatrickR68. This documentation is licensed under **GPL-3.0**, the same license as nerd-os-rs. Build at your own risk, no warranty.

---
_Prepared with the support of Claude.ai_
