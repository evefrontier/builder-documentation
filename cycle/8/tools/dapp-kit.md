# dApp Kit

{% hint style="info" %}
Cycle 8's world contracts are live on Stillness. They are still in development, so details may still change.
{% endhint %}

`@evefrontier/dapp-kit` is a React library for EVE Frontier dApps. It connects to EVE Vault, reads one world entity, such as a ship or a storage structure, and sends sponsored transactions that the player doesn't pay gas for. Version 0.2 is the Cycle 8 version.

The [dApp template in builder-scaffold](https://github.com/evefrontier/builder-scaffold/tree/main/dapps) is a working app built on it. To run it, see the [dApps Quick Start](../dapps/builder-dapps-quick-start.md). The full API reference is on the [TypeDoc site](https://sui-docs.evefrontier.com/).

---

## Install

```bash
pnpm add "@evefrontier/dapp-kit@^0.2.1" @tanstack/react-query @mysten/dapp-kit-react @mysten/sui react react-dom
```

Use dapp-kit 0.2, the version for Cycle 8. 0.1 only works with Cycle 7. Keep the quotes around the version: without them, Command Prompt drops the `^`.

dapp-kit 0.2.1 needs the world SDK, `@evefrontier/world-sdk`, at 1.1.27 or later, and installs the newest one. To keep it in step with the contracts Stillness runs, pin it to that version with a pnpm override, as the [dApp template](https://github.com/evefrontier/builder-scaffold/tree/main/dapps) does in its `pnpm-workspace.yaml`:

```yaml
overrides:
  '@evefrontier/world-sdk': 1.1.27
```

Keep `react`, `@tanstack/react-query`, `@mysten/dapp-kit-react` and `@mysten/sui` on the same major versions as dapp-kit's own dependencies (React 19, dApp Kit React 3, Sui SDK 3), or you can get type and runtime mismatches. dapp-kit also has `@wallet-standard/ui` as a peer dependency, which pnpm installs for you.

{% hint style="info" %}
**Upgrading from 0.1?** 0.2 reads Cycle 8 world entities. The Cycle 7 API is gone: `Assemblies`, `AssemblyType`, `getAssemblyWithOwner` and the other assembly helpers are removed, and `useSmartObject()` returns `entity` and `entityOwner` instead of `assembly`.
{% endhint %}

---

## Set up the provider

Wrap your app in `EveFrontierProvider`. It needs a React Query `QueryClient`.

```tsx
import { EveFrontierProvider } from "@evefrontier/dapp-kit";
import { QueryClient } from "@tanstack/react-query";
import ReactDOM from "react-dom/client";
import App from "./App";

const queryClient = new QueryClient();

ReactDOM.createRoot(document.getElementById("root")!).render(
  <EveFrontierProvider queryClient={queryClient}>
    <App />
  </EveFrontierProvider>,
);
```

The provider sets up React Query, the Mysten dApp Kit (Sui client and wallets), the wallet connection, the selected entity and notifications. It keeps the entity up to date: by default it listens for the entity's events over a GraphQL subscription and falls back to polling. Pass `updateTransport="polling"` to poll only.

Pass `autoConnect` to connect the game's own wallet, the EVE Frontier Client Wallet, as soon as the dApp loads in the game. It's off by default. If the player disconnects, it stays disconnected next time.

---

## Choose the entity

The dApp shows one entity. dapp-kit picks it once, when the page loads:

1. If `VITE_OBJECT_ID` is set, it's the entity's Sui object ID.
2. Otherwise the `?itemId=` URL parameter is the entity's in-game ID, the `id` in its `EntityKey`. dapp-kit works out the object ID from it. The `?tenant=` parameter says which server the ID is on; without it, dapp-kit uses `stillness`.

So `https://your-dapp.example/?itemId=1000000012345` shows that entity on Stillness. When the game's base dApp opens an assembly's own dApp, it adds both parameters for you (see [Connecting In-Game](../dapps/connecting-in-game.md)).

| Setting | What it does |
| --- | --- |
| `VITE_OBJECT_ID` | A Sui object ID to show. If set, it wins over `?itemId=`. |
| `VITE_EVE_WORLD_TIER` | Which world packages to read. Leave it empty to read Stillness. |

You don't set package IDs. dapp-kit finds each world package, such as `world-core` and `world-inventory`, through its [MVR](https://www.moveregistry.com/) name, and calls the latest version of a package after an upgrade.

---

## Hooks

All hooks must be used inside `EveFrontierProvider`.

### `useConnection()`

The wallet connection.

| Field | Type | What it is |
| --- | --- | --- |
| `isConnected` | `boolean` | A wallet is connected. |
| `walletAddress` | `string \| undefined` | The connected address. |
| `isConnecting` | `boolean` | A connection, or the restore of an earlier one, is in progress. |
| `currentAccount` | `WalletAccount \| null` | The connected account. |
| `hasEveVault` | `boolean` | EVE Vault or the game's own wallet is available. |
| `handleConnect` | `() => void` | Connect the EVE Frontier Client Wallet or EVE Vault. It never connects other wallets. If neither is installed, it opens the EVE Vault download page. |
| `handleDisconnect` | `() => void` | Disconnect it. |

### `useSmartObject()`

The selected entity.

| Field | Type | What it is |
| --- | --- | --- |
| `entity` | `EntityData \| null` | The entity and its components. |
| `entityOwner` | `EntityOwner \| null` | Who holds the entity's access capability, and their character. |
| `loading` | `boolean` | The entity is loading. |
| `error` | `string \| null` | Why it couldn't be loaded. |
| `refetch` | `() => Promise<void>` | Load it again, for example after a transaction. |
| `tenant` | `string` | The server the entity is on. |

The main fields of `EntityData`:

| Field | What it holds |
| --- | --- |
| `id` | The Sui object ID. |
| `key` | `{ id, tenant }`: the in-game ID and server. |
| `metadata` | `{ name, description, url }`, or `null` if it has none. `url` is the assembly's dApp URL. |
| `powerGrid` | The power grid: `on`, generators, fuel bays and modules. `null` if it has none. |
| `inventories` | Each inventory with its `capacity`, `used` and `items` (`typeId`, `quantity`, `volume`). |
| `controllers` | Character IDs allowed to control it, or `null`. |
| `manifestId` | The manifest its policy follows, or `null`. |
| `actions` | Each action with its `requirements`. |
| `inFlight` | `true` while a transaction on it is in progress. |

Numbers that are `u64` or fixed point on-chain are decimal strings, so no precision is lost. [Items, Fuel and Units](../smart-contracts/items-fuel-and-units.md) explains the units.

`entityOwner.kind` is `wallet` when a wallet holds the access capability, `character` when a character holds it (`walletAddress` is then that character's wallet), and `object` or `none` otherwise.

### `useSponsoredTransaction()`

Sends an action that EVE Frontier pays the gas for. It's a React Query mutation: call `mutate` or `mutateAsync`. Only wallets that support EVE Frontier's sponsored transactions, such as EVE Vault, can send them. Any other wallet throws `WalletSponsoredTransactionNotSupportedError`.

Pick the action with `txAction`, from `SponsoredTransactionActions`:

| `txAction` | Other fields | What it does |
| --- | --- | --- |
| `UPDATE_METADATA` | `entityId`, `metadata: { name, description, url }` | Set an assembly's name, description and dApp URL. All three are set together; send `""` to clear one. |
| `SET_POWER_GRID` | `entityId`, `on` | Switch an assembly's power grid on or off. |
| `MANIFEST_CREATE` | `name` | Create a manifest. The signer gets its capability. |
| `MANIFEST_ATTACH` | `entityId`, `manifestId` | Make an assembly follow a manifest. |
| `MANIFEST_DETACH` | `entityId` | Stop an assembly following its manifest. |
| `MANIFEST_ADD_CHARACTERS` | `manifestId`, `characterIds` | Add characters to a manifest. |
| `MANIFEST_REMOVE_CHARACTERS` | `manifestId`, `characterIds` | Remove characters from a manifest. |

`entityId` is the in-game ID, `entity.key.id`, not the object ID. On success it returns `{ digest, executionStatus, executionErrorMessage? }`. [Access Control and Manifests](../smart-contracts/access-control-and-manifests.md) explains what manifests do.

```tsx
import {
  SponsoredTransactionActions,
  useSmartObject,
  useSponsoredTransaction,
} from "@evefrontier/dapp-kit";

function PowerButton() {
  const { entity, refetch } = useSmartObject();
  const { mutateAsync, isPending } = useSponsoredTransaction();
  if (!entity?.powerGrid) return null;

  const on = !entity.powerGrid.on;
  const toggle = async () => {
    await mutateAsync({
      txAction: SponsoredTransactionActions.SET_POWER_GRID,
      entityId: entity.key.id,
      on,
    });
    await refetch();
  };

  return (
    <button onClick={toggle} disabled={isPending || entity.inFlight}>
      {on ? "Switch on" : "Switch off"}
    </button>
  );
}
```

The chain still checks who may act: only the owner, or a character the owner has shared the permission with, gets through.

### Other hooks

| Hook | Returns |
| --- | --- |
| `useNotification()` | `notify({ type, message, txHash? })` to show a message, with `type` from `Severity`. |
| `useEntityRole()` | `role`: `'shell'` (the owner), `'controller'` or `'visitor'`, for the connected wallet on the selected entity. |
| `useEntityControllers()` | `controllers`: character IDs on the entity's access list and its manifest. |
| `useEntityManifest()` | A React Query result whose `data` is the entity's manifest (`id`, `name`, `characters`), or `null`. |
| `useOwnedManifests()` | The manifests the connected wallet holds the capability of. |
| `useMemberManifests(characterIds)` | The manifests those characters are on. |
| `useCharacterSearch(query)` | `results`: characters whose name matches, each with `characterId`, `keyId`, `name` and `walletAddress`. |
| `useTypeNames(typeIds)` | A map from item type ID to its name. |

---

## Your own transactions

For a transaction your dApp builds itself, such as one that calls your own contract, use the Mysten dApp Kit's `useDAppKit()`. The player's wallet signs it and pays the gas.

```tsx
import { useDAppKit } from "@mysten/dapp-kit-react";
import { Transaction } from "@mysten/sui/transactions";

function CallMyContract() {
  const dAppKit = useDAppKit();

  const send = async () => {
    const tx = new Transaction();
    tx.moveCall({ target: "0xYOUR_PACKAGE::my_module::my_function" });
    const result = await dAppKit.signAndExecuteTransaction({ transaction: tx });
    if (result.FailedTransaction) throw new Error("transaction failed");
    console.log(result.Transaction.digest);
  };

  return <button onClick={send}>Send</button>;
}
```

To build calls to the world contracts, use `@evefrontier/world-sdk`. For Stillness, it needs [one extra step](interfacing-with-the-eve-frontier-world.md#pointing-the-sdk-at-stillness). The [architecture reference](https://github.com/evefrontier/builder-scaffold/blob/main/docs/architecture.md) shows how.

---

## Reading data yourself

When `useSmartObject()` isn't enough, dapp-kit has functions that read the chain through Sui GraphQL. Each GraphQL helper returns `{ data?, errors? }`.

| Function | What it does |
| --- | --- |
| `fetchEntity(objectId)` and `parseEntity(raw)` | Read any entity and parse it into `EntityData`. |
| `fetchEntityOwner(accessCapId)` | Find who holds an access capability, as `EntityOwner`. |
| `getObjectId(itemId, tenant)` | Work out an entity's object ID from its in-game ID. |
| `fetchManifest(manifestId)` | Read a manifest. |
| `getObjectWithJson(address)` | Read any object and its contents as JSON. |
| `getOwnedObjectsByType(owner, type)` | List the objects a wallet owns of one type. |
| `executeGraphQLQuery(query, variables)` | Run your own GraphQL query. |
| `getWorldType(key)` | The full Move type of a world type, such as `core::entity_key::EntityKey`. |
| `getWorldPackageId(pkg)` | The ID a world package was first published at. |

There are also helpers for display, such as `abbreviateAddress`, and for power and fuel, such as `gridSummary` and `fuelBurnPerHour`. The [TypeDoc site](https://sui-docs.evefrontier.com/) lists them all.
