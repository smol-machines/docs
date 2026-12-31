---
title: Your First Internal Tool
---

# Your First Internal Tool

This guide is for the person replacing a spreadsheet with a small web tool —
whether you write the code yourself or an AI assistant writes it for you. No
containers, no servers, no CI. Two commands take you from an empty folder to a
working tool on your own machine; putting it online is a separate step.

## 1. Scaffold a working app

This uses the `smol` CLI; [install it](/docs/local/smol-cli-reference#install).

```bash
smol new tracker
cd tracker
```

This creates a small, working tracker app — a shared list with add and done
buttons — plus two files worth knowing about:

- `app.py` — the whole app, one file on purpose. Edit it freely, or point your
  AI assistant at it and describe the tool you actually need.
- [`Smolfile`](/docs/introduction/concepts/smolfile): how it runs: the base image, CPU and memory, and which port it
  serves on. It lives next to the code, so *how this deploys* is visible and
  reviewable like everything else.

Prefer JavaScript? `smol new tracker --template node` gives the same app as `server.js` on port 3000.

## 2. Run it on your machine

`smol file up` mounts the project folder read-only unless the Smolfile says otherwise, and the
tracker keeps its database in that folder, so make the mount writable first. In the Smolfile,
change `volumes = [".:/app"]` to:

```toml
volumes = [".:/app:rw"]
```

Then start it:

```bash
smol file up
```

The first run lists the host folders the machine will see and asks you to approve them; pass
`--yes` to approve without a terminal. Open [http://localhost:8000](http://localhost:8000), or [http://localhost:3000](http://localhost:3000) with the node template. The
app runs inside its own microVM, an isolated machine with its own filesystem and its own network.
Nothing is installed on your laptop; the app's database, `tracker.db` (or `tracker.json` with the node template), lands in the project folder.

Edit the code, refresh the page. When you're done for the day, `smol file down`.

## 3. Put it online

This guide ends on your own machine for now. `smol cloud deploy` deploys a published
`.smolmachine` artifact, not a project folder: run with no argument, it stops with
`a reference is required`, and this guide does not yet give a tested way to publish the project as
one. [Registry](/docs/cloud/registry) covers publishing artifacts.

Once an app is deployed, you get a URL. Here is the part that matters for anyone who has ever
worried about accidentally publishing something internal:

**The deployed app is private by default.** Nobody can open that URL without
signing in, and making it public is a separate, deliberate action that is
recorded in your account's audit trail. The default outcome of deploying is a
tool only you can reach — never an accidentally public one.

To let a teammate in without a smolmachines account, issue a share link from
the console or CLI; it grants access to exactly this one app and can be
revoked at any time.

## When the tool touches sensitive data

Two properties are worth knowing before you point a tool at anything
confidential:

- **You control exactly what it can reach.** A machine can be created with an
  allow list (for example, only your internal ticket system) and everything
  else is refused at the virtualization layer, beneath the app. Refused
  attempts are recorded, so "what did this tool try to talk to?" has an
  answer.
- **It doesn't have to leave the building.** The same app, unchanged, runs on
  a machine in your office with `smolvm`. A published port listens only on that
  machine's loopback, and it has no login of its own: to serve the LAN, put your
  own authenticated proxy in front of it.
  [Naming a LAN address](/docs/local/machine-lifecycle-cli-reference#publish-a-port-or-a-range-of-ports)
  on the port instead opens it to the whole network with no login. For regulated data, the right deployment is often the one that never
  gets a public address at all. Talk to your IT team about which tools belong where.

## Where to go next

- [Run Python](/docs/guides/python) and [Run Node.js](/docs/guides/nodejs) —
  more on the local CLI.
- [Cloud lifecycle, storage, networking](/docs/cloud/lifecycle-storage-networking)
  — what happens to your app's data across restarts.
