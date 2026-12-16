# Tutorial: Trade at a Trading Post

{% hint style="warning" %}
This tutorial uses the Cycle 8 world contracts (world-contracts [`v1.1.31`](https://github.com/evefrontier/world-contracts/tree/v1.1.31), the version Stillness runs), which are still in development, so details may still change. It runs on a **local Sui network**.
{% endhint %}

The trading post tutorial shows you how to turn a storage structure into a **trading post**: a place other players trade with when they dock. It is a complete, working example, with Move contracts, scripts, tests and a dApp.

**The walkthrough and the code are in builder-scaffold:**

- [Read the tutorial](https://github.com/evefrontier/builder-scaffold/blob/main/examples/trading-post/TUTORIAL.md)
- [Browse the code](https://github.com/evefrontier/builder-scaffold/tree/main/examples/trading-post)

This page tells you what the tutorial covers, so you can decide whether it's the right place to start.

---

## What you build

You build the trading post in four steps. Each step adds one idea:

| Step | The trade | What you learn |
| --- | --- | --- |
| 1 | Barter: 10 ore for 2 kg of fuel | Set up a trade using only the game's built-in inventory rules, with no Move code |
| 2 | The same barter, for allowlisted characters only | Write your own rule (an allowlist) in Move |
| 3 | The same barter, plus a 5 EVE fee | Write a rule that takes a payment |
| 4 | A shop: 2 kg of fuel for 20 EVE | Sell for currency instead of items |

Then you run a **dApp**, a web page that shows the trading post's stock and lets a player make any of the four trades from the browser.

![The trading post dApp](images/tutorial-trading-post-dapp.jpg)

Every step checks its own result. It prints balances before and after the trade, checks that they changed by exactly the right amounts, and checks that a trade that should be refused is refused.

---

## How a trade works, in brief

Each ship and structure has an on-chain inventory. A player moves items into it in the game, and from then on contracts can count and move them. A trade moves items between two of these inventories: the buyer's ship's and the trading post's. So:

- **The ship must be docked** at the trading post.
- **Each owner controls their own inventory.** The buyer approves taking items from their ship. The trading post's owner decides in advance which trades their post accepts.
- **It all happens in one transaction**, signed by the buyer. If any part fails, nothing changes.

[Modular Architecture](modular-architecture.md) explains the ideas behind this: entities, actions, requests and requirements. [Items, Fuel and Units](items-fuel-and-units.md) explains how items are identified and counted.

---

## Before you start

**What you need:** [Git](https://git-scm.com/), [Docker](https://docs.docker.com/get-docker/), [Node.js](https://nodejs.org/) 26 (the latest LTS release), and [pnpm](https://pnpm.io/installation) 12 or later. You don't need the Sui CLI: the tutorial starts a local Sui network in Docker, with the world contracts already deployed. [Environment Setup](../quickstart/environment-setup.md) lists where to get them and how to check your setup.

**On Windows**, the tutorial works natively, in PowerShell or Command Prompt, or in WSL 2. [Environment Setup](../quickstart/environment-setup.md) covers both.

**What helps to know:**

- What a blockchain transaction, a wallet and an on-chain object are. Sui's [concepts](https://docs.sui.io/concepts) and [object model](https://docs.sui.io/concepts/object-model) pages are a good start.
- Some [Move](https://move-book.com/) for steps 2 and 3, and some TypeScript and [React](https://react.dev/learn) if you want to change the dApp.

You don't type code into files: all the code is written. In each step you run the commands shown, and the tutorial explains what they do. To try a trade of your own, change the trades in one file and run the step again.

**Using an AI agent?** Clone builder-scaffold, open the whole repository in your agent so it reads `AGENTS.md`, and point it at `examples/trading-post`. The tutorial and the code sit side by side, so you can ask it to walk you through a step, explain a contract, or change a trade.

---

## Ideas for taking it further

- **Price list:** keep prices in your own object, so you can change them without setting the trade up again.
- **Opening hours or cooldowns:** only allow trades at certain times.
- **Sales dashboard:** show what sold and when, from the trading post's on-chain events.
- **Restock alert:** a bot that watches the trading post's stock.

More ideas are on [What You Can Build](modularity-use-cases.md).

---

## See also

- [The trading post tutorial in builder-scaffold](https://github.com/evefrontier/builder-scaffold/blob/main/examples/trading-post/TUTORIAL.md)
- [Modular Architecture](modular-architecture.md)
- [What You Can Build](modularity-use-cases.md)
- [Items, Fuel and Units](items-fuel-and-units.md)
