---
title: Isolation, Networking, and Credentials
---

# Isolation, Networking, and Credentials

Each machine has its own Linux kernel and a hardware-virtualized boundary. The boundary limits direct access to the host, while configured mounts, sockets, ports, network routes, and credentials grant capabilities across it.

## Host isolation

A guest can access only the host resources made available to it. Review every host directory mount and forwarded socket before running untrusted code. A mounted directory exposes its contents with provided permissions. Host system paths such as `/etc` are refused as mount sources; `--allow-system-mounts` permits read-only `/etc` and `/var/log` below `/host`, and must not be used for untrusted workloads.

The VM boundary does not make a host resource safe once you share it. Treat access to a Docker socket, SSH agent, source directory, or other host service as a security decision.

## Confining the VMM on Linux

The guest kernel boundary protects the host from the workload. A second boundary protects the host from the process that runs the machine, in case a guest ever escapes into it. On Linux the VMM process can be confined two ways, both applied before it loads the hypervisor library and enters the guest run loop:

- `SMOLVM_SECCOMP` restricts it to a syscall allow list. `enforce` kills the process on a disallowed syscall, `audit` logs without killing, and `off` disables it. Enforce fails closed: a filter that cannot be installed stops the boot rather than running unconfined. Available on Linux on x86_64 and arm64.
- `SMOLVM_LANDLOCK` restricts its view of the filesystem to that machine's own rootfs, disks, and devices, denying the rest of the host. `enforce` or `off`. Linux only.

Which default applies depends on how the machine is started:

| Started by | Default |
|---|---|
| The SDK (`smolmachines` for Node or Python) | Both enforce, on Linux |
| `smolvm serve` | Both enforce, changeable with `--seccomp` and `--landlock` |
| `smolvm machine` commands, or the boot helper invoked directly | Off unless set |

An explicitly set variable always wins, so `SMOLVM_SECCOMP=off` remains the escape hatch for a workload the allow list does not cover. On macOS both are ignored, so setting them there changes nothing.

## Networking

Local guest networking is off by default, and a machine usually does not need it for its image. `machine create` fetches a registry image on the host. An ephemeral run starts from a shared seed, or from a copy the host fetches when no seed serves it, as the [CLI reference](/docs/local/machine-lifecycle-cli-reference) describes.

Enable guest networking only when the workload itself must resolve DNS, call an external service, or accept published traffic.

A networked machine resolves names through the host's own resolver, so a VPN or corporate network that only answers DNS from its own resolver needs no extra configuration. From v1.40.11 the machine reads the host's resolvers again as they change, so names keep resolving on a laptop that moves to another network. Two flags change this:

- `--dns <IP>` points the guest at another resolver.
- `--dns-option` adds resolver options such as `timeout:1`.

