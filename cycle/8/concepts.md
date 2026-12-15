# Concepts Primer

{% hint style="info" %}
This page explains the words the Cycle 8 pages use, in game terms. Read it straight through if you're new to blockchain, or use it as a glossary. Each entry links to a fuller explanation.
{% endhint %}

EVE Frontier runs on the [Sui](https://sui.io/) blockchain. You don't need to be an expert in it to build for the game, but a few ideas come up everywhere. For a short introduction to Sui and its programming language, Move, see [Sui & Move Fundamentals](../../welcome/sui-and-move-fundamentals.md).

---

## The blockchain

**Blockchain.** A shared record that many computers keep in step, so nobody can quietly change it. In EVE Frontier, it holds the parts of the game that players can build on: ships and structures, their storage and power, items, and the rules on them. Anyone can read it, and anyone can write code that works with it.

**On-chain and off-chain.** On-chain means stored on the blockchain, where contracts can see and change it. Off-chain means anywhere else, such as the game server or your own computer. Items in a ship's on-chain inventory are on-chain; items in your in-game hold are not, until the game moves them across.

**Object.** On Sui, everything on-chain is an **object** with its own ID: a ship, a structure, a character, a stack of items. An object is either **owned** by one account, which alone can use it, or **shared**, so that anyone's transaction can use it under its rules. Ships and structures are shared objects. [Sui: object model](https://docs.sui.io/concepts/object-model).

**Transaction.** A request to change something on-chain, such as trading items or switching a module on. A transaction is **all or nothing**: if any step fails, nothing changes. On Sui, one transaction can do many steps in order. [Sui: transactions](https://docs.sui.io/concepts/transactions/prog-txn-blocks).

**Event.** A record a transaction leaves behind, such as "10 ore deposited". Dashboards and bots read events to see what happened.

---

## Accounts and money

**Wallet.** The app that holds your account and signs transactions for you. EVE Frontier's wallet is [EVE Vault](../../eve-vault/introduction-to-eve-vault.md).

**Address.** Your account's public ID on Sui, a long string starting with `0x`. It's safe to share.

**Private key and seed phrase.** The secret that proves an account is yours. Anyone who has it controls the account. **Never share it, never paste it into a chat or an AI agent, and never put it in a file.**

**Signing.** Approving a transaction with your account. Your wallet shows you what you're signing first. Only sign what you understand.

**Gas.** The small fee every transaction pays to the network, in SUI, Sui's own coin. Whoever signs a transaction pays its gas. [Sui: gas](https://docs.sui.io/concepts/tokenomics/gas-in-sui).

**Sponsored transaction.** A transaction whose gas someone else pays. The game sponsors its own actions, such as refuelling from the game client. Actions builders create are not sponsored: the player who uses them pays. [Sui: sponsored transactions](https://docs.sui.io/concepts/transactions/sponsored-transactions).

**EVE Token.** EVE Frontier's on-chain currency, a coin on Sui. Builders can charge it, for example as a fee in a shop. See [Introduction to EVE Vault](../../eve-vault/introduction-to-eve-vault.md).

---

## Code on-chain

**Smart contract.** Code that lives on the blockchain and runs when a transaction calls it. Nobody can change what it does except by publishing an upgrade. EVE Frontier's own contracts are the **world contracts**.

**Move and packages.** Sui's contracts are written in [Move](https://move-book.com/), a language designed so that items and coins can't be copied or lost by mistake. Move code is published as a **package**, which gets its own ID. [Sui: packages](https://docs.sui.io/concepts/sui-move-concepts/packages).

**Publishing.** Putting a package on-chain. Once published, its code can be used by anyone's transactions, and it costs gas to publish.

**dApp.** A "decentralised app": an ordinary web page that reads the blockchain and asks your wallet to sign transactions. A shop page for your structure is a dApp. Most are written in TypeScript with [React](https://react.dev/learn).

**SDK.** A library that makes the blockchain easier to use from code. The world SDK builds transactions for the world contracts, so your scripts and dApps don't have to spell out every call.

---

## Networks

**Localnet.** A private Sui network that runs on your own computer, in Docker. It's free, fast and safe to experiment on, and you can reset it at any time. The examples in [builder-scaffold](https://github.com/evefrontier/builder-scaffold) start one with the world contracts already deployed. You can use Cycle 8's contracts on a server where Cycle 8 is live. Until one is, the examples run on localnet only.

**Testnet.** Sui's public test network. Its coins have no value.

**Stillness.** The game's server, which runs on Sui testnet.

**Tenant.** Which game server something belongs to. Items and structures carry their tenant, so things from one server can't be used on another.

---

## Ships, structures and rules

These are EVE Frontier's own ideas. [Modular Architecture](smart-contracts/modular-architecture.md) explains how they fit together.

**Assembly, ship, structure, Creation.** Players build **assemblies**, such as **ships** and **structures**. The contracts treat them all the same way and call each one a **Creation**. What an assembly can do comes from its modules.

**Entity.** The on-chain object for a ship, a structure or a character. Every entity is the same kind of object; what makes them different is what's installed on them.

**Component and module.** A piece of an entity, such as storage or a power grid. The ones players see in the game are **modules**. The game installs them; builders don't.

**Action.** Something an entity lets you do, such as "trade 10 ore for 2 kg of fuel". An action is a list of rules.

**Requirement (rule).** One rule in an action, such as "deposit exactly 10 ore" or "must be on the owner's list". Every rule must be met for the action to work. The game provides rules for items and power, and builders can write their own.

**Request.** One use of an action, in progress: the checklist of its rules that a transaction works through, one by one.

**Owner and access capability.** The owner of a ship or structure is whoever holds its **access capability**, an object the game keeps on the owner's character. Only the owner can set up actions on it, and choose who else may use it.

**Manifest.** A shared list of characters, such as a tribe's members, that owners can let use their ships and structures. One manifest can serve many assemblies. See [Access Control and Manifests](smart-contracts/access-control-and-manifests.md).

**Variant.** A version of an item type with its own properties, such as a grade of fuel. Only identical variants stack together. See [Items, Fuel and Units](smart-contracts/items-fuel-and-units.md).

**Base units.** On-chain amounts are whole numbers. Items counted one by one use 1 per item; items counted by mass, such as fuel, use a billionth of a kilogram. See [Items, Fuel and Units](smart-contracts/items-fuel-and-units.md).

**Docking.** A ship must be docked at a structure to trade with it. Players dock in the game, and the game records it on-chain.

---

## See also

- [What You Can Build](smart-contracts/modularity-use-cases.md)
- [Building with an AI Agent](building-with-an-ai-agent.md)
- [Sui & Move Fundamentals](../../welcome/sui-and-move-fundamentals.md)
- [Sui's concepts](https://docs.sui.io/concepts)
