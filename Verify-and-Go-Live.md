# Step 3 - Verify and go live

You've installed the extension, dropped in the module, saved `itgstats.ini`, and allowed the
host in `Preferences.ini`. Time to confirm it all works.

---

## The quick check (no game UI needed)

By default the module runs **silently** - there's no on-screen UI when things are working,
so nothing clutters your stream.

The fastest way to confirm the whole chain is the **Twitch config page**:

1. Launch ITGmania with the Simply Love theme and reach the song-select screen.
2. Open the ITG Stats [config page](Twitch-Extension-Setup) in a browser.
3. The **Status** card should flip to **"Game connected - live now."**

![Config page Status card reading "Game connected - live now"](images/twitch-08-config-live-status.png)

*Status on the config page once ITGmania has connected.*

If it does, you're done - go play. Within a couple of seconds of each song, your viewers'
overlay updates.

---

## In-game verification (the Debug indicator)

If you'd rather confirm from inside the game, or you're diagnosing a problem, turn on the
**song-wheel status indicator**:

1. Add this line to `Save/itgstats.ini`:

   ```ini
   Debug=true
   ```

2. Restart ITGmania.
3. On the **song-select** screen, a small status indicator appears in the **top-left**:

   | Indicator | Meaning |
   |---|---|
   | green - **ITGStats: connected** | You're good to go. |
   | yellow - **ITGStats: connecting...** | Still trying (server/network not reachable yet, or retrying with backoff). |
   | red - **ITGStats: off** | Dormant. A startup message and `Logs/log.txt` say why (bad key, blocked host, etc.). |

![Song-select screen with the green "ITGStats: connected" indicator in the top-left](images/verify-01-debug-indicator.png)

*The Debug indicator, top-left of the song wheel. It shows on the **course wheel** too, so
you can confirm the connection before starting a course or marathon.*

4. Once you've confirmed it works, **remove the `Debug=true` line** (or set it to `false`) to
   keep the screen clean on stream. The config page never writes this line - it's yours to add
   only while troubleshooting.

---

## Go live

1. Start your stream as usual.
2. Play. The "ITG Stats" pill appears on the overlay while you have an active session; each
   song's score, grade, and full evaluation detail show up for viewers within ~2 seconds of
   the event. **Courses and marathons** appear as a group - a course header with the running
   total, each song listed under it - and the header opens a breakdown for the whole run.
3. When you stop playing / leave to the title menu, the session ends and the overlay hides
   itself. (In **non-event mode** a long song eats more than one stage, so the game can go to
   its "game over" screen right after a marathon; the session ends there and a fresh one
   starts at the next wheel. That is the game's stage budget, not a dropped connection.)

![The ITG Stats pill and session panel on a live stream](images/twitch-09-overlay-live.png)

*The overlay as viewers see it during a session.*

Activated as a **panel**? Look under the stream instead: the panel shows the same list,
always open, and reads "Waiting for a session..." until you play. To see the **mobile**
layout, open your channel in the Twitch app on a phone. Screenshots of both are on
[Twitch extension setup](Twitch-Extension-Setup#panel-instead-of-an-overlay).

That's it - once configured, it just works every time you stream. Your key persists; you only
revisit the config page if you want to rotate it.

---

## If something's off

- Indicator stuck on **yellow**, or the config page never says "live"? See
  [Troubleshooting](Troubleshooting).
- Playing a **tournament**? The config page's Status card names the event once your key
  attaches, and says why if it doesn't (pending approval, wrong key, expired). A tournament
  key never affects your normal streaming either way - see the
  [Tournament organizer guide](Tournament-Organizer-Guide#step-5---check-every-cabinet-before-doors-open).
- Need to change an option? See the [Configuration reference](Configuration-Reference).
