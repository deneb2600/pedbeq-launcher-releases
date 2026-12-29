# 03 · Putting your Gateway online

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/03-heberger.md)

The launcher must be able to reach your Gateway at a public HTTPS address. The simplest way: your program listens in HTTP on the machine, and a proxy takes care of the certificate.

```mermaid
flowchart LR
  A[Launcher] -- HTTPS 443 --> B[Proxy: Caddy or nginx]
  B -- local HTTP 8080 --> C[Your Gateway]
```

> **Watch out for port 443.** Many Dofus 2 servers already use it for the game. In that case, use another port for the Gateway (for example `https://gateway.mygame.example:8443`) or another IP address.

## 1. The domain

Create a DNS `A` record: `gateway.mygame.example` → your machine's IP address.

## 2. The proxy

**Caddy** gets and renews the certificate by itself:

```caddyfile
gateway.mygame.example {
    reverse_proxy 127.0.0.1:8080
}
```

**nginx**, with a certificate already in place:

```nginx
server {
    listen 443 ssl;
    server_name gateway.mygame.example;
    ssl_certificate     /etc/letsencrypt/live/gateway.mygame.example/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/gateway.mygame.example/privkey.pem;

    client_max_body_size 1m;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_buffering off;   # large downloads go straight through
    }
}
```

For your first certificate attempts, use Let's Encrypt's test mode ("staging"). The real one limits the number of requests.

## 3. The player's IP address

Behind a proxy, your program sees the proxy's address. It must read the player's address from a header, but **only if the request really comes from the proxy**. Otherwise anyone can make up an address and avoid your limits.

```js
function playerIp(req) {
  const direct = req.socket.remoteAddress
  const viaProxy = direct === "127.0.0.1" || direct === "::1" || direct === "::ffff:127.0.0.1"
  return viaProxy ? (req.headers["x-forwarded-for"] ?? direct) : direct
}
```

## 4. With Cloudflare

- The player's address is in `CF-Connecting-IP`. Trust it only if your port is open to Cloudflare's addresses **alone**.
- Choose the "Full (strict)" SSL mode.
- Cloudflare accepts only certain HTTPS ports, including `443` and `8443`.
- Turn off challenge pages on `/gateway/`: the launcher is not a browser and cannot answer them.
- The game port does not go through Cloudflare's web proxy. Put it on another name, without the proxy.

## 5. What the firewall must open

| Port | For whom |
|---|---|
| Gateway HTTPS (443 or 8443) | Everyone, or only Cloudflare |
| Game connection port | Players |
| 80 | Only if your certificate needs it |
| Database, local 8080, administration | **Nobody** from outside |

The permanent connection to the Hub starts from your Gateway: it needs no open port, only outgoing HTTPS.

## In Pedbeq's Gateway

The public address is set in **Réglages → Adresses** (Settings → Addresses).

<img src="../images/gateway-addresses.webp" alt="The Gateway public address setting" width="900">

## Check

From another network, for example a phone on mobile data, open `https://gateway.mygame.example/gateway/v1/health`. You should see:

```json
{ "ok": true, "version": "1.0.0", "protocol": 1 }
```

**The public address is your game's identity.** If you change machines, keep the same address and the same Pedbeq account: when you pair again, you get your page and your players back.

---

<!-- nav -->
[← 02 · Getting started](02-getting-started.md) · [Contents](../README.md#table-of-contents) · [04 · The small example Gateway →](04-build-your-gateway.md)
