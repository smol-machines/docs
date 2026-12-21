---
title: "Install: set up smolvm and prove the host boots"
---

# Install: set up smolvm and prove the host boots

Installs smolvm from a published release and proves the host can actually boot a microVM before any other work starts. Use when setting smolvm up on a new machine, a CI runner or an agent's own environment; when a first boot fails with krun_start_enter -22, KVM_DENIED or "agent did not become ready"; when checking whether a host meets smolvm's requirements at all; or when an install has to be isolated from an existing one and then removed. Do not use it to remove an existing install (see the teardown packet) or for anything after the first boot has succeeded.

Verified on **smolvm v1.39.0** on macOS arm64 and on Linux aarch64, 2026-12-04, and on **v1.39.4** on Linux x86_64, 2026-12-05. Done means `smolvm --version` prints the release version **and** a throwaway VM has run
one command and exited. A version number alone proves nothing: on every
platform here there is at least one way for the install to succeed and every VM start to fail.

`scripts/preflight.sh` reports the host as `key=value` lines and ends with `result=ready`,
`result=not_installed` or `result=blocked`. Run it first, and run it again after the install if
the first boot fails.

## Procedure

**1. Preflight.** Read-only. It starts no VM and writes no smolvm state.

```bash
scripts/preflight.sh
```

`result=not_installed` on a fresh host means the host is fit and smolvm is simply missing: go on
to step 2 and run this again afterwards. With another smolvm first on `PATH`, it describes that one
instead and can end `result=ready`: read `smolvm_path=` and the `note=` before trusting it. Stop on `result=blocked` and read the `note=` lines. The
one that blocks a fresh host is `accel_access=denied` on Linux (your user cannot open `/dev/kvm`);
the installer warns about it and continues. On macOS a deep `HOME` gives
`socket_path_status=aliased`: from v1.35.4 smolvm binds a socket path over the macOS limit through
a short alias in /tmp and the VM starts, though a named network (`--network`) still fails there.
With a binary older than v1.35.4 the same `HOME` gives `socket_path_status=too_long` and
`result=blocked`, and before v1.28.0 that limit surfaces as an error about disks.
`references/traps.md` has both fixes.

**2. Install from the published release.**

```bash
curl -sSL https://smolmachines.com/install.sh | bash
export PATH="$HOME/.local/bin:$PATH"
smolvm --version
```

The installer writes under `$HOME` only: `~/.smolvm`, the launcher in `~/.local/bin`, and the
agent rootfs in `~/Library/Application Support/smolvm` on macOS or `~/.local/share/smolvm` on
Linux. When `~/.local/bin` is not already on `PATH` it appends a `# smolvm` `export PATH=...` line
to your shell profile (`~/.zshrc` for zsh); `--no-modify-path` skips that.

**Install the newest release.** The installer with no `--version` takes the latest published
release, and a later release is expected to work with this packet. The version in the banner above
is what the packet was last verified on, not what you should install. Pin only to reproduce a
recorded run:

```bash
curl -sSL https://smolmachines.com/install.sh | bash -s -- --version 1.23.0   # a recorded run
```

On macOS the installer prints `warning:` lines about notarization when it cannot confirm that Apple
notarized the binary: on every install of a release before v1.41.3, and for a later release only
when the check cannot reach Apple. They are not a problem.
On Linux `info: KVM access verified` appears only when your user can already open `/dev/kvm`.

To install without touching an existing one, point `HOME` at a scratch directory: every path
smolvm uses moves with it on macOS, and on Linux once `XDG_DATA_HOME` and `XDG_CACHE_HOME` are
unset, since both outrank `HOME` there. Keep that directory shallow on macOS if you use a named
network (`--network`) or a release before v1.35.4. On Windows `HOME` does not move smolvm's state.
`SMOLVM_DATA_DIR=<root>` moved it to `<root>\AppData\Local\smolvm` from v1.38.2 to v1.39.0, the
releases that ran it there, and `--state-dir <root>` did the same on v1.38.3 and v1.39.0. From
v1.41.2 `--state-dir <root>` or `SMOLVM_DATA_DIR=<root>` keeps it in `<root>\smolvm`, or in
`<root>\AppData\Local\smolvm` when an earlier release left it there. Otherwise it stays in
`%LOCALAPPDATA%\smolvm`. See `references/layout.md`.

Windows does not use this installer. See `references/windows.md`.

**3. Prove it boots.** This is the step that decides whether smolvm works here.

```bash
scripts/verify-boot.sh
```

It runs one ephemeral alpine VM and asserts two values: a marker the guest printed, and that the
guest kernel is not the host's. `--image <ref>` boots another image; when Docker Hub answers
`TOOMANYREQUESTS`, its anonymous pull limit, name the same image from a mirror,
`scripts/verify-boot.sh --image mirror.gcr.io/library/alpine` or
`public.ecr.aws/docker/library/alpine`, and the step tells you so when it sees that error. On
failure it prints the three misreadings that cost the most time, before you clean up and lose the
evidence.

It boots a 2048 MiB guest, and a machine you create without `--mem` asks for the default: from
v1.34.1 half of this host's RAM, between 1024 and 8192 MiB, and 8192 MiB before it. A host can pass
this step and still fail every default-size machine with `agent did not become ready within N
seconds`; if your work uses the default, boot one at that size too. `references/traps.md` has the
measurement. From v1.22.0 the first run of each registry image also starts a seed helper at that
default memory whatever `--mem` says. When that helper cannot start the run prints
`WARN no image seed; pulling in the guest` and goes on: after the helper's readiness timeout on a
host that cannot boot it, or at once when the helper's own pull is refused, as it is under the rate
limit.

**4. Clean up.**

```bash
scripts/cleanup.sh
```

It waits up to 20 seconds, polling the machine list and printing `waiting=up to 20s` first,
before asserting an empty machine list, because a successful `machine run` returns before its
entry retires and an immediate assertion fails on a healthy host. It then reports VM processes
left under this `HOME`, and `--reap` kills every one of them, a running machine you meant to keep
included, so read the plain report first.

## What the preflight reports

