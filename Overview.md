# Overview

ITG Stats is a Twitch **video-overlay** extension that shows your live ITGmania session
stats to viewers, paired with a drop-in Simply Love module that streams the data from your
game.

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
- Session totals: songs played, average score, total notes hit, and session duration.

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

**Multiple profiles** - if you enable profile names (see the
[Configuration reference](Configuration-Reference)), each profile that submits scores gets
its own tab. The overlay automatically follows the viewer's Twitch **light/dark theme**.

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
- **Not recorded:** course mode and demo/attract play are intentionally ignored. Casual
  game mode sends scores only (Simply Love doesn't track timing detail there).

---

## Requirements

| Requirement | Minimum | Notes |
|---|---|---|
| ITGmania | 1.2.0 | Built-in WebSocket support was added in 1.2.0. |
| Simply Love | 5.8.1 | The `itgmania-release` line. ArrowCloud/Zmod >= 5.8.1 also works. |
| Game mode | ITG or FA+ | Casual mode sends scores only; course/demo are ignored. |
| Network | Outbound 443 | No inbound ports or port forwarding. |

Next: [Twitch extension setup](Twitch-Extension-Setup).
