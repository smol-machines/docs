---
title: How Managed Agents Behave
---

# How Managed Agents Behave

smol cloud keeps the sessions of a [managed agent](/docs/cloud/managed-agents) running, and leaves every machine open to you. This page lists what it does by itself, how to turn each part off, and what happens when you act on a session's machine.

One rule covers the rest: **your action wins**. smol cloud never undoes something you did to a machine, and never deletes a checkpoint you took of one yourself. It reads the machine again before its next step and adapts.

## What smol cloud does by itself

Three switches on the series control it. Change any of them with one call, and the others stay as they are. Send a switch whole, its number included even when you turn it off:

```bash
curl --fail-with-body -X PATCH "$SMOL_CLOUD_URL/v1/agent-series/support" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "recovery": "manual",
    "rollout": {"mode": "gradual", "graceDays": 14},
    "idlePause": {"mode": "platform", "seconds": 1800}
  }'
```

| Switch | On, the default | Off |
|---|---|---|
| `recovery` | `auto`: a session that fails, or whose machine is lost with its host, continues from its last checkpointed turn under the same name, at most 3 times a day | `manual`: the session stays `failed` with its machine, until you recover, detach or delete it |
| `rollout` | `gradual`: a session on an old version is retired once idle, `graceDays` after the version stopped being current (7 by default, 0 to 90) | `manual`: old sessions run until you delete them |
| `idlePause` | `platform`: a machine without activity for `seconds` is paused (900 by default, 60 to 86400), and the next turn resumes it. An open terminal or desktop counts as activity | `off`: machines run until you pause them |

`recovery` and `rollout` apply at once to every session of the series. The grace counts from when each version was replaced, so a change from `manual` to `gradual`, or to fewer days, retires sessions already past it within minutes. A change of `idlePause` reaches only machines made afterwards: a session you already have keeps its timer until a rewind or a recovery gives it a new machine.

### Recovery

A recovery makes a new session from the newest turn that has a checkpoint. The new session takes the name, so your code keeps using it. The failed one stays readable as `<name>-failed-<id>` until you delete it, you delete the session that took its name, or it has not changed for 30 days.

The failed session's machine is deleted, and anything written in it after that checkpoint is gone, the failed turn's work included. View tokens follow to the new session; tokens minted with `control` do not. Set `recovery` to `manual` if you need to look inside a failed machine first.

smol cloud does not recover a session you stopped, paused or deleted the machine of, nor one whose machine you rolled back to a checkpoint other than its newest turn's. It leaves it `failed` and says why.

To recover a session yourself, branch it from the `turn` its `recover` entry in `next` names, under a new name:

```bash
curl --fail-with-body -X POST "$SMOL_CLOUD_URL/v1/agents/support-u123/branch" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"turn": 3, "name": "support-u123-b"}'
```

`recover` in the SDKs and `smol agent recover` do the same, and start the session afresh when no turn of it finished.

### Rollout

A session on an old version keeps working during the grace. After it, the session is retired at its first idle moment: no turn and no machine activity for 15 minutes, or its machine paused or stopped. Thirty days after the version stopped being current, or at the end of a longer grace, it is retired between turns, idle or not. A running turn is never cut off. A version past its grace starts no new session. A branch of one of its sessions still works, but it is retired the same way, so promote the version first to keep it.

A retired session reads `retired`. Its machine and its turns' checkpoints are deleted, and its turns stay readable until you delete it, their events for 30 days. Promoting the old version again stops its clock.

## What a session tells you

Every session read carries up to four fields. A turn refused for the session's state answers `409` with the same `reason`, `message` and `next`.

- `status`: what the session is doing
- `reason`: a fixed code for why
- `message`: the cause and the way forward, in a sentence
- `next`: the calls that work now, each with its method and path. A turn, a rewind and a branch also take a body

