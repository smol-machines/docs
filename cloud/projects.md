---
title: Projects and Limited Access
---

# Projects and Limited Access

A project is a named group of machines inside one account. An API key, or a person on an organization, can be limited to one or more projects: it then sees and works on the machines in those projects and nothing else in the account. This is how one account runs machines for several customers and gives each customer a key that reaches only its own machines.

The examples use the HTTP API and read the two variables from the [Cloud Quick Start](/docs/cloud):

```bash
export SMOL_CLOUD_TOKEN="smk_your_key_here"
export SMOL_CLOUD_URL="https://api.smolmachines.com"
```

## What a project holds

A machine is in one project, or in none, under the account itself, where every credential that is not limited reaches it. A machine's checkpoints and managed agent sessions are in its project. A branch lands in its source's project, and a machine restored from a checkpoint lands in the checkpoint's project.

Volumes, cache disks, stored credentials, registry logins, the account's own [registry](/docs/cloud/registry) images, custom domains, groups, usage and billing belong to the account, never to a project. A limited credential is kept away from them, as [What a limited credential can do](#what-a-limited-credential-can-do) lists.

Projects work on your own account and on an [organization](/docs/cloud/organizations) alike. An account holds at most 500 projects.

## Who manages projects

Creating, renaming and deleting a project, and moving a machine between projects, need the `project:write` scope. An owner or admin of an organization holds it, and so do you on your own account and a provider on a sub-organization. A `member` does not.

An API key holds `project:write` only when it is created with it, for a person who holds it, such as an owner or admin: name it in `scopes`, or leave `scopes` out and the key inherits it. A key's scopes never change after it is created, so a key created without `project:write` never gains it; create a new key. `GET /v1/me` lists the scopes of the key that calls it.

A key that holds `project:write` reaches the whole account and cannot be limited. Keep it on your own server.

## Create a project

```bash
curl --fail-with-body -X POST "$SMOL_CLOUD_URL/v1/projects" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "acme"}'
```

The answer is `201` with the project:

```json
{"id": "proj-...", "name": "acme", "machineCount": 0, "createdAt": "..."}
```

A name is 1 to 63 letters, digits, `-` and `_`, starts and ends with a letter or digit, and is unique in the account. These are refused:

- A name already taken: `409` with code `project_name_taken`.
- A name outside those rules: `400` with code `bad_request`.
- `none`, because the machine list reads it as "no project", and a name shaped like a project id: `422` with code `unprocessable`.

`GET /v1/projects` (`machine:read`) lists the projects the caller reaches, each with `machineCount`, its live machines. `PATCH /v1/projects/{id}` with `{"name": "..."}` renames one.

## Put machines in a project

Name the project, by its name or its id, in the create request's `project` field:

```bash
curl --fail-with-body -X POST "$SMOL_CLOUD_URL/v1/machines" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "acme-web",
    "project": "acme",
    "source": {"type": "image", "reference": "alpine"},
    "resources": {"cpus": 1, "memoryMb": 256}
  }'
```

Every machine in an answer carries `project`, as `{"id": "proj-...", "name": "acme"}`, or `null` for a machine under the account. A project that does not exist answers `404` with code `project_not_found`.

When the create leaves `project` out:

- a credential that is not limited creates the machine under the account;
- a credential limited to exactly one project creates it in that project;
- a credential limited to several projects is refused with `422` and code `project_required` until it names one.

The smol CLI and the SDKs have no project option yet. From them, use a key limited to one project, and every machine they create lands in it.

`POST /v1/agents` and `POST /v1/checkpoints` (an upload) take the same `project` field, with the same rules.

To list one project's machines, filter by the project's id, the `id` from its create answer or from `GET /v1/projects`:

```bash
curl --fail-with-body "$SMOL_CLOUD_URL/v1/machines?project=$PROJECT_ID" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN"
```

The filter takes an id, not a name: a name matches no machine and answers `[]`. `project=none` lists the machines under the account. `GET /v1/checkpoints` takes the same filter.

## Limit a key to projects

A key's reach says which machines it reaches. Unlimited, the default, it reaches every machine of the account. Limited, it reaches only the machines in the projects it names, and any single machines it names by id.

