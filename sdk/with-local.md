---
title: Use SDK in Local
---

# Use SDK in Local

The local target runs a microVM through the engine embedded in the `smolmachines` package. Select `target: "local"` explicitly when an environment may also contain cloud credentials.

## Platform requirements

The prebuilt local SDK supports:

- macOS 11 or later on Apple Silicon
- Linux x86_64 or arm64 with glibc 2.34 or later, or from 1.40.4 glibc 2.28 or later for the Python package
- Linux with access to `/dev/kvm`

Common supported Linux distributions include Ubuntu 22.04+, Debian 12+, RHEL 9, and Amazon Linux 2023.

From v1.38.1, the npm package, the Python package, the Go module and the Rust crate also run local machines on Windows x64 with Windows Hypervisor Platform, after the first-run step [Windows and WSL](/docs/introduction/concepts/supported-platforms#windows-and-wsl) names. Delete each machine explicitly there, such as with Python's context manager or `delete()`, since a machine can outlive a crashed process. A machine from the Rust crate outlives its program on every host until `delete()`.

On Linux, the Python wheel is built for glibc 2.28 (tagged `manylinux_2_28`), and from 1.40.4 its `local_availability()` accepts a host with glibc 2.28 or later, such as RHEL 8 or Debian 10 with Python 3.9 and pip 20.3 or later. Before 1.40.4 it answered `UNSUPPORTED_PLATFORM` below glibc 2.34. The Go module needs glibc 2.34, and the Rust crate is documented for it. The npm package needs glibc 2.34.

The local SDK does not run on Intel Macs, and on Linux below glibc 2.34 only the Python package from 1.40.4 is supported, down to glibc 2.28. Use the [cloud target](/docs/sdk/with-cloud) from the other hosts.

`Machine.localAvailability()` (`smol.local_availability()` in Python, `smol.CheckLocal()` in Go) says whether this host can run local machines without booting one, and returns the error code a failing `create()` would give.

Check Linux KVM access with:

```bash
ls -la /dev/kvm
```

If your user lacks access, add it to the `kvm` group and start a new login session:

```bash
sudo usermod -aG kvm "$USER"
```

## No separate engine install

The npm package and Python wheel include the local runtime libraries, boot helper, and guest root filesystem. You do not need to:

- Install the `smolvm` CLI
- Run `smolvm serve`
- Start a background daemon

`Machine.create()` boots the embedded engine in process.

## Select local explicitly

```typescript
import { Machine } from "smolmachines";

const machine = await Machine.create(
  { resources: { cpus: 2, memoryMb: 1024, network: true } },
  { target: "local" },
);
```

```python
from smol import ConnectOptions, Machine, MachineConfig, ResourceSpec

machine = Machine.create(
    MachineConfig(resources=ResourceSpec(cpus=2, memory_mb=1024, network=True)),
    ConnectOptions(target="local"),
)
```

## Run an OCI image

Use `run(image, command)` to pull an OCI image and run a command in it:

```typescript
const result = await machine.run(
  "node:22-alpine",
  ["node", "-e", "console.log(process.version)"],
);
result.assertSuccess();
```

```python
result = machine.run(
    "python:3.12-alpine",
    ["python", "-c", "import sys; print(sys.version)"],
)
result.assert_success()
```

`run(image, command)` pulls the image inside the guest, so it needs `resources.network`. A machine created with an `image` in its config does not, at any `storage_gb`, because that image is fetched before the guest boots. Enable networking as well when the guest workload needs DNS or outbound network access; guest networking is off by default.

## Mount a host directory

Local machines can bind an absolute host path into the guest. Mounts are writable by default.

```typescript
const machine = await Machine.create(
  {
    mounts: [
      {
        source: "/absolute/path/to/project",
        target: "/workspace",
        readOnly: true,
      },
    ],
  },
  { target: "local" },
);
```

```python
from smol import MachineConfig, MountSpec

config = MachineConfig(
    mounts=[
        MountSpec(
            source="/absolute/path/to/project",
            target="/workspace",
            read_only=True,
        )
    ]
)
```

Only mount paths the workload needs. Code in the machine can read or modify every writable path you expose.

::: tip `/workspace` and host mounts
Every image-based machine exposes `/workspace` backed by the machine's storage
disk, which persists across exec sessions and stop/start. Mounting a host
directory at `/workspace` takes priority: your host directory is used instead of
the storage-disk workspace. Any other mount target leaves `/workspace` intact.
:::

Files written through a writable mount are created on the host with the ownership produced by the guest process, which may be root. Prefer a dedicated directory and a read-only mount when the workload does not need to modify it.

## Local-only methods

These methods apply to the local target:

- `run()` pulls an image and executes a command in it
- `pullImage()` / `pull_image()` caches an OCI image
- `listImages()` / `list_images()` lists cached images

The public `url()` workflow requires the cloud control plane. For a local service, publish a host-to-guest port with `PortSpec` and connect to the host port directly; `endpoint()` returns that `127.0.0.1` address for you.

See [Machine API](/docs/sdk/machine-api) for configuration and lifecycle methods.
