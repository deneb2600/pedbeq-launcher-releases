# 13 · La boutique

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../13-shop.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

La boutique est à toi : l'argent arrive directement sur ton compte PayPal ou Stripe. Pedbeq ne le reçoit et ne le garde jamais.

<img src="../../images/launcher-shop.webp" alt="La boutique d'un jeu dans le launcher" width="900">

## Le déroulement

```mermaid
sequenceDiagram
  participant L as Launcher
  participant G as Ton Gateway
  participant P as PayPal ou Stripe
  participant J as Serveur de jeu
  L->>G: shop/orders (article, compte)
  G->>P: crée un paiement
  G-->>L: commande et page de paiement
  L->>P: le joueur paie dans son navigateur
  P->>G: webhook signé « payé »
  G->>J: donne l'objet
  L->>G: où en est ma commande ?
  G-->>L: livrée
```

## Le catalogue

`GET shop/catalogue` rend `{ categories, products, banners, search }`. Un article :

```json
{
  "id": 1, "name": "Pack de départ", "subtitle": "Pour bien commencer", "description": "Contenu du pack…",
  "image": "/gateway/v1/assets/<sha256>", "category": "Packs", "categoryId": 1,
  "paymentKind": "money", "provider": "stripe", "currency": "EUR", "priceMinor": 499, "originalPrice": 0,
  "token": null, "tokenQuantity": 0, "badge": "new", "featured": true, "endsAt": 0,
  "deliveries": [{ "handler": "item", "item": { "gid": 1001, "name": "Potion", "iconId": 1001 }, "quantity": 10 }]
}
```

- `priceMinor` est en **centimes** : `499` = 4,99 €. N'utilise jamais de nombre à virgule pour un prix.
- `paymentKind` vaut `money` (argent) ou `game` (monnaie du jeu, décrite par `token` et `tokenQuantity`).
- `badge` : vide, `new`, `promo`, `limited`, `bestseller` ou `exclusive`.
- `deliveries[].item.multicolor` : `true` quand l'objet prend les couleurs du personnage. Le launcher le montre par un badge.
- Annonce toujours clairement ce que contient l'article, et les chances de chaque objet s'il y a du hasard.

<img src="../../images/gateway-shop.webp" alt="Les articles dans le manager" width="900">

### Ce qui est facultatif

| Champ d'un article | À quoi il sert |
|---|---|
| `gallery` | D'autres images pour la page de l'article |
| `notice` | Le texte de l'encadré « Offre spéciale » |
| `originalPrice`, `endsAt` | Le prix avant la promotion, et sa fin en secondes |
| `second` | Un deuxième prix, de l'autre sorte : `{ paymentKind, provider, currency, priceMinor, token, tokenQuantity, ways }` |
| `ways` | Les moyens de payer : `[{ id, name, method }]`, celui par défaut en premier |
| `token.onAccount` | `true` : la monnaie est sur le compte, pas besoin de choisir un personnage |

**Deux prix.** Avec `second`, le joueur choisit entre l'argent et la monnaie du jeu. Son choix arrive dans `pay` : `money` ou `game`.

**Plusieurs moyens de paiement.** Avec au moins deux `ways`, le joueur choisit après **Acheter**. `method` donne l'icône : `card`, `google-pay`, `apple-pay`, `paypal` ou `crypto`. L'`id` est à toi, par exemple `stripe:google-pay` : il revient dans `provider`. Vérifie qu'il fait partie de ceux que tu proposes.

**Les catégories** : `{ id, parentId, name, description, image, sortOrder }`. `parentId: 0` est une catégorie principale ; un autre nombre en fait une sous-catégorie.

**Les bannières** : `{ id, placement, categoryId, title, description, image, thumbnail, targetKind, targetId }`.

- `placement` : `carousel` (elles défilent) ou `banner` (seule) ;
- `categoryId` : où la montrer, `0` pour l'accueil de la boutique ;
- `targetKind` : ce que le clic ouvre, `article`, `category` ou rien, avec son numéro dans `targetId`.

### La recherche

