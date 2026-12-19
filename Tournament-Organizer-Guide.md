# Tournament organizer guide

Run a multi-machine event with ITG Stats: every cabinet's plays merge into one live
leaderboard, a **Tournament** tab on each streaming channel's overlay, and a public
results page that stays up for 60 days after the event.

This page is for the **organizer** (the person running the event). Streamers whose
cabinet joins an event only need [step 3](#step-3---configure-each-cabinet) and
[step 4](#step-4---set-up-the-game-on-each-cabinet).

> **Already streaming with ITG Stats?** A tournament adds to your normal setup - your
> channel overlay keeps working exactly as before. If ITG Stats is new to you, set up one
> cabinet first with the normal [setup steps](Home#quick-start-about-5-minutes), then
> come back here.

---

## How it works

```
  Cabinet A (ApiKey for channel 1 + TournamentKey) --\
  Cabinet B (ApiKey for channel 2 + TournamentKey) ----> Stats server --> Tournament tab on
  Cabinet C (ApiKey for channel 3 + TournamentKey) --/   (one event)      channels 1-3 + the
                                                                          public results page
```

- **One tournament key** (`itgt_...`) identifies the event. Every cabinet at the event
  puts the same key in its `itgstats.ini`.
- **Every cabinet still needs its own channel key** (`ApiKey=itgs_...`), from the
  Configure page of the Twitch channel it streams to. The tournament key does not replace
  it. See [Cabinets without a stream](#cabinets-without-a-stream) if you have more
  cabinets than streams.
- Scores are grouped by **player profile name**, so every player should play on an
  ITGmania profile and every cabinet must have `ShareProfileNames=1`.
- A cabinet with two players (P1 and P2 on the same song) is a **head-to-head match**.
  The winner is decided by the scoring you pick when you request the key - **EX score**
  (default) or **ITG score**.

---

## Before the event - checklist

| | What | Why |
|---|---|---|
| 1 | Every cabinet runs ITGmania >= 1.2.0 with Simply Love >= 5.8.1 and the [ITG Stats module](Module-Installation) **0.2.0 or newer** | The module is what sends the scores; tournament mode arrived in module 0.2.0. |
| 2 | One Twitch channel per cabinet (see [below](#cabinets-without-a-stream)) | The server keeps one game connection per channel. |
| 3 | A tournament key, requested **at least a few days ahead** and **approved** | Every request is approved by a human ([step 1](#step-1---request-a-tournament-key)). |
| 4 | Each cabinet's `itgstats.ini` has `ApiKey`, `TournamentKey`, `ShareProfileNames=1`, and a `MachineId` | [Steps 2-3](#step-2---plan-cabinets-and-streams). |
| 5 | Every player has an ITGmania profile (USB or local) with the **same name on every cabinet** | Plays without a profile show as "Guest" and can't join the leaderboard ([step 4](#step-4---set-up-the-game-on-each-cabinet)). |
| 6 | Simply Love set up for the event: ITG or FA+ mode, Tournament Mode on, Event Mode on | [Step 4](#step-4---set-up-the-game-on-each-cabinet). |
| 7 | One test song on each cabinet before doors open | [Step 5](#step-5---check-every-cabinet-before-doors-open) confirms it is attached. |

---

## Step 1 - Request a tournament key

Open the request page: **<https://extension.smrequests.com/tournament-request.html>**

![The tournament key request form](images/tournament-01-request-form.png)

| Field | What to enter |
|---|---|
| **Tournament name** | Shown on the overlay tab and the public pages (up to 80 characters). |
| **Start date / End date** | The event days (UTC). Plays only count between them ([which plays count](#step-5---check-every-cabinet-before-doors-open)). An event can span up to 31 days and start up to a year ahead. |
| **Scoring** | **EX score** (default) or **ITG score**. This decides who wins each head-to-head match and the leaderboard order - see [Scoring](#scoring). It can't be changed after the request, so pick the one your ruleset uses. |
| **Contact method / Contact** | An email address or Discord handle so the operator can reach you about the request. It is never shown publicly and is deleted with the event's data. |

Press **Request key**. Your key appears **once**:

![The one-time tournament key](images/tournament-02-request-key.png)

- **Copy it now and keep it somewhere safe.** It can't be shown again. If you lose it,
  request a new one.
- The key starts **pending**. A human reviews every request, and the key becomes active
  once approved - you don't need to do anything else. Cabinets that already have the key
  attach automatically on their next connect.
- A request that isn't decided within 14 days (or by the end date) expires.
- Need more than **8 cabinets**? Say so in the contact you leave, or contact the
  operator - 8 is the default per-event limit.

### Waiting for approval

You can set up every cabinet (steps 2-4) while the key is pending. There are two ways to
tell when it has been approved:

- **The Configure page's Status card** on any cabinet's Twitch account. While the key is
  pending, a cabinet that has connected with it shows:

  ![Status card while the tournament key is still pending](images/tournament-12-config-pending.png)

  After approval, the cabinet's next connect (restart ITGmania, or just wait for it to
  reconnect) changes that line to the event's name and *attached* - see
  [step 5](#step-5---check-every-cabinet-before-doors-open).
- **The public tournaments list**, <https://extension.smrequests.com/tournaments.html>.
  An event appears there only once it is approved (pending and denied requests are never
  listed):

  ![The public tournaments list with the approved event](images/tournament-11-public-list.png)

  Its entry links to the event's results page - the link to share with players and
  viewers.

Nothing arrives by email or Discord when the key is approved; check one of the two places
above. If the event is close and the key is still pending, use the contact you left in
the request to reach the operator.

---

## Step 2 - Plan cabinets and streams

The stats server keeps **one live game connection per Twitch channel**, and the newest
connection wins. If two cabinets use the same channel key, the second one to connect
takes over and the first is disconnected. Depending on the network, the first cabinet
either stops sending right away or the two swap back and forth for a while, until one
gives up and stays silent until ITGmania is restarted. Plays from the silent cabinet are
lost, and the mistake is easy to miss. **Never copy one cabinet's `itgstats.ini` to another
cabinet.**

### Every cabinet has its own stream

Nothing special to do - each cabinet uses the key from its own channel's Configure page
(step 3).

### Cabinets without a stream

A cabinet that isn't streamed still needs its own channel key. The workaround today:

1. Use a **separate Twitch account** for each cabinet that has no stream - an organizer
   alt account, or a volunteer's account. The account never needs to go live.
2. On that account, [install the ITG Stats extension](Twitch-Extension-Setup) (as a panel
   is fine) and open its **Configure** page.
3. Configure the cabinet exactly as in step 3 below, with that account's key.

That cabinet's plays still count everywhere: on the leaderboard, in **Current matches**
on every member stream's Tournament tab, and on the public results page. Only the
cabinet's own (unwatched) channel overlay goes unused.

> A dedicated **scoring-only cabinet key** that needs no Twitch account is planned for
> v0.3.0: the organizer will create one key per unstreamed cabinet from an organizer
> page. Until it ships, use the workaround above.

### Moving a cabinet between streams

A cabinet can switch to a different channel between days (for example, day 2 is
streamed from another channel): give it that channel's `itgstats.ini` and keep the same
`MachineId`. The old channel stops showing the Tournament tab when the cabinet leaves it.

---

## Step 3 - Configure each cabinet

Do this for **every** cabinet, on the Twitch account that cabinet will stream to (or
the account from [Cabinets without a stream](#cabinets-without-a-stream)).

1. Open the extension's **Configure** page: Twitch Creator Dashboard ->
   **Extensions** -> **My Extensions** -> ITG Stats -> **Configure**
   ([details](Twitch-Extension-Setup)).
2. If the account has no key yet, press **Generate key**. (If it already has a working
   cabinet, keep its current ini file and just add the `TournamentKey=` line by hand -
   **Regenerate** would disconnect that cabinet until its ini is updated.)
3. Paste the tournament key into the **Tournament mode** card:

   ![The Tournament mode card with a key pasted](images/tournament-03-config-card.png)

4. The generated `itgstats.ini` updates right away - it gains `TournamentKey=` and
   switches on `ShareProfileNames=1`. Press **Copy itgstats.ini**:

   ![The generated itgstats.ini with the tournament key](images/tournament-04-config-ini.png)

5. On the cabinet, save the text as `Save/itgstats.ini`
   ([where is that?](Configuration-Reference#where-each-file-goes)) and add a
   **`MachineId=`** line with a short, unique name for the cabinet:

   ```ini
   [ITGStats]
   # this channel's key - different on every cabinet
   ApiKey=itgs_...
   Url=wss://extension.smrequests.com/ingest
   SendProgress=1
   # required for tournaments
   ShareProfileNames=1
   # the same on every cabinet
   TournamentKey=itgt_...
   # unique per cabinet
   MachineId=LEFT-CAB
   ```

   Keep comments on their own `#` lines - text after a value on the same line becomes
   part of the value.

   `MachineId` keeps a cabinet recognized when it moves between streams, and the
   broadcaster's config page shows it. Viewers never see it - they see cabinets as
   "Machine 1", "Machine 2", in the order they first joined the event.
6. Make sure the cabinet's `Save/Preferences.ini` allows the stats server
   (`HttpAllowHosts`, see [Configuration reference](Configuration-Reference)), then
   restart ITGmania.

`SendProgress=1` (the default) is what makes **live scores** appear under Current
matches while a song is being played. With `SendProgress=0` a match shows up only when
it ends.

---

## Step 4 - Set up the game on each cabinet

The ini file connects the cabinet; these game settings make sure every play is scored
the way the event expects. Most of them are in the **operator menu**: press
**Scroll Lock** on the cabinet's keyboard (or the cabinet's service/operator button) on
any menu screen.

### Module version

Tournament mode needs the ITG Stats module **0.2.0 or newer**
(`Themes/Simply Love/Modules/ITGStats.lua`). An older module ignores the
`TournamentKey=` line, and its plays reach only its own channel. If you're not sure,
reinstall the current file from [Module installation](Module-Installation).

### Player profiles

The leaderboard groups plays by **profile display name**, so every player needs a profile
that has the same name on every cabinet. A play with no profile is "Guest" and never
counts toward the leaderboard.

- **Local profiles** (stored on the cabinet): operator menu -> **Manage Local Profiles**
  (Simply Love notes *"You'll need a keyboard to use this screen"*). Create one profile
  per player and name it exactly as the player should appear: `Ann` and `ann` are two
  different players. Create the same names on every cabinet.
- **USB profiles** (players bring their own stick): set up under operator menu ->
  **USB Profile Options**. A USB profile carries its name from cabinet to cabinet, so
  there's nothing to keep in step.
- Before each set, both players **join and pick their profile** on the profile select
  screen. A player who skips it plays as Guest.

### Game mode: ITG or FA+, never Casual

On Simply Love's **Select Mode** screen, players choose **ITG** or **FA+**. Avoid
**Casual**: it records no EX score, so under EX scoring every match involving a Casual
player is a tie (see [Scoring](#scoring)). Set the cursor's starting position under
operator menu -> **Simply Love Options** -> **Default Game Mode** (it only pre-selects;
players can still move to Casual, so brief them).

### Simply Love's Tournament Mode (recommended)

Simply Love has its own **Tournament Mode** - a theme setting, separate from ITG Stats,
that keeps the cabinet's display consistent for competitive play. Under operator menu ->
**Tournament Mode Options**:

| Setting | Set it to | Why |
|---|---|---|
| **Enable Tournament Mode** | Yes | Turns the options below on. |
| **Scoring System** | the **same scoring as your event** (EX or ITG) | Forces every player's on-screen score to EX or ITG, so players watch the score that decides their match. |
| **Step Stats** | your choice | Always show or always hide the step statistics. |
| **Enforce No Cmod** | your choice | Converts C-mods to M-mods during gameplay. |

ITG Stats decides matches by the scoring chosen when you requested the key, whatever
this setting says - the setting only changes what players see. Keep the two the same.

### Event Mode on

Under operator menu -> **Arcade Options**, keep **Event** (Event Mode) on - ITGmania's
default. With it off, a game allows only a set number of songs (*Songs Per Play*), and a
long song can use up the rest of them, which ends the game in the middle of a set.

### Two players, one song

A **match** is P1 and P2 on the same cabinet playing the same song. Both players join
before song select. A failed song still counts (the score at the fail is the score);
a song that is backed out of, or played on autoplay, counts for neither player. A player
alone on a cabinet still gets a play in the results, but no win or loss. Against a
Guest, the named player still gets the win or loss; the Guest side is never ranked.

### Restart once

After editing `itgstats.ini` or `Preferences.ini`, restart ITGmania: both files are read
only at startup. To see the connection on screen, add `Debug=true` to `itgstats.ini` -
the song wheel then shows **ITGStats: connected** in green
([Verify and go live](Verify-and-Go-Live)).

---

## Step 5 - Check every cabinet before doors open

Play one song on each cabinet (a profile that's playing, not Guest), then check:

- **The Configure page's Status card** (on that cabinet's Twitch account) names the event
  and says *attached*:

  ![Status card: game connected and attached to the tournament](images/tournament-05-config-status.png)

  Anything else - *not approved yet*, *key not recognized*, *machine limit reached* - is
  explained in [Troubleshooting](Troubleshooting#tournament-mode). The cabinet keeps
  streaming to its own channel in every case.
- **On the event days only:** the public results page lists the test play (see
  [Tournament pages](Tournament-Pages)). A test play on an event day stays in the
  results, so use a profile you don't mind showing, such as one named `TEST`. Checking a
  day or more ahead? The Status card is the whole check: plays before the start date are
  never recorded (see below), so the results page stays empty.

**Which plays count.** A play counts when it **finishes while the cabinet is attached
and the event is on**:

- **Not before the cabinet attached.** Plays already finished when the cabinet joins -
  while the key was still waiting for approval, or before `TournamentKey=` was added to
  the ini - stay out of the event, even if they are in the same game session.
- **Not before the start date.** A cabinet can attach early, so you can check it, but
  nothing it plays counts until the start date. The dates are UTC days, so the window
  opens 14 hours early (the start-date morning in the furthest-ahead time zone).
- **Not after the end date.** Plays count until one day after the end date (the same
  slack for time zones behind UTC), when the key retires.
- A song that is **already being played** when the cabinet attaches or the window opens
  counts once it finishes.

So practice is safe before approval and before the start date. On an event day, every
finished play on an attached cabinet counts - practise without a profile if you need to:
Guest plays appear in the match list, but never on the leaderboard.

---

## During the event

- Players **sign in with their profile** before every set. The profile's display name
  is the name on the leaderboard - keep it the same on every cabinet (`Ann` and `ann`
  are two different players).
- Two players on one cabinet playing the same song is one match (see
  [Two players, one song](#two-players-one-song)).
- Viewers of every member stream get the **Tournament** tab: the leaderboard, the
  **Current matches** with live scores, and recent plays. Share the public results
  page link (from <https://extension.smrequests.com/tournaments.html>) anywhere else -
  Discord, the venue screen, socials. See [Tournament pages](Tournament-Pages) for what
  each shows.
- Autoplay plays and songs that were backed out of never count.

---

## Scoring

| | EX scoring (default) | ITG scoring |
|---|---|---|
| A head-to-head match is won by | the higher **EX score** | the higher **ITG score** |
| Equal scores | a tie, even when the other score differs | a tie, even when the other score differs |
| Leaderboard order | most wins, then fewest losses, then best EX play | most wins, then fewest losses, then best ITG play |
| Standings averages / best | by EX score | by ITG score |

Example: both players finish on 100.00% ITG, but only one has 100.00% EX. Under **EX
scoring** that player wins; under **ITG scoring** the match is a tie.

A side with no EX score (Casual mode) makes the match a tie under EX scoring - play
tournaments in ITG or FA+ mode.

---

## After the event

- The key keeps working until **one day after the end date** (so a late-finishing final
  still counts), then retires. Cabinets with the key go back to channel-only streaming;
  you can leave the line in the ini or remove it.
- The **public results** stay up for **60 days** after the end date, then everything -
  scores, chart details, and your contact info - is deleted.
- Running another event? Request a new key; every event has its own.

---

## Related pages

- [Tournament pages](Tournament-Pages) - what viewers and the public results page show.
- [Configuration reference](Configuration-Reference#tournament-mode) - every ini option.
- [Troubleshooting](Troubleshooting#tournament-mode) - attach problems.
