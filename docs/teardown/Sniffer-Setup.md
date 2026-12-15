# BLE sniffer setup (macOS)

Plan: capture the Zuli Smartplug's air traffic with a Nordic-style BLE
sniffer to answer the open questions in `FCC-Teardown.md` — chiefly whether
the plugs actually relay ("mesh") or everything is phone-centralized.

## Hardware

Ordered: **Makerdiary nRF52840 MDK USB Dongle (w/ case)** — nRF52840,
runs Nordic's *nRF Sniffer for Bluetooth LE* firmware from a prebuilt UF2
(drag-and-drop, no toolchain). Re-flashable later into an 802.15.4
sniffer / OpenThread RCP / Zigbee2MQTT adapter, which matches the plug's
possible future Zigbee revision.

Alternates considered:

| Board | Verdict |
|---|---|
| Nordic nRF52840 Dongle (PCA10059) | Works; sniffer fw ships a dongle build; needs `nrfutil` DFU |
| Seeed XIAO nRF52840 | Works via hex→UF2 conversion (community guides) |
| Sonoff ZBDongle-E (EFR32MG21) | **No** BLE sniffer firmware exists for EFR32; keep as Zigbee/Thread coordinator + 802.15.4 sniffer for the future Zigbee plug revision |
| nRF52840 DK (PCA10056) | Overkill |

## Installed on this machine (2026-12-14)

- **Wireshark 5.0.0** → `/Applications/Wireshark.app`
  (installed from the cached brew dmg by hand; the cask's
  "add to system path" pkg needs sudo, so `tshark`/`capinfos` are *not*
  on PATH — use `/Applications/Wireshark.app/Contents/MacOS/tshark`).
- **Sniffer extcap** (v4.1.1, from
  [makerdiary/nrf52840-mdk-usb-dongle](https://github.com/makerdiary/nrf52840-mdk-usb-dongle),
  `tools/ble_sniffer/extcap/`) → `~/.local/lib/wireshark/extcap/`
  (Wireshark's *Personal Extcap path*).
  - Patched `nrf_sniffer_ble.sh` to prefer `~/.venvs/sniffer/bin/python3`
    over Homebrew python (which lacks `pyserial`/`psutil`).
- **Python venv** `~/.venvs/sniffer` (python 3.13) with `pyserial`,
  `psutil` — the extcap's dependencies.
- **Wireshark profile** `Profile_nRF_Sniffer_Bluetooth_LE` →
  `~/.config/wireshark/profiles/` (BLE-friendly columns/dissectors).
- **Dongle repo clone** `~/.local/share/mdk-dongle` — source of the
  firmware UF2 and extcap; keep for re-flashing.

Smoke test passed:
`~/.local/lib/wireshark/extcap/nrf_sniffer_ble.sh --extcap-interfaces`
reports `extcap {version=4.1.1}{display=nRF Sniffer for Bluetooth LE}`.

## When the dongle arrives

1. Hold its button, plug into USB, release → mounts as **UF2BOOT**.
2. Drag `~/.local/share/mdk-dongle/firmware/ble_sniffer/nrf_sniffer_for_bluetooth_le_v4.1.1.uf2`
   onto it; LED blinks red while flashing.
3. Replug. The button becomes RESET; double-click it to re-enter UF2BOOT.
4. Wireshark → *Wireshark ▸ Configuration Profiles* → select
   `Profile_nRF_Sniffer_Bluetooth_LE` → pick the nRF Sniffer interface →
   start capture. Optionally set the Zuli plug's address in the
   interface options to follow it (advertising + connection), or capture
   all devices first to inventory what's on the air.
5. Capture plan: leave the plug advertising for a while with the phone
   nearby (connected and idle), then again with the phone away — the
   difference shows whether the plug keeps relaying/scheduling without
   the central present.

## Open questions the capture should answer

- Does a second plug ever appear as a relayer/forwarder, or is all
  traffic phone↔plug star topology? (Two nRF51822s on the board hint at
  something, but possibly metering-side.)
- Advertising interval/behavior, connection parameters, and any
  undocumented characteristics beyond `docs/BLE-Protocol.md`.
- Whether the plug's "mesh" marketing ever reached the firmware.
