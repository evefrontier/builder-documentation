# Builder

Common problems when you build for Cycle 8, and how to fix them. To check your tools first, see [Environment Setup](../cycle/8/quickstart/environment-setup.md#check-your-setup).

## Setting up

| What you see | What to do |
| --- | --- |
| `libatomic.so.1: cannot open shared object file` when you run `node` on Ubuntu or WSL | Run `sudo apt install libatomic1`. |
| `running scripts is disabled on this system` when you run `npm` or `pnpm` in PowerShell | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, or use Command Prompt. |
| `docker info` prints an error | Start Docker Desktop and wait until it shows the engine is running. |
| `pnpm --version` inside builder-scaffold isn't the version you installed | Nothing: the repository chooses its own pnpm version. |

## Using Stillness

| What you see | What to do |
| --- | --- |
| `env "live" is not deployed yet` from the world SDK | Your SDK version doesn't include Stillness. Install world-sdk 1.1.32 or later. See [The world SDK](../cycle/8/tools/interfacing-with-the-eve-frontier-world.md#the-world-sdk). |
| An event query returns an empty list | There may be no events of that type yet. Try `ItemMinted`, which is emitted when items move from the game into on-chain storage. |
| A dApp shows "Object not found or not an entity" | Check that `itemId` is the assembly's own ID, not the ID of one of its modules, and that `tenant` is the right server. |

For errors from the contracts, such as `ENotDocked` or `EOwnerOnly`, see the [trading post tutorial's troubleshooting table](https://github.com/evefrontier/builder-scaffold/blob/main/examples/trading-post/TUTORIAL.md#troubleshooting).
