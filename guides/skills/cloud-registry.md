---
title: "Cloud Registry: Push an Artifact and Run a Machine from It"
---

# Cloud Registry: Push an Artifact and Run a Machine from It

Pulls a smolmachine artifact from the smol registry, pushes one into the account's own namespace, runs a cloud machine from the artifact that was pushed, and deletes the artifact again.

Use it when:

- a task needs a prebuilt artifact rather than an OCI image;
- deciding which tag or digest to deploy;
- a registry command reports it is not logged in while another one works;
- a pushed artifact has to go, because no `smol` verb deletes one.

Do not use it to create the artifact from a machine.

Verified on **smol v1.14.3** against `registry.smolmachines.com` and smolfleet API 0.1.0, macOS
26.6.2 arm64 client, on 2026-09-10. One pass cost **29 micros (USD 0.00003)** for 2
uptime-seconds. **Re-run on smol v1.32.4 on 2026-11-09, twice, without the push, and on v1.38.1
on 2026-12-02 with the push and a delete**: see Corrections.

Done means a machine is executing
code that came out of the registry write performed earlier in the same run, proven by reading a
value from inside it, and, once deleted, neither the tag nor the catalog lists the artifact.

**No `smol` verb deletes a pushed artifact.** `scripts/delete.sh` does, over the registry API
with a token that may delete. Read "Deleting a pushed artifact" before pushing anything.

## Procedure

**1. Preflight.** Read-only.

```bash
scripts/preflight.sh
```

It names your tenant namespace, reports the host architecture, and measures the registry verbs
that disagree with each other.

**2. Pull an artifact.** Reads on the `library` namespace need no credential.

```bash
scripts/pull.sh
scripts/pull.sh registry.smolmachines.com/library/alpine:3.20-linux-amd64 ./artifact.smolmachine
```

Tags come in two families: a plain tag such as `3.20` is a multi-arch index, and
`-<os>-<arch>` tags are the concrete builds. The suffix is the only visible architecture signal.

**3. Push into your own namespace.** No `smol registry login` is needed; the cloud API key
authenticates the write.

```bash
scripts/push.sh "registry.smolmachines.com/tenants/<tenant>/smolskill-pack:v1" \
  ./artifact.smolmachine --i-understand-this-stays-until-deleted
```

The script refuses without that flag, because what it writes stays in the account, in the
registry and in the catalog, until step 6 removes it. It prints the **manifest digest**, the
immutable handle to the build you pushed. One push makes two manifests: `v1` names an OCI index,
and its one child is that build, also tagged `v1-linux-amd64`. The catalog gains one entry, `v1`.

**4. Run a machine from what you pushed.** This is the step the packet exists for.

```bash
scripts/verify-registry.sh "tenants/<tenant>/smolskill-pack:v1"
```

```text
runs_from_artifact=ok (3.20.10)
guest_arch=ok (x86_64)
result=registry_ok
```

The version is read out of the guest's own `/etc/alpine-release`. That is the assertion: it
proves the machine is running the artifact that was pushed rather than a coincidentally named
image.

**5. Clean up.**

```bash
scripts/cleanup.sh --reap
```

The machine deletes normally and returns its settled bill. The artifact stays until step 6.

**6. Delete the artifact**, once nothing should run from it any more.

```bash
scripts/delete.sh "tenants/<tenant>/smolskill-pack" v1 --delete-this-artifact
```

It exchanges the key for a registry token that may delete in that one repository, reads the index
the tag names, deletes the index and then each build it lists, removes the tag's catalog entry,
and reads both back. Done is `tags_left=none`, `catalog_entries_left=0` and `result=deleted`.

On
2026-12-02 it ran end to end against production on a fresh push: `202` for the index, `202` for
the build, `204` for the catalog entry and `result=deleted`. Run again on the deleted artifact it
printed `tag=v1 http=404 (no manifest left)`, a `404` from the catalog and `result=deleted`, and a
`smol pack pull` of the tag then failed with `blob not found`.

## Deleting a pushed artifact

