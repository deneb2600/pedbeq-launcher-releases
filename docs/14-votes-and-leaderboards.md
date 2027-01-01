# 14 · Votes and leaderboards

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/14-votes-et-classements.md)

All of it is optional. Without one of these parts, answer `404` and the rest of the game works normally.

## Vote & win

<img src="../images/launcher-votes.webp" alt="A game's Vote & win page" width="900">

### How it goes

```mermaid
sequenceDiagram
  participant L as Launcher
  participant G as Your Gateway
  participant V as Vote site
  L->>G: votes/start (account, site)
  G-->>L: vote identifier and page to open
  L->>V: the player votes in their browser
  L->>G: votes/check
  G->>V: has this player voted?
  V-->>G: yes
  G->>G: gives the reward, only once
  G-->>L: vote confirmed
```

| Route | Role |
|---|---|
| `GET votes` | Sites, rewards, votes this month, next possible vote |
| `POST votes/start` | `{ accountId, site }`: starts a vote |
| `POST votes/check` | `{ claimId }`: asks the site whether the vote was counted |
| `POST votes/{id}/open` | Opens the chest that was won |
| `GET votes/history` | The player's votes |

A vote goes through `started`, then `confirmed` and `final`. It can also end as `expired` or `cancelled`.

`votes/start` returns a vote: `{ id, site, siteName, code, codeExpiresAt, votePage, status, gifts, … }`. If the site asks for a code (`usesCode`), the launcher copies it for the player before opening `votePage`.

### The rewards

`GET votes` fills the whole page:

```json
{
  "sites": [{ "id": "my-site", "name": "My vote site", "votePage": "https://…", "usesCode": false, "intervalSeconds": 5400, "nextAt": 0, "pending": null }],
  "rewards": [
    { "kind": "fixed", "rarity": "common", "quantity": 1, "chance": 100, "item": { "gid": 0, "name": "Ticket", "iconId": 0, "gives": "tickets" } },
    { "kind": "chest", "rarity": "rare", "quantity": 5, "chance": 20, "item": { "gid": 1001, "name": "Potion", "iconId": 1001 } },
    { "kind": "streak", "goal": 7, "rarity": "epic", "quantity": 1, "chance": 100, "item": { "gid": 2002, "name": "Hat", "iconId": 2002 } }
  ],
  "monthVotes": 12,
  "streak": { "days": 5, "shields": 1, "today": false, "maxShields": 3, "shieldEvery": 7 },
  "goal": { "total": 812, "minVotes": 3 },
  "podiumWaiting": 0, "now": 1798800000
}
```

| `kind` | When the player receives it |
|---|---|
| `fixed` | On every vote |
| `daily` | On the first vote of the day |
| `chest` | In the chest, according to `chance` in percent |
| `streak` | After `goal` days in a row. A shield (`shields`) replaces a missed day |
| `goal` | With a vote, once all players together made `goal` votes this month and they made at least `minVotes` |
| `podium` | With their first vote of the next month, if they finished at place `goal`. Until then, `podiumWaiting` gives their place |

- `rarity` gives the colour: `common`, `rare`, `epic` or `legendary`.
- `item.gives` is `tickets` for [Games & prizes](games-and-prizes.md) tickets: the launcher draws their picture.
- A chest may carry `state`: `hidden` (content still secret), `waiting` (won, to open) or `found` (already opened). With `waiting`, `claims` lists the votes concerned: the player opens the chest through `POST votes/{id}/open`.
- `multiVote: true` on a site keeps the **Vote** button during the countdown.
- `nextAt` and `now` are in seconds. The countdown follows your server's time.

### Rules that avoid problems

- **Your server is the one that asks the vote site.** Never take the launcher's word for it: an "I voted" message can be forged.
- **One reward per vote.** Put a uniqueness constraint in the database on "site + vote identifier".
- **The delay follows the site**, not your clock: some count 1 h 30, others 24 h.
- **Count per Pedbeq account**, not per game account, otherwise eight accounts make eight votes.
- Draw a chest's content on the server, with a real random generator.

## Games & prizes

Tickets earned by voting are spent in a tab of their own: a wheel, a scratch card, a jackpot and a grand draw every week.

[The Games & prizes page](games-and-prizes.md) explains how to open it, with a complete example, the prizes, the chances and the rules to keep.

## Leaderboards

| Route | Answer |
|---|---|
| `GET ladders` | `[{ id, kind, name, stat, breed }]`: the leaderboards on offer |
| `GET ladders/{id}` | `{ name, stat, breed, entries, me }` |
| `GET ladders/votes?period=current` | This month's best voters (`previous`: last month's) |

`kind` is `stat` for characters, `group` for guilds or alliances and `votes` for voters. `me` is the connected player's rank, or `null`.

<img src="../images/launcher-ranking.webp" alt="The character leaderboard by level" width="900">

Advice:

- leave the server's staff out of the leaderboards;
- keep the result in memory for a few minutes: sorting every character on each visit strains the database;
- do not show game account names, only character names.

---

<!-- nav -->
[← 13 · The shop](13-shop.md) · [Contents](../README.md#table-of-contents) · [Games & prizes →](games-and-prizes.md)
