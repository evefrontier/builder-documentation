# Modular Architecture

{% hint style="warning" %}
This page describes the **v1 world contracts**, which currently live on the [`dev` branch of world-contracts](https://github.com/evefrontier/world-contracts/tree/dev). Links point to `dev` until v1 is merged to `main`. Names and signatures may still change.
{% endhint %}

The v1 world contracts replace fixed assembly types (a `Gate` object, a `StorageUnit` object, each with its own hard-coded API) with **one small base object that gains behavior by having components installed on it**. What an assembly can do, and the rules for doing it, are configured on-chain rather than written into the assembly's type.

The architecture in one sentence:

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

The v1 model keeps the base object small, adds behavior by installing components, and makes rules data that can be attached to actions.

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

`Entity` is the base shared object. There is **one** `Entity` type: a character, a ship, or a storage unit differ only in which components are installed.

{% hint style="info" %}
**Terminology.** In-game things players build are **assemblies**. Assemblies with propulsion are **ships** (or vessels); those without are **structures**. The contracts call an assembly a **Creation**: an `Entity` with a `Layout` component from the [`creation` package](https://github.com/evefrontier/world-contracts/tree/dev/contracts/creation/sources), which groups its modules into sections.
{% endhint %}

The entity stays small. Components and actions are stored as [dynamic fields](https://docs.sui.io/concepts/dynamic-fields), so installing new behavior never changes the entity's type. Its object ID is derived deterministically from an in-game ID and tenant through the `ObjectRegistry`, so each in-game object maps to exactly one entity (see [Object Model](object-model.md)).

An entity plays one of two roles:

- **Assembly**: a ship or structure in space, such as a ship, a storage unit, or a power station (a *Creation* in the code).
- **Principal**: an account-like actor that owns access capabilities, such as a Character or a Tribe.

### Component

[`component.move`](https://github.com/evefrontier/world-contracts/blob/dev/contracts/core/sources/component.move)

`Component<T>` wraps typed state `T` installed on an entity, for example `Component<Inventory>` or `Component<Identity>`. Each component is stored under a `u64` **component ID**, so one entity can host several components of the same type (storage `01` and storage `02`). Well-known single components such as identity derive their ID from a name with `component::id_from_name`.

A **game module** is a player-facing component, such as Inventory or a power grid. Not every component is a game module: Identity is a component, but it is not a fitting.

Components hold data only. Behavior comes from actions, requests, requirements, and the handler functions in the component's package.

```
Character entity = Entity + Identity        (+ Inventory, …)
Assembly entity  = Entity + Layout + Inventory + PowerGrid + …   ("Creation" in the code)
```

### Action

[`action.move`](https://github.com/evefrontier/world-contracts/blob/dev/contracts/core/sources/action.move)

An `Action` is a **named, ordered list of requirements** that an entity exposes, such as `deposit_fuel` or `exchange tickets for fuel`. An action runs no logic itself. It only describes what must be satisfied.

### Request

[`request.move`](https://github.com/evefrontier/world-contracts/blob/dev/contracts/core/sources/request.move)

A `Request` is the checklist for **one** action invocation within one transaction. It is a [hot potato](move-patterns-in-frontier.md#hot-potato): it has no `copy`, `drop`, or `store` abilities. Once a request is created, the transaction must satisfy every requirement on it and complete it, or the whole transaction aborts.

### Requirement

[`requirement.move`](https://github.com/evefrontier/world-contracts/blob/dev/contracts/core/sources/requirement.move)

A `Requirement` is one typed rule on an action. It carries:

- **`type_name`**: which handler may satisfy it, for example `inventory::Deposit`.
- **`component_id`** (optional): which installed component it targets. Rules that don't target a component, such as an admin or sponsor approval, leave this empty.
- **`data`**: the rule's configuration, BCS-encoded, for example the item type and minimum and maximum quantity.

Requirements are built with `requirement::from_config<T>(component_id, config)`. The type `T` of the config is recorded as the requirement's identity.

---

## How an action runs

The invariant is:

> **An action completes only when every requirement has been satisfied.**

```mermaid
flowchart TD
    Interact["entity.interact(action name)"] --> Request["Request<br/>[requirement 1, requirement 2, …]"]
    Request --> H1["Handler for requirement 1<br/>satisfies it"]
    H1 --> H2["Handler for requirement 2<br/>satisfies it"]
    H2 --> More["… one handler call per requirement,<br/>in declaration order"]
    More --> Complete["entity.complete_request(request)<br/>aborts if anything is left"]
```

1. The transaction calls `entity.interact(name)`. The entity looks up the action and returns a `Request` holding a copy of its requirements. The entity is **locked** while the request is in flight.
2. The transaction calls the handler for each requirement, **in the order the action declares them**. Each handler pops the next requirement, checks it is the type it owns, enforces the rule's data, and then changes state.
3. The transaction calls `entity.complete_request(request)`, which aborts unless no requirements remain, and unlocks the entity.

All of this happens in one [programmable transaction block (PTB)](https://docs.sui.io/concepts/transactions/prog-txn-blocks).

### Who can satisfy a requirement

A handler pops its requirement with `request::take_next<T>`, which needs a `std::internal::Permit<T>`. Only the module that defines `T` can create that permit, so **only the package that defines a requirement type can satisfy it**. Nobody else can tick the box for `inventory::Deposit`.

The handler doesn't choose which component it touches. `entity::component_mut` reads the component ID from the **requirement**, not from the handler's arguments, so a requirement scoped to storage `02` can never be used to change storage `01`.

### Follow-up requirements

A handler can add new requirements to the request while it runs. `take_next` returns a `Frame` alongside the requirement. The handler pushes follow-ups into the frame with `request::require`, then puts them back on the request with `request::enqueue`. Follow-ups are satisfied next, before the action's remaining requirements.

For example, `inventory::deposit` and `inventory::withdraw` each queue an "online" requirement for the inventory module, which the transaction satisfies by calling `grid_load::assert_online`. That way a storage module that has no power cannot be used, without the inventory package needing to know how power works.

---

## Owner actions and admin actions

An entity keeps two separate sets of actions:

| | Enabled with | Removed with | Who can do it |
| --- | --- | --- | --- |
| **Owner actions** | `entity::enable_action` | `entity::disable_action` | The entity's owner (holder of its current `AccessCap`) |
| **Admin actions** | `entity::enable_admin_action` | `entity::disable_admin_action` | A game admin |

`interact` looks in the admin actions first, so an admin action **shadows** an owner action with the same name. Give your actions names that no admin action uses, or they can't be reached.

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

In practice, the game creates entities and installs components, and **owners configure what their assemblies do by enabling actions** built from the requirements those components provide. Ownership and `AccessCap` are covered in [Ownership Model](ownership-model.md).

---

## Example: exchange tickets for fuel

This example from ADR-0002 shows how an owner can turn a storage unit into a vending machine without any new contract code.

**Setup.** The structure has an `Inventory` component installed under component ID `STORAGE_01`. The owner enables an action with two requirements: deposit exactly one ticket, then withdraw exactly one fuel.

```move
let action = action::new(vector[
    inventory::deposit_requirement(
        STORAGE_01,
        option::some(TICKET_TYPE_ID), // item type
        option::some(1),              // min quantity
        option::some(1),              // max quantity
    ),
    inventory::withdraw_requirement(
        STORAGE_01,
        option::some(FUEL_TYPE_ID),
        option::some(1),
        option::some(1),
    ),
]);

let mut request = entity.enable_action(b"exchange tickets for fuel".to_string(), action, ctx);
entity.verify_owner(&mut request, &access_cap);
entity.complete_request(request);
```

**Use.** A player runs the action in one PTB:

```move
let mut request = entity.interact(b"exchange tickets for fuel".to_string(), ctx);

// Requirement 1: Deposit. Queues an "online" follow-up for the storage module.
inventory::deposit(&mut entity, &mut request, ticket, ctx);
grid_load::assert_online(&mut entity, &mut request, &clock);

// Requirement 2: Withdrawal. Also queues an "online" follow-up.
let fuel = inventory::withdraw(&mut entity, &mut request, FUEL_TYPE_ID, 1, ctx);
grid_load::assert_online(&mut entity, &mut request, &clock);

entity.complete_request(request);
```

```mermaid
sequenceDiagram
    participant PTB as Player / PTB
    participant Entity
    participant Inventory as Inventory component
    participant Grid as Power grid

    PTB->>Entity: interact("exchange tickets for fuel")
    Entity-->>PTB: Request [Deposit(ticket ×1), Withdrawal(fuel ×1)]
    PTB->>Inventory: deposit(ticket)
    Inventory-->>PTB: Deposit satisfied, Online queued
    PTB->>Grid: assert_online
    PTB->>Inventory: withdraw(fuel, 1)
    Inventory-->>PTB: fuel item, Online queued
    PTB->>Grid: assert_online
    PTB->>Entity: complete_request
    Entity-->>PTB: ok, nothing left
```

If the player deposits the wrong item or quantity, calls the handlers out of order, or skips one, the transaction aborts and nothing changes.

{% hint style="info" %}
Inventory `deposit` and `withdraw` also check that the player is **docked** at the structure, using a server-signed docking proof verified earlier in the same transaction (`docking::verify`). See [ADR-0004: Interaction proofs](https://github.com/evefrontier/world-contracts/blob/dev/docs/adr/0004-interaction-proofs.md).
{% endhint %}

---

## Calling actions from a client

Because an action is data, a client can read its requirements and build the matching PTB:

1. Read the action's requirements from the entity's dynamic fields (owner and admin actions are stored separately).
2. Map each requirement type to its handler call (for example `inventory::Deposit` → `inventory::deposit`).
3. Build a PTB: `interact`, then the handler calls in order (including any follow-ups the handlers queue), then `complete_request`.

The [`@evefrontier/world-sdk`](https://github.com/evefrontier/world-contracts/tree/dev/sdk/world-sdk) TypeScript package provides helpers for these calls, such as `interact`, `enableAction`, `verifyOwner`, and `completeRequest`.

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
- **Component IDs are part of action configuration.** An action targets specific component slots, so slot IDs and who controls them matter.

---

## See also

- [ADR-0002: Modular Architecture](https://github.com/evefrontier/world-contracts/blob/dev/docs/adr/0002-modular-architecture.md)
- [`CONTEXT.md`: domain vocabulary](https://github.com/evefrontier/world-contracts/blob/dev/CONTEXT.md)
- [Move Patterns in Frontier](move-patterns-in-frontier.md)
- [Ownership Model](ownership-model.md)
