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

### Rules that avoid problems

- **Your server is the one that asks the vote site.** Never take the launcher's word for it: an "I voted" message can be forged.
- **One reward per vote.** Put a uniqueness constraint in the database on "site + vote identifier".
- **The delay follows the site**, not your clock: some count 1 h 30, others 24 h.
- **Count per Pedbeq account**, not per game account, otherwise eight accounts make eight votes.
- Draw a chest's content on the server, with a real random generator.

## Games & prizes

A tab where players spend the tickets they earned by voting: a wheel (`wheel`), a scratch card (`scratch`), a jackpot (`slots`) and a grand draw every week. It appears only when `GET lottery` answers `open: true`; `404` or `{ "open": false }` hides it.

| Route | Role |
|---|---|
| `GET lottery` | The games, the prizes and their chances, the player's tickets |
| `POST lottery/play` | `{ accountId, game, version }`: plays a turn |
| `POST lottery/turns` | `{ accountId, tickets }`: trades tickets for jackpot turns |
| `POST lottery/draw` | `{ accountId, version }`: puts a ticket in the grand draw |
| `POST lottery/gift` | `{ accountId, giftId }`: takes tickets offered as a gift |
| `GET lottery/history` | The player's last 50 prizes, and the gifts taken (the launcher shows them in the profile, "My winnings") |

`GET lottery` returns:

```json
{
  "open": true, "title": "Games & prizes", "lead": "…", "image": "", "logo": "",
  "tickets": 3, "turns": 0, "ticketsPerVote": 1,
  "packs": [{ "tickets": 1, "turns": 2 }, { "tickets": 5, "turns": 11 }],
  "games": [{
    "id": "wheel", "version": "a1b2c3",
    "lines": [
      { "kind": "prize", "prize": { "id": 7, "name": "Potion", "image": "/gateway/v1/assets/<sha256>", "big": false }, "chance": 12.5, "soldOut": false },
      { "kind": "nothing", "prize": null, "chance": 87.5, "soldOut": false }
    ]
  }],
  "draw": { "version": "2026-12-28", "at": 1799002800, "prize": { "id": 9, "name": "…", "image": "", "big": true }, "next": null, "mine": 2, "max": 10, "winners": [] },
  "gift": null, "now": 1798800000
}
```

- `kind`: `prize`, `gift` (a free ticket or turn) or `nothing`.
- `chance` is in **percent**. The launcher draws each slice of the wheel from this number: give the real chances.
- `version` changes when the chances change. If the player's is out of date, answer `409` with `lottery-changed`: nobody plays on chances they have not seen.
- The `POST` routes return `{ tickets, turns, play }`. `play` contains `{ id, game, at, kind, prize, delivered }`, or `null` when no turn was played.

Rules to keep:

- **Your server draws the result**, then the launcher plays the animation that leads to it. The other way round can be cheated.
- **Take the ticket and record the turn in the same transaction**, otherwise a failure loses a ticket or gives a free prize.
- **Deliver the prize like a purchase**, with a [unique reference](13-shop.md#giving-the-item-only-once). Delivery impossible? Keep the prize, answer `delivered: false` and try again.
- **A ticket is not for sale.** It comes from votes or a gift: paying for a random draw is gambling, which many countries regulate.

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