`smol pack` has create, push, pull and inspect. `smol registry` has ls, catalog, tags, login and
logout. **Neither can delete.** The registry can, over its own API, in three parts:

- **A registry token, not the API key.** Sent as the bearer itself, the API key gets
  `{"code":"UNSUPPORTED","message":"the operation is unsupported"}` under an HTTP 401 from every
  registry route, `GET /v2/` included. Exchanged at
  `https://api.smolmachines.com/v2/auth?service=registry.smolmachines.com&scope=repository:<repo>:pull,delete`,
  it becomes a token that may delete there. smol cloud grants `delete` to a key holding
  `machine:delete`, `registry:delete`, `image:delete` or `admin`.
- **The index first, then each build.** Made by hand, the build's delete came first and answered
  `405` `DENIED` while the `v1` index still listed it; the index's delete then answered `202`, and
  the build's, tried again, `202`. `delete.sh` takes the index first for that reason.
- **The catalog entry on its own.** `DELETE /v1/registry/machines?repo=<repo>&tag=v1` with the API
  key removes it (`204`). `v1-linux-amd64` never had one (`404` `no such machine`).

Afterwards both digests answer 404, the tag list is `{"tags":[]}`, the catalog is as it was before
the push, and `smol pack pull` of the tag fails with `blob not found`. Whether the registry also
frees the layer blob cannot be seen from outside. **Plan the name and reuse one tag across runs**
all the same: every push is storage in the account until it is deleted.

## Which reference resolves where

| Written as | Through | Resolves to |
|---|---|---|
| `alpine:3.20` | `smol cloud deploy` | `library/alpine` |
| `alpine:3.20` | the API's `{"type":"image"}` source | `library/alpine` |
| `library/alpine:3.20-linux-amd64` | either | the official artifact |
| `tenants/<tenant>/name:tag` | the API's `{"type":"smolmachine"}` source | your own artifact |

The `smolmachine` source needs an explicit `"arch"`, because the cloud serves `amd64` and the
client may not be that.

## Security defaults, and why they are the defaults

- **`push.sh` and `delete.sh` refuse without an explicit confirmation flag.** A write that
  outlives the run, and a delete that cannot be taken back, should not happen because a script was
  run with the wrong argument. `delete.sh` also refuses a repository outside `tenants/`.
- **The key and the registry token reach `curl` on stdin** (`curl -K -`), never in its arguments,
  where another process on the host could read them. The registry token is scoped to one
  repository.
- **The manifest digest is captured and printed**, because a tag can be moved and a digest cannot.
- **Nothing here logs in to the registry.** The ambient cloud key is enough for push and tags, so
  no second credential is stored on disk.
- **Cleanup deletes only machines this packet recorded.** It does not touch artifacts; that is
  `delete.sh`, one repository and tag at a time.

## Platform arms

- **macOS arm64 client**: verified. `smol pack inspect` read an `amd64` artifact on an `arm64`
  host on v1.32.4 and v1.38.1; on v1.14.3 it refused, so a Mac could push and deploy what it could
  not inspect.
- **Linux and Windows clients**: **not run.**

## What was not run

- **The console's registry page.** Deletion was exercised through `delete.sh` and by hand only.
- **`smol pack create`**, which builds an artifact from an image or a machine snapshot. This
  packet pulls one that already exists.
- **`smol pack inspect` on an `amd64` host.** On the arm64 Mac it read the `amd64` artifact.
- **The catalog endpoint.** `smol registry catalog` returns a registry 401 with a normal key.

## Corrections

### 2026-11-09, smol v1.32.4

**The push was not run.** The account used has no `smolskill-pack` repository yet (`smol
registry tags` answers `blob not found`), so a push would have created an artifact with no known
way to delete it then, rather than rewriting a tag that exists.

Step 4 ran instead against the library artifact,
`scripts/verify-registry.sh library/alpine:3.20-linux-amd64`, which gave `runs_from_artifact=ok
(3.20.10)`, `guest_arch=ok (x86_64)` and `result=registry_ok` for 865 micros. That proves the
`smolmachine` source and the deploy, not a write.

