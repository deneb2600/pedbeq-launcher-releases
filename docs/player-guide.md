# Player guide

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/guide-du-joueur.md)

Installing the launcher, creating your account, choosing the right quality, and what to do when something goes wrong.

- [Install the launcher](#install-the-launcher)
- [Your Pedbeq account](#your-pedbeq-account)
- [Points, levels and badges](#points-levels-and-badges)
- [Playing with several accounts](#playing-with-several-accounts)
- [Shop](#shop)
- [Vote & win](#vote--win)
- [Games & prizes](#games--prizes)
- [Graphics quality and settings](#graphics-quality-and-settings)
- [Privacy and reporting](#privacy-and-reporting)
- [Questions and problems](#questions-and-problems)

## Install the launcher

It is free. You need Windows 10 or 11, macOS 12 or newer, or a 64-bit Linux.

| Your computer | File |
|---|---|
| Windows | [PedbeqLauncher-Setup.exe](https://github.com/deneb2600/pedbeq-launcher-releases/releases/latest/download/PedbeqLauncher-Setup.exe) |
| Mac with an Apple chip (M1 or newer) | [PedbeqLauncher-mac-arm64.dmg](https://github.com/deneb2600/pedbeq-launcher-releases/releases/latest/download/PedbeqLauncher-mac-arm64.dmg) |
| Mac with an Intel processor | [PedbeqLauncher-mac-x64.dmg](https://github.com/deneb2600/pedbeq-launcher-releases/releases/latest/download/PedbeqLauncher-mac-x64.dmg) |
| Debian, Ubuntu, Linux Mint | [PedbeqLauncher-linux-x86_64.deb](https://github.com/deneb2600/pedbeq-launcher-releases/releases/latest/download/PedbeqLauncher-linux-x86_64.deb) |
| Fedora, openSUSE, RHEL | [PedbeqLauncher-linux-x86_64.rpm](https://github.com/deneb2600/pedbeq-launcher-releases/releases/latest/download/PedbeqLauncher-linux-x86_64.rpm) |
| Any other Linux | [PedbeqLauncher-linux-x86_64.AppImage](https://github.com/deneb2600/pedbeq-launcher-releases/releases/latest/download/PedbeqLauncher-linux-x86_64.AppImage) |

Not sure about your Mac? Open the Apple menu, then **About This Mac**: it says "Chip" or "Processor Intel".

> **Your system will warn you the first time.** The launcher does not have a paid publisher certificate from Microsoft or Apple yet. Download it only from this page or from [pedbeq.com](https://pedbeq.com).

### Windows

1. Double-click `PedbeqLauncher-Setup.exe`.
2. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**.
3. The launcher installs without any question or administrator rights, then opens.

### Mac

1. Open the `.dmg` file and drag Pedbeq Launcher onto the **Applications** folder.
2. Open it. macOS blocks the first launch: click **Done**.
3. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.

If macOS says the app is "damaged", it is still that same block. Run this in Terminal, then open the launcher again:

```sh
xattr -cr "/Applications/Pedbeq Launcher.app"
```

### Linux

In the folder of the file you downloaded:

```sh
# Debian, Ubuntu, Linux Mint
sudo apt install ./PedbeqLauncher-linux-x86_64.deb

# Fedora, RHEL (on openSUSE: zypper install)
sudo dnf install ./PedbeqLauncher-linux-x86_64.rpm

# AppImage: nothing to install
chmod +x PedbeqLauncher-linux-x86_64.AppImage
./PedbeqLauncher-linux-x86_64.AppImage
```

If the AppImage does not open, install `libfuse2` (`libfuse2t64` on Ubuntu 24.04).

### Updates

| System | What happens |
|---|---|
| Windows | The launcher downloads its update, warns you if a game is open, then restarts by itself |
| Mac and Linux | It tells you and opens the download. Install the new version like the first time |

Games update separately, and only the pieces that changed are downloaded.

### Uninstall

- **Windows**: Settings → Apps → Pedbeq Launcher → Uninstall.
- **Mac**: drag Pedbeq Launcher from Applications to the Trash.
- **Linux**: delete the AppImage, or `sudo apt remove pedbeq-launcher`, or `sudo dnf remove pedbeq-launcher`.

To free disk space, uninstall your games first, from each game's settings.

## Your Pedbeq account

There are two kinds of account. Mixing them up is the most common mistake.

| | Pedbeq account | Game account |
|---|---|---|
| Used for | Signing in to the launcher, chat, friends, profile | Playing on one server |
| How many | One for everything | One or more per server |
| Who keeps it | Pedbeq | That server's team |
| Where | The launcher's first screen | The game's **Accounts** tab |

### Create it

**With an e-mail:** choose a nickname and a password of at least 8 characters, then type the 6-digit code you receive. It works for 15 minutes, and you can ask for another one after a minute. Throwaway addresses are refused.

**With Google or Discord:** one click, no password. Your nickname is made from your first name there; you can change it in **Profile → Settings → Profile**, once every 30 days.

If your e-mail already has a Pedbeq account, sign in with your password first, then link Google or Discord in the security settings.

### Protect it

Everything is in **Profile → Settings → Security**.

<img src="../images/launcher-security.webp" alt="The security settings of a Pedbeq account" width="900">

- **Two-step verification**: a code from your phone on top of the password. Keep the 8 recovery codes away from your PC.
- **Ways to sign in**: link Google or Discord. You always need at least one way in.
- **Password**: changing it signs out your other devices.

In **Sessions**, you see every signed-in device and can sign out those you do not recognise.

Game accounts have their own two-step verification: [see the presentation page](../README.md#two-step-verification-for-each-game-account).

### Forgotten password

1. On the sign-in screen, click **Forgot your password?**
2. Type your e-mail, then the code you receive. With two-step verification on, its code is asked for too.
3. Choose a new password. All your devices are signed out.

**No longer have access to your e-mail?** With two-step verification on, your nickname and one recovery code are enough.

### Delete it

**Profile → Settings → Security → Delete the account.** It is erased after 7 days; until then you can cancel.

- Your profile, points, badges, cosmetics, friends and linked logins are erased. Messages you wrote in the chat remain, under an anonymous name.
- If you created a game that is still listed, withdraw it first.
- **Your game accounts are not deleted**: they belong to each server. Delete them first from each game's **Accounts** tab, while you can still sign in.

## Points, levels and badges

Your Pedbeq account earns points, the same for every server:

- by opening Pedbeq each day;
- by playing;
- by talking in the chat;
- by voting for Pedbeq;
- by inviting a player, once they reach level 2.

**Profile → My points** shows how much each one gives, and the daily limit when there is one. Points raise your level and your place in the leaderboard. They can also be spent on **cosmetics** for your profile: spending does not lower your level.

**Badges** reward what you do. **My badges** says how to get the ones you are missing.

During the festivities, a small village decorates the Pedbeq page: each house is an online player. A button hides it.

## Playing with several accounts

Start a second account from the **Accounts** tab: it opens in a new tab of the same window. You can put two tabs side by side, or move one out into its own window.

Each server sets how many accounts can be open at the same time. If you reach that number, close one account before opening another.

## Shop

Each server chooses what it opens: if the **Shop**, **Vote & win** or **Games & prizes** tab is missing, it is not a problem with your launcher.

- **Search**: type a name in the search bar, above the categories. Only the matching products are shown. A server can remove this bar.
- **A product**: click it to see what it contains before paying.
- **Two prices**: some products can be paid with money or with the game's currency. You choose when buying.
- **Paying**: depending on the server, by bank card, Google Pay, Apple Pay or PayPal. The payment opens in your browser, then the launcher updates by itself.
- **A colour badge**: the item takes your character's colours.

Your orders are in **Profile → My purchases**.

## Vote & win

1. Pick the game account that receives the reward.
2. Click **Vote**: the vote site opens in your browser. If it asks for a code, it is already copied: paste it.
3. Come back to the launcher. Your vote is checked and the reward goes to your account.

A countdown tells you when you can vote again. Depending on the server, you also find:

| | What it is |
|---|---|
| **Surprise chest** | A reward drawn at random, to open after your vote |
| **Streak** | Voting several days in a row gives extra rewards. A **shield** saves your streak if you miss a day |
| **Server goal** | Every player's votes add up: each step rewards those who voted enough, with their next vote |
| **Podium of the month** | The month's best voters win a prize, given with their first vote of the next month |

## Games & prizes

Four games where you spend **tickets** to win prizes in the game.

<img src="../images/launcher-lottery.webp" alt="The Games & prizes tab: the wheel, the prizes and their chances" width="900">

### How to play

1. **Earn tickets** by voting for that server. The **Vote** button at the top says how many a vote gives.
2. **Pick the game account** that receives the prizes.
3. **Pick a game** and look at **The prizes**: each one is listed with its chance.
4. **Play.** Your prize goes straight to the account you picked.

| Game | Cost | How to win |
|---|---|---|
| **The wheel** | 1 ticket | Click the centre. Each slice is as wide as its real chance |
| **Scratch card** | 1 ticket | Scratch with the mouse, or click **Scratch it all**. Three matching pictures: you win that prize |
| **Jackpot** | 1 turn | Trade tickets for turns, then pull the lever. Three matching pictures on the golden line: you win |
| **Grand draw** | 1 ticket per chance | One prize and a single winner every week. Put several tickets in to raise your chances, up to the limit shown |

The more jackpot turns you take at once, the more you get: on Arcana, 1 ticket gives 2, 5 tickets give 11 and 10 tickets give 23.

### What you may see

| On screen | What it means |
|---|---|
| **1 free ticket**, **1 free turn** | No prize, but you get back what you played |
| **No prize** | No luck this time |
| **Sold out** | This prize has been won enough for now. It may come back |
| A gift at the top of the tab | The server's team offers you tickets. It can be taken once |
| "Your prize is kept" | The game server is not answering. Your prize will arrive by itself, you have nothing to do |

### Finding your winnings

**Profile → My winnings** keeps your prizes, your gifts and your vote rewards. **Delivered**: it is on your game account. **Waiting**: it is on its way.

### Common questions

**Does my PC or the way I play change the result?** No. The server draws the result before the animation. Pulling the lever harder or clicking at the right moment changes nothing.

**I have not won for a long time, do my chances go up?** No. Each turn is independent, and 1% does not mean "one prize every 100 turns".

**Can I buy tickets?** No, they are earned by voting or received as a gift.

**Do my tickets work on another server?** No, each server has its own. They belong to your Pedbeq account: all your game accounts on that server share them.

**I won the grand draw, what should I do?** Nothing: the prize goes to the account you picked when you put your tickets in.

**My prize is not arriving.** Look at **My winnings**. If it says **Delivered** but you cannot find it, contact that server's team with the name of the prize and the time.

### Red dots

A red dot shows what is new or waiting for you, such as a vote you can cast or a gift.

## Graphics quality and settings

At the first start, the launcher looks at your PC and recommends a quality.

<img src="../images/launcher-quality.webp" alt="Choosing the graphics quality" width="900">

| Choice | For | What it does |
|---|---|---|
| **Low-end PC** | 4 GB of RAM or less, built-in or older graphics | Smoothness first: no animations or heavy effects |
| **Mid-range PC** | 8 GB of RAM, recent graphics | Animations, without the heaviest effects |
| **High-end PC** | 16 GB of RAM or more, powerful graphics card | Every effect |

- **For everything**: **Settings → Graphics quality → Change**.
- **For one game**: that game's settings, **Graphics** page.
- The change applies the next time the game starts. A game may ignore this choice if its creator does not support it.
- On a PC with two graphics cards, the same window lets you choose the one used by games.

Other useful settings:

| Setting | Use |
|---|---|
| **Language** | The launcher's, and the game's if it has that language |
| **Download speed** | Maximum, up to 5 MB/s, or up to 1.5 MB/s to keep the connection free |
| **Performance mode**, **Reduce motion** | A lighter interface |
| **Games folder** | Where new games are installed |

## Privacy and reporting

### What others see

| You want to | Where |
|---|---|
| Appear offline to others | **Profile → Settings → Social**, status **Offline** |
| Hide your games | Same page, **Hide "My games" on my profile** |
| Choose what Discord shows | **Profile → Settings → Discord presence** |
| Stop pop-ups while playing | **Profile → Settings → Notifications**, **Do not disturb while I play** |

### What a server receives

When you open a game, its server receives your Pedbeq nickname and an identifier. It does **not** receive your e-mail or your Pedbeq password. Like any site you visit, it sees your IP address.

The game account's password goes to that server. **Use a different password on every server**, and never your Pedbeq one.

### Block or report

| | How |
|---|---|
| A message | Open its menu, then **Report**. A copy of the message goes to the Pedbeq team |
| A person | Open the menu on their name, then **Report** or **Block**. Blocking stops private messages between you |
| A game | On its page, **Report this game**. Once a day per game |

<img src="../images/launcher-report.webp" alt="Reporting a game" width="900">

Explain in a few words what happened: a precise report is handled better. The game's creator learns that the game was reported and why, not by whom.

For a problem **inside** a game (cheating, insults, lost item), contact that server's team, on its **Help & FAQ** tab. Pedbeq does not see what happens there.

## Questions and problems

**I am not receiving the code by e-mail.** Look in your spam folder and check the address. After a minute, ask for another code: the previous one then stops working.

**I forgot a game account's password.** Contact that server's team: Pedbeq does not know this password. You can still click **Play** if the account is already in your launcher.

**A game says "Unavailable".** Its creator has not published it for your system. Hover the button to see which one is missing.

**The download stopped.** Click **Resume**: it carries on from where it was. Also check the free space on your disk.

**The game closes when it starts.** Open the game's settings and click **Repair**: every file is checked, and only the damaged ones are downloaded again. If it still closes, try a lower quality.

**The game is slow.** Choose a lower quality for that game, and check which graphics card it uses.

**The game is offline or under maintenance.** Its team stopped it or is working on it: you can play once it is back. Look at the game's news or its Discord.

**I paid but received nothing.** Look at **Profile → My purchases**. The money goes to the game's creator, not to Pedbeq: contact that server's team with the date and the name of the item.

**I cannot find a server in Discover.** It may not be listed. Ask its team for its address or its `pedbeq://` link.

**A server banned me.** The reason is shown on the game's page. Only that server's team can lift it; your other games are not affected.

**Is my antivirus or Windows warning normal?** The unknown publisher warning is. If your antivirus names a specific threat, do not force it: delete the file and download it again from the official page.

---

[← Presentation and contents](../README.md#table-of-contents)