A **cloud machine** created without a `network` block gets open outbound access by default. Set `network` explicitly when egress policy matters, and change it later with `PUT /v1/machines/{id}/network`, as [Change a machine after create](/docs/cloud/lifecycle-storage-networking#change-a-machine-after-create) describes.

Egress can be restricted with hostname and CIDR allow lists. A platform policy also blocks selected sensitive address ranges. Three flags control ranges directly, each with a [Smolfile](/docs/introduction/concepts/smolfile) key under `[network]`:

| Flag | Smolfile | Effect |
|---|---|---|
| `--block-private` | `block_private` | Keeps the public internet open and closes everything private |
| `--allow-private CIDR` | `allow_private` | Reopens one private range under `--block-private`, such as an internal registry |
| `--deny-cidr CIDR` | `deny_cidrs` | Refuses a range outright, and implies `--net` |

`--block-private` blocks the LAN, internal and link-local ranges, cloud metadata, carrier-grade NAT and the host's loopback. From smolvm v1.38.2 it also blocks every address the host itself holds, such as a public IPv6 or a VPN address. Cloud metadata stays blocked whatever `--allow-private` names.

A deny is checked before any allow, so it wins over every allow list.

An allow list of hostnames is enforced by address, so another site served from an allowed host's address, as on a shared CDN, is reachable too. From smolvm v1.45.0 `--enforce-sni` on `machine run` and `machine create` (Smolfile `enforce_sni` under `[network]`) also requires each connection to name an allowed host, in the TLS server name or the HTTP `Host` header:

```bash
smolvm machine run --allow-host example.com --enforce-sni --image alpine -- wget -qO- https://example.com
```

It needs `--allow-host` or `--allow-host-pattern`, and it refuses what names no host: SSH, database protocols and HTTP `CONNECT`, to an `--allow-cidr` range too. UDP to an allowed address is dropped unless `--allow-udp` admits it, so HTTP/3 falls back to TCP.

The check has two limits:

- It does not look inside TLS, so a request whose server name is allowed can still carry another `Host` header.
- On a plain HTTP connection it checks only the first request.

On a named machine, `machine egress-events` lists each refusal, with the server name when the connection gave one. The flag is local only: smol cloud, the `smol` CLI and the SDKs do not have it.

Whether a local machine can reach the services on your own computer's loopback (`127.0.0.1`, such as a local database or a dev server) depends on its network backend and how it was started:

| Machine | Reaches the host's loopback |
|---|---|
| On `virtio-net`, no allow list, not started by `smolvm serve` | **Yes, by default**, through `host.smolvm.internal` or `host.docker.internal`, as a container under Docker does |
| On `virtio-net`, with an allow list | Only when the list names both a loopback CIDR and the gateway, `100.96.0.1` by default |
| Plain `--net`, on the default `tsi` backend | No, unless `machine run` is given `--allow-host-loopback`; it then dials `127.0.0.1` directly |
| Started by `smolvm serve` | No, unless `SMOLVM_EGRESS_FLOOR` lowers the floor `serve` sets, as [Local API](/docs/local/local-api-smolvm-serve) describes |
| On a cloud worker | Never |

A machine with `--net` that publishes a port, and any machine that binds a credential, run on `virtio-net` (see [What moves a machine to virtio-net](/docs/local/machine-lifecycle-cli-reference#what-moves-a-machine-to-virtio-net)).

To keep a machine from reaching the host's loopback, pass `--deny-cidr 127.0.0.0/8` or `--block-private`, or set `SMOLVM_ALLOW_HOST_LOOPBACK=0` in the environment that starts the machine. `machine update` takes neither flag, so for a machine that already exists, set the variable on each `machine start`.

Cloud metadata stays blocked in each of these cases unless `SMOLVM_EGRESS_FLOOR=off` lifts the floor.

Behind a corporate proxy or a TLS-inspecting firewall, two flags carry the host's setup into a machine:

- `--use-host-proxy` passes the host's `HTTPS_PROXY`, `HTTP_PROXY`, `ALL_PROXY` and `NO_PROXY`, or on macOS the system proxy, into the workload. A proxy on the host's loopback is rewritten to an address the guest can reach, and the run is refused when nothing answers there.
- `--trust-host-certs` mounts the certificates the host trusts at `/etc/smolvm-host-trust/ca-bundle.pem`, read-only, for image pulls and the workload. It points `SSL_CERT_FILE`, `NODE_EXTRA_CA_CERTS`, `REQUESTS_CA_BUNDLE` and similar variables at that file. Set `SMOLVM_HOST_CA_BUNDLE` to a PEM file when the host's trust store is not the system default.

From smolvm v1.38.0, `--extra-ca-roots FILE` trusts the CA certificates in a PEM file for one machine, rather than the host's whole store. `machine run`, `machine create` and, while stopped, `machine update` take it. The file is read when the command runs and stored in the machine, and a file holding a private key is refused.

`machine update` replaces the machine's roots with the files it names, so name every CA to keep. It also takes `--remove-extra-ca-roots`.

At each boot the certificates are appended to `/run/smolvm/ca-bundle.pem`. `SSL_CERT_FILE`, `NODE_EXTRA_CA_CERTS`, `REQUESTS_CA_BUNDLE`, `PIP_CERT` and similar variables name that file, and a machine's credential interceptor trusts the certificates for the hosts it forwards to. A machine with neither extra roots nor credentials gets none of those variables and no certificates at that path. With `--credential`, `--trust-host-certs` makes the host's certificates the machine's extra roots.

Extra roots are **not carried in a `.smolmachine` or a checkpoint**. A machine created from one has none of its own, so name them again with `--extra-ca-roots`. A restored checkpoint keeps the guest bundle it was saved with only until its next start, and a checkpoint of a machine with roots needs smolvm 1.38.0 or later to start.

The image pull inside the machine uses `--proxy` and `--no-proxy`, or else the host's `HTTPS_PROXY`, `HTTP_PROXY`, `ALL_PROXY` and `NO_PROXY`. A proxy on the host's loopback is rewritten to the host's outbound address, so it must listen beyond loopback; when it does not, the pull is refused up front with what to change.

Published ports and outbound access are separate choices. Grant only the routes and ports a workload needs.

A workload that builds its own network interface, such as a VPN client running
in kernel mode, needs the guest's tunnel device. An image workload gets
`/dev/net/tun` inside its container by default, because the microVM is the
isolation boundary and the workload runs VM-grade. Adding `--unprivileged` moves
the workload to a reduced device view that does not include it, so a tunnel
client and `--unprivileged` are mutually exclusive.

To put a machine on your private network, see [Use Tailscale in a smol machine](/docs/guides/tailscale).

## Secrets and SSH keys

Secret injection resolves a host environment variable, file, keychain item, or command and places the value inside the guest. `--secret-keychain GUEST_VAR=SERVICE[/ACCOUNT]` reads a macOS Keychain generic password, or a Linux Secret Service item, at each launch and never stores it. The value is plaintext from the guest's perspective. Code running in the machine can read it.

From v1.47.0 `--secret-command GUEST_VAR=COMMAND` takes the value from what a host command prints, such as a password manager's CLI. It works on `machine run`, `create`, `exec` and `branch`:

```bash
smolvm machine run --net --image alpine \
  --secret-command API_KEY='op read op://dev/api/key' -- sh -c 'test -n "$API_KEY"'
```

The command runs in the host's shell, `sh` or `cmd` on Windows, at each launch and each `machine exec`, for at most 60 seconds. The value is its output without trailing newlines. If the command fails, prints nothing or runs too long, the workload does not start.

Give a program on `PATH` or an absolute path. The command is saved with the machine and its output never is, so do not write a secret in the command itself. A Smolfile and the local HTTP API cannot name a command.

SSH-agent forwarding follows a different model. Private keys remain in the host agent, and the guest receives access to an agent socket. The guest can request signatures for as long as that socket is available, so forwarding still grants the ability to use the corresponding key.

## Credential substitution

A credential binding gives a workload the ability to *use* a secret at named hosts without ever holding it. The guest receives an opaque placeholder in the environment variable it expects; the host replaces the placeholder with the real value only on HTTPS requests to the binding's allowed hosts, and only inside a request header unless the binding also allows a form body.

This section shows the local CLI. On smol cloud a credential is stored once with `PUT /v1/credentials/{name}` and bound by name at create, as [Credentials the machine never holds](/docs/cloud/lifecycle-storage-networking#credentials-the-machine-never-holds) describes.

```bash
NOTION_API_KEY=secret_... smolvm machine create --name notes --image alpine:3.20 \
  --credential notion=NOTION_API_KEY@api.notion.com
smolvm machine start --name notes
smolvm machine exec --name notes -- sh -c \
  'echo "$NOTION_API_KEY"; curl -s -H "Authorization: Bearer $NOTION_API_KEY" https://api.notion.com/v1/users/me'
```

The first line of output is `SMOL_PLACEHOLDER_NOTION_...`, which is all the guest can read or exfiltrate. Notion receives the real key. What happens to a placeholder depends on the host it is sent to and where it appears. Every row after the first is about a request to a host the binding names:

| Placeholder | Result |
|---|---|
| Sent to any other host | Travels as a literal string |
| In a URL or query string | Refused with a `403` |
| In a form body | Refused with a `403`, unless the binding opts in to form bodies, below |
| In any other body, such as JSON | Forwarded as written, from v1.40.1 |
| Text that only begins like one, such as a masked `SMOL_PLACEHOLDER_GITHUB_****` or a truncated copy | Forwarded as written in the URL, a header or a form body as well, from v1.40.5 |
| Made up, in the full shape: `SMOL_PLACEHOLDER_`, an uppercase tag, `_` and 32 uppercase hex digits | Refused with a `403` in the query, a header or a form body |

A request carries at most one placeholder. Placeholder text in a body that is not a form, such as JSON, is the workload's data and does not count toward that rule, so an agent whose conversation history quotes a placeholder keeps working.

Earlier releases were stricter. Before v1.40.1, placeholder text in such a body was refused with a `403`, or a `415` when the binding has `:body`. In v1.40.4 and earlier, text that only begins like a placeholder was refused with a `403` in the URL, a header or a form body.

The value is read on the host for every request. It comes from a `[secrets]` reference of the same variable name or, failing that, from the host environment variable of that name as `machine start` saw it.

How to rotate a value depends on its source:

- **A file reference** is read fresh, so rotating the file needs no restart.
- **A `--secret-command`** of that name runs once per start instead, and `machine credentials refresh` runs it again.
- **A value from the environment** is rotated without a restart from v1.35.4. `smolvm machine credentials refresh --name notes` reads each binding's variable again from the shell that runs it, and the running machine uses the new values from its next request.
- **A machine created through `smolvm serve`** takes its values from `PUT /api/v1/machines/:name/credential-values`, and from v1.34.0 a running machine uses new ones at once. The CLI refuses to start or branch such a machine, because it holds no values to add, and `machine credentials refresh` refuses it with the route's path.

From v1.36.0 `smolvm machine credentials add` and `remove` change the bindings themselves on a running machine, as the [CLI reference](/docs/local/machine-lifecycle-cli-reference#change-a-running-machine) describes.

Each binding lists exact hosts or a wildcard such as `*.example.com`. The wildcard matches every subdomain but not `example.com` itself, and needs a parent of at least two labels. When the machine also has `allow_hosts`, every credential host must fall under it, a wildcard by its whole subtree, so widening the network never widens a credential.

An OAuth refresh grant carries its token in the body. End the binding with `:body` and the placeholder is also substituted in an `application/x-www-form-urlencoded` body to the bound hosts. Under `:body`, the placeholder sent to its host in any other kind of body, with none in a header, answers `415`.

Branched machines inherit placeholders and keep working. Each branch is resolved under its own name, so one branch can be cut off without touching the others.

Every response from a credential host is scrubbed of the values its bindings carry, so a host that echoes a request back hands the guest the placeholder, not the value. To keep that check complete, requests to those hosts go out with `Accept-Encoding: identity` and without `Range`; a response compressed anyway with gzip or deflate is decoded for the check, and any other encoding is refused.

Clients that honor `SSL_CERT_FILE`, `CURL_CA_BUNDLE`, `REQUESTS_CA_BUNDLE`, `GIT_SSL_CAINFO`, `NODE_EXTRA_CA_CERTS` or `DENO_CERT` work unmodified. The guest is given a bundle of the image's own roots plus a per-machine CA at `/run/smolvm/ca-bundle.pem`.

Chrome and Chromium read none of those variables. From v1.37.0, in a machine with an image, they trust the machine's CA through a managed `CACertificates` policy written to `/etc/chromium/policies/managed` and `/etc/opt/chrome/policies/managed`. A host bound while the machine runs is trusted from the browser's next launch. A machine without an image gets the bundle but not the policy.

Substitution covers HTTPS on port 443, and a credential selects the `virtio-net` backend on its own.

To keep the key in a secrets manager, see [Use Infisical with smol machines](/docs/guides/infisical).

## Practical boundary

A guest breaking out to the host is the rare case. It takes a bug in device emulation, and a machine here has its own
kernel behind a small virtio device surface rather than an emulated PC.

What usually exposes a host is something you shared with the machine:

- **A host mount** is the guest's write access to that directory.
- **A published port** listens on the host's loopback unless [the port names another address](/docs/local/machine-lifecycle-cli-reference#publish-a-port-or-a-range-of-ports) or the host sets `SMOLVM_PUBLISH_ADDR`. With either, it is reachable from wherever that address is.
- **An allow list** one entry wider than you meant is egress you did not intend.
- **The code** running inside the machine is code you chose to run.

Every one of those is off by default, so a machine has only the exposure you gave it.

One reach is on by default: a local machine on `virtio-net` with no allow list reaches the services on the host's loopback, as [Networking](#networking) describes.

For an untrusted workload:

- Keep networking disabled unless it is required
- Restrict egress to necessary hosts or networks
- Close the host's loopback with `--deny-cidr 127.0.0.0/8` or `--block-private` on a `virtio-net` machine
- Avoid mounting sensitive host paths
- Inject only credentials the workload may read
- Forward an SSH agent only when the workload may request signatures
