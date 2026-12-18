# Changelog

## 4.0.0

- Rewritten as a tray application with a local settings window. No Qt, no UPX-packed single file.
- Settings move to `%APPDATA%\ir2mqtt`; the MQTT password and the donation key go to the Windows Credential Manager.
- Settings and donation key from 3.x are imported on the first start.
- Persistent MQTT connection with automatic reconnect and a retained `<prefix>/status` topic.
- Flags, lights, incidents and pit road are published the moment they change.
- The donation key is checked in the background and the last check is trusted for 30 days when the server is unreachable.
- Fix: `lap` now carries the current lap instead of a constant 0.
- After installing by hand the window always opens, even if the start-in-tray setting is on.
- Updates are checked against an Ed25519 signature before the installer runs.
- The settings window is opened with a single-use link; malformed requests, foreign origins and unknown or badly typed settings are refused.
- New: optional light and dark theme. English by default, Portuguese in the settings.
- New: optional Home Assistant discovery from the app, for installs without the integration.
- New: `format_version` key in the telemetry message.
- The message, topics, units and entities are otherwise unchanged from 3.5.3.
