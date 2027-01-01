<div align="center">

# Pedbeq

**Focus on your game.**

One launcher to play, chat and find all your servers.<br>
Windows · Mac · Linux

<img src="images/flags/en.svg" width="20" height="14" alt=""> English · <img src="images/flags/fr.svg" width="20" height="14" alt=""> French · <img src="images/flags/es.svg" width="20" height="14" alt=""> Spanish · <img src="images/flags/pt.svg" width="20" height="14" alt=""> Portuguese · <img src="images/flags/de.svg" width="20" height="14" alt=""> German · <img src="images/flags/ar.svg" width="20" height="14" alt=""> Arabic

<img src="images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="images/flags/fr.svg" width="20" height="14" alt=""> Français](README.fr.md)

[Download the launcher](https://github.com/deneb2600/pedbeq-launcher-releases/releases/latest) · [Pedbeq website](https://pedbeq.com) · [Player guide](docs/player-guide.md) · [Connect my game](docs/02-getting-started.md) · [Table of contents](#table-of-contents)

<img src="images/launcher-game.webp" alt="A game page in the Pedbeq launcher" width="900">

</div>

Players have a single account for every server. Creators keep their own server, game accounts and shop: Pedbeq connects to them, it does not replace them.

> New here? The [player guide](docs/player-guide.md) explains how to install the launcher and create your account.
>
> Are you a creator who wants your game in the launcher? Start with [Getting started](docs/02-getting-started.md).

## What the launcher gives players

### Several games and accounts at the same time

Each account opens in its own tab, with its name and colour. Two tabs can sit side by side, or move out into their own window.

<img src="images/tabs-split.webp" alt="Two accounts open side by side in the same window" width="900">

### One chat for every server

Rooms by language, private messages, friends, mentions, GIFs and notifications. The chat opens on top of any page.

<img src="images/launcher-chat.webp" alt="The Pedbeq chat open to the right of the Discover page" width="900">

### A server directory

"Discover" shows the published games, their status and their online players. A game can also be opened by its address or with a `pedbeq://` link.

<img src="images/launcher-discover.webp" alt="The Discover page with several servers" width="900">

### A complete page for each game

| Game accounts | Shop |
|---|---|
| <img src="images/launcher-accounts.webp" alt="Game accounts and their characters"> | <img src="images/launcher-shop.webp" alt="A game's shop"> |
| **Vote & win** | **Leaderboards** |
| <img src="images/launcher-votes.webp" alt="The vote page and its rewards"> | <img src="images/launcher-ranking.webp" alt="The character leaderboard"> |
| **Help, documentation and FAQ** | **Profile, levels and badges** |
| <img src="images/launcher-help.webp" alt="A game's help page"> | <img src="images/launcher-profile.webp" alt="A player's profile"> |

### Games & prizes: tickets for voting, prizes in the game

Voting earns tickets. Players spend them in four games, and the prize arrives on their game account.

<img src="images/launcher-lottery.webp" alt="The Games & prizes tab: the wheel, the prizes and their chances" width="900">

| Game | The idea |
|---|---|
| **The wheel** | Each slice is as wide as its real chance |
| **Scratch card** | Three matching pictures under the coating: a win |
| **Jackpot** | Three matching pictures on the golden line: a win |
| **Grand draw** | One prize and a single winner every week |

- **Player**: every prize and its chance are shown before you play. [How to play](docs/player-guide.md#games--prizes).
- **Creator**: you choose the games, the prizes and the chances, and your server draws the result. [Opening Games & prizes on your server](docs/games-and-prizes.md), with a complete example.

Each server decides whether to open this tab.

### Two-step verification for each game account

Each game account can have **its own** two-step verification. You turn it on account by account, on the servers that offer it, and it is always optional.

<img src="images/launcher-two-step.webp" alt="Turning on two-step verification in a game account's settings" width="900">

1. Open **Accounts**, then the account's **Account settings** and the **Security** tab.
2. Scan the QR code with an authenticator app (Google Authenticator or another one).
3. Type the 6 digits: it is on. Keep the 8 recovery codes shown at that moment somewhere safe. They are shown only once.

| What you do | Is the code asked for? |
|---|---|
| Click **Play** in the launcher | No: the launcher does not use the account's password |
| Add the account to a Pedbeq account | Yes |
| Change its password or delete it | Yes |
| Turn two-step verification off | Yes |
| Type the password straight into the game, without the launcher | Entry is refused: the game cannot ask for the code |

The code is asked for **every time** the password is used: there is no waiting period during which it is skipped. Someone who steals the password therefore cannot do anything with it alone.

**What it does not protect against:** someone using your PC while the launcher is signed in can click Play. Sign out of Pedbeq on a shared PC.

**Lost your phone?** Type a recovery code instead of the 6 digits. Each one works once. With no code left, contact the server's team.

Your Pedbeq account has its own two-step verification, separate from the game accounts (**Profile → Settings → Security**). Its code is asked for when you sign in to the launcher.

### Light, verified updates

The launcher downloads only the pieces that changed, resumes after a disconnection and repairs a damaged game. Every version is signed by the creator's server: a version modified on the way is refused.

## What the launcher gives creators

"My servers" watches the machine, runs the game locally, sends new versions and warns you when something breaks.

| Watch the server | Send a version |
|---|---|
| <img src="images/creator-general.webp" alt="My servers, General page"> | <img src="images/creator-releases.webp" alt="My servers, Releases page"> |

*The screenshots show the French interface, with example games, players and numbers.*

## Table of contents

### For players

| Page | What you will find |
|---|---|
| [Player guide](docs/player-guide.md) | Installation, Pedbeq account, points, shop, votes, Games & prizes, graphics quality, privacy, questions |

### 1. Understand and prepare

| Page | What you will find |
|---|---|
| [01 · How Pedbeq works](docs/01-how-it-works.md) | The Hub, the Gateway, the launcher, and who talks to whom |
| [02 · Getting started](docs/02-getting-started.md) | What you need and the list of steps, in order |
| [03 · Putting your Gateway online](docs/03-hosting.md) | Domain, HTTPS, proxy, Cloudflare |

### 2. Build your Gateway

| Page | What you will find |
|---|---|
| [04 · The small example Gateway](docs/04-build-your-gateway.md) | A server that answers the launcher, with no package to install |
| [05 · Linking the Gateway to Pedbeq](docs/05-link-to-pedbeq.md) | The key, the pairing code and the permanent connection |
| [06 · Recognising players](docs/06-players-and-sessions.md) | Checking a ticket, opening a session |
| [07 · Filling the game page](docs/07-content.md) | Card, images, news, sharing on Discord, documentation, help |
| [08 · Game accounts](docs/08-accounts.md) | Creating, linking and listing accounts, password, deletion, bans, two-step verification |

### 3. Launch and distribute the game

| Page | What you will find |
|---|---|
| [09 · Launching the game](docs/09-launching-the-game.md) | Arguments, login ticket, Zaap |
| [10 · Publishing a version](docs/10-releases.md) | Launch sheet, game languages, `.beq-ignore`, splitting, signature |
| [11 · Making a web client](docs/11-web-client.md) | A game as a web page: TCP connection, files, tabs |
| [12 · Converting your content](docs/12-converting-content.md) | D2P, SWF, SWL, fonts and videos to web formats |

### 4. Run the server

| Page | What you will find |
|---|---|
| [13 · The shop](docs/13-shop.md) | Catalogue, orders, payment, delivery |
| [14 · Votes and leaderboards](docs/14-votes-and-leaderboards.md) | Vote & win, rewards and leaderboards |
| [Games & prizes](docs/games-and-prizes.md) | Wheel, scratch card, jackpot and grand draw: a complete example, the prizes, the chances, the rules |
| [15 · Testing before you publish](docs/15-testing.md) | Local tests, then by address |
| [16 · Joining the directory](docs/16-publishing.md) | Submitting the game, statuses, share links |

### 5. Keep at hand

| Page | What you will find |
|---|---|
| [17 · Security](docs/17-security.md) | What must stay secret, what to limit, players' data, backups |
| [18 · Troubleshooting and questions](docs/18-troubleshooting.md) | Common errors and their cause |
| [19 · API reference](docs/19-api-reference.md) | Every route and every message |
