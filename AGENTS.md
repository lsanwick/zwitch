# Repository Instructions

## Git workflow (required)

- **Every new change must be committed and pushed to the remote repository
  (`origin`) before the task is considered done.** Do not leave work sitting
  uncommitted in the working tree at the end of a session.
- Commit messages: short imperative summary of what changed.
- Only stage files relevant to the change.

## Project layout

- `ZuliiOS/`: SwiftUI app "Zwitch" (bundle ID `com.lsanwick.zwitch`,
  iOS 17 deployment target). Uses synchronized folders, so new files in
  `ZuliiOS/ZuliiOS/` are picked up without editing the project.
- `ZuliKitBLE/`, `ZuliKit/`: local Swift packages the app depends on.
- Protocol reference: `docs/BLE-Protocol.md`. The Go reference
  implementation and probe tooling live in
  https://github.com/lsanwick/zuli-go.

## Hardware safety

- Only one BLE connection per plug at a time: don't run this app alongside
  zuliserver, zulictl or other BLE tools against the same plug.
- When live-testing against a plug, leave it in a benign end state
  (disconnected; power off unless the test requires otherwise).
