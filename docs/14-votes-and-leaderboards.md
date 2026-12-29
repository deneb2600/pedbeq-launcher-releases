# 14 · Votes and leaderboards

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/14-votes-et-classements.md)

Both are optional. Without them, answer `404` and the rest of the game works normally.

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

### Rules that avoid problems

- **Your server is the one that asks the vote site.** Never take the launcher's word for it: an "I voted" message can be forged.
- **One reward per vote.** Put a uniqueness constraint in the database on "site + vote identifier".
- **The delay follows the site**, not your clock: some count 1 h 30, others 24 h.
- **Count per Pedbeq account**, not per game account, otherwise eight accounts make eight votes.
- Draw a chest's content on the server, with a real random generator.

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
[← 13 · The shop](13-shop.md) · [Contents](../README.md#table-of-contents) · [15 · Testing before you publish →](15-testing.md)
