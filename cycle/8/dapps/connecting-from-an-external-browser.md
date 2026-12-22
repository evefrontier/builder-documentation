# Connecting from an External Browser

{% hint style="info" %}
Cycle 8's world contracts are live on Stillness. They are still in development, so details may still change.
{% endhint %}

A dApp doesn't have to run inside the game. You can open it in an ordinary web browser, such as Chrome, and connect your wallet there. This is how you test your own dApp while you build it.

## Before you begin

- Install [EVE Vault](../../../eve-vault/browser-extension.md) in your browser and sign in. EVE Vault is the wallet EVE Frontier dApps connect to. On some servers you can connect without the extension, on a phone for example: see [Connect without the extension](#connect-without-the-extension).
- Have a dApp to open: your own, such as the [dApp template](builder-dapps-quick-start.md) running on your computer, or one another builder has published.

## Say which assembly to show

A dApp built with [dapp-kit](../tools/dapp-kit.md) shows one assembly at a time. In a browser, you choose it with parameters in the URL:

| Parameter | What it is |
| --- | --- |
| `itemId` | The assembly's in-game ID, the `id` in its on-chain `EntityKey`. The dApp works out the assembly's object ID from it. |
| `tenant` | The server the assembly is on. Optional: without it, the dApp uses Stillness (`stillness`). |

For example, to open the template on your computer for an assembly on Stillness:

```
http://localhost:5173/?itemId=1000000012345
```

Put the real ID of your assembly in place of `1000000012345`.

When you develop, you can set `VITE_OBJECT_ID` in the dApp's `.env` to an assembly's Sui object ID instead. If it's set, the dApp ignores `itemId`.

## Connect EVE Vault

1. Open the dApp's URL.
2. Click the dApp's connect button, such as **Connect Wallet** in the template.
3. If EVE Vault is locked, it asks for your PIN. Enter it.
4. Approve the connection in EVE Vault.

The dApp now shows your wallet address. When you come back later in the same browser, it reconnects without asking.

## Connect without the extension

{% hint style="info" %}
This is available on the PTU servers, Liminality and Penumbra, and the UAT servers, Utopia and Umbra. Signing in on UAT only works from Fenris Creations' own network. It isn't on Stillness yet: there you need the extension or the game.
{% endhint %}

If EVE Vault isn't installed in the browser, as on a phone, a dApp built with dapp-kit 0.2.2 connects through EVE Vault on the web:

1. Click the dApp's connect button. A popup opens on EVE Vault's site.
2. Sign in to EVE Vault in the popup, if you aren't already.
3. Approve the connection. The popup closes and the dApp shows your wallet address.

When the dApp asks you to sign a message, for example to sign in to its server, the popup opens again for you to approve. If your browser blocks the popup, allow popups for the dApp's site and click again.

EVE Vault on the web connects and signs messages only. It can't sign transactions, so actions that change an assembly need the extension or the game. The connection lasts until its session expires; then the dApp asks you to connect again. Builders: see [EVE Vault on the web](../tools/dapp-kit.md#eve-vault-on-the-web) in dApp Kit.

## What you can do from a browser

Reading works for anyone, with or without a wallet. To change anything, you need to be the assembly's owner, or a character the owner has shared that action with. See [Access Control and Manifests](../smart-contracts/access-control-and-manifests.md).

Some actions, such as renaming an assembly or switching its power, are sponsored: EVE Frontier pays the gas. Transactions a dApp builds itself are paid for by your wallet. [dApp Kit](../tools/dapp-kit.md) lists the sponsored actions.
