# Configuration reference

Two files control the module: **`itgstats.ini`** (your key + options) and
**`Preferences.ini`** (the network allow-list). Both live in your `Save/` folder - see your
platform page for exactly where that is:
[Windows](Module-Installation-Windows#where-things-live-on-windows) -
[macOS](Module-Installation-macOS#where-things-live-on-macos) -
[Linux](Module-Installation-Linux#where-things-live-on-linux).

---

## `Save/itgstats.ini`

This is the file the Twitch [config page](Twitch-Extension-Setup) generates for you. A full
file looks like this (comments use `#`):

```ini
[ITGStats]
ApiKey=itgs_...                    # your personal key from the config page (shown once)
Url=wss://extension.smrequests.com/ingest
SendProgress=1                     # 1 = live mid-song score updates (throttled to 1 per 2s)
ShareProfileNames=0                # 1 = send profile display names to viewers
#Debug=true                        # optional, hand-add: show the song-wheel status indicator
```

| Key | Values | Default | What it does |
|---|---|---|---|
| `ApiKey` | `itgs_...` | (none) | Links your game to your channel. Comes from the config page; don't hand-edit it. Keep it private. |
| `Url` | `wss://.../ingest` | (from config page) | The stats server ingest endpoint. Provided pre-filled; leave it as generated. |
| `SendProgress` | `0` or `1` | `1` | `1` shows your score climbing live during a song (throttled to one update every 2 s); `0` updates only when the song finishes. |
| `ShareProfileNames` | `0` or `1` | `0` | `1` labels score lists with profile display names (useful for multi-player nights / guests). `0` keeps everyone anonymous as P1/P2. **Set `1` if you want per-profile stats.** |
| `Debug` | `true` / `false` | absent (`false`) | Hidden troubleshooting flag the config page never writes. Add `Debug=true` by hand to show the connection status indicator on the song wheel; leave it out for a clean screen on stream. See [Verify and go live](Verify-and-Go-Live). |

Notes:

- **Comments must use `#`.** Semicolon (`;`) comments are not recognized by ITGmania's INI
  parser.
- The `ApiKey` is stored on the server only as a salted hash. If you ever need a new one,
  click **Regenerate** on the config page and paste the new ini - the old key stops working
  immediately.

> **Upgrading from an older install?** Earlier versions used `Save/TwitchStats.ini` with a
> `[TwitchStats]` section. That still works - the module reads `itgstats.ini` first and falls
> back to the old file - so there's nothing to rename.

---

## `Save/Preferences.ini` (network allow-list)

ITGmania only connects to hosts you've explicitly allowed. Two keys matter:

```ini
HttpEnabled=1
HttpAllowHosts=*.groovestats.com,*.itgmania.com,extension.smrequests.com
```

| Key | Set to | Notes |
|---|---|---|
| `HttpEnabled` | `1` | Master switch for all of ITGmania's network access. Must be on. |
| `HttpAllowHosts` | comma-separated host list including `extension.smrequests.com` | Keep any existing entries and append the stats host. `*.smrequests.com` also matches. |

Rules to know:

- **Edit while the game is closed.** These are read once at startup; changes made while
  ITGmania is running have no effect until you restart.
- **Host only** - never include the port or path. Match the host from your ini's `Url` line.
- **Wildcards** are subdomain-only: `*.smrequests.com` matches `extension.smrequests.com`
  but **not** `smrequests.com` by itself.
- It's a **comma-separated** list - don't overwrite the existing GrooveStats/ITGmania
  entries; append yours.

---

## Where each file goes

| File | Location |
|---|---|
| `ITGStats.lua` (module) | `Themes/Simply Love/Modules/` |
| `itgstats.ini` (this file) | your `Save/` folder |
| `Preferences.ini` | your `Save/` folder (already exists) |

Exact folders per OS: [Windows](Module-Installation-Windows) -
[macOS](Module-Installation-macOS) - [Linux](Module-Installation-Linux).
