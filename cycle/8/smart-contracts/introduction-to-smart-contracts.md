# Introduction to Smart Contracts in EVE Frontier

{% hint style="danger" %}
**⚠️ NOT YET UPDATED FOR CYCLE 8**

This page is a copy of [Introduction to Smart Contracts in EVE Frontier](../../../smart-contracts/introduction-to-smart-contracts.md), which describes the game before Cycle 8. It hasn't been rewritten for Cycle 8 yet, so parts of it are wrong for Cycle 8. What needs changing: introduce the modular contracts and point to the Cycle 8 pages.
{% endhint %}


## What are Smart Contracts?

Smart contracts are programs that execute on the blockchain. They enforce persistent rules, manage assets, automate actions, and run shared logic in a secure, deterministic, and verifiable way. In EVE Frontier, smart contracts are the foundation for Smart Assembly functionality and on-chain business logic. Contracts are written in [Move](https://docs.sui.io/concepts/sui-move-concepts) and deployed to [Sui](https://sui.io/).

Sui validators compile and verify Move modules, execute transactions on the Move VM, and persist the resulting state on-chain. This ensures that all business logic runs deterministically and that any participant can verify correctness.
<!-- TODO : Add a diagram -->
## Next Steps
- [Move Documentation](https://move-book.com/concepts/) — Move concepts.
- [Move Patterns in Frontier](move-patterns-in-frontier.md) — Key Move patterns used in the world contracts.
- [EVE Frontier World Explainer](eve-frontier-world-explainer.md) — Overview of the world architecture.
- [World Contracts](https://github.com/evefrontier/world-contracts) — Source code and examples.
