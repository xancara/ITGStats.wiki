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
file looks like this — note that **`#` comments always sit on their own line** (the game
keeps everything after `=` as the value, so a comment placed after a setting corrupts it):

```ini
[ITGStats]
# your personal key from the config page (shown once)
ApiKey=itgs_...
Url=wss://extension.smrequests.com/ingest
# 1 = live mid-song score updates (throttled to 1 per 2s)
SendProgress=1
# 1 = send profile display names to viewers
ShareProfileNames=0
# optional: joins a multi-machine event (see below) - paste a real key and
# remove the leading '#'; never leave a placeholder value on this line
#TournamentKey=itgt_...
# optional label for this machine inside a tournament
#MachineId=LEFT-CAB
# optional, hand-add: show the song-wheel status indicator
#Debug=true
```

| Key | Values | Default | What it does |
|---|---|---|---|
| `ApiKey` | `itgs_...` | (none) | Links your game to your channel. Comes from the config page; don't hand-edit it. Keep it private. |
| `Url` | `wss://.../ingest` | (from config page) | The stats server ingest endpoint. Provided pre-filled; leave it as generated. |
| `SendProgress` | `0` or `1` | `1` | `1` shows your score climbing live during a song (throttled to one update every 2 s); `0` updates only when the song finishes. Live updates also feed the "Total Steps" counter - without them, steps hit on restarted attempts can't be counted. |
| `ShareProfileNames` | `0` or `1` | `0` | `1` labels score lists with profile display names (useful for multi-player nights / guests). `0` keeps everyone anonymous as P1/P2. **Set `1` if you want per-profile stats - and it's required for tournament mode** (tournament scores are grouped by profile name). |
| `TournamentKey` | `itgt_...` | absent | Optional. Joins this machine's plays into a multi-machine event feed (see [Tournament mode](#tournament-mode)). Your channel overlay is unchanged; a wrong, not-yet-approved, or expired key never breaks normal streaming. |
| `MachineId` | short label | absent | Optional, only meaningful with `TournamentKey`. Labels this machine (like `LEFT-CAB`) for the broadcaster's config page; left out, the machine profile's ID is used. Never shown to viewers. |
| `Debug` | `true` / `false` | absent (`false`) | Hidden troubleshooting flag the config page never writes. Add `Debug=true` by hand to show the connection status indicator on the song wheel; leave it out for a clean screen on stream. See [Verify and go live](Verify-and-Go-Live). |

Notes:

- **Comments must use `#` and must be whole lines.** Semicolon (`;`) comments are not
  recognized by ITGmania's INI parser, and a `#` comment after a value is **not** stripped -
  it becomes part of the value (e.g. `ShareProfileNames=1  # note` silently reads as *off*,
  and a commented `TournamentKey=` line sends a garbage key).
- The `ApiKey` is stored on the server only as a salted hash. If you ever need a new one,
  click **Regenerate** on the config page and paste the new ini - the old key stops working
  immediately.

> **Upgrading from an older install?** Earlier versions used `Save/TwitchStats.ini` with a
> `[TwitchStats]` section. That still works - the module reads `itgstats.ini` first and falls
> back to the old file - so there's nothing to rename.

---

## Tournament mode

One tournament key aggregates every machine at an event into a combined feed,
leaderboard, and public results page - on top of each machine's own channel overlay.
The full walkthrough, with screenshots, is the
[Tournament organizer guide](Tournament-Organizer-Guide).

1. **Request a key** at
   <https://extension.smrequests.com/tournament-request.html> (name, dates, contact).
   The key is shown **once** and starts **pending** - a human approves every request.
   The Configure page's Status card shows "not approved yet" until then.
2. **On each machine**, paste the key into the Configure page's **Tournament mode** card
   and copy the updated ini - it adds `TournamentKey=` and switches
   `ShareProfileNames=1` (tournament scores are grouped by player profile name; plays
   without one show as "Guest" and can't join the leaderboard).
3. Optional: `MachineId=LEFT-CAB` labels each cab for the broadcaster. Viewers never see
   machine names - all plays merge into one feed.

**Every machine needs its own `ApiKey`** (its own Twitch channel). The tournament key is
added on top of the channel key, not instead of it, and the server keeps one game
connection per channel: of two machines sharing one ini, one ends up disconnected and
stops sending until ITGmania restarts. For a
machine with no stream, use a separate Twitch account that never goes live - see
[Cabinets without a stream](Tournament-Organizer-Guide#cabinets-without-a-stream).

The key works from approval until one day after the event's end date; full results stay
on the public pages (<https://extension.smrequests.com/tournaments.html>) for about
**60 days** after the event.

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
| `ITGStats-DD.lua` (module, Digital Dance theme only) | `Themes/Digital Dance/Modules/` |
| `itgstats.ini` (this file) | your `Save/` folder |
| `Preferences.ini` | your `Save/` folder (already exists) |

Exact folders per OS: [Windows](Module-Installation-Windows) -
[macOS](Module-Installation-macOS) - [Linux](Module-Installation-Linux).
