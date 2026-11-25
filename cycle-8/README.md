# From Cycle 8

{% hint style="warning" %}
**Still in development.** The pages in this section describe the new world contracts that EVE Frontier is moving to, currently planned for Cycle 8. They are being built on the [`dev` branch of world-contracts](https://github.com/evefrontier/world-contracts/tree/dev) and may still change. Where these pages disagree with the code on `dev`, the code is correct. The rest of this documentation describes the game as it runs today.
{% endhint %}

## What changes

From Cycle 8, the world contracts are rebuilt around **modular assemblies**. In the repository these are called the v1 world contracts.

- **One kind of on-chain object.** Today, each assembly type (storage unit, gate, turret, network node) has its own contract. In the new contracts, every assembly is the same kind of object, an entity, made up of modules such as an inventory or a power grid.
- **Actions are lists of rules.** Each module offers actions, such as depositing an item or switching a module on. An action is a list of requirements that must all be met, and an owner can change an action's requirements without publishing new code.
- **Builders write rules, not whole assemblies.** You add your own requirement types to actions on assemblies you own, for example an allowlist or a fee. The game installs the modules.
- **Storage and power.** Inventories and the power grid with its fuel are on-chain. Gates, turrets and network nodes are not part of the new contracts.
- **Items and amounts.** Items are identified by type and variant, and amounts use a single base unit.

## Terminology

Players build **assemblies**: **ships**, which fly, and **structures**, which don't. The contracts call an assembly a **Creation**.

## Pages in this section

1. [Modular Architecture](modular-architecture.md): entities, components, actions, requirements and requests.
2. [Modularity Use Cases](modularity-use-cases.md): what you can build, with code.
3. [Items, Fuel and Units](items-fuel-and-units.md): item variants, base units, and fuel and inventory rules.
4. [Access Control and Manifests](access-control-and-manifests.md): planned shared access to assemblies.
