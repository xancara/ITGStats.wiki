# Step 2 (Windows) - Install the game module

Before you start, make sure you've finished [Twitch extension setup](Twitch-Extension-Setup)
and have the `itgstats.ini` text on your clipboard (or somewhere you can paste it).

Two layouts are covered below - do the one that matches your ITGmania:

- **[Full install](#full-install-recommended)** - the normal installer; data lives in
  `%APPDATA%`.
- **[Portable install](#portable-install)** - everything lives inside the ITGmania folder
  (a `Portable.ini` is present).

Not sure which you have? See
[full install vs. portable](Module-Installation#full-install-vs-portable---which-am-i).

---

## Where things live on Windows

| | Full install | Portable install |
|---|---|---|
| ITGmania program folder | wherever you installed it, e.g. `C:\Games\ITGmania\` (contains `Program\`) | same |
| `Save/` folder | `%APPDATA%\ITGmania\Save\` | `<ITGmania>\Save\` |
| `Preferences.ini` | `%APPDATA%\ITGmania\Save\Preferences.ini` | `<ITGmania>\Save\Preferences.ini` |
| Simply Love theme | `<ITGmania>\Themes\Simply Love\` | `<ITGmania>\Themes\Simply Love\` |

`%APPDATA%` expands to `C:\Users\<you>\AppData\Roaming`. Paste `%APPDATA%\ITGmania\Save`
straight into the File Explorer address bar and press Enter to jump there.

> **AppData is hidden by default.** You don't need to unhide it - just type the
> `%APPDATA%\...` path into the address bar. If you prefer to browse, enable
> **View -> Show -> Hidden items** in File Explorer.

> **Digital Dance theme?** Wherever this page says `Themes/Simply Love/Modules/`, use
> `Themes/Digital Dance/Modules/` instead, and drop in **`ITGStats-DD.lua`** (not
> `ITGStats.lua`). The key file and `Preferences.ini` steps are unchanged. See
> [Install the game module](Module-Installation#digital-dance-theme).

---

## Full install (recommended)

### 1. Drop in the module

1. Open your ITGmania program folder and go to `Themes\Simply Love\`.
2. If there's no `Modules` folder inside it, create one: `Themes\Simply Love\Modules\`.
3. Copy the downloaded **`ITGStats.lua`** into that `Modules` folder.

![File Explorer at Themes\Simply Love\Modules showing ITGStats.lua](images/win-02-themes-modules.png)

*`<ITGmania>\Themes\Simply Love\Modules\ITGStats.lua`*

> **If your ITGmania is under `C:\Program Files\`** (Windows may block writing there), put the
> module in the user-data theme layer instead - ITGmania merges it with the shipped theme:
> `%APPDATA%\ITGmania\Themes\Simply Love\Modules\ITGStats.lua` (create the folders). Either
> location works; use whichever you can write to.

### 2. Save your key file

1. In File Explorer, go to `%APPDATA%\ITGmania\Save\`.
2. Create a new text file named exactly **`itgstats.ini`** (not `itgstats.ini.txt` - see the
   note below).
3. Open it, **paste** the config you copied from the Twitch config page, and save.

![File Explorer at %APPDATA%\ITGmania\Save showing itgstats.ini](images/win-01-appdata-save.png)

*`%APPDATA%\ITGmania\Save\itgstats.ini`*

> **Avoid a hidden `.txt` extension.** In File Explorer, turn on
> **View -> Show -> File name extensions** so you can confirm the file is `itgstats.ini`
> and not `itgstats.ini.txt`. If Notepad added `.txt`, rename it.

### 3. Allow the connection

Edit `%APPDATA%\ITGmania\Save\Preferences.ini` **while ITGmania is closed** (these settings
are read only at startup). Find the two keys and make sure:

- `HttpEnabled=1`
- `HttpAllowHosts` includes the stats server host. It's a **comma-separated** list - keep
  the existing entries and append the host from your ini's `Url` line
  (`extension.smrequests.com`, or `*.smrequests.com`).

```ini
HttpEnabled=1
HttpAllowHosts=*.groovestats.com,*.itgmania.com,*.smrequests.com
```

![Preferences.ini open in a text editor showing HttpAllowHosts](images/win-03-preferences-httpallowhosts.png)

*Add the host to `HttpAllowHosts` (keep existing entries).*

Skip to [Verify and go live](Verify-and-Go-Live).

---

## Portable install

A portable ITGmania has a **`Portable.ini`** file in its program folder (next to
`Program\`), and it keeps `Save\`, `Logs\`, etc. **inside the ITGmania folder**.

Use `<ITGmania>` below to mean that program folder (the one that contains `Program\`,
`Songs\`, `Themes\`).

### 1. Drop in the module

Copy **`ITGStats.lua`** into `<ITGmania>\Themes\Simply Love\Modules\` (create the `Modules`
folder if it isn't there).

### 2. Save your key file

Create **`itgstats.ini`** in `<ITGmania>\Save\` and paste your copied config into it. (Turn
on file-name extensions so it isn't saved as `itgstats.ini.txt`.)

### 3. Allow the connection

Edit `<ITGmania>\Save\Preferences.ini` **while the game is closed**, exactly as in the full
install above: `HttpEnabled=1` and add the stats host to `HttpAllowHosts`.

> **Making an install portable:** if you *want* a portable layout, create an empty file named
> `Portable.ini` in `<ITGmania>\` (the folder that contains `Program\`). On next launch,
> ITGmania reads and writes `Save\` inside the ITGmania folder instead of `%APPDATA%`.

![Portable.ini in the ITGmania program folder](images/win-04-portable-ini.png)

*`Portable.ini` sits in the ITGmania root, next to `Program\`.*

---

**Next:** [Verify and go live](Verify-and-Go-Live). Full option list:
[Configuration reference](Configuration-Reference).
