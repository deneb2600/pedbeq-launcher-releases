# 03 · Mettre son Gateway en ligne

[<img src="../../images/flags/en.svg" width="20" height="14" alt=""> English](../03-hosting.md) · <img src="../../images/flags/fr.svg" width="20" height="14" alt=""> **Français**

Le launcher doit pouvoir joindre ton Gateway par une adresse publique en HTTPS. Le plus simple : ton programme écoute en HTTP sur la machine, et un proxy s'occupe du certificat.

```mermaid
flowchart LR
  A[Launcher] -- HTTPS 443 --> B[Proxy : Caddy ou nginx]
  B -- HTTP local 8080 --> C[Ton Gateway]
```

> **Attention au port 443.** Beaucoup de serveurs Dofus 2 l'utilisent déjà pour le jeu. Dans ce cas, prends un autre port pour le Gateway (par exemple `https://gateway.monjeu.example:8443`) ou une autre adresse IP.

## 1. Le domaine

Crée un enregistrement DNS `A` : `gateway.monjeu.example` → l'adresse IP de ta machine.

## 2. Le proxy

**Caddy** obtient et renouvelle le certificat tout seul :

```caddyfile
gateway.monjeu.example {
    reverse_proxy 127.0.0.1:8080
}
```

**nginx**, avec un certificat déjà en place :

```nginx
server {
    listen 443 ssl;
    server_name gateway.monjeu.example;
    ssl_certificate     /etc/letsencrypt/live/gateway.monjeu.example/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/gateway.monjeu.example/privkey.pem;

    client_max_body_size 1m;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_buffering off;   # les gros téléchargements partent directement
    }
}
```

Pour tes premiers essais de certificat, utilise le mode de test (« staging ») de Let's Encrypt. Le vrai limite le nombre de demandes.

## 3. L'adresse IP du joueur

Derrière un proxy, ton programme voit l'adresse du proxy. Il doit lire celle du joueur dans un en-tête, mais **seulement si la demande vient bien du proxy**. Sinon, n'importe qui peut inventer son adresse et éviter tes limites.

```js
function ipDuJoueur(req) {
  const direct = req.socket.remoteAddress
  const viaProxy = direct === "127.0.0.1" || direct === "::1" || direct === "::ffff:127.0.0.1"
  return viaProxy ? (req.headers["x-forwarded-for"] ?? direct) : direct
}
```

## 4. Avec Cloudflare

- L'adresse du joueur est dans `CF-Connecting-IP`. Ne lui fais confiance que si ton port est ouvert **uniquement** aux adresses de Cloudflare.
- Choisis le mode SSL « Full (strict) ».
- Cloudflare n'accepte que certains ports HTTPS, dont `443` et `8443`.
- Désactive les pages de vérification (« challenge ») sur `/gateway/` : le launcher n'est pas un navigateur et ne peut pas y répondre.
- Le port du jeu ne passe pas par le proxy web de Cloudflare. Mets-le sur un autre nom, sans proxy.

## 5. Ce que doit ouvrir le pare-feu

| Port | Pour qui |
|---|---|
| HTTPS du Gateway (443 ou 8443) | Tout le monde, ou seulement Cloudflare |
| Port de connexion du jeu | Les joueurs |
| 80 | Seulement si ton certificat en a besoin |
| Base de données, 8080 local, administration | **Personne** depuis l'extérieur |

La connexion permanente vers le Hub part de ton Gateway : elle ne demande aucun port ouvert, seulement une sortie en HTTPS.

## Dans le Gateway de Pedbeq

L'adresse publique se règle dans **Réglages → Adresses**.

<img src="../../images/gateway-addresses.webp" alt="Le réglage de l'adresse publique du Gateway" width="900">

## Vérifier

Depuis un autre réseau, par exemple un téléphone en 4G, ouvre `https://gateway.monjeu.example/gateway/v1/health`. Tu dois voir :

```json
{ "ok": true, "version": "1.0.0", "protocol": 1 }
```

**L'adresse publique est l'identité de ton jeu.** Si tu changes de machine, garde la même adresse et le même compte Pedbeq : en reliant de nouveau, tu retrouves ta page et tes joueurs.

---

<!-- nav -->
[← 02 · Par où commencer](02-demarrer.md) · [Sommaire](../../README.fr.md#sommaire) · [04 · Le petit Gateway d'exemple →](04-creer-son-gateway.md)
