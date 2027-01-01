# Games & prizes

<img src="../images/flags/en.svg" width="20" height="14" alt=""> **English** · [<img src="../images/flags/fr.svg" width="20" height="14" alt=""> Français](fr/jeux-et-lots.md)

A tab of your game where players spend the tickets they earned by voting. It gives them a reason to vote every day, and you choose everything: the games, the prizes and their chances.

<img src="../images/launcher-lottery.webp" alt="The Games & prizes tab: the wheel, the prizes and their chances" width="900">

The launcher draws the games, the animations and the sounds. Your Gateway decides the result and gives the prizes.

| Game | Identifier | What the player does | What it costs |
|---|---|---|---|
| The wheel | `wheel` | They spin it. Each slice is as wide as its real chance | 1 ticket |
| Scratch card | `scratch` | They scratch with the mouse. Three matching pictures: a win | 1 ticket |
| Jackpot | `slots` | They pull the lever. Three matching pictures on the golden line: a win | 1 turn, traded for tickets |
| Grand draw | `draw` | They put tickets in. A single winner every week | 1 ticket per chance |

You can open only one game or all four.

## How it goes

```mermaid
sequenceDiagram
  participant L as Launcher
  participant G as Your Gateway
  participant J as Game server
  L->>G: lottery
  G-->>L: games, prizes, chances, the player's tickets
  L->>G: lottery/play (account, game, version)
  G->>G: takes the ticket, draws the result, records it
  G->>J: gives the prize, with a unique reference
  G-->>L: result and tickets left
  L->>L: plays the animation that leads to that result
```

The tab appears when `GET lottery` answers `open: true`. With `404` or `{ "open": false }`, it does not exist.

## Decide before opening

1. **How many tickets per vote?** One is enough: a ticket is worth one spin of the wheel or two jackpot turns.
2. **Which prizes?** Many small useful ones, a few nice ones, one or two big ones. Avoid what breaks your economy or gives an advantage in fights.
3. **Which chances?** Count generously: with 300 votes a day and a prize at 1%, you give about 3 a day, so 90 a month.
4. **What happens on a loss?** A small gift (a free ticket or turn) softens it. More than 20% of gifts makes sessions much longer.
5. **Which prize for the grand draw?** The finest one: there is only one a week.

## The example

This file completes the [small Gateway](04-build-your-gateway.md). It opens all four games, draws the results, gives the prizes and retries those that did not go through.

