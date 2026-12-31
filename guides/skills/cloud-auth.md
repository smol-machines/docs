---
title: "Cloud Auth: Point an Agent at a Cloud Account and Prove It"
---

# Cloud Auth: Point an Agent at a Cloud Account and Prove It

Points the smol CLI and raw HTTP at a smol cloud account with an API key, and proves one authenticated call reaches it before any other work starts.

Use it when:

- setting an agent up against smol cloud for the first time;
- a call returns 401 and it is unclear whether the key, the tenant or the API is at fault;
- choosing between the SMOL_CLOUD_TOKEN environment variable and a persisted CLI config;
- checking which scopes a key carries before a task that needs one.

Do not use it to create an account or mint a key, which are human steps in the console, and do not use it to create or run machines, which later packets cover.

Verified on **smol v1.32.4** and **smolfleet API 0.1.0** (`apiVersion` 2), macOS 27.2 arm64,
against `https://api.smolmachines.com` on 2026-11-09, twice, each time from a fresh `HOME`; first
written on smol v1.14.3 on 2026-09-10. What the re-runs found changed is under Corrections, and the steps and traps are corrected to match.

Done means the account body reports
`status: active`, a machine list comes back as a list, and the CLI agrees with raw HTTP.

This is the first packet. Every other cloud packet assumes it has passed.

**A key is a human handover.** Accounts are created and keys are minted in the console by a
person, who hands the key to the agent. Nothing here creates either.

## Procedure

**1. Preflight.** Read-only: creates no machine, writes no config, bills nothing.

```bash
scripts/preflight.sh
```

It reports `key=value` lines and ends with `result=ready` or `result=blocked`. It checks the API
**before** presenting a credential, which is what separates the three failures that all look
alike from a 401: the API is unreachable, no credential is configured, or the key is bad.

**2. Give the CLI and the API a credential.** Two routes, and they are not interchangeable.

```bash
# Route A, the environment. Nothing is written to disk.
export SMOL_CLOUD_TOKEN="smk_..."

# Route B, persisted CLI config. Written to ~/.config/smolvm/config.toml, mode 600.
smol config set cloud.api_key smk_...
```

Route A is the one to prefer for an agent or a CI job: it leaves nothing behind and it is the
only route raw HTTP can use. **Route B does not reach `curl`**, so a packet that mixes CLI and
HTTP steps needs the environment variable regardless.

**3. Prove it.**

```bash
scripts/verify-auth.sh
```

```text
account_status=ok (active)
tenant_id=ok (present)
http_machine_list=ok (list of 0)
cli_machine_list=ok (reachable)
cli_auth_text=ok (Logged in)
result=auth_ok
```

Both surfaces are checked because the CLI and raw HTTP are different code paths. The account
body is asserted by value, because a well-formed key against a suspended tenant still returns a
200 from some routes.

**4. Read the scopes before planning the work.**

```bash
smol auth status
```

The `Access` line is the scope list and is the cheapest way to find out that a later task cannot
pass. The key this packet last ran with carries the five `machine:` scopes, `volume:create`,
`volume:read`, `volume:delete` and `usage:read`, and no admin scope; scopes are per key, so read
your own.

Over HTTP, `GET /v1/me` returns the same list as `scopes`, beside `subject`, `tenantId`,
`tenantName`, `tenantStatus` and `registryNamespace`. It answers any valid key, whatever its scopes:

```bash
printf 'header = "Authorization: Bearer %s"\n' "$SMOL_CLOUD_TOKEN" \
  | curl -sS -K - https://api.smolmachines.com/v1/me
```

There is no cleanup step. **This packet creates nothing on the account**, so nothing bills and
nothing has to be deleted. To undo route B, delete the `api_key` line under `[cloud]` in
`~/.config/smolvm/config.toml`, or the file. An empty value makes every cloud verb fail with
`API key is empty`, and there is no `smol config unset`.

## What the preflight reports

| key | meaning |
|---|---|
| `smol_installed`, `smol_version` | whether the CLI is on `PATH` and what it reports |
| `version_status` | `match`, `newer`, `older` or `unknown` against the version this packet was verified on |
| `api_reachable`, `api_version`, `api_nodes_ready` | from `/health`, the only route that answers without a key |
| `credential_source` | `env`, `cli_config` or `none` |
| `account_readable` | `yes` over HTTP, `via_cli` when the key is only in the CLI config |
| `tenant_status` | `active` or the tenant's real state |
| `result` | `ready` or `blocked` |

