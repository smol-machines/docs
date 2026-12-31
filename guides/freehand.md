---
title: Run FreeHand in a smol machine
---

# Run FreeHand in a smol machine

[FreeHand](https://github.com/microsoft/FreeHand) is Microsoft's open-source agent harness: it gives a model one `bash` tool and lets it decide the rest. It has no sandbox of its own, so the model's commands run with your permissions.

Run FreeHand in a smol machine and those commands run in a Linux guest that sees only your project. The model's API key stays on your computer, and the machine can reach only the hosts you name.

The steps were tested on macOS with smolvm v1.40.8, FreeHand 0.1.5 and an OpenAI API key.

## Before you start

- [Install smolvm](/docs/local).
- Set `OPENAI_API_KEY` in your shell. The machine never receives it: the host puts it into requests to `api.openai.com` only, as [Credential substitution](/docs/introduction/concepts/isolation-networking-credentials#credential-substitution) describes.

## 1. Create the machine

From your project folder:

```bash
mkdir -p "$HOME/.freehand-smol"
smolvm machine create --name freehand --image python:3.12 \
  --allow-host api.openai.com --allow-host pypi.org --allow-host files.pythonhosted.org \
  --credential openai=OPENAI_API_KEY@api.openai.com \
  -v "$PWD":/work -v "$HOME/.freehand-smol":/freehand-home \
  -e FREEHAND_HOME=/freehand-home -w /work
smolvm machine start --name freehand
smolvm machine exec --name freehand -- pip install --root-user-action=ignore freehand-ai
```

- The project is mounted at `/work`, where FreeHand starts.
- FreeHand keeps its sessions, settings and the folder's trust answer in `$HOME/.freehand-smol`, a folder of its own. Do not point FreeHand on your computer at it, since the machine can write to its settings.
- The machine can reach the model API and PyPI, for the install and for packages the model adds with `pip`, and nothing else. Add `--allow-host` for any other host your project needs.

FreeHand stays installed when the machine stops and starts again.

## 2. Run FreeHand

Give it a task:

```bash
smolvm machine exec --name freehand -- freehand -p "fix the failing test"
```

FreeHand prints its activity on stderr and its final summary on stdout. For an interactive session, add `-it`:

```bash
smolvm machine exec -it --name freehand -- freehand
```

The first session asks whether you trust the files in `/work`.

## 3. Check what the machine holds and reaches

```bash
smolvm machine exec --name freehand -- sh -c '
  echo "$OPENAI_API_KEY"
  curl -s -o /dev/null -m 8 -w "%{http_code}\n" https://example.com'
```

The first line starts with `SMOL_PLACEHOLDER_OPENAI`, not your key. The second is `000`: the machine cannot reach the site. Services on your computer's own loopback are out of reach too.

## 4. Stop or remove the machine

```bash
smolvm machine stop --name freehand
smolvm machine delete --name freehand
```

`machine delete` asks you to confirm, and takes `--force` in a script. Deleting the machine keeps FreeHand's sessions in `$HOME/.freehand-smol`.

## What a machine does not change

- Whatever the model writes in the project is in your folder afterwards. Review it before you run anything from it on your computer, including the Git hooks and config under `.git`.
- The model can commit but not push: the machine has no Git credentials, and GitHub is not on its list of hosts.
- Only the OpenAI provider was tested. FreeHand's ChatGPT sign-in keeps its token in FreeHand's home folder, which the machine can read.
