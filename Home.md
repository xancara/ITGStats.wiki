# ITG Stats - Setup Wiki

Show your **live ITGmania session stats** to your Twitch viewers. A small Simply Love
module streams the data straight from your game; the Twitch extension draws it on your
stream. No companion app, no OBS browser source, nothing collected from viewers.

Songs, **courses and marathons**, per-song evaluation detail, two-player sessions, and
optional **multi-machine tournaments** - on the video overlay, in a panel under your stream,
and in the Twitch mobile apps.

> **New here?** Read the [Overview](Overview) first to see what viewers get and what you
> need. Then follow the three setup steps below in order.

---

## Quick start (about 5 minutes)

Do the steps **in order** - the Twitch config page gives you a file you need for the game
module.

| # | Step | Where | Page |
|---|------|-------|------|
| 1 | Install & activate the extension, then generate your key | Twitch (in a browser) | [Twitch extension setup](Twitch-Extension-Setup) |
| 2 | Drop the module into Simply Love and save your key file | Your gaming PC | [Windows](Module-Installation-Windows) - [macOS](Module-Installation-macOS) - [Linux](Module-Installation-Linux) |
| 3 | Allow the connection, start the game, confirm it's live | Your gaming PC | [Verify and go live](Verify-and-Go-Live) |

The [Configuration reference](Configuration-Reference) explains every option in
`itgstats.ini`, and [Troubleshooting](Troubleshooting) covers anything that goes wrong.

**Running a tournament?** Set up each cabinet as above, then follow the
[Tournament organizer guide](Tournament-Organizer-Guide). The
[Tournament pages](Tournament-Pages) explain what viewers and the public results page show.

---

## What you need

| Requirement | Notes |
|---|---|
| **ITGmania >= 1.2.0** | Free, open source (Windows / macOS / Linux). The module uses ITGmania's built-in WebSocket support, added in 1.2.0. Tested against 1.3.x. <https://www.itgmania.com/> |
| **Simply Love >= 5.8.1** | The standard ITGmania theme, bundled with ITGmania 1.2.0+. ArrowCloud/Zmod >= 5.8.1 also works. Tested against 5.9.x. **Digital Dance >= 1.1.5** works with its own module file, `ITGStats-DD.lua` (*needs more testing*) - see [Digital Dance theme](Module-Installation#digital-dance-theme). |
| **The `ITGStats.lua` module** | One file, dropped into the theme. Download from <https://github.com/xancara/ITGStats/blob/main/module/ITGStats.lua> |
| **The "ITG Stats" Twitch extension** | Installed and activated on your channel as a video overlay (or a panel under the stream); works in the Twitch mobile apps too. |
| **Outbound HTTPS/WSS** | Your PC reaches the stats server on port 443. No inbound ports, no port forwarding. |

There is **no companion app, no OBS plugin, and no browser source** to manage - the module
talks to the stats server directly from inside the game.

---

## How it fits together

```
  ITGmania (Simply Love + ITGStats.lua)
        |
        |  outbound wss://  (gameplay stats only)
        v
  Stats server (extension.smrequests.com)
        |
        |  Twitch Extension PubSub
        v
  ITG Stats overlay  ->  your viewers
```

- The **module** watches your gameplay/evaluation screens and streams per-song and
  per-session stats as JSON over a secure outbound WebSocket.
- The **stats server** relays those to the extension via Twitch's PubSub.
- The **overlay** shows a small "ITG Stats" pill; viewers click it to browse the session at
  their own pace. When you aren't playing, the overlay hides itself. You choose which corner
  the pill sits in on the config page, and the same stats are available as a **panel** under
  your stream and in the **Twitch mobile apps**.

See the [Overview](Overview) for the full feature list and privacy details.

---

*ITGmania is free, open-source software. Simply Love is the community's standard ITGmania
theme. ITG Stats is an independent project and is not affiliated with the ITGmania or
Simply Love teams.*
