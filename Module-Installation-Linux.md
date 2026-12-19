# Step 2 (Linux) - Install the game module

Before you start, make sure you've finished [Twitch extension setup](Twitch-Extension-Setup)
and have the `itgstats.ini` text on your clipboard (or somewhere you can paste it).

On Linux, a normal (non-portable) ITGmania keeps your writable data in a hidden dotfolder in
your home directory: `~/.itgmania`. A portable install keeps everything next to the
executable.

- **[Full install](#full-install-recommended)** - data lives in `~/.itgmania`.
- **[Portable install](#portable-install)** - everything lives next to the ITGmania binary
  (a `Portable.ini` is present).

---

## Where things live on Linux

| | Full install | Portable install |
|---|---|---|
| ITGmania program folder | wherever you extracted/installed it (contains the `itgmania` binary, `Themes/`, `Songs/`) | same |
| `Save/` folder | `~/.itgmania/Save/` | `<ITGmania>/Save/` |
| `Preferences.ini` | `~/.itgmania/Save/Preferences.ini` | `<ITGmania>/Save/Preferences.ini` |
| Module goes in | `~/.itgmania/Themes/Simply Love/Modules/` | `<ITGmania>/Themes/Simply Love/Modules/` |

> **`~/.itgmania` is a hidden dotfolder.** In a file manager, press **Ctrl+H** to show hidden
> files, or just use a terminal. All paths below use `~` for your home directory.

> **Digital Dance theme?** Wherever this page says `Themes/Simply Love/Modules/`, use
> `Themes/Digital Dance/Modules/` instead, and drop in **`ITGStats-DD.lua`** (not
> `ITGStats.lua`). The key file and `Preferences.ini` steps are unchanged. See
> [Install the game module](Module-Installation#digital-dance-theme).

---

## Full install (recommended)

ITGmania merges a **user-data theme folder** on top of the theme shipped with the game, so
you can add the module under `~/.itgmania` regardless of where ITGmania itself is installed.

### 1. Drop in the module

```bash
mkdir -p ~/.itgmania/"Themes/Simply Love/Modules"
cp ~/Downloads/ITGStats.lua ~/.itgmania/"Themes/Simply Love/Modules/"
```

(Adjust the source path if your download went elsewhere. The quotes matter - "Simply Love"
contains a space.)

![File manager at ~/.itgmania/Themes/Simply Love/Modules showing ITGStats.lua](images/linux-02-themes-modules.png)

*`~/.itgmania/Themes/Simply Love/Modules/ITGStats.lua`*

### 2. Save your key file

Create `~/.itgmania/Save/itgstats.ini` and paste in the config you copied from the Twitch
config page. For example, with the clipboard tool of your choice, or open the file in your
editor:

```bash
mkdir -p ~/.itgmania/Save
$EDITOR ~/.itgmania/Save/itgstats.ini    # paste, then save
```

![File manager at ~/.itgmania/Save showing itgstats.ini](images/linux-01-itgmania-save.png)

*`~/.itgmania/Save/itgstats.ini`*

### 3. Allow the connection

Edit `~/.itgmania/Save/Preferences.ini` **while ITGmania is closed** (settings are read only
at startup):

- `HttpEnabled=1`
- add the stats host to the comma-separated `HttpAllowHosts` (keep existing entries):

```ini
HttpEnabled=1
HttpAllowHosts=*.groovestats.com,*.itgmania.com,*.smrequests.com
```

![Preferences.ini open showing HttpAllowHosts on Linux](images/linux-03-preferences.png)

*Add `extension.smrequests.com` to `HttpAllowHosts`.*

Skip to [Verify and go live](Verify-and-Go-Live).

---

## Portable install

A portable ITGmania has a **`Portable.ini`** file next to the `itgmania` executable and keeps
`Save/`, `Logs/`, etc. **in that same folder**. Use `<ITGmania>` below for that folder.

### 1. Drop in the module

```bash
mkdir -p "<ITGmania>/Themes/Simply Love/Modules"
cp ~/Downloads/ITGStats.lua "<ITGmania>/Themes/Simply Love/Modules/"
```

### 2. Save your key file

Create `<ITGmania>/Save/itgstats.ini` and paste your copied config into it.

### 3. Allow the connection

Edit `<ITGmania>/Save/Preferences.ini` **while the game is closed**: set `HttpEnabled=1` and
add the stats host to `HttpAllowHosts`, exactly as in the full install above.

> **Making an install portable:** create an empty file named `Portable.ini` next to the
> `itgmania` executable. On next launch, ITGmania reads and writes `Save/` in that folder
> instead of `~/.itgmania`.
>
> ```bash
> touch "<ITGmania>/Portable.ini"
> ```

> **AppImage / Flatpak note:** a plain AppImage or tarball uses `~/.itgmania` as above unless
> you add a `Portable.ini`. If you run a sandboxed build (e.g. Flatpak), the home directory is
> redirected inside the sandbox (something like `~/.var/app/.../.itgmania`); adjust the `~`
> paths accordingly.

---

**Next:** [Verify and go live](Verify-and-Go-Live). Full option list:
[Configuration reference](Configuration-Reference).
