---
title: Managed Agents
---

# Managed Agents

A managed agent is a coding agent, or any program you name, that smol cloud builds once and runs for each of your users in a machine of its own. You publish versions and send prompts. smol cloud starts, pauses, recovers and retires the machines.

Three words cover it:

- A **series** is one named agent in one project, with its credentials and settings.
- A **version** is what the agent is made of: the harness, instructions, setup script, network and size. Each is built once into a checkpoint, and one version is current.
- A **session** is one running copy of a version, with its own machine and conversation. You send it **turns**, each a prompt and its result.

Managed agents come with every plan above Standard. On Standard, you can still read, delete, cancel and detach what you have; every other call answers `402`.

The examples use the two variables from the [Cloud Quick Start](/docs/cloud):

```bash
export SMOL_CLOUD_TOKEN="smk_your_key_here"
export SMOL_CLOUD_URL="https://api.smolmachines.com"
```

A key made with the default access cannot create a project or a series. For this page, create one under [API Keys](/console/keys) with **custom** access, and add `agent:write` and `project:write` to what is already ticked. Only an owner's or admin's key can hold `project:write`; without it, use a project you have.

## Run your first agent

Store your model key once. No machine ever holds it: the agent sees a placeholder, and the node puts the key in only on HTTPS requests to the hosts you list.

```bash
curl --fail-with-body -X PUT "$SMOL_CLOUD_URL/v1/credentials/anthropic" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"envVar": "ANTHROPIC_API_KEY", "hosts": ["api.anthropic.com"], "value": "sk-ant-..."}'
```

Create a project and a series in it:

```bash
curl --fail-with-body -X POST "$SMOL_CLOUD_URL/v1/projects" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "agents"}'

curl --fail-with-body -X POST "$SMOL_CLOUD_URL/v1/agent-series" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "support", "project": "agents", "credentials": ["anthropic"]}'
```

Publish the first version. The answer is `202` while it builds:

```bash
curl --fail-with-body -X POST "$SMOL_CLOUD_URL/v1/agent-series/support/versions" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "harness": "claude-code",
    "instructions": "You answer support questions about Acme. Be brief.",
    "setup": "mkdir -p notes && echo \"Refunds take 5 days.\" > notes/refunds.md"
  }'
```

Read it until `status` is `ready` or `failed`:

```bash
curl --fail-with-body "$SMOL_CLOUD_URL/v1/agent-series/support/versions/1" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN"
```

Start a session, wait until its `status` is `ready`, and send a turn:

```bash
curl --fail-with-body -X POST "$SMOL_CLOUD_URL/v1/agents" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "support-u123", "series": "support"}'

curl --fail-with-body "$SMOL_CLOUD_URL/v1/agents/support-u123" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN"

curl --fail-with-body -X POST "$SMOL_CLOUD_URL/v1/agents/support-u123/turns" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: u123-message-1" \
  -d '{"prompt": "How long does a refund take?"}'
```

The turn answers `202` with its number, starting at 0. Follow it as it runs:

```bash
curl -N "$SMOL_CLOUD_URL/v1/agents/support-u123/turns/0/events" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN"
```

Each event is JSON with a `type`:

| `type` | Fields |
|---|---|
| `started` | `session_id`, the harness's own conversation |
| `text` | `text` the agent wrote |
| `tool_use` | `name` and `input` of the tool it called |
| `tool_result` | `output`, and `is_error` |
| `finished` | `result`, the final answer, `is_error`, and `cost_usd` when the harness reports it |
| `stderr` | `line` |
| `other` | Harness output of a kind not listed here, as it came |

Delete the session when its user is done:

```bash
curl --fail-with-body -X DELETE "$SMOL_CLOUD_URL/v1/agents/support-u123" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN"
```

### With the CLI

`smol agent` waits for the build and the session by itself. The answer goes to stdout, and a failed turn exits non-zero. These commands replace the calls above from the series on. Store the credential and create the project first, with the calls above or in the console. `AGENT.md` and `setup.sh` are files of yours, holding the instructions and the setup script from the step above:

```bash
smol agent series create support --project agents --credential anthropic
smol agent publish support --harness claude-code --instructions AGENT.md --setup setup.sh
smol agent run support "How long does a refund take?" --name support-u123
smol agent get support-u123
smol agent rm support-u123
```

