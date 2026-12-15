# Cycle 8

{% hint style="warning" %}
**Still in development.** Cycle 8's world contracts are deployed, and you can use them on a server where Cycle 8 is live. They are still in development, so details may still change. The pages in this section describe them, and the code they describe is world-contracts [`v1.1.27`](https://github.com/evefrontier/world-contracts/tree/v1.1.27), the version Stillness runs. Where these pages disagree with the code, the code is correct. [Cycle 7](../7/README.md), which has ended, is kept for reference.

The examples in builder-scaffold run on a **local network**, which they start for you.
{% endhint %}

## What changes

In Cycle 8, the world contracts are rebuilt around **modular assemblies**. In the repository these are called the v1 world contracts.

- **One kind of on-chain object.** In Cycle 7, each assembly type (storage unit, gate, turret, network node) had its own contract. In Cycle 8, every assembly is the same kind of object, made up of modules such as storage or a power grid. See [Modular Architecture](smart-contracts/modular-architecture.md).
- **Actions are lists of rules.** Each module offers actions, such as depositing an item or switching a module on. An action is a list of rules that must all be met, and an owner can change an action's rules without publishing new code. See [How an action runs](smart-contracts/modular-architecture.md#how-an-action-runs).
- **Builders write rules, not whole assemblies.** You add your own rules to actions on structures you own, for example an allowlist or a fee. The game installs the modules. See [What You Can Build](smart-contracts/modularity-use-cases.md).
- **Storage and power.** Inventories and the power grid with its fuel are on-chain. A player moves items from the game into a ship's or structure's on-chain storage, and from then on contracts can count and move them. Gates, turrets and network nodes are not part of the Cycle 8 contracts. See [Items, Fuel and Units](smart-contracts/items-fuel-and-units.md).
- **Sharing.** An owner can let other players use their ship or structure, through shared lists of characters called manifests. See [Access Control and Manifests](smart-contracts/access-control-and-manifests.md).
- **Docking.** A ship must be docked at a structure to trade with it. Players dock in the game, and the game records it on-chain. Currently the game docks ships itself, so an owner can't yet choose who may dock at their structure. A `Dock` permission for that is in world-contracts releases from `v1.1.28`, and reaches Stillness when it is upgraded. You can [try it on localnet](https://github.com/evefrontier/builder-scaffold#trying-a-newer-world-contracts-release) now. See [What can be shared](smart-contracts/access-control-and-manifests.md#what-can-be-shared).
- **Items and amounts.** Items are identified by type and variant, and amounts use a single base unit. See [Items, Fuel and Units](smart-contracts/items-fuel-and-units.md).

---

## Start here

Pick the route that sounds most like you. Every route starts with [What You Can Build](smart-contracts/modularity-use-cases.md), which says in plain words what's possible and what isn't yet.

### New to blockchain and dApps

1. [What You Can Build](smart-contracts/modularity-use-cases.md): what you could make for your corner of the game.
2. [Concepts Primer](concepts.md): the words these pages use, such as transaction, gas and action, in game terms. [Sui & Move Fundamentals](../../welcome/sui-and-move-fundamentals.md) introduces Sui and Move.
3. [Modular Architecture](smart-contracts/modular-architecture.md): how ships and structures work on-chain, in plain words.
4. [Tutorial: Trade at a Trading Post](smart-contracts/tutorial-trading-post.md): see a complete example run on your own computer. [Environment Setup](quickstart/environment-setup.md) lists what to install first. All the code is written; you run commands and watch what happens.

You don't need to read everything before you start. If a word is new, look it up in the [Concepts Primer](concepts.md).

### Comfortable with Sui, Move and React