Le launcher reçoit tout le catalogue en une fois, l'affiche petit à petit pendant que le joueur descend, et cherche lui-même dans les noms. Tu n'as pas de route de recherche à écrire. La barre est affichée par défaut ; réponds `"search": false` pour la cacher, par exemple si ta boutique a peu d'articles.

## La commande

`POST shop/orders` reçoit `{ productId, accountId, characterId, pay, provider }` et rend `{ order, error }`.

```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> paid: webhook vérifié
  pending --> expired
  pending --> failed
  paid --> delivered: objet donné
  paid --> delivery_failed: à reprendre
  delivery_failed --> delivered
  delivered --> refunded
  delivered --> disputed
  disputed --> charged_back
```

Dans le JSON, les noms ont un tiret : `delivery-failed`, `charged-back`, et aussi `partially-refunded`. Une commande contient `orderId`, `productId`, `productName`, `gameAccountId`, `characterName`, `paymentKind`, `method`, `amountMinor`, `currency`, `tokenGid`, `tokenQuantity`, `status`, `checkoutUrl`, `error`, `createdAt` et `updatedAt`.

Règle importante : **le launcher envoie un numéro d'article, jamais un prix.** Le prix se lit dans ta base.

**Un achat commencé dans le jeu.** Si ton jeu ouvre le paiement par le Zaap (`payCart`), le launcher demande `GET shop/game-carts/{cartId}`. Réponds `{ productId, accountId }`, seulement au joueur à qui est ce compte : il paie alors dans le launcher.

## Le webhook

C'est la seule preuve d'un paiement. Le retour du joueur sur la page « merci » n'en est pas une : il peut ouvrir cette adresse sans payer.

Pour Stripe, la signature se vérifie sur les **octets reçus**, avant de lire le JSON :

```js
import crypto from "node:crypto"

export function webhookStripeValide(enTete, octets, secret, maintenant = Date.now() / 1000) {
  const champs = String(enTete ?? "").split(",").map((c) => c.split("="))
  const t = Number(champs.find(([cle]) => cle === "t")?.[1])
  if (!t || Math.abs(maintenant - t) > 300) return false
  const attendu = crypto.createHmac("sha256", secret).update(`${t}.`).update(octets).digest()
  return champs.filter(([cle]) => cle === "v1").some(([, valeur]) => {
    const recu = Buffer.from(valeur ?? "", "hex")
    return recu.length === attendu.length && crypto.timingSafeEqual(recu, attendu)
  })
}
```

Ensuite, dans cet ordre :

1. l'événement est-il déjà traité ? Un prestataire envoie souvent deux fois le même. Réponds `200` et arrête-toi ;
2. la commande existe-t-elle, avec le **même montant** et la même devise ?
3. passe la commande à `paid` et enregistre-la ;
4. donne l'objet, puis passe à `delivered`.

Pour PayPal, vérifie l'événement avec leur API « verify webhook signature », ou relis la commande chez eux.

## Donner l'objet une seule fois

Entre « payé » et « livré », une panne est toujours possible. Donne à chaque livraison une référence unique, par exemple `commande-123-1`, et demande à ton serveur de jeu de refuser une référence déjà utilisée. Tu peux alors réessayer sans risque de donner deux fois.

Livre de préférence dans une fenêtre de cadeaux ou une banque de compte : écrire dans l'inventaire d'un personnage connecté se perd souvent.

## Avant d'ouvrir la vente

- Teste avec les clés de test du prestataire, y compris un remboursement.
- Garde les clés secrètes hors du dépôt et hors des journaux.
- Prévois quoi faire en cas de litige : reprendre l'objet, bloquer le compte, ou rien.
- Renseigne-toi sur tes obligations : conditions de vente, remboursement, TVA, joueurs mineurs, et droit de vendre ce contenu.

## Historique du joueur

Tu peux envoyer au Hub une copie de chaque commande, avec le message `transaction` ([référence](19-reference-api.md#connexion-permanente)). Le joueur retrouve alors ses achats dans son profil Pedbeq.

---

<!-- nav -->
[← 12 · Convertir son contenu](12-convertir-le-contenu.md) · [Sommaire](../../README.fr.md#sommaire) · [14 · Votes et classements →](14-votes-et-classements.md)
