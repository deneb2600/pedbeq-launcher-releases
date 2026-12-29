# 16 · Joining the directory

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/16-publier.md)

As long as you have not asked for anything, your game is a draft: it works, but "Discover" does not show it.

## Before you ask

- [ ] name, descriptions, icon and cover in place;
- [ ] at least one installable version;
- [ ] a help or contact link;
- [ ] the [tests](15-testing.md) passed, including the one with a friend;
- [ ] automatic backups.

## Ask

Send `submit` over the [permanent connection](05-link-to-pedbeq.md#the-permanent-connection):

```js
send("submit", {})
```

In Pedbeq's manager, it is the **Proposer à l'annuaire** (Submit to the directory) button of the overview.

The Pedbeq team looks at the game, then the Hub sends `decision` with the status and, if refused, the reason. You can fix things and ask again. `withdraw` takes back the request, or takes the game out of the directory.

## The statuses

| Status | In Discover | Playable by direct link |
|---|---|---|
| `draft` | No | Yes, with a banner |
| `pending`: waiting | No | Yes, with a banner |
| `approved`: published | **Yes** | Yes |
| `rejected`: refused | No | Yes, with a banner |
| `removed`: taken out | No | Yes, with a banner |
| `banned`, `blacklisted`: blocked | No | No |

`profile-missing` means the card has not arrived yet: send `profile` before `submit`.

## Sharing your game

| Link | What it opens |
|---|---|
| `pedbeq://g/my-server` | The game's page |
| `pedbeq://g/my-server/play` | The page, ready to play |
| `pedbeq://s/gateway.mygame.example` | A game by its address, even as a draft |

Some sites and messaging apps block `pedbeq://` links. In that case, link to a page of your site with a button.

## After publication

**My servers → Notifications** warns you, even with the launcher closed, if the game stops, if the machine no longer answers, if the disk or memory fills up, or if a version is ready.

<img src="../images/creator-alerts.webp" alt="A server's notifications in My servers" width="900">

To receive them with your own Gateway, send `alert-watch` after `welcome`, then `server-alert` when something happens ([reference](19-api-reference.md#permanent-connection)).

---

<!-- nav -->
[← 15 · Testing before you publish](15-testing.md) · [Contents](../README.md#table-of-contents) · [17 · Security →](17-security.md)