```json
{
  "name": "support-u123",
  "status": "ready",
  "reason": "machine_paused",
  "message": "the machine is paused; the next turn resumes it",
  "next": [
    {"action": "turn", "method": "POST", "path": "/v1/agents/support-u123/turns"},
    {"action": "resume", "method": "POST", "path": "/v1/agents/support-u123/resume"},
    {"action": "rewind", "method": "POST", "path": "/v1/agents/support-u123/rewind"},
    {"action": "branch", "method": "POST", "path": "/v1/agents/support-u123/branch"},
    {"action": "detach", "method": "POST", "path": "/v1/agents/support-u123/detach"},
    {"action": "delete", "method": "DELETE", "path": "/v1/agents/support-u123"}
  ]
}
```

`recoveryPending` is added, as `true`, while an automatic recovery is queued or running: read again rather than act. With it and `next`, a program can drive a session without knowing any of the codes below.

| Status | Meaning |
|---|---|
| `starting` | Its machine is being set up |
| `ready` | It takes a turn |
| `turning` | A turn is running |
| `cancelling`, `rewinding`, `forking`, `pausing`, `resuming`, `deleting` | Busy; read again |
| `interrupted` | smol cloud lost track of the turn. Cancel it and carry on if `next` offers that, or delete the session |
| `failed` | It takes no turn. Recover, detach or delete it |
| `retired` | Its version was replaced and its machine deleted. Start a new session |
| `detached` | Its machine is yours. Delete the record to reuse the name |

| Reason | What happened |
|---|---|
| `machine_paused`, `machine_stopped` | The next turn resumes or starts the machine. `machine.pausedBy` says `idle` or `api` |
| `machine_host_down` | The machine's host is down. The machine returns with it, or is given up as `machine_lost` after about ten minutes, which `auto` recovers unless you had stopped it. `next` offers a rewind or a branch if you cannot wait |
| `retiring` | An old version, retired after `retiresAfter` |
| `turn_unconfirmed_exit` | A turn ended and its process could not be confirmed to have stopped |
| `turn_interrupted` | The running turn stopped reporting |
| `machine_stopped_during_turn` | The machine was stopped or paused under a turn, or you had stopped it before its host was lost. Also a session left to you because you rolled its machine back |
| `machine_error` | The machine did not start, or broke. When the cause is one you can remove, such as a deleted credential, remove it, then resume the session if it reads `ready`. A `failed` one is recovered or deleted |
| `machine_deleted`, `machine_lost` | The machine is gone, or was lost with its host |
| `machine_unsettled` | A resume did not finish within 45 minutes, or a pause within 150 |
| `machine_credentials_changed` | The machine's credentials no longer cover the series' list |
| `no_checkpoint` | No completed turn has a checkpoint to go back to |
| `recovering`, `recovered` | A recovery is running, or this is the failed copy it left. `recoveredAs` names the new session |
| `recovery_exhausted`, `recovery_failed`, `recovery_lost_name` | Automatic recovery stopped: 3 times in a day, the restore failed, or another session took the name |
| `version_retired` | Its version was replaced and its grace ended |
| `detached` | You detached it. `detachedMachineId` names the machine |
| `setup_interrupted` | Its setup did not finish within 20 minutes |

## What happens when you act

A session's machine is an ordinary machine named `agent-<session>`, or `agent-<session>-g<number>` after a rewind or a recovery. You can use it through the [machine API](/docs/cloud/api-reference) with any key that reaches it.

| You | Between turns | During a turn |
|---|---|---|
| Stop the machine | The next turn starts it. Files stay, memory does not | The session fails, and smol cloud leaves it to you |
| Pause it | The next turn resumes it | The session fails, and smol cloud leaves it to you |
| Run a command or write a file | The next checkpoint includes it | Runs beside the turn, and the turn's checkpoint includes it |
| Resize it | The session keeps the new size until a rewind or recovery to a turn from before it. New sessions take the version's | The same |
| Change its network or environment variables | The session keeps the change until a rewind or recovery to a turn from before it. After one to a later turn the change still holds, though the machine reads as the version set it. To put the network back then, set a different list first and then the one you want: setting the list it already reads changes nothing | The same |
| Point a domain at it, or make its port public | Lasts until the next rewind or recovery | The same |
| Delete it | The session takes no turn. Branch from a turn to continue, or delete it | The session fails, with the same ways on |
| Roll it back to a checkpoint | The machine goes back, but the session still lists its later turns. Rewind the session instead, which takes both back | The session fails, and smol cloud leaves it to you |
| Delete a turn's checkpoint | The session can no longer go back to that turn | The same |