`version_status=newer` is a warning, not a failure. The CLI's flags and messages move every
release, so on a newer binary check each step's output against the binary before trusting the
text here.

## Security defaults, and why they are the defaults

- **`SMOL_CLOUD_TOKEN` is preferred because it writes nothing to disk.** An agent that is handed
  a key for one task should not leave it in a config file that outlives the task. When route B is
  used anyway, the CLI writes `~/.config/smolvm/config.toml` at mode 600, which is correct.
- **Nothing here prints the key**, and neither should anything built on it. Both scripts read the
  credential from the environment and never echo it, because a key reaches a transcript once and
  stays there. They hand it to `curl` on stdin, never in its arguments, where another process on
  the host could read it.
- **A key belongs in a mode-600 file outside every repository**, and the path is what gets handed
  around, not the value. Rotate it when the session that used it ends.
- **Read the `Access` line rather than assuming a scope.** A key that cannot do the task fails
  late and confusingly; the scope list costs one command.
- **A real route without a credential is a 401, and an unknown path is a 404** with a problem
  body naming the OpenAPI URL, with or without a key. `/health` and `/v1/pricing` answer without a
  key, and `/openapi.json` redirects to the spec without one.

## Platform arms

- **macOS arm64**: verified, both credential routes, on smol v1.14.3.
- **Linux and Windows**: **not run.** The HTTP half of this packet is `curl` and a URL and
  depends on nothing platform specific; the CLI half was not executed there.

## What was not run

- **`smol auth login`.** This packet authenticates with an API key and never drives a sign-in.
  See `references/traps.md` for why that command is not the account login its own hint suggests.
- **Account creation and key minting.** Human steps in the console, by design.
- **A suspended tenant.** `tenant_status` is asserted against `active` and the failure path was
  exercised with a malformed key, not with a real suspension, which cannot be provoked here.
- **Linux and Windows**, as above.

## Corrections

### 2026-12-29, smol v1.38.1

Checked against the live API without a key; the procedure was not re-run.

- A real route called without a key still answers `401` with code `unauthorized`. Its `detail` now
  says that no key was sent and names `https://smolmachines.com/auth.md`, and the CLI prints it.
- `https://api.smolmachines.com/openapi.json` answers `307` to
  `https://smolmachines.com/openapi.json`. It was a `404`.
- `GET /v1/pricing` answers without a key, so `/health` is not the only route that does.

### 2026-11-09, smol v1.32.4

Every step ran as written, with route A, and gave the outputs above. These changed:

- An unknown path is a 404 now, with or without a key. `GET /v1/nope`, `/v1/health`, `/` and
  `/openapi.json` on the API host answer `404` with a problem body whose `detail` is `no such
  endpoint; the API is described at https://smolmachines.com/openapi.json`. Only a real route
  without a key is a `401`. The traps and the line under security defaults now say so. `/health`
  is still the one route that answers without a key, so the preflight is unchanged.
- The generated OpenAPI lists 112 paths, not 44, still at `https://smolmachines.com/openapi.json`.
- A persisted CLI key wins over `SMOL_CLOUD_TOKEN`, and so does an empty one. With a valid
  token in the environment and a stale key in `~/.config/smolvm/config.toml`, `smol cloud ls` failed
  with `unknown API key`.

  After `smol config set cloud.api_key ""`, the undo step first given here, the file
  holds `api_key = ""` and every cloud verb fails with `Error: API key is empty`, whatever the
  environment holds; `smol config show` reports it as `(set)`. There is no `smol config unset`.

  To
  undo route B, delete the `api_key` line under `[cloud]` in that file, or the file; with the file
  gone the token in the environment worked again.
- Route B was run with a placeholder key only, to see where it is written (mode 600, as above)
  and what the preflight says (`credential_source=cli_config`, `account_readable=via_cli`,
  `result=blocked` for a key that does not work). A real key was not written to disk.
- Scopes are per key. The key used on this run carries `volume:create`, `volume:read`,
  `volume:delete` and `usage:read` as well as the five `machine:` scopes, so read the `Access` line
  for your own key rather than the list above.
- The preflight's stamp moves to 1.32.4.

### 2026-12-02, smol v1.38.1

Every step ran with route A against `https://api.smolmachines.com`; the preflight said
`version_status=newer` and `result=ready`. `verify-auth.sh` said `result=auth_ok` on 3 of 5 runs
and `cli_auth_text=FAIL` beside a working key on the other 2: smol 1.38.1 exits 101 with a panic
when the reader of its output closes the pipe first, as `grep -q` does on its first match, and
`pipefail` turned that into a failed check. The script now captures the output before matching it.