```js
// file: lottery.mjs
import crypto from "node:crypto"
import { banReason } from "./bans.mjs"
import * as game from "./game.mjs"
import { readJson, writeJson } from "./settings.mjs"

// ─── Yours to choose ───
const OPEN = true // false: the tab disappears
const TICKETS_PER_VOTE = 1
const PACKS = [{ tickets: 1, turns: 2 }, { tickets: 5, turns: 11 }, { tickets: 10, turns: 23 }] // jackpot turns
const MAX_IN_DRAW = 10 // tickets of one player in the same draw

/** image: "/gateway/v1/assets/<sha256>", no background. big: a top prize, highlighted. gives: what the game account receives.
    Do not delete a prize already won: take it out of the games. */
const PRIZES = {
  1: { name: "10 potions", image: "", big: false, gives: { item: 1001, quantity: 10 } },
  2: { name: "Rare hat", image: "", big: false, gives: { item: 2002, quantity: 1 } },
  3: { name: "Golden mount", image: "", big: true, gives: { item: 3003, quantity: 1 } },
}
/** Chances in percent, two decimals at most. gift: a free ticket (or turn). The rest wins nothing. */
const GAMES = {
  wheel: { prizes: { 1: 25, 2: 8, 3: 1 }, gift: 12 },
  scratch: { prizes: { 1: 20, 2: 6, 3: 0.5 }, gift: 15 },
  slots: { prizes: { 1: 12, 2: 3, 3: 0.25 }, gift: 15 },
}
const WEEK = 7 * 86400
const FIRST = Date.UTC(2027, 0, 3, 19) / 1000 // a Sunday at 19:00 UTC, then every week
const DRAW_PRIZES = [3, 2] // week after week, then round again
const GIFTS = [{ id: 1, name: "Christmas gift", title: "Happy holidays!", text: "A gift from the whole team.", tickets: 3, theme: "noel" }]

/** Replace with your game server. It must ignore a reference it already received, without an error. If nothing was given, this function must fail. */
async function give(accountId, gives, reference) {
  console.log(`To give to account ${accountId}: ${gives.quantity} × item ${gives.item} (${reference})`)
}

// ─── The engine ───
const state = readJson("lottery.json", { players: {}, plays: [], entries: {}, draws: [] })
const save = () => writeJson("lottery.json", state)
const now = () => Math.floor(Date.now() / 1000)
const no = (code, httpStatus = 400) => ({ httpStatus, code, refused: code })
const playerOf = (pedbeqId) => (state.players[pedbeqId] ??= { tickets: 0, turns: 0, gifts: [] })
const show = (id) => ({ id: Number(id), name: PRIZES[id].name, image: PRIZES[id].image, big: PRIZES[id].big })
const giftFor = (me) => GIFTS.find((c) => !me.gifts.some((taken) => taken.id === c.id)) ?? null

function linesOf(name) {
  const l = Object.entries(GAMES[name].prizes).map(([id, chance]) => ({ kind: "prize", prize: show(id), chance, soldOut: false }))
  if (GAMES[name].gift) l.push({ kind: "gift", prize: null, chance: GAMES[name].gift, soldOut: false })
  const rest = Math.round((100 - l.reduce((t, x) => t + x.chance, 0)) * 100) / 100
  if (rest < 0) throw new Error(`The chances of ${name} go over 100%`)
  return rest > 0 ? [...l, { kind: "nothing", prize: null, chance: rest, soldOut: false }] : l
}
/** Changes as soon as a prize or a chance changes. */
const versionOf = (name) => crypto.createHash("sha256").update(JSON.stringify(linesOf(name))).digest("hex").slice(0, 12)

const nextDraw = () => FIRST + Math.max(0, Math.floor((now() - FIRST) / WEEK) + 1) * WEEK
const drawPrize = (at) => DRAW_PRIZES[((at - FIRST) / WEEK) % DRAW_PRIZES.length]

function record(pedbeqId, accountId, game, kind, prize = 0) {
  const p = { id: state.plays.length + 1, pedbeqId, accountId, game, at: now(), kind, prize, delivered: false }
  state.plays.push(p)
  return p
}
const showPlay = (p) => ({ id: p.id, game: p.game, at: p.at, kind: p.kind, prize: p.prize ? show(p.prize) : null, delivered: p.delivered })

const busy = new Set()
async function deliver(p) {
  if (p.kind !== "prize" || p.delivered || busy.has(p.id)) return
  busy.add(p.id)
  try {
    await give(p.accountId, PRIZES[p.prize].gives, "prize-" + p.id)
    p.delivered = true
    save()
  } catch (e) { console.error(`Prize ${p.id} not given, trying again in a minute:`, e.message) } finally { busy.delete(p.id) }
}

const ACTIONS = {
  async play(s, me, { accountId, game, version }) {
    if (!Object.hasOwn(GAMES, game)) return no("lottery-closed")
    if (version !== versionOf(game)) return no("lottery-changed", 409)
    const cost = game === "slots" ? "turns" : "tickets"
    if (me[cost] < 1) return no("not-enough-" + cost)
    let roll = crypto.randomInt(10_000)
    const outcome = linesOf(game).find((l) => (roll -= Math.round(l.chance * 100)) < 0)
    if (outcome.kind !== "gift") me[cost]-- // a gift gives back what the turn cost
    const play = record(s.pedbeqId, accountId, game, outcome.kind, outcome.prize?.id)
    save() // the ticket and the result together, BEFORE giving the prize
    await deliver(play)
    return { play: showPlay(play) }
  },
  turns(s, me, { tickets }) {
    const pack = PACKS.find((p) => p.tickets === tickets)
    if (!pack) return no("no-such-pack")
    if (me.tickets < tickets) return no("not-enough-tickets")
    me.tickets -= tickets
    me.turns += pack.turns
    save()
  },
  draw(s, me, { accountId, version }) {
    const at = nextDraw()
    if (version !== String(at)) return no("lottery-changed", 409)
    const entry = (state.entries[at] ??= {})[s.pedbeqId] ?? { tickets: 0 }
    if (entry.tickets >= MAX_IN_DRAW) return no("draw-full", 409)
    if (me.tickets < 1) return no("not-enough-tickets")
    me.tickets--
    state.entries[at][s.pedbeqId] = { name: s.name, accountId, tickets: entry.tickets + 1 }
    save()
  },
  gift(s, me, { giftId }) {
    const c = giftFor(me)
    if (c?.id !== giftId) return no("no-such-gift")
    me.tickets += c.tickets
    me.gifts.push({ id: c.id, at: now() })
    save()
  },
}

/** POST lottery/{play|turns|draw|gift} */
export async function act(s, action, body) {
  if (!OPEN) return no("lottery-closed")
  if (!game.owned(s.pedbeqId, body.accountId)) return game.NOT_YOURS
  const me = playerOf(s.pedbeqId)
  const r = (await ACTIONS[action](s, me, body)) ?? { play: null }
  return r.refused ? r : { tickets: me.tickets, turns: me.turns, ...r }
}

/** GET lottery */
export function view(s) {
  if (!OPEN) return { open: false }
  const me = playerOf(s.pedbeqId)
  const at = nextDraw()
  return {
    open: true, title: "Games & prizes", lead: "Vote, earn tickets and try your luck.", image: "", logo: "",
    tickets: me.tickets, turns: me.turns, ticketsPerVote: TICKETS_PER_VOTE, packs: PACKS,
    games: Object.keys(GAMES).map((id) => ({ id, version: versionOf(id), lines: linesOf(id) })),
    draw: {
      version: String(at), at, prize: show(drawPrize(at)), next: show(drawPrize(at + WEEK)),
      mine: state.entries[at]?.[s.pedbeqId]?.tickets ?? 0, max: MAX_IN_DRAW,
      winners: state.draws.slice(-5).reverse().map((t) => ({ nickname: t.name, at: t.at, prize: show(t.prize) })),
    },
    gift: giftFor(me), now: now(),
  }
}

/** GET lottery/history: the prizes won and the gifts taken, latest first. */
export function winnings(s) {
  const taken = playerOf(s.pedbeqId).gifts.map(({ id, at }) => {
    const c = GIFTS.find((x) => x.id === id)
    return { id, game: "gift", at, kind: "gift", name: c?.name ?? "", tickets: c?.tickets ?? 0, delivered: true }
  })
  return [...state.plays.filter((p) => p.pedbeqId === s.pedbeqId && p.kind === "prize").map(showPlay), ...taken].sort((a, b) => b.at - a.at).slice(0, 300)
}

/** Call it when a site confirms a vote, only once per vote. */
export function giveTickets(pedbeqId, count = TICKETS_PER_VOTE) {
  playerOf(pedbeqId).tickets += count
  save()
}

/** Every minute: the draws whose time has passed, even during a stop, then the prizes to give again. */
function everyMinute() {
  for (const key of Object.keys(state.entries)) {
    const at = Number(key)
    if (at > now()) continue
    const entries = Object.entries(state.entries[key]).filter(([id]) => banReason(id) === null)
    const total = entries.reduce((t, [, e]) => t + e.tickets, 0)
    if (total > 0) {
      let roll = crypto.randomInt(total) // one ticket among all: two tickets, twice the chances
      const [pedbeqId, winner] = entries.find(([, e]) => (roll -= e.tickets) < 0)
      record(pedbeqId, winner.accountId, "draw", "prize", drawPrize(at))
      state.draws.push({ at, name: winner.name, prize: drawPrize(at) })
    }
    delete state.entries[key]
    save()
  }
  for (const p of state.plays) deliver(p)
}
everyMinute()
setInterval(everyMinute, 60_000)
```

