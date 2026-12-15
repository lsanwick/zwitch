# Zuli Smartplug — FCC filing teardown notes

Research notes on the hardware inside the Zuli Smartplug (ZSP101), from the
FCC filing rather than a physical teardown. Source: fccid.io, FCC ID
`2AD9OZSP101` (granted 2015-07-07, Zuli Inc., San Francisco).

Photos in this directory were extracted from the exhibit PDFs
(the internal-photos PDF is RC4-encrypted; `pikepdf` pulls the raw
DCTDecode JPEGs cleanly):

| File | Content |
|---|---|
| `fcc-photo-front-1/2.jpg` | Front side; note the **row of gold-plated test pads** |
| `fcc-photo-back-1/2.jpg` | Back side; two QFN SoCs, an SOIC-8, crystal, relay, etc. |
| `fcc-photo-3-1/2.jpg` | Additional assembly views |
| `zoom-soc-marking-1/2.png` | 10–14× upscaled crops of the QFN markings |
| `zoom-board-back.png` | 4× upscaled crop of the populated back side |
| `zoom-top-qfn.png`, `zoom-soic8.png` | Detail crops (crop coordinates were approximate) |

## What the photos show

- Two boards, modular: the main logic board is silkscreened
  **"Smartplug PUT v1.0.0"** / **"ZULI 94V-0 E225438 KB-84"** (FR-4, UL);
  a smaller power/metering board (**"Zuli Smartplug PUT v1.0.2"**) carries
  the relay (HONGFA **HF3FA**, 10 A 250 VAC) and bulk caps, joined to the
  logic board by a wire harness with white JST connectors. So the boards
  can be separated without desoldering anything once the case is open.
- Two identical-looking QFN packages (48-pin class), both marked:

  ```
  N51822        <- first line (confirmed by eye on the upscaled crop)
  QFACA1        <- Nordic QFN variant code
  1442AB        <- date code: week 42 of 2014
  ```

  So the radio is an **nRF51822**: BLE + 2.4 GHz proprietary, **no
  802.15.4**. The date code matches the product's 2014 production.
  Why there are *two* of them on one plug is unexplained — worth checking
  what the second one's traces connect to on the real board.

## What the FCC test report says

Test Report (EXUN Electronic, 2015-03-02, 47 CFR Part 15 Subpart C):

- **Operation frequency: 2402–2480 MHz, 40 channels, GFSK**
- **Bluetooth V4.0 single mode**
- **Test software of EUT: nRFgo Studio** → confirms Nordic nRF51 family
- Integral antenna, 0 dBi gain.

## Assessment

The SoC is confirmed as **nRF51822** — ARM Cortex-M0, 256 KB flash,
32 KB RAM, BLE 4.0 + 2.4 GHz proprietary radio, **no 802.15.4**.

### Other hardware revisions?

Effectively none publicly:

- Zuli's FCC grantee code `2AD9O` has exactly **one** filing: ZSP101
  (2015-07-07, "Original Equipment"); IC `12753A-ZSP101` matches. No
  ZSP102 or later radio filing exists.
- The only "revisions" visible are inside this one product: logic board
  **PUT v1.0.0** and power board **PUT v1.0.2** in the FCC photos, and the
  plug's own BLE version string reports **HW 0.5** — so Zuli iterated
  through 0.x hardware during development before shipping.
- Zuli's own retrospective ("Hard Facts", Medium, Aug 2015) says v1.0 was
  "just the starting line", but the company then went dormant (apps
  discontinued, support site closed) — no follow-up hardware appears ever
  to have shipped.
- No third-party teardowns found online; the FCC internal photos remain
  the best public documentation of the board.

### Implications for new functionality

- **Zigbee / Thread**: ✗ on this hardware — the nRF51822 has no 802.15.4
  radio. Would require a board revision (e.g. nRF52833/nRF52840 module).
- **2.4 GHz proprietary mesh / BLE relaying**: viable within 256 KB flash —
  but note the app and SoftDevice already consume a large share of that;
  headroom must be checked in the firmware image.
- The marketing claim of a "mesh network" (Kickstarter, 2013) pre-dates BLE
  mesh; protocol docs suggest phone-centralized topology. A BLE sniffer
  capture (nRF Sniffer + Wireshark) would show whether plugs actually relay.

### Firmware-pull plan (non-destructive-ish)

1. Open the case at the seam (plastic spudger; snap-fit, low risk).
2. The gold test pads on the front of the board are likely SWD
   (SWDIO/SWCLK/RESET/GND/3V3) or a UART/DFU header. A pogo-pin jig or
   four tacked wires + CMSIS-DAP/J-Link reads the full 256 KB flash.
4. Disassemble the image: SoftDevice (S110/S130?) + Zuli application;
   find the opcode handler table matching `docs/BLE-Protocol.md`.

### Related

- Protocol reference: `docs/BLE-Protocol.md` (firmware `1.0.9.5`,
  HW 0.5).
- Probe tooling: https://github.com/lsanwick/zuli-go (`probe/`).
- Serial of the study unit: `ZSP10100A15102640272`.