The preflight, both pulls (18512547 bytes), the refusal of `push.sh` without its flag and the
cleanup ran as written. These changed:

- `smol pack inspect` reads an `amd64` artifact on an arm64 Mac now. Against
  `registry.smolmachines.com/library/alpine:3.20-linux-amd64` it printed `Platform: linux/amd64`
  and the image. The preflight's note and the trap that it refuses are out of date.
- A local file passed to `smol pack inspect` fails with `invalid dns name` instead of a
  registry 401. It still takes a reference only.
- The `smolmachine` source no longer needs `"arch"`. A create without it was accepted and the
  record came back with `"arch":"amd64"`. Passing it is still harmless.
- A bare reference through `smol cloud deploy` resolves to the library now, as the API's does;
  see `cloud-machine`. The first row of the table above was out of date.

### 2026-12-02, smol v1.38.1

The preflight, both pulls (18512547 bytes), the refusal of `push.sh` without its flag, and
`verify-registry.sh library/alpine:3.20-linux-amd64` (`result=registry_ok`, 855 micros) ran
against production. `smol cloud deploy alpine:3.20` made a machine
whose source is `registry.smolmachines.com/library/alpine:3.20`, and `smol pack inspect` read the
`amd64` artifact on the arm64 Mac, so the table, the preflight's note and the inspect traps now say
so. `cleanup.sh` now reports a refused delete as `delete_failed=<id> http=<status>`; see
`cloud-machine`.

Later the same day the push ran: `push.sh` with its flag pushed `smolskill-pack:v1`, and
`verify-registry.sh` on it gave `runs_from_artifact=ok (3.20.10)`, `guest_arch=ok (x86_64)` and
`result=registry_ok` for 855 micros. The artifact was then deleted by hand, as "Deleting a pushed
artifact" describes, and the packet no longer says a push cannot be undone.

A second push was
deleted by `delete.sh` as published: without its flag it refused, and with it it gave
`result=deleted`, then `result=deleted` again on a rerun against the gone artifact.

`smol
registry tags tenants/<tenant>/smolskill-pack` fails with `first component 'tenants' doesn't look
like a registry hostname`; give it the host.

## Related packets

- `cloud-auth` for the credential and the `Registry` line that names your namespace.
- `cloud-machine` for the lifecycle, the create body and the leak check this reuses.

## Scripts

The files the procedure runs, in the order it runs them. It calls each one by the path in its heading, relative to the directory the procedure is saved in.

### `scripts/lib.sh`

```bash
# Shared by this packet's scripts. Sourced, not run.
# Never echoes the credential.
API="${SMOL_CLOUD_URL:-https://api.smolmachines.com}"
PREFIX="smolskill-"
STATE="${SMOLSKILL_STATE:-${XDG_STATE_HOME:-$HOME/.local/state}/smol-skills}"
mkdir -p "$STATE"
IDFILE="$STATE/cloud-machines.ids"

# The key reaches curl on stdin, never in its arguments, where another process
# on the host could read it.
authed() { printf 'header = "Authorization: Bearer %s"\n' "$SMOL_CLOUD_TOKEN" | curl -K - "$@"; }

api() { # api METHOD PATH [JSON_BODY]
  local method="$1" path="$2" body="${3:-}"
  if [ -n "$body" ]; then
    authed -sS -X "$method" --max-time 120 -H 'content-type: application/json' \
      -d "$body" "$API$path"
  else
    authed -sS -X "$method" --max-time 120 "$API$path"
  fi
}

jget() { python3 -c "import json,sys
try: d=json.load(sys.stdin)
except Exception: print(''); sys.exit(0)
for k in sys.argv[1].split('.'):
    if d is None: break
    d = d.get(k) if isinstance(d, dict) else None
print('' if d is None else d)" "$1"; }

require_token() {
  [ -n "${SMOL_CLOUD_TOKEN:-}" ] && return 0
  echo "credential=FAIL expected=SMOL_CLOUD_TOKEN set actual=unset"; echo "result=cannot_run"; exit 1
}

record() { echo "$1" >> "$IDFILE"; }   # only ids this packet created
```

