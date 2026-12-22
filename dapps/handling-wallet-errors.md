# Handling EVE Vault Errors

When EVE Vault can't complete a request from your dApp, the promise rejects with an `Error` that has a `code` property. The code says what went wrong, so you can show the player the right next step: ask them to unlock the Vault, connect the site, or simply try again.

Use the `code`, not the message. Error messages are written for people and may change between releases. Codes don't.

This applies to every request EVE Vault answers: connect, disconnect, `signPersonalMessage`, `signTransaction`, `signAndExecuteTransaction` and sponsored transactions. `@evefrontier/dapp-kit` passes the wallet's error through unchanged.

## Error codes

| Code | What happened | What to show the player |
| --- | --- | --- |
| `user_rejected` | The player declined, or closed the approval window without answering. | Nothing, or a quiet note. Don't treat it as a failure. |
| `vault_locked` | The Vault is locked or not set up yet. | Ask them to unlock EVE Vault, then try again. |
| `not_logged_in` | The player isn't logged in to EVE Vault, or their session has ended. | Ask them to log in to EVE Vault, then try again. |
| `not_connected` | Your site isn't connected to EVE Vault. | Connect first, then repeat the request. |
| `wrong_network` | Your site is connected, but not on the chain the request is for. | Ask them to connect on the right network. |
| `alias_required` | The address needs an address alias before it can sign. | Point them to [Address Aliases & Recovery](../eve-vault/address-aliases-and-recovery.md). |
| `busy` | Another approval is already open in EVE Vault, or a newer sign-in replaced this one. | Ask them to finish or close the open approval, then try again. |
| `timeout` | No answer arrived within two minutes. | Let them try again. |
| `outcome_unknown` | The approval window closed while the transaction was being submitted. It may still have executed. | Check the chain for the transaction before letting them retry. |
| `invalid_request` | EVE Vault refused the request itself, for example a malformed transaction or one it couldn't verify. | Treat it as a bug in your dApp; retrying won't help. |
| `unsupported` | This EVE Vault server can't do what was asked, for example sponsored transactions on a server that doesn't offer them yet. | Explain that the feature isn't available here. |
| `internal_error` | Anything else. | Show the error message and let them try again. |

New codes may be added. Treat any code you don't recognise as `internal_error`.

## Example

```ts copy
type VaultErrorCode =
  | 'user_rejected'
  | 'vault_locked'
  | 'not_logged_in'
  | 'not_connected'
  | 'wrong_network'
  | 'alias_required'
  | 'busy'
  | 'timeout'
  | 'outcome_unknown'
  | 'invalid_request'
  | 'unsupported'
  | 'internal_error'

// The code of an EVE Vault error, or undefined if it has none.
function vaultErrorCode(error: unknown): string | undefined {
  const code = (error as { code?: unknown } | null)?.code
  return typeof code === 'string' ? code : undefined
}

try {
  await signPersonalMessage({ message })
} catch (error) {
  switch (vaultErrorCode(error) as VaultErrorCode | undefined) {
    case 'user_rejected':
      return // The player said no; nothing to report.
    case 'vault_locked':
      showNotice('Unlock EVE Vault, then try again.')
      return
    case 'not_connected':
      await connect()
      return
    case 'outcome_unknown':
      showNotice('Your transaction may have gone through. Check before retrying.')
      return
    default:
      showNotice(error instanceof Error ? error.message : 'Something went wrong.')
  }
}
```

Replace `signPersonalMessage`, `connect` and `showNotice` with the wallet calls and UI of your own dApp.

## Things to know

* **Silent connect doesn't reject.** A connect with `silent: true` that EVE Vault can't complete without the player (for example because the Vault is locked) returns no accounts instead of an error.
* **Older EVE Vault versions send no code.** Players who haven't updated get the same errors without a `code`. Fall back to the message when `code` is missing.
* **These aren't dapp-kit's error codes.** `@evefrontier/dapp-kit` has its own numeric codes, such as `1001`, for transaction and network errors it recognises from a message. EVE Vault's codes are strings and come from the wallet itself.
