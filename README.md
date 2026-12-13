# Zwitch

An iPhone app for Zuli Smartplugs. It talks to the plugs directly over
Bluetooth: no hub, no cloud, no account.

- Switch plugs on and off, dim them, and see live power use.
- Put plugs in groups and switch a whole group at once.
- Set schedules on a plug or a group. Schedules run on the plug itself,
  even when your phone is away.
- The app keeps a copy of each plug's settings and puts them back (with the
  plug's clock) if the plug loses power.
- Demo Mode (About screen) adds made-up plugs, so you can try it without one.

Zwitch is an independent project. It isn't affiliated with or endorsed by
Zuli; Zuli and Zuli Smartplug are trademarks of their owners.

## Layout

- `ZuliiOS/`: the SwiftUI app (Xcode project, iOS 17+).
- `ZuliKitBLE/`: Swift package, the CoreBluetooth session and syncer.
- `ZuliKit/`: Swift package, protocol encoding and models. Foundation only,
  unit-tested off-device.
- `docs/BLE-Protocol.md`: the reverse-engineered Bluetooth protocol.
- `PLAN.md`: design notes and history.

## Build

Open `ZuliiOS/ZuliiOS.xcodeproj` in Xcode and run the `ZuliiOS` scheme, or:

```bash
cd ZuliiOS && xcodebuild -project ZuliiOS.xcodeproj -scheme ZuliiOS -destination 'generic/platform=iOS Simulator' build
```

Package tests: `cd ZuliKit && swift test` (and the same in `ZuliKitBLE`).
Launch with `-demoPlugs` to start in Demo Mode for one run.

## Related

[zuli-go](https://github.com/lsanwick/zuli-go) is the Go library, CLIs and
an always-on server (web UI, REST API, HomeKit bridge) for the same plugs.
It also holds the probe scripts and raw logs behind the protocol notes.

## License

MIT, see [LICENSE](LICENSE).
