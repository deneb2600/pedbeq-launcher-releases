# 17 · Security

**English** · [Français](fr/17-securite.md)

## What must stay secret

| Item | If someone gets it |
|---|---|
| `gateway-key.pem` | They pass for your Gateway and sign versions in your place |
| PayPal and Stripe keys, webhook secrets | They create fake payments or refunds |
| Database passwords | They read and change everything |
| Backups | The same as the database |

Add them to your `.gitignore` **before** your first commit:

```gitignore
gateway-key.pem
pairing.json
.env
storage/
*.sql
```

A secret sent to GitHub once is lost, even if deleted afterwards: change it.

**If your Gateway key is stolen**: stop the Gateway, delete `gateway-key.pem`, then [pair again](05-link-to-pedbeq.md) at the same address. A new key replaces the old one, which is then refused. After that, rebuild your version to sign it with the new key.

## On every route

- [ ] check the session, then **who owns** the requested account;
- [ ] limit the size of the body received;
- [ ] use prepared SQL queries, never assembled text;
- [ ] never return an internal error as it is: it can reveal a path or a query.

## Limiting attempts

| Action | Reasonable starting limit |
|---|---|
| Game account password | 5 attempts in 10 minutes, per account **and** per IP address |
| Two-step code of a game account | 5 wrong codes in 10 minutes, per account |
| Account creation | 5 per hour per IP address |
| Refused tickets | 20 in 10 minutes per IP address |

A limit per address alone is not enough: an attacker has many. And return the same message for "unknown account" and "wrong password".

## Passwords

- Hash with scrypt, bcrypt or Argon2. MD5 and SHA-1 alone do not protect.
- Never write them to a log, even during a test.
- Offer [two-step verification](08-accounts.md#two-step-verification) on game accounts, and require it from your team.

## Administration

- Protect your administration interface with two-factor authentication.
- Never expose the database or the internal ports to the Internet.
- Record every sensitive action: who, what, when.
- Give each program its own SQL user, with as few rights as possible.

## Tickets

The [six checks](06-players-and-sessions.md#the-six-checks) are your game's front door. Test them with fake tickets: wrong signature, another game, expired ticket, ticket used twice. All four must give `401`.

## Backups

At least one backup per day, with a copy on **another machine**. Restore one from time to time: until you have done it, you do not know whether it works.

---

<!-- nav -->
[← 16 · Joining the directory](16-publishing.md) · [Contents](../README.md#table-of-contents) · [18 · Troubleshooting and questions →](18-troubleshooting.md)
