# Troubleshooting

Most problems are one of three things: the key file isn't where the game looks for it, the
stats host isn't allowed in `Preferences.ini`, or the key was rotated. The table below maps
symptoms to fixes.

> **Tip:** turn on the in-game indicator first. Add `Debug=true` to `Save/itgstats.ini` and
> restart - the song-select screen then shows a green/yellow/red status you can diagnose
> against (see [Verify and go live](Verify-and-Go-Live)). Without it, the module is silent by
> design.

---

## Symptom -> fix

| Symptom | Fix |
|---|---|
| No status indicator on the song wheel | Expected unless you added `Debug=true` - the indicator is off by default. If you did add it and still see nothing, the game found no `Save/itgstats.ini`; re-copy it from the config page into the correct `Save/` folder for your OS. |
| Message: `no Save/itgstats.ini found` | The file isn't in the `Save/` folder the game actually uses. Double-check full vs. portable layout on your [Windows](Module-Installation-Windows) / [macOS](Module-Installation-macOS) / [Linux](Module-Installation-Linux) page. Watch for a hidden `.txt` extension (`itgstats.ini.txt`). |
| Message: `missing ApiKey or Url` | Re-copy the ini from the config page; don't hand-edit the key. |
| Message about `HttpAllowHosts` / blocked connection | Add the stats host to `HttpAllowHosts` in `Save/Preferences.ini` (game closed) and keep `HttpEnabled=1`. Host only - no port or path. See [Configuration reference](Configuration-Reference#savepreferencesini-network-allow-list). |
| Message: `API key rejected` | The key was mistyped or never issued - re-copy from the config page. |
| Message: `API key was revoked/rotated` | Someone clicked **Regenerate** on the config page - paste the new ini. |
| Indicator stuck on **yellow** (`connecting...`) | The connection never completes: server down, a TLS issue, or a network/proxy not passing WebSocket upgrades. Check `https://extension.smrequests.com/healthz` in a browser. |
| Indicator **red** (`off`) | The module went dormant on purpose after repeated failures. Fix the cause shown at startup / in `Logs/log.txt`, then restart ITGmania. |
| Overlay froze for a moment mid-song | Harmless - the module reconnects with backoff and re-sends recent events automatically. |
| A marathon / very long song's timing **scatter** looks sparser than the in-game graph | Expected. Extreme-length charts have far too many timing points to send in full (a multi-hour song has hundreds of thousands), so the module samples the scatter's hit dots to keep the detail within size limits. Everything else is exact: the histogram and the timing figures come from a full count of every hit, and the density graph averages each group of measures instead of skipping them. Every miss is still shown (the red markers match the miss count). The one exception is a marathon with several thousand misses: past that point the markers are thinned evenly across the song rather than dropped, and the hit dots go instead. Ordinary songs send every point. |
| The session **reset right after a marathon** and the song list started over | If the game is in **non-event mode**, this is by design: a long song consumes two of your stages and a marathon three, so the game goes to its "game over" screen after it, which ends the session the same way quitting to the title screen does. A fresh session starts at the next song wheel. Event mode (the default) has no stage budget and is unaffected. |
| Config page says "Stats server unreachable" | The extension can only reach servers allow-listed in its Twitch dev-console fetch list; this is a property of the published extension, not something you set. Try again shortly. |
| Overlay never appears for viewers | The overlay only renders during an **active session**. Confirm the config page shows "live now" while you're on the song wheel, and that the extension is **activated as Overlay 1** (not just installed). |
| Copy button on the config page says "blocked" | Twitch's sandbox blocked the clipboard write. Click inside the ini text box (it selects all) and press **Ctrl+C** / **Cmd+C**. |

---

## Where are my files supposed to be?

A surprising amount of "it's not connecting" comes down to putting `itgstats.ini` in the
wrong `Save/` folder (for example, editing the full-install `%APPDATA%` copy while ITGmania is
actually running **portable**, or vice-versa).

- Recheck full vs. portable:
  [what am I?](Module-Installation#full-install-vs-portable---which-am-i)
- Recheck the exact folders: [Windows](Module-Installation-Windows) -
  [macOS](Module-Installation-macOS) - [Linux](Module-Installation-Linux)
- The module (`ITGStats.lua`) must be in `Themes/Simply Love/Modules/` (on the Digital Dance
  theme: `ITGStats-DD.lua` in `Themes/Digital Dance/Modules/`); `itgstats.ini` and
  `Preferences.ini` must be in the same `Save/` folder as each other.
- **Digital Dance players:** if the judgments on stream look shifted one column (Fantastics
  showing as Excellents, and so on) or the on-wheel indicator never appears, you're running
  the Simply Love `ITGStats.lua` - swap it for `ITGStats-DD.lua`
  ([Digital Dance theme](Module-Installation#digital-dance-theme)).

---

## Things that are *supposed* to send nothing

These are intentional, not bugs:

- **Demo/attract** play and Simply Love's **routine mode** (two players on one chart) are
  not recorded. Courses/marathons **are** recorded per song, but have no per-song detail
  view (the game only keeps that data for the course as a whole), and **Casual-mode
  courses** aren't tracked.
- **Casual game mode** sends scores only - no timing offsets or per-play detail (Simply Love
  doesn't track those in Casual).
- **"Total Steps" equals "Completed Steps"** unless `SendProgress=1` - without live
  updates, steps hit on an attempt you restarted can't be counted.
- Songs watched under **autoplay** are dimmed, tagged "AUTO", and left out of the session
  average on purpose.
- Non-ASCII song titles/names are truncated at the protocol's byte limits; a rare multi-byte
  character may be clipped at the boundary.

---

## Tournament mode

The Status card on the Configure page tells you the attach state. See also the
[Tournament organizer guide](Tournament-Organizer-Guide).

- *"not approved yet"* - expected until a human approves your key request; machines attach
  automatically once it's approved.
- *"key not recognized"* - mistyped, denied, or the event ended (keys are retired after the
  end date).
- *"machine limit reached"* - the event hit its machine cap; this machine keeps streaming
  to its own channel only.
- Plays without a shared profile name appear as **"Guest"** in tournament views and can't
  join the leaderboard - set `ShareProfileNames=1` on every machine.
- **A cabinet's plays stopped appearing** while another cabinet's still do, or two
  cabinets keep dropping in and out (with `Debug=true` the indicator ends up `off`) -
  the two cabinets share one `ApiKey`, and the newer connection took over. Each cabinet
  needs its own channel's key; fix the ini and restart ITGmania. See
  [Cabinets without a stream](Tournament-Organizer-Guide#cabinets-without-a-stream).
- **One player shows up twice on the leaderboard** - the profile name differs between
  cabinets (names are matched exactly, including capitals). Use the same profile name
  everywhere.
- **A match shows as a tie although one player scored higher** - the event's scoring
  decides: under ITG scoring two 100.00% ITG scores tie even if the EX scores differ.
  The results page says *scored by EX score* or *scored by ITG score*.
- **Practice or test plays show up in the results** - they were finished on an event
  day (from 14 hours before the start date, UTC) on an attached cabinet, which always
  counts. Plays from before the cabinet attached, or before the start date, never do.
  Practise without a profile on event days: Guest plays never reach the leaderboard. See
  [Which plays count](Tournament-Organizer-Guide#step-5---check-every-cabinet-before-doors-open).
- **A cabinet's test play never shows up in the results** - it was played before the
  start date (attaching early is fine, but plays only count from the start date), or
  before the cabinet attached. If the Status card says *attached*, the cabinet is ready.
- **The cabinet never attaches, and the Status card shows no tournament line at all** -
  the module is older than 0.2.0 (it ignores `TournamentKey=`), or the line still starts
  with `#`. Update the module and check the ini.
- **Every match involving one player is a tie under EX scoring** - that player is on
  Casual mode, which records no EX score. Play tournaments in ITG or FA+ mode
  ([game setup](Tournament-Organizer-Guide#step-4---set-up-the-game-on-each-cabinet)).

---

## Still stuck?

- Re-read the connection settings in the [Configuration reference](Configuration-Reference).
- Check the module's own README and issues on GitHub:
  <https://github.com/xancara/ITGStats>
- Look at `Logs/log.txt` in your ITGmania data folder - the module logs why it went dormant.