### `scripts/preflight.sh`

```bash
#!/usr/bin/env bash
# Read-only. Pulls nothing, pushes nothing, creates no machine.
set -uo pipefail
. "$(dirname "$0")/lib.sh"
require_token
command -v smol >/dev/null 2>&1 || { echo "smol_installed=no"; echo "note=the registry verbs are CLI only"; echo "result=blocked"; exit 0; }
echo "smol_installed=yes"

ns=$(smol auth status 2>/dev/null | sed -n 's/^ *Registry *//p')
echo "namespace=${ns:-unknown}"
[ -n "$ns" ] || { echo "note=no Registry line in auth status; the credential is not resolving"; echo "result=blocked"; exit 0; }

echo "host_arch=$(uname -m)"
# The cloud runs amd64. smol v1.32.4 and v1.38.1 `pack inspect` read an amd64
# artifact on an arm64 host as well; v1.14.3 refused it.
case "$(uname -m)" in
  arm64|aarch64) echo "note=cloud guests are amd64; deploy and pack inspect both work on this host";;
esac

# These four verbs disagree about whether you are logged in. Measured without a
# pipe, because a pipe reports the exit status of the last command in it.
for v in ls catalog; do smol registry "$v" >/dev/null 2>&1; echo "registry_${v}_exit=$?"; done
echo "note=registry ls and catalog fail with only SMOL_CLOUD_TOKEN set, while pack push and registry tags succeed"

echo "result=ready"
```

### `scripts/pull.sh`

```bash
#!/usr/bin/env bash
# Pulls a .smolmachine artifact to a local file. Reads on the `library` namespace
# need no credential. Creates nothing on the account and bills nothing.
set -uo pipefail
REF="${1:-registry.smolmachines.com/library/alpine:3.20-linux-amd64}"
OUT="${2:-./artifact.smolmachine}"
command -v smol >/dev/null 2>&1 || { echo "smol_installed=no"; exit 1; }
out=$(smol pack pull "$REF" -o "$OUT" 2>&1); echo "$out" | sed 's/^/  /'
bytes=$(printf '%s' "$out" | sed -n 's/.*(\([0-9]*\) bytes).*/\1/p')
echo "artifact=$OUT bytes=${bytes:-unknown}"
printf '%s' "$out" | grep -q 'Pulled successfully' && echo "result=pulled" || { echo "result=pull_failed"; exit 1; }
```

### `scripts/push.sh`

```bash
#!/usr/bin/env bash
# Pushes a .smolmachine artifact into the account's namespace. What it writes stays
# in the account until scripts/delete.sh removes it. Refuses without confirmation.
set -uo pipefail
. "$(dirname "$0")/lib.sh"
require_token
REF="${1:-}"; FILE="${2:-}"; CONFIRM="${3:-}"
if [ -z "$REF" ] || [ -z "$FILE" ]; then
  echo "usage: push.sh <registry-reference> <file.smolmachine> --i-understand-this-stays-until-deleted"; exit 2
fi
if [ "$CONFIRM" != "--i-understand-this-stays-until-deleted" ]; then
  echo "refused=yes"
  echo "note=a pushed artifact stays in the registry and the catalog until scripts/delete.sh removes it; no smol verb deletes"
  echo "note=reuse one tag across runs rather than minting a new one; pass the confirmation flag to proceed"
  exit 2
fi
out=$(smol pack push "$REF" -f "$FILE" 2>&1); echo "$out" | sed 's/^/  /'
# The manifest digest is the immutable handle to the build that was pushed, and
# the CLI lists no digest afterwards. Capture it now.
echo "manifest=$(printf '%s' "$out" | sed -n 's/.*Manifest: *\(sha256:[0-9a-f]*\).*/\1/p')"
printf '%s' "$out" | grep -q 'Pushed successfully' && echo "result=pushed" || { echo "result=push_failed"; exit 1; }
```

