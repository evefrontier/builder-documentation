# Wallet

Common problems with [EVE Vault](../eve-vault/introduction-to-eve-vault.md), and how to fix them.

| What you see | What to do |
| --- | --- |
| "Set up your personal access key to continue" | EVE Vault needs a backup key before your first transaction. See [Set up your personal access key](../eve-vault/address-aliases-and-recovery.md#set-up-your-personal-access-key). |
| EVE Vault asks for your PIN again | It locks itself about 10 minutes after you unlock it. Enter your PIN to continue. |
| You forgot your PIN | Use **Forgot PIN** on the lock screen, then sign in again. Your wallet isn't lost. See [Forgot PIN](../eve-vault/using-your-wallet.md#forgot-pin--reset-on-this-device). |
| "No SUI for gas" | Transactions need SUI, even when you send another token. Stillness runs on Sui testnet, where you can get SUI from the [Sui faucet](https://faucet.sui.io/). |
| EVE Vault can't connect to your local network | Check that the network is running and that the RPC URL in **Localnet Settings** is `http://127.0.0.1:9000`. See [Developer & Localnet](../eve-vault/developer-and-localnet.md). |
