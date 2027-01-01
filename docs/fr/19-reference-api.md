# 19 · Référence de l'API

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../19-api-reference.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Version du protocole : **1**. Tout est en JSON `camelCase`. Les champs vides peuvent être absents.

## Erreurs

```json
{ "error": "unauthorized", "message": "session" }
```

Codes généraux : `bad-request`, `unauthorized`, `forbidden`, `not-found`, `conflict`, `rate-limited`, `banned`, `internal`. `message` donne la raison précise.

## Hub

Base : `https://hub.pedbeq.com/hub/v1/`

| Route | Corps | Réponse |
|---|---|---|
| `GET health` | — | Le Hub répond |
| `POST accounts/login` | `{ email, password, device }` | `{ userId, nickname, accessToken, accessExpires, … }` |
| `POST accounts/totp` | `{ ticket, code }` | La même |
| `POST accounts/logout` | `{}` + Bearer | — |
| `POST pairing/codes` | `{}` + Bearer | `{ code, expires }` |
| `POST pairing/claim` | `{ code, gatewayPublicKey, gatewayVersion, publicAddress }` | `{ gatewayId, gameId, hubPublicKey }` |

## Connexion permanente

`wss://hub.pedbeq.com/hub/v1/gateway-link`, messages `{ "type", "data" }`, 64 Ko au plus.

**Du Gateway vers le Hub**

