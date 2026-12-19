# Wiki screenshots - shot list

The wiki pages reference the PNG files below with `![alt](images/<name>.png)`. Until a real
capture is dropped in, the page shows a broken-image icon with the caption underneath - that
is expected for this scaffold.

Capture each shot at a normal window size, crop to the relevant area, and save as a **PNG**
with the exact filename listed. Blur or crop out anything private (real API keys, email,
other channels). **Never** leave a full, un-blurred `itgs_...` key visible in a shipped shot.

## Twitch (browser) - used by `Twitch-Extension-Setup.md` and `Verify-and-Go-Live.md`

| Filename | What to capture |
|---|---|
| `twitch-01-dashboard-extensions.png` | Creator Dashboard (`dashboard.twitch.tv`), left sidebar with **Extensions** expanded / the Extensions page open. |
| `twitch-02-discovery-search.png` | Extensions -> **Discovery** (browse) tab with "ITG Stats" typed in the search box and the result showing. |
| `twitch-03-install.png` | The ITG Stats extension detail view with the **Install** button visible. |
| `twitch-04-my-extensions-activate.png` | **My Extensions** tab, ITG Stats card, the **Activate** dropdown open showing **Set as Overlay 1**. |
| `twitch-05-config-open.png` | Where to click to reach **Configure** (the gear/Configure control on the ITG Stats card). |
| `twitch-06-config-generate-key.png` | The config page on first load: **Status** card ("No key yet...") and the **Generate key** button. |
| `twitch-07-config-key-ini.png` | The config page after Generate key: the one-time key, the pre-filled `itgstats.ini` text box, and the **Copy itgstats.ini** button. **Blur the key.** |
| `twitch-08-config-live-status.png` | The **Status** card reading **"Game connected - live now"** (capture while the game is connected). |
| `twitch-09-overlay-live.png` | The ITG Stats pill + session panel as it appears on the live stream/overlay. |

## Panel and mobile - used by `Twitch-Extension-Setup.md`, `Overview.md` and `Tournament-Pages.md`

Captured 2026-12-18 the same way as the tournament shots below: `panel.html` /
`mobile.html` loaded under the production origin with Twitch's own query parameters
(`anchor=panel`, `platform=mobile`), fed by simulated cabinets on a local stats server,
at 2x pixel density (the pages show them at 318 / 300-390 px wide with `<img width>`).

| Filename | What to capture |
|---|---|
| `panel-01-waiting.png` | Panel (318x496) with no session: "Waiting for a session...". |
| `panel-02-session.png` | Panel (318x496) mid-session: profile drop-down, totals, a song **playing**, finished songs. |
| `panel-03-detail.png` | Panel (318x496) with a finished song's breakdown open (spare; not used on a page yet). |
| `mobile-01-session.png` | Mobile layout (390 px wide, portrait): the session list. |
| `mobile-02-detail.png` | Mobile layout: a finished song's breakdown. |
| `mobile-03-tournament.png` | Mobile layout on the **Tournament** tab: name, dates, results link, Leaders, Current matches, Recent plays. |

## Windows - used by `Module-Installation-Windows.md`

| Filename | What to capture |
|---|---|
| `win-01-appdata-save.png` | File Explorer at `%APPDATA%\ITGmania\Save` showing `itgstats.ini` (address bar visible). |
| `win-02-themes-modules.png` | File Explorer at `...\Themes\Simply Love\Modules` showing `ITGStats.lua`. |
| `win-03-preferences-httpallowhosts.png` | `Preferences.ini` open in an editor with the `HttpAllowHosts` line visible. |
| `win-04-portable-ini.png` | The ITGmania root folder (containing `Program\`) with `Portable.ini` present. |

## macOS - used by `Module-Installation-macOS.md`

| Filename | What to capture |
|---|---|
| `mac-01-appsupport-save.png` | Finder at `~/Library/Application Support/ITGmania/Save` showing `itgstats.ini`. |
| `mac-02-themes-modules.png` | Finder at `~/Library/Application Support/ITGmania/Themes/Simply Love/Modules` showing `ITGStats.lua`. |
| `mac-03-preferences.png` | `Preferences.ini` open with the `HttpAllowHosts` line visible. |

## Linux - used by `Module-Installation-Linux.md`

| Filename | What to capture |
|---|---|
| `linux-01-itgmania-save.png` | File manager (hidden files shown) at `~/.itgmania/Save` showing `itgstats.ini`. |
| `linux-02-themes-modules.png` | File manager at `~/.itgmania/Themes/Simply Love/Modules` showing `ITGStats.lua`. |
| `linux-03-preferences.png` | `Preferences.ini` open with the `HttpAllowHosts` line visible. |

## Verify - used by `Verify-and-Go-Live.md`

| Filename | What to capture |
|---|---|
| `verify-01-debug-indicator.png` | Song-select screen with the green **ITGStats: connected** indicator in the top-left (needs `Debug=true`). |

## Tournaments - used by `Tournament-Organizer-Guide.md` and `Tournament-Pages.md`

Captured 2026-12-18 from a simulated event on a local copy of the stats server
(`tools/` sim-game cabinets, headless Edge, pages loaded under the production origin);
all keys are masked. The pending-state shot comes from a separate channel, so its test
players never reach the leaderboard in the later shots.

| Filename | What to capture |
|---|---|
| `tournament-01-request-form.png` | `tournament-request.html` filled in (name, dates, Scoring = EX score, contact). |
| `tournament-02-request-key.png` | The "Your tournament key" box after **Request key**. **Mask the key.** |
| `tournament-03-config-card.png` | Config page **Tournament mode** card with a key pasted and the ShareProfileNames notice. **Mask the key.** |
| `tournament-04-config-ini.png` | Config page **API key** card: the generated ini including `TournamentKey=`. **Mask both keys.** |
| `tournament-05-config-status.png` | Config page **Status** card: game connected + "Tournament: <name> ... attached". |
| `tournament-06-overlay-tab.png` | Overlay (panel view) on the **Tournament** tab: name, dates, the **Full results on extension.smrequests.com ↗** link, Leaders (wins / matches), Current matches, Recent plays. |
| `tournament-07-results-live.png` | `tournament.html?id=...` while live: Current matches cards above the match list. |
| `tournament-08-results-matches.png` | Results page **Matches** view with winners highlighted. |
| `tournament-09-results-players.png` | Results page **Players** view: Standings + one expanded player. |
| `tournament-10-results-match.png` | Results page match detail: both players' charts side by side. |
| `tournament-11-public-list.png` | `tournaments.html` with an event and its **live** badge. |
| `tournament-12-config-pending.png` | Config page **Status** card after a cabinet connected with a not-yet-approved key: "Tournament key not approved yet ...". |