The logged-out hint names `smol config set cloud.api_key`, the 401 text ends `: Unauthorized`, and
the generated OpenAPI lists 140 paths.

### 2026-12-03, smolfleet API 0.1.0

`GET /v1/me` answered `200`, and its `scopes` listed the nine scopes the `Access` line shows for
the same key. A key holding only the five `machine:` scopes got `200` from it as well.

## Scripts

The files the procedure runs, in the order it runs them. It calls each one by the path in its heading, relative to the directory the procedure is saved in.

### `scripts/preflight.sh`

```bash
#!/usr/bin/env bash
# Reports whether this host can reach smol cloud and whether a credential works.
# Read-only: creates no machine, writes no config, bills nothing.
# Never prints the key. Every line is key=value; the last line is result=.
set -uo pipefail

VERIFIED_CLI="1.32.4"
VERIFIED_API="0.1.0"
API="${SMOL_CLOUD_URL:-https://api.smolmachines.com}"
# The key reaches curl on stdin, never in its arguments, where another process
# on the host could read it.
authed() { printf 'header = "Authorization: Bearer %s"\n' "$SMOL_CLOUD_TOKEN" | curl -K - "$@"; }
notes=()

# --- the CLI -----------------------------------------------------------------
if command -v smol >/dev/null 2>&1; then
  echo "smol_installed=yes"
  ver=$(smol --version 2>/dev/null | awk '{print $2}')
  echo "smol_version=${ver:-unknown}"
  if [ "$ver" = "$VERIFIED_CLI" ]; then echo "version_status=match"
  elif [ -z "$ver" ]; then echo "version_status=unknown"
  else
    # Sort tells us which side is newer without a version-compare dependency.
    newest=$(printf '%s\n%s\n' "$ver" "$VERIFIED_CLI" | sort -V | tail -1)
    [ "$newest" = "$VERIFIED_CLI" ] && echo "version_status=older" || echo "version_status=newer"
    notes+=("note=this packet was verified on smol $VERIFIED_CLI; check each step's output against your binary")
  fi
else
  echo "smol_installed=no"; echo "smol_version=none"; echo "version_status=unknown"
  notes+=("note=the smol CLI is not on PATH; the HTTP half of this packet still works")
fi
echo "verified_cli=$VERIFIED_CLI"

# --- the API, before any credential is presented ------------------------------
# /health answers without a key: it separates "the API is down" from
# "your key is wrong", which no status code on a 401-everything API can do.
health=$(curl -fsS --max-time 20 "$API/health" 2>/dev/null)
if [ -n "$health" ]; then
  echo "api_reachable=yes"
  echo "api_version=$(printf '%s' "$health" | sed -n 's/.*"version":"\([^"]*\)".*/\1/p')"
  echo "api_nodes_ready=$(printf '%s' "$health" | sed -n 's/.*"nodesReady":\([0-9]*\).*/\1/p')"
else
  echo "api_reachable=no"; echo "api_version=unknown"; echo "api_nodes_ready=0"
  notes+=("note=$API/health did not answer; this is the API or your network, not your key")
  printf '%s\n' "${notes[@]}"; echo "result=blocked"; exit 0
fi
echo "verified_api=$VERIFIED_API"

# --- the credential -----------------------------------------------------------
if [ -n "${SMOL_CLOUD_TOKEN:-}" ]; then
  echo "credential_source=env"
elif command -v smol >/dev/null 2>&1 &&
     smol config show 2>/dev/null | grep 'cloud.api_key' | grep -qv '(not set)'; then
  echo "credential_source=cli_config"
  notes+=("note=the key is persisted on disk; SMOL_CLOUD_TOKEN leaves nothing behind")
else
  echo "credential_source=none"
  notes+=("note=set SMOL_CLOUD_TOKEN, or run: smol config set cloud.api_key <key>")
  printf '%s\n' "${notes[@]}"; echo "result=blocked"; exit 0
fi

# Assert a value out of the account body, on whichever surface holds the key.
# A 200 alone does not prove the tenant is usable, and `smol auth status` cannot
# be gated on at all (see references/traps.md).
status=""
if [ -n "${SMOL_CLOUD_TOKEN:-}" ]; then
  acct=$(authed -fsS --max-time 25 "$API/v1/account" 2>/dev/null)
  if [ -n "$acct" ]; then
    echo "account_readable=yes"
    status=$(printf '%s' "$acct" | sed -n 's/.*"status":"\([^"]*\)".*/\1/p')
    echo "plan=$(printf '%s' "$acct" | sed -n 's/.*"name":"\([^"]*\)".*/\1/p')"
  else
    echo "account_readable=no"
    notes+=("note=the API answered /health but refused /v1/account; the key is wrong, expired or revoked")
  fi
else
  # The key is in the CLI config, so the HTTP half of this packet cannot use it.
  # Prove the credential through the CLI instead, by value and not by exit code.
  echo "account_readable=via_cli"
  status=$(smol auth status 2>/dev/null | sed -n 's/.*(tenant-[^,]*, \([a-z]*\)).*/\1/p')
  notes+=("note=the HTTP steps in this packet need SMOL_CLOUD_TOKEN as well; the CLI config is not read by curl")
fi
echo "tenant_status=${status:-unknown}"

[ "$status" = "active" ] || notes+=("note=the tenant is not active or could not be read; calls that create machines will refuse")

[ ${#notes[@]} -gt 0 ] && printf '%s\n' "${notes[@]}"
[ "$status" = "active" ] && echo "result=ready" || echo "result=blocked"
```

