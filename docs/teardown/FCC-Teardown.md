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
- Two identical-looking QFN packages (48-pin class), marked (as read from
  the low-res photos — *verify on the real board*):

  ```
  N51822 ?      <- first line; possibly N51822 or N51422 ("NS1622" at this res)
  QFACA1        <- Nordic QFN variant code (AEC-Q100?/rev A1)
  1442AB        <- date code: week 42 of 2014
  ```

  `QFACA1` is a Nordic nRF51-family marking convention; the date code
  matches the product's 2014 production.

## What the FCC test report says

Test Report (EXUN Electronic, 2015-03-02, 47 CFR Part 15 Subpart C):

- **Operation frequency: 2402–2480 MHz, 40 channels, GFSK**
- **Bluetooth V4.0 single mode**
- **Test software of EUT: nRFgo Studio** → confirms Nordic nRF51 family
- Integral antenna, 0 dBi gain.

## Assessment

The SoC is a **Nordic nRF51-series** part. The open question is which one:

| | nRF51822 | nRF51422 |
|---|---|---|
| Radio | BLE + 2.4 GHz proprietary | BLE + **802.15.4** + 2.4 GHz |
| Flash / RAM | 256 KB / 32 KB | 256 KB / 32 KB |
| Zigbee | ✗ (no 802.15.4) | ✓ (stack-wise) |

The FCC filing only exercised the BLE radio, and outside sources
(unconfirmed) say nRF51822. **Reading the first marking line on the real
plug settles it.**

### Implications for new functionality

- **Zigbee**: only viable if the chip is an nRF51422. On an nRF51822 it
  would need a hardware revision (new SoC / module).
- **2.4 GHz proprietary mesh / BLE relaying**: viable on either part within
  256 KB flash — but note both the app and SoftDevice already consume a
  large share of that; headroom must be checked in the firmware image.
- The marketing claim of a "mesh network" (Kickstarter, 2013) pre-dates BLE
  mesh; protocol docs suggest phone-centralized topology. A BLE sniffer
  capture (nRF Sniffer + Wireshark) would show whether plugs actually relay.

### Firmware-pull plan (non-destructive-ish)

1. Open the case at the seam (plastic spudger; snap-fit, low risk).
2. Identify the SoC marking under magnification (nRF51822 vs nRF51422).
3. The gold test pads on the front of the board are likely SWD
   (SWDIO/SWCLK/RESET/GND/3V3) or a UART/DFU header. A pogo-pin jig or
   four tacked wires + CMSIS-DAP/J-Link reads the full 256 KB flash.
4. Disassemble the image: SoftDevice (S110/S130?) + Zuli application;
   find the opcode handler table matching `docs/BLE-Protocol.md`.

### Related

- Protocol reference: `docs/BLE-Protocol.md` (firmware `1.0.9.5`,
  HW 0.5).
- Probe tooling: https://github.com/lsanwick/zuli-go (`probe/`).
- Serial of the study unit: `ZSP10100A15102640272`.