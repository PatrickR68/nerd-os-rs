# W5500 Ethernet for the NerdQX

Wired Ethernet for the **NerdQX** with a W5500 module. It takes three parts, and **all three are required**:

| | Part | Where |
|---|---|---|
| 1 | **T-Display-S3 mod**: brings GPIO4 (SCLK) out to header pin 9 | [`t-display-s3-mod/`](t-display-s3-mod/) |
| 2 | **Adapter**: perfboard between the NerdQX board and the T-Display-S3, with a 2×5 box header for the W5500 | [`adapter/`](adapter/) |
| 3 | **Firmware**: nerd-os-rs with W5500 support for the NerdQX | branch [`w5500`](https://github.com/PatrickR68/nerd-os-rs/tree/w5500) |

```
NerdQX board  <->  adapter  <->  T-Display-S3 (modified)
                      |
                      +-- ribbon cable --  W5500 module  --  LAN
```

![Adapter installed in the NerdQX](adapter/photos/v1.0_04_installed.jpg)

## Why is this needed?

The W5500 HAT for the NerdQAxe family uses GPIO2 as SCLK. On the NerdQX, GPIO2 is already used for the temperature multiplexer, so SCLK moves to GPIO4. That pin is not on the header of the T-Display-S3, hence the mod.

## Requirements

- T-Display-S3 **without touch** (the touch version uses GPIO16 and GPIO21 itself)
- W5500 module with a 2×5 pin header
- 10-pin ribbon cable; we use **20 cm**

## Pin mapping

| W5500 | ESP32-S3 | T-Display-S3 header | Adapter |
|---|---|---|---|
| SCLK | GPIO4 | pin 9 (NC, after the mod) | E10 |
| MOSI | GPIO12 | 12 | G10 |
| MISO | GPIO16 | 16 | F1 |
| CS | GPIO21 | 21 | G1 |
| 3.3V | – | 3V | B1 |
| GND | – | G | D1, C10 |

INT is routed on the adapter but not used by the firmware. 5V and RST are optional and not connected by default.

**W5500 module connector (2×5)**

| | |
|---|---|
| 3.3V | 5V |
| MISO | GND |
| MOSI | RST |
| SS (CS) | INT |
| SCK | NC / GND |

The last pin is NC or GND depending on the module version. The adapter v1.1 connects it to GND. Check the pinout of your module before connecting it.

## Build order

1. Modify the T-Display-S3 and go through its [checklist](t-display-s3-mod/README.md#check-before-powering-up).
2. Build the adapter and [test it](adapter/README.md#testing).
3. Install the firmware.
4. With the NerdQX powered off, plug in the adapter and the T-Display-S3, then connect the W5500 module.
5. Connect the LAN cable and power up. The dashboard shows **"LAN Connected!"**.

## Firmware

The change is on the branch [`w5500`](https://github.com/PatrickR68/nerd-os-rs/tree/w5500) of this fork, based on [shufps/nerd-os-rs](https://github.com/shufps/nerd-os-rs). Build it for the board `NERDQX`.

- The W5500 is detected at startup.
- With a LAN connection, WiFi is switched off. If the cable is unplugged, WiFi starts again.
- Without a W5500, the miner stays on WiFi as usual.

> **Warning:** Never connect USB and the main power supply of the NerdQX at the same time.

## License

© 2026 PatrickR68. The documentation in this folder is licensed under **GPL-3.0**, the same license as nerd-os-rs. Build at your own risk, no warranty.

---
_Prepared with the support of Claude.ai_
