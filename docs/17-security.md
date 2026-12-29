# 17 · Security

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/17-securite.md)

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
players.json
bans.json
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
- Ask for the current password before [changing it or deleting the account](08-accounts.md#changing-the-password-deleting-the-account).
- Offer [two-step verification](08-accounts.md#two-step-verification) on game accounts, and require it from your team.

## Administration

- Protect your administration interface with two-factor authentication.
- Never expose the database or the internal ports to the Internet.
- Record every sensitive action: who, what, when.
- Give each program its own SQL user, with as few rights as possible.

## Tickets

The [six checks](06-players-and-sessions.md#the-six-checks) are your game's front door. Test them with fake tickets: wrong signature, another game, expired ticket, ticket used twice. All four must give `401`.

## Your players' data

Pedbeq gives you an identifier and a nickname for each player, never their e-mail or their Pedbeq password. Everything else is what **you** collect, so it is your responsibility.

| What you probably keep | Advice |
|---|---|
| Pedbeq identifier, nickname, game accounts | Needed to play |
| Passwords | Only their hash |
| IP addresses | Useful against abuse. Delete them after a while, 30 to 90 days for example |
| Chat messages, logs | Same. Never a token or a password in a log |
| Shop orders | Your country's law often requires you to keep them for several years |
| Two-step secrets, payment keys | Encrypted, with the key outside the database |

- **Collect little.** Data you do not have cannot be stolen.
- **Say it.** On your documentation page, write what you keep, why, how long, and how to contact you.
- **Limit access.** A moderator does not need to see IP addresses or orders.
- **Answer deletion requests.** Check who is asking, delete the game accounts, then the link, the IP addresses and the messages. Keep only what the law requires.
- **If data leaks**: close the door, change the secrets, then warn your players quickly and honestly.

> A Pedbeq account being deleted does not delete anything on your server. And `forget-players` only means "close their sessions": it is not a deletion request.

If you have players in Europe, the GDPR applies, even to a free server. This page is not legal advice.

## Backups

At least one backup per day, with a copy on **another machine**. This script for a Linux server does it all:

```bash
#!/usr/bin/env bash
# file: backup.sh
set -euo pipefail   # any error stops everything: never a half backup taken for a good one
umask 077           # files readable by this user only

GATEWAY=${GATEWAY:-/opt/mygame/gateway}
DATABASE=${DATABASE:-mygame}
FOLDER=${FOLDER:-/var/backups/mygame}
REMOTE=${REMOTE:-offsite:mygame-backups}      # a destination set up with "rclone config"
KEY=${KEY:-/root/backup-key.txt}
DAYS=${DAYS:-14}

name=$(date +%Y-%m-%d_%H%M).tar.gz.enc
work=$(mktemp -d)
trap 'rm -rf "$work"' EXIT
mkdir -p "$FOLDER"

# 1. The database, without stopping the game (InnoDB tables), then the Gateway without the large client files
mysqldump --single-transaction --routines --events "$DATABASE" > "$work/database.sql"
tar -C "$GATEWAY" --exclude=./storage/bundles -cf "$work/gateway.tar" .

# 2. Compressed and encrypted, then read again: a file that cannot be opened is not a backup
tar -C "$work" -cz database.sql gateway.tar | openssl enc -aes-256-cbc -pbkdf2 -iter 600000 -salt -pass "file:$KEY" -out "$work/$name"
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -pass "file:$KEY" -in "$work/$name" | tar -tz > /dev/null
mv "$work/$name" "$FOLDER/$name"

# 3. A copy elsewhere, then the old local ones go
rclone copy "$FOLDER/$name" "$REMOTE"
find "$FOLDER" -name '*.tar.gz.enc' -mtime +"$DAYS" -delete
echo "OK $name"
```

### Set it up

```sh
sudo sh -c 'umask 077; openssl rand -hex 32 > /root/backup-key.txt'   # 1. the encryption key
sudo rclone config                                                    # 2. the remote destination
sudo install -m 700 backup.sh /usr/local/bin/backup.sh
sudo /usr/local/bin/backup.sh                                         # 3. a first run by hand
echo '15 4 * * * root /usr/local/bin/backup.sh' | sudo tee /etc/cron.d/mygame-backup   # 4. every night at 4:15
```

- **Copy the key somewhere else**, for example in your password manager. If the server burns down with it, your backups can no longer be opened.
- Put the database login in `/root/.my.cnf` (section `[mysqldump]`), never on the command line: other users of the machine could see it.
- With MariaDB, the command may be called `mariadb-dump`.
- The script does not clean the remote destination. Set an expiry rule there, for example 60 days.
- The client files are left out because they are large: keep the original game folder, and [rebuild the version](10-releases.md) from it.

### Restore, before you need to

Until you have done it, you do not know whether it works. Once a month, in a **test** database:

```sh
mkdir restore
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -pass file:/root/backup-key.txt -in 2026-12-28_0415.tar.gz.enc | tar -xz -C restore
mysql -e "CREATE DATABASE restore_test"
mysql restore_test < restore/database.sql
```

Look at the date of the last character created, then delete the test database and the `restore` folder: they contain everything. Also check now and then that last night's file has arrived: a backup that stopped three months ago makes no noise.

---

<!-- nav -->
[← 16 · Joining the directory](16-publishing.md) · [Contents](../README.md#table-of-contents) · [18 · Troubleshooting and questions →](18-troubleshooting.md)