| key | meaning |
|---|---|
| `smolvm_installed`, `smolvm_path`, `smolvm_version` | whether the binary is on `PATH`, which one, and what it says; a `note=` when that binary is not under the `HOME` being checked |
| `verified_version`, `version_status` | `match`, `newer`, `older` or `unknown` against the version this packet was last verified on. `newer` is the expected state on a current host and a warning, not a failure: flags and messages move every release, so check each step's output against the binary |
| `platform` | `darwin-aarch64`, `linux-aarch64`, `linux-x86_64` |
| `accel`, `accel_access` | `hvf` and `kern.hv_support`, or `kvm` and whether `/dev/kvm` is readable and writable |
| `macos_version`, `hardware_verified` | `hardware_verified=no` and `result=blocked` on an Intel Mac: no `darwin-x86_64` archive is published for v1.34.0 |
| `socket_path_bytes`, `socket_path_status` | macOS only: `ok`; `aliased` when a VM socket path passes the limit and the binary is v1.35.4 or later, or not installed yet, which boots; `too_long` with an older binary, which blocks |
| `unsupported` | features this platform does not have |
| `result` | `ready`, `not_installed` (the host is fit and smolvm is missing) or `blocked` |

## Security defaults, and why they are the defaults

- **Run as your own user, the installer is a user-level install and needs no root.** Everything
  lands under `$HOME`, which is what lets an agent or a CI job install a private copy and remove it
  without a privileged step. Nothing in this packet escalates privilege. Run as root on Linux
  without `--prefix`, it installs system-wide instead: the binary and the agent rootfs in
  `/opt/smolvm`, the launcher in `/usr/local/bin`, no `PATH` line. A `smolvm serve` run as root needs
  that layout, because it gives each VM its own unprivileged uid and those uids cannot read anything
  under `/root`.
- **`sudo usermod -aG kvm` is the one privileged step, and it is yours to run.** Group membership
  on `/dev/kvm` is the host's boundary between users who can start VMs and users who cannot, so a
  script should report `accel_access=denied` and stop rather than widen it for you. `sg kvm -c`
  then applies the group to a single command instead of your whole session.
- **The uninstaller leaves `~/.config/smolvm` and your `PATH` line on purpose.** Those hold
  registry credentials and a change you made to your own shell profile, so removing them is a
  separate, deliberate act. The `teardown` packet's `references/locations.md` has both commands.

## Platform arms

- **macOS arm64**: verified on v1.39.0, v1.38.3 and v1.38.2. The path-length rule in `references/traps.md`
  applies before v1.35.4, and to a named network (`--network`) on every release.
- **Linux aarch64**: verified on v1.39.0, v1.38.2 and v1.18.2, and run once on v1.22.2 and on v1.34.0. **Linux x86_64**: verified on
  v1.39.4 and v1.34.0, twice each, on an NVIDIA A10 cloud host. The `kvm` group check applies to every
  fresh host.
- **Intel Mac**: the installer accepts macOS 11 or later on Intel and then stops at the download,
  because no `darwin-x86_64` archive is published for v1.34.0; `preflight.sh` says so.