### With an SDK

```ts
import { AgentClient } from "smolmachines";

const agents = new AgentClient();
await agents.series.create({ name: "support", project: "agents", credentials: ["anthropic"] });
await agents.series.publish("support", { harness: "claude-code", instructions: "Be brief." });

await agents.start("support", "support-u123");
const turn = await agents.send("support-u123", "How long does a refund take?");
console.log(turn.status, turn.result);
await agents.end("support-u123");
```

```python
from smol import AgentClient, AgentVersionSpec

agents = AgentClient()
agents.series.create("support", project="agents", credentials=["anthropic"])
agents.series.publish("support", AgentVersionSpec(harness="claude-code", instructions="Be brief."))

agents.start("support", "support-u123")
turn = agents.send("support-u123", "How long does a refund take?")
print(turn.status, turn.result)
agents.end("support-u123")
```

`send` waits for the finished turn, and a turn that failed is returned rather than raised, so check its `status`. `stream` yields the turn's events as they happen. Both wait out an automatic recovery and reopen a dropped stream. `publish` waits for the build.

## Publish a new version

Publish again with the changed settings. A version is complete in itself, so send everything, not only what changed.

- When the build succeeds, the new version becomes current and new sessions start on it, unless a newer one already is or you promoted another meanwhile. Running sessions stay on the version they started with.
- When the build fails, the version reads `failed` with the end of its output in `error`, and the current version does not change.
- Published to `/versions?promote=false`, the version stays ready without becoming current. To test it first, start a session with `{"name": "try", "series": "support", "version": 2}` and a key that holds `agent:write`.

Make any ready version current, a newer one or an older one, with one call. Going back needs no rebuild:

```bash
curl --fail-with-body -X POST "$SMOL_CLOUD_URL/v1/agent-series/support/promote" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"version": 1}'
```

The series keeps the current version, the three newest other ready ones, and any version a session still runs. The checkpoint of an older version is deleted, and the version reads `pruned`.

| Version field | What it sets |
|---|---|
| `harness` | `claude-code` (default), `codex`, `opencode`, or `command` with your own `program` |
| `model` | The model: optional for `codex`, required as `provider/model` for `opencode`. The other harnesses take none |
| `instructions` | Written to `CLAUDE.md` or `AGENTS.md` in `/workspace`, at most 64 KiB |
| `setup` | A shell script run once in `/workspace` while the version builds, at most 64 KiB. A program it leaves running runs in every session, until that session's machine stops |
| `allowHosts` | Hosts sessions may reach beyond the model provider and package registry. Name the host of every other credential on the series, since each session carries them all. After you change a credential's hosts or variable, publish again: a version keeps the ones it was built with. One published from a machine keeps that machine's, so publish from a new machine |
| `buildHosts` | Hosts only the build may reach, such as a package mirror |
| `openNetwork` | Lets sessions reach any host |
| `cpus`, `memoryMb`, `arch` | The size and architecture of each session's machine |
| `desktop` | Gives each session a screen. The build installs it, so with `command` it must reach your image's package mirror, unless the image has Xvfb, x11vnc and socat |
| `checkpoints` | Checkpoints a session after every turn (default `true`). Recovery, rewind and branch need them |
| `buildTimeoutSeconds` | The longest the build may run: 900 by default, at most 3600 |

### Publish from a machine

When it is easier to set an agent up by hand, prepare a machine in the series' project and publish it. The version starts from that machine's disk, network and size:

```bash
curl --fail-with-body -X POST "$SMOL_CLOUD_URL/v1/agent-series/support/versions" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"fromMachine": "'"$MACHINE_ID"'", "harness": "claude-code"}'
```

The key needs `machine:read` and `machine:create` as well as `agent:write`, so a series key cannot do it. The machine must be started, have a network and the harness installed, bind every credential of the series, and hold no filesystem, no cache disk and no volume other than its own disk. Everything on its disk reaches every session, and a deleted file or an old copy of a variable may still be read from its unused space, so publish from a machine that never held what your users should not see. Its environment variables, its running programs and what it keeps in `/tmp` and `/run` stay behind: put what your agent needs in a credential, a file elsewhere on its disk, or each turn's `env`. The machine's start command is started again during the build, with its arguments, and each session carries on from there. Its working directory and published ports are kept, though never public. A start waits up to 12 seconds for a published port to answer, so publish from a machine without ports your agent does not serve.