| Type | `data` |
|---|---|
| `hello` | `{ gatewayId, timestamp, nonce, signature, protocolVersion, gatewayVersion }` |
| `heartbeat` | `{ online, maintenance, playersOnline, clientVersion }` |
| `profile` | [La fiche](05-relier-au-hub.md#la-fiche-envoyée-au-hub) |
| `submit`, `withdraw` | `{}` |
| `account-count` | `{ pedbeqUserId, count }` : nombre de comptes de jeu du joueur |
| `notify` | `{ pedbeqUserId, title, text }` : une notification dans le launcher |
| `transaction` | Copie d'une commande, voir plus bas |
| `alert-watch` | `{ gatewayOffline }` : être prévenu si le Gateway disparaît |
| `server-alert` | `{ kind, resolved, value }` |

`kind` : `diskLow`, `memoryHigh`, `cpuHigh`, `gameStopped`, `gatewayOffline`, `releaseReady`, `releaseFailed`.

Une `transaction` contient `id`, `pedbeqUserId`, `gameAccountId`, `characterName`, `productId`, `productName`, `paymentKind`, `paymentMethod`, `amountMinor`, `currency`, `tokenItemId`, `tokenQuantity`, `provider`, `providerReference`, `status`, `deliveries`, `createdAt`, `updatedAt`. Le Hub confirme avec `result` et `for: "transaction:<id>"`. Sans confirmation, renvoie-la plus tard.

**Du Hub vers le Gateway**

| Type | `data` |
|---|---|
| `welcome` | `{ gameId, status, statusMessage, hubPublicKey, protocolVersion }` |
| `decision` | `{ status, message, at }` : l'état du jeu a changé |
| `result` | `{ for, ok, error }` : réponse à un de tes messages |
| `forget-players` | `{ players: [{ pedbeqUserId, at }] }` : ferme leurs sessions et efface leurs clés de PC |
| `error` | `{ code, message }` |

## Gateway : général

Base : `https://ton-gateway/gateway/v1/`

| Route | Accès | Réponse |
|---|---|---|
| `GET health` | Public | `{ ok, version, protocol }` |
| `GET info` | Public | `{ gameId, status, card, assets, online, maintenance, playersOnline, clientVersion, release, systems, protocol, gatewayVersion }` |

## Contenu public

Ajoute `?lang=` pour la langue.

| Route | Paramètres ou corps |
|---|---|
| `GET news` | `offset`, `limit`, `featured=1\|0` |
| `GET news/{id}` | — |
| `GET news/{id}/social` | Rend `{ commentsEnabled, reactionsEnabled, comments, reactions, mine }` |
| `POST news/{id}/reaction` | `{ kind }` : `love`, `like`, `haha`, `wow`, `sad`, `angry`. Session demandée |
| `POST news/{id}/comments` | `{ body }`. Session demandée |
| `DELETE news/{id}/comments/{commentId}` | Seulement le sien |
| `GET patch-notes`, `GET patch-notes/{id}` | `offset`, `limit` |
| `GET spaces` | Les documentations |
| `GET docs` | `space` |
| `GET docs/{slug}` | Une page |
| `GET search` | `space`, `q`. Rend `[{ slug, title, extract }]` |
| `GET help` | Rend `{ links, faq, faqSearch }` |
| `GET assets/{sha256}` | Une image ou une vidéo |

## Sessions et comptes

| Route | Corps | Réponse |
|---|---|---|
| `POST session` | `{ ticket, remember, name }` | `{ token, expires, banned, pcKey, limited }` |
| `POST session/key` | `{ key }` | La même, ou `401` |
| `POST session/key/forget` | `{ key }` | `{ ok }` |
| `POST session/account` | `{ login, password, code }` | Entrée de secours, limitée à ce compte (`limited: true`) |

Les routes suivantes demandent `Authorization: Bearer <token>`.

| Route | Corps |
|---|---|
| `GET accounts` | — |
| `POST accounts/create` | `{ login, password, nickname }`, répond `201` |
| `POST accounts/link` | `{ login, password, code }` |
| `POST accounts/unlink` | `{ accountId }` |
| `POST accounts/delete` | `{ accountId, password, code }` |
| `POST accounts/password` | `{ accountId, currentPassword, newPassword, code }` |
| `POST accounts/order` | `{ accountIds }` |
| `POST accounts/look` | `{ accountId, avatar, characterOrder }` |
| `GET accounts/{id}/totp` | Rend `{ on, recoveryLeft }` |
| `POST accounts/totp/begin` | `{ accountId }`. Rend `{ secret, uri }` |
| `POST accounts/totp/enable` | `{ accountId, code }`. Rend `{ recoveryCodes }`, montrés une fois |
| `POST accounts/totp/disable` | `{ accountId, password, code }` |
| `GET accounts/{id}/characters` | Rend `[{ id, name, level, breed, sex, look }]` |

| Erreur | Code HTTP |
|---|---|
| `not-your-account`, `totp-required`, `wrong-code` | 403 |
| `banned-by-creator`, avec ta raison dans `message` | 403 |
| `already-linked`, `totp-already-on`, `totp-not-started` | 409 |
| `too-many-attempts` | 429 |
| `bad-request` + `invalid-login`, `invalid-password`, `invalid-nickname`, `login-taken`, `nickname-taken`, `wrong-credentials`, `too-many-accounts`, `account-in-game`, `account-has-characters` | 400 |

## Lancement

| Route | Corps | Réponse |
|---|---|---|
| `POST launch` | `{ accountId, language }` | `{ instanceId, hash, role, language, gameHost, gamePort, chatPort, publicAddress, gameName, release, accountName, arguments, ticket }` |
| `POST launch/end` | `{ accountId }` | `{ ok }` |
| `POST zaap/{méthode}` | `{ arguments: ["…"] }` | `{ result: "texte" }` |

## Versions du jeu

| Route | Réponse |
|---|---|
| `GET releases/latest` | `{ releaseId, version, size, systems }`, ou `404` avec `no-release` |
| `GET releases/current?system=` | La liste signée, en gzip |
| `GET bundles/{sha256}` | Des octets. `Range` obligatoire en pratique |

## Boutique

| Route | Corps ou réponse |
|---|---|
| `GET shop/catalogue` | `{ categories, products, banners, search }` |
| `GET shop/items/{id}` | La fiche d'un objet : nom, niveau, description, effets |
| `GET shop/icons/{id}` | Son image PNG |
| `POST shop/orders` | `{ productId, accountId, characterId, pay, provider }` → `{ order, error }` |
| `GET shop/orders`, `GET shop/orders/{id}` | Les commandes du joueur |
| `GET shop/game-carts/{cartId}` | Un achat commencé dans le jeu → `{ productId, accountId }` |
| `GET shop/return?order=` | Page de retour après le paiement |
| `POST shop/webhooks/{provider}` | Appelée par PayPal ou Stripe |

## Votes et classements

| Route | Corps ou réponse |
|---|---|
| `GET votes` | `{ sites, rewards, monthVotes, streak, goal, podiumWaiting, now }` ([détail](14-votes-et-classements.md#les-récompenses)) |
| `POST votes/start` | `{ accountId, site }` |
| `POST votes/check` | `{ claimId }` |
| `POST votes/{id}/open` | Ouvre un coffre |
| `GET votes/history` | Les votes du joueur |
| `GET lottery` | [Jeux & lots](jeux-et-lots.md#les-champs), ou `{ open: false }` |
| `POST lottery/play` | `{ accountId, game, version }` → `{ tickets, turns, play }` |
| `POST lottery/turns` | `{ accountId, tickets }` |
| `POST lottery/draw` | `{ accountId, version }` |
| `POST lottery/gift` | `{ accountId, giftId }` |
| `GET lottery/history` | Les derniers lots du joueur et les cadeaux pris |
| `GET ladders`, `GET ladders/{id}` | Classements |
| `GET ladders/votes?period=current\|previous` | Meilleurs votants |

Les erreurs de Jeux & lots sont sur [sa page](jeux-et-lots.md#les-champs).

## PC du créateur

Facultatif : ces routes servent à « Mes serveurs » dans le launcher. Après la liaison du PC, chaque demande porte `Authorization: Device <clé>`.

| Route | Rôle |
|---|---|
| `POST devices/link` | `{ login, password, ticket, name, code }` → `{ key, device }` |
| `GET devices/me`, `DELETE devices/{id}` | Voir et retirer les PC liés |
| `GET devices/server` | La machine : `{ online, playersOnline, playersToday, downloadsToday, downloadsNow, machine, gateway }` |
| `GET devices/server/cpu` | `{ cpu }`, en pour cent |
| `GET devices/alerts`, `POST devices/alerts` | Les alertes : `{ alerts: [{ kind, on, threshold }] }` |
| `GET devices/game/systems`, `POST devices/game/systems` | Systèmes du jeu |
| `GET devices/source/files` | Ce que le Gateway a déjà, en gzip |
| `POST devices/source/plan` | `{ files }` → `{ missing }` : ce qu'il faut envoyer |
| `POST devices/source/packed` | Un paquet de petits contenus |
| `GET devices/source/pieces/{sha}` | `{ received }` : pour reprendre un envoi |
| `PUT devices/source/pieces/{sha}?offset=&size=` | Une partie d'un gros fichier |
| `POST devices/source/apply` | `{ files }` : met le dossier en place |
| `GET devices/releases`, `POST devices/releases` | Lister, créer un brouillon avec `{ notes }` |
| `POST devices/releases/{id}/publish`, `/withdraw`, `/delete` | Publier, retirer, supprimer |

`devices/link` exige **deux** preuves : un compte de jeu Administrator et un ticket du Hub avec `scp: "publish"`, réservé au propriétaire du jeu. Un ticket `play` doit être refusé.

## États d'un jeu

`draft`, `pending`, `approved`, `rejected`, `removed`, `banned`, `blacklisted`. Leur sens est en [page 16](16-publier.md#les-états).

---

<!-- nav -->
[← 18 · Dépannage et questions](18-depannage.md) · [Sommaire](../../README.fr.md#sommaire)
