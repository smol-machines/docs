---
title: GPU
---

# GPU

Local smolvm has two GPU paths for different workloads: Vulkan graphics through virtio-gpu, and CUDA compute on an NVIDIA GPU.

## Vulkan

The Vulkan path presents a paravirtualized GPU to the guest through virtio-gpu and Venus. It fits accelerated graphics workloads such as headless browsers, WebGL, and OpenGL ES through ANGLE.

How far that goes depends on the host. On an Apple M4 with v1.33.0, the guest's Vulkan device, compute shaders and offscreen rendering worked, and WebGL through headless Chromium did not: `getContext("webgl")` returned null, while `--screenshot` still exited 0 and wrote a PNG. To check a browser workload, ask the page for a WebGL context and do not rely on the exit code.

Vulkan support depends on the host graphics stack. It is not available on native Windows: the current release accepts `--gpu` there without effect, and the guest gets no `/dev/dri`.

Enable it with `--gpu`, `gpu = true` in a [Smolfile](/docs/introduction/concepts/smolfile), or `gpu: true` / `gpu=True` in the local SDK:

```bash
smolvm machine run --gpu --net --image alpine -- sh -c \
  "apk add -q mesa-vulkan-virtio vulkan-loader vulkan-tools && vulkaninfo --summary"
```

On macOS, the release bundles virglrenderer and MoltenVK. From v1.37.0 the Linux release bundles virglrenderer too, so a Linux host needs only the Vulkan driver for its GPU, with the libEGL, libgbm and libdrm that come with it; for example:

```bash
# Debian or Ubuntu
sudo apt install mesa-vulkan-drivers libegl1 libgbm1
```

The guest needs a Vulkan loader and the Venus virtio ICD, and on a glibc image it needs nothing set to find them. Mesa's ICD manifest is where the loader already looks, and smolvm bind-mounts its own Venus driver and pins the loader to it.

**Do not set `VK_ICD_FILENAMES`.** It overrides that pin, and because the manifest name is architecture specific (`virtio_icd.x86_64.json` against `virtio_icd.aarch64.json`) a hardcoded path breaks on the other architecture.

### Nix and NixOS hosts

libkrun loads virglrenderer at runtime rather than linking it, so the library has to be reachable by the dynamic loader.

The Nix package (`nix run github:smol-machines/smolvm`) installs the release tarball, which from v1.37.0 carries virglrenderer in the package's own library directory. A release before v1.37.0 did not carry it. A Nix install sets the package's own library path only, and NixOS has no system-wide loader cache to fall back on, so with such a release `--gpu` cannot find virglrenderer unless you put it on the path yourself:

```bash
export LD_LIBRARY_PATH="$(nix build --no-link --print-out-paths nixpkgs#virglrenderer)/lib:$(nix build --no-link --print-out-paths nixpkgs#libepoxy)/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

The host GL and Vulkan drivers must be visible too:

- **On NixOS**, append `/run/opengl-driver/lib` as well.
- **On a non-NixOS host**, wrap the command with [nixGL](https://github.com/nix-community/nixGL), for example `nixGL smolvm machine run --gpu ...`. nixGL alone is not enough, since its wrappers do not add virglrenderer.

Using the nixpkgs virglrenderer rather than the distribution's keeps it in one closure with the Mesa that nixGL provides, and nixpkgs ships a newer virglrenderer with Venus enabled than Debian does. This recipe was reported working on Debian 13 with an AMD GPU ([smolvm#907](https://github.com/smol-machines/smolvm/issues/907)).

From v1.37.0 the package's virglrenderer still needs the host GPU driver's
libEGL, libgbm and libdrm, which the package does not carry. On NixOS, put
`/run/opengl-driver/lib` on `LD_LIBRARY_PATH`, and on another host wrap the
command with nixGL.

### When virglrenderer is missing

Since v1.12.0 a `--gpu` start checks for `libvirglrenderer.so.1` and
`libepoxy.so.0` before the VM boots and fails with a message that names them:

```text
Linux Vulkan GPU support (--gpu) requires a compatible libvirglrenderer.so.1
and host Vulkan driver. Install virglrenderer plus your Mesa/Vulkan driver ...
```

Older releases died later, on the first GPU call, with
`symbol lookup error: ... libkrun.so: undefined symbol: virgl_set_debug_callback`.
That error is the same missing library, not a version mismatch inside the
bundled libraries.

### Debugging the GPU path

`SMOLVM_GPU_DEBUG=1` on the process that starts the machine keeps the boot
process's stderr in a `gpu-debug.log` beside the machine's console log, so
virglrenderer and MoltenVK errors are captured instead of discarded (Linux and
macOS). `--gpu-vram <MiB>` sets the GPU shared-memory region, default 4096; it
is ignored without `--gpu`.

## CUDA

From smolvm v1.47.0, `--cuda` gives one machine a virtual NVIDIA device. The guest sees NVIDIA character devices, and CUDA programs in it use NVIDIA's own driver libraries and `nvidia-smi`. The device is experimental:

```bash
smolvm machine run --cuda -I nvidia/cuda:12.8.1-base-ubuntu22.04 -- nvidia-smi -L
```

Use it only for workloads you trust, on a GPU set aside for them. The host's NVIDIA driver processes the guest's GPU commands, so the GPU is not isolated the way the machine's CPU, memory and files are.

### What the host needs

- Linux on x86-64 with KVM, kernel 6.2 or newer with Landlock enabled, and a user other than root that can open `/dev/kvm`
- One NVIDIA GPU
- The NVIDIA driver and `nvidia-smi` installed, on driver branch 620, or on branch 570 with an H100 SXM. Other branches are refused

smolvm's documentation names two tested combinations: an H100 SXM with driver 570.148.08, and an RTX 5070 Ti with driver 620.85.02.

macOS, Windows and Linux on arm64 refuse the flag with `use a Linux x86-64 device build with machine run --cuda and a trusted image`.

The first use copies the matching driver libraries into smolvm's data directory. Restart the machine after a driver update to pick up the new ones.

### Run a CUDA machine

`machine run --cuda` is the only way to make one. For a machine that keeps running, add `-d` and a new name:

```bash
smolvm machine run --cuda -d --name inference --cuda-vram-limit-mib 8192 \
  -I /absolute/path/to/image.tar -- /bin/your-server