### `scripts/verify-auth.sh`

```bash
#!/usr/bin/env bash
# Proves the credential reaches the account on both surfaces.
# Read-only: creates no machine, bills nothing. Never prints the key.
# Each check prints ok or FAIL with what was expected; exit is non-zero if any failed.
set -uo pipefail

API="${SMOL_CLOUD_URL:-https://api.smolmachines.com}"
# The key reaches curl on stdin, never in its arguments, where another process
# on the host could read it.
authed() { printf 'header = "Authorization: Bearer %s"\n' "$SMOL_CLOUD_TOKEN" | curl -K - "$@"; }
fails=0
check() { # name expected actual
  if [ "$2" = "$3" ]; then echo "$1=ok ($3)"
  else echo "$1=FAIL expected=$2 actual=$3"; fails=$((fails+1)); fi
}

if [ -z "${SMOL_CLOUD_TOKEN:-}" ]; then
  echo "credential=FAIL expected=SMOL_CLOUD_TOKEN set actual=unset"
  echo "result=cannot_verify"; exit 1
fi

acct=$(authed -fsS --max-time 25 "$API/v1/account" 2>/dev/null)
check account_status active "$(printf '%s' "$acct" | sed -n 's/.*"status":"\([^"]*\)".*/\1/p')"

# A tenant id proves the body is this account's, not a generic 200.
tenant=$(printf '%s' "$acct" | sed -n 's/.*"tenantId":"\(tenant-[^"]*\)".*/\1/p')
[ -n "$tenant" ] && echo "tenant_id=ok (present)" || { echo "tenant_id=FAIL expected=tenant-... actual=absent"; fails=$((fails+1)); }

# The machine list is the call that a well-formed but dead key cannot satisfy.
# Assert it parses as a list, not that it is empty: the account may be in use.
list=$(authed -fsS --max-time 25 "$API/v1/machines" 2>/dev/null)
if printf '%s' "$list" | grep -q '^\['; then
  echo "http_machine_list=ok (list of $(printf '%s' "$list" | grep -o '"id"' | wc -l | tr -d ' '))"
else
  echo "http_machine_list=FAIL expected=a JSON array actual=${list:0:60}"; fails=$((fails+1))
fi

# The CLI is a different code path from raw HTTP and can disagree; check both.
if command -v smol >/dev/null 2>&1; then
  if smol cloud ls >/dev/null 2>&1; then echo "cli_machine_list=ok (reachable)"
  else echo "cli_machine_list=FAIL expected=exit 0 actual=exit 1"; fails=$((fails+1)); fi
  # Assert the text, never `smol auth status`'s exit code: it is 0 logged out. Capture it first:
  # smol can exit 101 when a pipe reader such as grep -q closes early, a false FAIL under pipefail.
  st="$(smol auth status 2>/dev/null)"
  case "$st" in
    *"Logged in"*) echo "cli_auth_text=ok (Logged in)" ;;
    *) echo "cli_auth_text=FAIL expected=Logged in actual=not logged in"; fails=$((fails+1)) ;;
  esac
else
  echo "cli_machine_list=skipped (smol not on PATH)"
  echo "cli_auth_text=skipped (smol not on PATH)"
fi

[ "$fails" -eq 0 ] && echo "result=auth_ok" || echo "result=auth_failed"
[ "$fails" -eq 0 ]
```

## Traps, with the observation behind each

Every item was reproduced on smol v1.14.3 against smolfleet API 0.1.0 on 2026-09-10 unless the
item says otherwise.

### `smol auth status` exits 0 when you are not logged in

