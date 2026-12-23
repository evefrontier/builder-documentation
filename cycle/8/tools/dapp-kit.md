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

dapp-kit 0.2.1 needs the world SDK, `@evefrontier/world-sdk`, at 1.1.27 or later, and installs the newest one. To keep it in step with the contracts Stillness runs, pin it with a pnpm override to the version [Interfacing with the World](interfacing-with-the-eve-frontier-world.md#the-world-sdk) recommends, as the [dApp template](https://github.com/evefrontier/builder-scaffold/tree/main/dapps) does in its `pnpm-workspace.yaml`:

```yaml
overrides:
  '@evefrontier/world-sdk': 1.1.32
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
| `hasEveVault` | `boolean` | EVE Vault or the game's own wallet is available. From 0.2.2, also true without the extension, through [EVE Vault on the web](#eve-vault-on-the-web). |
| `handleConnect` | `() => void` | Connect the EVE Frontier Client Wallet or the EVE Vault extension. It never connects other wallets. If neither is installed, 0.2.1 opens the EVE Vault download page, and 0.2.2 connects [EVE Vault on the web](#eve-vault-on-the-web). |
| `connectError` | `Error \| null` | From 0.2.2. Why the last connect failed, until the next one starts. An error from EVE Vault is a `DappError` with a `code`. |
| `handleDisconnect` | `() => void` | Disconnect it. |

### EVE Vault on the web

{% hint style="info" %}
Signing from a mobile browser is available on the PTU servers, Liminality and Penumbra. It isn't on Stillness yet: players there still need the extension or the game.
{% endhint %}

To try it, open your dApp with `?tenant=liminality` or `?tenant=penumbra`.

It needs dapp-kit 0.2.2, which needs the world SDK at 1.1.30 or later:

```bash
pnpm add "@evefrontier/dapp-kit@0.2.2"
```

Stay on 0.2.1 for a dApp that players use on Stillness. With 0.2.2, a player there without the extension gets a popup that can't connect, instead of the download page.

Players without the EVE Vault extension, on a phone for example, can still connect. dapp-kit registers EVE Vault's web app as a wallet, `Eve Vault Web`, and `handleConnect` uses it when neither the game's wallet nor the extension is there. Each request opens a popup on the vault's site, at `/dapp-request`, where the player signs in and approves. If the extension is installed, it is used instead.

In dapp-kit 0.2.2, the web wallet **connects and signs personal messages only**. It can't sign transactions, so sponsored transactions and `useDAppKit().signAndExecuteTransaction` need the extension or the game's wallet. Transaction signing is on its way: see [Transactions in the web popup](#transactions-in-the-web-popup). Signing in to your server, as in [Verifying a Sign-In](../../../dapps/verifying-sign-in.md), works on a phone:

```tsx
import { useDAppKit } from "@mysten/dapp-kit-react";

function SignIn({ nonce }: { nonce: string }) {
  const dAppKit = useDAppKit();

  const signIn = async () => {
    const message = new TextEncoder().encode(`Sign in to My dApp: ${nonce}`);
    const { signature } = await dAppKit.signPersonalMessage({ message });
    // Send signature and the address to your server to verify
  };

  return <button onClick={signIn}>Sign in</button>;
}
```

- **Call it straight from a click.** The connect or sign call opens the popup itself. Browsers, on phones especially, block a popup that opens later, for example after an `await`.
- **Which vault.** The popup is on the vault for the page's `?tenant=`: `https://ptu.evevault.evefrontier.com` for the PTU servers. Set `VITE_EVE_VAULT_WEB_ORIGIN` to use another vault, such as `http://localhost:3005` for one running on your computer. `getVaultWebOrigin()` returns the one in use.
- **Sessions end.** The web wallet disconnects itself when its session expires, or when the vault answers that the site is no longer connected (`not_connected`). Show a connect button again when `isConnected` turns false.
- **Errors.** A refusal rejects with a `DappError` whose `code` is a `DappErrorCode`, such as `user_rejected` or `invalid_request`: the same codes the extension uses. [Handling EVE Vault Errors](../../../dapps/handling-wallet-errors.md) lists them.

A dApp that doesn't use `EveFrontierProvider` can register the same wallet:

```ts
import { registerEveVaultWebWallet } from "@evefrontier/dapp-kit/wallet";

registerEveVaultWebWallet({
  origin: "https://ptu.evevault.evefrontier.com",
  appName: "My dApp",
});
```

Before it shows a request, the popup checks that the page that opened it is on the site the request names. `EveVaultWebWallet` answers that check for you. If you talk to the popup yourself, through `@mysten/window-wallet-core`, see "The origin handshake" in the [dapp-kit README](https://github.com/evefrontier/dapps/blob/main/packages/libs/dapp-kit/README.md#the-origin-handshake).

#### Transactions in the web popup

{% hint style="warning" %}
This isn't on any server yet, and dapp-kit 0.2.2 can't use it. Until both are updated, transactions need the extension or the game's wallet.
{% endhint %}

EVE Vault's web popup is gaining support for transactions your dApp builds itself. The player reviews the transaction in the popup and approves it. The player pays the gas: sponsored transactions aren't supported in the popup.

If you talk to the popup yourself, there are two new requests in the `@mysten/window-wallet-core` protocol. The player must have connected your site first.

| Request `type` | What it does | Reply |
| --- | --- | --- |
| `sign-transaction` | Signs the transaction. Your dApp submits it. | `bytes`, `signature` |
| `sign-and-execute-transaction` | Signs the transaction and submits it. | `bytes`, `signature`, `digest`, `effects` |

Both take:

| Field | What it is |
| --- | --- |
| `transaction` | The transaction as a string: the JSON from `await tx.toJSON()`, or its built bytes in base64. |
| `chain` | The chain to sign for, such as `sui:testnet`. It must be the one EVE Vault is on, or the request is refused with `wrong_network`. |
| `address` | The connected address. |
| `session` | The session from the `connect` reply. |

`bytes`, `signature` and `effects` are base64.

Don't resend a `sign-and-execute-transaction` request after `outcome_unknown`, or if the popup closes without a reply: the transaction may already have run. Check the chain first. [Handling EVE Vault Errors](../../../dapps/handling-wallet-errors.md) lists the other codes.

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

To build calls to the world contracts, use `@evefrontier/world-sdk`. The [architecture reference](https://github.com/evefrontier/builder-scaffold/blob/main/docs/architecture.md) shows how.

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
