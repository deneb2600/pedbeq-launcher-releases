# 13 · The shop

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/13-boutique.md)

The shop is yours: the money goes straight to your PayPal or Stripe account. Pedbeq never receives or holds it.

<img src="../images/launcher-shop.webp" alt="A game's shop in the launcher" width="900">

## How it goes

```mermaid
sequenceDiagram
  participant L as Launcher
  participant G as Your Gateway
  participant P as PayPal or Stripe
  participant J as Game server
  L->>G: shop/orders (product, account)
  G->>P: creates a payment
  G-->>L: order and payment page
  L->>P: the player pays in their browser
  P->>G: signed webhook "paid"
  G->>J: gives the item
  L->>G: how is my order going?
  G-->>L: delivered
```

## The catalogue

`GET shop/catalogue` returns `{ categories, products, banners, search }`. A product:

```json
{
  "id": 1, "name": "Starter pack", "subtitle": "A good way to begin", "description": "Contents of the pack…",
  "image": "/gateway/v1/assets/<sha256>", "category": "Packs", "categoryId": 1,
  "paymentKind": "money", "provider": "stripe", "currency": "EUR", "priceMinor": 499, "originalPrice": 0,
  "token": null, "tokenQuantity": 0, "badge": "new", "featured": true, "endsAt": 0,
  "deliveries": [{ "handler": "item", "item": { "gid": 1001, "name": "Potion", "iconId": 1001 }, "quantity": 10 }]
}
```

- `priceMinor` is in **cents**: `499` = €4.99. Never use a decimal number for a price.
- `paymentKind` is `money` (real money) or `game` (in-game currency, described by `token` and `tokenQuantity`).
- `badge`: empty, `new`, `promo`, `limited`, `bestseller` or `exclusive`.
- `deliveries[].item.multicolor`: `true` when the item takes the character's colours. The launcher shows it with a badge.
- Always state clearly what the product contains, and the odds of each item if chance is involved.

<img src="../images/gateway-shop.webp" alt="The products in the manager" width="900">

### What is optional

| Field of a product | What it is for |
|---|---|
| `gallery` | More images for the product's page |
| `notice` | The text of the "Special offer" box |
| `originalPrice`, `endsAt` | The price before the sale, and its end in seconds |
| `second` | A second price, of the other kind: `{ paymentKind, provider, currency, priceMinor, token, tokenQuantity, ways }` |
| `ways` | The ways to pay: `[{ id, name, method }]`, the default one first |
| `token.onAccount` | `true`: the currency is on the account, no character to choose |

**Two prices.** With `second`, the player chooses between money and the game's currency. Their choice arrives in `pay`: `money` or `game`.

**Several ways to pay.** With at least two `ways`, the player chooses after **Buy**. `method` gives the icon: `card`, `google-pay`, `apple-pay`, `paypal` or `crypto`. The `id` is yours, for example `stripe:google-pay`: it comes back in `provider`. Check that it is one of those you offer.

**Categories**: `{ id, parentId, name, description, image, sortOrder }`. `parentId: 0` is a main category; another number makes it a subcategory.

**Banners**: `{ id, placement, categoryId, title, description, image, thumbnail, targetKind, targetId }`.

- `placement`: `carousel` (they scroll) or `banner` (alone);
- `categoryId`: where to show it, `0` for the shop's home page;
- `targetKind`: what a click opens, `article`, `category` or nothing, with its number in `targetId`.

### Search

The launcher receives the whole catalogue at once, shows it bit by bit as the player scrolls down, and searches the names itself. You have no search route to write. The bar is shown by default; answer `"search": false` to hide it, for example if your shop has few products.

## The order

`POST shop/orders` receives `{ productId, accountId, characterId, pay, provider }` and returns `{ order, error }`.

```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> paid: verified webhook
  pending --> expired
  pending --> failed
  paid --> delivered: item given
  paid --> delivery_failed: to retry
  delivery_failed --> delivered
  delivered --> refunded
  delivered --> disputed
  disputed --> charged_back
```

In the JSON, the names have a hyphen: `delivery-failed`, `charged-back`, and also `partially-refunded`. An order contains `orderId`, `productId`, `productName`, `gameAccountId`, `characterName`, `paymentKind`, `method`, `amountMinor`, `currency`, `tokenGid`, `tokenQuantity`, `status`, `checkoutUrl`, `error`, `createdAt` and `updatedAt`.

An important rule: **the launcher sends a product number, never a price.** The price is read from your database.

**A purchase started in the game.** If your game opens the payment through Zaap (`payCart`), the launcher asks `GET shop/game-carts/{cartId}`. Answer `{ productId, accountId }`, only to the player who owns that account: they then pay in the launcher.

## The webhook

It is the only proof of a payment. The player coming back to the "thank you" page is not one: they can open that address without paying.

For Stripe, the signature is checked on the **bytes received**, before reading the JSON:

```js
import crypto from "node:crypto"

export function stripeWebhookIsValid(header, bytes, secret, now = Date.now() / 1000) {
  const fields = String(header ?? "").split(",").map((c) => c.split("="))
  const t = Number(fields.find(([key]) => key === "t")?.[1])
  if (!t || Math.abs(now - t) > 300) return false
  const expected = crypto.createHmac("sha256", secret).update(`${t}.`).update(bytes).digest()
  return fields.filter(([key]) => key === "v1").some(([, value]) => {
    const received = Buffer.from(value ?? "", "hex")
    return received.length === expected.length && crypto.timingSafeEqual(received, expected)
  })
}
```

Then, in this order:

1. has the event already been handled? A provider often sends the same one twice. Answer `200` and stop;
2. does the order exist, with the **same amount** and the same currency?
3. set the order to `paid` and save it;
4. give the item, then set it to `delivered`.

For PayPal, check the event with their "verify webhook signature" API, or read the order back from them.

## Giving the item only once

Between "paid" and "delivered", a failure is always possible. Give each delivery a unique reference, for example `order-123-1`, and make your game server refuse a reference that was already used. You can then retry with no risk of giving twice.

Preferably deliver to a gift window or an account bank: writing to the inventory of a connected character often gets lost.

## Before opening sales

- Test with the provider's test keys, including a refund.
- Keep secret keys out of the repository and out of the logs.
- Plan what to do in a dispute: take the item back, block the account, or nothing.
- Find out about your obligations: terms of sale, refunds, VAT, underage players, and the right to sell this content.

## Player history

You can send the Hub a copy of each order, with the `transaction` message ([reference](19-api-reference.md#permanent-connection)). Players then find their purchases in their Pedbeq profile.

---

<!-- nav -->
[← 12 · Converting your content](12-converting-content.md) · [Contents](../README.md#table-of-contents) · [14 · Votes and leaderboards →](14-votes-and-leaderboards.md)
