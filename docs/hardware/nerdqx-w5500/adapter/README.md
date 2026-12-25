# NerdQX W5500-SPI-Adapter v1.1

A small perfboard adapter that connects a **W5500 Ethernet module** to the **NerdQX**.
It sits between the NerdQX board and the T-Display-S3: the two 12-pin female headers pass the display signals through, and the 2×5 box header takes the W5500 module.

> **Important:** The adapter only works together with
> 1. a **modified T-Display-S3** (SCLK on GPIO4, see [T-Display-S3 mod](../t-display-s3-mod/)), and
> 2. **firmware with W5500 support for the NerdQX** (SCLK = GPIO4, MOSI = GPIO12, MISO = GPIO16, CS = GPIO21).

## Documents

| File | Content |
|---|---|
| [`NerdQX_W5500-SPI-Adapter_v1.1_EN.pdf`](NerdQX_W5500-SPI-Adapter_v1.1_EN.pdf) | Layout top/bottom, drill plan, legend (English) |
| [`NerdQX_W5500-SPI-Adapter_v1.1_DE.pdf`](NerdQX_W5500-SPI-Adapter_v1.1_DE.pdf) | Same in German |

Both PDFs are drawn at 1:1 scale. Print at **100 %** (not "fit to page") and check the scale bar (10 pitches = 25.4 mm).

## Signal mapping

Grid positions as seen from the top (columns A–O, rows 1–10). Every signal ends in row 2 or 9 and is connected to the header pin in row 1 or 10 by a short vertical solder bridge on the bottom side. Opening a bridge disconnects the signal.

| W5500 signal | Header pin | Bridge | Default |
|---|---|---|---|
| 3.3V | B1 | B2 → B1 | closed |
| GND | D1 | D2 → D1 | closed |
| MISO (MI) | F1 | F2 → F1 | closed |
| CS | G1 | G2 → G1 | closed |
| 5V | B10 | B9 → B10 | **open** (optional) |
| GND (2nd, formerly NC) | C10 | C9 → C10 | closed |
| SCLK (CLK) | E10 | E9 → E10 | closed |
| RST (Res) | F10 | F9 → F10 | **open** (optional) |
| MOSI (MO) | G10 | G9 → G10 | closed |
| INT | H10 | H9 → H10 | closed |

5V and RST are routed but **not connected** by default: their bridges at the connector (A3–B3, A5–B5) and at the header (B9–B10, F9–F10) stay open. They are marked in magenta in the PDFs.

## Bill of materials

| Qty | Part |
|---|---|
| 1 | Double-sided perfboard, **plated through holes**, 2.54 mm pitch, at least 15 × 10 holes |
| 2 | Female header, 12-pin, 612-1-012-0-MTF-XS0 (binder mpe), chosen for pin diameter and contact fit |
| 1 | Box header 2×5, 2.54 mm |
| – | Bare tinned copper wire |

## Build notes

- **Drill first.** 19 holes are drilled out to remove the plating, so that the top and bottom side carry different signals there. Use **Ø 1.2 mm** by hand (pin vise) and check every drilled hole with a continuity tester afterwards: top and bottom must no longer be connected. The target holes in rows 2 and 9 and the header holes are **not** drilled.
- **Vias V1–V13:** no wire needed, the hole is plated. Solder the wire on top and on the bottom to the same hole.
- **Wires** are straight; bends are max. 45°. The bottom side in the PDF is drawn mirrored, as seen when soldering.
- **Columns N and O** are intentionally left empty as a grip area for plugging in and pulling out the board.
- **Header pins** can be trimmed on the bottom side so the adapter sits lower. The 12-pin headers must **not** be shortened in length: they pass the display through.

## Testing

Before powering up, with all bridges as listed above:

- every signal: continuity from the box header pin to its header pin,
- no continuity between neighbouring signals, especially 3.3V ↔ GND and 3.3V ↔ 5V,
- no continuity between 5V (B10) and anything else while the 5V bridges are open.

## Build example (v1.0)

The photos show the first build (**v1.0**). v1.1 adds a second GND from the connector (formerly NC) to C10 and keeps 5V/RST as optional routes. Otherwise the layout is the same.

| Top | Bottom | Side |
|---|---|---|
| ![Top](photos/v1.0_01_adapter_top.jpg) | ![Bottom](photos/v1.0_02_adapter_bottom.jpg) | ![Side](photos/v1.0_03_adapter_side.jpg) |

Installed in the NerdQX, between the main board and the T-Display-S3, with the W5500 connected via a 10-pin ribbon cable:

| Installed | Installed with cover |
|---|---|
| ![Installed](photos/v1.0_04_installed.jpg) | ![Installed with cover](photos/v1.0_05_installed_with_cover.jpg) |

## License

© 2026 PatrickR68. The adapter documentation is licensed under **GPL-3.0**, the same license as nerd-os-rs. Build at your own risk, no warranty.

---
_Prepared with the support of Claude.ai_
