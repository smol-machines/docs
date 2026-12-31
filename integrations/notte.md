---
title: Notte
---

# Notte

Run a browser agent in a smol machine with Notte as its browser. The agent's code holds a placeholder instead of the Notte API key, and the machine reaches only the hosts you allow.

- **Package:** [`notte-sdk`](https://pypi.org/project/notte-sdk/) for a Notte cloud browser, or [`notte`](https://pypi.org/project/notte/) to run the browser in the machine
- **Code:** no integration code. The agent calls Notte from inside the machine with two `smolvm` flags. Notte's [hackathon boilerplate](https://github.com/nottelabs/hackathon-boilerplate/tree/main/smol) runs its agent the same way, in `smol/run.sh`, written by Notte
- **Runs on:** the local engine
- **Issues:** Notte on [Notte issues](https://github.com/nottelabs/notte/issues), the machines on [smolvm issues](https://github.com/smol-machines/smolvm/issues)

[Notte](https://www.notte.cc) is a browser platform for AI agents. Its SDK opens a browser session, goes to pages, lists what can be done on them and reads them, and its cloud sessions add stealth, proxies and CAPTCHA solving.

Here the agent's code runs in a smol machine, a microVM with its own Linux kernel, and calls Notte from there. A browser agent reads pages written by strangers, so the machine holds no real key and can reach only the hosts it needs.

## When to use it

- **Keep the Notte key out of the agent.** With `--credential`, the machine's `NOTTE_API_KEY` holds a placeholder. smolvm, on the host, puts the real key in HTTPS request headers to `api.notte.cc` only.
- **Limit where the agent can go.** With `--allow-host`, any host you did not list does not resolve in the machine.
- **Keep the machine's CPU and memory for the agent.** A Notte cloud browser runs on Notte's side, with its stealth, proxies and CAPTCHA solving, so the machine's resources stay free for the agent's own work, such as an eval.
- **A browser with nothing in between.** Notte's open-source core runs Chromium in the machine with no key, and the machine can be branched once the browser is installed.

## Requirements

- `smolvm`, installed with `curl -sSL https://smolmachines.com/install.sh | bash`. See [Supported platforms](/docs/introduction/concepts/supported-platforms).
- For a cloud browser: a Notte API key in `NOTTE_API_KEY` on your computer. See [Notte's docs](https://docs.notte.cc/).
- For a browser in the machine: no key. Give the machine 4 vCPUs and 8 GiB of memory, and network access to install Chromium.

## Set up: a Notte cloud browser

Save this as `session.py` in the current folder:

```python
import os
from notte_sdk import NotteClient

print("key in the machine:", os.environ["NOTTE_API_KEY"][:22])
client = NotteClient()  # reads NOTTE_API_KEY, here a placeholder

with client.Session(open_viewer=False) as session:
    session.execute(type="goto", url="https://www.notte.cc")
    obs = session.observe()
    markdown = session.scrape(only_main_content=True)
    print(obs.metadata.title, "|", len(obs.space.interaction_actions), "actions |", len(markdown), "chars")
```

Run it in a machine that reaches Notte and PyPI, with the key bound to `api.notte.cc`:

```bash
export NOTTE_API_KEY=...

smolvm machine run --image python:3.12-slim \
  --allow-host api.notte.cc --allow-host pypi.org --allow-host files.pythonhosted.org \
  --credential "NOTTE=NOTTE_API_KEY@api.notte.cc" \
  -v "$PWD:/work:ro" \
  -- sh -c 'pip install -q notte-sdk && python /work/session.py'
```

The first line of output is the start of the placeholder, `key in the machine: SMOL_PLACEHOLDER_NOTTE`, whose full value ends in a random suffix, and the second is the page's title with its counts. To see the whole placeholder, run `sh -c 'echo $NOTTE_API_KEY'` in place of the script.

## Set up: the browser in the machine

Save this as `local.py`. It is the local session example from Notte's README, printing the page's title and length:

```python
import notte

with notte.Session(headless=True) as session:
    session.execute(type="goto", url="https://www.notte.cc")
    obs = session.observe()
    markdown = session.scrape(only_main_content=True)
    print(obs.metadata.title, "|", len(markdown), "chars")
```

Installing Chromium needs the Debian mirrors and Chromium's download host, so this machine has open network access:

```bash
smolvm machine run --image python:3.12-slim --cpus 4 --mem 8192 --net \
  -v "$PWD:/work:ro" \
  -- sh -c 'pip install -q notte && patchright install --with-deps chromium && python /work/local.py'
```

## What to know

- **The key is substituted in request headers only, on port 443, to the hosts you bound it to.** In other cases:
  - Sent to a host no credential is bound to, it travels as the placeholder.
  - Sent to a host bound to another credential, or in a URL to `api.notte.cc`, it is refused.
  - A reply from `api.notte.cc` that echoes the key comes back with the key replaced, but any other credential an upstream returns in a response body reaches the machine. See [Credential substitution](https://github.com/smol-machines/smolvm/blob/main/docs/credential-substitution.md).
- **WebSocket upgrades are refused on a credential host.** The SDK calls above are plain HTTPS. Connecting Playwright to a Notte session over CDP was not tested.
- **`--allow-host` names are resolved when the machine starts.** With `machine run`, a name that does not resolve then is an error, not a gap.
- **`pip install` is most of a cloud run, and installing Chromium most of a local one.** Build an image with the SDK, or with Chromium, in it to skip them.
- **A local session's `act()` needs a model key.** On a cloud session Notte makes the model calls. In the machine, `act()` needs `notte[llm]` and a key such as `OPENROUTER_API_KEY`, as do `choose()` and `check()`. Bind it as a second credential to the model's host, the way the boilerplate's `run.sh` does for OpenAI, Anthropic and others.
- **The machine is discarded on exit.** `machine run` is one-shot. To keep a machine with Chromium installed, create it with `smolvm machine create`, start it with `smolvm machine start --branchable`, install Chromium with `smolvm machine exec`, and branch it for each run. See [Branches and Checkpoints](/docs/introduction/concepts/forks-and-snapshots).
- **Notte's core is licensed under SSPL-1.0.** Read the license before offering it to others as a service.

## Links

- [Notte's boilerplate for smol machines](https://github.com/nottelabs/hackathon-boilerplate/tree/main/smol)
- [Notte's guide for smol machines](https://docs.notte.cc/docs/integrations/smolmachines)
- [Notte's post on browser agents in smol machines](https://www.notte.cc/blog/smolmachines)
- [Notte's docs](https://docs.notte.cc/)
- [Isolation, networking and credentials](/docs/introduction/concepts/isolation-networking-credentials)