### `scripts/verify-registry.sh`

```bash
#!/usr/bin/env bash
# Runs a cloud machine from an artifact in your namespace and asserts it is that
# artifact, by reading a value out of the guest rather than trusting the name.
set -uo pipefail
. "$(dirname "$0")/lib.sh"
require_token
REF="${1:-}"; EXPECT="${2:-3.20.10}"
[ -n "$REF" ] || { echo "usage: verify-registry.sh <tenants/<tenant>/name:tag> [expected-alpine-release]"; exit 2; }
fails=0
check() { if [ "$2" = "$3" ]; then echo "$1=ok ($3)"; else echo "$1=FAIL expected=$2 actual=$3"; fails=$((fails+1)); fi; }

NAME="${PREFIX}reg1"
# The smolmachine source needs an explicit arch: cloud guests are amd64 and the
# client may not be, so the artifact's arch cannot be inferred from this host.
body=$(printf '{"name":"%s","source":{"type":"smolmachine","reference":"%s","arch":"amd64"},"resources":{"cpus":1,"memoryMb":256},"network":{"mode":"open"}}' "$NAME" "$REF")
resp=$(api POST /v1/machines "$body")
id=$(printf '%s' "$resp" | jget id)
[ -n "$id" ] || { echo "created=FAIL response=$(printf '%s' "$resp" | head -c 200)"; exit 1; }
record "$id"; echo "machine_id=$id"
api POST "/v1/machines/$id/start" '{}' >/dev/null

deadline=$(( $(date +%s) + 120 ))
rel=""
while [ "$(date +%s)" -lt "$deadline" ]; do
  rel=$(api POST "/v1/machines/$id/exec" '{"command":["sh","-c","cat /etc/alpine-release"]}' | jget stdout | tr -d '\n')
  [ -n "$rel" ] && break
  sleep 3
done
check runs_from_artifact "$EXPECT" "$rel"
check guest_arch x86_64 "$(api POST "/v1/machines/$id/exec" '{"command":["sh","-c","uname -m"]}' | jget stdout | tr -d '\n')"
[ "$fails" -eq 0 ] && echo "result=registry_ok" || echo "result=registry_failed"
[ "$fails" -eq 0 ]
```

### `scripts/cleanup.sh`

```bash
#!/usr/bin/env bash
# Deletes only the machines this packet recorded, takes the settled bill from the
# delete, and proves both surfaces are clean. --reap also removes any machine
# carrying this packet's name prefix, for a run that threw before recording.
set -uo pipefail
. "$(dirname "$0")/lib.sh"
require_token
CEILING_MICROS="${SMOLSKILL_CEILING_MICROS:-1000000}"   # USD 1, asserted below

total=0
if [ -f "$IDFILE" ]; then
  keep=""
  # Newest first: a machine with a live branch answers 409 to its delete, so the
  # branch, recorded after it, has to go first.
  while read -r id; do
    [ -n "$id" ] || continue
    # ?includeUsage=true returns the settled bill. A mid-life /usage read is a
    # documented lower bound, so this is the only figure worth recording.
    resp=$(authed -sS -X DELETE --max-time 120 -w '\n%{http_code}' \
      "$API/v1/machines/$id?includeUsage=true")
    code="${resp##*$'\n'}"; resp="${resp%$'\n'*}"
    if [ "$code" != 200 ]; then
      echo "delete_failed=$id http=$code"; keep="$keep$id"$'\n'; continue
    fi
    micros=$(printf '%s' "$resp" | sed -n 's/.*"totalMicros":\([0-9]*\).*/\1/p')
    secs=$(printf '%s' "$resp" | sed -n 's/.*"totalUptimeSeconds":\([0-9]*\).*/\1/p')
    echo "deleted=$id uptime_s=${secs:-0} micros=${micros:-0}"
    total=$(( total + ${micros:-0} ))
  done < <(awk '{ l[NR] = $0 } END { for (i = NR; i > 0; i--) print l[i] }' "$IDFILE")
  # A failed delete stays recorded, so a second run retries it.
  if [ -n "$keep" ]; then printf '%s' "$keep" > "$IDFILE"; else rm -f "$IDFILE"; fi
fi
echo "settled_micros=$total"

if [ "${1:-}" = "--reap" ]; then
  api GET /v1/machines | python3 -c "
import json,sys
for m in json.load(sys.stdin):
    if (m.get('name') or '').startswith('$PREFIX'): print(m['id'])" | while read -r id; do
    [ -n "$id" ] || continue
    echo "reaped=$id"; api DELETE "/v1/machines/$id" >/dev/null
  done
fi

# Both surfaces, because the CLI list and the API list are different code paths.
left=$(api GET /v1/machines | python3 -c "
import json,sys
print(sum(1 for m in json.load(sys.stdin) if (m.get('name') or '').startswith('$PREFIX')))")
echo "api_prefix_machines_left=$left"
if command -v smol >/dev/null 2>&1; then
  smol cloud ls 2>/dev/null | grep -q "$PREFIX" && echo "cli_prefix_machines_left=some" || echo "cli_prefix_machines_left=0"
else
  echo "cli_prefix_machines_left=skipped"
fi

over=no; [ "$total" -gt "$CEILING_MICROS" ] && over=yes
echo "over_ceiling=$over (ceiling=${CEILING_MICROS} micros)"
[ "$left" -eq 0 ] && [ "$over" = no ] && [ -z "${keep:-}" ] && echo "result=clean" || echo "result=NOT_CLEAN"
[ "$left" -eq 0 ] && [ "$over" = no ] && [ -z "${keep:-}" ]
```

