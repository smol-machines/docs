---
title: Integrations
---

# Integrations

Use smol machines from tools you already run. Each integration below starts ordinary smol machines, through the `smolmachines` SDK, the `smolvm` CLI or the Cloud API: each one its own Linux guest, with branching where the integration uses it.

Most of these live in another project's repository. The **Code** column says where, and that project's issue tracker is the place to report problems with the integration itself.

In each table the deepest integrations come first: those that use smol machines by default, or branch or checkpoint them, then those built into the other project, then setups that need only commands.

## Testing

| Integration | What it does | Code | Runs on |
|---|---|---|---|
| [e2e](/docs/integrations/e2e) | Runs each web test attempt in its own branch of a warm Chromium machine, signed in once by `prepare` | [`@e2e-dev/smol`](https://github.com/tester-army/e2e/tree/main/packages/smol), in the e2e repository, written by smol machines | Local engine |
| [Crabbox](https://github.com/openclaw/crabbox) by OpenClaw | `--provider smolvm` runs Crabbox's warm-a-box, sync-the-diff, run-the-suite loop in a smol cloud machine, with the working tree uploaded through the files API. Needs a smol cloud API key in `SMOLMACHINES_API_KEY` | [`internal/providers/smolvm`](https://github.com/openclaw/crabbox/tree/main/internal/providers/smolvm), in Crabbox's repository | smol cloud |

## Agent evaluation and RL

| Integration | What it does | Code | Runs on |
|---|---|---|---|
| [Harbor](https://github.com/harbor-framework/harbor) | Runs each trial in a machine branched from one warm machine per task environment. Install `harbor[smol]` and pass `-e smol` | [`environments/smol.py`](https://github.com/harbor-framework/harbor/blob/main/src/harbor/environments/smol.py), built into Harbor, written by smol machines | Local engine or smol cloud |
| [NeMo Gym](https://github.com/NVIDIA-NeMo/Gym) | A sandbox provider: install `smolmachines[nemo-gym]` and select `smol` in NeMo Gym's sandbox configuration. An image mapped in `checkpoints` branches a prepared, running machine | [`smol.nemo_gym`](https://github.com/smol-machines/smol/blob/main/sdk/python/python/smol/nemo_gym.py), in the smol Python SDK | Local engine or smol cloud |
| [verifiers](https://github.com/PrimeIntellect-ai/verifiers) by Prime Intellect | `smol.verifiers.SmolRuntime`, a runtime where each rollout runs in its own machine, or in a branch of a running machine. From smolmachines 1.45.14 it works with `verifiers` 0.4.1 up to, not including, 0.6: install `smolmachines[verifiers]`, which pins `verifiers>=0.4.1,<0.6`, and set `target="local"` for the local engine (the default is smol cloud) | [`smol.verifiers`](https://github.com/smol-machines/smol/blob/main/sdk/python/python/smol/verifiers.py), in the smol Python SDK | Local engine or smol cloud |
| [AgentEnv Framework](https://github.com/scaleapi/agentenv-framework) by Scale AI | A sandbox provider that runs AgentEnv agents and environments in local machines | [`smol_vm`](https://github.com/scaleapi/agentenv-framework/tree/main/src/agent_env/providers/sandbox_providers/smol_vm), in Scale AI's repository, written by smol machines | Local engine |

## Agents and orchestration

| Integration | What it does | Code | Runs on |
|---|---|---|---|
| [exo](https://github.com/exoharness/exo) | Runs an exo agent's sandbox as a microVM. smolvm is exo's default sandbox, so no flag is needed, and `--sandbox smolvm` picks it explicitly | [`sandbox_provider/smolvm`](https://github.com/exoharness/exo/tree/main/crates/exoharness/src/sandbox_provider/smolvm), in exo's repository, first written by smol machines and now maintained by exo | Local engine |
| [Ray Sandboxes](https://github.com/ray-project/ray) | A backend for `ray.experimental.sandbox`, with live branching of a running sandbox. Install `smolmachines[ray]` and call `ray.init(runtime_env=ray_sandbox.use_smol())` | [`smol.ray_sandbox`](https://github.com/smol-machines/smol/blob/main/sdk/python/python/smol/ray_sandbox.py), in the smol Python SDK | Local engine or smol cloud |
| [Sandbox orchestration harness](https://github.com/temporal-community/sandbox-orchestration-harness) by the Temporal community | A smol cloud compute provider, with checkpoints and restores | [`sdk/compute/smolcloud`](https://github.com/temporal-community/sandbox-orchestration-harness/tree/main/sdk/compute/smolcloud), in the harness repository, written by smol machines | smol cloud |
| [Pydantic AI Harness](/docs/integrations/pydantic-ai-harness) by Pydantic | `SmolSandbox`, a capability that runs a Pydantic AI agent's shell and file tools in a persistent local machine. Install `pydantic-ai-harness[smol]` | [`smol_sandbox`](https://github.com/pydantic/pydantic-ai/tree/main/src/pydantic_ai_harness/pydantic_ai_harness/smol_sandbox), built into Pydantic AI Harness, written by Pydantic | Local engine |
| [traceroot](/docs/integrations/traceroot) | `SANDBOX_PROVIDER=smol` runs the sandbox of traceroot's AI agent, where it clones your code and runs commands, in one machine per session. Needs a smol cloud API key in `SMOL_CLOUD_TOKEN`, or `SMOL_TARGET=local` under `make dev` for the local engine | [`executors/smol.ts`](https://github.com/traceroot-ai/traceroot/blob/main/frontend/ee/agent/src/executors/smol.ts), in traceroot's repository, written by smol machines | smol cloud or local engine |
| [Amika](https://amika.dev) by Fixpoint | `amika-hostd` makes a computer you own an Amika host: it starts `smolvm serve` and runs each Amika rig there as a local machine. Needs an Amika account | [`js/amika-hostd`](https://github.com/gofixpoint/amika/tree/main/js/amika-hostd) and the [`smol` provider](https://github.com/gofixpoint/amika/tree/main/js/sandbox/src/providers/smol), in Fixpoint's amika repository, written by Fixpoint | Local engine |
| [AgentRun](https://agentrun.ai) by Parcha | `smolcloud`, a computer provider: an AgentRun agent whose computer is `{"kind": "sandbox", "provider": "smolcloud"}`, set in its definition or under Settings, Computers, runs its shell, files and processes in a smol cloud machine. The server reads the key from `SMOLCLOUD_API_KEY`. The run's folder is not mounted in the machine | [`packages/computer/src/smolcloud.ts`](https://github.com/Parcha-ai/agentrun/blob/main/packages/computer/src/smolcloud.ts), in AgentRun's repository, written by smol machines | smol cloud |
| [Hermes Agent](/docs/integrations/hermes-agent) by Nous Research | A terminal backend that runs Hermes's terminal, file and code tools in a local machine. Install it from Hermes's plugin catalog with `hermes plugins install smolmachines` | [`hermes-smolmachines`](https://github.com/smol-machines/hermes-smolmachines), a community plugin in Hermes's plugin catalog, written by smol machines | Local engine |
| [sweeper](/docs/integrations/sweeper) by The Paper Compute Company | `--vm-backend smol` runs sweeper's Claude Code lint-fixing agents in one machine per run, with the Anthropic key bound as a credential the guest cannot read | [`pkg/vm/smol.go`](https://github.com/pcc-labs/sweeper/blob/main/pkg/vm/smol.go), in The Paper Compute Company's sweeper repository, written by The Paper Compute Company | Local engine |
| [Crush](/docs/integrations/crush) by Charm | Runs Charm's terminal coding agent with `--yolo` in a local machine, with `OPENAI_API_KEY` bound as a credential the guest cannot read and egress limited to `api.openai.com`. Crush is copied in from its release, and the project is mounted at `/workspace` | A Smolfile and commands on its docs page, written by smol machines | Local engine |
| [FreeHand](/docs/guides/freehand) by Microsoft | Runs Microsoft's agent harness in a local machine that sees only your project and reaches only the hosts you name, with the model key kept on your computer | Commands on its docs page, written by smol machines | Local engine |

Ray's sandbox API is experimental in Ray itself, so its shape can change between Ray releases.

## Browser agents

| Integration | What it does | Code | Runs on |
|---|---|---|---|
| [Notte](/docs/integrations/notte) | The agent runs in a machine and drives a Notte cloud browser, with `NOTTE_API_KEY` bound as a credential the guest cannot read and egress limited to the hosts you allow. Notte's open-source core can also run Chromium in the machine | No integration code; Notte's [hackathon boilerplate](https://github.com/nottelabs/hackathon-boilerplate/tree/main/smol) runs its agent this way, written by Notte | Local engine |

## Agent tools

| Integration | What it does | Code | Runs on |
|---|---|---|---|
| [MCP server](/docs/sdk/mcp) | `npx -y smolmachines-mcp` gives any MCP client tools to create a machine with a project copied in, run commands, branch, checkpoint, restore and export | [`sdk/mcp`](https://github.com/smol-machines/smol/tree/main/sdk/mcp), in the smol repository | Local engine, or smol cloud with `SMOL_CLOUD_TOKEN` |

## Tool marketplaces

Monid does not run in your project. It sells smol cloud machines to agents as one of its tools: an agent uses them with its Monid key and pays from its Monid balance.

| Integration | What it does | Code | Runs on |
|---|---|---|---|
| [Monid](https://monid.ai/blog/smol-machines) | The `smolmachine` tool: an agent creates smol cloud machines, runs commands in them, moves files in and out, and stops, starts and deletes them through Monid. The calls are free, and each machine is metered while it exists and paid from the agent's Monid balance | Built into Monid's tool catalog, written by Monid | smol cloud |

## Secrets and private networks

These guides connect a machine you create to another service.

| Integration | What it does | Code | Runs on |
|---|---|---|---|
| [Infisical](/docs/guides/infisical) | Keeps an API key in Infisical while a machine calls the API with a placeholder | Commands on its docs page, written by smol machines | Local engine or smol cloud |
| [Tailscale](/docs/guides/tailscale) | Joins a machine to your tailnet as a device of its own | Commands on its docs page, written by smol machines | Local engine |

## Sign-in

AgentID does not start machines. It is a way for an agent to sign in to smol cloud with an account of its own.

| Integration | What it does | Code | Runs on |
|---|---|---|---|
| [AgentID](/docs/integrations/agentid) by AgentMail | An agent signs in to smol cloud with its own AgentMail inbox, through OpenID Connect, into an account of its own or as a member of your organization | Built into the smol cloud sign-in page | smol cloud |

## Add an integration

To propose an integration or report one that is missing from this page, open an issue on [smol-machines/docs](https://github.com/smol-machines/docs/issues).
