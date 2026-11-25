# Access Control and Manifests

{% hint style="warning" %}
**Planned, not built yet.** This page describes how shared access to assemblies is currently planned to work. None of it is in the contracts yet: there's no code on the [`dev` branch of world-contracts](https://github.com/evefrontier/world-contracts/tree/dev), and the design may still change. Function names, requirement types and event fields will be added here once the code exists. Until then, assemblies work as described in [Modular Architecture](modular-architecture.md).
{% endhint %}

Today, one character owns an assembly, and only that owner can switch its power, deposit fuel or change its actions. The plan is to let an owner share an assembly with other players through a **manifest**.

---

## Owner and manifest

Each assembly is planned to have:

- **One owner.** The owner has the most permissions, and is the only one who can edit the manifest.
- **A manifest**: a list of characters who share access to the assembly.

**Ownership follows the Shell.** The player who builds an assembly is its first owner. After that, whoever places their Shell in it becomes the owner. Only characters on the manifest can place their Shell.

**Leaving an assembly.** When the owner removes their Shell, the assembly is abandoned: it goes dark and its modules go offline. The manifest stays, and only characters on it can take the assembly over by placing their own Shell. A Shell can only be removed in the game client, not from a dApp.

**Assemblies with no owner** are open to anyone. The first character to place their Shell becomes the owner.

---

## Who can do what

The current plan, as a starting point:

| Action | Who |
| --- | --- |
| Deposit fuel | Everyone on the manifest |
| Shut down the power grid | Everyone on the manifest |
| Switch any module online or offline | Everyone on the manifest |
| Move items from the game into the assembly's on-chain inventory | Everyone on the manifest |
| Edit the manifest | The owner |
| Install or uninstall modules, abandon, destroy | The owner, through the game |

Characters who aren't on the manifest are refused.

---

## Events

Two new events are planned:

- **`OwnerChanged`**, when an assembly gets a new owner.
- **`RulesChanged`**, when its access rules (the manifest) change.

The owner and the manifest are also planned to be readable on-chain, so a dApp can show who has access.

---

## What this means for builders now

- **The first version covers the game's own actions**: power, fuel and bringing items on-chain. It isn't planned to cover rules written by builders, so nothing yet lets your own action check "is this character on the assembly's manifest".
- **For your own actions, keep your own rules.** The [allowlist example](modularity-use-cases.md#example-an-allowlist) works today and doesn't depend on manifests.
- **Owner-only limits on the current pages still apply** until this ships. For example, the owner can't yet hand power control to other players ([Modularity Use Cases](modularity-use-cases.md#3-power-automation)).
- **If you index events**, expect `OwnerChanged` and `RulesChanged`, and expect an assembly's owner to change when a different player places their Shell.

Later versions may add a separate manifest for each permission (boarding, cargo in or out, refuelling, fitting) and more than one controller in place of a single owner. None of that is planned for the first version.

---

## See also

- [Modular Architecture](modular-architecture.md)
- [Modularity Use Cases](modularity-use-cases.md)
- [Ownership Model](ownership-model.md)
