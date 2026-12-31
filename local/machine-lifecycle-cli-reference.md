---
title: Machine Lifecycle and CLI Reference
---

# Machine Lifecycle and CLI Reference

The `smolvm` CLI has two local lifecycle modes: ephemeral runs and persistent named machines. Commands remain nested under `smolvm machine`.

There is no `smolvm run` or `smolvm build` command.

## Ephemeral machines

`machine run` creates a VM, runs the guest command, and cleans up the VM when the command exits:

```bash
smolvm machine run --net --image alpine -- echo hello
```

Filesystem changes do not carry into the next run. Use this mode for one-off jobs, tests, and untrusted commands.

Networking is off by default, and an ephemeral run does not need it for the image, so `--net` above is for the workload. The pull runs in a separate builder machine that smolvm starts with networking on, once per image. It leaves a shared seed, and your machine starts from a copy of it.

An egress allow list on your machine governs the workload and not the image, so a machine restricted to one hostname still starts from an image on a registry that list does not name.

Seeding is best effort. It is skipped when:

- it is turned off with `SMOLVM_IMAGE_SEEDS=0`;
- the host is Windows;
- the run pulls a platform other than the guest's, as `--rosetta` does and as `--oci-platform` does when it names another architecture.

When no seed serves the run, what happens depends on the machine's network:

- **No network.** From v1.39.1 the host fetches the image instead, as `machine create` does, and reuses that copy while the tag resolves to the same digest. Before v1.39.1 that pull fell back into your own machine, which then needed `--net`.
- **An allow list that does not cover every host the pull talks to.** The host has fetched the image since v1.36.0.
- **A network that reaches the registry**, `--net` with no allow list or with one that covers the pull's hosts. The machine pulls the image itself, every time unless you add `--oci-cache`, which keeps the image on the host for later runs to start from without a pull.

A storage size below the 20 GiB default gets a seed built at its own size. Add `--seed-digest-ttl SECONDS` to reuse a digest resolved that recently instead of checking the registry on every run.

On the default backend the guest has no visible network interface and `ping` does not work, even though TCP and UDP do; see [how networking behaves inside a machine](#how-networking-behaves-inside-a-machine). Beyond the pull, enable networking only when the workload needs network access:

```bash
smolvm machine run \
  --net \
  --image alpine \
  --allow-host registry.npmjs.org \
  -- wget -q -O /dev/null https://registry.npmjs.org
```

`--allow-host` limits egress to the named host and its subdomains: `--allow-host github.com` also reaches `api.github.com`. Add multiple flags when the workload needs multiple hosts. `--allow-host-pattern` is the narrower form, an exact name or `*.domain` only: `github.com` does not reach `api.github.com`, and `*.github.com` does not reach `github.com` itself.

What a policy filters depends on which kind you give it:

- **A hostname list** filters name resolution too. A name that is not on it fails to resolve, and `machine egress-events` records the refusal as a `resolve` row.
- **An address list** does not. Under `--allow-cidr` alone, or under `--outbound-localhost-only`, the guest still resolves any name through the host's resolver and gets real addresses back. Only the connection that follows is refused, so an address list does not keep a workload from learning where something lives.

## Persistent machines

A persistent machine separates creation from execution:

```bash
smolvm machine create --name dev --image alpine --net
smolvm machine start --name dev
smolvm machine exec --name dev -- apk add python3
smolvm machine stop --name dev
smolvm machine start --name dev
smolvm machine exec --name dev -- python3 --version
```

Package installs, file writes, and configuration changes made through `machine exec` survive stop/start cycles. `machine stop` preserves disk state. `machine delete` removes the named machine.

`machine create` needs no networking for the image: the host fetches it whenever the machine's own network cannot reach the registry, including when its allow list does not name the registry.

`machine delete` asks for confirmation first, and when there is no terminal to ask, as in a script or an agent's shell, it fails with `needs confirmation but stdin is not a terminal; pass --force to delete it`. Pass `--force` to skip the question, or `--cascade` to delete the machines branched from it as well.

## Core lifecycle commands

| Goal | Command |
|---|---|
| Run an ephemeral command | `smolvm machine run --image IMAGE -- COMMAND` |
| Create a persistent machine | `smolvm machine create --name NAME --image IMAGE` |
| Start a machine | `smolvm machine start --name NAME` |
| Execute a command | `smolvm machine exec --name NAME -- COMMAND` |
| Open a persistent shell | `smolvm machine shell --name NAME` |
| Stop without deleting state | `smolvm machine stop --name NAME` |
| Delete a machine | `smolvm machine delete --name NAME --force` |
| Check one machine | `smolvm machine status --name NAME` |
| List machines | `smolvm machine ls` |
| List machine names only | `smolvm machine ls --quiet` |
| Checkpoint a running machine | `smolvm machine checkpoint --name NAME -o PATH` |

If `--name` is omitted, `SMOLVM_MACHINE_NAME` names the machine when it is set; `machine run` does not read it. Without either:

- `machine create` generates a name such as `vm-60d4e0ec`.
- Commands that act on an existing machine fall back to `default`.
- `delete`, `pause`, `resume`, `update`, `branch-release`, `data-dir`, `images` and `prune` refuse to run.

`machine checkpoint` reads neither and needs `--name`.

A name is at most 128 letters, digits, `-` and `_`, starts with a letter or digit, and has no trailing or doubled hyphen.

## Selected management commands

### Stream command output

```bash
smolvm machine exec --stream --name dev -- python3 train.py
```

`--timeout` on `machine exec` and `machine run` kills the command after a duration such as `30s`,
`5m` or `1h`, reporting `command timed out after 30000ms`, and exits `124`:

```bash
smolvm machine exec --name dev --timeout 5m -- python3 train.py
```

`machine stop -t SECONDS` gives the workload that long to exit after its stop signal, for this stop
only, instead of the machine's stop timeout; `-t 0` kills it at once.

From v1.37.0, `machine stop --force` (`-f`) stops the machine at once, without shutting the guest down or syncing its filesystems and staged folders. The disks are kept, and **writes the guest had not synced are lost**. It cannot be combined with `-t`.

From v1.37.4, `--pid PID`, which needs `--force`, stops the machine only while that host process, the `pid` that `machine status --json` reports, still runs it. Any other PID, including one from a run that has ended, is refused with `machine execution changed; refresh before trying again`.

### Watch a machine's health

`machine monitor` runs a health check against a machine and applies a restart policy, in the
foreground until you stop it, starting the machine first when it is stopped:

```bash
smolvm machine monitor --name web --health-cmd 'wget -q -O /dev/null http://127.0.0.1:8080/' --restart on-failure
```

`--health-cmd` runs inside the machine through `sh -c`. `--interval` and `--health-timeout` default
to the [Smolfile](/docs/introduction/concepts/smolfile)'s `[health]` values, else 5 seconds each, and `--health-retries`, the failures that
trigger a restart, to the Smolfile's, else 3. From v1.41.4 each must be at least 1, whether it comes from the flag or the
Smolfile. `--restart` takes `never`, `always`, `on-failure` or `unless-stopped` and overrides the Smolfile's `[restart]`
policy.

### List machines for a script

`machine ls` prints machine names in full; long names are not truncated. For
scripting, `--quiet` prints one name per line and nothing else, in the same
shape as `docker ps -q`:

```bash
smolvm machine ls --quiet | xargs -I{} smolvm machine stop --name {}
```

`--json` gives the full records when a script needs more than the name, including any labels.
`--label KEY=VALUE` on `machine create` attaches them, and `machine branch --label` labels the
child: a child inherits its source's labels, and a key given on the branch replaces the inherited
value. `machine update --label KEY=VALUE` sets one and `--remove-label KEY` removes one in any
machine state, because labels are host-side metadata.

```bash
smolvm machine create --name agent --image alpine --label team=docs --label tier=a
smolvm machine branch --from agent --name agent-b --label tier=b
```

### Read the workload's output

`machine logs` prints what the machine's workload wrote to stdout and stderr, and it still works
after the machine has stopped:

```bash
smolvm machine logs --name dev --tail 50
smolvm machine logs --name dev --follow
```

### See a machine's CPU and memory

`machine stats` samples a running machine's CPU, memory and pressure stalls; `--json` gives the raw figures:

```bash
smolvm machine stats --name dev
```

```text
Machine 'dev': running
  cpu: 0.4% of 400% (4 CPUs)
  memory: 0.10 GiB of 7.77 GiB used (1%), 7.67 GiB available
  cpu pressure: some 0.0% (10s) 0.0% (60s)
  memory pressure: some 0.0% (10s) 0.0% (60s), full 0.0% (10s) 0.0% (60s)
  io pressure: some 0.0% (10s) 0.0% (60s), full 0.0% (10s) 0.0% (60s)
```

The pressure lines are the guest kernel's stall information from `/proc/pressure`: the share of the
last 10 and 60 seconds in which some task, or every task, waited for that resource, which tells a
starved machine from a busy one.

When [`smolvm serve`](/docs/local/local-api-smolvm-serve) or an embedding SDK reaped a machine's VM, `machine status` also shows
`last exit`, naming an out-of-memory or seccomp kill (`last_exit` in `--json`). A machine started
from the CLI leaves no such record.

### Machine-readable errors

Every command takes `--error-format json`, which reports a failure on stderr as `{"error":{"code":"NOT_FOUND","message":"..."}}` with a stable `code`, so a script can branch on the code rather than parse the message.

From v1.37.0 a machine that does not exist is `NOT_FOUND` from `update`, `images`, `prune`, `credentials`, `status --json`, `pack create --from-vm` and an `exec` or `shell` without `--name` too, which reported `CONFIG_ERROR` or `SMOLVM_ERROR` before it. Two commands differ: `machine ssh-config` still reports `CONFIG_ERROR`, and `machine egress-events` prints that no denials are recorded and exits `0`.

Bad input to a machine that exists stays `CONFIG_ERROR`.

### The local usage journal

smolvm appends one JSON line per machine lifecycle event, such as create, start, stop, branch or checkpoint, to a journal on the host: `~/.local/share/smolvm/usage/events.jsonl` on Linux and `~/Library/Application Support/smolvm/usage/events.jsonl` on macOS. The file rotates past 8 MiB and keeps one old copy.

**Sharing is off by default, and smolvm does not send the journal anywhere.** A line records the machine's shape (sizes, flags, the image's registry host) under a per-install hash of its name, never the name itself, commands, paths, image names, labels or environment.

