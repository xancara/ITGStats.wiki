# Step 1 - Twitch extension setup

You'll do this once, in a web browser. It has two parts:

- **A. Install and activate** the ITG Stats extension on your channel.
- **B. Generate your key** and copy the `itgstats.ini` you'll need for the game module.

When you're done here, continue to the module install for your OS:
[Windows](Module-Installation-Windows) - [macOS](Module-Installation-macOS) -
[Linux](Module-Installation-Linux).

---

## A. Install and activate the extension

### 1. Open your Extensions page

Go to the **Creator Dashboard** (<https://dashboard.twitch.tv>). In the left sidebar,
expand **Extensions** and open the **Extensions** page.

![Creator Dashboard with the Extensions section open in the left sidebar](images/twitch-01-dashboard-extensions.png)

*Creator Dashboard -> Extensions.*

### 2. Find ITG Stats

Open the **Discovery** (browse) tab and search for **ITG Stats**.

![Extensions Discovery tab with "ITG Stats" typed into the search box](images/twitch-02-discovery-search.png)

*Extensions -> Discovery -> search "ITG Stats".*

### 3. Install it

Open the ITG Stats extension and click **Install**.

![ITG Stats extension detail page with the Install button highlighted](images/twitch-03-install.png)

*Click Install on the ITG Stats extension.*

### 4. Activate it as a video overlay

Go to the **My Extensions** tab. Find ITG Stats, click **Activate**, and choose
**Set as Overlay 1** (ITG Stats is a video-overlay extension).

![My Extensions tab, ITG Stats card, Activate dropdown showing "Set as Overlay 1"](images/twitch-04-my-extensions-activate.png)

*My Extensions -> Activate -> Set as Overlay 1.*

> **Tip:** If a slot is already taken by another overlay, pick a free Overlay slot. Only one
> video overlay can occupy a given slot at a time.

### 5. (Optional) Position the pill (Coming Soon™)

Use the extension's **Configure -> Set Position** (or the live "Set Position" control) to
place the "ITG Stats" pill where you want it on your layout. The pill stays out of the way
of the player's channel info, LIVE badge, and control menus.

---

## B. Generate your key and copy the config

### 6. Open the config page

Still under **My Extensions** (or from the extension's gear/settings), open ITG Stats'
**Configure** page.

![Locating the Configure option on the ITG Stats extension](images/twitch-05-config-open.png)

*Open the ITG Stats Configure page.*

When the page loads it authorizes automatically. The **Status** card shows your current
state - the first time, it reads "No key yet - generate one below."

![ITG Stats config page: Status card and the "Generate key" button](images/twitch-06-config-generate-key.png)

*The config page before a key exists.*

### 7. Generate the key

Click **Generate key**. The page then shows, on this page only:

- **Your key** (shown **exactly once** - `itgs_...`).
- A pre-filled **`itgstats.ini`** in a text box, already containing your key and the stats
  server URL.
- A **Copy itgstats.ini** button.

![Config page after generating: the one-time key, the pre-filled itgstats.ini text box, and the Copy button](images/twitch-07-config-key-ini.png)

*After Generate key: copy the pre-filled itgstats.ini.*

Click **Copy itgstats.ini**. You'll paste this into a file on your gaming PC in the next
step.

> **Why copy instead of download?** Twitch runs extension pages in a sandboxed iframe that
> blocks file downloads, so the config uses copy-to-clipboard on purpose. If the copy button
> ever says it's blocked, click inside the text box (it selects all) and press **Ctrl+C** /
> **Cmd+C**.

> **Keep this page handy.** The key is shown only once. If you lose it, come back here - the
> button now reads **Regenerate key**. Regenerating issues a new key and **immediately
> invalidates the old one** (and disconnects a game that's currently connected).

### 8. Note the server host

The `itgstats.ini` includes a line like:

```ini
Url=wss://extension.smrequests.com/ingest
```

The host part - `extension.smrequests.com` - is the one you'll allow in ITGmania's network
preferences later. Keep it in mind; the module install page walks you through it.

---

## What "live" looks like here

Once the game module is installed and running (steps 2-3), come back to this config page and
the **Status** card flips to **"Game connected - live now"**. That's the quickest way to
confirm the whole chain works end to end.

![Config page Status card reading "Game connected - live now"](images/twitch-08-config-live-status.png)

*The Status card once ITGmania has connected.*

---

**Next:** install the game module for your operating system -
[Windows](Module-Installation-Windows) - [macOS](Module-Installation-macOS) -
[Linux](Module-Installation-Linux).
