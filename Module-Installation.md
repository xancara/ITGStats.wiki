# Step 2 - Install the game module

The game side is the same three files on every platform - only the **folder locations**
differ. Pick your operating system:

- **[Windows](Module-Installation-Windows)**
- **[macOS](Module-Installation-macOS)**
- **[Linux](Module-Installation-Linux)**

Each page covers both a **full install** (ITGmania keeps your data in your user profile) and
a **portable install** (everything lives inside the ITGmania folder).

---

## What you're placing (the same everywhere)

| File | What it is | Goes in |
|---|---|---|
| `ITGStats.lua` | The Simply Love module (download from GitHub) | `Themes/Simply Love/Modules/` |
| `itgstats.ini` | Your key + server URL (copied from the [config page](Twitch-Extension-Setup)) | your `Save/` folder |
| `Preferences.ini` | Already exists - you add the server host to `HttpAllowHosts` | your `Save/` folder |

So every install is really just:

1. **Drop the module** into `Themes/Simply Love/Modules/`.
2. **Save your key file** as `itgstats.ini` in `Save/`.
3. **Allow the connection** by editing `Save/Preferences.ini` (game closed).
4. **Start the game** and confirm - see [Verify and go live](Verify-and-Go-Live).

The per-OS pages tell you exactly where `Themes/` and `Save/` live on your system.

### Digital Dance theme

Playing on the **Digital Dance** theme (1.1.5 or later) instead of Simply Love? Use the
Digital Dance build of the module. Digital Dance support **needs more testing** - it works
in early in-game testing, but please report anything that looks off (see
[Overview](Overview#digital-dance-theme-support-needs-more-testing)).

| File | Goes in |
|---|---|
| `ITGStats-DD.lua` (download from <https://github.com/xancara/ITGStats/blob/main/module/ITGStats-DD.lua>) | `Themes/Digital Dance/Modules/` |

Everything else - `itgstats.ini`, `Preferences.ini`, the per-OS steps - is identical; just
read `Digital Dance` wherever the steps say `Simply Love`.

- **Why a separate file?** Digital Dance names its game mode, EX-score option and song
  wheel differently from Simply Love. The plain `ITGStats.lua` loads there but reports your
  judgments one window off and won't show the on-wheel indicator.
- **One module file per theme.** Never put both files in the same `Modules` folder. If you
  switch between both themes, put `ITGStats.lua` in Simply Love's folder and
  `ITGStats-DD.lua` in Digital Dance's - they share the same `itgstats.ini`.

---

## Full install vs. portable - which am I?

ITGmania is **portable** if a file named **`Portable.ini`** exists in the ITGmania
program folder (the folder that contains `Program/`, `Songs/`, `Themes/`). If that file is
present, ITGmania keeps **all** of its writable data (`Save/`, `Logs/`, etc.) inside the
ITGmania folder itself.

If there's **no** `Portable.ini`, it's a **full install**, and ITGmania keeps your writable
data in your user profile (a different folder per OS - see your platform page).

> Not sure? The quickest test: look for `Portable.ini` next to the `Program` folder. Present
> = portable; absent = full install. Each OS page lists both paths so you can just check
> whichever folder exists.

---

## Download the module

Get `ITGStats.lua` from GitHub:
<https://github.com/xancara/ITGStats/blob/main/module/ITGStats.lua>

On that page, use the **Download raw file** button (the download icon at the top-right of the
file view) to save `ITGStats.lua`. Don't copy/paste the rendered page - save the raw file so
it stays valid Lua.

Then continue on your platform page:
[Windows](Module-Installation-Windows) - [macOS](Module-Installation-macOS) -
[Linux](Module-Installation-Linux).
