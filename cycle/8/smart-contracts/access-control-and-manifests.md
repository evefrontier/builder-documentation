# Access Control and Manifests

{% hint style="warning" %}
This page describes the Cycle 8 world contracts (v1, on the [`main` branch of world-contracts](https://github.com/evefrontier/world-contracts/tree/main)), which are still in development and not yet publicly deployed. Names and details may still change. Where this page disagrees with the code, the code is correct.
{% endhint %}

Every ship and structure has one owner, but in Cycle 8 the owner doesn't have to do everything alone. They can share it: let their tribe refuel it and switch its power, let haulers move cargo, or open a shop counter to anyone. Sharing is set up on-chain, with no code, using **manifests** and each assembly's **policy**.

---

## In short

| Idea | What it is |
| --- | --- |
| **Owner** | Whoever holds the assembly's access capability. The owner can always do everything. |
| **Manifest** | A shared list of characters, such as a tribe's *members* or *haulers*. One manifest can be used by many assemblies. |
| **Permission** | A kind of action that can be shared, such as switching power or moving cargo out. |
| **Policy** | Each assembly's sharing settings: which manifest it follows, its rules, an **open** switch, and whether it's owned, released or abandoned. |
| **Rule** | Who, besides the owner, may use one permission, or one permission on one action. |

By default, an assembly follows no manifest and is closed, so only its owner can use it.

---

## Manifests

A manifest is a list of up to 1,000 characters. Whoever creates it gets its **manifest capability**, and whoever holds that capability edits the list. That can be a tribe officer, or a contract that decides who may edit, for example after a vote.

A manifest isn't part of any assembly. Owners choose to follow it, so one tribe list can serve every member's structures, and one edit applies to all of them at once. A tribe with roles makes one manifest per role, such as *members* and *haulers*.

An owner can follow a manifest they created or are on. Manifests are never deleted, only emptied, so an assembly can never point at a missing one.

---

## What can be shared

| Permission | What it covers | Who sends it |
| --- | --- | --- |
| `SwitchGrid` | Switch the power grid on or off | Any app |
| `OperateGenerator` | Run a generator and choose its fuel | Any app |
| `OperateFuelBay` | Switch a fuel bay on or off | Any app |
| `OperateModule` | Switch a module on or off, and set its priority | Any app |
| `CargoIn`, `CargoOut` | Move items into or out of storage, between ships and structures | Any app |
| `Refuel` | Put fuel in | The game client |
| `GameCargoIn`, `GameCargoOut` | Move items between the game and on-chain storage | The game client |

The game client sends its own actions and pays their gas, so those can be shared with a manifest or with anyone, but not with a rule you've written yourself.

---

## Who may act

When someone other than the owner uses a permission, the assembly's policy decides, checking in this order:

1. **Abandoned?** Anyone may.
2. **A rule for this permission on this action?** Use it.
3. **A rule for this permission?** Use it.
4. **Open?** Anyone may.
5. **A main manifest?** Anyone on it may.
6. Otherwise, only the owner.

A rule can be:

- **Anyone**: an empty rule.
- **A manifest**: anyone on that list, for example *haulers* for cargo.
- **Your own rule**: such as a fee, a cooldown or a token check, written in Move.

The owner always passes, whatever the rules say, and only the owner can change the policy. The open switch never lets anyone claim the assembly or change its settings.

{% hint style="info" %}
**Opening a shop.** Cargo defaults to the owner and the main manifest, so a shop needs a rule that lets anyone move cargo through its trade action, for example an empty `CargoOut` rule for the action `mytribe_vend`. Rules for one action leave the rest of the assembly closed. A list rule instead of an empty one makes the shop members-only, with no Move code.
{% endhint %}

---

## Owned, released and abandoned

An assembly is in one of three states:

- **Owned**: the normal state.
- **Released**: the owner offers it to their main manifest. Anyone on it can claim it, or anyone at all if there's no main manifest. The owner keeps it until someone claims it, and can recall the offer.
- **Abandoned**: the owner gives it up for good. Their access capability stops working, anyone may use it whatever the rules say, and any character can claim it.

The owner releases, recalls and abandons from the game client. Claims happen in the game too: the game checks the claimant, gives them a new access capability and marks the assembly owned again. Nobody can take an owned assembly.

A new owner keeps the manifest and rules until they change them. The owner can also hand an assembly over by transferring its access capability, which keeps its state.

---

## For builders

- **Your own permissions.** A rule you write for your own components can ask for a permission of your own, and the same policy governs it.
- **Your own rules in a policy.** Set your rule as the rule for a permission, for every action or one named action.
- **Contracts as owners.** Any object can hold an assembly's access capability and lend it out by its own rules, so a vault, a DAO or a multisig can own an assembly.
- **Contracts as manifest authors.** Keep a manifest's capability in your contract, and decide who may add or remove characters.
- **Following assemblies.** The policy can be read on-chain, and every change emits an event, so a dApp can show who has access.

---

## For developers

Access control lives in the `core` package: [`access.move`](https://github.com/evefrontier/world-contracts/blob/main/contracts/core/sources/access.move), [`policy.move`](https://github.com/evefrontier/world-contracts/blob/main/contracts/core/sources/policy.move) and [`manifest.move`](https://github.com/evefrontier/world-contracts/blob/main/contracts/core/sources/manifest.move). The world SDK has matching helpers in [`access.ts`](https://github.com/evefrontier/world-contracts/blob/main/sdk/world-sdk/src/packages/access.ts) and [`manifest.ts`](https://github.com/evefrontier/world-contracts/blob/main/sdk/world-sdk/src/packages/manifest.ts).

**Meeting a permission.** A power or inventory call adds `access::requirement<P>()` to the request. The owner meets it with `access::verify_owner`, using the access capability. Anyone else calls `access::resolve`, which replaces it with the policy's rule. For a manifest, they then prove they're on it with `manifest::verify_character`, using their character's access capability.

**Editing the policy** (owner only): `set_open`, `attach_manifest`, `attach_listed_manifest`, `detach_manifest`, `set_rule<P>`, `set_list_rule<P>`, `set_listed_rule<P>` and `clear_rule<P>`. Rules take an optional action name. A policy holds at most 100 rules.

**Editing a manifest** (capability holder): `manifest::new`, `rename`, `add_characters` and `remove_characters`.

**Ownership:** `release`, `recall` and `abandon` (owner, sponsored by the game), and `settle_claim` (the game).

**Events:**

| Module | Events |
| --- | --- |
| `access` | `OpenChanged`, `ManifestAttached`, `ManifestDetached`, `StatusChanged`, `RuleChanged` |
| `manifest` | `ManifestCreated`, `ManifestRenamed`, `CharactersAdded`, `CharactersRemoved` |

The design and its reasoning are in [ADR-0007: Access Control for Social Play](https://github.com/evefrontier/world-contracts/blob/main/docs/adr/0007-access-control.md).

---

## See also

- [Modular Architecture](modular-architecture.md)
- [What You Can Build](modularity-use-cases.md)
- [Concepts Primer](../concepts.md)