It prints `Not logged in.` and a remediation hint, and returns 0. `smol cloud ls` exits 1 in the
same state. So a preflight shaped `smol auth status && run_the_job` walks straight into an
unauthenticated run.

```bash
smol auth status >/dev/null 2>&1; echo $?    # 0, logged out
smol cloud ls    >/dev/null 2>&1; echo $?    # 1, same state
```

**Gate on the text, or on `smol cloud ls`.** `verify-auth.sh` asserts the string `Logged in`
rather than the exit code, which is the general rule for this product: assert the value, never
the status.

Note the shape of the mistake, because it recurs. Capturing the exit code through a pipe
(`smol auth status | head -3; echo $?`) reports the exit code of `head`, which is 0 whatever the
CLI did. Redirect to a file and read `$?` from the command itself.

### `smol config show` lists keys that are not set, by name

```text
cloud.endpoint = (not set)
cloud.api_key  = (not set)
```

A script that greps the output for `cloud.api_key` matches the label and concludes a credential
exists on a host that has none. `preflight.sh` greps for the line and then excludes `(not set)`.

### The environment variable is `SMOL_CLOUD_TOKEN`, not `SMOL_API_KEY`

The CLI does not read `SMOL_API_KEY`. With it set and nothing else configured, every cloud verb
fails as if no credential were present:

```text
smol cloud ls
Error: list machines: not authenticated (401 Unauthorized): no API key was sent. See https://smolmachines.com/auth.md for how to get one, then send it as `Authorization: Bearer <key>`. Run `smol auth login` to re-authenticate.
```

The page it names is the right one; the command does not fix it. See the next item.

### `smol auth login` is not the account login its own hint advertises

`smol auth status` says `Log in with your account: smol auth login`, and
`smol auth login --help` describes itself as *"Log in to a registry"*, taking only `--registry`,
`--token`, `--token-stdin` and `--no-browser`. For a cloud API credential the routes are
`SMOL_CLOUD_TOKEN` or `smol config set cloud.api_key`. The logged-out hint now also names
`smol config set cloud.api_key`; nothing names `SMOL_CLOUD_TOKEN`.

### A persisted CLI key does not reach `curl`

`smol config set cloud.api_key` writes `~/.config/smolvm/config.toml` (mode 600, and note the
directory is `smolvm`, shared with the local engine). Nothing reads that file except the CLI, so
a procedure that mixes CLI and HTTP steps needs `SMOL_CLOUD_TOKEN` as well. `preflight.sh`
reports `account_readable=via_cli` in that state and says so rather than reporting a bad key.

### An unknown path is a 404, and a real route without a key is a 401

`GET /v1/nope` returns 404, with or without a key, and a problem body whose `detail` is `no such
endpoint; the API is described at https://smolmachines.com/openapi.json`. `GET /v1/machines`
without a key returns 401 with a `detail` that starts `no API key was sent`, and with a key the API
does not know, `unknown API key`. So a 401 says the route exists and the
credential is missing or wrong, and a 404 says the path is not a route.

### `/health` answers without a key, and it is the best preflight available

```text
curl -fsS https://api.smolmachines.com/health
{"clusterId":"...","version":"0.1.0","apiVersion":2,
 "capabilities":["machine.branch","machine.branch_batch","machine.branch_source_continues",
                 "machine.lineage","machine.portable_checkpoint"],
 "nodesTotal":4,"nodesReady":4,"groupsTotal":0,"poolsTotal":0,"uptimeSecs":92947}
```

An unknown path such as `/v1/health` or `/` is a 404 with a problem body, and a real route such as
`/v1/machines` is a 401. Because `/health` answers without a credential, it is what lets a preflight say "the API
is reachable and your key is wrong" instead of "something returned 401".

Two cautions on reading it. **An advertised capability is not a working one**: the list above is
what the cluster reports, not what has been exercised. And `uptimeSecs` is the cluster's, so a
low value means a recent deployment, which is a reason to re-verify rather than trust a stamp.

### The generated OpenAPI is on the website host, and the API host redirects to it

`https://smolmachines.com/openapi.json` returns 200. `https://api.smolmachines.com/openapi.json`
answers `307` to that address, with or without a key, so `curl` needs `-L` to follow it.

### Scopes are visible and worth reading first

```text
Access     machine:create, machine:read, machine:exec, machine:files, machine:delete, volume:create, volume:read, volume:delete, usage:read
```

The key behind this packet's last run has no admin scope. A task that needs one of
those fails at the call, not at authentication, so the scope list is the cheapest early warning.
