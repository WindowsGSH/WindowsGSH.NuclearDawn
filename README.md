# Nuclear Dawn Dedicated Server

[![WindowsGSH](.github/assets/windowsgsh-badge.svg)](https://windowsgsh.com)
[![Status](https://img.shields.io/badge/status-needs_live_test-F59E0B)](#status)
[![Module version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FWindowsGSH%2FWindowsGSH.NuclearDawn%2Fmain%2FNuclearDawn.mod%2Fmodule.json&query=%24.version&prefix=v&label=module&color=0F766E)](NuclearDawn.mod/module.json)
[![Requires WindowsGSH](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FWindowsGSH%2FWindowsGSH.NuclearDawn%2Fmain%2FNuclearDawn.mod%2Fmodule.json%3Fbadge%3Dminimum&query=%24.minimumWindowsGshVersion&prefix=v&label=requires%20WindowsGSH&color=2563EB)](NuclearDawn.mod/module.json)
[![Licence](https://img.shields.io/badge/licence-MIT-64748B)](LICENSE.md)

This module installs, configures, starts, stops, queries, imports, and backs up a Nuclear Dawn Source server.

## Status

**NEEDS LIVE TEST.** Current Steam metadata confirms `ndsrv.exe`; Source launch/configuration and shared protocol-aware port modelling are implemented. Joining, query-protocol capture, RCON, console shutdown, and restore remain to test.

## Installation

WindowsGSH anonymously installs Steam tool `111710` and launches `ndsrv.exe -steam -game nucleardawn`. Import `NuclearDawn.mod`, add a server, install, configure, and start it.

### Import an existing server

Import accepts direct installs and WindowsGSM roots containing `serverfiles`. Preview verifies `ndsrv.exe` and reads supported `nucleardawn\cfg\server.cfg` values. Copy/Adopt remain explicit and preview does not alter the source.

## Configuration

WindowsGSH preservation-updates hostname, server/RCON passwords, Source region, LAN mode, tags, and bot quota in `nucleardawn\cfg\server.cfg`; unknown cvars/comments survive atomic writes. Bind/port/player/map settings are launch arguments.

## Networking

| Purpose | Default | Protocol | Exposure |
| --- | ---: | --- | --- |
| Game and server-browser query | `27015` | UDP | Public; opt-in UPnP. |
| Source RCON | `27015` | TCP | Private administration; never automatically forwarded. |

This is one shared numeric Source endpoint with distinct protocols—not duplicate UDP ports.

## Query, console, and administration

WindowsGSH reports process status only and does not currently implement A2S/player querying for this module. Redirected console output/input is enabled and Stop sends `quit`. The module writes Source RCON configuration but WindowsGSH does not currently send RCON for this module; use a compatible client only on a trusted/private path.

## Files and backups

`nucleardawn\cfg` and custom `nucleardawn\maps` are backup targets. Steam-installed binaries are restored by update/verification rather than copied into backups.

## Known limitations

- Query protocol/player counts, RCON, and graceful console shutdown require live validation; WindowsGSH intentionally makes no A2S capability claim.
- RCON shares the numeric game port but uses TCP and must remain private.
- Map/config compatibility with community-maintained current servers needs a live pass.

## Beta verification checklist

- [ ] Fresh-install app `111710`; verify `ndsrv.exe`, map start, join, and max players.
- [ ] Capture UDP/TCP listeners and the query protocol; add A2S/player support only after a repeatable current response. Test game UPnP only.
- [ ] Test Source RCON privately without exposing it through UPnP.
- [ ] Test direct/WindowsGSM Copy and Adopt imports.
- [ ] Test `quit`, session ending, reattachment, update, Verify Files, config/map backup, and restore.

## Support

Report issues at <https://github.com/WindowsGSH/WindowsGSH.NuclearDawn> with redacted diagnostics.

## Support development

If you like the work I do and would like to support continued WindowsGSH and module development, you can contribute here:

- [Ko-fi](https://ko-fi.com/shenniko)
- [PayPal](https://paypal.me/shenniko)

## Trust and source

Modules run with WindowsGSH's permissions. Review the manifest, C# source, [SECURITY.md](SECURITY.md), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
