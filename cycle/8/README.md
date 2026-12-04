# Cycle 8

{% hint style="warning" %}
**Still in development, and not yet publicly deployed.** The pages in this section describe the new world contracts that EVE Frontier is moving to, currently planned for Cycle 8. Their code is on the [`main` branch of world-contracts](https://github.com/evefrontier/world-contracts/tree/main), and may still change. Where these pages disagree with the code, the code is correct. The rest of this documentation describes the game as it runs today.

Currently the Cycle 8 contracts run on a **local network** only, which the examples in builder-scaffold start for you.
{% endhint %}

## What changes

In Cycle 8, the world contracts are rebuilt around **modular assemblies**. In the repository these are called the v1 world contracts.

- **One kind of on-chain object.** Today, each assembly type (storage unit, gate, turret, network node) has its own contract. In Cycle 8, every assembly is the same kind of object, made up of modules such as storage or a power grid.
- **Actions are lists of rules.** Each module offers actions, such as depositing an item or switching a module on. An action is a list of rules that must all be met, and an owner can change an action's rules without publishing new code.
- **Builders write rules, not whole assemblies.** You add your own rules to actions on structures you own, for example an allowlist or a fee. The game installs the modules.
- **Storage and power.** Inventories and the power grid with its fuel are on-chain. Gates, turrets and network nodes are not part of the Cycle 8 contracts.
- **Sharing.** An owner can let other players use their ship or structure, through shared lists of characters called manifests.
- **Items and amounts.** Items are identified by type and variant, and amounts use a single base unit.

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
2. Clone [builder-scaffold](https://github.com/evefrontier/builder-scaffold/tree/cycle-8) and run an example. Its [`docs/`](https://github.com/evefrontier/builder-scaffold/tree/cycle-8/docs) folder has the detailed reference: types, function signatures, events and how to write your own rules.

### Building with an AI agent

If you use an AI agent such as Claude, at any level of experience. [Building with an AI Agent](building-with-an-ai-agent.md) has the full setup, example prompts and safety advice; in short:

1. Read [What You Can Build](smart-contracts/modularity-use-cases.md) first. Knowing what's possible, and what isn't yet, helps you ask for the right things.
2. Clone [builder-scaffold](https://github.com/evefrontier/builder-scaffold/tree/cycle-8) and open it in your agent. Its `AGENTS.md` tells the agent how the repository works, where the examples and reference are, and how to test a change.
3. Describe what you want in game terms, for example "a shop that sells 1 part for 20 EVE, only to characters on my list". Ask the agent to explain what it builds, and to run it on the local network first.

If you're new to blockchain, ask your agent to explain anything you don't follow, using these pages as the source.

{% hint style="info" %}
**Keep your keys safe.** Never paste a private key or seed phrase into a chat with an agent, or into any file. Before anything is published or signed on a public network, check which network, which account signs, and what it does.
{% endhint %}

---

## Where things are

- **This documentation** explains the ideas: what you can build, how it works, and what to know before you start.
- **[builder-scaffold](https://github.com/evefrontier/builder-scaffold/tree/cycle-8)** has the detail: runnable examples with step-by-step tutorials, and the reference for every function, event and SDK helper.

## Terminology

Players build **assemblies**: **ships**, which fly, and **structures**, which don't. The contracts call an assembly a **Creation**.

---

## Pages in this section

These pages are written for Cycle 8:

1. [Concepts Primer](concepts.md): the words these pages use, in game terms.
2. [Building with an AI Agent](building-with-an-ai-agent.md): set up an agent, work with it, and stay safe.
3. [Environment Setup](quickstart/environment-setup.md): the tools to install, where to get them, and how to check your setup.
4. [What You Can Build](smart-contracts/modularity-use-cases.md): what the new contracts let you make, in plain words.
5. [Modular Architecture](smart-contracts/modular-architecture.md): entities, components, actions, requirements and requests.
6. [Items, Fuel and Units](smart-contracts/items-fuel-and-units.md): item variants, base units, fuel and power.
7. [Tutorial: Trade at a Trading Post](smart-contracts/tutorial-trading-post.md): what the trading post example builds, and where to find it.
8. [Access Control and Manifests](smart-contracts/access-control-and-manifests.md): share an assembly with your tribe, or open it to anyone.

## Pages not yet updated for Cycle 8

These pages are copies of the current documentation, marked with a warning at the top. Each one still needs rewriting for Cycle 8.

- Smart contracts: [Introduction to Smart Contracts](smart-contracts/introduction-to-smart-contracts.md), [EVE Frontier World Explainer](smart-contracts/eve-frontier-world-explainer.md), [Object Model](smart-contracts/object-model.md), [Ownership Model](smart-contracts/ownership-model.md), [Move Patterns in Frontier](smart-contracts/move-patterns-in-frontier.md)
- Assemblies: [Introduction to Modding Smart Assemblies](smart-assemblies/introduction.md), [Smart Character](smart-assemblies/smart-character.md), [Storage Unit](smart-assemblies/storage-unit/README.md), [Build a Custom Storage Unit Extension](smart-assemblies/storage-unit/build.md)
- dApps: [dApps Quick Start](dapps/builder-dapps-quick-start.md), [Connecting from an External Browser](dapps/connecting-from-an-external-browser.md), [Connecting In-Game](dapps/connecting-in-game.md)
- Tools: [Interfacing with the EVE Frontier World](tools/interfacing-with-the-eve-frontier-world.md), [World upgrades](tools/world-upgrades.md), [dApp kit](tools/dapp-kit.md)

Gates, turrets and network nodes are not part of the Cycle 8 contracts, so they have no Cycle 8 pages.
