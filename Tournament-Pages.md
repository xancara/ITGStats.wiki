# Tournament pages

Where an event's scores show up, and how to read them. To set up an event, see the
[Tournament organizer guide](Tournament-Organizer-Guide).

| Where | Who sees it | Link |
|---|---|---|
| **Tournament tab** in the ITG Stats overlay / panel / mobile view | Viewers of any stream whose cabinet is attached to the event | On the stream itself |
| **Tournaments list** | Anyone | <https://extension.smrequests.com/tournaments.html> |
| **Results page** for one event | Anyone | `https://extension.smrequests.com/tournament.html?id=<event id>` - open it from the list |

Every view shows players by their **profile name** only. Viewers never see which
cabinet or channel a play came from, apart from the "Machine 1/2/..." numbers on live
matches.

---

## The Tournament tab (on stream)

When a streamer's cabinet joins an event, viewers get a **Tournament** entry in the ITG
Stats tab picker, next to the streamer's own session. It appears and disappears on its
own: it shows while the cabinet is attached to an event that is running.

![The Tournament tab on the overlay](images/tournament-06-overlay-tab.png)

From top to bottom:

- **Event name and dates.**
- **Leaders** - every player's head-to-head record as **wins / matches**, most wins first
  (then fewest losses, then best score). The heading says which score decides matches,
  e.g. *Leaders - EX scoring*. A player who has only played solo (no opponent) shows
  their best score instead.
- **Current matches** - every cabinet with a song in progress, as
  *Player (P1) vs Player (P2)*, with the song, difficulty, and both scores updating live
  (EX is labeled when a player shows EX on their cabinet). A match leaves this list when
  the song ends.
- **Recent plays** - the latest finished plays from every cabinet, grouped by player.

Under the tournament's name, **Full results on extension.smrequests.com ↗** opens that
event's [results page](#results-page) in a new browser tab.

The tab refreshes about every 5 seconds while it is open, and keeps your scroll position
while new plays arrive.

The same tab is in the **panel** under a stream and in the **Twitch mobile apps**, where
the tab picker is a drop-down:

<img src="images/mobile-03-tournament.png" alt="The Tournament tab in the Twitch mobile app layout" width="390">

*The Tournament tab on a phone.*

---

## Tournaments list

<https://extension.smrequests.com/tournaments.html> lists every approved event: upcoming,
running, or finished within the last 60 days. A **live** badge marks events in progress. Click an
event to open its results page.

![The public tournaments list](images/tournament-11-public-list.png)

---

## Results page

Each event has a public page with every match, the standings, and per-match charts. It
works in any browser - no Twitch account needed - so it's the link to share on Discord,
socials, or a screen at the venue.

### Current matches and the match list

While the event is live, **Current matches** at the top shows each cabinet's song in
progress with live scores (refreshed every few seconds). When a match ends, it moves
into the match list below within a few seconds - there is no need to reload the page.
A page opened before the event is approved, or while the service is briefly
unavailable, keeps retrying on its own and fills in once the event can be loaded.

![Results page while matches are being played](images/tournament-07-results-live.png)

The **Matches** view lists every finished match, newest first, with both players'
scores. The winner's name is highlighted. The line under the title says how many
matches, plays and players the event has so far, and which score decides matches
(*scored by EX score* or *scored by ITG score*).

![The match list](images/tournament-08-results-matches.png)

### Match detail

Click a match to see both players side by side: the score and grade, judgment counts,
an offset histogram, a density / timing scatter / life graph, per-arrow judgments, the
chart's stream breakdown, and the modifiers used. **Back** returns to the list.

![One match, both players' charts](images/tournament-10-results-match.png)

### Players and standings

The **Players** view has two parts:

- **Standings** - the real tournament order: head-to-head **wins**, then fewest
  **losses**, then the average score, with ties, plays, and best score. Averages and best
  scores use the event's scoring (EX or ITG).
- **Players** - one collapsible block per player (*name - plays - wins-losses*). Click a
  player to expand their plays, each with the opponent and the result (*won vs Bob*).
  Expanded players stay expanded while the page refreshes.

![Standings and an expanded player](images/tournament-09-results-players.png)

---

## How results are decided

- A **match** is two players on the same cabinet playing the same song (P1 and P2).
  The higher score - **EX** or **ITG**, whichever the organizer chose - wins. Equal
  scores are a tie, even if the other score differs.
- A player alone on a cabinet gets a play (it counts toward their average and best) but
  no win or loss.
- Plays under **autoplay** and songs that were **backed out of** don't count. A
  0.00% play still counts as a loss for that player (their opponent wins), but a player
  is only listed once they have a win or a score above 0.
- Plays without a profile appear as **Guest**. Guests can't be on the leaderboard, but
  their opponent's win or loss still counts.
- Only plays finished **during the event** count: on a cabinet that is attached, from
  the start date until a day after the end date. See
  [Which plays count](Tournament-Organizer-Guide#step-5---check-every-cabinet-before-doors-open).

---

## How long results stay up

The tab disappears from streams one day after the event's end date. The tournaments
list and results page stay up for **60 days** after the end date, then the event's data
is deleted.
