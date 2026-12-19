# Step 2 (macOS) - Install the game module

Before you start, make sure you've finished [Twitch extension setup](Twitch-Extension-Setup)
and have the `itgstats.ini` text on your clipboard (or somewhere you can paste it).

On macOS, ITGmania ships as an **app bundle** (`ITGmania.app`), and your writable data lives
in your Library folder. The recommended approach keeps everything in your Library so you
never have to modify the app bundle itself.

- **[Full install](#full-install-recommended)** - the normal `.app`; data lives in
  `~/Library/Application Support/ITGmania`.
- **[Portable install](#portable-install)** - uncommon on macOS; see the note.

---

## Where things live on macOS

| | Path |
|---|---|
| ITGmania app | `/Applications/ITGmania.app` (or wherever you keep it) |
| Bundled Simply Love theme | `ITGmania.app/Contents/Resources/Themes/Simply Love/` (read-only - don't edit here) |
| `Save/` folder | `~/Library/Application Support/ITGmania/Save/` |
| `Preferences.ini` | `~/Library/Application Support/ITGmania/Save/Preferences.ini` |
| Module goes in (user-data theme layer) | `~/Library/Application Support/ITGmania/Themes/Simply Love/Modules/` |

> **`~/Library` is hidden in Finder.** To open any of these paths, use **Go -> Go to
> Folder...** (Shift+Cmd+G), paste the path, and press Enter. You can also hold **Option**
> while clicking the Finder **Go** menu to reveal the Library entry.

> **Digital Dance theme?** Wherever this page says `Themes/Simply Love/Modules/`, use
> `Themes/Digital Dance/Modules/` instead, and drop in **`ITGStats-DD.lua`** (not
> `ITGStats.lua`). The key file and `Preferences.ini` steps are unchanged. See
> [Install the game module](Module-Installation#digital-dance-theme).

---

## Full install (recommended)

ITGmania merges a **user-data theme folder** on top of the theme bundled in the app, so you
can add the module in your Library without touching `ITGmania.app`.

### 1. Drop in the module

1. Open **Go -> Go to Folder...**, paste
   `~/Library/Application Support/ITGmania/Themes/Simply Love/Modules`, and press Enter.
   - If that folder doesn't exist yet, go to
     `~/Library/Application Support/ITGmania/` and create the folders
     `Themes/Simply Love/Modules` (names must match exactly, including the space in
     "Simply Love").
2. Copy the downloaded **`ITGStats.lua`** into that `Modules` folder.

![Finder at ~/Library/Application Support/ITGmania/Themes/Simply Love/Modules with ITGStats.lua](images/mac-02-themes-modules.png)

*`~/Library/Application Support/ITGmania/Themes/Simply Love/Modules/ITGStats.lua`*

> Advanced users *can* place the module inside the bundle at
> `ITGmania.app/Contents/Resources/Themes/Simply Love/Modules/` (right-click the app ->
> **Show Package Contents**), but the Library location above survives app updates and never
> triggers Gatekeeper re-signing warnings. Prefer the Library location.

### 2. Save your key file

1. Open **Go -> Go to Folder...**, paste
   `~/Library/Application Support/ITGmania/Save`, and press Enter.
2. Create a plain-text file named exactly **`itgstats.ini`** and paste your copied config
   into it. Save it.

![Finder at ~/Library/Application Support/ITGmania/Save showing itgstats.ini](images/mac-01-appsupport-save.png)

*`~/Library/Application Support/ITGmania/Save/itgstats.ini`*

> **Use a plain-text editor.** TextEdit defaults to Rich Text (`.rtf`). Either use
> **Format -> Make Plain Text** first, or use an editor like VS Code / BBEdit, and confirm
> the file is named `itgstats.ini` with no extra extension.

### 3. Allow the connection

Edit `~/Library/Application Support/ITGmania/Save/Preferences.ini` **while ITGmania is
closed** (settings are read only at startup):

- `HttpEnabled=1`
- add the stats host to the comma-separated `HttpAllowHosts` (keep existing entries):

```ini
HttpEnabled=1
HttpAllowHosts=*.groovestats.com,*.itgmania.com,*.smrequests.com
```

![Preferences.ini open showing HttpAllowHosts on macOS](images/mac-03-preferences.png)

*Add `extension.smrequests.com` to `HttpAllowHosts`.*

Skip to [Verify and go live](Verify-and-Go-Live).

---

## Portable install

Portable mode is uncommon on macOS because data normally lives inside the app bundle in that
setup, which app updates overwrite. If you deliberately run portable (a `Portable.ini` in the
app's `Contents/Resources/` folder), then:

- `Save/` is `ITGmania.app/Contents/Resources/Save/`
- the module goes in `ITGmania.app/Contents/Resources/Themes/Simply Love/Modules/`
- edit `Preferences.ini` in that same `Save/` folder

Reach these via right-click **ITGmania.app -> Show Package Contents ->
Contents -> Resources**. Unless you have a specific reason, the
[full install](#full-install-recommended) layout above is recommended on macOS.

---

**Next:** [Verify and go live](Verify-and-Go-Live). Full option list:
[Configuration reference](Configuration-Reference).
