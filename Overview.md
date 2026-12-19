# Overview

ITG Stats is a Twitch extension - a **video overlay**, or a **panel** under the stream,
and on the **Twitch mobile apps** - that shows your live ITGmania session stats to viewers, paired with a drop-in Simply Love module that streams the data from your
game. (The Digital Dance theme is supported too, with its own module file - see
[below](#digital-dance-theme-support-needs-more-testing).)

- **Ready to install?** Jump to [Twitch extension setup](Twitch-Extension-Setup).
- **Just browsing?** Read on for what viewers see and how your data is handled.

---

## What viewers see

ITG Stats adds a small, unobtrusive **"ITG Stats" pill** in the corner of the stream.
Clicking it opens a panel with everything that happened in the current session - viewers
can browse it at their own pace without interrupting the broadcast. When you aren't in an
active session, the overlay hides itself completely, so it never clutters your layout.

**Session view** - for each active player (P1, P2, or both):

- The list of songs played this session: title, artist, difficulty, meter, and rate mod.
- The score on each song (ITG percent and **EX score** when EX scoring is on), letter
  grade, restart count, and notes hit / total.
- Live "playing" status on the song in progress, updating as you play.
- Session totals: songs played, average score, steps hit ("Completed / Total" - Total also
  counts steps from attempts you restarted mid-song), and session duration. The average
  skips 0.00 bail-outs and autoplay watches.
- Songs watched under **autoplay** are dimmed and tagged "AUTO".
- A **100% score gets a gold shining outline** (a "quad"), a **100% EX score a purple one**
  (a "quint").
- **Courses and marathons** render as a group: a header with the course name, progress
  ("2/4"), and the running course total, each song listed underneath with its own score.

**Per-song detail** - viewers click any completed song to see the full
Simply-Love-style evaluation, reproduced faithfully:

- **Judgment totals** with the FA+ split (blue Fantastic and white Fantastic shown
  separately), then Excellent / Great / Decent / Way Off / Miss, in Simply Love's colors.
- **Timing stats** exactly as SL's evaluation header reports them: mean absolute error,
  mean (signed) error, standard deviation, and max error.
- **Offset histogram** - the per-tap timing distribution, binned to 1 ms like SL.
- **Density / scatter / life** graph - chart NPS per measure with the judgment scatter and
  your life-meter line overlaid (including the fail point if you died).
- **Per-arrow judgment breakdown** - per-column judgments, early-hit markers, and
  misses-because-held, mirroring SL's per-column pane.
- The **stream breakdown** and the **modifiers** you used.

On **very long songs** - marathons and full-length charts, the longest of which run several
hours with hundreds of thousands of note timings - only the **scatter's hit dots** are
sampled, because one dot per note is far too many to send in full. Everything else stays
exact: the histogram and the timing stats (mean, median, standard deviation, worst hit) are
counted over every single hit, and the density graph averages each group of measures rather
than skipping any, so a repeating burst pattern still reads as one. Every **miss** is always
shown, so the red miss markers keep matching the miss count next to them. The scatter just
shows the same spread at slightly lower dot density. Ordinary-length songs are unaffected -
every point is sent.

**Multiple profiles** - if you enable profile names (see the
[Configuration reference](Configuration-Reference)), each profile that submits scores gets
its own tab. The overlay automatically follows the viewer's Twitch **light/dark theme**.

**Tournament tab** - when your machine is part of a multi-machine event (see the
[Tournament organizer guide](Tournament-Organizer-Guide)), viewers get an extra
"Tournament" tab: the event's name and dates, a leaderboard of head-to-head wins, the
**current matches** on every cabinet with live scores, and the latest plays from every
machine combined, grouped by player name. Full results, standings and per-match charts
also live on public pages for ~60 days after the event (see
[Tournament pages](Tournament-Pages)).

**Panel and mobile** - besides the video overlay, the extension can be activated as a
**panel** under the stream (always open, no click needed; it shows "Waiting for a
session..." between sessions), and it works in the **Twitch mobile apps** with a
touch-friendly layout. Both show the same tabs, songs, per-song breakdowns and
Tournament tab as the overlay. Setup and screenshots:
[Panel instead of an overlay](Twitch-Extension-Setup#panel-instead-of-an-overlay) and
[Twitch mobile apps](Twitch-Extension-Setup#twitch-mobile-apps).

<img src="images/panel-02-session.png" alt="The ITG Stats panel during a session" width="318"> <img src="images/mobile-01-session.png" alt="ITG Stats in the Twitch mobile app layout" width="300">

---

## What the game module does

`ITGStats.lua` is a single, self-contained Simply Love **module** - the same kind of file
Simply Love itself uses. It runs inside ITGmania while you play and:

- Watches your gameplay and evaluation screens and collects per-song and per-session stats
  for P1/P2.
- Streams them as JSON over a secure outbound WebSocket (`wss://`) using ITGmania's
  built-in `NETWORK` WebSocket API. There is no separate program to install or keep running.
- Reconnects automatically with backoff if the connection drops, and goes quietly dormant
  (rather than spamming reconnects) if something is misconfigured, with a one-line message
  telling you what to fix.

Nothing secret is stored in the module file itself - your channel's key lives only in a
small `itgstats.ini` you generate from the extension's config page.

### Digital Dance theme support (needs more testing)

Players on the **Digital Dance** theme (1.1.5 or later) use a separate build of the module,
**`ITGStats-DD.lua`**, installed in `Themes/Digital Dance/Modules/` instead of
`ITGStats.lua` - see [Digital Dance theme](Module-Installation#digital-dance-theme).

Digital Dance support is new and **needs more testing**. It has passed our automated tests
and early in-game testing, but it hasn't had the wide real-world use the Simply Love module
has. If something looks wrong on stream while you play Digital Dance (judgments,
scores, courses, or the on-wheel indicator), please report it on
[GitHub issues](https://github.com/xancara/ITGStats/issues) and mention that you're on
Digital Dance.

---

## Privacy and data handling

- **What is sent:** only **gameplay statistics from your own ITGmania session** - song
  titles/artists you select, difficulties, scores, judgments, timing offsets, and chart
  metadata. That's it.
- **Viewers:** the extension is **read-only** for viewers. It collects **nothing** from
  them - no identity, no chat, no input - and requests no special Twitch identity
  permissions.
- **Profile names:** profile display names are **not** sent unless you explicitly set
  `ShareProfileNames=1`. With it off, players are shown only as "P1" / "P2".
- **Direction of data:** your PC makes a single **outbound** secure WebSocket connection to
  the stats server. Nothing connects *into* your machine.
- **Key security:** your channel's API key is shown once, stored only as a salted hash on
  the server, and can be regenerated at any time from the config page (which immediately
  invalidates the old one).
- **Not recorded:** demo/attract play and Simply Love's routine mode (two players sharing
  one chart) are intentionally ignored. Casual game mode sends scores only (Simply Love
  doesn't track timing detail there). Courses/marathons **are** recorded per song - but
  without the per-song detail view (the game only keeps that data for the course as a
  whole).
- **Tournament mode is opt-in:** entering a `TournamentKey` publishes your machine's plays
  to the event's combined feed and public results pages for ~60 days after the event,
  grouped by player profile name (`ShareProfileNames=1` required). Only what the overlay
  already shows is published.

---

## Requirements

| Requirement | Minimum | Notes |
|---|---|---|
| ITGmania | 1.2.0 | Built-in WebSocket support was added in 1.2.0. |
| Simply Love | 5.8.1 | The `itgmania-release` line. ArrowCloud/Zmod >= 5.8.1 also works. |
| *or* Digital Dance | 1.1.5 | Uses its own module file, `ITGStats-DD.lua`. **Needs more testing** - see [Digital Dance theme support](#digital-dance-theme-support-needs-more-testing). |
| Game mode | ITG or FA+ | Courses/marathons are recorded per song. Casual mode sends scores only (and no course play); demo/attract and routine mode are ignored. |
| Network | Outbound 443 | No inbound ports or port forwarding. |

Next: [Twitch extension setup](Twitch-Extension-Setup).