### `scripts/delete.sh`

```bash
#!/usr/bin/env bash
# Deletes an artifact this account pushed: the index a tag names, then each
# platform manifest it lists, then the tag's catalog entry, and proves that
# nothing of it is left. The API key and the registry token reach curl on
# stdin, never in its arguments.
set -uo pipefail
. "$(dirname "$0")/lib.sh"
require_token
REPO="${1:-}"; TAG="${2:-}"; CONFIRM="${3:-}"
REG="${SMOL_REGISTRY_URL:-https://registry.smolmachines.com}"
if [ -z "$REPO" ] || [ -z "$TAG" ]; then
  echo "usage: delete.sh <tenants/<tenant>/name> <tag> --delete-this-artifact"; exit 2
fi
case "$REPO" in
  tenants/*) ;;
  *) echo "refused=yes"; echo "note=only a repository under tenants/ can be this account's"; exit 2 ;;
esac
if [ "$CONFIRM" != "--delete-this-artifact" ]; then
  echo "refused=yes"
  echo "note=this deletes $REPO:$TAG and every platform build it lists; pass --delete-this-artifact to proceed"
  exit 2
fi

tmp=$(mktemp -d)
trap 'rm -rf "$tmp"' EXIT
key() { printf 'header = "Authorization: Bearer %s"\n' "$SMOL_CLOUD_TOKEN" | curl -K - -sS --max-time 60 "$@"; }

# The API key is not a registry token: sent as one, every registry call answers
# 401 UNSUPPORTED. Exchange it for a token scoped to this one repository.
tok=$(key "$API/v2/auth?service=registry.smolmachines.com&scope=repository:$REPO:pull,delete" | python3 -c '
import json, sys
try: d = json.load(sys.stdin)
except Exception: d = {}
print(d.get("token") or d.get("access_token") or "")')
[ -n "$tok" ] || { echo "delete_token=FAIL"; echo "result=cannot_run"; exit 1; }
echo "delete_token=ok"
reg() { printf 'header = "Authorization: Bearer %s"\n' "$tok" | curl -K - -sS --max-time 60 "$@"; }

ACCEPT='Accept: application/vnd.oci.image.index.v1+json, application/vnd.oci.image.manifest.v1+json'
code=$(reg -D "$tmp/head" -o "$tmp/top.json" -w '%{http_code}' -H "$ACCEPT" "$REG/v2/$REPO/manifests/$TAG")
top=$(tr -d '\r' < "$tmp/head" 2>/dev/null | sed -n 's/^[Dd]ocker-[Cc]ontent-[Dd]igest: *//p')
# A 404 means no manifest is left under the tag, as after an earlier partial
# run; the catalog entry and the proof below still apply.
case "$code" in
  200) [ -n "$top" ] || { echo "tag=$TAG http=200 without a digest"; echo "result=cannot_run"; exit 1; } ;;
  404) echo "tag=$TAG http=404 (no manifest left)"; top="" ;;
  *) echo "tag=$TAG http=$code"; echo "result=cannot_run"; exit 1 ;;
esac
kids=$(python3 -c '
import json, sys
try: d = json.load(open(sys.argv[1]))
except Exception: d = {}
print(" ".join(m["digest"] for m in d.get("manifests", []) if m.get("digest")))' "$tmp/top.json")
[ -z "$top" ] || echo "index=$top"
for k in $kids; do echo "child=$k"; done

# The index goes first: a platform manifest that an index still lists answers
# 405 DENIED, and 202 once the index is gone.
left=0
for d in $top $kids; do
  code=$(reg -o "$tmp/del.out" -w '%{http_code}' -X DELETE "$REG/v2/$REPO/manifests/$d")
  echo "delete_manifest=$d http=$code"
  [ "$code" = 202 ] || left=$((left+1))
done

# The catalog entry is a separate record, written by the push for the tag
# pushed. 404 means it had none. Kept while a manifest is left, so the
# artifact stays visible.
if [ "$left" -eq 0 ]; then
  code=$(key -o "$tmp/dereg.out" -w '%{http_code}' -X DELETE "$API/v1/registry/machines?repo=$REPO&tag=$TAG")
  echo "catalog_deregister=$TAG http=$code"
  case "$code" in 204|404) ;; *) left=$((left+1)) ;; esac
else
  echo "catalog_deregister=skipped (a manifest delete failed)"
fi

# Proof, read back rather than assumed: neither the tag nor its platform tags
# are listed, and the catalog has no entry for it.
tags=$(reg "$REG/v2/$REPO/tags/list" | python3 -c '
import json, sys
tag = sys.argv[1]
try: d = json.load(sys.stdin)
except Exception: print("unreadable"); sys.exit()
print(" ".join(t for t in (d.get("tags") or []) if t == tag or t.startswith(tag + "-")))' "$TAG")
echo "tags_left=${tags:-none}"
[ -z "$tags" ] || left=$((left+1))
n=$(key "$API/v1/registry/mine" | python3 -c '
import json, sys
repo, tag = sys.argv[1], sys.argv[2]
try: d = json.load(sys.stdin)
except Exception: print("unreadable"); sys.exit()
print(sum(1 for e in d if e.get("repo") == repo and e.get("tag") == tag))' "$REPO" "$TAG")
echo "catalog_entries_left=$n"
[ "$n" = 0 ] || left=$((left+1))

[ "$left" -eq 0 ] && echo "result=deleted" || echo "result=NOT_DELETED ($left left)"
[ "$left" -eq 0 ]
```

