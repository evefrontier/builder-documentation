# Verifying a Sign-In (Server-Side)

Verifying the signature is how your server establishes a **trusted player identity**: proof that the user actually controls the wallet they claim, rather than just supplying a name or address. You need this anywhere your server attributes something to a player — for example, bookmarks tied to a player, chat messages shown as coming from a particular character, or leaderboards built from parsed logs. Without this check, a client can claim to be any wallet.

Verifying a sign-in works by having the user sign a personal message with EVE Vault (via the wallet's `signPersonalMessage`) and verifying that signature on your server. This page shows the flow end to end: issue a nonce, have the wallet sign a message built from it, and verify the personal message signature server-side.

## Prerequisites

- [`@mysten/sui`](https://sdk.mystenlabs.com/typescript) version 3 installed on your server.
- A Sui client for the network your users are on, such as `SuiGrpcClient`. Stillness runs on Sui **testnet**.
- Somewhere to store a pending nonce per session (cache, DB, signed cookie).

EVE Vault addresses are [zkLogin](https://docs.sui.io/concepts/cryptography/zklogin) addresses, so the verifier needs a `client` to check the zkLogin proof against the current epoch. An offline verify will not work.

## Steps

1. **Issue a nonce.** Generate a random, single-use, short-lived nonce. Store it against the session and send it to the client.

2. **Have the client sign it as a personal message.** The dApp builds the agreed message from the nonce and signs it with the wallet's `signPersonalMessage`, then posts back the resulting `signature` and the `address` it claims to be.

3. **Rebuild the message from the nonce you stored — do not use any message bytes from the request.** `signPersonalMessage` returns `{ bytes, signature }`; verifying against those returned `bytes` lets any message the wallet has ever signed be replayed with a fresh nonce.

4. **Verify** the signature against the rebuilt message, passing the claimed `address` so the check also confirms who signed it.

5. **Consume the nonce** once verification succeeds, so the same challenge cannot be used twice.

## Full example

```ts copy
import { verifyPersonalMessageSignature } from '@mysten/sui/verify'
import { SuiGrpcClient } from '@mysten/sui/grpc'

// Use the network your users' accounts are on. Stillness runs on Sui testnet.
const client = new SuiGrpcClient({
  network: 'testnet',
  baseUrl: 'https://fullnode.testnet.sui.io:443',
})

// Agree this format with your client and build it the SAME way on both sides.
function buildLoginMessage(nonce: string): Uint8Array {
  return new TextEncoder().encode(`Sign in to Example dApp\nnonce: ${nonce}`)
}

async function verifySignIn(req: { signature: string; address: string }) {
  // The nonce we issued and stored for this session — NOT anything from req.
  const storedNonce = await loadNonceForSession()
  if (!storedNonce) throw new Error('No pending sign-in')

  // Rebuild the message ourselves. We never touch req.bytes.
  const message = buildLoginMessage(storedNonce)

  try {
    // Throws if the signature is invalid for `message`, or if it wasn't
    // produced by `address`. `client` is required to check the zkLogin proof.
    await verifyPersonalMessageSignature(message, req.signature, {
      client,
      address: req.address,
    })
  } catch {
    // Also reached if the Sui node can't be reached, so log the error if you
    // need to tell an outage from a bad signature.
    throw new Error('Invalid sign-in')
  }

  await consumeNonce(storedNonce) // single-use: prevent replay
  return { address: req.address } // authenticated
}
```

The `address` option makes the verifier reject a signature that is valid but was produced by a different wallet, so a signature over your challenge from one account cannot be claimed by another.

The signature can also come from one of the account's [address aliases](../eve-vault/address-aliases-and-recovery.md), such as its personal access key, because an alias can sign for the account. So use `address` as the player's identity, not the address of the public key that the verifier returns.

`loadNonceForSession` and `consumeNonce` stand for your own session storage.

## Summary

- The nonce is random, single-use, and expires.
- The message is rebuilt on the server from the stored nonce.
- Client-supplied message bytes are never passed to the verifier.
- A `client` is passed so the zkLogin proof is verified against the current epoch.
- The signer is bound to the claimed address (via the `address` option or an explicit compare).
- The nonce is consumed once verification succeeds.
