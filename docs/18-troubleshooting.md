# 18 · Troubleshooting and questions

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/18-depannage.md)

> This page is for creators. Players: see the [player guide](player-guide.md#questions-and-problems).

## My game is "offline"

1. Open `/gateway/v1/health` from another network. Nothing? The problem is your domain, your firewall or your proxy ([page 03](03-hosting.md)).
2. It answers? Look at the [permanent connection](05-link-to-pedbeq.md#the-permanent-connection) in the Gateway's console.
3. Connected? Check that `online` is `true` in `heartbeat` and in `info`.

## Common errors

| What you see | Likely cause | Solution |
|---|---|---|
| `gateway-not-paired` | Pairing not done, or `pairing.json` lost | [Pair](05-link-to-pedbeq.md) |
| `clock` | The machine's time is wrong | Turn on time synchronisation |
| `signature` on `hello` | DER signature | `ieee-p1363` format |
| `replaced`, in a loop | Two Gateways with the same identity | Stop the old one |
| `slug-taken` | Short address already taken | Change `slug` |
| `audience` on a ticket | Wrong `gameId` | Compare with `pairing.json` |
| The launcher says the game cannot be found | `info` returns another `gameId` | The address leads to another Gateway |
| `release-bad-signature` | List changed after signing, or another key | Rebuild the version |
| `release-unverifiable` | The launcher does not have the Gateway's key | Pair, then try again |
| `launch-sheet-missing` | No `pedbeq-launch.json` at the root | [Launch sheet](10-releases.md#1-prepare-the-folder) |
| `launch-sheet-invalid` | Broken JSON or path outside the folder | Check commas and paths |
| `launch-program-missing` | The program is not in the version | Look at `.beq-ignore` |
| `platform-unsupported` | System missing from the sheet | Add it, or it is intended |
| The game opens in the wrong language, or without texts | `languages` missing from the sheet | [The game's languages](10-releases.md#the-games-languages) |
| Download starting again from zero | `Range` handled badly | Answer `206` with `Content-Range` |
| Challenge page instead of JSON | Cloudflare | Turn it off on `/gateway/` |

## The game starts but does not connect

- **The client shows the login screen**: it did not receive the arguments, or it does not talk to the Zaap. Write the arguments received to a log, without the token.
- **"Invalid account"**: the token expired, was already used, or your game server does not check it with the Gateway.
- **Login works, then it disconnects at character selection**: the world server gives an address the player cannot reach, often `127.0.0.1`.

## My web client stays black

- `base: "./"` is missing in Vite.
- An upper-case letter differs in a file name (Linux).
- `loading` never reached 100.
- The requested address is not `launch["game.host"]`: the connection is refused.

## Questions

**Do I have to give my source code to Pedbeq?** No. The Hub only receives the game's card and status.

**Can I write my Gateway in PHP, C#, Go…?** Yes. You need HTTP, a WebSocket client and ECDSA P-256. In PHP, the permanent connection needs a small program that stays running.

**Can I keep my current site and shop?** Yes. The launcher's shop is optional, and a link to your site fits in the help page.

**Do my players have to create an account again?** No. They add their existing account with its password, only once.

**Can one Gateway serve two games?** No: one Gateway, one address, one game. Run two, with two folders and two addresses.

**What happens if Pedbeq is down?** Players already known on their PC can play if you made the [PC key](06-players-and-sessions.md#the-pc-key). Your game server itself does not depend on Pedbeq.

---

<!-- nav -->
[← 17 · Security](17-security.md) · [Contents](../README.md#table-of-contents) · [19 · API reference →](19-api-reference.md)
