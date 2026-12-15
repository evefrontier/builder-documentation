# Smart Character

{% hint style="info" %}
Cycle 8's world contracts are deployed, and you can use them on a server where Cycle 8 is live. They are still in development, so details may still change.
{% endhint %}

Your character is your identity on-chain. It records your tribe and the wallet bound to you, and it holds the ownership of your ships and structures. Manifests list characters, not wallets.

---

## What a character is

In Cycle 8, a character is an **entity**, the same kind of on-chain object as a ship or a structure. What makes it a character is its **`Identity`** component, from the [`character` package](https://github.com/evefrontier/world-contracts/tree/v1.1.27/contracts/character/sources) (`@evefrontier/world-character` on [MVR](https://www.moveregistry.com/)):

```move
public struct Identity has store {
    tribe_id: u32,
    owner: address,
}
```

- `tribe_id` is your tribe. In the code, a tribe is a corporation.
- `owner` is the wallet address bound to the character.

Read them with `identity::tribe_id(character)` and `identity::owner(character)`. [Modular Architecture](../smart-contracts/modular-architecture.md) explains entities and components.

---

## How a character is created

The game creates your character on-chain when you create it in the game. You can't create one yourself: every step is gated to the game's admins.

1. The game claims a new entity. Its object ID is derived from your in-game character ID and the tenant, the game server it belongs to, so each in-game character has exactly one on-chain object.
2. The game installs the `Identity` component with your tribe and wallet address. This emits a `CharacterCreated` event with `character_id`, `key`, `tribe_id` and `character_address`.
3. The game shares the character, so any transaction can read it.

When your tribe changes, the game updates the character and emits `CharacterUpdated`.

---

## The character holds your assemblies

Ownership in Cycle 8 is an **access capability**, an `AccessCap` object bound to one entity. Whoever holds an entity's current `AccessCap` is its owner. The game keeps the caps in two places:

- **Your character's `AccessCap` is in your wallet.**
- **Each ship's and structure's `AccessCap` is on your character**, as an object owned by the character, not in your wallet.

So your character works like a keychain. To act as the owner of an assembly, a transaction borrows the assembly's cap from your character, proving it's yours with your character's own cap, uses it, and puts it back, all in one transaction:

```move
let (assembly_cap, receipt) = character.borrow_access(&character_cap, ticket);
// … use `assembly_cap` as the assembly's owner …
character.return_access(assembly_cap, receipt);
```

`ticket` is a `Receiving<AccessCap>` for the assembly's cap. See [Move Patterns in Frontier](../smart-contracts/move-patterns-in-frontier.md#receiving-objects). The trading post's `withAssemblyCap` in [builder-scaffold](https://github.com/evefrontier/builder-scaffold/blob/main/examples/trading-post/scripts/src/lib/world.ts) does this from TypeScript. [Access Control and Manifests](../smart-contracts/access-control-and-manifests.md) covers sharing an assembly with other characters.

---

## Finding the character for a wallet

When a player connects their wallet to your dApp, you usually need their character's object ID. There are three ways to find it:

- **From events.** Each `CharacterCreated` event pairs a `character_id` with its `character_address`. Look for the events whose `character_address` is the wallet. A wallet can be bound to more than one character; the most recently created is the one to use.
- **From the wallet's access capabilities.** The wallet holds its character's `AccessCap`. Its `entity` field is the character's object ID.
- **From the in-game ID.** If you know the in-game character ID and the tenant, derive the object ID. The world SDK has `deriveObjectId`, and the dApp kit has `getObjectId`.

In a React dApp, the [dApp kit](../tools/dapp-kit.md) does the first of these for you. `useCharacterDirectory` (or `fetchCharacterDirectory` outside React) builds a list of every character from `CharacterCreated` events, with names from metadata events. `findLatestCharacterByWallet` picks the wallet's most recent character from it:

```tsx
import {
  findLatestCharacterByWallet,
  useCharacterDirectory,
} from '@evefrontier/dapp-kit'

// Inside EveFrontierProvider, which useCharacterDirectory needs.
function MyCharacter({ walletAddress }: { walletAddress: string }) {
  const { data: characters } = useCharacterDirectory()
  const character = findLatestCharacterByWallet(characters ?? [], walletAddress)
  return <p>{character ? character.characterId : 'No character for this wallet'}</p>
}
```

{% hint style="info" %}
**Check the sender in your rules.** Characters are shared objects, so a player can pass any character into a transaction. If your rule takes a character, check `identity::owner(character) == ctx.sender()`. See [Writing Your Own Rules](https://github.com/evefrontier/builder-scaffold/blob/main/docs/writing-rules.md).
{% endhint %}

---

## See also

- [`identity.move`](https://github.com/evefrontier/world-contracts/blob/v1.1.27/contracts/character/sources/identity.move) in world-contracts
- [Access Control and Manifests](../smart-contracts/access-control-and-manifests.md)
- [Events reference](https://github.com/evefrontier/builder-scaffold/blob/main/docs/events.md) in builder-scaffold
- [Modular Architecture](../smart-contracts/modular-architecture.md)
