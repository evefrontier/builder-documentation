# What You Can Build

{% hint style="warning" %}
This page describes the Cycle 8 world contracts (world-contracts [`v1.1.31`](https://github.com/evefrontier/world-contracts/tree/v1.1.31), the version Stillness runs), which are still in development, so details may still change. Where this page disagrees with the code, the code is correct.
{% endhint %}

In Cycle 8, every ship and structure is made of **modules**, such as an inventory or a power grid. Each module offers **actions**, such as taking an item out of storage. An action is a list of **rules** that must all be met. As the owner, you can make new actions for your own structures from these rules, and you can write rules of your own.

This page lists what that lets you build, in plain words. Each idea says whether you need to write code, and where to go next. [Modular Architecture](modular-architecture.md) explains how it all works.

---

## At a glance

| What you build | Code you write | Who pays the gas | Where to start |
| --- | --- | --- | --- |
| [A shop or exchange](#a-shop-or-exchange) | None | The player who trades | [Trading post tutorial](tutorial-trading-post.md), steps 1 and 4 |
| [Rules about who, when or how much](#rules-about-who-when-or-how-much) | A small Move package | The player who trades | [Trading post tutorial](tutorial-trading-post.md), steps 2 and 3; [Writing Your Own Rules](https://github.com/evefrontier/builder-scaffold/blob/main/docs/writing-rules.md) |
| [A web page for your structure](#a-web-page-for-your-structure) | A dApp (TypeScript, React) | The player, when they act | [Trading post tutorial](tutorial-trading-post.md), the dApp |
| [Power automation](#power-automation) | A script (TypeScript) | You, the owner | [Power automation example](https://github.com/evefrontier/builder-scaffold/tree/main/examples/power-automation) |
| [Dashboards, alerts and bots](#dashboards-alerts-and-bots) | A script or web page | Nobody, to read; you, to make changes | [Dashboard example](https://github.com/evefrontier/builder-scaffold/tree/main/examples/dashboard) |

**Gas** is the small fee, paid in SUI, that every blockchain transaction costs. Whoever signs a transaction pays it. The game pays for its own actions, such as moving items on-chain or refuelling from the game client, but not for actions builders create.

---

## A shop or exchange

Players dock their ship at your structure, hand over one item and get another back. For example: 10 ore for 2 kg of fuel, or 2 kg of fuel for 20 EVE.

You build it from the game's own rules, with no code: *the player puts in 10 of this item* and *the player takes out 1 of that item*. The rules set the price, so a trade that doesn't match is refused. The rules can name an item type, one exact variant of it, and a minimum and maximum amount.

Good to know:

- **The ship must be docked.** Players dock in the game, and the game records it on-chain. By default only you and your main manifest may dock at your structure, so a shop open to everyone also lets anyone dock.
- **The storage must be powered.** An unpowered inventory refuses every trade.
- **It's all or nothing.** The whole trade is one transaction: if any part fails, nothing moves.
- **Open the counter.** By default only you and your main manifest can move cargo in or out, so you also set a rule that lets anyone move cargo through your trade action. Point that rule at a manifest instead, and only characters on it can trade. See [Access Control and Manifests](access-control-and-manifests.md#who-may-act).

Ideas: a fuel station, an ore buyer, a trade-in counter that swaps one material for another.

---

## Rules about who, when or how much

Add your own rule to an action, so only some players can use it, or only under some condition. You write the rule as a small Move package, and put it in the action alongside the game's rules.

Rules you can write:

- **Who:** only characters on your list (an allowlist), or only members of a tribe. For a simple list, a [manifest](access-control-and-manifests.md) needs no code.
- **A fee:** the player pays you in EVE or another coin, on top of the trade.
- **When:** opening hours, or a cooldown between uses.
- **What quality:** only items or fuel with good enough properties, read from the item's variant.

Your rule decides whether the action is allowed. It can't move items or change power itself: the game's rules in the same action do that.

[Writing Your Own Rules](https://github.com/evefrontier/builder-scaffold/blob/main/docs/writing-rules.md), in builder-scaffold, shows how, with the trading post's allowlist and fee as worked examples.

{% hint style="info" %}
**Tribes may be replaced** by another way of grouping players. A rule based on tribes would change with them, so an allowlist or a manifest is the safer choice today.
{% endhint %}

---

## A web page for your structure

A **dApp** is a web page that talks to the blockchain through the player's wallet. Yours can show what your structure stocks, list the trades you offer, and let a player make a trade with one click. It can check that a trade would work before asking the player to sign, and show why if it wouldn't.

The trading post tutorial ends with one, ready to run and change.

---

## Power automation

Each structure's power grid works like the electrics in a building: generators burn fuel, modules such as storage draw power, and if demand is too high the grid **trips** and everything stops until the owner acts. The grid has no built-in order for what to switch off first, so that's up to you.

You can write a script that watches your grid and switches modules on or off in the order you choose. The [power automation example](https://github.com/evefrontier/builder-scaffold/tree/main/examples/power-automation) in builder-scaffold does this: it keeps modules powered in your order, switches each one on only if it fits, and recovers from a trip by switching off what no longer fits. It needs no Move code. The script runs as you, so you pay its gas. To let other players, or their scripts, manage power for you, share the power permissions with a manifest; see [Access Control and Manifests](access-control-and-manifests.md).

---

## Dashboards, alerts and bots

Everything on-chain can be read for free, without a transaction: current stock, fuel left, the grid's state, and a record of every change (an **event**), such as an item deposited or a module switched off.

Ideas: a stock dashboard for your shop, a sales history, a low-fuel alert, or a bot that restocks or switches modules when something happens. A bot that changes anything acts as you, and pays gas like any of your transactions.

The [dashboard example](https://github.com/evefrontier/builder-scaffold/tree/main/examples/dashboard) in builder-scaffold is a read-only page for stock, fuel, power and recent events, with an alerts script that warns when fuel will run out within two hours, the grid is off, or stock falls below a minimum. The [events reference](https://github.com/evefrontier/builder-scaffold/blob/main/docs/events.md) lists every event and how to query them.

---

## Current limits

- **Gates and turrets** are not part of the Cycle 8 contracts.
- **Adding modules** is up to the game. You add rules and actions; you can't install a new module.
- **Docking** is recorded by the game. Your code can't dock or undock a ship.
- **Builders' actions are not sponsored.** The player who uses your action pays its gas.
- **Refuelling and moving items between the game and the chain** are sent by the game client. You can share them with a manifest or with anyone, but not put your own rule on them. See [Access Control and Manifests](access-control-and-manifests.md#what-can-be-shared).
- **Public servers:** Cycle 8's contracts are live on Stillness. The examples run on localnet, where they can also play the game's part, such as creating items.

---

## Building with an AI agent

If you use an AI agent such as Claude, clone [builder-scaffold](https://github.com/evefrontier/builder-scaffold) and open it in your agent. The examples, and the detail behind this page, are there. Then describe what you want in game terms, for example:

- "Can I make my storage sell 2 kg of fuel for 20 EVE, only to characters on my list?"
- "Add a cooldown to the trading post, so each character can trade once an hour."
- "Build a page that shows my storage's stock and warns me when fuel runs low."

This page's limits apply to whatever the agent builds: if an idea needs something listed under [Current limits](#current-limits), it isn't possible yet. [Building with an AI Agent](../building-with-an-ai-agent.md) has the full setup and safety advice.

---

## See also

- [Modular Architecture](modular-architecture.md): modules, actions, rules and requests
- [Items, Fuel and Units](items-fuel-and-units.md): how items and amounts work
- [Tutorial: Trade at a Trading Post](tutorial-trading-post.md)
- [Access Control and Manifests](access-control-and-manifests.md): sharing with other players
