---
title: Cloud Quick Start
---

# Cloud Quick Start

Create a persistent cloud machine, start it, run a command, and clean it up through the REST API.

## 1. Create an account and API key

Sign in at [smolmachines.com/console](/console), add a card in [billing](/console/billing), then open [API Keys](/console/keys) and create a key. Copy it when it is shown.

An account you sign up for yourself needs a card on file before it creates or runs anything, an API key included, unless it has already made a payment. Until then those requests return `402`.

Sign-up credit is given once, to an account whose email address is verified: $5 as soon as you add a card, which is enough to start running machines, and the rest with your first payment. A prepaid card, a card saved through Link, or one already on another account brings no credit at first: add credit in [billing](/console/billing) to run machines. Until that first payment an account on the free plan can run one machine of up to 2 vCPU and 5 GB and send 2 GB of outbound data a month, and its machines stop 3 hours after you last use them, even with a job still running, as [Automatic cleanup](/docs/cloud/lifecycle-storage-networking#automatic-cleanup) describes; the payment lifts the first two to your plan's limits and ends the third. A card on file does not: only a payment does. A card already on another account keeps the sign-up credit held. See [pricing](/pricing) for current limits and rates.

Export the key. The SDKs and `curl` examples read these two variables:

```bash
export SMOL_CLOUD_TOKEN="smk_your_key_here"
export SMOL_CLOUD_URL="https://api.smolmachines.com"
```

The `smol` CLI reads `SMOL_CLOUD_TOKEN` only when it has no key saved, so a key saved by `smol auth login` wins over it, and it takes its endpoint from its own configuration, not from `SMOL_CLOUD_URL`. In CI, either set `SMOL_CLOUD_TOKEN` on a runner with no saved login, or save the key with `smol auth login --token-stdin`.

Send the key as a bearer token. Do not put it in source control or client-side application code.

## 2. Create and start a machine

This request creates an Alpine machine with one vCPU, 256 MB of memory, and open outbound networking:

```bash
curl --fail-with-body -X POST "$SMOL_CLOUD_URL/v1/machines" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "quick-start",
    "source": {"type": "image", "reference": "alpine"},
    "resources": {"cpus": 1, "memoryMb": 256},
    "network": {"mode": "open"}
  }'
```

The response includes the machine `id`. Save it:

```bash
export MACHINE_ID="mach-replace-with-your-id"
```

A newly created machine is stopped (`state: "stopped"`, `ready: false`) and stays stopped until something starts it. Polling `GET /v1/machines/{id}` does not start it, so start it now:

```bash
curl --fail-with-body -X POST \
  "$SMOL_CLOUD_URL/v1/machines/$MACHINE_ID/start" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN"
```

The start request returns once the machine has booted, normally within a few seconds. An exec request also starts a stopped machine, so you can skip this call when the next thing you send is an exec. The SDKs' `Machine.create` does both steps for you: it creates the machine, starts it, and returns once it is ready.

## 3. Execute a command

```bash
curl --fail-with-body -X POST \
  "$SMOL_CLOUD_URL/v1/machines/$MACHINE_ID/exec" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"command":["sh","-lc","echo hello from smol cloud"]}'
```

The response contains `stdout`, `stderr`, `exitCode`, `durationMs`, and `machineId`.

## 4. Install software or run a script

With open networking, packages installed in the machine persist across later exec calls:

```bash
curl --fail-with-body -X POST \
  "$SMOL_CLOUD_URL/v1/machines/$MACHINE_ID/exec" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"command":"apk add --no-cache python3"}'
```

Upload a local script, then execute it:

```bash
curl --fail-with-body -X PUT \
  "$SMOL_CLOUD_URL/v1/machines/$MACHINE_ID/files/workspace/app.py" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  --data-binary @app.py

curl --fail-with-body -X POST \
  "$SMOL_CLOUD_URL/v1/machines/$MACHINE_ID/exec" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"command":["python3","/workspace/app.py"]}'
```

Pass JSON, source code, or another small payload through standard input with the `stdin` field in an exec request.

## 5. Wait for readiness when needed

`state: "started"` means the VM process has launched. It does not guarantee that the guest agent or an application listening on a published port is ready.

Once the machine is started, poll it until `ready` is `true` before connecting to an application. A machine that nothing has started never becomes ready, so this loop only makes sense after step 2's start or an exec:

```bash
ready=false
for _ in $(seq 1 60); do
  record=$(curl --fail --silent \
    "$SMOL_CLOUD_URL/v1/machines/$MACHINE_ID" \
    -H "Authorization: Bearer $SMOL_CLOUD_TOKEN") || {
      sleep 1
      continue
    }

  if jq -e '.ready == true' >/dev/null <<<"$record"; then
    ready=true
    break
  fi

  if jq -e '(has("ready") | not) and .state == "started"' \
    >/dev/null <<<"$record" &&
    curl --fail --silent -X POST \
      "$SMOL_CLOUD_URL/v1/machines/$MACHINE_ID/exec" \
      -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
      -H "Content-Type: application/json" \
      -d '{"command":["true"]}' >/dev/null; then
    ready=true
    break
  fi

  sleep 1
done

[ "$ready" = true ] || {
  echo "machine did not become ready within 60 seconds" >&2
  exit 1
}
```

For older records without `ready`, the loop waits for `started` and runs a lightweight command to verify the guest agent. Poll the application endpoint separately before sending traffic to a service.

## 6. Stop or delete the machine

Stop the machine when you want to keep its filesystem for later:

```bash
curl --fail-with-body -X POST \
  "$SMOL_CLOUD_URL/v1/machines/$MACHINE_ID/stop" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN"
```

Start it again:

```bash
curl --fail-with-body -X POST \
  "$SMOL_CLOUD_URL/v1/machines/$MACHINE_ID/start" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN"
```

Delete it when you no longer need the machine or its stored data:

```bash
curl --fail-with-body -X DELETE \
  "$SMOL_CLOUD_URL/v1/machines/$MACHINE_ID" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN"
```

See [Cloud Lifecycle, Storage, and Networking](/docs/cloud/lifecycle-storage-networking) before using ingress or restricted egress, and [Cloud Examples](/docs/cloud/examples) for worked examples.

The [cloud-auth](/docs/guides/skills/cloud-auth) and [cloud-machine](/docs/guides/skills/cloud-machine) skill packets are these steps as procedures, with a preflight before the first call and a cleanup that takes the settled bill from the delete.
