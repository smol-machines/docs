---
title: Crush by Charm
---

# Crush by Charm

Run Crush with `--yolo` in a smol machine on your own computer, with your OpenAI key kept on the host and the machine reaching only `api.openai.com`.

- **Release:** a [Crush release](https://github.com/charmbracelet/crush/releases) for Linux, downloaded on the host and copied into the machine. This page uses Crush 1.2.1
- **Code:** the recipe on this page, a Smolfile and the commands around it, written and maintained by smol machines. There is no repository
- **Runs on:** the local engine, through the `smolvm` CLI
- **Issues:** Crush on [Crush issues](https://github.com/charmbracelet/crush/issues), the machines on [smolvm issues](https://github.com/smol-machines/smolvm/issues)

[Crush](https://github.com/charmbracelet/crush) is Charm's coding agent for the terminal. With `--yolo` it edits files and runs commands without asking first. Here it runs inside a smol machine, a microVM with its own Linux kernel, so the machine is the boundary instead of Crush's prompts. You drive its terminal interface from your own terminal with `smolvm machine exec -it`.

## When to use it

- You want Crush to work without asking, but not with your whole computer in reach.
- You want the agent to use your OpenAI key without any process in the machine being able to read it.
- You want the agent to reach the model provider and nothing else.

## Requirements

- `smolvm`, installed with `curl -sSL https://smolmachines.com/install.sh | bash`. See [Supported platforms](/docs/introduction/concepts/supported-platforms).
- An OpenAI API key in `OPENAI_API_KEY` on your computer.

This page was run on macOS on Apple Silicon with smolvm 1.46.4 and Crush 1.2.1, up to the first model reply. A full session with a working OpenAI key was last run with smolvm 1.44.0 and Crush 1.1.0. It was not run on an x86_64 Linux host, or with a provider other than OpenAI.

## Set up

Save this as `crush.smolfile`:

```toml
# Crush, Charm's terminal coding agent, in a machine with its own kernel.
# It runs with --yolo: the machine is the boundary, not Crush's prompts.

image = "alpine:3.22"
cpus = 2
memory = 2048
workdir = "/workspace"
env = [
  # Both would call hosts outside the allowlist below.
  "CRUSH_DISABLE_METRICS=1",
  "CRUSH_DISABLE_PROVIDER_AUTO_UPDATE=1",
]

[network]
allow_hosts = ["api.openai.com"]

# The guest's OPENAI_API_KEY holds a placeholder, and the host puts the real key
# into requests to api.openai.com only.
[[network.credentials]]
name = "openai"
environment_variable = "OPENAI_API_KEY"
allowed_hosts = ["api.openai.com"]
```

Download Crush on the host and check it against the release's checksums. The machine is `arm64` on Apple Silicon and other ARM hosts, `x86_64` on x86_64 Linux.

```bash
V=1.2.1 ARCH=arm64 DL=$(mktemp -d)
URL=https://github.com/charmbracelet/crush/releases/download/v$V
curl -fsSL --output-dir "$DL" -O "$URL/crush_${V}_Linux_$ARCH.tar.gz" -O "$URL/checksums.txt"
(cd "$DL" && grep " crush_${V}_Linux_$ARCH.tar.gz\$" checksums.txt | shasum -a 256 -c -)
```

From your project directory, create the machine with the project mounted at `/workspace`. Start it with `OPENAI_API_KEY` set in the host's environment, then copy Crush in. The machine cannot download it, since it reaches only `api.openai.com`.

```bash
smolvm machine create --name crush -s path/to/crush.smolfile -v "$PWD:/workspace"
smolvm machine start --name crush
smolvm machine cp "$DL/crush_${V}_Linux_$ARCH.tar.gz" crush:/tmp/crush.tar.gz
smolvm machine exec --name crush -- sh -c "tar xzf /tmp/crush.tar.gz -C /tmp &&
  install -m 755 /tmp/crush_${V}_Linux_$ARCH/crush /usr/local/bin/crush"
```

Crush stays installed across stops. The key is read when `machine start` runs, so set `OPENAI_API_KEY` again before each start.

## Run

```bash
smolvm machine exec -it --name crush -e COLORTERM=truecolor -- crush --yolo
```

`machine exec` sets `TERM=xterm-256color` and passes no `COLORTERM`, so without `-e COLORTERM=truecolor` Crush draws in 256 colours. On its first run Crush asks for a model: choose one under OpenAI, and it uses the bound key without asking for one.

## What is isolated and what is not

Isolated:

- Your computer. Crush and everything it runs see the machine's own filesystem and `/workspace`, nothing else of the host.
- The key. The machine's `OPENAI_API_KEY` holds a placeholder that starts with `SMOL_PLACEHOLDER_OPENAI_`. The host swaps in the real key only on HTTPS requests to `api.openai.com`, so Crush works while nothing in the machine can read the key. See [Credential substitution](/docs/introduction/concepts/isolation-networking-credentials#credential-substitution).
- The network. Any other host is refused: a name does not resolve, and a connection to an IP address is refused. Crush's own check for a new version, to `api.github.com`, is refused too, and Crush carries on. `smolvm machine egress-events --name crush` lists what was refused.

Not isolated:

- Your project. `/workspace` is mounted read and write, so Crush can change or delete anything in it, and it writes its sessions to `.crush/` there. Commit first, or copy the project in with `smolvm machine cp` instead of mounting it.
- The provider. Crush can send anything it reads to `api.openai.com`, and use the key there for anything the key allows. A project key with a spend limit bounds that. From Crush 1.1.0, secrets it recognizes in what it reads, such as an API key in a `.env` file, are replaced with `[REDACTED:...]` before they are sent.

Package mirrors are outside the allowlist, so `apk add` finds no packages. Add the hosts you need to `allow_hosts`, and each is another place data can go. For another provider, change the binding's name, variable and host and the `allow_hosts` entry to that provider's. Crush's docs list the variable each provider reads.

## Two other shapes

Neither was run end to end. For the second, only the server's port and token were checked.

- **Tools in the machine, Crush on the host.** Crush can hide its built-in `bash` tool with `disabled_tools` and add a plugin tool whose command is `smolvm machine exec`. Only shell commands move into the machine: Crush's file tools still read and write the host, and shell state is not kept between calls.
- **Client and server.** `crush server` runs in the machine and the interface on the host connects with `--host`. A forwarded port reaches the server only if it listens with `--host tcp://0.0.0.0:8080 --allow-remote`.
  - By default anyone who can connect to it can run commands in the machine. From Crush 1.2.0, set `CRUSH_SERVER_AUTH_TOKEN` to the same value, at least 16 characters, for the server and its clients to require a token.
  - The traffic is not encrypted, so forward the port to the host's loopback only.

## Links

- [Crush's README](https://github.com/charmbracelet/crush#readme)
- [Isolation, networking and credentials](/docs/introduction/concepts/isolation-networking-credentials)
- [Smolfile reference](/docs/introduction/concepts/smolfile)