smolvm machine exec --name inference -- nvidia-smi -L
```

- `--cuda-vram-limit-mib` caps the GPU memory the machine may allocate: a multiple of 1024, from 1024 to 262144, 6144 by default. It reserves nothing.
- A Smolfile's `cuda = true` does not grant the GPU by itself. Pass `--cuda` with `-s Smolfile`. A Smolfile with `init` steps is refused.
- The image needs glibc, which NVIDIA's libraries use, so an Alpine image does not work.
- A new machine starts with an empty compile cache. To keep compiled kernels between machines, mount a host directory at `~/.nv` in the guest.
- `machine create --cuda`, `--gpu` beside `--cuda`, `--unprivileged`, `--from`, packs, branches and portable checkpoints do not work with it, and the local HTTP API refuses `cuda` with `400`.

### Stop or pause a CUDA machine

`machine stop` loses GPU memory, and the next start runs the machine's command again, so save the application's state to disk first.

From v1.47.1 a pause keeps it. `machine pause` moves GPU memory into the machine's RAM and saves it with the rest, and `machine resume` needs `--cuda` to put it back:

```bash
smolvm machine pause --name inference
smolvm machine resume --cuda --name inference
```

smolvm documents this for driver branch 620, resumed on the same host. For a pause to work and resume:

- Make the machine from a registry image or a Docker save archive. One made from a rootfs directory cannot be paused.
- Give the machine enough RAM for a copy of its GPU memory.
- Do not update the NVIDIA driver or smolvm while the machine is paused. After either update, make a new machine before you pause, because a resume needs the driver files the machine was created with.

When something in the machine still holds the GPU, such as a monitoring tool, the pause is refused and the machine keeps running: close it and pause again. If a resume cannot restore GPU memory, resume again.

### Older releases and the SDKs

smolvm before v1.47.0 has no virtual device. Its `--cuda` is CUDA API remoting: libraries in the guest send each CUDA call to a process on the host that owns the GPU. It also runs on Windows, several machines can share one GPU, and a warm machine can be branched.

It has three limits:

- The guest has no `/dev/nvidia*` and no `nvidia-smi`.
- A CUDA call the libraries do not implement fails.
- Many small calls are slower than on the GPU directly.

The `smol` CLI and the SDKs use the engine of their own release, not the `smolvm` you installed, so `cuda` there is still API remoting in 1.46.4. smolvm v1.47.0 removed it. The [gpu-cuda](/docs/guides/skills/gpu-cuda) skill packet covers API remoting only.

::: warning Hosted cloud does not provide GPU machines
Everything on this page runs on your own host, never in smol cloud. Run smolvm on your own GPU host instead.

The cloud create API has no GPU resource fields, and the SDK does not send `resources.gpu`, `resources.gpuVramMib`, or `resources.cuda` to that backend, so setting them for a cloud machine has no effect. The embedded SDK target has Vulkan and CUDA API remoting, not the virtual NVIDIA device.
:::
