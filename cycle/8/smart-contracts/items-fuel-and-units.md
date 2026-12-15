# Items, Fuel and Units

{% hint style="warning" %}
This page describes the Cycle 8 world contracts (world-contracts [`v1.1.27`](https://github.com/evefrontier/world-contracts/tree/v1.1.27), the version Stillness runs), which are still in development, so details may still change. Where it disagrees with the code, the code is correct.
{% endhint %}

In Cycle 8, every item type can come in several **variants**, and every amount on-chain is a whole number in one base unit. This page explains those ideas. It matters if you write rules about items or fuel, or show amounts to players.

**The detail is in builder-scaffold:** the [items, fuel and units reference](https://github.com/evefrontier/builder-scaffold/blob/main/docs/items-fuel-and-units.md) has every function, argument, event and SDK helper, with worked examples.

---

## Amounts are whole numbers

Blockchains don't store fractions, so every amount is a whole number of a small **base unit**. What one base unit means depends on how the item is counted:

- **Items counted one by one,** such as parts: one base unit is one item. 3 parts is `3`.
- **Items counted by mass,** such as ore and fuel: one base unit is a billionth of a kilogram (1e-9 kg). 1 kg is `1_000_000_000`, and 12.5 kg is `12_500_000_000`. Fuel is always counted by mass.

Other values with a fraction, such as a fuel's impulse or power in MW, use the same scale: 1.0 is `1_000_000_000`. So 0.5 MW is `500_000_000`.

The game keeps fewer decimals than the chain, so mass amounts have two limits. Every amount must be a whole multiple of 0.0001 kg, and anything moved into or out of an inventory must be at least 0.01 kg.

{% hint style="info" %}
**If you wrote rules before Cycle 8:** amounts used to be plain numbers. A rule that says "at most 100" now means 100 billionths of a kilogram, and refuses almost everything.
{% endhint %}

---

## Items and variants

Every item type can have **variants**: versions of the same item with different properties, such as fuel of different grades. An item is identified by three things together: the game server it belongs to (the **tenant**), its type, and its variant.

- A variant's properties are set by the game and never change.
- Only identical variants stack together, so storage can hold several stacks of one item type, one per variant.
- **A rule can name one exact variant,** or accept any variant of a type. If it accepts any, the player chooses which one changes hands. That could be your best grade, so name the variant when it matters.

---

## Space in storage

Storage space is a **volume**, in billionths of a cubic metre. Each item's volume comes from its variant, so you never pass it yourself: the contracts work it out from what you store.

---

## Fuel and power

**Fuel rules.** As the owner, you can set which fuel a deposit accepts: which fuel types, a minimum impulse, a maximum containment burden, and the smallest and largest amount. Leave any of them out to skip that check.

**A fuel bay's capacity is a volume, not a mass.** Each fuel has a density, so the same bay holds more kilograms of a dense fuel than of a light one. A deposit that would overfill the bay is refused. Separately, one bay holds at most about 184 million kg.

**Mixing fuels in one bay.** When fuels mix, their stats become a weighted average by mass, with one exception: **containment burden takes the highest value.** A little high-burden fuel raises the whole bay's burden, so keep that in mind if your fuel rule sets a maximum.

**Power can be fractional.** A generator's output, a module's draw and the grid's capacity are all in MW at the same 1e9 scale. Half of 15 MW is 7.5 MW, not 7.

---

## Showing amounts to players

To show a mass in kg, or power in MW, divide the on-chain number by `1_000_000_000`. That applies to values you read and to the events the contracts emit, such as fuel added to a bay or an item withdrawn. Items counted one by one need no conversion.

---

## See also

- [Items, fuel and units reference](https://github.com/evefrontier/builder-scaffold/blob/main/docs/items-fuel-and-units.md) in builder-scaffold
- [What You Can Build](modularity-use-cases.md)
- [Modular Architecture](modular-architecture.md)
- [ADR-0005: Power network](https://github.com/evefrontier/world-contracts/blob/v1.1.27/docs/adr/0005-onchain-power-network.md)
- [ADR-0006: NeoTypes on chain](https://github.com/evefrontier/world-contracts/blob/v1.1.27/docs/adr/0006-neotypes-on-chain.md)
