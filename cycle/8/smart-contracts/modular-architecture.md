# Modular Architecture

{% hint style="warning" %}
This page describes the Cycle 8 world contracts (v1, on the [`main` branch of world-contracts](https://github.com/evefrontier/world-contracts/tree/main)), which are still in development and not yet publicly deployed. Names and details may still change. Where this page disagrees with the code, the code is correct.

Currently the Cycle 8 contracts run on a **local network** only: the examples in [builder-scaffold](https://github.com/evefrontier/builder-scaffold/tree/cycle-8) start one with the contracts already deployed. When Cycle 8 reaches **Stillness**, the game's server on Sui testnet, its packages will be published under [MVR](https://www.moveregistry.com/) names such as `@evefrontier/world-core`.
{% endhint %}

This page explains how the Cycle 8 world contracts are put together: what a ship or structure is on-chain, and how its actions and rules work. To see what that lets you build, start with [What You Can Build](modularity-use-cases.md).

**The detail is in builder-scaffold:** the [architecture reference](https://github.com/evefrontier/builder-scaffold/blob/cycle-8/docs/architecture.md) has the types, function signatures, a complete worked example and how to build the transactions. [Writing Your Own Rules](https://github.com/evefrontier/builder-scaffold/blob/cycle-8/docs/writing-rules.md) shows how to write a rule of your own.

---

## In short

Every ship, structure and character is the same kind of on-chain object, an **entity**. What makes each one different is the **components** installed on it, such as storage or a power grid. Each entity offers named **actions**, and each action is a list of **requirements**, the rules that must all be met. To use an action, a transaction meets those requirements one by one, in order. If any isn't met, nothing happens.

{% hint style="info" %}
**What's on-chain in Cycle 8:** storage (inventories) and power (power grids, generators and fuel). Gates, turrets and the network node are not part of the Cycle 8 contracts. More modules can follow on the same design.
{% endhint %}

---

## Why it changed

Before Cycle 8, each kind of assembly, such as a gate or a storage unit, had its own contract with its own functions, and a builder could attach one extension to it. That made three things hard:

1. **Upgrades.** Adding data to a published on-chain type means a new type and moving all the data across.
2. **New behaviour.** New game rules usually meant changing the assembly's own code.
3. **Combining rules.** A rule was tied to one assembly's function, so it couldn't be reused or combined with others.

In Cycle 8, the base object stays small, behaviour comes from installed components, and each action's rules are stored as data. An owner can change those rules without publishing new code.

---

## The five core ideas

| Idea | What it is | Example |
| --- | --- | --- |
| **Entity** | The on-chain object for a ship, a structure or a character | Your storage structure |
| **Component** | A piece of state installed on an entity. Some are **modules** players see in the game | A storage module, a power grid |
| **Action** | A named list of requirements the entity offers | `mytribe_exchange`: trade ore for parts |
| **Requirement** | One rule in an action, with its settings | "Deposit exactly 10 ore", "Must be on my allowlist" |
| **Request** | The checklist for one use of an action, in one transaction | A player's trade, in progress |

{% hint style="info" %}
**Terminology.** Players build **assemblies**: **ships**, which fly, and **structures**, which don't. The contracts call an assembly a **Creation**.
{% endhint %}

An entity can hold several components of the same kind, such as two storage modules, so each component has its own ID. An action names the components it works on.

---

## How an action runs

```mermaid
flowchart TD
    Interact["Start the action"] --> Request["Request: a checklist of its requirements"]
    Request --> H1["Meet requirement 1"]
    H1 --> H2["Meet requirement 2"]
    H2 --> More["… one at a time, in order"]
    More --> Complete["Complete the request: fails if anything is left"]
```

All of it happens in one transaction, so it's all or nothing. Some guarantees that make this safe:

- **Only the code that defines a rule can tick it off.** A deposit requirement can only be met by the inventory's own deposit function, which enforces its settings. Your code can't skip it.
- **A rule only touches the component it names.** A rule for storage 2 can never change storage 1.
- **Rules can add rules.** Meeting one requirement can add more to the checklist. For example, every deposit and withdrawal adds a check that the storage module has power.
- **One request at a time.** While a request is open, its entity is locked until the request completes.

**Permissions.** The game's own actions on power and storage, such as switching a module on or moving cargo out, each ask for a named **permission** instead of "the owner". The owner always has every permission, and can share them with other players through manifests and rules. See [Access Control and Manifests](access-control-and-manifests.md).

**Your own rules.** Anyone can define a new kind of requirement in their own Move package and add it to an action on a structure they own. Your rule can allow or block the action, for example by checking an allowlist or taking a fee, but it can't move items or change power itself. The game's requirements in the same action do that.

---

## Owner actions and admin actions

Each entity has two sets of actions:

- **Owner actions** are set up by the entity's owner. This is where builders add their actions.
- **Admin actions** are set up by the game, such as depositing fuel, switching a module on or off, or moving items between the game and the chain.

If both sets have an action with the same name, the game's wins, and the owner's can never be used. So **give your actions a prefix**, such as `mytribe_exchange`. The game can add new admin actions later, so a prefix is safer than checking the current names once.

Who does what:

| | Who |
| --- | --- |
| Create entities, install or remove components, change ownership | The game |
| Set up the game's own actions | The game |
| Set up, change or remove owner actions | The owner |
| Choose who else may use the assembly: its manifest, rules and open switch | The owner |

Ownership comes from the entity's **access capability**, which the game keeps on the owner's character. See [Ownership Model](ownership-model.md).

---

## Using actions from a dApp or script

An action is data, so a dApp or script can read which requirements an action has, and build a transaction that meets them in order. Two TypeScript packages help: the world SDK builds the contract calls, and the [dApp kit](../tools/dapp-kit.md) handles the wallet connection and reading data in React.

**Who pays gas.** The player who uses a builder's action pays its gas. The game pays only for its own actions, such as depositing fuel or switching modules, when they're sent from the game's own tools.

---

## Upgrades

Because behaviour lives in components and actions, most changes never touch the base object. New rules and actions can be added at any time, bugs are fixed by upgrading a package, and a component that needs a new shape is replaced by a new version of it. See [World upgrades](../tools/world-upgrades.md) for how upgrades work on Sui.

---

## Trade-offs

- **Order matters.** A transaction must meet an action's requirements in exactly the order the action lists them, including any that are added along the way.
- **Settings are stored encoded.** Tools need to know a requirement's type to read its settings.
- **Component IDs are part of an action.** An action targets components by ID, so those IDs, and who controls the components, matter.

---

## See also

- [Architecture reference](https://github.com/evefrontier/builder-scaffold/blob/cycle-8/docs/architecture.md) and [Writing Your Own Rules](https://github.com/evefrontier/builder-scaffold/blob/cycle-8/docs/writing-rules.md) in builder-scaffold
- [What You Can Build](modularity-use-cases.md)
- [Items, Fuel and Units](items-fuel-and-units.md)
- [Tutorial: Trade at a Trading Post](tutorial-trading-post.md)
- [Access Control and Manifests](access-control-and-manifests.md): sharing assemblies with other players
- [ADR-0002: Modular Architecture](https://github.com/evefrontier/world-contracts/blob/main/docs/adr/0002-modular-architecture.md)
- [`CONTEXT.md`: the contracts' vocabulary](https://github.com/evefrontier/world-contracts/blob/main/CONTEXT.md)
