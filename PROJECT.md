# Project: FNB48S controls in Utilitarian

This fork of [CapnBry/fnb48-web](https://github.com/CapnBry/fnb48-web) is the **reference** for a
cleaner FNB48S control screen inside the Utilitarian Android app (`usb.meter`). The app work happens
in the Utilitarian repository; this repository supplies the protocol and the feature set.

- Plan: `docs/design/FNB48-METER.md` in Utilitarian
- Tracking issue: Utilitarian #32, phases #33–#40

## What is used from here

| File | Used for |
|---|---|
| `docs/PROTOCOL.md` | Wire format, commands `81`–`8A`, messages `01`–`0A`, the Android discovery workaround, captured frames (become unit tests) |
| `web/fnb48.js` | Client logic to port: frame builder, parser, trigger payloads, reconnect handling |
| `web/index.html` | Feature checklist: live trace, energy groups, fast-charge trigger, alarms, CSV, diagnostics |
| `web/cable.js` | Cable-resistance method (later, not scheduled) |

## Keeping in step with upstream

Upstream is still active. To pull its changes into this fork, use **Sync fork** on the GitHub page,
then check whether `docs/PROTOCOL.md` changed; protocol changes go into Utilitarian's
`core/usb/Fnb58.kt` and its tests.

## Licence

MIT (see `LICENSE`). Code ported into Utilitarian keeps the attribution in its file header.
