# Interfacing with the EVE Frontier World

{% hint style="info" %}
Cycle 8's world contracts are live on Stillness. They are still in development, so details may still change.
{% endhint %}

Your scripts and dApps work with the EVE Frontier world in two ways:

- **Writing**: send transactions that call the world contracts, for example to use an action on a structure.
- **Reading**: query what's on-chain, such as entities, their inventories and power, and the events transactions leave behind.

This page gives the overview. The detail, with working code, is in [builder-scaffold](https://github.com/evefrontier/builder-scaffold): the [architecture reference](https://github.com/evefrontier/builder-scaffold/blob/main/docs/architecture.md) covers building transactions, and the [events reference](https://github.com/evefrontier/builder-scaffold/blob/main/docs/events.md) lists every event.

---

## Writing to the world

### The world SDK

[`@evefrontier/world-sdk`](https://www.npmjs.com/package/@evefrontier/world-sdk) is a TypeScript library that builds the world contract calls for you. Its source is in [world-contracts](https://github.com/evefrontier/world-contracts/tree/v1.1.27/sdk/world-sdk), and its version matches the world-contracts release it was built from. It works with the [Sui TypeScript SDK](https://sdk.mystenlabs.com/typescript), `@mysten/sui` version 3:

```bash
pnpm add @evefrontier/world-sdk@1.1.27 @mysten/sui
```

Install the version that matches the contracts on the server you build for. Stillness runs world-contracts 1.1.27, and a newer SDK can build calls those contracts don't have yet.

#### Pointing the SDK at Stillness

SDK versions up to 1.1.30 were published before Stillness was deployed, so they don't include its details: `getWorldConfig("live")` fails with `env "live" is not deployed yet`. Until you use a version that has them, load them from world-contracts. Download [`deployments/live/world.json`](https://github.com/evefrontier/world-contracts/blob/main/deployments/live/world.json):

```bash
curl -o world.live.json https://raw.githubusercontent.com/evefrontier/world-contracts/main/deployments/live/world.json
```

Then load it, and set `env` to `live`:

```typescript
import { createWorldClient, deriveObjectId, loadWorldConfig } from "@evefrontier/world-sdk";

const world = { ...loadWorldConfig("world.live.json"), env: "live" as const };
const client = createWorldClient({ config: world });

// The object ID of an assembly, from its in-game ID.
const entityId = deriveObjectId(world, { id: 1000000012345n, tenant: "stillness" });
```

Don't leave out `env: "live"`. `loadWorldConfig` marks every file it loads as a local network, so without it the client connects to `127.0.0.1:9000` instead of Sui testnet. `loadWorldConfig` reads a file, so it works in Node.js scripts, not in a browser.

Each SDK function adds one or more calls to a Sui `Transaction`. It names the world packages by their [MVR](https://www.moveregistry.com/) names, such as `@evefrontier/world-core`, so you don't set package IDs. The SDK's `createWorldClient` gives you a Sui gRPC client that resolves those names. See [World upgrades](world-upgrades.md) for the names and how they follow upgrades.

You can also call the contracts from any other Sui SDK, such as [Rust](https://docs.sui.io/references/rust-sdk), by building the same calls yourself.

### The request flow

In Cycle 8, you use a ship or structure through its **actions**. Each action is a list of requirements, and a transaction meets them one at a time, in order, inside a **request** ([Modular Architecture](../smart-contracts/modular-architecture.md) explains why). Every use of an action has the same shape:

1. **Start the action** with `entity::interact`. It returns the request: the checklist of the action's requirements.
2. **Meet each requirement**, in the order the action lists them, by calling the function that handles it, such as `inventory::deposit` for a deposit requirement.
3. **Complete the request** with `entity::complete_request`. It fails if any requirement is left, and then nothing in the transaction happens.

With the world SDK, the same flow looks like this:

```typescript
import { completeRequest, interact } from "@evefrontier/world-sdk";
import { Transaction } from "@mysten/sui/transactions";

const tx = new Transaction();
const entity = tx.object(entityId);

// 1. Start the action.
const request = interact(tx, world, entity, "mytribe_exchange");

// 2. Meet each requirement, in the order the action lists them,
//    for example with deposit(), withdraw() or verifyOwner().

// 3. Complete the request.
completeRequest(tx, world, entity, request);
```

`world` is the SDK's `WorldConfig`. For Stillness, see [Pointing the SDK at Stillness](#pointing-the-sdk-at-stillness). The scaffold's examples load it from their local network's `world.json` with `loadWorldConfig`.

To see the flow in full, read the trading post's [`world.ts`](https://github.com/evefrontier/builder-scaffold/blob/main/examples/trading-post/scripts/src/lib/world.ts). Its `buildTrade` makes one transaction with three requests: take items out of the player's ship, run the trading post's trade action, and put the new items into the ship. [Tutorial: Trade at a Trading Post](../smart-contracts/tutorial-trading-post.md) walks through it.

### Who pays gas

Whoever signs a transaction pays its gas. A player who uses a builder's action pays for it themselves.

The game pays gas for its own actions that the game client sends, such as refuelling. A dApp can also ask the game to pay for a few actions, through EVE Vault with dapp-kit's `useSponsoredTransaction` hook. You don't build these transactions: you name the action and what it applies to, and the game's service builds them. The actions a dApp can send this way are:

| Action | What it does |
| --- | --- |
| `UPDATE_METADATA` | Change an assembly's name, description and URL |
| `SET_POWER_GRID` | Switch an assembly's power grid on or off |
| `MANIFEST_CREATE`, `MANIFEST_ATTACH`, `MANIFEST_DETACH` | Create a manifest, or set or remove an assembly's main manifest |
| `MANIFEST_ADD_CHARACTERS`, `MANIFEST_REMOVE_CHARACTERS` | Change who is on a manifest |

An action on an assembly names it by its in-game ID, `key.id`, as a decimal string, not by its object ID. An action on a manifest names the manifest by its object ID:

```tsx
import {
  SponsoredTransactionActions,
  useSmartObject,
  useSponsoredTransaction,
} from "@evefrontier/dapp-kit";

export function PowerOnButton() {
  const { entity } = useSmartObject();
  const { mutateAsync: sendTx, isPending } = useSponsoredTransaction();

  // Switch the assembly's power grid on.
  const powerOn = async () => {
    if (!entity) return;
    const result = await sendTx({
      txAction: SponsoredTransactionActions.SET_POWER_GRID,
      entityId: entity.key.id,
      on: true,
    });
    console.log("Transaction digest:", result.digest);
  };

  return (
    <button onClick={powerOn} disabled={isPending || !entity}>
      Power on
    </button>
  );
}
```

The wallet must be EVE Vault, and the signer must be allowed to make the change, for example by owning the assembly. See [Access Control and Manifests](../smart-contracts/access-control-and-manifests.md) for manifests, and [dApps Quick Start](../dapps/builder-dapps-quick-start.md) to set up a dApp.

---

## Reading from the world

We use Sui's [GraphQL](https://docs.sui.io/guides/developer/accessing-data/query-with-graphql) service for events and queries by type, and [gRPC](https://docs.sui.io/guides/developer/accessing-data/grpc-overview) for reading objects. In a React dApp, [dapp-kit](dapp-kit.md) reads entities for you, for example with `useSmartObject`.

### Type strings

To query by type, you need the type's full name: `<package>::<module>::<Type>`, where `<package>` is the **original ID** of the package that defines it. GraphQL doesn't accept MVR names, so look the type up first. MVR's API returns it:

```
https://testnet.mvr.mystenlabs.com/v1/type-resolution/@evefrontier/world-core::entity::Entity
```

On Stillness, that's `0x69391a9f041505d76bca1377f013a71c3330512925a2ba8b66585cd459a63c68::entity::Entity`. The original ID never changes, even after an upgrade. See [World upgrades](world-upgrades.md#which-id-to-use).

### GraphQL

**Find entities by type.** Every ship, structure and character is an `Entity`:

```graphql
query GetEntities($type: String!) {
  objects(first: 10, filter: { type: $type }) {
    pageInfo {
      hasNextPage
      endCursor
    }
    nodes {
      address
      asMoveObject {
        contents {
          json
        }
      }
    }
  }
}
```

```json
{
  "type": "0x69391a9f041505d76bca1377f013a71c3330512925a2ba8b66585cd459a63c68::entity::Entity"
}
```

Each entity's `json` includes its `key` (its in-game `id` and `tenant`), `access_cap_id` and `component_ids`. Try it in the [testnet GraphQL IDE](https://graphql.testnet.sui.io/graphql), with the variables in its Variables panel.

**Find a wallet's character.** The owner of an entity holds its `AccessCap`. A player's wallet holds the cap for their character, and the character holds the caps for their ships and structures. So list the `AccessCap` objects a wallet owns, and read each one's `entity`:

```graphql
query GetAccessCaps($owner: SuiAddress!, $type: String!) {
  address(address: $owner) {
    objects(first: 50, filter: { type: $type }) {
      nodes {
        address
        contents {
          json
        }
      }
    }
  }
}
```

```json
{
  "owner": "0x<wallet address>",
  "type": "0x69391a9f041505d76bca1377f013a71c3330512925a2ba8b66585cd459a63c68::access_cap::AccessCap"
}
```

Run the same query with the character's object ID as `owner` to find the caps for its ships and structures. The trading post's [`world.ts`](https://github.com/evefrontier/builder-scaffold/blob/main/examples/trading-post/scripts/src/lib/world.ts) does the same with gRPC in `accessCapEntities`.

### gRPC

For reading objects, and for higher throughput and streaming, use [gRPC](https://docs.sui.io/guides/developer/accessing-data/grpc-overview). In TypeScript, `SuiGrpcClient` from `@mysten/sui/grpc` is the client; the world SDK's `createWorldClient` returns one. From the command line:

```bash
# List the objects an address owns
grpcurl -d '{ "owner": "<Sui address>" }' fullnode.testnet.sui.io:443 sui.rpc.v2.StateService/ListOwnedObjects
```

Some reads are easier as Move view functions, such as `inventory::balance_of` or `entity::owner_action_names`. You run them in a simulated transaction, which sends nothing. The trading post's `itemBalances` and `ownerActionNames` show how.

### Events

Transactions leave events, such as items deposited, power switched or a killmail recorded. Query them by type with GraphQL. An event's type uses its package's original ID, like any other type:

```graphql
{
  events(
    last: 20
    filter: { type: "0x08f6ccd3c9759f6982d9275d4300315f4d3daf58db106435efb344498b5da53d::item::ItemMinted" }
  ) {
    nodes {
      timestamp
      contents {
        json
      }
    }
  }
}
```

That's the 20 latest `ItemMinted` events of `@evefrontier/world-inventory` on Stillness: items moved from the game into on-chain storage. `ItemBurned` is the way back. `ItemDeposited` and `ItemWithdrawn` are for items that move between on-chain inventories, as in a trade. A query for a type that has no events yet returns an empty list, not an error. Every Cycle 8 event, with its fields and units, is in builder-scaffold's [events reference](https://github.com/evefrontier/builder-scaffold/blob/main/docs/events.md). Store events off-chain, or subscribe to them, for dashboards, alerts and bots. The scaffold's [dashboard example](https://github.com/evefrontier/builder-scaffold/tree/main/examples/dashboard) is one.

---

## See also

- [Architecture reference](https://github.com/evefrontier/builder-scaffold/blob/main/docs/architecture.md) and [events reference](https://github.com/evefrontier/builder-scaffold/blob/main/docs/events.md) in builder-scaffold
- [Modular Architecture](../smart-contracts/modular-architecture.md)
- [World upgrades](world-upgrades.md)
- [dApps Quick Start](../dapps/builder-dapps-quick-start.md)
- [Sui GraphQL](https://docs.sui.io/guides/developer/accessing-data/query-with-graphql) and [Sui gRPC](https://docs.sui.io/guides/developer/accessing-data/grpc-overview)
