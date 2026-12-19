English | [简体中文](Home-zh-CN)

# lg110-open-gpu: open-source GPU driver stack for the Loongson 7A2000 (LG110)

> Drive the LG110 GPU of the Loongson 7A2000 with "open-source kernel `gsgpu` + open-source userspace Mesa `lg1xx` + in-house `lg1xx_aco` instruction compiler", replacing the vendor's closed-source LoongGPU driver.
> **The only closed-source part kept in the whole stack = the CP firmware `lg100_cp.bin` (41.6KB)**, shipped with every data file of Loongson's firmware package, byte for byte. Its license allows unmodified redistribution on Linux (see [Firmware and licensing](#firmware-and-licensing)).

The code lives in the [lg110-open-gpu-rs repository](https://github.com/barrenechea/lg110-open-gpu-rs). This wiki holds the project's narrative documents.

## Pages

- [Known Issues](Known-Issues): machine localization and evidence for the six known defects
- [Demos](Demos): real-hardware verification tools (`GLSHIM.c`, `CORNER.c`, `SHOW.c`) and evidence images
- [DDX Route A result](DDX-Route-A-Result): the X / userspace-side checklist for Route C
- [Desktop X playbook (中文)](Desktop-X-Playbook-zh-CN)
- [T0 offscreen render result (中文)](T0-Render-Result-zh-CN)
- [glmark2 hardware run (中文)](glmark2-Hardware-Run-zh-CN)
- [Internal task board (中文)](Internal-Board-zh-CN)
- [Internal workspace README (中文)](Internal-README-zh-CN)
- [Wiki conventions](Wiki-Conventions): page naming, links and language sync for this wiki

Pages marked (中文) are in Chinese only for now.

## Origins

> It all started with a comment I saw on Bilibili one afternoon. It said: "Isn't writing drivers easy for AI? It can evolve decades in a single second."
> I believed it, and then I was shattered.
>
> I only wanted smoother window compositing for my desktop pet "Tangyuan", something to tinker with on the side, and it turned into this. AI is just like gambling: reverse engineering is addictive, know your limits.
>
> It hurts a lot. I hope people with the ability will continue this research.

### The bill (real cost of AI collaboration, as of 2026-09)

| Item | Value |
|---|---|
| DeepSeek cumulative spend | ¥5,862.56 CNY |
| API requests | 546,440 |
| Tokens | 59,410,560,000 (about 59.4 billion) |
| Other APIs | about 100 million tokens |

---

The repository is an export of an **intermediate research/engineering state**: real GPU submission works, and glmark2 already runs on the hardware (EGL surfaceless path, 100-206 fps in most scenes), but the image still has known defects (Y mirroring, some regions not drawn, IBO not implemented, etc., see [Known Issues](Known-Issues) for details). **This is not an out-of-the-box driver. Every defect has been machine-located and documented.**

The project's first discipline is **reproducibility**: every conclusion must give "command + sha256", and anything that cannot be explained is explicitly marked `UNVERIFIED` (see [Methodology](#methodology-reproducibility-discipline)).

## Project status (at export time 2026-09-15, honest version)

| ✅ Works | ❌ Does not work / known defects |
|---|---|
| Open-source `gsgpu` kernel module loads, CP firmware upload | Default framebuffer has **Y mirroring** (image upside down) |
| Dual-CTX winsys, **real submission** (submit seq increments, fence written back) | Default FB has **only some rows drawn** each frame (black bands in the viewport) |
| **FBO path renders fully correctly** (S4c control group GREEN) | **IBO (indexed draw) fetch not implemented** (falls back to vertex-sequence emission) |
| glmark2 800×600 runs on hardware, 100-206 fps (softpipe on the same machine 19-36, about **5-6×**) | Real mixed workloads trigger a **GPU fault 146 storm** (kernel names this process) |
| X11 bridge display + **self-proven lossless** (XVERIFY 147 frames × 470,000 pixels, all zero difference) | Texture sampling / line scenes render incorrectly |

## Architecture

```
 Application (glmark2 / GLES client)
   │  EGL (surfaceless / device platform)
   ▼
 Mesa lg1xx (Gallium driver, src/userspace/mesa-lg1xx)    ← open source, MIT
   + lg1xx_aco instruction compiler (in-house backend)    ← open source
   ▼
 winsys_shim_rs.c → lg1xx-capi → lg1xx-winsys (Rust)
   │  DRM ioctls
   ▼
 Kernel gsgpu (src/kernel, GPL-2.0)                       ← open source
   ▼
 LG110 GPU (7A2000)
   ▲
 CP firmware lg100_cp.bin (firmware/)                     ← Loongson binary, license allows verbatim redistribution
```

Companion parts: DDX `xf86-video-loongson` ([`bridge/ddx`](https://github.com/barrenechea/lg110-open-gpu-rs/tree/main/bridge/ddx), public MIT), libdrm-gsgpu glue ([`bridge/libdrm-gsgpu`](https://github.com/barrenechea/lg110-open-gpu-rs/tree/main/bridge/libdrm-gsgpu)), and [`demos/GLSHIM.c`](https://github.com/barrenechea/lg110-open-gpu-rs/blob/main/demos/GLSHIM.c), which puts any X11-EGL application onto the hardware.

The repository layout table is in the [repository README](https://github.com/barrenechea/lg110-open-gpu-rs#repository-layout).

## Quick start: demos/

- **`GLSHIM.c`**: the universal key. It puts **any** EGL application that links only X11 (such as the distribution's own glmark2) onto LG110 hardware rendering in place, and writes the result back into the X window so it is visible to the eye. Built-in `XVERIFY` same-frame byte check. See [Demos](Demos) for usage.
- **`CORNER.c`**: Y-mirror source discriminator: default FB vs FBO two-arm corner probe.
- **[`images/`](https://github.com/barrenechea/lg110-open-gpu-rs/tree/main/demos/images)**: `S4-defaultFB-y-mirror.png` vs `S4c-FBO-correct.png` (two paths of the same harness side by side), `sent-to-X-*.png` (actual hardware output), `window-capture-live.png`.

## Firmware and licensing

**[`firmware/lg100_cp.bin`](https://github.com/barrenechea/lg110-open-gpu-rs/blob/main/firmware/lg100_cp.bin)**
- sha256 `026f8de8bf47e8d539b0e2b30b01186961c6d4cc24a49e264f240f61a003031a` (in-service version from the distribution package `firmware-loongson-graphics 1.0.2-lnd25.1`, 41,600 bytes, **not modified in any way**)
- Install path: `/lib/firmware/loongson/lg100_cp.bin`, the name the open `gsgpu` driver requests ([`gsgpu_cp.c`](https://github.com/barrenechea/lg110-open-gpu-rs/blob/main/src/kernel/tree-stride2/gsgpu_cp.c)). Loongson's package installs it as `/lib/firmware/loonggpu/lg100_cp.bin` for the closed driver.
- Source: Loongson's `firmware-loongson-graphics_1.0.2-lnd25.1_loong64.deb` (sha256 `a04f0166df9d9849917b0281b88b90439cf64d7c2e2a5949b45ac46106253453`), mirrored by AOSC at `https://repo.aosc.io/aosc-repacks/loonggpu/` and pinned by AOSC's [build spec](https://github.com/AOSC-Dev/aosc-os-abbs/tree/stable/runtime-kernel/firmware-loongson-graphics/spec). `firmware/` holds every data file of that package byte for byte, flattened into one folder: `lg100_cp.bin` (byte-identical to the package's `lib/firmware/loonggpu/lg100_cp.bin`), `lg200_cp.bin` (for the `lg200` chip, which the open driver does not load), the licence (the package's `copyright` file, renamed) and the Debian changelog. The package's control files (`control`, `md5sums`, `postinst`) are not shipped. Gate G1 pins each file in the working tree and the git index.

**Basis for redistribution** ([`firmware/LOONGGPU-firmware-EULA.txt`](https://github.com/barrenechea/lg110-open-gpu-rs/blob/main/firmware/LOONGGPU-firmware-EULA.txt) is that package's `usr/share/doc/firmware-loongson-graphics/copyright`, verbatim. Its §2.1.2 Linux Exception, verbatim):

> "SOFTWARE designed exclusively for use on the Linux operating systems or other operating systems
> derived from the source code to these operating systems, **may be copied and redistributed**,
> provided that the binary files thereof are **not modified** in any way."

**Open question, `UNVERIFIED`:** §2.1.3 of the same licence says "No Separation of Components": the parts of the SOFTWARE "may not be separated ... nor otherwise used separately from the other parts". This repository ships every data file of the package so that no part is separated, but Loongson has not confirmed this reading. [loongson-community/discussions#77](https://github.com/loongson-community/discussions/issues/77) asks Loongson for a separate-component permission. Loongson said in January 2025 it would look into it, and no answer is recorded there.

The license map for the whole repository is the [License section of the README](https://github.com/barrenechea/lg110-open-gpu-rs#license).

> This export **does not contain** any vendor closed-source userspace driver (.so) or other proprietary parts. The pre-export self-check gate (closed-source boundary H1/H2) scanned 5114 large files under src/bridge, with **0** proprietary sha hits.

## Known issues (summary)

| # | Symptom | Attributed layer | Status |
|---|---|---|---|
| KI-1 | Image upside down (horse/model inverted) | Y inversion in the default FB render write layer | Machine-located (three independent criteria) |
| KI-2 | Only the middle part of the viewport has content, the rest are black bands | Viewport/scissor/coordinate transform layer | `UNVERIFIED` (two candidates) |
| KI-3 | Indexed draw does not work | IBO fetch not implemented, falls back to vertex sequence | Identified by the driver's own log |
| KI-4 | GPU fault 146 storm under heavy load | GPU fetch from a page table missing a valid PTE | Kernel names the process, reproducible |
| KI-5 | Crate texture fill incorrect | Texture sampling/row order layer | Confirmed by eye, not narrowed down |
| KI-6 | Line scenes incorrect | Rasterization/coordinate family | Not narrowed down |

**X11/Xorg has been proven not at fault by a same-frame byte check** (147/147 frames diffs=0). See [Known Issues §X](Known-Issues#x-x11xorg-not-at-fault-determination) for details.

## Methodology: reproducibility discipline

1. **Every conclusion = command + sha256**: assertions that cannot be reproduced do not go into conclusions.
2. **UNVERIFIED labeling system**: if it cannot be explained, write UNVERIFIED and do not pass it off as settled.
3. **Controlled experiments first**: FBO vs default FB (same harness, two arms), lg1xx vs softpipe (same machine, same size), bytes sent vs window display (XVERIFY).
4. The original text of the internal full tree's discipline is in [`docs/RULES.md`](https://github.com/barrenechea/lg110-open-gpu-rs/blob/main/docs/RULES.md).

## Build

The [development setup](https://github.com/barrenechea/lg110-open-gpu-rs/blob/main/build/recipes/dev-env/setup.sh) prepares the LoongArch cross toolchain and sysroot in `build/env/`. It builds Mesa and libdrm in `build/trees/`. Gallium uses the C++ `lg1xx_aco` compiler and calls the Rust winsys through a C shim for buffer management and command submission.

The commands and their prerequisites are in the [Build and verify section of the README](https://github.com/barrenechea/lg110-open-gpu-rs#build-and-verify).

The [push workflow](https://github.com/barrenechea/lg110-open-gpu-rs/blob/main/.github/workflows/ci.yml) runs the repository checks, Rust CI and both Mesa Rust probes. For A2 and H3, the [verification script](https://github.com/barrenechea/lg110-open-gpu-rs/blob/main/build/recipes/ci/verify.sh) fetches the reference libraries after the driver build.

Under LoongArch QEMU, the CORNER test in [`winsys-difftest`](https://github.com/barrenechea/lg110-open-gpu-rs/blob/main/rust/README.md#commands) runs only the offscreen framebuffer clears from case B with both the C and Rust winsys implementations. It compares command streams and CPU-backed buffers with GPU submission disabled. Checking the rendered pixels still requires [the hardware demo](Demos).

## Export scope statement

This export keeps only **core assets that cannot be recreated by others**: our source code (in-service kernel gsgpu tree / Mesa lg1xx driver / lg1xx_aco / DDX / libdrm-gsgpu glue / Mesa integration patch), **ISA truth tables and oracle golden targets**, key documents (Known Issues / demos manual / knowledge documents), the CP firmware, and verification tools (demos).

Removed under the principle of "things others can easily make themselves, and process data" (not part of this export): the bulk of `build/` (16G environment/toolchain), `evidence/` (25G task evidence store), `archive/` (7.3G), `retool/`, `vendor/proprietary/` (closed-source .so collection). **Process and iteration material**: 215 experimental patches and multiple kernel branch trees, the kwin upstream source tree and compositing analysis evidence, decompilation corpus (74M) and decode audit TSVs (93M), desktop pet/desktop operations process material, upstream reference packages (original libdrm/DDX packages can be obtained directly). **And all 1033 build artifacts** (.o/.ko/.so/ELF executables, .deb, Ghidra databases): this repository contains no executable binaries.

## Environment

- Hardware: Loongson 3A5000 + 7A2000 bridge chip (LG110 GPU)
- Kernel: 6.6.52-loong64
- Userspace: Mesa 26.3.0-devel (git-86158b8c74), glibc 2.36
- Display: the test bench X is an llvmpipe (softpipe) desktop. **This is exactly why `GLSHIM` exists** (on a software desktop DRI3 cannot reach the hardware directly, so a surfaceless path is needed as a detour, see [Demos](Demos))

## Acknowledgements

Loongson (hardware and CP firmware), the Mesa/Gallium community, glmark2, llvmpipe (software comparison stack).
