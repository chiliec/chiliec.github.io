---
title: "A Telegram dice bot that pays from a blockchain: the best change was deleting the login"
date: 2026-11-19 15:00:00
tags: [telegram, typescript, blockchain, retrospective]
categories:
---
In June 2020 Telegram's animated dice had just grown darts and basketball variants, and I wrote [viz-dice-bot](https://github.com/viz-cx/viz-dice-bot) in a few days: roll a die in a chat, get paid in VIZ according to what you rolled. The first version asked every player for a private key. Five months later I removed that, and the bot got safer and simpler in one commit. <!-- more -->

This is a retrospective from the repository's history: 199 commits, 195 of them mine, most from 2020 and 2021.

## Telegram rolls the die

The useful property of Telegram's dice is that the bot does not pick the number. You call `sendDice`, Telegram's server picks the value, plays the animation for the user, and returns the same value to the bot:

~~~typescript
const result = await ctx.replyWithDice({ emoji: ctx.dbuser.game })
const value = result.dice.value
~~~

The player sees the result before the bot does anything with it, and neither side can influence it. For a game that pays out, that removes the whole "is the bot cheating" conversation. I did not have to build or explain a fairness scheme.

On day one the TypeScript types in `telegraf` did not know about the emoji parameter, so the same day I opened [a pull request](https://github.com/telegraf/telegraf/pull/1063) adding a `DiceEmoji` type. It was merged two weeks later. A second one, for poll options, followed in July.

The values are not uniform across games. The die and darts return 1 to 6, basketball and football 1 to 5, and the slot machine 1 to 64, where 1, 22, 43 and 64 are the four three-of-a-kind results. Each game needed its own multiplier table, and the basketball multiplier started as a hand-tuned `0.77` with a TODO next to it.

## Version one: give me your key

VIZ has no transaction fees. Accounts have "energy" that regenerates over time, and spending energy on an `award` operation pays the receiver from the chain's reward fund. My first design used that in both directions:

1. The player sends the bot their login and their regular (lowest-privilege) private key.
2. On each roll the bot signs an award *from the player to the bot*.
3. The bot then transfers VIZ back, scaled by the roll and by a streak counter.

Three days in I added encryption for the stored keys:

~~~typescript
@prop({
  // encryption in case of leaking database
  set: (val: string) => val.length == 0 ? '' : CryptoJS.AES.encrypt(val, process.env.SECRET).toString(),
  get: (val: string) => val.length == 0 ? '' : CryptoJS.AES.decrypt(val, process.env.SECRET).toString(CryptoJS.enc.Utf8)
})
postingKey: string
~~~

The comment is honest about what this buys. It helps if the database leaks and the server's environment does not. If the server is compromised, the secret is sitting next to the data. And no encryption changes the fact that I was asking strangers to paste a private key into a chat with a bot.

## Version two: the bot pays, the player just plays

On 29 November 2020 one commit deleted the `/auth` command and everything behind it. In the new flow the player gives only their account name, which is public. The bot awards the player *from its own account*:

~~~typescript
.then(remainingEnergy => {
  const baseEnergy = remainingEnergy / 10000
  const finalEnergyPercent = baseEnergy * multiplier * ctx.dbuser.series
  return ctx.viz.payout(ctx.dbuser.login, memo, finalEnergyPercent, ctx.dbuser.referrer)
})
~~~

Two things fell out of this.

The bot stopped holding any user secrets. There is nothing in the database worth stealing. The only key in the system is the bot's own, and it only ever spends the bot's own energy.

The payout became self-limiting. Each award is a fraction of the energy the bot has *left*, so a burst of players makes every payout smaller instead of emptying the account at full rate. Combined with a per-player cooldown, the bot is much harder to drain. It took me five months to see that the economics I wanted were available without touching the players' accounts at all.

The same commit replaced slash commands with keyboard buttons. Looking at it now, those are one change: the product went from "configure your wallet, then type commands" to "tap the die".

## Two bugs worth remembering

**Identical transactions.** As far as I can reconstruct it, if a player rolled twice quickly, the second award could be byte-for-byte the same as the first: same accounts, same energy, same memo, same reference block. The node refuses it with `Duplicate transaction check failed`. That is replay protection doing its job. I mapped the error to a "too fast, try again" message rather than adding a nonce, and the cooldown in version two leaves little room for it.

**A date compared with itself.** In December I added a payout counter that lengthens the cooldown for frequent players. It was supposed to reset after some hours away:

~~~typescript
var zeroingDate = user.payoutDate
zeroingDate.setTime(zeroingDate.getTime() + (parseInt(process.env.HOURS) * 60 * 60 * 1000))
if (user.payoutDate > zeroingDate) {
  user.payouts = 1
}
~~~

`zeroingDate` is not a copy. It is the same `Date` object as `user.payoutDate`, and `setTime` mutates it, so the condition compares an object with itself and is never true. The counter never reset. The fix the next day compared against `now`. JavaScript's `Date` is mutable and assignment does not copy it; I knew that and wrote the bug anyway, twice in one file.

## What I took from it

The security work I am happiest with in this project is the code I deleted. Encrypting the keys was the responsible thing to do given the design. Changing the design so there were no keys was better, and it also made onboarding one step shorter.

The repository is still maintained. In 2026 it moved from Telegraf to grammY, gained a test suite, and got its dependency tree cleaned up. The player still never gives the bot a key.
