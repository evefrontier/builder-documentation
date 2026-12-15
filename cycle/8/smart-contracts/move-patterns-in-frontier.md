# Move Patterns in Frontier

{% hint style="info" %}
Cycle 8's world contracts are deployed, and you can use them on a server where Cycle 8 is live. They are still in development, so details may still change.
{% endhint %}

This page lists the Sui Move patterns you meet when you read or build on the Cycle 8 world contracts. Each one has a short example from the [world contracts](https://github.com/evefrontier/world-contracts). For how the pieces fit together, read [Modular Architecture](modular-architecture.md) first.

To write a rule of your own, follow [Writing Your Own Rules](https://github.com/evefrontier/builder-scaffold/blob/main/docs/writing-rules.md) in builder-scaffold. It uses these patterns in tested code.

---

## Derived object IDs

Every entity's object ID is worked out from its in-game ID and its tenant, the game server it belongs to. The two together make an `EntityKey`. One shared `ObjectRegistry` uses Sui's [derived objects](https://docs.sui.io/guides/developer/objects/derived-objects) to turn a key into an ID, so each in-game ID maps to exactly one on-chain object.

From [`entity_key.move`](https://github.com/evefrontier/world-contracts/blob/v1.1.27/contracts/core/sources/entity_key.move) and [`entity.move`](https://github.com/evefrontier/world-contracts/blob/v1.1.27/contracts/core/sources/entity.move):

```move
public struct EntityKey has copy, drop, store {
    id: u64, // could be type_id or item_id
    tenant: String,
}

// In entity::new: claim the ID for this key. The same key can never be claimed twice.
let key = entity_key::new(id, tenant);
assert!(!registry.exists(key), EEntityAlreadyExists);
let uid = derived_object::claim(registry.borrow_id(), key);
```

Because the ID is derived, you can find a character, ship or structure from its in-game ID without searching. On-chain, call `object_registry::derive_id(registry, key)`. In TypeScript, the world SDK has `deriveObjectId` and the [dApp kit](../tools/dapp-kit.md) has `getObjectId`.

---

## Shared objects

Characters, ships and structures are [shared objects](https://docs.sui.io/guides/developer/objects/object-ownership/shared): the game calls `entity::share` once it has set one up. So are the `ObjectRegistry` and every manifest. Any transaction can use a shared object, so the contracts don't rely on who owns the object. Instead, each change goes through a request whose requirements check who may make it: the owner's access capability, a game admin, or the assembly's policy.

This matters when you write a rule. Anyone can pass any shared object into your function, so check you got the right one. The allowlist rule in builder-scaffold checks that the allowlist is the one its settings name, and that the sender owns the character passed in:

```move
assert!(object::id(allowlist) == allowlist_id, EWrongAllowlist);
assert!(identity::owner(character) == ctx.sender(), ENotYourCharacter);
```

---

## Hot potato

A **hot potato** is a struct with no abilities: it can't be stored, copied or dropped. A transaction that gets one must pass it to a function that consumes it, or the whole transaction fails. The world contracts use this to make sure multi-step flows finish.

**`Request`** is the main one. From [`request.move`](https://github.com/evefrontier/world-contracts/blob/v1.1.27/contracts/core/sources/request.move):

```move
public struct Request {
    entity_id: Option<ID>,
    action: Option<String>,
    authorized_id: Option<ID>,
    issuer: Option<TypeName>,
    requires: vector<Requirement>,
}
```

`entity::interact` starts an action, locks the entity and returns a `Request`. Only `entity::complete_request` consumes it, and it aborts unless every requirement has been met:

```move
// Start the action: the entity is locked until the request completes.
let mut request = entity.interact(b"mytribe_exchange".to_string(), ctx);

// Meet each requirement in order, by calling its handler with `&mut request`,
// such as `inventory::deposit(&mut entity, &mut request, item)`.

// Unlock the entity. Aborts if any requirement is left.
entity.complete_request(request);
```

Other hot potatoes in the world contracts:

- **`Frame`**, returned by `request::take_next`. A handler puts follow-up requirements in it, then hands it back with `request::enqueue`, or discards it with `request::destroy_empty_frame` if it's empty.
- **`ReturnReceipt`**, returned when you borrow an access capability (see [Receiving objects](#receiving-objects)). It makes sure the capability goes back, or moves on, in the same transaction.
- **`DeleteTicket`**, returned by `entity::request_delete`. Only `entity::delete` consumes it, so an entity can only be deleted through that flow.

More: [Move book: hot potato](https://move-book.com/programmability/hot-potato-pattern).

---

## Typed requirements and permits

A requirement records the **type** of its settings. Only the module that defines that type can meet it. This is how your own rules work, and how the game's rules can't be skipped. It replaces the typed extensions, set up with a witness, that assemblies used before Cycle 8.

Two parts make it work:

- **`requirement::from_config<T>`** builds a requirement from a settings value of type `T`, and records `T`'s type name.
- **`request::take_next<T>`** takes the next requirement off a request. It needs a `Permit<T>` from Move's [`std::internal`](https://docs.sui.io/references/framework/std/internal) module, and only the module that defines `T` can create one. It aborts if the next requirement isn't of type `T`.

A rule of your own has the same shape. Simplified from the allowlist rule in builder-scaffold:

```move
// The rule's settings. Its type is the requirement's type.
public struct OnAllowlist has drop {
    allowlist_id: ID,
}

// The owner calls this to put the rule in an action.
public fun on_allowlist_requirement(allowlist_id: ID): Requirement {
    requirement::from_config(option::none(), OnAllowlist { allowlist_id })
}

// Players call this to meet the rule. Only this module can make the permit.
public fun assert_on_allowlist(req: &mut Request, /* … */) {
    let (requirement, frame) = req.take_next(internal::permit<OnAllowlist>());
    // Read the settings from `requirement.data()`, check them, abort if the rule isn't met.
    request::destroy_empty_frame(frame);
}
```

The game's components use the same permits to guard their state. `entity::component_mut<T>` needs a `Permit<T>`, so only the package that defines a component, such as the inventory, can change it. A rule of your own can read other components through their public view functions, but can't change them.

---

## Dynamic fields

[Dynamic fields](https://move-book.com/programmability/dynamic-fields) attach data to an object without changing its type. The `Entity` type stays small, and everything else is stored on it as dynamic fields:

- each installed **component**, under its `u64` component ID;
- the **owner actions** and the **admin actions**;
- the entity's access **policy**;
- the entities **docked** with it;
- a lock, while a request is open.

So the game can install new kinds of components, and add new actions, without changing or migrating the `Entity` type.

---

## Receiving objects

An object can own another object. Sui's [transfer to object](https://docs.sui.io/guides/developer/objects/transfers/transfer-to-object) lets a transaction take it back out, using a `Receiving` ticket.

The game keeps each assembly's `AccessCap` on its owner's character, not in their wallet. To act as owner, a transaction borrows the cap from the character with the character's own `AccessCap`, uses it, and puts it back. From [`entity.move`](https://github.com/evefrontier/world-contracts/blob/v1.1.27/contracts/core/sources/entity.move):

```move
public fun borrow_access(
    entity: &mut Entity,
    entity_cap: &AccessCap,
    ticket: Receiving<AccessCap>,
): (AccessCap, ReturnReceipt)

public fun return_access(entity: &mut Entity, cap: AccessCap, receipt: ReturnReceipt)
```

The `ReturnReceipt` is a hot potato, so the cap must go back with `return_access`, or move on with `access_cap::transfer_with_receipt` if it's transferable, in the same transaction. The trading post's `withAssemblyCap` in builder-scaffold does this from TypeScript. See [Smart Character](../smart-assemblies/smart-character.md) and [Access Control and Manifests](access-control-and-manifests.md).

More: [Move book: transfer to object](https://move-book.com/storage/transfer-to-object).

---

## See also

- [Modular Architecture](modular-architecture.md)
- [Writing Your Own Rules](https://github.com/evefrontier/builder-scaffold/blob/main/docs/writing-rules.md) and the [architecture reference](https://github.com/evefrontier/builder-scaffold/blob/main/docs/architecture.md) in builder-scaffold
- [`CONTEXT.md`: the contracts' vocabulary](https://github.com/evefrontier/world-contracts/blob/v1.1.27/CONTEXT.md)
- [Move book](https://move-book.com/)
