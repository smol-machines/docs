---
title: Agent Sandboxes and CI
---

# Agent Sandboxes and CI

Give each agent task or CI job its own microVM. Choose the lifecycle based on what must survive after the command finishes.

For a complete example with no existing project, follow the
[agent quickstart](/docs/guides/agent-quickstart): it prepares a machine,
checks four branches for isolation, saves a checkpoint, restores it, and cleans up.

## Choose a lifecycle

| Mode | Behavior | Use it for |
|---|---|---|
| Ephemeral run | Creates a machine, runs one command, then deletes it | Untrusted scripts, CI jobs, one agent turn |
| Persistent machine | Keeps disk state across stop and start | Development agents and jobs that need later inspection |
| Pack | Prebuilds dependencies into a portable `.smolmachine` artifact | Repeated jobs on compatible hosts |
| Branch | Clones a running source machine with copy-on-write RAM and disk | Many short workers from one warm state |

The [throwaway-machine](/docs/guides/skills/throwaway-machine) and [dev-env](/docs/guides/skills/dev-env) skill packets are the first two rows as procedures, with the preflight, verification and cleanup steps each one needs.

## Run an ephemeral job

Network access is off unless enabled, and a registry image usually does not need
it: a separate builder machine pulls the image into a shared seed and the job's
machine starts from that, so a job with no egress of its own runs on an
unnetworked machine. A CI host that runs the same image repeatedly reuses the seed;
where seeding is off, add `--oci-cache` so later runs start from the host copy
instead of pulling again:

```bash
smolvm machine run --net --image alpine:3.20 -- \
  sh -c "uname -a && echo isolated"
```

For an existing Node project with a `test` script and dependencies already
available to the guest, mount the source tree read-only and give generated
output a separate writable directory (tests must not write into the source tree):

```bash
mkdir -p artifacts

smolvm machine run --net --image node:22-alpine \
  --volume "$PWD:/workspace:ro" \
  --volume "$PWD/artifacts:/artifacts" -- \
  sh -c "cd /workspace && npm test > /artifacts/test.log"
```

A mount deliberately exposes a host directory to guest code. Do not mount the repository writable unless the job must edit it.

## Restrict egress

Enable only the destinations the job needs. This standalone example checks
the npm registry; it does not assume a project or lockfile exists in the image:

```bash
smolvm machine run --net --oci-cache \
  --allow-host registry.npmjs.org \
  --image node:22-alpine -- \
  npm ping --registry=https://registry.npmjs.org
```

Hostname and CIDR allow lists reduce the network authority of compromised dependencies or prompt-injected agents. `--deny-cidr` refuses a range even when an allow covers it; hostnames have no deny list, so if a job needs broad internet access, apply host or fleet network controls as well.

## Use a persistent machine for debugging

```bash
smolvm machine create --name failed-job --net --image ubuntu:24.04
smolvm machine start --name failed-job
smolvm machine exec --name failed-job -- sh -c 'echo "test failed" > /root/test.log; exit 1'
```

If the job fails, inspect it before cleanup:

```bash
smolvm machine status --name failed-job
smolvm machine shell --name failed-job
smolvm machine stop --name failed-job
smolvm machine delete --name failed-job --force
```

Stopping preserves disk state but loses RAM. To retain RAM and process state,
use `machine checkpoint` while it is still running; capture eligibility depends
on the host and attachments. See the [checkpoint reference](/docs/introduction/concepts/forks-and-snapshots).

## Prebuild repeated environments

To prebuild dependencies, create a machine from a [Smolfile](/docs/introduction/concepts/smolfile), start it once so its `init` commands run, stop it, then pack it:

```bash
smolvm machine create --name ci-source -s Smolfile
smolvm machine start --name ci-source
smolvm machine stop --name ci-source
smolvm pack create --from-vm ci-source -o ci-worker
```

Run a job with `./ci-worker run -- <command>`. A pack made with `pack create -s Smolfile` takes the image, resources, environment and entrypoint, but does not run the Smolfile's `init` commands.

Packs avoid repeating image pulls and setup. They are cold artifacts and require a compatible host architecture.

For repeated jobs, prepare and start a persistent source machine as branchable:

```bash
smolvm machine create --name agent-source --net --image alpine
smolvm machine start --name agent-source --branchable
smolvm machine exec --name agent-source -- apk add git
smolvm machine branch --from agent-source --name agent-1
smolvm machine branch --from agent-source --name agent-2
smolvm machine exec --name agent-1 -- git --version
smolvm machine exec --name agent-2 -- git --version
smolvm machine delete --name agent-1 --force
smolvm machine delete --name agent-2 --force
smolvm machine delete --name agent-source --force
```

Each branch gets copy-on-write RAM and disk; the source continues after a brief
capture pause. Branches remain on the source's host and architecture. Delete
every worker when its task ends.

## Handle secrets

Secret injection places plaintext in the guest:

```bash
export API_TOKEN

smolvm machine run --net --secret-env AGENT_TOKEN=API_TOKEN \
  --image alpine:3.20 -- sh -c 'test -n "$AGENT_TOKEN" && echo "token available"'
```

From smolvm v1.47.0 `--secret-command AGENT_TOKEN='COMMAND'` takes the value from a host command instead, such as a password manager's CLI.

Guest code can read `AGENT_TOKEN`. Use injection only when the whole guest workload is trusted with the value.

SSH-agent forwarding keeps private key material on the host, but the guest can list the agent's keys and request signatures while the socket is connected:

```bash
smolvm machine run --ssh-agent --net --image alpine:3.20 -- \
  sh -c "apk add -q openssh-client && ssh-add -l"
```

From v1.37.4 the guest cannot add, remove or lock the agent's keys.

For an HTTPS credential the workload must use but never hold, `--credential NAME=ENV_VAR@HOST`
binds one: the guest gets a placeholder in `ENV_VAR` and the host substitutes the real value only
on requests to the listed hosts, so the code in the machine never sees it. The value comes from a
`--secret-env`, `--secret-file` or `--secret-command` reference of the same name, or from that host variable, and the
flag implies `--net`. `[[network.credentials]]` is the Smolfile form. On smol cloud the SDK's
`credentials` field stores the value sealed under its name. Prefer short-lived, least-privilege
credentials and scope them to one job.

## Cleanup on every path

For a previously created `ci-job` with `/root/ci.sh` installed, preserve the
workload's exit code while still deleting the persistent machine:

```bash
set +e
smolvm machine exec --name ci-job -- sh /root/ci.sh
status=$?
set -e

smolvm machine delete --name ci-job --force
exit "$status"
```

SDK callers should delete machines in `finally` blocks or use the Python context manager. Set a [TTL](/docs/cloud/lifecycle-storage-networking#automatic-cleanup) on cloud jobs so that a process crash does not leave a machine running.

To run existing GitHub Actions jobs on smol machines, use [smol ci](/docs/cloud/ci).
