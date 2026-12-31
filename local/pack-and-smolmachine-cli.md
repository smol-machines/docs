---
title: Pack and .smolmachine CLI
---

# Pack and .smolmachine CLI

`smolvm pack create` turns an OCI image or a stopped persistent VM into a reusable machine artifact.

For an output path such as `./python312`, pack creation produces:

- `python312`: a platform-specific launcher stub with the VM runtime
- `python312.smolmachine`: the VM payload containing the root filesystem, OCI layers, and storage

Keep both files when distributing the launcher form.

## Pack from an OCI image

```bash
smolvm pack create --image python:3.12-alpine -o ./python312
./python312 run -- python3 --version
```

The direct launcher run is ephemeral. Each run starts from the packed state and is cleaned up on exit.

`-o` (`--output`) names the file to write. From v1.39.1 an output whose directory does not exist, that is a directory, or that ends in a path separator is refused before the pack machine boots, with a config error naming the path, such as `directory ./dist does not exist; create it first or pick another path`.

`--cpus` and `--mem` on `pack create` cap what machines made from the pack may use, 4 vCPUs and 8192 MiB unless a [Smolfile](/docs/introduction/concepts/smolfile) or the source machine says otherwise. On macOS and Linux memory is committed only as the guest touches it; on Windows a running machine made from the pack that is not branchable reserves the full amount against the commit limit, as [CPU and memory](/docs/introduction/concepts/persistent-state-volumes-resources#cpu-and-memory) describes.

`--image` also takes a local source: a `docker save` archive, `-` to read one from stdin, or an
unpacked root filesystem directory:

```bash
smolvm pack create --image ./myapp.tar -o ./myapp
docker save myapp:latest | smolvm pack create --image - -o ./myapp
```

You can also run a payload through the installed CLI:

```bash
smolvm pack run --sidecar ./python312.smolmachine -- python3 --version
```

The VM that `pack create` pulls in resolves names through the host's own resolver. Pass `--dns <IP>`
when the pull needs a different one; a pack made `--from-vm` defaults to that machine's own `--dns`.
`pack run --dns <IP>` points the running guest at another resolver and implies `--net`, and
`pack run --dns-option` adds resolver options as `machine run` does.

## Pack a stopped machine

Use a persistent machine when setup requires multiple commands:

```bash
smolvm machine create --name app --image python:3.12-alpine --net
smolvm machine start --name app
smolvm machine exec --name app -- pip install requests
smolvm machine stop --name app
smolvm pack create --from-vm app -o ./app
```

Stop the machine before packing it. The artifact captures durable disk state, but by default not `/workspace`. It does not capture live RAM, running processes, or open connections.

## Create a persistent machine from an artifact

```bash
smolvm machine create --name app-dev --from ./app.smolmachine
smolvm machine start --name app-dev
smolvm machine exec --name app-dev -- python3 -c "import requests"
smolvm machine stop --name app-dev
```

This path gives the artifact a normal named-machine lifecycle. Changes made through `machine exec` persist across stop/start cycles.

`machine create --from` takes every option `--image` takes. The pack's CPUs, memory, command, environment, working directory, user and network are defaults that a flag replaces: `--cpus 2 --mem 1024` on a pack made from a 4 vCPU, 8 GiB machine gives a 2 vCPU, 1 GiB machine. Before v1.34.0 some flags were dropped on `--from` without an error.

`--image` accepts a pack too, when a registry answers the image reference with one. From v1.45.3 a machine made that way gets no network and no GPU unless you pass `--net` or `--gpu`, whatever the pack asks for; `--from` keeps the pack's defaults.

A pack does not carry `--credential` bindings, so pass them again on `machine create`; `pack create` warns when the source machine has some. A `machine checkpoint` carries them, and restoring one from the CLI names each again with the same `--credential` flag; see [Checkpoint and restore a running machine](/docs/local/machine-lifecycle-cli-reference#checkpoint-and-restore-a-running-machine).

## One prepared base, one machine per working directory

Packing a base once and creating from it per task gives each machine its own mounts and sockets,
which branching cannot do. Prepare the base and stop it before packing:

```bash
smolvm machine create --name base --image python:3.12-alpine --net
smolvm machine start --name base
smolvm machine exec --name base -- pip install requests
smolvm machine stop --name base
smolvm pack create --from-vm base -o ./base
```

Then create one machine per working directory from the same artifact, each with its own mount and
its own socket:

```bash
smolvm machine create --name work-a --from ./base.smolmachine \
  -v "$PWD/work-a:/work" --expose-socket /run/app.sock
smolvm machine create --name work-b --from ./base.smolmachine \
  -v "$PWD/work-b:/work" --expose-socket /run/app.sock
```

Every machine created from one artifact reads the same extracted layers, and each keeps its own
overlay, so what one writes stays in that machine. Delete one and the layers stay for the others.

## Launcher daemon mode

The generated launcher also has a persistent daemon mode:

```bash
./app start
./app exec -- python3 -c "print('hello')"
./app stop
```

In launcher daemon mode, changes made through `exec`, package installs included, persist from one `exec` to the next, and `/workspace` persists across stop/start. Use `machine create --from` when the artifact should become a normal named machine.

## Sizing the export helper

Packing a stopped machine runs a short-lived helper VM that mounts the image's layers and tars the
merged tree. smolvm sizes that helper from the host and the image: memory is 4096 MiB or half of
what the host has free, whichever is smaller, never below 1024 MiB, and the disk follows the
image's size rather than a fixed default.

Two environment variables override the sizing when the automatic choice is wrong:

| Variable | Overrides |
|---|---|
| `SMOLVM_EXPORT_HELPER_MEMORY_MIB` | the helper's memory, in MiB |
| `SMOLVM_EXPORT_HELPER_STORAGE_GIB` | the helper's storage disk, in GiB |

```bash
SMOLVM_EXPORT_HELPER_STORAGE_GIB=128 smolvm pack create --from-vm app -o ./app
```

Reach for the storage one when an export of a large image fails for room. The disk is sparse, so a
generous value costs nothing on the host until it is written.

Two things to know before setting either. **A value that is not a positive whole number is ignored
without a warning** and the automatic sizing runs instead, so a typo looks exactly like a setting
that had no effect. And an override is taken literally: it skips the floor the automatic path
applies, so a value smaller than the export needs will fail where the automatic choice would not.

## Architecture compatibility

The payload can move between supported host operating systems when the host architecture matches. An arm64 artifact requires an arm64 host; an x86_64 artifact requires an x86_64 host. The launcher stub is specific to the host platform that created it, so use a launcher built for the destination platform or run the `.smolmachine` payload with an installed compatible `smolvm`.

The manifest records the guest platform, host platform, creation time, and smolvm version. Cross-architecture restore is not supported.

## Clean up pack extractions

```bash
smolvm pack prune --dry-run
smolvm pack prune --all
```

`pack prune` removes cached pack extractions that no machine references, keeping five unused ones
unless `--keep N` says otherwise; `--all` removes every unused one and `--dry-run` lists what would
go. On Linux, `--artifact <SHA8|PATH>` removes only one pack's shared extraction, named by its
eight-digit checksum or its `.smolmachine` file, unless a machine references it. Elsewhere
`--artifact` is refused, because shared extractions exist only on Linux.

## Disk state, RAM, and migration

A `.smolmachine` is a disk artifact. It packages the prepared filesystem and storage needed to start another machine. It is not:

- A live-memory checkpoint
- A capture of running processes
- A live migration stream
- A way to move an active VM between hosts without stopping it

To move a running local machine to the cloud with its processes, use [`smol machine move`](/docs/cloud/lifecycle-storage-networking#move-a-local-machine-to-the-cloud), which lists the machines it can move. This artifact workflow moves only a stopped machine's disks: stop and pack the machine, then use an artifact deployment path supported by the destination.

## Registry

Use the registry to discover and transfer published `.smolmachine` artifacts:

```bash
smolvm pack pull registry.smolmachines.com/library/alpine:latest \
  -o alpine.smolmachine
```

Without `-o`, `pack pull` keeps the artifact in the local cache and prints the `machine create`
command that starts a machine from it. `pack list` shows every pulled artifact with its digest,
size, age and cache path, and `--json` for scripts.

See [Registry](/docs/cloud/registry) for artifact names, authentication, publishing, and cloud availability. Registry support does not make incompatible architectures interchangeable.
