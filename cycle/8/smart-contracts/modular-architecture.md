# Modular Architecture

{% hint style="warning" %}
This page describes the **v1 world contracts**, which currently live on the [`dev` branch of world-contracts](https://github.com/evefrontier/world-contracts/tree/dev). Links point to `dev` until v1 is merged to `main`. Names and signatures may still change.

This is early documentation for contracts still in development and may contain errors. Where it disagrees with the code on `dev`, the code is correct.

v1 runs on **Sui testnet**. To build against it, use **Stillness**, the game's server, which runs on Sui testnet, or run your own **localnet** with the Sui tooling (see [Environment Setup](../quickstart/environment-setup.md)). Stillness publishes the packages under [MVR](https://www.moveregistry.com/) names of the form `@evefrontier/world-<package>`, for example `@evefrontier/world-core`. Use the MVR name rather than a package ID: the name resolves to the right package. The v1 names will appear once v1 is published on Stillness.
{% endhint %}

In the previous design, each assembly type, such as a gate or a storage unit, had its own object type and API. In v1, there is **one small base object**. It gets its behavior from the **components** installed on it. What an assembly can do, and the rules for doing it, are configured on-chain rather than written into the assembly's type.

The architecture in short:

> A small base **Entity** installs typed **Components** and exposes named **Actions**. Interacting with an action creates a **Request** carrying an ordered list of **Requirements**, which component handlers must satisfy one at a time before the request can complete.

{% hint style="info" %}
**What's on-chain in Cycle 8.** Builders can program **inventories** (storage) and **power** (power stations, fuel). Gates, turrets, and the network node from the previous design are **not** on-chain in Cycle 8; more modules will follow on top of this architecture.
{% endhint %}

The design rationale is recorded in [ADR-0002: Modular Architecture](https://github.com/evefrontier/world-contracts/blob/dev/docs/adr/0002-modular-architecture.md), and the shared vocabulary in [`CONTEXT.md`](https://github.com/evefrontier/world-contracts/blob/dev/CONTEXT.md). All five core types live in the [`core` package](https://github.com/evefrontier/world-contracts/tree/dev/contracts/core/sources).

---

## Why it changed

In the previous design, each assembly type owned its own object layout and API (`gate::jump`, `storage_unit::deposit`, …), and custom behavior was attached through a single typed extension per assembly. That made three things hard:

1. **Upgrades.** Once a Sui object type is published, adding stored fields means a new type and a state migration.
2. **New behavior.** New game rules usually meant changing the core assembly code.
3. **Composition.** Rules were tied to specific assembly functions, so they could not be reused or combined across actions.

The v1 model keeps the base object small, adds behavior by installing components, and stores each action's rules as a list of requirements on the entity, so an owner can change them without publishing new code.

| Previous model | v1 model |
| --- | --- |
| A concrete assembly type owns its behavior (`gate::jump`, `storage_unit::deposit`). | One `Entity` type; behavior comes from installed components. |
| Rules are coded inside assembly functions. | Rules are `Requirement` values attached to actions. |
| Adding behavior often means changing core assembly code. | Adding behavior means installing a component or exposing a new action. |
| Clients call assembly-specific APIs. | Clients start an action, satisfy its requirements, and complete the request. |

---

## Core concepts

### Entity

[`entity.move`](https://github.com/evefrontier/world-contracts/blob/dev/contracts/core/sources/entity.move)

`Entity` is the base shared object. Characters, ships, and storage units are all the same `Entity` type. What makes each one different is the components installed on it.

{% hint style="info" %}
**Terminology.** In-game things players build are **assemblies**. Assemblies with propulsion are **ships** (or vessels); those without are **structures**. The contracts call an assembly a **Creation**: an `Entity` with a `Layout` component from the [`creation` package](https://github.com/evefrontier/world-contracts/tree/dev/contracts/creation/sources), which groups its modules into sections.
{% endhint %}

The entity stays small. Components and actions are stored as [dynamic fields](https://docs.sui.io/concepts/dynamic-fields), so installing new behavior never changes the entity's type. Its object ID is derived deterministically from an in-game ID and tenant through the `ObjectRegistry`, so each in-game object maps to exactly one entity (see [Object Model](object-model.md)).

An entity plays one of two roles:

- **Assembly**: a ship or structure in space, such as a ship, a storage unit, or a power station (a *Creation* in the code).
- **Principal**: an account-like actor that holds access capabilities (`AccessCap`s), such as a Character. An assembly's `AccessCap` is kept on its owner's character.

### Component

[`component.move`](https://github.com/evefrontier/world-contracts/blob/dev/contracts/core/sources/component.move)

`Component<T>` wraps typed state `T` installed on an entity, for example `Component<Inventory>` or `Component<Identity>`. Each component is stored under a `u64` **component ID**, so one entity can host several components of the same type (storage `01` and storage `02`). Well-known single components such as identity derive their ID from a name with `component::id_from_name`.

Some components are **game modules**: parts that players see and use on an assembly, such as an inventory (`Inventory`) or a thruster (stored as a `GenericModule`). `Identity` is a component but not a game module. A game module is unrelated to a Move `module`.

Components hold data only. Behavior comes from actions, requests, requirements, and the handler functions in the component's package.

```
Character entity = Entity + Identity        (+ Inventory, …)
Assembly entity  = Entity + Layout + Inventory + PowerGrid + …   ("Creation" in the code)
```

### Action

[`action.move`](https://github.com/evefrontier/world-contracts/blob/dev/contracts/core/sources/action.move)

An `Action` is a **named, ordered list of requirements** that an entity exposes, such as `deposit_fuel` or `mytribe_ticket_for_fuel`. An action runs no logic itself. It only describes what must be satisfied.

### Request

[`request.move`](https://github.com/evefrontier/world-contracts/blob/dev/contracts/core/sources/request.move)

A `Request` is the checklist for **one** action invocation within one transaction. It is a [hot potato](move-patterns-in-frontier.md#hot-potato): it has no `copy`, `drop`, or `store` abilities. Once a request is created, the transaction must satisfy every requirement on it and complete it, or the whole transaction aborts.

### Requirement

[`requirement.move`](https://github.com/evefrontier/world-contracts/blob/dev/contracts/core/sources/requirement.move)

A `Requirement` is one typed rule on an action. It carries:

- **`type_name`**: which handler may satisfy it, for example `inventory::Deposit`.
- **`component_id`** (optional): which installed component it targets. Rules that don't target a component, such as an admin or sponsor approval, leave this empty.
- **`data`**: the rule's settings, for example the item type and minimum and maximum quantity, stored as bytes in Sui's [BCS](https://docs.sui.io/concepts/sui-move-concepts/bcs) encoding.

Requirements are built with `requirement::from_config<T: drop>(component_id: Option<u64>, config: T)`. The type `T` of the config becomes the requirement's type. It is recorded with the package's original ID, so requirements keep working after the package is upgraded.

---

## How an action runs

One rule applies to every action:

> **An action completes only when every requirement has been satisfied.**

```mermaid
flowchart TD
    Interact["entity.interact(action name)"] --> Request["Request<br/>[requirement 1, requirement 2, …]"]
    Request --> H1["Handler for requirement 1<br/>satisfies it"]
    H1 --> H2["Handler for requirement 2<br/>satisfies it"]
    H2 --> More["… one handler call per requirement,<br/>in declaration order"]
    More --> Complete["entity.complete_request(request)<br/>aborts if anything is left"]
```

1. The transaction calls `entity.interact(name)`. The entity looks up the action and returns a `Request` holding a copy of its requirements. The entity is **locked** until the request completes, so a transaction can have only one open request per entity at a time.
2. The transaction calls the handler for each requirement, **in the order the action declares them**. Each handler takes the next requirement, checks it is the type it owns, enforces the rule's data, and then changes state.
3. The transaction calls `entity.complete_request(request)`, which aborts unless no requirements remain, and unlocks the entity.

All of this happens in one [programmable transaction block (PTB)](https://docs.sui.io/concepts/transactions/prog-txn-blocks).

### Who can satisfy a requirement

A handler takes its requirement with `request::take_next<T>`, which needs a `std::internal::Permit<T>`. Only the module that defines `T` can create that permit, so **only the module that defines a requirement type can satisfy it**. For example, an `inventory::Deposit` requirement can only be satisfied by calling `inventory::deposit`, which enforces the deposit rules. Your own package can't mark that requirement as done and skip those rules.

The handler doesn't choose which component it touches. `entity::component_mut` reads the component ID from the **requirement**, not from the handler's arguments, so a requirement scoped to storage `02` can never be used to change storage `01`.

### Your own requirement types

The same rule lets builders add their own conditions. `requirement::from_config<T>` is public, and owner actions accept any requirement, so your package can define a requirement type, a handler that satisfies it, and add it to an action on an assembly you own. For example:

- **Access rules**: only characters on your allowlist may use the action. Your package keeps the list in its own object, and the handler checks the caller against it.
- **Fees**: the action only completes if the player pays, for example by passing a `Coin` to your handler.

Your handler can only satisfy its own requirement type. It can read other packages' components through their public view functions (for example `inventory::balance_of`), but it can't change them (that needs the component type's `Permit`). So a builder rule can **allow or block** an action but can't move items or change power itself. The built-in requirements in the same action do that.

{% hint style="info" %}
[Modularity Use Cases](modularity-use-cases.md#2-gated-actions-with-your-own-requirement) has two complete requirement types, a tribe check and an allowlist, with setup steps and the transaction a player sends. [Tutorial: Trade at a Trading Post](tutorial-trading-post.md) builds two more, an allowlist and an EVE payment, as runnable, tested code with a dApp.
{% endhint %}

### Follow-up requirements

A handler can add new requirements to the request while it runs. `take_next` returns a `Frame` alongside the requirement. The handler pushes follow-ups into the frame with `request::require`, then puts them back on the request with `request::enqueue`. Follow-ups are satisfied next, before the action's remaining requirements. If one handler queues several follow-ups, they are satisfied in **reverse** order: the last one queued comes first.

For example, `inventory::deposit` and `inventory::withdraw` each queue an "online" requirement for the inventory module, which the transaction satisfies by calling `grid_load::assert_online`. That way a storage module that has no power cannot be used, without the inventory package needing to know how power works.

Power checks, including `assert_online`, abort with `ENoShell` until the game has seated a **Shell** in the assembly's `Layout`. So an assembly without a Shell can't switch anything on or use its inventory.

---

## Owner actions and admin actions

An entity keeps two separate sets of actions:

| | Enabled with | Removed with | Who can do it |
| --- | --- | --- | --- |
| **Owner actions** | `entity::enable_action` | `entity::disable_action` | The entity's owner (holder of its current `AccessCap`) |
| **Admin actions** | `entity::enable_admin_action` | `entity::disable_admin_action` | A game admin |

The two sets are stored separately, but `interact` takes only a name and looks in the admin actions first. So an admin action **hides** (shadows) an owner action with the same name: the owner action is stored but can never be reached.

{% hint style="warning" %}
**Don't reuse the game's action names.** The game enables admin actions on assemblies, including `layout`, `deposit_fuel`, `set_power_grid`, `set_generator`, `set_desired_state`, `set_priority`, `bridge_in_<id>`, and `bridge_out_<id>`. To stay safe:

- **Prefix your action names**, for example `mytribe_exchange`.
- **Check first** with `entity::has_admin_action(name)` before enabling an action.

The game can add admin actions later (for example `bridge_in_<id>` when a storage module is installed), so a prefix is safer than checking once.
{% endhint %}

Every lifecycle operation is itself gated by a request. For example, `enable_action` returns a request carrying an owner requirement, which you satisfy with `entity.verify_owner(&mut request, &cap)`:

```move
let mut request = entity.enable_action(name, action, ctx);
entity.verify_owner(&mut request, &access_cap);
entity.complete_request(request);
```

The other lifecycle operations are admin-gated:

| Operation | Gate |
| --- | --- |
| Create an entity (`entity::new`) | Admin |
| Install or uninstall a component | Admin |
| Mint or revoke the entity's `AccessCap` | Admin |
| Enable or disable an **owner** action | Owner |
| Enable or disable an **admin** action | Admin |
| Delete an entity | Admin (all components must be uninstalled first) |

In practice, the game creates entities and installs components, and **owners configure what their assemblies do by enabling actions** built from the requirements those components provide, plus any [requirement types of their own](#your-own-requirement-types). In Cycle 8, builders add requirements; they don't install components. Ownership works through the entity's `AccessCap`; see [Owner actions and admin actions](#owner-actions-and-admin-actions).

---

## Example: exchange tickets for fuel

This example from ADR-0002 shows how an owner can turn a storage unit into a vending machine without any new contract code.

**Setup.** The structure has an `Inventory` component installed under component ID `STORAGE_01`. The owner enables an action with two requirements: deposit exactly one ticket, then withdraw exactly 10 kg of fuel. Fuel is counted by mass, in base units of 1e-9 kg (see [Items, Fuel and Units](items-fuel-and-units.md)). The withdraw requirement names no variant, so the player chooses which variant of fuel they take; name one with `variant_id` to give out one exact grade.

```move
let action = action::new(vector[
    inventory::deposit_requirement(
        STORAGE_01,
        option::some(TICKET_TYPE_ID), // item type
        option::none(),               // variant: any variant of the type
        option::some(1),              // min quantity
        option::some(1),              // max quantity
    ),
    inventory::withdraw_requirement(
        STORAGE_01,
        option::some(FUEL_TYPE_ID),
        option::none(),
        option::some(10_000_000_000), // 10 kg
        option::some(10_000_000_000),
    ),
]);

let mut request = entity.enable_action(b"mytribe_ticket_for_fuel".to_string(), action, ctx);
entity.verify_owner(&mut request, &access_cap);
entity.complete_request(request);
```

**Use.** A player runs the action in one PTB. The code shows only the calls on the structure; the note after the diagram lists what a complete transaction also needs.

```move
let mut request = entity.interact(b"mytribe_ticket_for_fuel".to_string(), ctx);

// Requirement 1: Deposit. Queues an "online" follow-up for the storage module.
inventory::deposit(&mut entity, &mut request, ticket);
grid_load::assert_online(&mut entity, &mut request, &clock);

// Requirement 2: Withdrawal. Also queues an "online" follow-up.
// Items are found by variant key: tenant, type ID, variant ID.
let fuel_key = variant::new_key(TENANT, FUEL_TYPE_ID, FUEL_VARIANT_ID);
let fuel = inventory::withdraw(&mut entity, &mut request, fuel_key, 10_000_000_000, ctx);
grid_load::assert_online(&mut entity, &mut request, &clock);

entity.complete_request(request);
```

```mermaid
sequenceDiagram
    participant PTB as Player / PTB
    participant Entity
    participant Inventory as Inventory component
    participant Grid as Power grid

    PTB->>Entity: interact("mytribe_ticket_for_fuel")
    Entity-->>PTB: Request [Deposit(ticket ×1), Withdrawal(fuel 10 kg)]
    PTB->>Inventory: deposit(ticket)
    Inventory-->>PTB: Deposit satisfied, Online queued
    PTB->>Grid: assert_online
    PTB->>Inventory: withdraw(fuel, 10 kg)
    Inventory-->>PTB: fuel item, Online queued
    PTB->>Grid: assert_online
    PTB->>Entity: complete_request
    Entity-->>PTB: ok, nothing left
```

If the player deposits the wrong item or quantity, calls the handlers out of order, or skips one, the transaction aborts and nothing changes.

{% hint style="info" %}
**What the example leaves out.** An on-chain `Item` can't be created or thrown away freely: only `withdraw` creates one, and only `deposit` accepts one. So in the same transaction the ticket must come out of the player's ship, and the fuel must go back into it. See [The complete transaction](#the-complete-transaction).

**Docking.** `deposit` only accepts an item that came from the same entity or from an entity **docked** with it, such as the player's ship docked at the structure (`entity::assert_docked`). When a player docks their ship in the game, the game records the docking on both entities on-chain (`entity::dock`, which only the game can call). `withdraw` has no docking check, because the item it returns can only leave the transaction through a `deposit`.
{% endhint %}

{% hint style="info" %}
**Deposit is not bridging.** `deposit` and `withdraw` move on-chain items in and out of an assembly's inventory. Moving items between the game and the chain is **bridging** (`game_item_to_chain_inventory`, `chain_item_to_game_inventory`). The game does that through its own `bridge_in_<id>` and `bridge_out_<id>` actions when a player moves items in the client.
{% endhint %}

### The complete transaction

The player's ship has its own inventory, and the player owns the ship. To move items in and out of it, the player enables two owner actions on their ship, once:

- **withdraw**: the owner requirement, then a withdraw requirement with no item limits.
- **deposit**: the owner requirement, then a deposit requirement with no item limits.

Then one PTB runs three requests in turn:

1. **On the ship:** `interact` with the ship's withdraw action, `verify_owner` with the ship's `AccessCap`, `withdraw` the ticket, then `complete_request`.
2. **On the structure:** `interact("mytribe_ticket_for_fuel")`, `deposit` the ticket, `withdraw` the fuel, then `complete_request`. This action has no owner requirement, so any player can use it.
3. **On the ship:** `interact` with the ship's deposit action, `verify_owner`, `deposit` the fuel, then `complete_request`.

Each `deposit` and `withdraw` is followed by its `grid_load::assert_online` check. Each request locks a different entity, so the three can share one transaction. The ship must be docked at the structure; one docking covers items moving in both directions.

The world SDK's [inventory swap test](https://github.com/evefrontier/world-contracts/blob/dev/sdk/world-sdk/src/__integration__/inventory-swap.test.ts) runs this flow end to end, including the cases that abort when the ship isn't docked. In that test the ships are storage units, because there is no ship module yet.

---

## Calling actions from a client

Because an action is data, a client can read its requirements and build the matching PTB:

1. Read the action with `entity::owner_action(name)` or `entity::admin_action(name)`, then its requirements with `action::requirements`. They come back in **reverse** declaration order: the last one is handed out first. `owner_action_names` and `admin_action_names` list what an entity exposes.
2. Map each requirement type to its handler call (for example `inventory::Deposit` → `inventory::deposit`).
3. Build a PTB: `interact`, then the handler calls in order (including any follow-ups the handlers queue, which come in reverse order of queuing), then `complete_request`.

Two TypeScript packages help:

- [`@evefrontier/world-sdk`](https://github.com/evefrontier/world-contracts/tree/dev/sdk/world-sdk) builds the contract calls, such as `interact`, `enableAction`, `verifyOwner`, and `completeRequest`.
- [`@evefrontier/dapp-kit`](../tools/dapp-kit.md) handles the wallet connection (EVE Vault), sponsored transactions, and reading data in React dApps.

{% hint style="info" %}
**Who pays gas:** in Cycle 8, a player using a builder's action pays the gas themselves. Fenris sponsors only game actions, such as bridging items, depositing fuel, and switching modules on or off.
{% endhint %}

---

## Upgrades and lifecycle

Because behavior lives in components and actions instead of the base type, most changes don't touch the `Entity` type at all:

- **Additive changes**: add a new requirement type and handler, then expose actions that use it.
- **Bug fixes**: upgrade the package; version checks block old behavior where needed.
- **Stored layout changes**: introduce a new component type (for example `InventoryV2`), install it, migrate state, and remove the old component and the actions that target it.

To retire an action, disable it with `disable_action` or `disable_admin_action`. See [World upgrades](../tools/world-upgrades.md) for how package upgrades work on Sui.

---

## Trade-offs

The flexibility comes with costs that builders should know about:

- **Clients must understand requirement order.** A PTB has to call handlers in exactly the order the action declares, including follow-ups queued by handlers.
- **Requirement data is BCS bytes.** Configuration is stored encoded, so tools need the config type to decode it.
- **Component IDs are part of action configuration.** An action targets specific components by ID, so those IDs, and who controls the components, matter.

---

## See also

- [Modularity Use Cases](modularity-use-cases.md): what builders can make with this in Cycle 8
- [Tutorial: Trade at a Trading Post](tutorial-trading-post.md): build a trading post end to end
- [Access Control and Manifests](access-control-and-manifests.md): planned shared access to assemblies
- [ADR-0002: Modular Architecture](https://github.com/evefrontier/world-contracts/blob/dev/docs/adr/0002-modular-architecture.md)
- [`CONTEXT.md`: domain vocabulary](https://github.com/evefrontier/world-contracts/blob/dev/CONTEXT.md)
- [Move Patterns in Frontier](move-patterns-in-frontier.md)
