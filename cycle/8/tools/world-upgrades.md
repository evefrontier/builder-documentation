# World upgrades

{% hint style="info" %}
Cycle 8's world contracts are deployed, and you can use them on a server where Cycle 8 is live. They are still in development, so details may still change.
{% endhint %}

The world contracts are upgraded from time to time, to fix bugs or add features. This page explains how upgrades work on Sui, how the Cycle 8 world is split into packages, and what you need to do after an upgrade.

---

## Package upgrades on Sui, in brief

On Sui, published code can't be changed. An **upgrade** publishes a new version of a package at a **new package ID**. The old versions stay on-chain. All the versions of a package belong to one family, tied together by its **original ID**: the ID of its first version.

Two things follow:

- **Calls** go to a version's own ID. New functions exist only in the newest version, so call the **latest** ID.
- **Types** keep the original ID. A type is named after the package version that first defined it, so `<original ID>::entity::Entity` stays the same after any number of upgrades. Objects, events and type filters all use it.

Sui's guides have the detail:

1. [Object and package versioning](https://docs.sui.io/guides/developer/objects/versioning)
2. [Upgrading packages](https://docs.sui.io/build/package-upgrades)
3. [Move package management](https://docs.sui.io/guides/developer/sui-101/move-package-management)

---

## The Cycle 8 world packages

In Cycle 8, the world is made up of several packages, and each is upgraded on its own. Each has its own [Move Registry (MVR)](https://docs.suins.io/move-registry) name. On Stillness, the names are:

| MVR name | What it holds |
| --- | --- |
| `@evefrontier/world-core` | Entities, components, actions, requests, access caps, manifests and policies |
| `@evefrontier/world-character` | Characters' identity: tribe and wallet address |
| `@evefrontier/world-metadata` | Name, description and URL of an entity |
| `@evefrontier/world-creation` | The layout of an assembly's modules |
| `@evefrontier/world-variant` | Item variants |
| `@evefrontier/world-power` | Power grids, generators and fuel bays |
| `@evefrontier/world-inventory` | Inventories and items |
| `@evefrontier/world-generic-module` | Modules that have no on-chain logic yet |
| `@evefrontier/world-killmail` | Killmails |
| `@evefrontier/currency` | EVE Token |

The Move packages are in [`contracts/`](https://github.com/evefrontier/world-contracts/tree/main/contracts) in world-contracts, one folder each.

An MVR name always resolves to the **latest** version of its package, so your code keeps the same name across upgrades. MVR's API resolves a name for you:

```
https://testnet.mvr.mystenlabs.com/v1/resolution/@evefrontier/world-core
```

### MVR in TypeScript

You don't need to resolve names yourself:

- The [world SDK](interfacing-with-the-eve-frontier-world.md#the-world-sdk) writes its calls with MVR names, and the client from its `createWorldClient` resolves them when it builds the transaction.
- [dapp-kit](dapp-kit.md) finds the world packages for the server by their MVR names. See [dApps Quick Start](../dapps/builder-dapps-quick-start.md).
- With `@mysten/sui` alone, see MVR's [TypeScript SDK guide](https://docs.suins.io/move-registry/tooling/typescript-sdk). You can then write `@evefrontier/world-core::entity::interact` in a `moveCall` target.

---

## Which ID to use

| You're… | Use |
| --- | --- |
| Calling a function (`moveCall` target) | The MVR name, or the package's **latest** ID |
| Filtering objects or events by type, or comparing types | The type's **original** ID: the ID in the object's own type string |
| Depending on the world in your own Move package | The world-contracts sources at a release tag (see below) |

GraphQL doesn't accept MVR names, so a query needs the hex ID. MVR's API turns a type with an MVR name into its full type, with the original ID:

```
https://testnet.mvr.mystenlabs.com/v1/type-resolution/@evefrontier/world-core::entity::Entity
```

Sui's GraphQL [`type`](https://docs.sui.io/references/sui-api/sui-graphql/beta/reference/operations/queries/type) query does the same for a hex type string: give it a type with any version's ID, and it returns the type with its original ID.

Inside the world contracts, rules on actions are also stored with their package's original ID, so the actions you set up keep working after the package that defines a rule is upgraded.

---

## Where the IDs and releases are recorded

In [world-contracts](https://github.com/evefrontier/world-contracts), on the `main` branch:

- **Release tags** `vX.Y.Z`, such as `v1.1.31`, mark stable releases. The Cycle 7 world, the single `world` package, is tagged `v0`.
- **`contracts/<package>/Published.toml`** records each package's deployments. The `[published.live]` section is Stillness. It has the package's `original-id`, its `published-at` (the latest ID) and its `version`, a number that goes up with each upgrade.
- **`deployments/live/world.json`** has the same IDs for every Stillness package in one file, with the world's shared objects and the packages' MVR names.

The [world SDK](https://www.npmjs.com/package/@evefrontier/world-sdk) on npm follows the same tags: tag `vX.Y.Z` publishes SDK version `X.Y.Z`. See world-contracts' [release process](https://github.com/evefrontier/world-contracts/blob/main/docs/releasing.md) for the detail.

---

## After an upgrade

| You have… | What to do |
| --- | --- |
| **A dApp or script** that calls by MVR name | Nothing, as long as the functions you use haven't changed. To use new functions, update the world SDK or dapp-kit. |
| **A dApp or script** with hex package IDs in its config | Use the new latest ID for calls: older versions can refuse calls after an upgrade. Keep the original ID in type strings. Better, switch to MVR names. |
| **An indexer or dashboard** | Nothing for types and events: they keep the original ID. New types added in an upgrade carry the ID of the version that added them. |
| **Your own Move package** | Update your world-contracts dependency to the new release tag, build and test. If a world function you call has changed, upgrade your package with its `UpgradeCap`. |

The actions and rules you've set up on your assemblies are data on-chain, so a package upgrade leaves them in place. The exception is a component that needs a new shape: it's replaced by a new version of the component, and actions that target the old one are removed with it. See [Modular Architecture](../smart-contracts/modular-architecture.md#upgrades) and the scaffold's [architecture reference](https://github.com/evefrontier/builder-scaffold/blob/main/docs/architecture.md#upgrades-and-lifecycle).

---

## See also

- [Interfacing with the EVE Frontier World](interfacing-with-the-eve-frontier-world.md)
- [Modular Architecture](../smart-contracts/modular-architecture.md)
- [Move Registry](https://www.moveregistry.com/)
- [world-contracts release process](https://github.com/evefrontier/world-contracts/blob/main/docs/releasing.md)
