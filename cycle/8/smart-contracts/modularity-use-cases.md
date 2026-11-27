# Modularity Use Cases

{% hint style="warning" %}
This page describes the **v1 world contracts** on the [`dev` branch of world-contracts](https://github.com/evefrontier/world-contracts/tree/dev). It is early documentation for contracts still in development and may contain errors. Where it disagrees with the code on `dev`, the code is correct.
{% endhint %}

This page shows what builders can make with the v1 contracts as they are today. It assumes you have read [Modular Architecture](modular-architecture.md), which explains entities, components, actions, and requirements.

To build one of these end to end, with code you can run, follow [Tutorial: Trade at a Trading Post](tutorial-trading-post.md). It covers the exchange, an allowlist, and an EVE payment.

Builder work falls into three kinds:

| Kind | What you do | Move code needed? | Who signs and pays gas |
| --- | --- | --- | --- |
| [Configure your assembly](#1-vending-machine-or-exchange) | Enable owner actions built from the game's requirements | No | The owner, to set it up; the player, to use it |
| [Add your own rules](#2-gated-actions-with-your-own-requirement) | Publish a package with your own requirement type and handler | Yes | The owner, to set it up; the player, to use it |
| [Automate and observe](#3-power-automation) | Run scripts, bots, and dashboards that read state and call actions | No (TypeScript or similar) | The owner, for any change they make |

{% hint style="info" %}
**Who pays gas.** A player using a builder's action pays the gas themselves. Fenris sponsors only game actions, such as bridging items, depositing fuel, and switching modules on or off, when they're sent through Fenris's own tools such as the game client.
{% endhint %}

---

## 1. Vending machine or exchange

**Goal:** players hand over one item and get another back from your storage, with no code of your own.

Build an owner action from the inventory package's requirements. The [ticket-for-fuel example](modular-architecture.md#example-exchange-tickets-for-fuel) shows the full setup: one `inventory::deposit_requirement` for the item you accept, then one `inventory::withdraw_requirement` for the item you give. Each requirement sets the item type, optionally one variant of it, and the minimum and maximum quantity, so the action enforces the price for you. Quantities are in base units: a number of items, or 1e-9 kg for items counted by mass, such as fuel. See [Items, Fuel and Units](items-fuel-and-units.md).

Things to know:

- **Docking.** A deposit only accepts an item that came from the same entity or from an entity docked with it, such as the player's ship docked at your structure. Players dock their ship in the game, and the game then records the docking on-chain. Your package can't record a docking itself.
- **Power.** Each deposit and withdrawal queues an "online" check, so the storage module must be powered, and the structure must have a Shell.
- **Ship side.** The player's item comes out of their own ship's inventory, and what they receive goes back into it, in the same transaction. The player needs withdraw and deposit owner actions on their ship. See [The complete transaction](modular-architecture.md#the-complete-transaction).

Ideas that use the same pattern: a fuel station, a parts shop, a trade-in counter that accepts one material for another.

---

## 2. Gated actions with your own requirement

**Goal:** only some players may use an action, or they must meet a condition first.

The game's requirements control *what* an action does. Your own requirement type controls *who* can do it, or *when*. Your handler can allow or block the action, but it can't move items or change power itself; the game's requirements in the same action do that.

### Example: tribe members only

This package defines a `TribeOnly` requirement. Its handler checks that the sender owns the character they pass in, and that the character is in the right tribe.

```move
module tribe_gate::tribe_gate;

use core::entity::Entity;
use core::request::{Self, Request};
use core::requirement::{Self, Requirement};
use character::identity;

const ENotYourCharacter: u64 = 0;
const EWrongTribe: u64 = 1;

/// The requirement type. Its fields are the rule's settings.
public struct TribeOnly has drop {
    tribe_id: u32,
}

/// Build the requirement, to add to an owner action.
public fun tribe_only_requirement(tribe_id: u32): Requirement {
    requirement::from_config(option::none(), TribeOnly { tribe_id })
}

/// Handler: satisfies the next requirement if the sender's character is in the tribe.
public fun assert_tribe(req: &mut Request, character: &Entity, ctx: &TxContext) {
    let (requirement, frame) = req.take_next(internal::permit<TribeOnly>());
    let config = sui::bcs::new(requirement.data()).peel_u32();
    assert!(identity::owner(character) == ctx.sender(), ENotYourCharacter);
    assert!(identity::tribe_id(character) == config, EWrongTribe);
    request::destroy_empty_frame(frame);
}
```

How it works:

- `TribeOnly` has `drop`, which `from_config` needs. Its one field, the tribe ID, is stored as the requirement's settings.
- `take_next` needs a `Permit<TribeOnly>`, which only this module can create, so only `assert_tribe` can satisfy a `TribeOnly` requirement.
- The settings come back as BCS bytes. With a single `u32` field, `peel_u32` reads it.
- **Check the sender.** Characters are shared objects, so anyone can pass any character into a transaction. The `identity::owner` check makes sure the player is using their own.
- The handler queues no follow-ups, so it destroys the empty frame.

**Setup.** Put your requirement first in the action, so the check runs before anything else:

```move
let action = action::new(vector[
    tribe_gate::tribe_only_requirement(MY_TRIBE_ID),
    inventory::deposit_requirement(STORAGE_01, option::some(TICKET_TYPE_ID), option::none(), option::some(1), option::some(1)),
    inventory::withdraw_requirement(STORAGE_01, option::some(FUEL_TYPE_ID), option::none(), option::some(10_000_000_000), option::some(10_000_000_000)),
]);
```

Enable it as an owner action with a prefixed name, as shown in [Modular Architecture](modular-architecture.md#owner-actions-and-admin-actions).

**Use.** The player's transaction calls `interact`, then `tribe_gate::assert_tribe` with their character, then the inventory handlers and their follow-ups, then `complete_request`.

{% hint style="info" %}
**Tribes may be replaced.** Tribe IDs are currently on-chain, but tribes may be replaced by another way of grouping players, and this example will change if they are. A character's tribe can also change at any time; the handler reads it each time the action is used. The next example doesn't depend on tribes.
{% endhint %}

### Example: an allowlist

This package keeps its own list of characters, and defines an `OnAllowlist` requirement that only lets those characters use the action. It works the same way as the tribe example, with two additions: a shared object that holds the list, and a cap that lets you change it.

```move
module allowlist_gate::allowlist_gate;

use core::entity::Entity;
use core::request::{Self, Request};
use core::requirement::{Self, Requirement};
use character::identity;
use sui::vec_set::{Self, VecSet};

const ENotYourCharacter: u64 = 0;
const EWrongAllowlist: u64 = 1;
const ENotOnAllowlist: u64 = 2;

/// The list of characters allowed to use the action. Shared, so any transaction can read it.
public struct Allowlist has key {
    id: UID,
    members: VecSet<ID>,
}

/// Lets its holder change one allowlist.
public struct AllowlistAdminCap has key, store {
    id: UID,
    allowlist_id: ID,
}

/// The requirement type. Its field says which allowlist to check.
public struct OnAllowlist has drop {
    allowlist_id: ID,
}

/// Create an empty allowlist and share it. Returns the cap that can change it.
public fun create(ctx: &mut TxContext): AllowlistAdminCap {
    let allowlist = Allowlist { id: object::new(ctx), members: vec_set::empty() };
    let cap = AllowlistAdminCap { id: object::new(ctx), allowlist_id: object::id(&allowlist) };
    transfer::share_object(allowlist);
    cap
}

/// Add a character to the allowlist.
public fun add(allowlist: &mut Allowlist, cap: &AllowlistAdminCap, character_id: ID) {
    assert!(cap.allowlist_id == object::id(allowlist), EWrongAllowlist);
    allowlist.members.insert(character_id);
}

/// Remove a character from the allowlist.
public fun remove(allowlist: &mut Allowlist, cap: &AllowlistAdminCap, character_id: ID) {
    assert!(cap.allowlist_id == object::id(allowlist), EWrongAllowlist);
    allowlist.members.remove(&character_id);
}

/// Build the requirement, to add to an owner action.
public fun on_allowlist_requirement(allowlist_id: ID): Requirement {
    requirement::from_config(option::none(), OnAllowlist { allowlist_id })
}

/// Handler: satisfies the next requirement if the sender's character is on the allowlist.
public fun assert_on_allowlist(
    req: &mut Request,
    allowlist: &Allowlist,
    character: &Entity,
    ctx: &TxContext,
) {
    let (requirement, frame) = req.take_next(internal::permit<OnAllowlist>());
    let config = sui::bcs::new(requirement.data()).peel_address();
    assert!(object::id(allowlist).to_address() == config, EWrongAllowlist);
    assert!(identity::owner(character) == ctx.sender(), ENotYourCharacter);
    assert!(allowlist.members.contains(&character.id()), ENotOnAllowlist);
    request::destroy_empty_frame(frame);
}
```

How it works:

- **Two objects.** `Allowlist` is a shared object, so any transaction can read it, and the handler can check it. `AllowlistAdminCap` is an owned object: whoever holds it can change the list.
- `create` returns the cap rather than sending it anywhere, so the transaction that calls it decides who gets it, usually the sender.
- `add` and `remove` check that the cap belongs to this allowlist, so a cap for one list can't change another.
- The list holds **character IDs**, not wallet addresses, read from the character with `character.id()`.
- As in the tribe example, `OnAllowlist` has `drop`, and only this module can create a `Permit<OnAllowlist>`, so only `assert_on_allowlist` can satisfy the requirement.
- The requirement's settings are the allowlist's ID. An ID is stored as an address in BCS, so `peel_address` reads it.
- **Check the allowlist.** Allowlists are shared objects, so a player could create their own list, add themselves, and pass that in. Comparing the list's ID with the ID in the settings makes sure the player passes in yours.
- **Check the sender**, as in the tribe example, so the player can only use their own character.
- `VecSet` keeps the example short, but looking up a member takes longer as the list grows, and an object has a size limit. For a long list, use `sui::table::Table`.

**Setup.**

1. Publish the package.
2. Call `create`, and transfer the returned cap to yourself in the same transaction.
3. Call `add` for each character you want to allow.
4. Put the allowlist requirement first in the action:

```move
let action = action::new(vector[
    allowlist_gate::on_allowlist_requirement(MY_ALLOWLIST_ID),
    inventory::deposit_requirement(STORAGE_01, option::some(TICKET_TYPE_ID), option::none(), option::some(1), option::some(1)),
    inventory::withdraw_requirement(STORAGE_01, option::some(FUEL_TYPE_ID), option::none(), option::some(10_000_000_000), option::some(10_000_000_000)),
]);
```

Enable it as an owner action with a prefixed name, as before. To change who's allowed later, call `add` or `remove`; the action itself doesn't change.

**Use.** The player's transaction calls `interact`, then `allowlist_gate::assert_on_allowlist` with your allowlist and their character, then the inventory handlers and their follow-ups, then `complete_request`.

### Other rules you can write

- **Item properties:** take the item and its `&Variant`, check that `variant.key()` matches the item's key, read a property with `variant::value_u64`, then pass the same item to `inventory::deposit` in the same call. See [Items, Fuel and Units](items-fuel-and-units.md#items-and-variants).
- **Fee:** take a `Coin` in your handler and transfer it to the owner. The action only completes if the payment goes through.
- **Opening hours or cooldowns:** pass the Sui `Clock` to your handler and check the time.

---

## 3. Power automation

**Goal:** decide which modules stay powered when there isn't enough power for all of them.

An assembly's power grid works like the electrical system in a building:

| In a building | On an assembly |
| --- | --- |
| Power stations | Generators, each burning one fuel type |
| Fuel supply | Fuel bays |
| Appliances | Modules that draw power, such as an inventory |
| A circuit breaker trips | The grid **trips**: everything stops drawing power until the owner acts |

The grid has no built-in order for switching modules off (a "shed order"), so deciding what to switch off first is up to the owner. See [ADR-0005: Power network](https://github.com/evefrontier/world-contracts/blob/dev/docs/adr/0005-onchain-power-network.md).

The game enables actions for power on every assembly, including `set_desired_state`, which switches a module on or off. (`set_priority` also exists. Currently the grid stores each module's priority but doesn't use it when sharing out power; your own script can read it to decide what to switch off first.) These handlers queue an **owner** requirement, so only the holder of the assembly's `AccessCap` can complete them. That means:

- **The owner can automate their own assemblies**, for example with a script that reads the grid and switches modules in priority order.
- **The owner currently can't hand this to other players** through an action of their own, because the owner check still applies. Sharing an assembly with other players through a manifest is planned; see [Access Control and Manifests](access-control-and-manifests.md).
- **The owner pays gas** for changes made by their own script. The same change made through Fenris's own tools, such as the game client, is sponsored.

Useful views in the `power` package: `power_grid::module_statuses`, `power_grid::projected_status`, and `power_grid::projected_fuel`.

---

## 4. Dashboards, alerts, and bots

**Goal:** show players what's happening, or react to it.

Everything on-chain can be read without a transaction:

- **Views** return current state, such as `inventory::balance_of` for stock levels, or `power_grid::projected_fuel` for fuel left.
- **Events** record what changed, such as `ItemDeposited`, `ItemWithdrawn`, `DesiredStateChanged`, `PowerToggled`, and `GridShutDown`.

Ideas: a stock dashboard for your shop, a low-fuel alert, a sales history, or a bot that restocks or switches modules when an event arrives. A bot that changes anything needs the owner's authority, and pays gas like any owner transaction.

---

## Current limits

- **Gates and turrets** are not on-chain.
- **Installing components** is admin-only. Builders add requirements; the game installs modules.
- **Recording docking:** players dock their ship in the game, and the game records the docking on-chain. A builder's package can't record or remove a docking.
- **Builder actions are not sponsored**; the player pays.
- **Shared access:** only the owner can operate an assembly's built-in actions. Sharing access through a manifest is planned but not built yet; see [Access Control and Manifests](access-control-and-manifests.md).

---

## See also

- [Modular Architecture](modular-architecture.md)
- [Tutorial: Trade at a Trading Post](tutorial-trading-post.md)
- [Access Control and Manifests](access-control-and-manifests.md) (planned)
- [ADR-0002: Modular Architecture](https://github.com/evefrontier/world-contracts/blob/dev/docs/adr/0002-modular-architecture.md)
- [ADR-0005: Power network](https://github.com/evefrontier/world-contracts/blob/dev/docs/adr/0005-onchain-power-network.md)
