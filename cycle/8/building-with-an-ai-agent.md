# Building with an AI Agent

An AI coding agent, such as Claude Code, can read these docs and builder-scaffold, write Move contracts, scripts and dApps, and run and test them for you. You describe what you want in game terms; the agent does the typing. This page shows how to set one up for EVE Frontier, how to work with it, and how to stay safe.

It's for everyone. If you already build on Sui, an agent saves you time. If you're new to blockchain, it lets you build things you couldn't write yourself, as long as you know what to ask for and check what it does.

{% hint style="warning" %}
Cycle 8's world contracts are deployed, and you can use them on a server where Cycle 8 is live. They are still in development, so details may still change. The examples run on a local network, so everything on this page happens on your own computer.
{% endhint %}

---

## Before you start

**Know what's possible.** Read [What You Can Build](smart-contracts/modularity-use-cases.md) first, including its current limits. An agent will happily try to build something the contracts don't allow yet. If you know the limits, you can spot that early.

**If you're new to blockchain,** skim the [Concepts Primer](concepts.md). You don't need to understand everything, but words like *transaction*, *gas* and *signing* will come up.

**What you need:** an AI coding agent that can run commands on your computer, [Docker](https://docs.docker.com/get-docker/), [Node.js](https://nodejs.org/) 26 (the latest LTS release), [pnpm](https://pnpm.io/installation) 12 or later and [Git](https://git-scm.com/). You don't need the Sui CLI.

---

## Set up

1. **Clone builder-scaffold** and open the whole repository in your agent, not just one example's folder:

   ```bash
   git clone https://github.com/evefrontier/builder-scaffold.git
   cd builder-scaffold
   ```

2. **Let the agent read `AGENTS.md`.** Most agents read it on their own; if yours doesn't, ask it to. It tells the agent what the repository is, where the examples and reference docs are, how to start the local network, how to test a change, and the safety rules.

3. **Give it these docs.** builder-scaffold links here for the ideas behind the code. Your agent can also read this documentation directly:
   - every page is available as Markdown: add `.md` to its address;
   - [`llms.txt`](https://docs.evefrontier.com/llms.txt) lists every page;
   - agents that support MCP can search and read the docs through its [MCP server](https://docs.evefrontier.com/~gitbook/mcp).

   The documentation covers both Cycle 8, under `/cycle/8/`, and Cycle 7, which has ended, under `/cycle/7/`. Tell your agent to use the pages under `/cycle/8/`.

4. **Run an example first.** Ask the agent to start the local network and run the trading post example. That checks your setup works before you build anything of your own.

---

## Working with your agent

**Describe the goal in game terms,** not in code. Say who uses it, what changes hands, and any conditions:

- "Can my storage structure sell 2 kg of fuel for 20 EVE, only to characters on my list?"
- "Add a cooldown to the trading post, so each character can trade once an hour."
- "Build a page that shows my structure's stock and warns me when fuel runs low."
- "Keep my storage module powered first, and switch the others off when power runs short."

**Ask before it builds.** "Is this possible with the Cycle 8 contracts? Which parts need Move code, and which are just setup?" A good answer names the actions and rules it will use. If it can't point to them in the docs or the examples, ask it to check.

**Build on the local network, and let the tests decide.** The examples check their own results: balances before and after, and that a bad trade is refused. Ask the agent to do the same for your changes, and to run the example's checks before saying it's done: `pnpm typecheck` and `pnpm lint` in every example, plus `pnpm move:test` for the trading post and `pnpm test` for power-automation and the dashboard. `pnpm all` runs the whole example end to end.

**Ask it to explain.** "Walk me through what this contract does." "What does a player sign, and how much gas does it cost them?" "What happens if someone passes in another player's character?" If you're new, this is how you learn; if you're experienced, it's how you review.

**Small steps.** Get one trade working before adding a fee; get the fee working before adding a dApp. Each step is easier to check, and easier to undo.

---

## Stay safe

- **Never give an agent a private key or seed phrase.** Not in chat, not in a file, not in a command. If you've pasted one anywhere, treat that account as exposed.
- **Check before anything is signed or published on a public network.** Ask the agent to tell you which network, which account signs, and what the transaction does, and to wait for you. On localnet nothing is at stake; on a public server, items and coins are real.
- **The local test accounts are public.** Their keys are in the examples so anyone can use them on localnet. Never use them anywhere else.
- **Read code that moves items or coins.** A contract can give items away as easily as it can sell them. If you can't read Move yet, ask the agent to explain each check, and why it's there.
- **The docs and the code are the source of truth, not the agent.** Agents can be confidently wrong. When it matters, ask the agent to show you where in the docs or the code its answer comes from.

---

## See also

- [What You Can Build](smart-contracts/modularity-use-cases.md)
- [Concepts Primer](concepts.md)
- [Tutorial: Trade at a Trading Post](smart-contracts/tutorial-trading-post.md)
- [builder-scaffold](https://github.com/evefrontier/builder-scaffold)
