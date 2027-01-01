# 15 · Testing before you publish

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/15-tester.md)

Test in this order. Each step checks one thing only, so a failure is easy to locate.

## 1. The Gateway alone

```sh
curl http://127.0.0.1:8080/gateway/v1/health
curl http://127.0.0.1:8080/gateway/v1/info
```

Also check a refusal: `GET accounts` without a token must answer `401`, and a made-up route `404`.

## 2. The game alone, locally

In the launcher, **My servers → your game → Local game** runs your working folder on your PC's server. Nothing is published and nobody else sees it.

<img src="../images/creator-local.webp" alt="The Local game page of My servers" width="900">

1. Choose the game folder.
2. Write the server's address, for example `127.0.0.1:5555`, then click **Test**.
3. Click **Play locally**.

| Test answer | Meaning |
|---|---|
| The server is connected | The server answered and spoke first, like a Dofus server |
| Something answers on this port, but not the game's server | Wrong port, or server still starting |
| No server at this address | Your game server is not running |
| No answer | Firewall or wrong address |

## 3. The Gateway online

From another network, open `https://…/gateway/v1/info`. `gameId` must no longer be `null`.

## 4. The whole journey, as a player

Your game is still a draft, but it opens by its address: **Discover**, then write the Gateway's address and click **Open by address**. A banner reminds you that it is not in the directory.

Ask a friend, on a PC that never had your game, to:

- [ ] open the page, see the images and the texts;
- [ ] create a game account;
- [ ] add an account that already existed;
- [ ] install the game from scratch;
- [ ] play, close, play again;
- [ ] open two accounts at the same time.

If you opened them:

- [ ] shop: buy with the test keys, receive the item only once;
- [ ] votes: vote, receive the reward, then see the countdown;
- [ ] Games & prizes: follow [its own list](games-and-prizes.md#before-opening).

## 5. An update

- [ ] change a small file, publish, check that the download is small;
- [ ] cut the Internet during the download, then resume;
- [ ] damage an installed file, then use **Repair**;
- [ ] withdraw the version and check that the previous one comes back.

## 6. Failures

- [ ] restart the Gateway while a player has the page open: it must come back by itself;
- [ ] stop the game server: the page must say "offline";
- [ ] put the game in maintenance: **Play** must be blocked;
- [ ] check that your backup really restores, on another machine.

---

<!-- nav -->
[← Games & prizes](games-and-prizes.md) · [Contents](../README.md#table-of-contents) · [16 · Joining the directory →](16-publishing.md)