## Traps, with the observation behind each

Reproduced on smol v1.14.3 against `registry.smolmachines.com` on 2026-09-10 unless an item says
otherwise.

### The API key is not a registry token, and the 401 says the operation does not exist

`smol pack` has create, push, pull, inspect. `smol registry` has ls, catalog, tags, login,
logout. Neither deletes. A manifest delete sent with the API key as the bearer is refused:

```text
DELETE https://registry.smolmachines.com/v2/tenants/<tenant>/<name>/manifests/sha256:...
{"code":"UNSUPPORTED","message":"the operation is unsupported"}
http=401
```

The status says "authenticate" and the body says "this operation does not exist", and on
2026-12-02 `GET /v2/` with the key gave the same answer, so the body describes the credential, not
the delete. Exchange the key at `/v2/auth` for a registry token first; with it the delete is
answered, as "Deleting a pushed artifact" shows.

The push command's own closing line is *"Registered in your catalog"*: that entry is a second
record, removed by `DELETE /v1/registry/machines`, not by deleting the manifests.
**Plan the name, and reuse one tag across runs.**

### The registry verbs disagree about whether you are logged in

With only `SMOL_CLOUD_TOKEN` set, in the same shell, same second:

| Command | Result |
|---|---|
| `smol pack push` | **succeeds** |
| `smol registry tags` | **succeeds**, exit 0 |
| `smol registry ls` | `No registries configured. Log in with: smol registry login`, exit 0 |
| `smol registry catalog` | registry `401 UNAUTHORIZED`, exit 1 |

