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

### 4. Activate it as a video overlay (or a panel)

Go to the **My Extensions** tab. Find ITG Stats, click **Activate**, and choose
**Set as Overlay 1** - the recommended mode, with the "ITG Stats" pill over the video.

![My Extensions tab, ITG Stats card, Activate dropdown showing "Set as Overlay 1"](images/twitch-04-my-extensions-activate.png)

*My Extensions -> Activate -> Set as Overlay 1.*

> **Tip:** If a slot is already taken by another overlay, pick a free Overlay slot. Only one
> video overlay can occupy a given slot at a time.

#### Panel instead of an overlay

From the same **Activate** dropdown you can pick a **Panel** slot instead. ITG Stats then
sits in a box in the panels under your stream rather than over the video:

- The session list is **always open** - no pill, no click. Viewers scroll it inside the
  box, and click any finished song for its full breakdown (**Back** returns to the list).
- With several profiles (or a tournament), a drop-down at the top switches between them.
- When no game session is running, the panel shows **"Waiting for a session..."**
  instead of disappearing, so the box never collapses on your page.

<img src="images/panel-02-session.png" alt="The ITG Stats panel: the profile picker, session totals, a song in progress and three finished songs" width="318"> <img src="images/panel-01-waiting.png" alt="The ITG Stats panel before a session: Waiting for a session" width="318">

*The panel during a session (left) and with no session running (right).*

A panel is a good choice if your stream layout already fills the corners, or if you want
the stats readable without a click. Everything else on this page works the same.

#### Twitch mobile apps

Viewers on the **Twitch mobile apps** (iOS and Android) get a phone layout automatically,
whether you activated ITG Stats as an overlay or a panel - there is nothing to set up.
It uses the same tabs, song list and per-song breakdown as the other views, with larger
text and touch targets, and it fills the space Twitch gives it and scrolls.

<img src="images/mobile-01-session.png" alt="ITG Stats in the Twitch mobile app layout: session list" width="300"> <img src="images/mobile-02-detail.png" alt="ITG Stats in the Twitch mobile app layout: a song's breakdown" width="300">

*The mobile layout: the session (left) and a song's breakdown (right).*

### 5. (Optional) Position the pill

Overlay only (a panel has no pill). On the extension's **Configure** page, use the
**Overlay position** picker to choose which
corner the "ITG Stats" pill sits in - top-left, top-right, bottom-left, or bottom-right. A
small preview shows the chosen corner, and the overlay updates right away. Every corner
stays out of the way of the player's channel info, LIVE badge, and control menus.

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

## C. (Optional) Tournament mode

Running or joining a **multi-machine event**? The Configure page has a **Tournament mode**
card:

1. Get a tournament key from the event organizer - or request one at
   <https://extension.smrequests.com/tournament-request.html> (shown once; a human
   approves every request, so it starts as *pending*).
2. Paste it into the Tournament mode card. The generated `itgstats.ini` above updates
   live: it gains a `TournamentKey=` line and switches `ShareProfileNames=1` - tournament
   scores are grouped by player profile name, so sharing is required (a notice on the
   card reminds you). Copy the updated ini to each machine.
3. The **Status** card then tracks the tournament connection: *"not approved yet"* while
   pending, then the tournament's name and dates once your machine attaches. Viewers get
   a **Tournament** tab automatically; public results live at
   <https://extension.smrequests.com/tournaments.html> for ~60 days after the event.

See the [Tournament organizer guide](Tournament-Organizer-Guide) for the whole event
setup (with screenshots), and the
[Configuration reference](Configuration-Reference#tournament-mode) for the ini details
(including the optional `MachineId=` label).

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
