# Security

Report vulnerabilities privately through GitHub security advisories on this repository. Please do not open a public issue for them.

You can expect an answer within a few days. Fixes are released as a new version and listed in the [changelog](CHANGELOG.md).

## What the program does and does not trust

- The settings window is a web page served on `127.0.0.1` only. Opening it needs a single-use link that the program hands to its own window; the window then holds a session cookie (`HttpOnly`, `SameSite=Strict`). Requests must carry the right `Host`, a matching `Origin` when the browser sends one, and a custom header, so other web pages cannot drive it.
- The MQTT password and the donation key are kept in the Windows Credential Manager, not in `config.json`. If the Credential Manager is not available they stay in the file.
- Updates are downloaded from this repository's releases only, and the installer is run only if its Ed25519 signature verifies against a public key that is built into the program. The signature covers the version as well as the file. The `.sha256` file next to each release is for checking a download by hand.
- Logs and the bundle you can download from the About tab leave out passwords, donation keys, host names and e-mail addresses.
- Without TLS enabled, the MQTT user name and password travel unencrypted to the broker. Turn on the TLS option when the broker is not on your own network.

## What the licence server does

- It receives your donation key, or your donation e-mail address when you use donation key recovery, over HTTPS. See [Privacy](https://github.com/jmlt/ir2mqtt/wiki/Donation-Key#privacy).
- Recovery codes are single-use, valid for 15 minutes, and requests are rate limited.

## Releases

Installers are signed with a signing key that is kept offline. The program has no code-signing certificate yet, so Windows SmartScreen may warn on the first run of a new release. Check the hash as described in the [README](README.md#verify-the-download).