An owner or admin creates a limited key, or changes the reach of an existing one, from [API Keys](/console/keys) in the console or with a signed-in session. An API key can also [create limited keys of its own](#create-a-limited-key-with-an-api-key), and it cannot change the reach of any key.

In the console, create the key, set its reach to limited, and pick its projects. With a signed-in session, send `reach` in the create request:

```http
POST /v1/apikeys
Content-Type: application/json

{
  "description": "acme",
  "personId": "<account id of the member the key is for>",
  "scopes": ["machine:read", "machine:exec", "machine:files"],
  "reach": {"limited": true, "projects": ["proj-..."]}
}
```

- `reach.projects` takes project ids, and `reach.machines` machine ids, at most 500 between them. An id that is not in the account answers `422`.
- `personId` names the member the key belongs to, as on any key of an organization, and removing that person revokes the key. On your own account leave it out.
- A limited key never holds `project:write`. With `scopes` left out, it inherits the creator's scopes without it; naming `project:write` answers `403` with code `limited_credential`.
- A key for a person who is limited themselves reaches only what both cover, and naming anything outside the person's reach answers `403`.

`PUT /v1/apikeys/{id}/reach`, also signed in only, replaces an existing key's reach with the same object and answers `204`; `{"limited": false}` lifts the limit. A key that holds `project:write` cannot be limited: revoke it and create one without it. `GET /v1/apikeys`, signed in, shows each key's `reach`.

A limited key does not see its own reach in `GET /v1/me`. It learns what it reaches from `GET /v1/projects`, which lists only its projects.

### Create a limited key with an API key

A program can give each worker a key of its own. Send the same `POST /v1/apikeys` with an API key, and name the projects or machines the new key reaches:

```bash
curl --fail-with-body "$SMOL_CLOUD_URL/v1/apikeys" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" -H "Content-Type: application/json" \
  -d '{"description": "worker", "scopes": ["machine:read", "machine:exec"],
       "reach": {"limited": true, "machines": ["'"$MACHINE_ID"'"]}}'
```

- The new key must be limited, and it holds no scope the creating key lacks. Without `scopes` it takes the creating key's, except `project:write`, which a limited key cannot hold.
- It is for the creating key's own holder, so leave `personId` out, and it expires no later than the creating key.
- It cannot create keys itself.
- The creating key can revoke it with `DELETE /v1/apikeys/{id}`, and revoking the creating key revokes every key it made.

## Limit a person to projects

On an organization, an owner or admin, signed in, limits a `member` or `downstream` person from [Members](/console/members) or with:

```http
PUT /v1/org/members/{id}/reach
Content-Type: application/json

{"limited": true, "projects": ["proj-..."]}
```

The body is the same reach object as a key's, and the answer is `204`. The person's keys are limited with them. An owner or admin is never limited (`422`); make them a `member` first. A provider on a sub-organization is never limited there either. A limited person cannot be made an owner or admin (`409`) until the limit is lifted with `{"limited": false}`.

## What a limited credential can do

Inside its reach, a limited key or person does everything its scopes allow: read machines, run commands, read and write files, open a terminal, start, stop and delete machines, branch them, and capture and restore checkpoints. A machine it creates lands in its project.

Outside its reach, the account looks empty:

- `GET /v1/machines` lists only the machines it reaches, and `GET /v1/projects` only its projects.
- Any request on another machine, whether in another project or under the account, answers `404` with `machine not found`, exactly as a machine that does not exist.
- A create naming a project outside its reach answers `404` with code `project_not_found`.

It is refused, with `403` and code `limited_credential`, everything that belongs to the account rather than a project:

- usage and billing: `GET /v1/usage`, a machine's usage, `DELETE /v1/machines/{id}?includeUsage=true`, `GET /v1/account`, billing, the activity log and the metrics export;
- volumes, cache disks, stored credentials (reading, storing or binding them), registry logins, custom domains, the account's own registry images and exports into it, and an image pulled with the account's saved registry login;
- a create that mounts a volume, has a cache disk or binds a credential;
- opening a machine to anyone without a login, share links and port links;
- deploying, scaling, redeploying, promoting or deleting a group, and reading a group's logs. It can list groups and read each one.

The `detail` says what was refused, for example `a limited credential cannot read credentials; ask an owner or admin`. Creating, renaming or deleting a project, and moving a machine, answer `403` with `missing scope: project:write`, since no limited key holds it.

## Move a machine

With `project:write`, move a machine into another project by its name or id, or under the account with `null`:

```bash
curl --fail-with-body -X PATCH "$SMOL_CLOUD_URL/v1/machines/$MACHINE_ID/project" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"project": "globex"}'
```

The machine moves in one step with its branches, at any depth, that sat in the same project, and with the checkpoints and agent sessions of each. The answer is `200` with the machine and its new `project`. From then on, credentials limited to the old project no longer reach it, and those limited to the new one do.

A project that does not exist answers `404` with code `project_not_found`. A machine moved or deleted by another request meanwhile answers `409`: read it again and retry.

## Delete a project

```bash
curl --fail-with-body -X DELETE "$SMOL_CLOUD_URL/v1/projects/$PROJECT_ID" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN"
```

An empty project is deleted with `204`. One that still holds live machines answers `409`, `this project still holds live machines; move or delete them first`. Its checkpoints and agent sessions move under the account, and the project leaves every reach that named it, so a key limited to that project alone reaches no project afterwards. Revoke or limit such keys again.

## Projects or sub-organizations

Both let one account run machines for others:

- **Projects** live inside one account: one balance, one set of plan limits, and the account's owners and admins see every project. They need no particular plan.
- **A [sub-organization](/docs/cloud/organizations#sub-organizations)** is a separate account under yours, with its own people, keys, credentials and activity log, billed to the parent. It comes with an Enterprise contract. A key of the parent acts only in the parent's own account, so it does not see a sub-organization's machines or projects.

## Errors

| Status | Code | When |
|---|---|---|
| `400` | `bad_request` | A project name with other characters, starting or ending with `-` or `_`, or longer than 63 |
| `403` | `forbidden` | The credential lacks the scope the `detail` names, such as `project:write` |
| `403` | `limited_credential` | A limited credential asked for something of the account's, or a key that holds `project:write` was to be limited |
| `404` | `project_not_found` | A create or move named a project that does not exist or is outside the caller's reach |
| `404` | `not_found` | The machine or project id is outside the caller's reach, or does not exist |
| `409` | `project_name_taken` | Another project in the account has that name |
| `409` | `conflict` | The project still holds live machines, or the machine moved meanwhile |
| `409` | `project_gone` | The project a create or branch was landing in was deleted meanwhile |
| `422` | `unprocessable` | A project named `none`, or a name shaped like a project id |
| `422` | `project_required` | A credential limited to several projects created without naming one |

## Walkthrough: one key per customer

This is the shape for a service that runs machines for its customers: your backend holds one key that reaches everything, each customer gets a project, and each customer's key reaches only that project.

### 1. Create your backend's key

As an owner or admin, create a key in [API Keys](/console/keys) that is not limited and holds `project:write`, `machine:read`, `machine:create` and `machine:delete`, plus whatever else your backend does. Export it as `SMOL_CLOUD_TOKEN` on your server.

### 2. Create a project and a machine per customer

```bash
ACME_PROJECT=$(curl --fail-with-body -sS -X POST "$SMOL_CLOUD_URL/v1/projects" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "acme"}' | jq -r .id)

ACME_MACHINE=$(curl --fail-with-body -sS -X POST "$SMOL_CLOUD_URL/v1/machines" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "acme-1",
    "project": "acme",
    "source": {"type": "image", "reference": "alpine"},
    "resources": {"cpus": 1, "memoryMb": 256}
  }' | jq -r .id)

GLOBEX_PROJECT=$(curl --fail-with-body -sS -X POST "$SMOL_CLOUD_URL/v1/projects" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "globex"}' | jq -r .id)

GLOBEX_MACHINE=$(curl --fail-with-body -sS -X POST "$SMOL_CLOUD_URL/v1/machines" \
  -H "Authorization: Bearer $SMOL_CLOUD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "globex-1",
    "project": "globex",
    "source": {"type": "image", "reference": "alpine"},
    "resources": {"cpus": 1, "memoryMb": 256}
  }' | jq -r .id)
```

### 3. Create the customer's key

A person signed in as an owner or admin creates it, as [Limit a key to projects](#limit-a-key-to-projects) describes: in [API Keys](/console/keys), with reach limited to the `acme` project and the scopes the customer needs, here `machine:read`, `machine:exec` and `machine:files`. Your backend's key can [create it too](#create-a-limited-key-with-an-api-key) if it holds those scopes. Hand the key to the customer, who exports it:

```bash
export CUSTOMER_KEY="smk_customer_key_here"
```

### 4. Work in the machine with the customer's key

The customer's key sees one project and its machines:

```bash
curl --fail-with-body "$SMOL_CLOUD_URL/v1/projects" \
  -H "Authorization: Bearer $CUSTOMER_KEY"

curl --fail-with-body "$SMOL_CLOUD_URL/v1/machines" \
  -H "Authorization: Bearer $CUSTOMER_KEY"
```

It runs commands in its machine, which starts on the first exec:

```bash
curl --fail-with-body -X POST "$SMOL_CLOUD_URL/v1/machines/$ACME_MACHINE/exec" \
  -H "Authorization: Bearer $CUSTOMER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"command": ["sh", "-lc", "echo hello from acme"]}'
```

### 5. Check that other customers' machines are out of reach

```bash
curl -sS -o /dev/null -w '%{http_code}\n' "$SMOL_CLOUD_URL/v1/machines/$GLOBEX_MACHINE" \
  -H "Authorization: Bearer $CUSTOMER_KEY"
```

This prints `404`, the same as for a machine that was never created, and so do exec and file requests on it. `GET /v1/usage` with the customer's key answers `403` with code `limited_credential`.

### 6. Clean up

With your backend's key, delete the machines, then the empty projects:

```bash
for id in "$ACME_MACHINE" "$GLOBEX_MACHINE"; do
  curl --fail-with-body -X DELETE "$SMOL_CLOUD_URL/v1/machines/$id" \
    -H "Authorization: Bearer $SMOL_CLOUD_TOKEN"
done

for id in "$ACME_PROJECT" "$GLOBEX_PROJECT"; do
  curl --fail-with-body -X DELETE "$SMOL_CLOUD_URL/v1/projects/$id" \
    -H "Authorization: Bearer $SMOL_CLOUD_TOKEN"
done
```

Revoke the customer's key in [API Keys](/console/keys) once it has no project.
