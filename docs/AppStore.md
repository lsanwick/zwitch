# App Store listing (draft)

Copy these into App Store Connect. Limits are Apple's.

## App information

- **Name** (30): Zwitch
- **Subtitle** (30): Bluetooth smart plug control
- **Bundle ID**: com.lsanwick.zwitch
- **SKU**: zwitch-ios
- **Primary category**: Utilities. Secondary: Lifestyle.
- **Age rating**: answer "None" to every question → 4+.
- **Price**: Free. No in-app purchases.
- **Copyright**: 2026 Luke Sanwick
- **Privacy policy URL**: https://github.com/lsanwick/zwitch/blob/main/PRIVACY.md
- **Support URL**: https://github.com/lsanwick/zwitch/issues
- **Marketing URL** (optional): https://github.com/lsanwick/zwitch

## App Privacy ("nutrition label")

Choose **"No, we do not collect data from this app."** That matches
`PrivacyInfo.xcprivacy` and `PRIVACY.md`.

## Export compliance

`ITSAppUsesNonExemptEncryption = NO` is in the build, so App Store Connect
won't ask.

## Promotional text (170)

Control your Zuli Smartplugs straight from your phone over Bluetooth. No hub, no cloud, no account.

## Description (4000)

Zwitch controls Zuli Smartplugs directly over Bluetooth. There's no hub, no cloud service and no account: open the app and every plug in range connects.

SWITCH AND DIM
Flip a plug on or off, set its brightness, and see how much power it's using right now.

GROUPS
Put plugs in groups, such as "Living room" or "Holiday lights", and switch the whole group at once.

SCHEDULES THAT RUN ON THE PLUG
Set on and off times for a plug or a group. Schedules are stored on the plug itself, so they keep running when your phone is away.

KEEPS YOUR PLUGS SET UP
Zwitch keeps a copy of each plug's settings. If a plug loses power and forgets them, Zwitch puts them back, and sets the plug's clock from your phone.

PRIVATE BY DESIGN
Everything stays on your device. No tracking, no analytics, no data sent anywhere.

TRY IT WITHOUT A PLUG
Turn on Demo Mode to explore the app with a few made-up plugs.

OPEN SOURCE
Zwitch is free and open source.

Zwitch is an independent project and isn't affiliated with or endorsed by Zuli. Zuli and Zuli Smartplug are trademarks of their owners.

## Keywords (100)

smart plug,bluetooth,outlet,switch,dimmer,power meter,schedule,timer,lamp,energy,home,lights

(No "Zuli" here: Apple rejects other companies' trademarks in keywords.)

## What's New (version 1.0)

First release.

## App Review notes

Zwitch controls Zuli Smartplugs, a Bluetooth smart plug. The plugs are no
longer sold, so the reviewer probably doesn't have one.

To review without a plug, turn on Demo Mode: tap "Try demo plugs" on the
empty Devices or Groups screen, or open About and turn on Demo Mode. Demo
Mode adds made-up plugs and groups that work like real ones (switching,
dimming, power readings, schedules, groups) without using Bluetooth.
Turning it off removes them.

The app has no login, no server and collects no data. Bluetooth is used
only to find and talk to Zuli Smartplugs while the app is open.

Zwitch is an independent, open-source project
(https://github.com/lsanwick/zwitch). It uses no Zuli code, servers or
artwork; the plug's Bluetooth protocol was worked out independently.

## Screenshots

`docs/screenshots/iphone-6.9/` has five, taken in Demo Mode on the
iPhone 16 Pro Max simulator: Devices, Groups, a group, a plug, its schedules. Upload
them in that order. To retake, launch with `-demoPlugs`.

- 6.9" iPhone, 1320 × 2868 (iPhone 16 Pro Max simulator). App Store
  Connect scales these down for smaller iPhones.

The app is iPhone only (`TARGETED_DEVICE_FAMILY = 1`), so no iPad
screenshots are needed. iPads can still run it in iPhone mode.
