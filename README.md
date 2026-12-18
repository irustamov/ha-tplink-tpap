# TP-Link Smart Home with TPAP support

A drop-in replacement for Home Assistant's built-in **TP-Link Smart Home** (`tplink`) integration that can also talk to devices on TP-Link's new **TPAP** firmware.

> **Temporary.** This exists only until Home Assistant ships a python-kasa release with TPAP support. When that happens, remove this integration (see [Uninstall](#uninstall)) and go back to the built-in one.

## Why

During 2026 TP-Link pushed firmware updates (for example HS200 1.4.0, KP125M 1.4.1, P110 1.4.x) that switch devices from the KLAP protocol to the new **TPAP** protocol. Home Assistant 2026.12 ships python-kasa 0.13.0, which cannot speak TPAP. After the update, the device keeps working from the Kasa/Tapo app but drops out of Home Assistant with errors such as:

- `Device 192.168.x.x responded with unexpected klap response b'<html><body><center>200 OK</center></body></html>' to handshake1`
- `Unsupported device ... encrypt_type='TPAP'`

See [home-assistant/core#194200](https://github.com/home-assistant/core/issues/194200) and [python-kasa#1590](https://github.com/python-kasa/python-kasa/issues/1590).

TPAP support is being written upstream in [python-kasa PR #1592](https://github.com/python-kasa/python-kasa/pull/1592) by @ZeliardM. It has not been released yet. This repository makes that work installable on Home Assistant OS through HACS.

## What it is

- `custom_components/tplink` is the **unmodified** `tplink` integration from Home Assistant **2026.12.2**, with its official translations. Only `manifest.json` changes: it points to a python-kasa build that has TPAP support, and it carries a version for HACS.
- That build comes from the branch [`irustamov/python-kasa@tpap-ha`](https://github.com/irustamov/python-kasa/tree/tpap-ha). The branch is PR #1592 at commit `ab5540fa350e5fe72b1cf5262d032b810db937a3` plus **one commit**. That commit removes the `Programming Language :: Python :: 3.15` classifier, because Home Assistant's build tool rejects it as unknown when it installs the package from source. Nothing else changes, so you can check this with `git diff ab5540f tpap-ha`.
- Because it overrides the core integration, it keeps all your existing TP-Link config entries, entity IDs and automations. It supports every device the built-in integration supports. On top of that it supports TPAP devices.

## Devices

Everything the built-in integration supports keeps working. On my install, legacy XOR, KLAP and TPAP HS200 switches run side by side in this integration.

PR #1592 marks these TPAP firmwares as supported: **EP25, HS200, KP125M, P110, P110M, S505D, RV20 Max Plus**. The code also covers other TPAP devices (Tapo and Kasa plugs and switches, Kasa IOT devices on TPAP firmware, cameras, doorbells, hubs, vacuums). Those are untested, so please open an issue with the result if you try one.

## Install

1. **Take a backup** (Settings → System → Backups).
2. HACS → ⋮ → **Custom repositories** → add `https://github.com/irustamov/ha-tplink-tpap`, category **Integration**.
3. Install **TP-Link Smart Home (TPAP)**.
4. **Restart Home Assistant.** On the first start it builds python-kasa from source, which takes a minute or two longer than usual. Home Assistant will warn that a custom integration overrides the core `tplink`. That is expected.
5. TPAP devices now show up as needing re-authentication. Open Settings → Devices & Services → TP-Link and re-authenticate each one with your **TP-Link account** email and password, the ones you use in the Kasa/Tapo app.

### Re-authentication tips

- TPAP checks your credentials against the account that owns the device. The email must match exactly. Phones often capitalize the first letter, and `Name@...` fails where `name@...` works.
- With a wrong email or password, the debug log (`kasa: debug`) shows `Error in pake_share: STAT_ACCESS_ERROR(-2203)` and the UI shows `invalid_auth`.
- The device announces the md5 of its owner's email in the `owner` field of the TPAP connection parameters. You can compare it with `echo -n you@example.com | md5sum` to confirm which account owns it.
- Make one attempt at a time, so the device does not start throttling logins.

## Uninstall

When a Home Assistant release with TPAP support is out, or if something goes wrong:

1. HACS → TP-Link Smart Home (TPAP) → ⋮ → Remove. Alternatively, delete `config/custom_components/tplink`.
2. Restart Home Assistant. The built-in integration takes over the same config entries.

## Compatibility and updates

This copy matches Home Assistant **2026.12.2**. Newer Home Assistant versions may change the internal APIs this integration uses. I will try to refresh it for new releases until it is no longer needed. Check the [releases](https://github.com/irustamov/ha-tplink-tpap/releases) before you update Home Assistant.

## Credits and licenses

- The integration code is from [Home Assistant](https://github.com/home-assistant/core) by its contributors (TP-Link integration code owners: @rytilahti, @bdraco, @sdb9696), under the **Apache License 2.0**. See [`LICENSE`](LICENSE).
- [python-kasa](https://github.com/python-kasa/python-kasa) is by the python-kasa developers, under **GPL-3.0-or-later**. TPAP support is by @ZeliardM ([PR #1592](https://github.com/python-kasa/python-kasa/pull/1592)). This repository does not bundle python-kasa. Home Assistant downloads it from the source branch above.
- Not affiliated with TP-Link, Home Assistant or the python-kasa project. Use at your own risk.
