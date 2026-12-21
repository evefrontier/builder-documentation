# Environment Setup

{% hint style="warning" %}
This page sets you up for the Cycle 8 world contracts (world-contracts [`v1.1.31`](https://github.com/evefrontier/world-contracts/tree/v1.1.31), the version Stillness runs), which are still in development, so details may still change. The examples run on a **local Sui network**.
{% endhint %}

To build for Cycle 8 you need four tools on your computer. The examples in [builder-scaffold](https://github.com/evefrontier/builder-scaffold) start their own local Sui network in Docker, with the world contracts already deployed, so you don't need to install Sui or the Sui CLI.

---

## Supported systems

**Prerequisite:** [Docker](https://docs.docker.com/get-docker/) installed and running, on a 64-bit Intel or AMD processor, or an Arm processor on macOS or Linux. The local network image is built only for those, because Sui publishes Linux builds only for them.

- Windows 11\*
- macOS 15 Sequoia or newer\*
- Ubuntu 22.04 or newer\*

\* While that version is still supported by its vendor, and by Docker, Node.js and pnpm.

Windows on Arm, such as Snapdragon laptops, isn't currently supported, because Docker Desktop for it is still in early access. It might or might not work.

---

## What you need

Install each tool by following the instructions on its own site:

| Tool | Version | Get it from |
| --- | --- | --- |
| Git | Any recent | [git-scm.com](https://git-scm.com/downloads) |
| Docker | Any recent: Docker Desktop on Windows and macOS, Docker Desktop or Docker Engine on Linux | [docker.com](https://docs.docker.com/get-docker/) |
| Node.js | The latest 26 LTS release | [nodejs.org](https://nodejs.org/en/download) |
| pnpm | 12 or later | [pnpm.io](https://pnpm.io/installation), or run `npm install -g pnpm` once Node.js is installed |

- **Node.js:** many people install Node with a version manager, such as [fnm](https://github.com/Schniz/fnm) or [nvm](https://github.com/nvm-sh/nvm), so they can switch between versions. The nodejs.org download page offers this. If you use fnm, also follow its [shell setup](https://github.com/Schniz/fnm#shell-setup) for your terminal, so `node` works in every new terminal window.
- **On Ubuntu**, including a new WSL distro, Node.js needs a system library that Ubuntu 22.04 and 24.04 don't include. Install it before Node.js: `sudo apt update && sudo apt install libatomic1`. Without it, `node --version` fails with "libatomic.so.1: cannot open shared object file".
- **Package managers:** if you already use one, such as winget, Scoop or Homebrew, tools installed with it work too, as long as the versions match the table.

### On Windows

- **Two ways to work.** Natively on Windows, in PowerShell or Command Prompt, or in [WSL 2](https://learn.microsoft.com/windows/wsl/install), the Linux environment built into Windows. For WSL 2, install Git, Node.js and pnpm inside WSL, turn on Docker Desktop's WSL integration, and keep your work in your WSL home folder, not under `/mnt/c`.
- **Docker Desktop** runs on WSL 2 either way. Its per-user installation doesn't need administrator rights, but turning on WSL 2 for the first time does, once per PC. If your PC is managed by an IT team, ask them to do that step.
- **Use an NTFS drive** for native work, such as a folder in your user folder. FAT32 and exFAT drives, such as many USB sticks, don't work, because pnpm needs links that they don't support.
- **In PowerShell**, if `npm` or `pnpm` fails with "running scripts is disabled on this system", allow scripts for your account. You don't need administrator rights for this, and Command Prompt doesn't need it:

  ```powershell
  Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
  ```

---

## Check your setup

Open a **new** terminal window and run:

```
git --version
docker info
node --version
pnpm --version
```

You're ready when:

- `git --version` prints a version;
- `docker info` prints details about the Docker server rather than an error. If Docker Desktop is still starting, wait until it shows the engine is running, then try again;
- `node --version` shows the latest v26 release listed on [nodejs.org](https://nodejs.org/en/download);
- `pnpm --version` shows 12 or later.

If a command isn't recognized in a new window, the tool's folder isn't on your `PATH`. With a version manager such as fnm, that usually means its shell setup is missing.

If `node --version` fails with "libatomic.so.1: cannot open shared object file", see the Ubuntu note under [What you need](#what-you-need).

### Check which copy runs

If a tool is installed more than once, the wrong copy can answer. List them all:

- PowerShell: `Get-Command node, pnpm, docker -All`
- Command Prompt: `where node pnpm docker`
- WSL, macOS and Linux: `which -a node pnpm docker`

The first path for each tool is the one that runs, and it should be the one you installed. In WSL, none should start with `/mnt/c`: that's a Windows copy. If the wrong one comes first, uninstall it or move it later in your `PATH`.

Inside builder-scaffold, the versions can differ from the ones you installed, and that's expected. `pnpm --version` shows the version the repository asks for, and with a version manager, `node --version` can show the one in its `.nvmrc`.

---

## Next steps

- **Run an example.** The trading post tutorial in builder-scaffold starts with [cloning the scaffold and starting the local network](https://github.com/evefrontier/builder-scaffold/blob/main/examples/trading-post/TUTORIAL.md#step-0-set-up). [Tutorial: Trade at a Trading Post](../smart-contracts/tutorial-trading-post.md) explains what it covers.
- [Concepts Primer](../concepts.md) explains the ideas if you're new to blockchains.
- [Building with an AI Agent](../building-with-an-ai-agent.md) shows how to work through the examples with an agent.
