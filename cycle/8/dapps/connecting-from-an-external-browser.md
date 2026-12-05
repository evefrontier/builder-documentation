# Navigating in an external browser

{% hint style="danger" %}
**⚠️ NOT YET UPDATED FOR CYCLE 8**

This page is a copy of [Navigating in an external browser](../../../dapps/connecting-from-an-external-browser.md), which describes the game before Cycle 8. It hasn't been rewritten for Cycle 8 yet, so parts of it are wrong for Cycle 8. What needs changing: check the environment names and URLs for Cycle 8.
{% endhint %}


The dApp uses the [Sui Wallet Standard](https://docs.sui.io/standards/wallet-standard) to enable discoverability with Sui wallets. The only wallet currently supported with the EVE Frontier dApps is [Eve Vault](/EveVault).

Open a browser and connect to [https://dapps.evefrontier.com/?tenant=stillness](https://test.dapps.evefrontier.com/?tenant=stillness) (Stillness) or [https://uat.dapps.evefrontier.com/?tenant=utopia](https://uat.dapps.evefrontier.com/?tenant=utopia) (Utopia).

![Eve dApp Connect View](../../../dapps/images/connect-evevault.png)

Click on Connect with EVE Vault. This will prompt your EVE Vault extension to connect. If EVE Vault is currently locked, you will see a pop-up with a prompt to enter your PIN.

![Eve Vault Unlock Popup](../../../dapps/images/dapp-evevault-unlock.png)

### Connected tenant and itemId

The selected assembly is determined by using query parameters from the URL. `?tenant` and `?itemId` must be defined.

ItemId is the in-game game item ID, e.g. `1000000012345`.

Your completed URL should look something like `https://dapps.evefrontier.com/?tenant=stillness&itemId=12345...`