Then, in `server.mjs`, one line with the other `import` lines and three with the players' routes:

```js
import * as lottery from "./lottery.mjs"

  if (route === "GET lottery") return json(lottery.view(player(req)))
  if (route === "GET lottery/history") return json(lottery.winnings(player(req)))
  if ((m = /^POST lottery\/(play|turns|draw|gift)$/.exec(route))) { const s = allowed(req); return json(check(await lottery.act(s, m[1], await readBody(req)))) }
```

To try it without voting, take the example's gift: it gives 3 tickets.

Like the rest of the example, it keeps everything in a JSON file. In production, put the tickets and the plays in a database, and do each turn in **one transaction**.

## Giving tickets

When a site confirms a vote, call `giveTickets`. Also show the ticket among the rewards of [`GET votes`](14-votes-and-leaderboards.md#the-rewards), with `gives: "tickets"`: the launcher draws its picture itself.

A **gift** gives tickets once per player, for a celebration or as an apology after an outage. Its button appears at the top of the tab and opens an animated present. `theme` picks the animation: `noel` is the only one for now, and an unknown theme plays that one.

## The fields

| Field of `GET lottery` | What it is for |
|---|---|
| `title`, `lead` | The title and the sentence at the top of the tab |
| `image`, `logo` | Optional: the large background and the logo at the top |
| `tickets`, `turns` | What the player has |
| `ticketsPerVote` | Written on the **Vote** button |
| `packs` | What jackpot turns cost |
| `games[].version` | The fingerprint of the chances shown |
| `games[].lines[]` | `kind` (`prize`, `gift` or `nothing`), `prize`, `chance` in **percent**, `soldOut` |
| `draw` | The grand draw: date `at` in seconds, prize, next prize, the player's tickets `mine` out of `max`, latest winners. `null`: no draw |
| `gift` | The gift to take, or `null` |
| `now` | Your server's time: the countdown follows it, even if the PC's clock is wrong |

A prize's picture looks better **without a background**, as a square. When empty, the launcher shows a token.

`soldOut: true`, with `chance: 0`, shows a prize as **Sold out**. It is useful to limit the month's big prizes: its chance then goes to the turns that win nothing.

`GET lottery/history` fills the profile's **My winnings** page.

| Error | HTTP code | When |
|---|---|---|
| `lottery-changed` | 409 | The chances or the draw's prize have changed. The launcher reads the page again |
| `draw-full` | 409 | The player has already put in their maximum |
| `not-enough-tickets`, `not-enough-turns` | 400 | They have none left |
| `lottery-closed`, `no-such-pack`, `no-such-gift` | 400 | Closed game, unknown pack or gift |
| `not-your-account`, `banned-by-creator` | 403 | As [for accounts](08-accounts.md) |

## Rules to keep

- **Your server draws, the launcher shows.** A result sent by the launcher can be forged.
- **Show the real chances.** The prize list and the slices of the wheel come from `chance`: the draw must use the same numbers.
- **Refuse an old `version`.** Nobody plays on chances they have not seen.
- **Take the ticket and write the result together**, then give the prize. An outage then loses neither a ticket nor a prize.
- **Give with a unique reference**, like [a purchase](13-shop.md#giving-the-item-only-once). If it fails, answer `delivered: false`: the player reads that their prize is kept.
- **Count tickets per Pedbeq account**, not per game account.
- **Use a real random generator** (`crypto.randomInt`), not `Math.random`.
- **Do not change a draw's prize** once players have put tickets in.
- **Never sell tickets**, not even in a shop pack. Paying for a random draw is gambling, which many countries regulate. Even when free, look up the rules on prize games where you live.

## Before opening

- [ ] the prizes do arrive on the chosen game account;
- [ ] with the game server stopped, the prize is kept, then given when it is back;
- [ ] two very fast clicks with a single ticket: only one turn played;
- [ ] after a change of chances, a launcher left open receives `lottery-changed`;
- [ ] the date of the grand draw is right, also after the clocks change.

---

<!-- nav -->
[← 14 · Votes and leaderboards](14-votes-and-leaderboards.md) · [Contents](../README.md#table-of-contents) · [15 · Testing before you publish →](15-testing.md)