- `SMOLVM_USAGE=0` turns recording off for one command.
- `[usage] record = false` in `~/.config/smolvm/config.toml` turns it off for good.
- `SMOLVM_USAGE_DIR` moves the journal.

### Publish a port or a range of ports

`--port` takes a single port, a `HOST:GUEST` pair, or a range on either side:

```bash
smolvm machine run --net -p 8080 --image nginx -- nginx -g "daemon off;"
smolvm machine run --net -p 18080:80 --image nginx -- nginx -g "daemon off;"
smolvm machine run --net -p 3000-3009:3000-3009 --image node:22-alpine -- node server.js
```

Append `/udp` to publish a UDP port instead, for example `-p 27015:27015/udp`.

A published port listens on the host's `127.0.0.1` and `[::1]`, so only this host reaches it. On macOS a host port below 1024, such as `-p 80:8080`, needs no root: macOS lets a normal user bind one only on every address, so smolvm binds it there and drops every connection that is not from this host. A machine can publish up to 4096 ports.

A bare port or range uses the same numbers on both sides. Ranges map one to one, so the host and guest sides must cover the same number of ports; `3000-3009:4000-4001` is rejected. A range start must not exceed its end, and port 0 is not valid.

From v1.43.0, name a host address in front of the pair to listen there instead, so other computers can reach that port:

```bash
smolvm machine run --net -p 192.168.1.10:8080:80 --image nginx -- nginx -g "daemon off;"
```

The port is open to whoever can reach that address, **with no authentication of its own**. `0.0.0.0` listens on every address of the host, IPv6 included, and an IPv6 address goes in brackets, as in `[::1]:8080:80`. Both ports are required; ranges and `/udp` work as above.

- The address must belong to this host: another one is accepted by `machine create` and fails when the machine starts.
- `machine update` adds or removes such a port only while the machine is stopped, and `--remove-port 8080:80` removes it without naming the address.
- `machine branch -p` does not take one.
- On macOS a port below 1024 on an address other than `0.0.0.0` or loopback needs root.

`SMOLVM_PUBLISH_ADDR` moves every published port on the host instead of one. It also stops machines from reaching private addresses, so prefer the address on the port.

Publishing a port selects the virtio-net backend for the machine, because the default outbound-only backend cannot accept inbound connections.