`ls` lists *stored credentials* and the push uses the ambient token, so this behaves as built,
but the wording tells you to perform a login you demonstrably do not need. **Do not conclude from
`registry ls` that a push will fail.**

### Measure exit codes without a pipe, and mind your shell

`smol registry catalog | head` reports `head`'s status, which is 0 while the command underneath
failed. Measured directly, `catalog` exits 1 and `tags` exits 0.

A second way to get this wrong, hit twice while writing this packet: **zsh does not word-split an
unquoted parameter and bash does.** `v="registry ls"; smol $v` runs `smol "registry ls"` in zsh,
one argument, and reports a usage error whose exit code has nothing to do with the registry. The
scripts here have a `bash` shebang for that reason.

### `smol pack inspect` takes a registry reference, not a local file

A local `.smolmachine` path is treated as a reference. On smol v1.38.1 `./artifact.smolmachine`
fails with `invalid dns name`, `artifact.smolmachine` with a bare registry `401 UNAUTHORIZED`, and
`../x` with `invalid reference` naming path traversal: a network error and a credential error
where the real problem is usage. Compare
`smol registry tags` on a missing repository, which correctly says `Error: blob not found: ...`.

### `smol pack inspect` on v1.14.3 refused an artifact whose architecture is not the host's

From an arm64 Mac against the amd64 artifact, on v1.14.3:

```text
invalid manifest: no linux/arm64 build available for this machine;
the registry has: linux/amd64
```

On v1.32.4 and v1.38.1 the same call against
`registry.smolmachines.com/library/alpine:3.20-linux-amd64` printed `Platform: linux/amd64` and the
image, so on a current Mac push, deploy and inspect all work.

### `smol registry tags` needs the registry host

`smol registry tags tenants/<tenant>/smolskill-pack` fails with `first component 'tenants' doesn't
look like a registry hostname`. Write `registry.smolmachines.com/tenants/<tenant>/smolskill-pack`,
as below. The API's `smolmachine` source and `verify-registry.sh` take the form without the host.

### Tags come in two families

```text
smol registry tags registry.smolmachines.com/library/alpine
3.20
3.20-linux-amd64
latest
latest-linux-amd64
```

A plain tag is a multi-arch index; `-<os>-<arch>` is a concrete build. The suffix is the only
visible architecture signal, and the catalog endpoint that might have told you more is
unavailable to a normal key.

### A bare reference resolves to `library/` through both the CLI and the API

On smol v1.38.1 `smol cloud deploy alpine:3.20` made a machine whose source is
`registry.smolmachines.com/library/alpine:3.20`, as the API's
`{"type":"image","reference":"alpine:3.20"}` does. On v1.14.3 the CLI resolved it under your
tenant namespace and got a 404.

### The `smolmachine` source needs an explicit arch

```json
{"source":{"type":"smolmachine","reference":"tenants/<tenant>/name:tag","arch":"amd64"}}
```

Cloud guests are `amd64`. The client may not be, so the artifact's architecture cannot be
inferred from the host that is making the call.

### Capture the manifest digest at push time

```text
Manifest: sha256:758bc14a6e65d4437a387d2cd2eced960c852966aa6361f6553fdd9a6a4e3026
```

A tag can be moved; a digest cannot. This is the build's digest, not the index's; nothing in the
CLI lists either afterwards, so the push output is the one moment the CLI offers it. `delete.sh`
reads both from the registry by tag.
