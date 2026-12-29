---
title: Use SDK on Cloud
---

# Use SDK on Cloud

The cloud target uses the same `Machine` API as local and sends operations to smol cloud. It does not start a local microVM, so the host does not need KVM, Hypervisor.framework, or a separate hypervisor installation.

## Create an account and API key

Create an account in the [smol cloud console](/console), add a card in [billing](/console/billing), then create a durable API key. Cloud API keys begin with `smk_`.

Set the key in the canonical SDK environment variable:

```bash
export SMOL_CLOUD_TOKEN="smk_..."
```

The SDK reads:

- `SMOL_CLOUD_TOKEN` for authentication
- `SMOL_CLOUD_URL` to override the API base URL

The default API base URL is `https://api.smolmachines.com`. Most applications should not override it.

The SDK can also reuse an authenticated `smol` CLI session. Use a durable API key for CI and unattended workloads.

## Create a cloud machine

A cloud machine requires an OCI image.

::: code-group

```ts [TypeScript]
import { Machine } from "smolmachines";

const machine = await Machine.create(
  {
    image: "python:3.12-alpine",
    resources: {
      cpus: 2,
      memoryMb: 1024,
      network: true,
    },
  },
  { target: "cloud" },
);

try {
  const result = await machine.exec([
    "python",
    "-c",
    "print('ready for work')",
  ]);
  result.assertSuccess();
  console.log(result.stdout);
} finally {
  await machine.delete();
}
```

```python [Python]
from smol import ConnectOptions, Machine, MachineConfig, ResourceSpec

machine = Machine.create(
    MachineConfig(
        image="python:3.12-alpine",
        resources=ResourceSpec(
            cpus=2,
            memory_mb=1024,
            network=True,
        ),
    ),
    ConnectOptions(target="cloud"),
)

try:
    result = machine.exec(["python", "-c", "print('ready for work')"])
    result.assert_success()
    print(result.stdout)
finally:
    machine.delete()
```

:::

You may pass credentials directly instead of using environment variables:

```ts
const connection = {
  target: "cloud" as const,
  apiKey: "smk_...",
  baseUrl: "https://api.smolmachines.com",
};
```

```python
connection = ConnectOptions(
    target="cloud",
    api_key="smk_...",
    base_url="https://api.smolmachines.com",
)
```

Avoid hard-coding keys in source control.

## State and readiness

`Machine.create()` waits until the cloud machine is ready before returning. A state of `"started"` only means the VM process launched. It does not mean the guest agent or a published service is ready.

`Machine.connect()` attaches without waiting, and it does not start a stopped machine. Call the readiness method before sending work to a running machine:

```ts
const machine = await Machine.connect("mach-...", { target: "cloud" });
await machine.waitUntilReady();
```

```python
machine = Machine.connect("mach-...", ConnectOptions(target="cloud"))
machine.wait_until_ready()
```

A machine created through the REST API (`POST /v1/machines`) or the console is stopped until something starts it, and waiting on a stopped machine fails at once rather than waiting for it. Call `start()` instead, which boots the machine and waits for readiness:

```ts
const machine = await Machine.connect("mach-...", { target: "cloud" });
await machine.start();
```

```python
machine = Machine.connect("mach-...", ConnectOptions(target="cloud"))
machine.start()
```

Use `ready()` for the current readiness signal and `readyAt()` / `ready_at()` for the first ready timestamp.

## Reach a service in the machine

Declare a port when creating the machine. The cloud control plane allocates the external host port.

```ts
const machine = await Machine.create(
  {
    image: "node:22-alpine",
    ports: [{ host: 8080, guest: 8080 }],
  },
  { target: "cloud" },
);

const response = await machine.fetch(8080, "/healthz");
console.log(await response.text());
```

```python
from smol import PortSpec

config = MachineConfig(
    image="python:3.12-alpine",
    ports=[PortSpec(host=8080, guest=8080)],
)
machine = Machine.create(config, ConnectOptions(target="cloud"))
body = machine.request(8080, "/healthz")
```

`endpoint()` returns an authenticated HTTP URL, WebSocket URL, and request headers for clients that need direct control. `url()` returns the public ingress URL for the first published port when one is available.

To publish a port on a machine that already runs, call `publish()`; the machine serves it at once, without a restart, and the node picks the host port. `ports()` lists what is published and `unpublish()` removes one:

```ts
await machine.publish({ guest: 3000 });
console.log(await machine.ports());
```

```python
machine.publish(3000)
print(machine.ports())
```

In Go the same calls are `m.Publish(ctx, smol.PublishOptions{Guest: 3000})`, `m.Ports` and `m.Unpublish`. `setNetworkPolicy()` (`set_network_policy()` in Python, `m.SetNetworkPolicy` in Go) changes a cloud machine's network policy through `PUT /v1/machines/{id}/network`; [Change a machine after create](/docs/cloud/lifecycle-storage-networking#change-a-machine-after-create) lists it with every other setting that changes after create.

## Cloud-specific configuration

Cloud `MachineConfig` fields are in [Machine API](/docs/sdk/machine-api#machineconfig).

Restricted egress belongs under `resources`, not at the top level:

```ts
const config = {
  image: "python:3.12-alpine",
  resources: {
    allowHosts: ["api.example.com"],
    allowCidrs: ["10.0.0.0/8"],
  },
};
```

```python
config = MachineConfig(
    image="python:3.12-alpine",
    resources=ResourceSpec(
        allow_hosts=["api.example.com"],
        allow_cidrs=["10.0.0.0/8"],
    ),
)
```

`MountSpec` maps host directories into local machines. A cloud machine has no host to map from: it keeps its data on its own disk, or on a shared [filesystem](/docs/sdk/machine-api#filesystemmount) passed in `filesystems`.

`run()`, `pullImage()` / `pull_image()`, and `listImages()` / `list_images()` are local-only. Create a cloud machine from an image and use `exec()` instead.

For concurrent Python applications, use `AsyncMachine`. The default `Machine` API remains synchronous.

## Bundle the TypeScript SDK

The `smolmachines` package is CommonJS. When esbuild bundles it into an ES module, the build passes and the bundle then fails with `Dynamic require of "node:crypto" is not supported`. Leave the package out of the bundle with `--external:smolmachines` when it is installed where the code runs. For a single file that uses smol cloud only, define `require` in a banner:

```bash
esbuild app.ts --bundle --platform=node --format=esm --outfile=app.mjs \
  --banner:js="import { createRequire } from 'node:module'; const require = createRequire(import.meta.url);"
```

Output with `--format=cjs` needs neither, but esbuild refuses a top-level `await` in it.

The banner does not work for local machines, which fail with `__dirname is not defined`. Use `--external:smolmachines` for them, since the SDK loads the engine from the installed package.
