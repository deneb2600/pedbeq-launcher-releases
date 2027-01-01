# 02 · Getting started

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/02-demarrer.md)

## What you need

- a Pedbeq account, created in the launcher;
- a working game server and a client that connects to it (the game type supported today is "Dofus 2");
- a machine that is always on for the Gateway, often the game server's own;
- a domain name with HTTPS, for example `gateway.mygame.example`;
- the rights to the images and content you publish.

The examples also need [Node.js](https://nodejs.org) 22 or later. Your real Gateway can be written in any language: only the answers matter.

## The steps, in order

| | Step | Page | It works when |
|---|---|---|---|
| 1 | Make the Gateway answer on your PC | [04](04-build-your-gateway.md) | `/gateway/v1/info` shows your card |
| 2 | Put it online over HTTPS | [03](03-hosting.md) | The same page opens from your phone |
| 3 | Link it to your Pedbeq account | [05](05-link-to-pedbeq.md) | The game appears in **My servers** |
| 4 | Recognise players | [06](06-players-and-sessions.md) | The **Accounts** tab opens |
| 5 | Plug in your game accounts | [08](08-accounts.md) | An account created in the launcher works in the game |
| 6 | Prepare the launch | [09](09-launching-the-game.md) | The game receives its arguments |
| 7 | Publish a version | [10](10-releases.md) | Another PC installs the game |
| 8 | Fill the page | [07](07-content.md) | Images and news are displayed |
| 9 | Test, then submit the game | [15](15-testing.md), [16](16-publishing.md) | The game is in **Discover** |

The [shop](13-shop.md), the [votes](14-votes-and-leaderboards.md) and [Games & prizes](games-and-prizes.md) are optional. Add them once the rest is stable.

## Which client should you choose?

| Your client | What to do |
|---|---|
| A Dofus 2 `.exe` that talks to the Zaap | Keep the default arguments ([page 09](09-launching-the-game.md)) |
| Your own program | Choose your arguments and read `{ticket}` |
| A web page (HTML, JavaScript) | Read [Making a web client](11-web-client.md): the same game runs on Windows, Mac and Linux |

## Where to manage your game

In the launcher: your profile, then **My servers**. Your games appear there as soon as they are paired.

<img src="../images/creator-servers.webp" alt="My servers, in the launcher profile" width="900">

## What about the Gateway in the screenshots?

This documentation also shows screenshots of Pedbeq's own Gateway and its manager. They are an example: the full program is not provided here, and yours may have a different interface, or none at all. A settings file is enough to begin with. The manager is in French, so its button names are given in French with a translation.

<img src="../images/gateway-dashboard.webp" alt="The dashboard of a Gateway manager" width="900">

---

<!-- nav -->
[← 01 · How Pedbeq works](01-how-it-works.md) · [Contents](../README.md#table-of-contents) · [03 · Putting your Gateway online →](03-hosting.md)