The server inside the machine must listen on `0.0.0.0` (or the machine's own address), not `127.0.0.1`. Many development servers listen on localhost by default, so start them with their bind option, for example `jupyter lab --ip=0.0.0.0` or `python3 -m http.server 8000 --bind 0.0.0.0`.

A published port reaches the machine's network interface, so a server listening only on the machine's localhost cannot be reached from the host. The connection is accepted and then reset, which curl reports as `Connection reset by peer` and Safari as "the server unexpectedly dropped the connection".

### Publish the ports a machine starts listening on

`--auto-ports` on `machine run` or `machine create` publishes every TCP port a process in the
machine listens on, at the same port number on the host's `127.0.0.1` and `[::1]`, for as long as
it listens. No `-p` is needed, which suits dev servers and tools that pick their ports at run time:

```bash
smolvm machine create --name dev --image python:3.12-alpine --net --auto-ports
smolvm machine start --name dev
smolvm machine exec --name dev -- sh -c 'python3 -m http.server 8000 --bind 127.0.0.1 >/dev/null 2>&1 &'
curl http://127.0.0.1:8000/
```

The port appears within about a second and closes once nothing listens on it or the machine
stops. Auto ports reach a server bound to the guest's `127.0.0.1` as well as one on `0.0.0.0`.
`machine status` lists each port and says why one was left out, and `machine ls --json` carries
the same as `auto_ports`:

```text
  port 8000 -> 8000: auto
  port 900: listening, not published automatically (below 1024; publish it with -p HOST:900)
  port 8002: listening, not published automatically (excluded)
```

- A host port already in use is skipped rather than moved to another number, and tried again the
  next time the machine's set of listening ports changes.
- Ports below 1024 are not published automatically; publish them with `-p`.
- `--auto-ports-exclude PORT`, repeatable, leaves a port out and implies `--auto-ports`. A guest
  port already published with `-p` stays with that mapping.
- Auto ports apply only when the CLI starts the machine; `smolvm serve` and the SDKs start it
  without them. On a stopped machine, `machine update --auto-ports`, `--no-auto-ports` and
  `--auto-ports-exclude` change the setting for the next start.

### Publish a Unix socket

`machine create` and `machine run` take two socket flags, both repeatable. `--expose-socket` makes a socket the
guest listens on reachable from the host, and `--mount-socket` puts a host socket inside the
guest so a guest process can reach a host service:

```bash
smolvm machine create --name api --image alpine \
  --expose-socket /run/app.sock \
  --mount-socket /run/host-db.sock:/run/db.sock
```

`--expose-socket` takes `GUEST_PATH[:HOST_PATH]`. Without a host path the socket appears at
`<machine-dir>/<basename>`, which `smolvm machine data-dir --name api` prints.
`--mount-socket` takes `HOST_PATH:GUEST_PATH` and needs both.

Two behaviours affect a client of an exposed socket.

**The host end accepts before the guest is listening.** smolvm creates the host listener when the
machine starts, so a connect succeeds whether or not anything in the guest has bound its end yet.
A client that treats a successful connect as readiness proceeds to send into a socket with no
reader. Retry on the first request and its reply, not on the connect.

**Teardown removes the default path and leaves a pinned one.** The default socket lives inside
the machine's own directory, so deleting the machine takes it with it. A host path you named
yourself sits outside that directory and stays after the machine is gone; remove it yourself
before you reuse the path.

### Run the workload as a chosen user

`--user` takes a name from the image or a numeric `uid[:gid]`, in the same form
as `docker run --user`, and overrides the image's `USER`:

```bash
smolvm machine run --net --user 1000:1000 --image python:3.12-alpine \
  --volume "$PWD:/app" -- python3 /app/main.py
```

It is accepted on `machine run`, `machine create`, and `machine exec`. On
`create` it becomes the machine's configured user, and `exec` defaults to that,
falling back to the image's `USER` when the machine has none. Passing `--user`
to `exec` overrides both for that command.

A mounted host directory does not need it. A non-root workload sees a mounted host directory as
owned by itself and can write to it, and the files it creates belong to the host user, so they
stay editable on the host.

Init commands are the exception. They provision the machine, so they run as root
regardless of `--user` or the image's `USER`.

### Copy files

Use `machine:path` for the VM side:

```bash
smolvm machine cp ./script.py dev:/workspace/script.py
smolvm machine cp ./src dev:/workspace
smolvm machine exec --name dev -- python3 /workspace/script.py
smolvm machine cp dev:/workspace/result.json ./result.json
```

A host directory is uploaded recursively, like `cp -r`: into an existing guest directory under its own name, or as the destination path itself. Each file keeps its permission bits unless `--mode` is given. A download copies one file; a guest directory is refused.

One side must be a local path. From v1.41.1 two sides of the form `machine:/path` are refused with `cannot copy directly between two machines`, and a side with no machine name or no guest path, such as `:/x` or `dev:`, is read as a local path rather than a machine.

`/workspace` persists across `exec` sessions and stop/start cycles. It is a directory on the machine's storage disk unless the machine was made with `--no-workspace`. For files larger than the copy limit, mount a directory with `--volume`.

On an upload, `--uid`, `--gid` and `--mode` (octal) set the file's owner and permissions; a download refuses them. With no owner given, the file belongs to the user the workload runs as, which is root for most images.

`machine files` does the same transfers one kind at a time, for a script or a file browser, on a
running machine:

```bash
smolvm machine files --name dev list --json /workspace
smolvm machine files --name dev upload ./config.toml /workspace/config.toml
smolvm machine files --name dev upload-folder ./src /workspace/src
smolvm machine files --name dev download /workspace/result.json ./result.json
smolvm machine files --name dev archive /workspace ./workspace.tar
```

`list` does not follow the directory's symlinks and reports each entry's kind, name and size.
`upload` and `download` move one regular file and replace the destination in one step, so a
reader never sees half a file; a directory on either side is refused. `upload-folder` merges into
the destination directory, keeping files already there, and `archive` writes a directory as a tar
file without following its symlinks.

### Connect over SSH

`machine ssh-config` writes a standard OpenSSH client configuration for a machine and prints its
path and host name as JSON. Any SSH client that reads a config file, `scp`, `sftp` and editors with
a remote SSH mode included, can then use the machine, and connecting starts a stopped machine
first:

```bash
cfg=$(smolvm machine ssh-config --name dev)
ssh -F "$(echo "$cfg" | jq -r .config)" "$(echo "$cfg" | jq -r .host)"
```

The configuration reaches the machine through a smolvm `ProxyCommand` rather than a network port,
so the machine needs no networking. Port forwarding with `ssh -L` works through it. The
host name, such as `dev-f7061f783ec3b91d.smol`, resolves only through that config, and the file
and its keys live in the machine's data directory and are removed with the machine.

### Checkpoint and restore a running machine

`machine checkpoint` captures a running machine, guest RAM and processes included, into one portable `.checkpoint` file; the earlier `.smolcheckpoint` name is still accepted. The machine keeps running.

Capture it while it runs:

```bash
smolvm machine checkpoint --name dev -o ./dev.checkpoint
```

The source is paused only for the copy-on-write snapshot, a fraction of a second, and the command
reports that pause separately from the packaging that continues behind it. A machine does not have
to have been started `--branchable` to be checkpointed, though starting it that way makes the pause
shorter.

Restore it through `machine create`, which accepts a checkpoint wherever it accepts a pack:

```bash
smolvm machine create --name dev-restored --from ./dev.checkpoint
smolvm machine start --name dev-restored
```

The restored machine resumes from the captured instant instead of booting, and it gets an identity
of its own: its hostname is the new machine's name. Add `--keep-identity` to keep the hostname and
machine ID the checkpoint was saved with, which is what rewinding one machine to an earlier save
point wants. Do not run two machines from one checkpoint with it.

`machine checkpoint-requirements --name NAME` prints, as JSON and without pausing the machine, what a restore of it needs: the architecture, the engine version, the checkpoint format, the device profile, the CPUs and the memory. From v1.47.1 `oldest_engine` names the oldest smolvm release that can continue it, which depends on what the machine uses.

It refuses whatever `machine checkpoint` refuses without `--host-mounts`, so a machine with a host mount is refused too.

Because a live checkpoint carries the topology it was captured with, `--from` on a checkpoint rejects flags that would change it, including `--cpus`, `--mem`, `--storage`, and `--overlay`, naming the option: `cpus cannot be set when restoring a live checkpoint`. Its environment can still be set with `-e`. Use `--staging-dir` on the capture when the default location has too little room for the temporary assets.

From v1.36.0 a checkpoint taken with `--host-mounts` attaches each host mount only where `machine create --from` names it again with `-v HOST:GUEST`, and without it the restore is refused with the `-v` to pass, as [Branches and Checkpoints](/docs/introduction/concepts/forks-and-snapshots) describes.

A checkpoint carries the machine's `--credential` bindings, never their values. To have a restore
read the values from this host, name every binding again on `machine create --from`, exactly as it
was captured, with the same variable, hosts and options:

```bash
smolvm machine create --name notes-restored --from ./notes.checkpoint \
  --credential notion=NOTION_API_KEY@api.notion.com
```

A binding that differs or is missing is refused at create with `credential bindings on a restore
can only re-authorize the checkpoint's own`, followed by the binding as it was captured. A restore
given no `--credential` is created, but `machine start` refuses it, because it would intercept
HTTPS to the bound hosts without adding a value.

A restore runs with the network its checkpoint was captured with, allow list included. On a checkpoint captured on `virtio-net` the egress policy can change, because the host enforces it:

- `--allow-cidr`, `--block-private` and the egress rules each replace their own part of the captured policy, and a part not named stays as captured.
- `--allow-host` replaces the captured hosts and the captured CIDRs together, because each host is resolved to addresses that become the new CIDR list. Pass `--allow-cidr` again for any range to keep.

For example, a checkpoint that allowed only `example.org`:

| Restored with | Allows |
|---|---|
| `--allow-host example.com` | Only `example.com` |
| `--allow-cidr 1.1.1.1/32` | `example.org` and that address |
| `--block-private` alone | Its captured allow list |

Networking itself, the backend, the DNS resolver and options, a named network and the guest subnet stay as captured, and asking to change one is refused:

```text
networking cannot be set when restoring a live checkpoint: the guest resumes with the devices and resources it was captured with
an egress policy cannot be set when restoring a live checkpoint: the checkpoint was captured on the TSI backend, which cannot enforce one
```

Adding `--store DIR` writes an incremental checkpoint instead of one file. `--output` is still
what names the result, and with `--store` it becomes a self-contained directory on the same
filesystem as `DIR`, sharing unchanged chunks with the generations it keeps so history costs only
the differences:

```bash
smolvm machine checkpoint --name dev --store ./store -o ./store/dev.checkpoint
```

Like a single-file checkpoint, a stored one does not need the machine started `--branchable`. These commands work on a store:

- `machine checkpoint-log PATH` shows the generations it holds and the command to restore any of them.
- `machine create --from PATH --at '~N'` restores the one N generations back (quote it in zsh).
- `machine checkpoint-prune` removes what nothing references.
- `machine checkpoint-warm --from PATH` prepares it so a later restore clones a kept copy rather than rebuilding its RAM.

`machine checkpoint-warm` and `machine create` take two cache flags: `--restore-cache-entries` sets how many checkpoints stay ready, three by default, and `--restore-cache-gib` caps what they may hold together, 16 GiB by default.

See [Branches and Checkpoints](/docs/introduction/concepts/forks-and-snapshots) for what a checkpoint preserves and where it can be restored.

### Pause and resume a machine

```bash
smolvm machine pause --name dev
smolvm machine resume --name dev
```

`machine pause` saves the machine's memory and disks and stops it. `machine resume` continues its processes where they were, on the same host. A command sent to a paused machine fails with `machine 'dev' is paused`.

A pause is refused, and the machine keeps running, when it uses something a checkpoint cannot hold, such as a `--secret-*` value, `--gpu` or an image given as a directory. [Branches and Checkpoints](/docs/introduction/concepts/forks-and-snapshots) lists them. From v1.46.2 a machine with a bucket mounted can be paused too, though not checkpointed. A [CUDA machine](/docs/introduction/concepts/gpu#stop-or-pause-a-cuda-machine) needs `--cuda` on the resume.

### Change a running machine

These change a machine while it runs; the last column says when each takes effect. Everything else is `machine update` on a stopped machine, from its next start.

| Setting | CLI | `smolvm serve` API | On a running machine |
|---|---|---|---|
| Published TCP ports | `machine update -p`, `--remove-port` | `PUT /api/v1/machines/:name/ports` | At once; a UDP port, or one the CLI gives a listen address, needs a stop |
| Egress allow list | `machine update --allow-host`, `--allow-host-pattern`, `--allow-cidr`, `--allow-udp`, `--outbound-localhost-only`, `--remove-allow-host`, `--remove-allow-cidr`, `--remove-allow-udp` and `--reset-allow-list` | `POST /api/v1/machines/:name/egress`, or from v1.37.0 `PUT /api/v1/machines/:name/network` | At once on a machine started with an allow list; lifting the list, or adding one to a machine running without one, needs a stop |
| Host directory mounts | `machine mount add`, `machine mount rm` | `/api/v1/machines/:name/mounts` | At once, until the machine stops |
| CPUs, memory, disks | `machine resize` | `POST /api/v1/machines/:name/resize` | At once; memory and disks only grow |
| Host CPU cap | None | `PUT /api/v1/machines/:name/cpu-limit` | At once, on Linux with a cgroup smolvm controls |
| Credential values | `machine credentials refresh` | `PUT /api/v1/machines/:name/credential-values` | At once |
| Credential bindings | `machine credentials add`, `machine credentials remove` | `PUT /api/v1/machines/:name/credential-bindings` | From its next request, if a smolvm from v1.37.0 started it with at least one binding; otherwise from its next start |
| Environment variables | `machine update -e`, `--remove-env` | `PUT /api/v1/machines/:name/env` | From v1.37.0, for commands started from then on; a process already running keeps its own until it restarts |
| Labels | `machine update --label`, `--remove-label` | From v1.37.0, `PATCH /api/v1/machines/:name/labels` | Any state |

Any other `machine update` setting, such as `--cpus`, is refused on a running machine with `invalid vm state: expected stopped, got Running`, and so is an update that mixes one of these with anything else, such as `-e` with `--label`.

`machine credentials refresh` rotates the values of a machine's `--credential` bindings. It reads
each binding's variable from the shell that runs it, and the machine uses the new value from its
next request:

```bash
NOTION_API_KEY=secret_new... smolvm machine credentials refresh --name notes
```

Name bindings, as in `machine credentials refresh --name notes notion`, to refresh only those; with none, every binding is read. A binding whose variable is unset or empty, an unknown binding, and a machine with no bindings are refused.

- **When a `--secret-command` sets a binding's variable**, refresh runs that command again instead, and the shell needs no variable set.
- **On a stopped machine** it changes nothing and says so, since the next `machine start` reads the values from its own environment.
- **A machine created through `smolvm serve`** takes its values from the API route instead, and the command refuses it with that route's path.

From v1.36.0, `machine credentials add` and `remove` change which bindings a machine has:

```bash
GH_TOKEN=ghp_... smolvm machine credentials add --name web --credential gh=GH_TOKEN@api.github.com
smolvm machine credentials remove --name web gh
```

`add` takes the same `--credential` form as `machine create`, needs each variable set in the shell that runs it, and replaces a binding of the same name. When the change applies depends on the machine:

- **Running, started with at least one binding, except the next case:** it takes the value with no restart. New commands get the placeholder and the host substitutes it from the next request. A new host is trusted by the guest at once on a machine started on v1.36.1 or later.
- **Running, booted by smolvm v1.34 to v1.36 with at least one binding:** it keeps the bindings it is running with when v1.37.0 or later changes them. `add` and `remove` save the change, apply it from the next start and fail with `it was started by an older smolvm`, while `machine credentials refresh` still changes its values at once.
- **Stopped, or running but started without bindings:** it takes the change at its next start, which reads the value from the environment of `machine start`.

On a running machine that started without bindings, every HTTPS request from a command started after the change **fails its certificate check until that restart**, to a host with no binding too, so stop and start it right away.

These are refused:

- a host outside the machine's `--allow-host` list, a variable that is unset, an unknown binding and a missing machine;
- from v1.37.0, a value longer than 8 KiB (8192 bytes), by `add` and `refresh`;
- from v1.37.0, `add` on a machine whose networking is off, rather than turning networking on: bindings need it.

A longer value read when a request is made, from a `[secrets]` file or the environment `machine start` saw, is not refused up front. Each request that carries its placeholder to the bound host fails with `502` and `smolvm credentials: credential unavailable`, and with `:set-header` every request to that host fails.

After `remove` on a running machine, the host the binding covered stays on the interceptor until the machine stops. Nothing is substituted, and the old placeholder is refused with a `403`. The host is still held to HTTP/1.1, so WebSocket upgrades and gRPC are refused and a `br` or `zstd` response is answered `502`.

From v1.36.1 `machine ls --json` and `machine status --json` list each binding's `name`, `env_var` and `hosts`, never its value.

### Resize a running machine

```bash
smolvm machine resize --name dev --cpus 4 --mem 2048
```

`machine resize` grows a running machine without rebooting it, and the guest sees the change at once: `nproc` and `/proc/meminfo` report the new figures on the next command. It takes `--cpus`, `--mem`, `--storage` and `--overlay`, at least one of them.

- **Memory, storage and overlay** grow only, and platform alignment applies to a memory target. A memory grow the host cannot back is refused with `insufficient host or VMM parent memory headroom for requested growth`, and the machine keeps running at its old size.
- **CPU shrinking** works only on Linux, on compatible x86_64 runtimes and from v1.37.3 on arm64. A Mac refuses it with `live CPU shrink requires Linux with offline-CPU checkpoint support; no CPUs changed`.
- **A storage disk kept as a file** on the host holds at most 16000 GiB, and from v1.47.0 a resize past that is refused.

To make a smaller machine on any host, stop it and use `machine update`.

### Update a machine

```bash
smolvm machine stop --name dev
smolvm machine update --name dev --cpus 6 --mem 12288
smolvm machine start --name dev
```

`machine update` changes configuration for the next start, so the machine must be stopped first. On a running machine the command fails with `invalid vm state: expected stopped, got Running`.

Labels, the allow list, published TCP ports and, from v1.37.0, environment variables are the exceptions, when an update changes only them. A host directory can be mounted into a running machine with `machine mount add`, below.

```bash
smolvm machine update --name dev -e LOG_LEVEL=debug
smolvm machine update --name dev --remove-env LOG_LEVEL
```

On a running machine each prints `running; new commands get it now, processes already running keep
theirs until restarted`, and the change is kept for later starts.

On a stopped machine it also takes:

- `--remove-volume [HOST:]GUEST`, `--no-gpu`, `--no-rosetta` and `--no-egress-interceptor` to take a setting back out.
- `--storage` and `--overlay` to grow the disks of a machine that has started at least once. On one that never started they fail with `open disk: No such file or directory`.

From v1.45.11 `--remove-volume` takes the guest path alone, and one update can take a mount away and put another in its place:

```bash
smolvm machine update --name dev --remove-volume /app -v ./other:/app
```

From v1.38.0 it also replaces the workload command of a stopped machine, from its next start. The
command goes after `--`, and a command without it is refused:

```bash
smolvm machine update --name dev -- python -m http.server 8000
```

From v1.38.0 it changes the private ranges a stopped machine reopens under `--block-private`, from
its next start. `--allow-private CIDR` reopens another, and turns the block on for a machine
created without it; `--remove-allow-private CIDR` closes one again, written as it was added; and
`--reset-allow-private` keeps only this update's `--allow-private` ranges, so with none it closes
them all and keeps the block.

It also edits the egress policy, which is otherwise fixed at create time:

- **Add entries** with `--allow-host`, `--allow-host-pattern`, `--allow-cidr`, `--allow-udp` and `--outbound-localhost-only`.
- **Take entries out** with `--remove-allow-host`, `--remove-allow-cidr` and `--remove-allow-udp`.
- **Turn networking on and off** with `--net` and `--no-net`. From v1.36.0 `--no-net` also drops `--block-private`, a `--guest-subnet`, a named `--network` and the machine's credential bindings.
- **Change the resolver options** for the next start with `--dns-option` and `--clear-dns-options`. A checkpoint resumes with the options it was captured with, and `machine create --from` a checkpoint with a different set is refused.

On a stopped machine the new policy applies from the next start, and only the named destinations answer afterwards:

```bash
smolvm machine update --name dev --allow-host example.com
smolvm machine start --name dev
```

On a running machine that was started with an allow list, an update that only changes the list and keeps one in force applies at once, from the machine's next connection or DNS lookup, and the command reports `running; applies now`. That covers hosts, patterns, CIDRs, UDP allows, `--outbound-localhost-only` and `--reset-allow-list` with the entries to keep. A removed name's addresses are refused at once, including when the new list names no host at all.

A change that would lift the list, or give one to a running machine that has none, is refused until the machine is stopped.

Running or stopped, removing the last host or CIDR is refused, since it would allow every host. To mean that, stop the machine and pass `--net`.

From v1.38.0 `machine create --allow-host` keeps the name only, and `machine start` resolves it again, so removing the host closes its addresses too. A machine created by an earlier release also holds the addresses its create resolved the name to, which look like `--allow-cidr` entries and stay allowed after the name goes. Take those out with `--remove-allow-cidr`, or replace the whole list with `--reset-allow-list` and the entries to keep, which leaves exactly those.

`machine status --json` and `machine ls --json` show the list as `allowed_hosts` and `allowed_cidrs`.

Published TCP ports change the same way: on any running machine, including one on the default
backend or with no networking, `-p` and `--remove-port` apply at once and the command reports `running; applies now`. A removed port stops accepting while
connections it already accepted carry on. A UDP port, a port that names a listen address, or an
update that mixes ports with other settings, still needs the machine stopped.

### Mount a host directory

```bash
smolvm machine run \
  --image python:3.12-alpine \
  --volume "$PWD:/app" \
  -- python3 /app/main.py
```

A mounted host directory is visible to the guest. Do not mount sensitive host paths into untrusted workloads.

Add `uid=N` and optionally `gid=N` after the guest path to choose the guest user that owns the
mount's files, so they belong to the user the workload runs as without a `chown`. Without it, the
guest sees the host's numeric owner:

```bash
smolvm machine create --name dev --image alpine -v "$PWD/data:/data:uid=1000"
smolvm machine run --image alpine -v "$PWD/data:/data:ro:uid=1000,gid=1001" -- ls -ln /data
```

`gid` defaults to the `uid`. The owner covers every file that records none of its own, which is every file the host creates or replaces. A file the guest creates keeps the owner it was created with.

The option is set when the machine boots, so `machine mount add` refuses it: add the mount with `machine update -v` on the stopped machine instead. A `:staged` mount, `gid=` without `uid=`, a non-numeric value and `smolvm pack run` refuse it too.

`machine mount add` mounts a host directory into a running machine without a restart, and
`machine mount rm --target GUEST` takes it out again:

```bash
smolvm machine mount add --name dev -v "$PWD/data:/data"
smolvm machine mount add --name dev -v "$PWD/ref:/ref:ro"
smolvm machine mount ls --name dev
smolvm machine mount rm --name dev --target /data
```

The directory appears at once, `:ro` makes it read-only in the guest, and `mount ls --json` lists what was added. Such a mount lasts until the machine stops; to keep one across restarts, add it with `machine update -v` while the machine is stopped. A branch of the machine starts with the same mounts.

`mount add` refuses a stopped machine, a `:staged` mount, and a guest path that already has a mount, whether added this way or from the machine's configuration. `mount rm` only removes what `mount add` added.

### Mount an S3 bucket

The same flag mounts S3-compatible object storage when the source is an `s3://` URL. The full form is `SOURCE:GUEST_PATH[:ro]`, and the guest path must be absolute:

```bash
smolvm machine run --net \
  --image python:3.12-alpine \
  --env AWS_ACCESS_KEY_ID=... \
  --env AWS_SECRET_ACCESS_KEY=... \
  --volume "s3://my-bucket/prefix:/data:ro" \
  -- python3 -c "import os; print(os.listdir('/data'))"
```

The bucket is mounted by the machine's agent from inside the guest, so the image needs no S3 or FUSE tooling. Credentials are read from the machine's environment, and `AWS_ENDPOINT_URL` points at an S3-compatible service such as R2 or MinIO. A bucket with no credentials is read anonymously.

Remote volumes need egress to reach the bucket, so an ephemeral run without `--net` is rejected rather than started. `machine run` and `machine create` accept an `s3://` source; `machine update` and `pack run` do not.

A bucket mount is not a full POSIX filesystem:

- Symlinks are not supported, and changes to ownership, permissions, executable bits and timestamps are not kept, so a copied Git repository can lose information even when every file's contents match.
- A rename is a server-side copy followed by a delete of the source. It is not atomic, and when the delete fails both names can exist.
- Writes are staged in the machine until a flush or `fsync` uploads them; writes lost with the machine before that are gone.

### Pass a serial device into a machine

From v1.37.0, `--serial DEVICE[:BAUD]` on `machine run` and `machine create` passes a host serial
device, such as a USB-serial adapter or a dev board, into the machine. The guest sees the first one
as `/dev/ttySMOL0` and the next as `/dev/ttySMOL1`, in flag order, and any user in the guest may
open it:

```bash
smolvm machine create --name bench --image alpine --serial /dev/cu.usbserial-0001:115200
smolvm machine start --name bench
smolvm machine exec --name bench -- sh -c 'printf "AT\r" > /dev/ttySMOL0'
```

`BAUD` defaults to 115200. On Linux it must be a standard rate, and another fails the start with
`unsupported baud rate`. The device must exist when the machine starts; a missing one fails the
start with `serial device /dev/...: No such file or directory`.

### Run a hypervisor inside the machine

`--nested` exposes the host's virtualization extensions to the guest so it can run KVM, which is
what lets smolvm, QEMU or another hypervisor run inside the machine:

```bash
smolvm machine run --nested --net --image ubuntu:24.04 -- sh -c "ls -l /dev/kvm"
```

It is off by default, because nesting turns work the guest would do natively into vmexits and a
nested guest runs far slower.

The host has to be able to offer the extensions in the first place, and smolvm checks before the
VM boots rather than failing inside the guest. On Apple silicon that means an M3 or newer and
macOS 15 or later; on Linux it means nested KVM is enabled, through `kvm_intel.nested=1` or
`kvm_amd nested=1`. A host that cannot returns an error naming the check result.

[Android Emulator in a Machine](/docs/guides/android-emulator) runs a guest hypervisor end to end.

Running a Docker daemon in a machine does not need this flag. Containers share the guest kernel,
so [Docker in a Machine](/docs/guides/docker-in-a-machine) works without it.

### Connect machines on a named network

Machines created with the same `--network NAME` reach each other directly by address; machines on
different networks cannot:

```bash
smolvm machine create --name db  --image alpine --network lab
smolvm machine create --name app --image alpine --network lab
smolvm machine start --name db && smolvm machine start --name app
smolvm machine exec --name db -- ip -4 addr show eth0
```

Each member gets a `100.96.N.2` address when it starts, which can change after a stop and start, so read it rather than hardcoding it. Names do not resolve: `app` reaches `db` by its address only. Each network leases addresses from its own pool, so two networks can hand out the same one.

`--network` implies `--net`, needs the virtio-net backend, and cannot be combined with `--guest-subnet`.

From v1.38.0 a `--deny-cidr` covering a member's address wins over membership: the machine's packets to that member are dropped and recorded as egress denials, which `machine egress-events` lists.

### Moving the guest off the default range

A virtio-net guest's link is `100.96.0.0/30` by default: the gateway and resolver take the first
address, the guest the second. That sits inside `100.64.0.0/10`, the carrier NAT range a VPN such
as Tailscale claims for its whole network, so a guest that runs one loses the gateway its own DNS
depends on.

`--guest-subnet` moves the link:

```bash
smolvm machine run --guest-subnet 10.200.0.0/30 --net --image alpine -- ip -4 -o addr show eth0
# 3: eth0    inet 10.200.0.2/30 scope global eth0
```

It implies `--net` and `virtio-net`, so never add it to a machine meant to have no network, and
naming `tsi` beside it is refused with `--guest-subnet requires the virtio-net backend`. It is set
at create time: `machine update` has no equivalent, so changing it means a new machine.

### What moves a machine to virtio-net

These select `virtio-net` when you have not named a backend, because each one needs something
`tsi` cannot provide:

| You passed | Why virtio-net |
|---|---|
| `--port` / `-p` | at create, only virtio-net serves inbound connections; a running `tsi` machine gets its new TCP ports through a host forwarder |
| `--allow-host`, `--allow-cidr`, `--outbound-localhost-only`, `--block-private`, `--deny-cidr`, `--allow-udp` | the egress policy is enforced by the host-side gateway |
| `--credential` | the host substitutes credentials in that gateway |
| `--network` | a named inter-VM network is fabric routing in that gateway |
| `--guest-subnet` | a custom guest link shapes the virtio-net interface |

So adding an egress allow list to a machine changes more than its egress. The machine gains an
`eth0` with a real address, and `ping` starts working, which is the opposite of what the default
backend does above:

```bash
smolvm machine run --net --image alpine -- ip -4 -o addr show scope global
```

```text
2: dummy0    inet 203.0.113.1/24 brd 203.0.113.255 scope global dummy0
```

```bash
smolvm machine run --net --allow-host example.com --image alpine -- ip -4 -o addr show scope global
```

```text
3: eth0    inet 100.96.0.2/30 scope global eth0
```

Naming `tsi` explicitly alongside any of them is refused rather than silently ignored, because
`tsi` would not enforce the policy it was given:

```text
ports:  published ports require the virtio-net backend (TSI is outbound-only); remove
        --net-backend tsi or set it to virtio-net
egress: egress policy (--allow-cidr/--allow-host/--outbound-localhost-only/--block-private)
        requires the virtio-net backend; TSI does not enforce it. Remove --net-backend tsi or
        set it to virtio-net
```

## Common resource flags

| Flag | Meaning |
|---|---|
| `--image`, `-I` | OCI image, local image archive, stdin archive (`-`), or unpacked rootfs. A reference may carry a tag and a digest together, `alpine:3.20@sha256:...`, which pins the bytes while keeping the tag readable |
| `--name`, `-n` | Machine name |
| `--net` | Enable networking |
| `--allow-host` | Allow egress to a hostname and its subdomains. From v1.38.0 a name never opens the host itself: an answer in loopback, `0.0.0.0/8` or link-local is dropped, and a name with no other answer, such as `localhost`, is refused, so reach the host's loopback with `--allow-cidr` |
| `--allow-host-pattern` | Allow egress to an exact hostname, or to the subdomains of `*.domain`; any other pattern is refused |
| `--allow-cidr` | Allow egress to a CIDR |
| `--enforce-sni` | From v1.45.0, on `machine run` and `machine create`: also hold each connection to the names in the `--allow-host` list, not only to their addresses, as [Networking](/docs/introduction/concepts/isolation-networking-credentials#networking) describes. Refused without `--allow-host` or `--allow-host-pattern` |
| `--allow-udp` | Allow UDP to a CIDR, optionally on one port or a range, as `CIDR[:PORT[-END]]`; a `--deny-cidr` still wins; implies `--net` |
| `--block-private` | Keep the public internet open and block private, internal and link-local destinations, cloud metadata and the host's loopback, and from v1.38.2 every address the host itself holds, such as a public IPv6 or a VPN address; implies `--net` |
| `--allow-private` | Reopen one private CIDR under `--block-private`, which it implies; cloud metadata stays blocked. From v1.38.0 also on `machine update`, with `--remove-allow-private` and `--reset-allow-private` |
| `--allow-host-loopback` | On `machine run` only: let a machine on the default `tsi` backend reach services on the host's own `127.0.0.1` and `::1`, which `tsi` keeps closed. A `virtio-net` machine reaches them by default through `host.smolvm.internal`, as [Isolation, networking and credentials](/docs/introduction/concepts/isolation-networking-credentials#networking) describes with how to close it; cloud metadata stays blocked; implies `--net` |
| `--deny-cidr` | Refuse egress to a CIDR before any allow is checked, so it wins over every allow list; on `machine run` and `machine create`, not `update`; implies `--net` |
| `--dns` | Resolve guest names through this resolver IP instead of the host's own; implies `--net` |
| `--dns-option` | Add a resolver option to the guest's `resolv.conf`, such as `timeout:1`; repeatable, written in order as one `options` line. musl images such as Alpine honor only `ndots`, `timeout` and `attempts` |
| `--credential` | Bind a credential as `NAME=ENV_VAR@HOST[,HOST...][:body][:set-header=HEADER]`: the guest gets a placeholder in `ENV_VAR`; the host substitutes the real value only on HTTPS requests to the listed hosts, which may be wildcards such as `*.example.com`. `:body` also substitutes it in a form-encoded request body, for OAuth tokens, and `:set-header` sets that header to the whole value, in either order. Refused on an ephemeral run of a `.smolmachine`; create a machine from it instead |
| `--secret-command` | From v1.47.0, on `machine run`, `create`, `exec` and `branch`: set `GUEST_VAR` to what a host command prints, as `GUEST_VAR=COMMAND`. See [Secrets and SSH keys](/docs/introduction/concepts/isolation-networking-credentials#secrets-and-ssh-keys) |
| `--extra-ca-roots` | From v1.38.0, on `machine run`, `machine create` and `machine update`: trust the CA certificates in a PEM file for this machine only, in its guest CA bundle and its credential interceptor; repeatable. On `machine update` it replaces the machine's roots with the files named, so name every CA to keep, and `--remove-extra-ca-roots` takes them all out. See [Isolation, networking and credentials](/docs/introduction/concepts/isolation-networking-credentials#networking) |
| `--cpus` | vCPU count |
| `--mem` | Guest memory in MiB |
| `--shm-size` | Size of `/dev/shm`, such as `512m`, `2g` or `25%`; half the guest memory by default. Also on `machine update` |
| `--volume`, `-v` | Mount a host directory or an S3 bucket: `SOURCE:GUEST_PATH[:ro]`, and for a host directory `[:uid=N[,gid=N]]` to set the guest owner of its files. A guest path alone, such as `-v /var/lib/docker`, is a directory on the machine's own disk that persists across stop and start |
| `--cache-disk` | Mount a shared cache disk as `BASE:/guest/path`. `BASE` is a raw or qcow2 image that stays read-only and can back many machines; this machine writes only to its own layer, which its branches copy. A blank `BASE` gets an ext4 filesystem |
| `--port`, `-p` | Forward `HOST_PORT:GUEST_PORT`, with `/udp` appended for a UDP port and, from v1.43.0, a host address in front to [listen beyond loopback](#publish-a-port-or-a-range-of-ports) |
| `--auto-ports` | Publish every TCP port the guest listens on at the same host port on loopback, while it listens |
| `--auto-ports-exclude` | A guest port auto ports never publish; repeatable, and implies `--auto-ports` |
| `--user`, `-u` | Run the workload as a name or `uid[:gid]` |
| `--max-image-size` | On `machine run` and `machine create`: the largest local image archive accepted, such as `16GiB`, `512M` or a byte count; 8 GiB by default. A larger archive is refused with its size, and `SMOLVM_MAX_IMAGE_BYTES` sets the same limit |
| `--oci-platform` | On `machine run`, `machine create` and `pack create`: the platform to pull from a multi-platform image, such as `linux/amd64`; a platform the image does not have is refused |
| `--allow-system-mounts` | On `machine run`, `machine create`, `machine update` and `pack run`: allow read-only host `/etc` and `/var/log` mounts below `/host`, which are refused otherwise. It exposes sensitive host data to the guest, so never use it for untrusted workloads |
| `--serial` | On `machine run` and `machine create`: pass a host serial device into the machine as `/dev/ttySMOL0`, `/dev/ttySMOL1` and so on, as `DEVICE[:BAUD]`, 115200 by default; repeatable |
| `--disk` | Attach a host disk image or block device as `/dev/vdc`, `/dev/vdd` and so on, in order; `:ro` makes it read-only. smolvm never formats or mounts it, and a missing path is refused |
| `--workdir`, `-w` | The workload's working directory; also on `machine update` |
| `--no-workspace` | From v1.39.0, on `machine run` and `machine create`: leave `/workspace` to the image, with no storage-disk directory bound or linked there, for a tool that syncs a folder into it or mounts its own disk there. Files written to `/workspace` then live in the machine's own filesystem, which keeps them across stop and start. The API form is `noWorkspace: true` |
| `--interactive`, `-i` | Keep stdin open |
| `--tty`, `-t` | Allocate a TTY |
| `--smolfile`, `-s` | Read configuration from a Smolfile |
| `--block-io` | Host block I/O engine, `sync` or `async` |
| `--disk-durability` | `full` (the default): a guest `fsync` waits for the host's disk. `deferred`: guest writes reach it on the host's schedule, much faster for fsync-heavy work such as database commits, but a host crash can lose recent writes. Also on `machine update`, for the next start |
| `--stop-signal` | On `machine create`: the signal the workload gets when the machine stops, so it can save its state and exit; a name such as `SIGINT` or a number, `SIGTERM` by default |
| `--stop-timeout` | On `machine create`: seconds the workload gets to exit after that signal before it is killed, 10 by default and at most 300 |
| `--stop-on-exit` | On `machine create`: stop the machine once its workload exits, whatever the status, flushing storage first |
| `--seed-digest-ttl` | Reuse an image digest resolved at most this many seconds ago when seeding |
| `--guest-subnet` | IPv4 subnet for the guest link, such as `10.200.0.0/30` |
| `--net-backend` | Networking implementation: `tsi` (default), `virtio-net`, or `host`, which shares the host's own addresses and ports |

`--block-io` chooses the host engine that services the machine's disk requests. `machine run`, `machine create` and `smolvm pack run` all accept it:

- `sync` services one request at a time on the virtio block worker.
- `async` submits queued raw-disk reads through a restricted Linux io_uring. Try it when a workload is disk heavy on a Linux host.

`async` is Linux only and does not fall back. On any other host the machine refuses to start with `async block I/O is currently supported on Linux hosts only; use --block-io sync`.

Defaults are 4 vCPUs, half the host's RAM as guest memory (at least 1024 MiB and at most 8192 MiB), 20 GiB of storage, and a 10 GiB overlay. A machine keeps the memory it was created with, and a pack's default stays 8192 MiB.

On macOS and Linux memory is elastic: the host commits and reclaims memory according to guest use. On Windows a running machine that is not branchable reserves its full memory against the commit limit, as [CPU and memory](/docs/introduction/concepts/persistent-state-volumes-resources#cpu-and-memory) describes.

## How networking behaves inside a machine

Networking is off until you pass `--net`. What you get then depends on the backend, and the
default one behaves in a way that surprises people the first time they look inside a machine.

The default backend, `tsi`, carries the guest's TCP and UDP connections directly rather than
emulating a network card. Outbound connections work and DNS works. Published ports do not: a
machine that publishes one is moved to `virtio-net` instead, which is the next section. But on
`tsi` there is no virtual interface for the guest to show you:

```bash
smolvm machine exec --name web -- ip link show
```

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 ...
2: dummy0: <BROADCAST,UP,LOWER_UP> mtu 1500 ...
```

`lo` and `dummy0` are the whole list. There is no `eth0`, the guest holds no IP address of its
own, and `ip route` shows only a placeholder route. None of that means networking is broken.

**`ping` does not work on this backend, and its failure is misleading.** ICMP is not TCP or UDP,
so `tsi` does not carry it:

```bash
smolvm machine exec --name web -- ping -c1 8.8.8.8
```

```text
ping: sendto: Network unreachable
```

The machine reached the internet perfectly well a moment later:

```bash
smolvm machine exec --name web -- wget -qO- https://example.com
```

```text
<!doctype html><html lang="en">...
```

So check connectivity with something that speaks TCP (`wget`, `curl`, or your own client) and
treat a missing interface and a failing `ping` as expected rather than as symptoms.

### When you need a real interface

Pass `--net-backend virtio-net` and the guest gets an ordinary network card, its own address, and
ICMP:

```bash
smolvm machine create --name web --image alpine --net --net-backend virtio-net
smolvm machine start --name web
smolvm machine exec --name web -- ip link show
```

```text
1: lo: <LOOPBACK,UP,LOWER_UP> ...
2: dummy0: <BROADCAST,NOARP> ...
3: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
```

```bash
smolvm machine exec --name web -- ping -c1 8.8.8.8
```

```text
1 packets transmitted, 1 packets received, 0% packet loss
```

Choose `virtio-net` when the workload inspects its own interfaces, needs ICMP, or runs software
that expects a routable address, such as a VPN client, a container runtime, or a network test suite.
Otherwise the default is the one to keep: it needs no interface configuration in the guest and
carries the traffic most workloads actually make.

### Sharing the host's network

`--net-backend host`, with `--net`, gives the guest the host's own network: a server in the
guest listens on the host's port directly, with no `-p`, and the guest reaches services on the
host's loopback as `127.0.0.1`. There is no boundary between the two on the network, so keep it
for trusted local work.

```bash
smolvm machine create --name hostnet --image alpine --net --net-backend host
```

A port the guest listens on is bound on every host interface, not only loopback. The backend
refuses what it cannot keep: published ports (`host networking binds host
ports directly and cannot publish port mappings`), an egress policy such as `--allow-host` or
`--block-private`, a named network or `--guest-subnet`, `--auto-ports`, `--credential` bindings,
a machine created through `smolvm serve`, a host that sets `SMOLVM_PUBLISH_ADDR` or
`SMOLVM_EGRESS_FLOOR=strict`, and `machine checkpoint`.

### Connection limits

Each guest TCP connection or UDP flow holds one socket in the machine's host process, on both backends, so the host's per-process open-file limit caps how many a guest can have open at once. smolvm raises the soft limit to the hard limit when a machine starts.

macOS caps a process at `kern.maxfilesperproc` files, which only root can raise. A machine on a Mac with 8 GB, where `kern.maxfilesperproc` is 10240, holds about 9,900 connections at once. `sysctl kern.maxfilesperproc` gives the host's limit.

Past the limit a connect fails in the guest with `EMFILE` on `tsi`. On `virtio-net` the connection is reset and the machine log names the limit. `virtio-net` also caps a machine at 65,536 open TCP connections, which `SMOLVM_TCP_RELAY_CAPACITY` changes.

Outbound connections leave from the host's own local ports, which every machine on the host shares,
and a closed connection keeps its port for the TCP TIME-WAIT. A guest that opens and closes
connections faster than the host can recycle ports sees `EADDRNOTAVAIL`.

Run `smolvm machine COMMAND --help` against your installed version for the complete flag set.