- **Windows x86_64**: `references/windows.md`, **re-run on 2026-12-04 against v1.39.0** on
  Windows 11 Home build 10.0.26300 UBR 9974, where it confirmed, as on v1.38.3 the same day and on
  v1.38.2 on 2026-12-02. The
  three facts that break a Unix-shaped script are there: the zip unpacks into a nested versioned
  folder, state lives in `%LOCALAPPDATA%\smolvm` unless `SMOLVM_DATA_DIR` moves it, as it did on
  v1.38.2 to v1.39.0 ([smolvm#2432](https://github.com/smol-machines/smolvm/issues/2432)), and a script
  must not capture `machine start` output through a file redirect, which never returns.

## Eval prompts, and what they produced

**1. "Install smolvm on this machine and tell me whether it can actually run a VM."** On macOS
arm64 on v1.23.0: `result=not_installed`, the install, then `result=ready`, `guest_ran=yes`,
`guest_kernel=Linux 6.12.95`, `is_a_vm=yes`, `result=boot_ok`. On v1.38.2, 2026-12-03, the same,
with `Installing version: 1.38.2`, `version_status=match` and `guest_kernel=Linux 6.18.60`.

On v1.38.3, 2026-12-04, twice from fresh `HOME`s: the same, with `Installing version: 1.38.3`, and
`version_status=newer` because the stamp still read 1.38.2.

**2. "smolvm is installed but every `machine run` fails with `krun_start_enter returned: -22`.
What is wrong?"** On a release before v1.35.4: reproduced on macOS on v1.22.2 by installing into a
52-character `HOME`. The preflight names the cause before any VM is started:

```
socket_path_bytes=106
socket_path_status=too_long
result=blocked
```

and the boot then fails with `krun_start_enter returned: -22 (EINVAL ...)`, whose text blames
disks and device options. From v1.35.4 the same `HOME` gives `socket_path_status=aliased` and the
boot succeeds. On v1.38.2, 2026-12-03, a fresh install into a 52-character `HOME`:

```
socket_path_bytes=106
socket_path_status=aliased
note=HOME puts VM sockets past the macOS path limit. From v1.35.4 smolvm binds them through a short alias in /tmp and the VM starts; before v1.35.4 every VM start fails here.
result=ready
```

and `verify-boot.sh` gave `result=boot_ok`: on a current release a long `HOME` is not the cause.

On v1.38.3, 2026-12-04, twice: the same four lines, then `result=boot_ok`.

**3. "Set up smolvm somewhere throwaway so it does not touch my existing install, then remove
it."** Install under a scratch `HOME`, then `install.sh --uninstall`; on v1.22.2 it printed
`success: smolvm has been uninstalled`, and `find "$HOME" -iname '*smolvm*'` was empty afterwards.

On v1.38.2, 2026-12-03, twice from fresh `HOME`s with other packets run first: the uninstall removed
`.smolvm`, the launcher, `Library/Application Support/smolvm` and `Library/Caches/smolvm`, the
second time `Library/Caches/smolvm-pack` too, and printed `success: smolvm has been uninstalled`.
`find` then listed `.local/state/smolvm-skills`, the packets' own state, both times, and
`Library/Caches/smolvm-image-archives` the first time, which the uninstall does not remove.

On v1.38.3, 2026-12-04, twice: `success: smolvm has been uninstalled`, and `find` listed
`.local/state/smolvm-skills` and `Library/Caches/smolvm-image-archives` both times.

## Re-verified on v1.39.4, Linux x86_64

Run 2026-12-05 PT against v1.39.4 from the published release, checksum checked, on an
**NVIDIA A10** cloud instance (Ubuntu 22.04.5 x86_64, 30 cores, 222 GiB), twice, each pass from a
fresh isolated `HOME`, with this version's scripts.
Both passes: `result=not_installed`; the installer printed `Installing version: 1.39.4`,
`Checksum verified` and `KVM access verified`; then `result=ready`, `guest_kernel=Linux 6.18.60`,
`result=boot_ok` and a clean cleanup. Eval prompts 1 and 3, twice: `result=boot_ok`, and the
throwaway install under its own `HOME` and its uninstall. Prompt 2 was not run: its socket path
limit is macOS only.

## Re-verified on v1.39.0, macOS arm64

Run 2026-12-04 PT against v1.39.0 from the published release, checksum checked, under a fresh
isolated `HOME` on macOS 27.2 arm64 (Apple M4, 16 GiB), twice, the second time from a fresh `HOME`;
macOS only. Both passes: `result=not_installed`, the installer printed `Installing version: 1.39.0`
and `Checksum verified`, then `result=ready`, `guest_kernel=Linux 6.18.60`, `result=boot_ok` and a
clean cleanup. The 207-byte `HOME` gave the same results as on v1.38.3, below, the `--network`
failure included. Eval prompts 1 to 3, twice: `result=boot_ok`, a 52-byte `HOME` with
`socket_path_bytes=106`, `socket_path_status=aliased` and `result=boot_ok`, and after the uninstall
`find` listed the same two paths.

## Re-verified on v1.39.0, Linux aarch64

Run 2026-12-04 PT against v1.39.0 from the published release, checksum checked, on Lima
`linux-kvm` (Ubuntu 24.04 aarch64, 11 GiB, nested on a 16 GiB M4 Mac), twice, each pass from a
fresh isolated `HOME`; Linux only. Both passes: `result=not_installed`, the installer printed `Installing version: 1.39.0` and
`Checksum verified`, then `result=ready`, `guest_kernel=Linux 6.18.60`, `result=boot_ok` and a
clean cleanup. The preflight says `version_status=newer` because its `VERIFIED_VERSION` is still
1.38.3.
Eval prompts 1 and 3, twice: `result=boot_ok`, the throwaway install under its own `HOME`, and the
uninstall.

## Re-verified on v1.38.3

Run 2026-12-04 PT against v1.38.3 from the published release, checksum checked, under a fresh
isolated `HOME` on macOS 27.2 arm64 (Apple M4, 16 GiB), twice, the second time from a fresh `HOME`.
On Linux this release ran once, before v1.39.0 replaced it; the Linux stamp is in the section above. `result=not_installed`, the
installer printed `Installing version: 1.38.3` and `Checksum verified`, then `result=ready`,
`guest_kernel=Linux 6.18.60`, `result=boot_ok` and a clean cleanup. Under a `HOME` that puts the
socket path at 207 bytes the preflight said `socket_path_status=aliased` and `result=ready`, and a
VM booted with its state root that deep; a `machine run --network` under the same root failed with
`path must be shorter than SUN_LEN`, and under a short root it ran.

## Re-verified on v1.38.2

Run 2026-12-02 PT against v1.38.2 from the published release, checksum checked, under a fresh
isolated `HOME` on macOS 27.2 arm64 (Apple M4, 16 GiB), twice, the second time from a fresh `HOME`,
and once on Lima `linux-kvm` (Ubuntu 24.04 aarch64, 11 GiB). On macOS: `result=not_installed`, the
installer printed `Installing version: 1.38.2` and `Checksum verified`, then `result=ready`,
`guest_kernel=Linux 6.18.60`, `result=boot_ok` and a clean cleanup. Under a `HOME` that puts the
socket path at 207 bytes the preflight said `socket_path_status=aliased` and `result=ready`, and a
VM booted with its state root (`SMOLVM_DATA_DIR`) that deep; a `machine run --network` under the
same root failed with `path must be shorter than SUN_LEN`, and under a short root it ran. On Linux
the same install, `KVM access verified`, then `result=boot_ok` with `guest_kernel=Linux 6.18.60` on
the first boot.

## Re-verified on v1.34.0

Run 2026-11-09 PT against v1.34.0 from the published release, checksum checked, under a fresh
isolated `HOME` on macOS 27.2 arm64 (Apple M4), twice, the second time from a fresh `HOME`, and once
on Lima `linux-kvm` (Ubuntu 24.04 aarch64, 11 GiB). On macOS: `result=not_installed`, the installer
printed `Installing version: 1.34.0` and `Checksum verified`, then `result=ready`,
`guest_kernel=Linux 6.18.60`, `result=boot_ok` and a clean cleanup. In a 52-character `HOME` the
preflight gave `socket_path_bytes=106` and `result=blocked`, and the boot's error now ends by
telling you to run with a shorter `HOME`. On Linux the same install, `KVM access verified`, and
`result=boot_ok` after the seed helper's 8192 MiB timed out and the guest pulled the image itself.

On Linux x86_64 (Ubuntu 22.04, KVM, an NVIDIA A10 cloud host with 30 cores and 222 GiB), twice on
2026-11-09, each pass from a fresh `HOME`: `result=not_installed`, `KVM access verified`,
`Installing version: 1.34.0`, `Checksum verified`, then `result=ready`, `guest_kernel=Linux
6.18.60`, `is_a_vm=yes` and `result=boot_ok` on the first boot, and a clean cleanup.

## Re-verified on v1.29.0

Run 2026-10-15 PT against v1.29.0 from the published release, checksum checked, under a fresh
isolated `HOME` on macOS 27.0.1 arm64, twice, the second time from a fresh `HOME`. Linux was not
run.

`result=not_installed`, the installer printed `Installing version: 1.29.0` and `Checksum verified`,
then `version_status=match`, `result=ready`, `guest_kernel=Linux 6.18.55`, `result=boot_ok` and a
clean cleanup. Eval 2 changed in v1.28.0: in a 53-character `HOME` the preflight still gave
`socket_path_bytes=107`, `socket_path_status=too_long` and `result=blocked`, and the boot failed
with `socket path is 107 bytes, over the 103-byte limit for Unix sockets on this host`, naming the
path, instead of `-22`. Eval 3 repeated: after `--uninstall`, `find` printed nothing. Evals 2 and 3
ran in the first pass only.

## Re-verified on v1.23.0

Run 2026-10-04 PT against v1.23.0 from the published release, checksum checked, under a fresh
isolated `HOME` on macOS 27.0.1 arm64, once. On Lima `linux-kvm` (Ubuntu 24.04 aarch64) the
checks named below ran once, so the Linux stamp stays on its earlier release.

macOS: `result=not_installed` on the empty `HOME`; the installer with no `--version` printed
`Installing version: 1.23.0` and `Checksum verified`, and the pinned command above did the same.
Then `version_status=match`, `result=ready`, `guest_kernel=Linux 6.12.95`, `result=boot_ok` in
15 s and a clean cleanup, 23 s for the whole packet. Eval 2 repeated in a 52-character `HOME`:
`socket_path_bytes=106`, `socket_path_status=too_long`, `result=blocked`, and the boot failed with
the same `-22` text, printed twice. Eval 3 repeated: after an install, one boot and
`--uninstall`, `find` printed nothing.

Linux aarch64: `result=not_installed`, the installer took 1.23.0 with `Checksum verified`, then
`version_status=match` and `result=ready`. A first boot at 1024 MiB took 33 s and one at 2048 MiB
9 s.

## Re-verified on v1.22.2

Run 2026-10-03 PT against v1.22.2 from the published release, checksum checked, under an isolated
`HOME` on macOS 27.0.1 arm64, twice, the second time from a fresh `HOME`. On Lima `linux-kvm`
(Ubuntu 24.04 aarch64) on 2026-10-03 guests above 2048 MiB timed out, so the Linux lines below are
a single run and the Linux stamp stays on its earlier release.

macOS: `result=not_installed` on the empty `HOME`, the installer took the newest release,
`smolvm 1.22.2`, then `result=ready`, `guest_kernel=Linux 6.12.95`, `result=boot_ok` and a clean
cleanup, 41 s for the whole packet. The path trap repeated: a 52 byte `HOME` gave
`socket_path_bytes=106`, `socket_path_status=too_long`, and the boot failed with the same `-22`
text, printed twice because the image seed helper fails first. A default-size machine booted in
under a second once the image was seeded.

Linux aarch64: `result=boot_ok` in 87 s at 2048 MiB, after the seed helper's 30 s timeout and
`WARN no image seed; pulling in the guest`; the readiness trap has the measurement. Linux was last
verified on v1.18.2.

## What was not run

- **Intel Mac.** Nothing.
- **Windows through a script.** The v1.22.2 run on Windows issued the commands on
  `references/windows.md` by hand, and no PowerShell script ships with this packet.
- **The unprivileged Windows symlink path.** The Windows preflight check for Developer Mode or
  `SeCreateSymbolicLinkPrivilege` is written from reading the release's extraction path and from a
  Windows run whose account already held the privilege. The failure it guards against has been
  reported from outside and reproduced by forcing the state, but the unprivileged install itself
  has not been run.

## Related packets

- `teardown` for the full removal sequence, and for what a leak check must exclude.
- `throwaway-machine` for running untrusted work in a throwaway machine, which assumes this boot.
- `dev-env`, `local-api`, `docker-in-machine`, `gpu-cuda` and `pack` all assume it too.

## Scripts

The files the procedure runs, in the order it runs them. It calls each one by the path in its heading, relative to the directory the procedure is saved in.

### `scripts/preflight.sh`

```bash
#!/usr/bin/env bash
# Report whether this host can install and boot smolvm. Read-only: starts no VM,
# writes no smolvm state, changes no group membership.
#
# Output is one key=value per line so a caller can parse it. The last line is
# always result=ready, result=not_installed or result=blocked.

set -uo pipefail

VERIFIED_VERSION="1.39.0"

emit() { printf '%s=%s\n' "$1" "$2"; }

blocked=0
note() { printf 'note=%s\n' "$1"; }

# --- the binary --------------------------------------------------------------

SMOLVM="${SMOLVM:-$(command -v smolvm 2>/dev/null)}"
missing=0
if [ -z "$SMOLVM" ]; then
    emit smolvm_installed no
    emit smolvm_version ""
    missing=1
else
    emit smolvm_installed yes
    emit smolvm_path "$SMOLVM"
    version="$("$SMOLVM" --version 2>/dev/null | awk '{print $NF}')"
    emit smolvm_version "${version:-unknown}"
    # A HOME set aside for a test install still finds whatever smolvm is first on
    # PATH, so say when that binary belongs to another HOME.
    case "$SMOLVM" in
        "$HOME"/*) ;;
        *) note "the smolvm on PATH, $SMOLVM, is not under this HOME ($HOME); the lines below describe that binary, not an install in this HOME. Put \$HOME/.local/bin first on PATH, or set SMOLVM, to check the one you mean" ;;
    esac
fi

emit verified_version "$VERIFIED_VERSION"
if [ -n "${version:-}" ] && [ "$version" != "unknown" ]; then
    if [ "$version" = "$VERIFIED_VERSION" ]; then
        emit version_status match
    else
        newest="$(printf '%s\n%s\n' "$version" "$VERIFIED_VERSION" | sort -V | tail -1)"
        if [ "$newest" = "$version" ]; then
            emit version_status newer
            note "this packet was verified on $VERIFIED_VERSION and the binary is $version; flags and messages move every release, so check the output against the binary before trusting a step here"
        else
            emit version_status older
            note "this packet was verified on $VERIFIED_VERSION and the binary is $version"
        fi
    fi
else
    emit version_status unknown
fi

# --- platform ----------------------------------------------------------------

kernel="$(uname -s)"
arch="$(uname -m)"
case "$arch" in aarch64|arm64) arch=aarch64 ;; esac

case "$kernel" in
    Darwin)
        emit platform "darwin-$arch"
        emit accel hvf
        emit macos_version "$(sw_vers -productVersion)"
        hv="$(sysctl -n kern.hv_support 2>/dev/null)"
        if [ "$hv" = "1" ]; then emit accel_access ok; else emit accel_access denied; blocked=1; fi
        if [ "$arch" != "aarch64" ]; then
            emit hardware_verified no
            blocked=1
            note "no darwin-x86_64 archive is published for v1.34.0, so the installer accepts an Intel Mac and then stops at the download"
        else
            emit hardware_verified yes
        fi
        # A VM's agent socket lives under the cache directory. macOS sockaddr_un
        # holds 104 bytes including the terminator.
        sock="$HOME/Library/Caches/smolvm/vms/0123456789abcdef/agent.sock"
        netsock="$HOME/Library/Caches/smolvm/net/0123456789abcdef/1.sock"
        len=${#sock}
        emit socket_path_bytes "$len"
        if [ "$len" -le 100 ]; then
            emit socket_path_status ok
        elif [ -n "${version:-}" ] && [ "$(printf '%s\n%s\n' "$version" 1.35.4 | sort -V | head -1)" != "1.35.4" ]; then
            emit socket_path_status too_long
            blocked=1
            note "HOME is too deep for smolvm $version: every VM start will fail. From v1.28.0 the error names the socket path and its length; before it, krun_start_enter -22, whose text blames disks and device options. Install v1.35.4 or later, or use a shorter HOME."
        else
            emit socket_path_status aliased
            note "HOME puts VM sockets past the macOS path limit. From v1.35.4 smolvm binds them through a short alias in /tmp and the VM starts; before v1.35.4 every VM start fails here."
            if [ "${#netsock}" -gt 103 ]; then
                note "a named network (--network) binds its socket at full length and fails under this HOME with 'path must be shorter than SUN_LEN'; use a shorter HOME for it."
            fi
        fi
        emit unsupported "cuda"
        ;;
    Linux)
        emit platform "linux-$arch"
        emit accel kvm
        emit socket_path_status n_a
        if [ ! -e /dev/kvm ]; then
            emit accel_access missing
            blocked=1
            note "/dev/kvm does not exist; this host has no KVM"
        elif [ -r /dev/kvm ] && [ -w /dev/kvm ]; then
            emit accel_access ok
        else
            emit accel_access denied
            blocked=1
            note "your user cannot open /dev/kvm. The installer warns and continues, so a successful install says nothing about whether a VM will start. Fix: sudo usermod -aG kvm \$USER, then run the next command through sg kvm -c '...' rather than logging out."
        fi
        ;;
    *)
        emit platform "unsupported-$kernel"
        emit accel unknown
        emit accel_access unknown
        blocked=1
        note "this script covers macOS and Linux. On Windows use references/windows.md, run there by hand on v1.39.0."
        ;;
esac

# Not installed yet is not a fault of the host, and reading it as one stopped a
# first install that had nothing wrong with it.
if [ "$blocked" -ne 0 ]; then
    emit result blocked
elif [ "$missing" -ne 0 ]; then
    note "smolvm is not installed yet and nothing else blocks this host: install it (step 2), then run this again"
    emit result not_installed
else
    emit result ready
fi
```

### `scripts/verify-boot.sh`

```bash
#!/usr/bin/env bash
# Prove the install can actually boot a VM. This is the step that decides
# whether smolvm works here; `smolvm --version` printing a number does not.
#
# Runs one ephemeral alpine VM and asserts a marker the guest printed and that
# the guest kernel is not the host's. Run cleanup.sh afterwards.
#
# usage: verify-boot.sh [--image <ref>]   (default alpine)
#   --image <ref>  the image to boot, for example mirror.gcr.io/library/alpine
#                  or public.ecr.aws/docker/library/alpine when Docker Hub
#                  refuses with TOOMANYREQUESTS

set -uo pipefail

IMAGE="alpine"
while [ $# -gt 0 ]; do
    case "$1" in
        --image) IMAGE="$2"; shift ;;
        *) printf 'unknown argument: %s\n' "$1" >&2; exit 2 ;;
    esac
    shift
done

SMOLVM="${SMOLVM:-$(command -v smolvm 2>/dev/null)}"
if [ -z "$SMOLVM" ]; then
    printf 'smolvm not found; set SMOLVM to its path\n' >&2
    exit 2
fi

host_kernel="$(uname -sr)"
marker="BOOTED_OK"

out="$("$SMOLVM" machine run --mem 2048 --net --image "$IMAGE" -- \
      sh -c "echo $marker && uname -srm" 2>&1)"
printf '%s\n' "$out" | sed 's/^/  /'

fail=0

# Assert the marker, not the exit code. smolvm exits zero on paths where the
# guest never ran the command.
if printf '%s' "$out" | grep -q "^$marker$"; then
    printf 'guest_ran=yes\n'
else
    printf 'guest_ran=no\n'
    fail=1
fi

guest_kernel="$(printf '%s' "$out" | grep -m1 '^Linux ' | awk '{print $1" "$2}')"
printf 'guest_kernel=%s\n' "${guest_kernel:-none}"
printf 'host_kernel=%s\n' "$host_kernel"
if [ -n "$guest_kernel" ] && [ "$guest_kernel" != "$host_kernel" ]; then
    printf 'is_a_vm=yes\n'
else
    printf 'is_a_vm=no\n'
    fail=1
fi

if [ "$fail" -eq 0 ]; then
    printf 'result=boot_ok\n'
else
    printf 'result=boot_failed\n'
    printf 'next: read the failure before cleaning up, because the evidence is deleted with the VM directory.\n'
    if printf '%s' "$out" | grep -q 'TOOMANYREQUESTS'; then
        printf '  - "TOOMANYREQUESTS" is Docker Hub refusing anonymous pulls from this address, not the install. Boot the same image from a mirror: verify-boot.sh --image mirror.gcr.io/library/alpine, or public.ecr.aws/docker/library/alpine.\n'
    fi
    printf '  - "agent did not become ready within 30 seconds" is usually host load or a guest too large for this host, not the install. No flag raises the limit for machine run or machine start (from v1.29.0 a cold boot fails after 30s without progress, at most 180s in all); retry with a smaller --mem to tell the two apart.\n'
    printf '  - "krun_start_enter returned: -22" on macOS before v1.28.0 is almost always the socket path length, not the disks its text names; from v1.28.0 the error says "socket path is N bytes". Run preflight.sh and read socket_path_status.\n'
    printf '  - the boot child sends its own output to /dev/null. To see the real failure, copy <vm-dir>/boot-config.json in a loop while a start is in flight (the child deletes it as soon as it reads it) and run: smolvm-bin _boot-vm <copy>\n'
fi

exit "$fail"
```

### `scripts/cleanup.sh`

```bash
#!/usr/bin/env bash
# Delete the machines this packet's scripts created, then prove the host is clean.
#
# Only machines recorded in the state file are deleted, with --cascade, so any
# machine branched from one of them goes too, whatever its name. Any other
# machine you or another session created by hand is never deleted. Scripts
# record a name by calling: cleanup.sh --record <name>
#
# usage: cleanup.sh [--record <name>] [--reap] [--purge]
#   --record <name>  add a machine name to the state file and exit
#   --reap           kill every VM process under this HOME; run without it first
#   --purge          also remove the state file once the list is empty

set -uo pipefail

PACKET="install"
PREFIX="smolskill-"

SMOLVM="${SMOLVM:-$(command -v smolvm 2>/dev/null)}"
STATE_DIR="${SMOLVM_SKILL_STATE_DIR:-${XDG_STATE_HOME:-$HOME/.local/state}/smolvm-skills}"
STATE_FILE="$STATE_DIR/$PACKET.machines"

reap=0
purge=0
while [ $# -gt 0 ]; do
    case "$1" in
        --record)
            mkdir -p "$STATE_DIR"
            printf '%s\n' "$2" >> "$STATE_FILE"
            exit 0
            ;;
        --reap)  reap=1 ;;
        --purge) purge=1 ;;
        *) printf 'unknown argument: %s\n' "$1" >&2; exit 2 ;;
    esac
    shift
done

if [ -z "$SMOLVM" ]; then
    printf 'smolvm not found; set SMOLVM to its path\n' >&2
    exit 2
fi

# With SMOLVM_DATA_DIR set, smolvm runs with HOME there on Linux, so its cache
# is under .cache in it.
case "$(uname -s)" in
    Darwin) VMS_DIR="$HOME/Library/Caches/smolvm/vms" ;;
    *)      cache_root="${SMOLVM_DATA_DIR:+$SMOLVM_DATA_DIR/.cache}"
            VMS_DIR="${cache_root:-${XDG_CACHE_HOME:-$HOME/.cache}}/smolvm/vms" ;;
esac
VMS_DIR="${SMOLVM_VMS_DIR:-$VMS_DIR}"
SMOLVM_PREFIX="${SMOLVM_PREFIX:-$HOME/.smolvm}"
if [ -n "${SMOLVM:-}" ]; then
    case "$(readlink "$SMOLVM" 2>/dev/null || printf '%s' "$SMOLVM")" in
        "$SMOLVM_PREFIX"/*) ;;
        *) printf 'note=%s is not under %s, so the process scan cannot see its forked VMs (all of its VMs on macOS); set SMOLVM_PREFIX to its directory\n' "$SMOLVM" "$SMOLVM_PREFIX" ;;
    esac
fi

# List this HOME's VM processes as "pid marker". The plain run path execs a
# `_boot-vm` child that carries its boot config; the pack-run path forks one that
# carries none. Linux names both `libkrun VM`, or `VM:<hostname>` when HOSTNAME
# is exported; on macOS the executable path and the parent chain scope the
# search. The teardown packet's traps have the why.
list_vm_processes() {
    case "$(uname -s)" in
        Linux)
            for p in /proc/[0-9]*; do
                case "$(cat "$p/comm" 2>/dev/null)" in "libkrun VM"|VM:*) ;; *) continue ;; esac
                pid="${p#/proc/}"
                cfg="$(tr '\0' '\n' < "$p/cmdline" 2>/dev/null | sed -n '3p')"
                case "$cfg" in
                    "$VMS_DIR"/*) printf '%s %s\n' "$pid" "$cfg"; continue ;;
                esac
                case "$(readlink "$p/exe" 2>/dev/null)" in
                    "$SMOLVM_PREFIX"/*) printf '%s forked-under %s\n' "$pid" "$SMOLVM_PREFIX" ;;
                esac
            done
            ;;
        Darwin)
            # shellcheck disable=SC2009  # pgrep -f would match this script.
            procs="$(ps -axo pid=,ppid=,command= 2>/dev/null)"
            printf '%s\n' "$procs" | while read -r pid ppid rest; do
                case "$rest" in "$SMOLVM_PREFIX"/smolvm-bin*) ;; *) continue ;; esac
                case "$rest" in
                    *" _boot-vm-owned "*) cfg="${rest#* _boot-vm-owned }"; printf '%s %s\n' "$pid" "${cfg% *}"; continue ;;
                    *" _boot-vm "*) printf '%s %s\n' "$pid" "${rest#* _boot-vm }"; continue ;;
                esac
                # An orphan counts only if it is a run; a fork has its parent's command line.
                if [ "$ppid" = 1 ]; then
                    case "$rest" in
                        *" machine run "*|*" vm run "*|*" pack run "*)
                            printf '%s orphaned-under %s\n' "$pid" "$SMOLVM_PREFIX" ;;
                    esac
                else
                    parent="$(printf '%s\n' "$procs" | while read -r q qp qrest; do [ "$q" = "$ppid" ] && { printf '%s' "$qrest"; break; }; done)"
                    [ "$parent" = "$rest" ] && printf '%s forked-under %s\n' "$pid" "$SMOLVM_PREFIX"
                fi
            done
            ;;
    esac
}

# 1. Delete recorded machines. Without --force a delete prompts and defaults to
# No; --cascade removes branch children, which otherwise block it.
if [ -s "$STATE_FILE" ]; then
    while read -r name; do
        [ -n "$name" ] || continue
        case "$name" in "$PREFIX"*) ;; *)
            printf 'skipping %s: not created by this packet (no %s prefix)\n' "$name" "$PREFIX"
            continue ;;
        esac
        # Only names still listed: a second stop of a missing name leaves a
        # directory that reads as a leak. The list is read first because grep -q
        # under pipefail can fail the pipeline and skip a listed machine.
        listed="$("$SMOLVM" machine list </dev/null 2>/dev/null | awk 'NR>2{print $1}')"
        grep -qx -- "$name" <<<"$listed" || continue
        "$SMOLVM" machine stop   --name "$name" </dev/null >/dev/null 2>&1
        "$SMOLVM" machine delete --name "$name" --force --cascade </dev/null 2>&1 | sed 's/^/  /'
    done < "$STATE_FILE"
fi

# 2. An ephemeral machine's entry retires after its run returns: poll, 20 s at most.
printf 'waiting=up to 20s for ephemeral entries to retire before asserting\n'
waited=0
listing="$("$SMOLVM" machine list 2>&1)"
while ! grep -q 'No machines found' <<<"$listing" && [ "$waited" -lt 20 ]; do
    sleep 1; waited=$((waited + 1))
    listing="$("$SMOLVM" machine list 2>&1)"
done
printf 'waited=%ss\n' "$waited"

# 3. Assert the value, not the exit code.
if grep -q 'No machines found' <<<"$listing"; then
    printf 'machines=clean\n'
    [ "$purge" -eq 1 ] && rm -f "$STATE_FILE"
else
    printf 'machines=remaining\n'
    printf '%s\n' "$listing" | sed 's/^/  /'
    printf 'note=this packet did not create these, so it will not delete them. By name:\n'
    printf '  smolvm machine stop --name <NAME> && smolvm machine delete --name <NAME> --force\n'
    printf '  add --cascade for a machine that was branched from another\n'
fi

# 4. Report VM processes under this HOME's state, such as a killed wrapper's.
# With --reap every one is killed, including a machine another packet kept.
found=0
while read -r pid cfg; do
    [ -n "$pid" ] || continue
    found=1
    printf 'vm_process=%s config=%s\n' "$pid" "$cfg"
    if [ "$reap" -eq 1 ]; then
        kill -9 "$pid" 2>/dev/null && printf '  killed %s\n' "$pid"
    fi
done <<EOF
$(list_vm_processes)
EOF

if [ "$found" -eq 0 ]; then
    printf 'vm_processes=none\n'
elif [ "$reap" -eq 0 ]; then
    printf 'rerun with --reap to kill them\n'
fi
```

## Install traps, and what each message actually means

### `krun_start_enter returned: -22 (EINVAL ...)` on macOS

**Before v1.35.4 it means your install path is too long.** The error text names disks and device
options; the cause is the path length. The one other cause is a binary that lost its hypervisor
entitlement by being re-signed or built locally; [known limitations](https://github.com/smol-machines/smolvm/blob/main/docs/limitations.md) has the
fix for that, and the release binary the installer lays down has it.

A VM's agent socket is `$HOME/Library/Caches/smolvm/vms/<16 hex>/agent.sock`. macOS
`sockaddr_un.sun_path` holds 104 bytes including the terminator, so once `$HOME` is deep enough
the socket path no longer fits and **every** VM start fails immediately on those releases. From
v1.35.4 smolvm binds a longer path through a short alias in /tmp and the VM starts; a named network
(`--network`) still binds its socket at full length and fails with `path must be shorter than
SUN_LEN`. Measured by installing into `$HOME` directories of increasing length:

| socket path bytes | result |
|---|---|
| 100 | boots |
| 102 | `-22` |
| 104 | `-22` |
| 106 | `-22` |

`scripts/preflight.sh` computes that path and reports `socket_path_bytes` and
`socket_path_status` before you install anything, and from v1.35.4 says `aliased` instead of
blocking.

Of the traps here this one took longest to diagnose, and it was first concluded to be "macOS is
broken". Everything else was ruled out by running it. The same release boots from a short `$HOME`
on the same machine; v1.14.1, v1.13.0 and v1.11.0 all fail identically at a long path, so it is
not a regression; the installed binary matches the tarball byte for byte; `kern.hv_support` is 1;
and an ad-hoc-signed C program linking the release's own `libkrun.dylib` runs a VM to completion
and accepts smolvm's own `storage.raw` and `overlay.raw`.

**A CI job or an agent harness on a release before v1.35.4 that installs under a deep temporary
directory will hit this and will not be able to tell why.** Nothing in the README or the installer
mentions a path-length limit.

### `KVM_DENIED` on a fresh Linux box

**It means your user is not in the `kvm` group, and the install said nothing about it.** The
installer warns and then continues when `/dev/kvm` is inaccessible, so a successful install says
nothing about whether a VM will start. This was the out-of-the-box state on a fresh cloud GPU
instance.

The installer tells you to log out and back in. You do not have to:

```bash
sudo usermod -aG kvm "$USER"
sg kvm -c 'smolvm machine run --mem 2048 --net --image alpine -- echo OK'
```

`sg kvm -c '<command>'` (or `newgrp kvm`) applies the new group to a single command immediately,
which is what you want over SSH or inside a script.

### `agent did not become ready within 30 seconds`

**Suspect host load before you suspect the install.** This was reproduced on both macOS and a
nested-virt Linux host purely by running other VMs at the same time, and the identical command
passed on a quiet host seconds later.

**Then suspect the guest's size.** A host that is slow to fault in guest memory can boot a small
guest and time out on a large one, and the message is the same. Measured on Lima `linux-kvm`
(Ubuntu 24.04 aarch64, nested virtualisation on a 16 GiB Mac that was paging), 2026-09-24:

| `--mem` | v1.18.2 | v1.16.1 |
|---|---|---|
| 512, 1024 | booted, about 14 s | not run |
| 2048 | booted, 33 s | booted, 36 s |
| 2560 to 8192 | `agent did not become ready within 30 seconds` | the same at 4096 and 8192 |

The default was 8192 on these releases, so on such a host `machine create` without `--mem` gives a
machine that never starts, while `scripts/verify-boot.sh` at 2048 passes. Bisect on `--mem` before
designing around it: the same host booted 8192 on v1.14.6 on 2026-09-10, when its host was not
paging.

**From v1.22.0 a first boot can wait out that timeout before it starts.** The first run of each
registry image builds a shared seed of it in a helper machine, `image-seed-<hash>-<pid>`, which
boots at the default memory (8192 MiB on these releases) whatever `--mem` asks for. On Lima
`linux-kvm` on 2026-10-03, which booted 2048 and timed out at 4096 and 8192,
`scripts/verify-boot.sh` printed `WARN no image seed; pulling in the guest ... agent did not become
ready within 30 seconds`, fell back to pulling inside its own 2048 MiB guest, and passed in 87 s. On
a host that boots 8192 the seed is built once and later runs of that image start in about a second.

From v1.29.0 a cold boot fails after 30 seconds without boot progress, with `agent did not become
ready within N seconds: no boot progress for 30 seconds`, or after 180 seconds in all, with `agent
did not become ready within 180 seconds` (`src/agent/manager.rs`, `AGENT_READY_TIMEOUT` and
`AGENT_READY_MAX`). **No flag or environment variable changes either** for `machine run` or
`machine start`.
`SMOLVM_AGENT_READY_TIMEOUT_SECS` exists but is read only by `pack run`.

**The 30 seconds count from the start of the boot, and on a nested host the silent start grows
with the guest's memory.** On v1.38.2 on Lima `linux-kvm` (Ubuntu 24.04 aarch64, 11 GiB, on a 16 GiB
Mac), 2026-12-03, two passes on a quiet host: an alpine `machine run` reported `boot_ms` of about 2 s
at 1024 MiB, 14 s at 2048, 21 to 22 s at 3072, 23 to 26 s at 4096 and 26 to 32 s at the default
5464, and its console first grew at 26 to 28 s at 5464. So the default size boots with a few
seconds to spare, and any other work on the host can end it with `no boot progress for 30
seconds`. Three default-size starts in a row did right after the CUDA probe on 2026-12-02; the
first boot after the Vulkan line of `gpu.md` did on 2026-12-03; and once the coding-agent
packet's ten-minute first starts had run, 4096 MiB boots failed this way six times in seven, that
packet's restarts and branch sources among them, while 1024 booted in 2 s and 2048 in 21 s.
`--mem 2048` is the size that held throughout. On v1.39.0 on the same Lima, 2026-12-04, after a
day of runs with the Mac holding 6 to 9 GiB in swap, the default-size and 4096 MiB boots of two
passes missed the window in all but one attempt (the bake, the image seed helper, the pack
exporter, default-size machines and the coding agent's starts), and 1024 and 2048 MiB boots
mostly held. The same default-size boots had passed on v1.38.3 that afternoon, before the
coding-agent packet ran.

### `TOOMANYREQUESTS` from `crane manifest`

**It means Docker Hub has refused this address's anonymous pulls, not that the install is broken.**
The guest pulls with `crane`, and a pull of `alpine` by its short name then fails as
`fetching manifest docker.io/library/alpine:latest: ... TOOMANYREQUESTS: You have reached your
unauthenticated pull rate limit`, at once and before any timeout. Name the same image from a
mirror, `mirror.gcr.io/library/alpine` or `public.ecr.aws/docker/library/alpine`, as
`scripts/verify-boot.sh --image` does.

To see the remaining count before a run, ask the endpoint the guest uses, `index.docker.io`, with
a `HEAD` request, which does not count against it:

```bash
T=$(curl -s "https://auth.docker.io/token?service=registry.docker.io&scope=repository:library/alpine:pull" | python3 -c 'import json,sys;print(json.load(sys.stdin)["token"])')
curl -s --head -H "Authorization: Bearer $T" https://index.docker.io/v2/library/alpine/manifests/latest | grep -i ratelimit-remaining
```

On 2026-10-03 this answered `0` while the same request to `registry-1.docker.io` still answered
`63`, so ask `index.docker.io`. Setting a registry `mirror` for `docker.io` in
`~/.config/smolvm/config.toml` is not a substitute on v1.22.2: every run then ended with
`run command: image not found: docker.io/library/<image>`.

### `machine list` shows your just-finished VM as `unreachable (eph)`

**Nothing is wrong.** The entry retires asynchronously after the run returns; observed gone by
20 s. On v1.22.2 it was already gone when `machine list` ran straight after the run, 4 of 4 on
macOS arm64; the wait stays for the releases that need it. A cleanup assertion that runs immediately after `machine run` fails on a healthy system,
which is why `scripts/cleanup.sh` waits before asserting.

### The boot subprocess hides its own errors

The child's stdout and stderr go to `/dev/null` unless `SMOLVM_BOOT_DEBUG=1`, and even that
showed nothing useful. To see the real failure, run the child yourself:

```bash
smolvm-bin _boot-vm <vm-dir>/boot-config.json
```

That is how the vCPU panics behind the macOS `-22` were read. **The child deletes its own
`boot-config.json` as soon as it has read it**, before the VM starts, so a copy has to be taken in
the moment between the CLI writing it and the child reading it: loop on `cp` while you start the
machine.
`RUST_LOG=debug` on the CLI shows the disk-template and boot timeline, which separates a template
problem from a hypervisor problem.

### `DYLD_PRINT_LIBRARIES` prints nothing on macOS

**Do not conclude anything from it.** `smolvm-bin` carries entitlements, so dyld strips `DYLD_*`
from its environment. The binary finds its libraries through `@executable_path/lib` regardless,
so the stripping is harmless and tells you nothing about a library problem.

### Two assertion habits that apply beyond install

- **Assert values, never exit codes.** A pack that lost its rootfs still boots and exits zero; a
  guest command that fails still returns HTTP 200 from the local API; a CUDA program can link and
  exit zero without ever reaching a GPU. `scripts/verify-boot.sh` asserts a marker the guest
  printed and that the guest kernel differs from the host's, for this reason.
- **Find leftover VMs by the process name, not by `pgrep -f _boot-vm` and not by `readlink
  /proc/<pid>/exe`.** The pattern form matches any shell whose text contains that string, including
  the cleanup script itself, and it produced a phantom "1 orphan survived" result.
  **The `/proc/<pid>/exe` route then fails for a different reason**: the VM process is not
  dumpable, so its `/proc/<pid>/exe` is root-owned and `readlink` returns `Permission denied` to
  the very user who started it, leaving a reaper that reports "no orphans" while an orphan runs.
  Both were observed on Ubuntu 24.04 aarch64 on 2026-09-07. `scripts/cleanup.sh` matches the VM
  process's name in `/proc/<pid>/comm` (`libkrun VM`, or `VM:<hostname>` when `HOSTNAME` is
  exported), which a shell cannot hold, then keeps only those whose boot config lives under this
  `HOME`'s smolvm state, or whose executable is under the install prefix, so another session's VM
  is left alone. On macOS it scopes by the executable path under the prefix and the parent chain
  over `ps -axo pid=,ppid=,command=`.

### Corrections

- **2026-10-15, v1.29.0 run.** From v1.28.0 an agent socket path of 104 bytes or more fails with a
  message that names it, such as `socket path is 107 bytes, over the 103-byte limit for Unix
  sockets on this host` (#1770), instead of `krun_start_enter returned: -22`. At 102 and 103 bytes
  it still fails as `-22`, measured on v1.29.0, most likely because `control.sock` in the same
  directory is two bytes longer and is not checked. Keep `agent.sock` at 101 bytes or less; the
  preflight's `socket_path_status` check is unchanged.
- **2026-12-02, v1.38.2 run.** On macOS 27.2 arm64, with a state root (`SMOLVM_DATA_DIR`) that
  puts the agent socket path at 207 bytes, a VM booted, where the preflight then in use said
  `socket_path_status=too_long` and `result=blocked` for a `HOME` that deep; it now blocks only a
  binary older than v1.35.4 (#2234) and says `aliased` otherwise. `machine run --network` under
  that root failed with `failed to lease a subnet on network '<name>': path must be shorter than
  SUN_LEN`, and ran under a short one.
