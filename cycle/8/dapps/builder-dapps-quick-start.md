# dApps Quick Start

{% hint style="info" %}
Cycle 8's world contracts are live on Stillness. They are still in development, so details may still change.
{% endhint %}

[builder-scaffold](https://github.com/evefrontier/builder-scaffold) has two places to start a dApp:

- **The dApp template**, in [`dapps/`](https://github.com/evefrontier/builder-scaffold/tree/main/dapps). It connects to EVE Vault and shows one world entity, such as a storage structure, with its owner, power and inventories. Use it as the start of your own dApp. It uses dapp-kit 0.2.1 with the world SDK at 1.1.32, the closest version to the contracts Stillness runs. With its default settings, it reads Stillness.
- **The trading post's dApp**, in [`examples/trading-post/dapp/`](https://github.com/evefrontier/builder-scaffold/tree/main/examples/trading-post/dapp). It's part of a full example that runs on a local network. [Tutorial: Trade at a Trading Post](../smart-contracts/tutorial-trading-post.md) walks through it.

Both use React, Vite and the [Mysten dApp Kit](https://sdk.mystenlabs.com/dapp-kit). The template also uses [`@evefrontier/dapp-kit`](../tools/dapp-kit.md) 0.2, the Cycle 8 version, and the trading post's dApp uses the world SDK.

## Before you begin

- Set up the tools on [Environment Setup](../quickstart/environment-setup.md): Git, Node.js 26 (the latest LTS release) and pnpm 12 or later.
- Install [EVE Vault](../../../eve-vault/browser-extension.md), the wallet the dApps connect to.

## Run the dApp template

```bash
git clone https://github.com/evefrontier/builder-scaffold.git
cd builder-scaffold/dapps
cp .envsample .env
pnpm install
pnpm dev
```

In Command Prompt, use `copy .envsample .env` instead of `cp`.

Then open [http://localhost:5173](http://localhost:5173) and click **Connect Wallet** to connect EVE Vault. To see an entity, add its ID to the address, such as `http://localhost:5173/?itemId=<ID>`, or set `VITE_OBJECT_ID` (see below). Without one, the page shows no entity. Use the assembly's own ID, not the ID of one of its modules: a module's ID gives "Object not found or not an entity".

If another Vite app is already running, such as the trading post's dApp, the template starts on the next free port, such as 5174. The terminal shows the address.

## Settings

The template reads two settings from `.env`:

| Setting | What it does |
| --- | --- |
| `VITE_OBJECT_ID` | The world entity to show. If it's empty, the dApp uses the `?itemId=` parameter in its URL. |
| `VITE_EVE_WORLD_TIER` | Which game server's world packages to read. If it's empty, the dApp uses the `?tenant=` parameter in its URL, and without that, Stillness. |

You don't set package IDs. In Cycle 8 the world is made up of several packages, such as `world-core` and `world-inventory`, and dapp-kit finds the right ones for the server through their [MVR](https://www.moveregistry.com/) names. When a package is upgraded, your dApp picks up the new version without a change to `.env`.

The [template's readme](https://github.com/evefrontier/builder-scaffold/blob/main/dapps/readme.md) lists which dapp-kit hooks it uses and where, and how to build it for production with `pnpm build`.
