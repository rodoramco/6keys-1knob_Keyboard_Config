# v3.4.0 — Multi-device support

## Highlights

- **Device profiles** — the configurator now supports three confirmed MINI KeyBoard variants via a new Device selector, instead of assuming a single fixed 6-key/1-knob layout:
  - `0x8890` — 6 keys · 1 knob (legacy protocol 0, the original v3.3 target)
  - `0x8840` — 6 keys · 2 knobs (protocol 1 / `0xFE` packets, `New_Mul_Mouse` slot numbering)
  - `0x8833` — 12 keys · 2 knobs (protocol 1, knobs positioned above the key grid, single layer)
  - Each profile carries its own `slotMap` (on-device slot numbers), key count/columns, knob layout, and layer count, so the on-screen grid and firmware packets stay correct per device.
- **Open PID matching** — `[0x8810, 0x8830, 0x8831, 0x8832]` are registered with a best-guess 12-key/2-knob profile so those sibling MINI KeyBoard units can connect out of the box; any other `0x1189` vendor device can still connect on VID alone. Layouts for the unverified siblings aren't confirmed — use **Load Default + Live Detection** to map and correct one if the on-screen layout doesn't match your hardware.
- **Auto-detect on connect** — `adoptProfileForDevice()` reads the PID of whatever HID device you just connected and switches the active Device profile automatically; unlisted PIDs get a log warning instead of guessing wrong.
- **`PROTOCOL.md`** — a new reverse-engineered protocol reference (decompiled from the vendor `MINI KeyBoard.exe`, ILSpy + PDB symbols) documenting VID/PID table, report framing, protocol 0 vs. protocol 1 packet layouts, slot numbering for standard vs. multi-mouse mode, layer switching, and the commit/flash command. This is the source of truth behind the new device profiles.
- **Per-device default profile JSON** — `keypad-default-8833.json`, `keypad-default-8840.json`, `keypad-default-8890.json` added/updated in the repo as reference exports for each supported device.

## Why device profiles?

The original v3.3 configurator hard-coded the 6-key/1-knob `0x8890` layout. Reverse-engineering the vendor app's IL revealed a whole family of PIDs under vendor ID `0x1189` sharing two wire protocols (legacy per-key vs. unified `0xFE`), with different slot numbering per device. Rather than ship separate HTML files per pad, v3.4 generalizes the configurator around a `DEVICE_PROFILES` table so one file drives all of them, and picks the right one automatically when you plug in.

## What's new under the hood

- New `DEVICE_PROFILES` map (`keypad-configurator-v3.4.html`) keyed by device id, each with `pid`, `label`, `protocol`, `knobs`, `keyCount`, `keyCols`, `knobsPosition`, `layers`, `knobIds`, and `slotMap`.
- `activeProfileId` / `activeProfile()` / `setActiveProfile()` replace the previously-fixed key/knob id lists; `rebuildIds()` regenerates `KEY_IDS` / `KNOB_IDS` / `ALL_IDS` whenever the profile changes.
- `KNOWN_PIDS` / `PID_TO_PROFILE` lookup tables plus `adoptProfileForDevice()` for auto-selecting the profile on connect.
- `deviceHasVendorCollection()` prefers the vendor-defined HID collection (usage page `0xFF00`+) that actually carries the config output report, so the correct interface is picked on composite devices.
- `listAuthorizedHIDDevices()` now accepts any `0x1189` vendor device (not just `0x8890`) so unlisted siblings can still connect and be manually mapped.
- New device-selector UI wired into the sidebar (`profile-select`), plus a `2 knob 12 button combo` slot map for the `0x8833` unit (device numbers key slots by column, bottom-to-top; the code documents the on-screen ↔ device-slot mapping inline).

## Breaking changes

None for existing `0x8890` users — the default protocol-0 behavior is unchanged, and profiles saved under v3.3 continue to load. The Device selector defaults to `0x8840` (6 keys/2 knobs); switch it to `0x8890` if you're on the original single-knob pad.

## Known limitations

- Layouts for `0x8810`, `0x8830`, `0x8831`, and `0x8832` are **unverified** — they're registered with a generic 12-key/2-knob profile so they can connect, but the on-screen grid may not match the physical key positions. Use **Load Default (Fn)** + Live Detection to confirm and correct the mapping for your unit.
- The `0x8833` device only exposes a single layer (vs. 3 layers on `0x8890`/`0x8840`).
- Slot mapping for `0x8833` was determined via live flash-detection, not vendor documentation — report an issue if a key lights up in the wrong on-screen position.

## Installation / upgrade

1. Download `keypad-configurator-v3.4.html` from this release.
2. Open it in Chrome or Edge (WebHID required for sending to the device).
3. Existing profiles load from `localStorage` automatically, same as v3.3.
4. Connect your pad over WebHID — the Device profile is auto-selected from the PID. If it's an unlisted sibling PID, pick the closest match in the Device selector and verify the layout with Live Detection.
5. See `PROTOCOL.md` if you're adding support for another PID or debugging raw HID traffic.

The previous v3.3.0 build remains available as the **v3.3.0** release for users who only need the single 6-key/1-knob device.
