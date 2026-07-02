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
| `verify-01-debug-indicator.png` | Song-select screen with the green **TwitchStats: connected** indicator in the top-left (needs `Debug=true`). |