1. [What You Can Build](smart-contracts/modularity-use-cases.md), then [Modular Architecture](smart-contracts/modular-architecture.md) and [Items, Fuel and Units](smart-contracts/items-fuel-and-units.md) for the model.
2. Clone [builder-scaffold](https://github.com/evefrontier/builder-scaffold) and run an example. Its [`docs/`](https://github.com/evefrontier/builder-scaffold/tree/main/docs) folder has the detailed reference: types, function signatures, events and how to write your own rules.

### Building with an AI agent

If you use an AI agent such as Claude, at any level of experience. [Building with an AI Agent](building-with-an-ai-agent.md) has the full setup, example prompts and safety advice; in short:

1. Read [What You Can Build](smart-contracts/modularity-use-cases.md) first. Knowing what's possible, and what isn't yet, helps you ask for the right things.
2. Clone [builder-scaffold](https://github.com/evefrontier/builder-scaffold) and open it in your agent. Its `AGENTS.md` tells the agent how the repository works, where the examples and reference are, and how to test a change.
3. Describe what you want in game terms, for example "a shop that sells 2 kg of fuel for 20 EVE, only to characters on my list". Ask the agent to explain what it builds, and to run it on the local network first.

If you're new to blockchain, ask your agent to explain anything you don't follow, using these pages as the source.

{% hint style="info" %}
**Keep your keys safe.** Never paste a private key or seed phrase into a chat with an agent, or into any file. Before anything is published or signed on a public network, check which network, which account signs, and what it does.
{% endhint %}

---

## Where things are

- **This documentation** explains the ideas: what you can build, how it works, and what to know before you start.
- **[builder-scaffold](https://github.com/evefrontier/builder-scaffold)** has the detail: runnable examples with step-by-step tutorials, and the reference for every function, event and SDK helper.

## Terminology

Players build **assemblies**, such as **ships** and **structures**. The contracts treat them all the same way and call each one a **Creation**. What an assembly can do comes from its modules.

---

## Pages in this section

Getting started:

1. [Concepts Primer](concepts.md): the words these pages use, in game terms.
2. [Building with an AI Agent](building-with-an-ai-agent.md): set up an agent, work with it, and stay safe.
3. [Environment Setup](quickstart/environment-setup.md): the tools to install, where to get them, and how to check your setup.
4. [What You Can Build](smart-contracts/modularity-use-cases.md): what the new contracts let you make, in plain words.

Smart contracts:

5. [Modular Architecture](smart-contracts/modular-architecture.md): entities, components, actions, requirements and requests.
6. [Items, Fuel and Units](smart-contracts/items-fuel-and-units.md): item variants, base units, fuel and power.
7. [Tutorial: Trade at a Trading Post](smart-contracts/tutorial-trading-post.md): what the trading post example builds, and where to find it.
8. [Access Control and Manifests](smart-contracts/access-control-and-manifests.md): share an assembly with your tribe, or open it to anyone.
9. [Introduction to Smart Contracts](smart-contracts/introduction-to-smart-contracts.md): what runs on-chain, and where to go next.
10. [Move Patterns in Frontier](smart-contracts/move-patterns-in-frontier.md): the Sui Move patterns you meet in the world contracts.
11. [Smart Character](smart-assemblies/smart-character.md): what a character is on-chain, and how to find one.

dApps and tools:

12. [dApps Quick Start](dapps/builder-dapps-quick-start.md): run the scaffold's dApp template.
13. [Connecting from an External Browser](dapps/connecting-from-an-external-browser.md): open a dApp outside the game.
14. [Connecting In-Game](dapps/connecting-in-game.md): open a dApp from an assembly in the game.
15. [Interfacing with the EVE Frontier World](tools/interfacing-with-the-eve-frontier-world.md): read and write the world from scripts and dApps.
16. [World Upgrades](tools/world-upgrades.md): how the world packages are upgraded, and what that means for you.
17. [dApp Kit](tools/dapp-kit.md): the `@evefrontier/dapp-kit` library.

Gates, turrets and network nodes are not part of the Cycle 8 contracts, so they have no Cycle 8 pages. [Cycle 7](../7/README.md), which has ended, describes them.
