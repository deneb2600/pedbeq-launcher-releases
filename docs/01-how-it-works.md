# 01 · How Pedbeq works

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/01-comprendre.md)

Three programs work together. You provide only one: the Gateway, next to your game server.

| Program | Whose it is | What it does |
|---|---|---|
| **Hub** (`https://hub.pedbeq.com`) | Pedbeq | Pedbeq accounts, directory, chat, friends, notifications |
| **Gateway** | You | Game accounts, page content, shop, votes, game versions, launch |
| **Launcher** | The player | Shows everything, installs the game and launches it |

```mermaid
flowchart LR
  L[Player's launcher]
  H[Pedbeq Hub]
  G[Your Gateway]
  J[Your game server]
  L -- account, directory, chat --> H
  L -- game accounts, page, versions --> G
  G -- permanent connection --> H
  G -- creates an account, gives an item --> J
  L -- launches the game, which connects --> J
```

## What stays with you

- Game account passwords never go through the Hub.
- Game files are downloaded from your Gateway.
- The money from your shop goes straight to your PayPal or Stripe account.

The Hub only receives your game's public card, its status (online, number of players), how many game accounts each player has and, if you send it, a copy of transactions for the player's history.

## From clicking "Play" to being connected

```mermaid
sequenceDiagram
  participant L as Launcher
  participant H as Hub
  participant G as Your Gateway
  participant J as Your game server
  L->>G: GET info (is this the right game?)
  L->>H: give me a ticket for this game
  H-->>L: signed ticket, valid for 60 seconds
  L->>G: POST session (ticket)
  G-->>L: session token
  L->>G: POST launch (game account)
  G-->>L: address, arguments, key of this run
  L->>J: the game starts and connects
  J->>G: is this game token valid?
```

The Gateway checks the ticket with the Hub's public key, without calling the Hub. If the player is already known on this PC, they can even play while the Hub is down (see the [PC key](06-players-and-sessions.md#the-pc-key)).

## Words to know

| Word | Meaning |
|---|---|
| **Pedbeq account** | The player's account in the launcher, shared by all games |
| **Game account** | An account on your server. A player can have several |
| **Pairing** | The one-time operation that attaches your Gateway to your Pedbeq account |
| **Ticket** | A short text signed by the Hub: "this player may enter this game" |
| **Release** | A version of your game, with the signed list of its files |
| **Zaap** | The small local service the Dofus 2 client asks in order to log in without a password |

## Rules shared by all exchanges

- Hub routes start with `/hub/v1/`, Gateway routes with `/gateway/v1/`.
- JSON is in `camelCase`. Dates are in Unix seconds, unless stated otherwise.
- An error always has the same shape: `{ "error": "code", "message": "detail" }`.
- An unknown field is ignored, so you can add your own without breaking anything.

---

<!-- nav -->
[Contents](../README.md#table-of-contents) · [02 · Getting started →](02-getting-started.md)
