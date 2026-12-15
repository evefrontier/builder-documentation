# Connecting In-Game

{% hint style="info" %}
Cycle 8's world contracts are deployed, and you can use them on a server where Cycle 8 is live. They are still in development, so details may still change.
{% endhint %}

Every assembly has a **base dApp**, made by EVE Frontier. When you interact with an assembly in the game, the game's browser opens it. An owner can also give an assembly a dApp of their own, which then opens inside the base dApp.

## The base dApp

The base dApp shows the assembly that the game opened it for. Its source is in the [dapps repository](https://github.com/evefrontier/dapps/tree/main/packages/apps/assembly), built on [dapp-kit](../tools/dapp-kit.md).

In the game, it connects to the game's own wallet when it loads, so you don't have to click anything.

Anyone can see:

- the assembly's name, description and owner
- its power: whether it's on, its generators, fuel and modules
- what's in its inventories

What else you can do in the base dApp depends on who you are:

| You are | You can also |
| --- | --- |
| The owner | Switch the power on and off, edit the name, description and dApp URL, and choose which manifest the assembly follows |
| On the assembly's manifest | Switch the power on and off |
| Anyone else | Nothing more, unless the owner made the assembly open or it was abandoned. Then you can do what manifest members can. |

Who shares control is set with a [manifest](../smart-contracts/access-control-and-manifests.md). Anyone can create one, and only its author adds or removes characters. The owner makes the assembly follow a manifest they wrote or are on.

The base dApp shows modules, generators and inventories but doesn't change them. On-chain, manifest members can also switch modules and generators and move items, so your own dApp can offer that.

## Sponsored actions

What you do in the base dApp is sent as a **sponsored transaction**: it's a real on-chain transaction, but EVE Frontier pays the gas, so it costs you nothing. Each action names the assembly by its in-game ID. The sponsored actions are:

- editing the name, description and dApp URL
- switching the power grid on or off
- creating a manifest, sharing an assembly with the characters on it, and adding or removing characters

The chain still checks that you're allowed: only the owner can edit the details and choose the manifest, only a manifest's author can change its list, and only the owner or a character on the manifest can switch the power. [dApp Kit](../tools/dapp-kit.md) shows how your own dApp can send the same actions.

## Give an assembly your own dApp

The owner can set a dApp URL on an assembly:

1. Open the assembly's base dApp.
2. Edit the assembly's details and enter the dApp URL. It must be an `https` address; one typed without `https://` is saved with it.
3. Save. The name, description and URL are saved together in one sponsored transaction.

The URL is stored on-chain in the assembly's metadata. To remove it, clear the field and save. An assembly with no metadata on-chain has no details to edit.

Once a URL is set, the base dApp shows it in its own tab, open first. It loads your dApp with the assembly's `itemId` and `tenant` added to the URL, so a dApp built with dapp-kit shows the right assembly with no setup. The base dApp doesn't load a URL on its own address.

## Using an owner's dApp

An owner's dApp is made and run by that owner, not by EVE Frontier. Check what a transaction does before you approve it.

Only the actions listed above are sponsored. A transaction that the owner's dApp builds itself, such as a call to their own contract, is paid for by your wallet, so you need SUI for gas. Stillness runs on Sui testnet, where you can get SUI from the [Sui faucet](https://faucet.sui.io/).

You can also open any dApp outside the game: see [Connecting from an External Browser](connecting-from-an-external-browser.md).
