# Introduction to Smart Contracts in EVE Frontier

{% hint style="info" %}
Cycle 8's world contracts are deployed, and you can use them on a server where Cycle 8 is live. They are still in development, so details may still change.
{% endhint %}

## What are smart contracts?

Smart contracts are programs that run on a blockchain. They hold state, enforce rules and move assets in a way anyone can check. EVE Frontier's contracts are written in [Move](https://move-book.com/) and run on [Sui](https://sui.io/). The game's own contracts are the **world contracts**.

## What's on-chain in Cycle 8

In Cycle 8, the world contracts hold:

- **Characters**, ships and structures, and who owns each one.
- **Creations**: the contracts' name for ships and structures, which are built from modules grouped into sections.
- **NeoTypes**: an item's detailed properties, so one item type can come in several [variants](items-fuel-and-units.md#items-and-variants), such as fuel of different grades.
- **Storage**: the inventories of ships and structures, and the items in them.
- **Power**: power grids, generators, fuel bays and fuel.
- **Access**: who besides the owner may use an assembly, through manifests and policies.

Gates, turrets and network nodes are not part of the Cycle 8 contracts.

## Modular contracts

Every character, ship and structure is the same kind of on-chain object, an **entity**. What it can do comes from the **components** the game installs on it, such as storage or a power grid. Each entity offers named **actions**, and each action is a list of **requirements** that a transaction must meet in order. As an owner, you can set up actions of your own from the game's requirements and from rules you write in Move. [Modular Architecture](modular-architecture.md) explains how this works.

## Next steps

- [Concepts Primer](../concepts.md): the words these pages use, in game terms.
- [What You Can Build](modularity-use-cases.md): shops, rules, dApps and automation, and where to start on each.
- [Modular Architecture](modular-architecture.md): entities, components, actions and requests.
- [Tutorial: Trade at a Trading Post](tutorial-trading-post.md): a complete, working example.
- [Access Control and Manifests](access-control-and-manifests.md): sharing assemblies with other players.
- [Move Patterns in Frontier](move-patterns-in-frontier.md): the Sui Move patterns you meet in the world contracts.
- [World contracts](https://github.com/evefrontier/world-contracts): the source code.
