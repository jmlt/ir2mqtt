# ir2mqtt

ir2mqtt publishes iRacing telemetry to an MQTT broker, so Home Assistant can use it for lights that follow the flags, dashboards and automations.

It runs on the Windows PC that runs the game, sits in the system tray and opens a settings window when you need it.

![ir2mqtt next to iRacing](assets/screenshots/in-game.png)

## Install

1. Have an MQTT broker. In Home Assistant, install the Mosquitto broker add-on and add the MQTT integration.
2. Download `ir2mqtt-4.0.0-setup.exe` from the [latest release](https://github.com/jmlt/ir2mqtt/releases/latest) and run it. It needs Windows 10 or 11, 64-bit, and no administrator rights.
3. In the First setup window enter the address and login of your broker, tick "Create the entities in Home Assistant from this app", choose Test connection, then Finish.
4. Start iRacing. The entities appear in Home Assistant as one MQTT device named "iRacing Telemetry".

The entities, names and units are the same as in version 3.5.3, so existing automations keep working. The old [integration](https://github.com/jmlt/ir2mqtt_integration) is closed and no longer needed. If you already have it, it keeps working and your automations are safe.

The [wiki](https://github.com/jmlt/ir2mqtt/wiki) has the step-by-step guide, the settings reference and troubleshooting.

The Home Assistant device while a session runs:

![iRacing Telemetry device in Home Assistant](assets/screenshots/ha-device.png)

The app window:

![Status tab with live data](assets/screenshots/status-live.png)

![MQTT settings](assets/screenshots/settings-mqtt.png)

## Donation key

Flags, start lights, incidents and pit road need a donation key. Everything else works without one.

- **Donation keys from earlier versions still work.** On the first start the app imports your donation key with your 3.x settings, or you can paste it in the Donation key tab.
- **Lost your donation key?** Open the Donation key tab and choose "I lost my donation key". Enter the email you donated with, then the 6-digit code sent to that address. The app recovers and activates the donation key. The code is valid for 15 minutes. If the email does not arrive, check your spam folder.
- **New donation key:** donate through [PayPal](https://www.paypal.com/donate/?hosted_button_id=CYPAHB9LRC4TN) or scan the QR code below. The donation key is sent to the email address you used.

<img src="assets/QR.png" alt="Donation QR code" width="180">

The server stores only your email address, to link it to your donation key and your total donated. Payment details never reach it.

## What the app sends

| To | What | When |
| --- | --- | --- |
| Your MQTT broker | Telemetry and online status | While sending is on |
| `ir2mqtt.sys1823.pt` | Your donation key, to validate it. Your email address, only if you use donation key recovery | At start-up and then in the background |
| `api.github.com` | A request for the latest release | When "Check for updates automatically" is on |

There is no usage tracking and no advertising. Logs stay on your computer until you choose to send them.

## Verify the download

Each release has the installer, a `.sha256` file and a `.sig` signature file. To check the installer, run this in PowerShell and compare the result with the `.sha256` file:

```
Get-FileHash .\ir2mqtt-4.0.0-setup.exe -Algorithm SHA256
```

The app checks the signature itself before it runs an update, and refuses any installer that does not match.

## Windows SmartScreen

SmartScreen may warn about the installer while it is new and few people have downloaded it. Compare the hash as described above, then choose "More info" and "Run anyway".

## Settings and uninstall

Settings are in `%APPDATA%\ir2mqtt`. The MQTT password and the donation key are in the Windows Credential Manager. Uninstalling leaves them in place, so a reinstall keeps your setup.

## Support

- Guides: [wiki](https://github.com/jmlt/ir2mqtt/wiki)
- Application: [issues](https://github.com/jmlt/ir2mqtt/issues). Attach the log file from the About tab ("Download logs"). It contains no passwords or donation key.
- Discussion: [Home Assistant community forum](https://community.home-assistant.io/t/ir2mqtt-bring-iracing-live-telemetry-to-home-assistant/901589)

## Source and licence

The Windows application is distributed as a binary and is free to use. The terms are in [LICENSE.txt](LICENSE.txt). The old [Home Assistant integration](https://github.com/jmlt/ir2mqtt_integration) is closed and no longer updated.

## Legal notice

ir2mqtt is an independent project. It is not affiliated with, sponsored by or endorsed by iRacing.com Motorsport Simulations, LLC. iRacing and its logos are trademarks of that company and are used only to state compatibility. The app reads telemetry locally through the iRacing SDK. It does not modify the game or connect to iRacing servers.

Donations are voluntary and support ir2mqtt only. A donation key unlocks extra features of this program. Nothing from iRacing is sold or unlocked. You need your own iRacing account and you must follow the iRacing Terms of Use.

The software is provided as is, without warranty. Use it at your own risk and do not use it for safety-critical functions. The donation key and the extra features are provided on a best-effort basis.

Full text: [Legal notice](https://github.com/jmlt/ir2mqtt/wiki/Legal).
