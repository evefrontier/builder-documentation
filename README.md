# Why Build on EVE Frontier?

<figure><img src=".gitbook/assets/banner5.png" alt=""><figcaption></figcaption></figure>

**EVE Frontier** is a cruel space survival game in a single, shared universe. You wake in the remains of a broken world, and survive, then thrive, by building. Everything you fly and everything you anchor in space is something you, or someone else, put together. And the parts of that world that players build on are open: anyone can read them, and anyone can write tools and rules for them.

## Everything is an assembly

There's no fixed list of ship hulls or structure types. A ship and a structure are both **assemblies**: sections joined together and fitted with modules, such as cargo holds, generators, fuel bays, reactors, weapons and docking clamps. An assembly is the sum of its parts. A mining rig, a hauler and a warship can look nothing alike, and a fuel depot is just an assembly with an anchor.

What an assembly is made of, what it holds and who may use it are the same for everyone: in the game, and in any tool that reads them.

## What's open to builders

The parts of an assembly that matter to other players live on the [Sui](https://sui.io/) blockchain, where your code can read them and, with the owner's say-so, act on them:

- **Power and fuel.** What's running and how much fuel is left.
- **Storage.** What each assembly holds.
- **Access.** Who owns an assembly and who else may use it.
- **Characters and killmails.** Who's who, and what happened.

Each assembly offers **actions**, such as taking an item out of storage or switching a module on, and each action is a list of **rules** that must all be met. As an owner, you can set up actions of your own from the game's rules, and add rules you write yourself. You don't change the game's code: you add to what your own assemblies do, and anyone can build on what you make.

## What you can build

Some of what builders can make:

- **Services** that run while you're offline, such as shops and trades.
- **Your own rules** for who may use your assemblies, and on what terms.
- **Shared assemblies** run by a group rather than one player.
- **Automation** that runs your assemblies from outside the game.
- **Dashboards, alerts and bots** that show what's happening.
- **dApps:** a web page for your assembly that opens inside the game.

[What You Can Build](cycle/8/smart-contracts/modularity-use-cases.md) has each idea in more detail, with what's not possible yet.

## Sharing without handing over

An assembly has one owner, but owners don't have to do everything alone. A **manifest** is a list of characters, such as a tribe's members or its haulers. Point your assembly at one, and everyone on it can refuel, switch power and move cargo. One manifest can serve every assembly a group owns, and a change to it applies to all of them at once. Or open an assembly to anyone, and still keep each action to the players you choose.

When you're done with an assembly, release it to your group, hand it to another player, or abandon it for anyone to claim.

## Why on-chain

- **Everyone sees the same thing.** What the game sees, you and the tools you trust see too: the same fuel, the same stock, the same rules.
- **It runs without you.** Assemblies keep running, and shops keep trading, while you're offline.
- **Rules you can check.** Every action's rules are public, so players can see what they're agreeing to before they trade.
- **What you build works together.** A rule, a manifest or a tool one builder makes can be used by others, so the world grows from what everyone adds.

EVE Frontier runs on Sui, whose Move language keeps items and coins from being copied or lost by mistake. Players sign in to [EVE Vault](eve-vault/introduction-to-eve-vault.md) with their EVE account. The game pays the gas for its own actions; actions that builders create are paid for by the player who uses them.

## Start building

You don't need to know everything first:

1. [What You Can Build](cycle/8/smart-contracts/modularity-use-cases.md): what's possible, in plain words.
2. [Concepts Primer](cycle/8/concepts.md): the words these pages use, in game terms.
3. [Tutorial: Trade at a Trading Post](cycle/8/smart-contracts/tutorial-trading-post.md): a complete example, run on your own computer.

Working with an AI agent? See [Building with an AI Agent](cycle/8/building-with-an-ai-agent.md).

**The Frontier is built by the people who live in it.** What will you add?