## Keys

Two scopes reach managed agents. `agent:run` starts sessions, sends turns, reads results, mints view tokens and deletes sessions. `agent:write` also publishes, promotes, changes settings and detaches sessions, and a series' own `agent:write` key reads its sessions' usage.

| Key | Scopes | Reaches |
|---|---|---|
| Your product's backend | `agent:run:<series id>` | The sessions of one series |
| Your CI | `agent:write:<series id>` | One series, its versions and its sessions |
| A backend with several agents | `agent:run`, limited to projects | Every series in those projects |

Create a series key on the series' page in the [console](/console/agents). It is shown once. It holds that one scope and nothing else, and an API key cannot create another key. A key for several agents is created with your other [API keys](/console/keys).

A key that holds only agent scopes is refused everywhere but `/v1/agents` and `/v1/agent-series`. Deleting a series revokes its series keys.

Creating a series and detaching a session need a key that holds `agent:write` and is not limited to projects.

## Serve your own users

Give each user a session of their own. Your backend holds the key, starts a session at the user's first message, and sends their messages as turns.

- **Names**: a session name is 1 to 48 lowercase letters, digits and dashes, starts and ends with a letter or digit, and is unique in the account. Sending the same start again answers with the session that exists, so a retry is safe.
- **Turns**: send an `Idempotency-Key` with each one, so a retry never runs the prompt twice. A key is good for one session: a recovery drops the turn it interrupted, and sending that turn again runs it again. A session runs one turn at a time. At its [limit](#limits), start a session under another name.
- **Refusals**: `402` is your plan or balance, `409` is the session's state, `422` is the request, your plan's machine limit or no room for the machine right now, `429` is a limit to wait out. Show your user a "try again shortly" and log the `detail`. A session that finds no machine to start on answers `202` and then reads `failed` with the cause: delete it and start it again.
- **Ending**: `DELETE` removes the session with its turns, events, checkpoints and machine. What a recovery kept of it goes too, within a few minutes. Cancel a running turn first. During a recovery it answers `409`: send it again shortly.

### What a delete leaves

If you delete a session to remove a user's data, check for these too:

- **Branches**: a session branched from this one has its own copy of the turns up to that point. Delete it too.
- **Checkpoints you took yourself** of a machine the session ran on before a rewind, a recovery or a retirement. Delete those too.
- **A version you published from the session's machine** has a copy of its files until the version is [pruned](#publish-a-new-version) or you delete the series.

### Let the browser watch

Your key must not reach a browser. Mint a view token that reads one session and nothing else:

```bash
curl --fail-with-body -X POST "$SMOL_CLOUD_URL/v1/agents/support-u123/view-token" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"ttlSeconds": 900}'
```

The page holds one stream open at `GET /v1/agents/support-u123/events`, with the token in the `Authorization` header. When the stream closes, open it again with `?after=` and the URL-encoded `id` of the last `event` or `done` frame. After a rewind it sends the whole session again.

### What keeps users apart

Each session has its own machine, disk and conversation, and a view token for one session gets `404` for any other. Two things are shared by design: the version's contents, and the use of the series' credentials.

- Your key reads every session of its series. Matching a user to their session is your backend's job.
- A view token minted with `"control": true`, which takes an API key holding `agent:write` or `machine:exec`, opens a terminal in the machine. Whoever holds it can use the series' credentials from there, though never read them.
- There are no credentials per user. Do not put a user's secret in a series.

## Limits

| Limit | Value |
|---|---|
| Series in an account | 500 |
| Turns in a session | 100 |
| Prompt | 16 KiB |
| Turn length | 30 minutes, up to 6 hours with `timeoutSeconds` |
| Events of a turn | 20,000 events or 10 MiB, kept for 30 days |
| Unexpired view tokens in an account | 1000 |

Session machines, paused ones included, and builds count toward your plan's machine limit.

## Next

- [How managed agents behave](/docs/cloud/managed-agents-behavior): what smol cloud does by itself, the switches for it, and what happens when you act on a session's machine
- [API reference](/docs/cloud/api-reference#managed-agents)
- [Projects and limited access](/docs/cloud/projects)