Deleting a version's checkpoint answers `409`: it goes with its version.

### Cancel, rewind and branch

- `POST /v1/agents/{name}/turns/{turn}/cancel` stops the running turn and the machine, as stopping the machine yourself does. The session stays `ready`. After a cancelled first turn the agent does not remember its prompt.
- `POST /v1/agents/{name}/rewind` with `{"turn": 3}` takes the session back to the end of turn 3, files and conversation together, and forgets the later turns.
- `POST /v1/agents/{name}/branch` with a `turn` and a new `name` starts a second session from that point and leaves the first alone.

### Take a session out

Detach hands you the machine and ends the session. It is one way.

```bash
curl --fail-with-body -X POST "$SMOL_CLOUD_URL/v1/agents/support-u123/detach" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN"
```

The machine keeps its disk, memory, network and credentials, is renamed `detached-<session>-<suffix>`, and loses its idle timer, so it runs until you stop it. The session's checkpoints become ordinary checkpoints of the account. The record reads `detached`, with the machine in `detachedMachineId`, until you delete it, and deleting it never touches the machine.

A detached machine can go back in as a version: tune it by hand, then [publish from it](/docs/cloud/managed-agents#publish-from-a-machine).

## Drive a session in a loop

`send` in the [SDKs](/docs/cloud/managed-agents#with-an-sdk) sends a turn and waits for it, and raises when the session is busy. Over the API, this program also waits until the session can take the turn:

```python
import os
import time
import uuid

import requests

URL = os.environ["SMOL_CLOUD_URL"]
AUTH = {"Authorization": f"Bearer {os.environ['SMOL_CLOUD_TOKEN']}"}
BUSY = {"starting", "turning", "cancelling", "rewinding", "forking", "pausing", "resuming"}


def ask(name, prompt, seconds=1800):
    key = str(uuid.uuid4())
    end = time.time() + seconds
    number = None
    while time.time() < end:
        if number is None:
            # Ask again only until the turn is accepted, always with the same key, so it runs once.
            sent = requests.post(
                f"{URL}/v1/agents/{name}/turns",
                headers={**AUTH, "Idempotency-Key": key},
                json={"prompt": prompt},
            )
            if sent.status_code == 202:
                number = sent.json()["turn"]
            elif sent.status_code not in (404, 409):
                sent.raise_for_status()
        read = requests.get(f"{URL}/v1/agents/{name}", headers=AUTH)
        read.raise_for_status()
        session = read.json()

        if number is not None and session["status"] == "ready":
            # After a recovery the number may be free again, or belong to another caller's turn.
            if number >= len(session["turns"]) or session["turns"][number]["prompt"] != prompt:
                raise RuntimeError("The session recovered without this turn. Send it again if it may run twice.")
            turn = session["turns"][number]
            if turn["status"] != "running":
                return turn["status"], turn.get("result")

        actions = [step["action"] for step in session["next"]]
        waiting = session["status"] in BUSY or session.get("recoveryPending")
        waiting = waiting or session.get("reason") == "machine_host_down"
        if not waiting and "turn" not in actions:
            raise RuntimeError(f"{session.get('message', session['status'])} Next: {', '.join(actions)}")
        time.sleep(2)
    raise TimeoutError(name)


print(ask("support-u123", "How long does a refund take?"))
```

A stopped or paused machine, a busy session, a host that is down and an automatic recovery need no code of their own. A recovery drops the turn it interrupted, which may already have sent an email or made a payment, so the program tells you instead of running it again. What is left, such as a session whose version was retired, raises with the cause and the calls that work.
