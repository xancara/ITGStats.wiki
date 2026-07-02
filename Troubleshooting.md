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
- The module (`ITGStats.lua`) must be in `Themes/Simply Love/Modules/`; `itgstats.ini` and
  `Preferences.ini` must be in the same `Save/` folder as each other.

---

## Things that are *supposed* to send nothing

These are intentional, not bugs:

- **Course mode** and **demo/attract** play are not recorded.
- **Casual game mode** sends scores only - no timing offsets or per-play detail (Simply Love
  doesn't track those in Casual).
- Non-ASCII song titles/names are truncated at the protocol's byte limits; a rare multi-byte
  character may be clipped at the boundary.

---

## Still stuck?

- Re-read the connection settings in the [Configuration reference](Configuration-Reference).
- Check the module's own README and issues on GitHub:
  <https://github.com/xancara/ITGStats>
- Look at `Logs/log.txt` in your ITGmania data folder - the module logs why it went dormant.
