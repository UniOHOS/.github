**English** | [简体中文](https://github.com/UniOHOS/.github/blob/main/profile/README.zh-CN.md)

<p align="center">
  <img src="https://raw.githubusercontent.com/UniOHOS/.github/main/brand/logo.svg" width="88" height="88" alt="UniOHOS Emblem" />
</p>

<h1 align="center">UniOHOS</h1>

<p align="center">
  <strong>Open-Source Community for OpenHarmony Ecosystem Porting & Multi-Platform Hardware Adaptation</strong>
</p>

<p align="center">
  <a href="https://uniohos.github.io/docs/">Documentation</a> |
  <a href="https://github.com/UniOHOS/devices">Supported Devices</a> |
  <a href="https://github.com/UniOHOS-Devices">UniOHOS-Devices</a> |
  <a href="https://github.com/UniOHOS/.github/blob/main/LEGAL.md">Compliance Policy</a> |
  <a href="https://github.com/UniOHOS/.github/blob/main/DEVICE-GUIDELINES.md">Porting Guidelines</a>
</p>

> **Early Development & Compliance**: UniOHOS is under active development and interfaces may change. Public repositories contain source code, recipes, and documentation only (no proprietary firmware or prebuilt commercial images); see [`LEGAL.md`](https://github.com/UniOHOS/.github/blob/main/LEGAL.md) for full compliance and non-affiliation terms.

---

## 1. Scope & Dual-Organization Structure

**UniOHOS** develops open-source hardware adaptation layers (`VDI`/`HDI` display, audio, and media interfaces, Linux 6.x GKI-compatible kernel patch stacks, in-process GPU bridges, and low-overhead container tooling) for porting **OpenHarmony** across ARM64 and x86_64 devices. Target platforms (including Xiaomi `XRING`, HiSilicon `Kirin`, Qualcomm `Snapdragon`, MediaTek `Dimensity`, and Rockchip) can either reuse local device-owned firmware without redistribution or run open-source drivers and firmware.

To keep core platform code separate from device-specific maintenance, repositories are split across two GitHub organizations:

1. **[`UniOHOS`](https://github.com/UniOHOS) (Core Platform — 8 Repositories)**: Cross-silicon runtime, graphical recovery engine, declarative build tooling, GKI kernel verification SDK, device registry, optional multi-license plugin collection, documentation portal, and community policies.
2. **[`UniOHOS-Devices`](https://github.com/UniOHOS-Devices) (Silicon & Device Porting)**: Per-silicon userspace hardware adaptation (`<vendor>-<soc>-bsp`, `Apache-2.0`) and pure-source kernel/DeviceTree (`<vendor>-<soc>-kernel`, `GPL-2.0-only`) repositories managed by dedicated silicon teams. Multiple devices sharing one SoC share a single `bsp` (using `profiles/<vendor>/<codename>/`) and a single `kernel` repository on `main`.

---

## 2. System Build Directions

| Dimension | Approach A: Pure Open-Source OpenHarmony Base | Approach B: Local BYOF Firmware Synthesis |
| :--- | :--- | :--- |
| **System Source** | Built directly on upstream open-source `OpenHarmony` (`Apache-2.0`) as a base system for early bring-up and open driver development. Specification CLI lives in [`UniOHOS/builder`](https://github.com/UniOHOS/builder); automated build recipes and CI preview builds are tracked on the roadmap. | Synthesized **locally on the user's computer** by combining read-only firmware partitions from the user's own unlocked device (**BYOF**, Bring Your Own Firmware) with UniOHOS open-source adaptation layers via [`UniOHOS/builder`](https://github.com/UniOHOS/builder). |
| **Distribution Policy** | **100% Open Source (`Apache-2.0`)**, built from public sources with zero proprietary binaries. | **Zero proprietary firmware hosted by UniOHOS**. Only open-source tooling and declarative `device.yaml` manifests are published. |
| **Target Use Case** | Early boot bring-up, kernel verification, DRM/KMS display, open-source Mesa graphics (`PanVK` / `Turnip`), and open firmware/driver development. | Full hardware enablement for `OpenHarmony / HarmonyOS` ports reusing local device firmware (GPU bridge, VPU/NPU/ISP/RIL Sidecar, and `AnCo` Android compatibility container). |

---

## 3. Repository Overview

| Repository | License | Role |
| :--- | :--- | :--- |
| [`UniOHOS/.github`](https://github.com/UniOHOS/.github) | `MIT` | Organization frontpage, compliance policy, porting guidelines, brand assets, templates, and shared CI. |
| [`UniOHOS/docs`](https://github.com/UniOHOS/docs) | `CC-BY-4.0` | Bilingual VitePress documentation portal, porting guide, and architecture docs. |
| [`UniOHOS/core`](https://github.com/UniOHOS/core) | `Apache-2.0` | Cross-platform core runtime, graphics bridges, and common system components. |
| [`UniOHOS/builder`](https://github.com/UniOHOS/builder) | `Apache-2.0` | Declarative device schema, validator, BYOF synthesis planner, and `fs-tools`. |
| [`UniOHOS/gki-sdk`](https://github.com/UniOHOS/gki-sdk) | `MIT` | Pure-Python GKI 6.x kernel ABI, KMI, KCFI, BTF, and DeviceTree verification toolkit. |
| [`UniOHOS/devices`](https://github.com/UniOHOS/devices) | `Apache-2.0` | Supported device registry and declarative device manifests. |
| [`UniOHOS/plugin`](https://github.com/UniOHOS/plugin) | Multi-license | Optional standalone feature plugins with per-plugin license isolation. |
| [`UniOHOS/recovery`](https://github.com/UniOHOS/recovery) | `Apache-2.0` | Cross-silicon graphical recovery engine, `HDC Sideload`, `Fastbootd`, and boot control core. |

Silicon-specific hardware adaptation (`*-bsp`) and kernel/DeviceTree (`*-kernel`) repositories live in **[`UniOHOS-Devices`](https://github.com/UniOHOS-Devices)**, with device status indexed in [`UniOHOS/devices`](https://github.com/UniOHOS/devices). To propose a new silicon family or device port, review [`DEVICE-GUIDELINES.md`](https://github.com/UniOHOS/.github/blob/main/DEVICE-GUIDELINES.md) and open a **New Device Intake** issue in [`UniOHOS/.github`](https://github.com/UniOHOS/.github/issues).

---

## 4. Community Channels

- **GitHub Discussions**: [`UniOHOS/.github/discussions`](https://github.com/UniOHOS/.github/discussions)
- **QQ Group**: `913205784`
- **Telegram**: [`t.me/UniOHOS`](https://t.me/UniOHOS)
- **Brand Assets**: [`brand/BRAND.md`](https://github.com/UniOHOS/.github/blob/main/brand/BRAND.md)

---

## 5. Acknowledgements

UniOHOS builds on and acknowledges the following open-source projects and community efforts:

- **OpenHarmony Project** (`Apache-2.0`) — core OS architecture, HDI/VDI specifications, and system service contracts.
- **Linux Kernel & AOSP** (`GPL-2.0` / `Apache-2.0`) — kernel subsystems, DRM/KMS, `DMA-BUF`, ConfigFS, and UAPI contracts.
- **Mesa 3D (`PanVK` / `Turnip` / `Zink`)** (`MIT`) — open-source Vulkan and OpenGL graphics drivers.
- **`libhybris`** (`Apache-2.0`) — foundational design inspiration for bridging Bionic libraries across C runtimes.
- **`AnyHarmonyOS` & `AnyHarmonyOSNext`** — early community porting explorations in non-invasive multi-stage boot and compatibility layers.
