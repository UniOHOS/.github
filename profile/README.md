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

> **Early Development & Compliance Sanitization Notice**
>
> UniOHOS is currently under **active early development**. Documentation, interfaces, and repository layouts may undergo major breaking changes and are **not yet considered stable**; please understand the risks before testing or relying on any component.
>
> For open-source license, trademark, and compliance reasons, parts of the code, configurations, and paths in these public repositories have been **sanitized, parameterized, or omitted**, and no proprietary firmware or non-public workarounds are included. Developers building on their own hardware will need to review the source and locally configure, revise, or supplement relevant sections to use them properly. Developers and device porters are warmly welcome to join via Issues, Discussions, and Pull Requests to improve the ecosystem together.

> **Legal & Trademark Notice**
>
> **UniOHOS** is an independent, non-profit open-source community dedicated to OpenHarmony ecosystem porting and multi-platform hardware adaptation.
> 1. **Non-Affiliation**: UniOHOS is **NOT** affiliated with, endorsed by, sponsored by, or authorized by Huawei Technologies Co., Ltd., the OpenAtom Foundation, Xiaomi Corporation, Qualcomm Incorporated, MediaTek Inc., Arm Limited, or any device manufacturer. Product and technology names such as `OpenHarmony`, `HarmonyOS`, `Xiaomi`, `HyperOS`, `XRING`, `Snapdragon`, `Dimensity`, and `Arm` are trademarks of their respective owners and are referenced strictly under **Nominative Fair Use** to describe hardware compatibility and interface specifications.
> 2. **Zero Proprietary Binary Hosting**: UniOHOS and UniOHOS-Devices Git repositories host **ONLY** original open-source source code, build recipes, and documentation. **Zero bytes** of proprietary system images, closed-source shared libraries, closed-source kernel modules, trusted applications, proprietary firmware, or commercial packages are stored, hosted, or redistributed.

> **Project Scope**
>
> UniOHOS focuses on **OpenHarmony ecosystem porting and multi-device hardware adaptation**. No commercial prebuilt firmware images are hosted here; real-device deployment requires building locally via [`UniOHOS/builder`](https://github.com/UniOHOS/builder) on hardware you legally own.

---

## 1. Mission & Dual-Organization Structure

**UniOHOS** builds open-source hardware adaptation layers (`VDI`/`HDI`, GKI 6.x ABI-compatible kernel patch stacks, in-process GPU bridges, and low-overhead dual-runtime containers) for OpenHarmony porting across ARM64 and x86_64 devices. Target platforms (including Xiaomi `XRING`, Qualcomm `Snapdragon`, MediaTek `Dimensity`, Rockchip, and beyond) can either reuse the device's own local proprietary firmware drivers without any redistribution, or run independently developed open-source firmware and drivers.

To keep core platform repositories clean while enabling independent silicon and device teams to collaborate cleanly, UniOHOS uses a **Dual-Organization Structure**:

1. **[`UniOHOS`](https://github.com/UniOHOS) (Core Platform Organization — 8 Core, Recovery & Plugin Repositories)**: Cross-silicon runtime, recovery core engine, build & BYOF tooling, GKI kernel verification SDK, device registry, optional standalone plugin collection, bilingual docs, and community policies.
2. **[`UniOHOS-Devices`](https://github.com/UniOHOS-Devices) (Device & Silicon Porting Organization)**: Dedicated per-silicon hardware adaptation (`<vendor>-<soc>-bsp`, `Apache-2.0`) and pure-source kernel/DeviceTree (`<vendor>-<soc>-kernel`, `GPL-2.0-only`) repositories managed by silicon maintainers. Sibling devices sharing one SoC share a single `bsp` (via `profiles/<vendor>/<codename>/`) and a single `kernel` (via per-device DeviceTrees) without branching.

---

## 2. System Build Directions

| Dimension | Approach A: Pure Open-Source UniOHOS System | Approach B: Local BYOF Firmware Synthesis |
| :--- | :--- | :--- |
| **System Source** | Currently built directly on upstream open-source `OpenHarmony` (`uniohos-open-base-arm64.erofs`, `Apache-2.0`), serving as a development base or pure open-source implementation. Build recipes ship in [`UniOHOS/builder`](https://github.com/UniOHOS/builder), with CI test releases planned. | Synthesized **locally on the user's own computer** combining the user's own device read-only vendor firmware partitions with UniOHOS open-source adaptation layers via [`UniOHOS/builder`](https://github.com/UniOHOS/builder). |
| **Distribution Policy** | **100% Open Source (`Apache-2.0`)**, transparently built from public sources with zero proprietary blobs. | **0 Bytes of Vendor Firmware Hosted by UniOHOS**. Only open-source build tooling and declarative `device.yaml` manifests are distributed. |
| **Engineering Goal** | Pure open-source system bring-up, kernel boot verification, DRM/KMS display, touch, Wi-Fi, and open-source Mesa (`PanVK` / `Turnip`) graphics, as well as independent open-source firmware development. | Full hardware feature enablement reusing local device proprietary firmware (GPU via `TPIDR_EL0` Hybris, VPU/NPU/ISP/5G RIL Sidecar, and `AnCo` container runtime). |

---

## 3. Repository Overview

| Repository | License | Role |
| :--- | :--- | :--- |
| [`UniOHOS/.github`](https://github.com/UniOHOS/.github) | `MIT` | Organization frontpage, compliance policy, porting guidelines, brand assets, templates, and shared CI. |
| [`UniOHOS/docs`](https://github.com/UniOHOS/docs) | `CC-BY-4.0` | Bilingual VitePress documentation portal, porting guide, and architecture notes. |
| [`UniOHOS/core`](https://github.com/UniOHOS/core) | `Apache-2.0` | Cross-platform core runtime, graphics bridges, and foundational system components. |
| [`UniOHOS/builder`](https://github.com/UniOHOS/builder) | `Apache-2.0` | System build, local firmware synthesis, and device testing toolchain. |
| [`UniOHOS/gki-sdk`](https://github.com/UniOHOS/gki-sdk) | `MIT` | Pure-Python GKI 6.x kernel ABI, KMI, KCFI, BTF, and DeviceTree verification toolkit. |
| [`UniOHOS/devices`](https://github.com/UniOHOS/devices) | `Apache-2.0` | Supported device registry and declarative device configuration manifests. |
| [`UniOHOS/plugin`](https://github.com/UniOHOS/plugin) | Multi-license | Optional standalone feature plugins aggregated with strict per-plugin license isolation. |
| [`UniOHOS/recovery`](https://github.com/UniOHOS/recovery) | `Apache-2.0` | Cross-silicon graphical recovery engine, `HDC Sideload`, `Fastbootd`, and boot control core. |

Silicon-specific hardware adaptation (`*-bsp`) and kernel/DeviceTree (`*-kernel`) repositories are maintained separately under **[`UniOHOS-Devices`](https://github.com/UniOHOS-Devices)**, with per-device status and manifests indexed in [`UniOHOS/devices`](https://github.com/UniOHOS/devices). To propose a new silicon family or device port, review [`DEVICE-GUIDELINES.md`](https://github.com/UniOHOS/.github/blob/main/DEVICE-GUIDELINES.md) and open a **New Device Intake** issue in [`UniOHOS/.github`](https://github.com/UniOHOS/.github/issues).

---

## 4. Community Channels

- **GitHub Discussions**: [`UniOHOS/.github/discussions`](https://github.com/UniOHOS/.github/discussions)
- **QQ Group**: `913205784`
- **Telegram**: [`t.me/UniOHOS`](https://t.me/UniOHOS)
- **Brand Assets**: [`brand/BRAND.md`](https://github.com/UniOHOS/.github/blob/main/brand/BRAND.md)

---

## 5. Acknowledgements

UniOHOS is built as an independent open-source implementation standing on the shoulders of the open-source ecosystem. We gratefully acknowledge:

- **OpenHarmony Project** (`Apache-2.0`) — core OS architecture, HDI/VDI specifications, and system service contracts.
- **Linux Kernel & AOSP** (`GPL-2.0` / `Apache-2.0`) — kernel subsystems, DRM/KMS, `DMA-BUF`, ConfigFS, and UAPI contracts.
- **Mesa 3D (`PanVK` / `Turnip` / `Zink`)** (`MIT`) — open-source Vulkan and OpenGL graphics drivers.
- **`libhybris`** (`Apache-2.0`) — foundational architectural inspiration for bridging Bionic libraries across C runtimes.
- **`AnyHarmonyOS` & `AnyHarmonyOSNext`** — early community porting pioneers whose exploration of non-invasive multi-stage boot and compatibility layers inspired this work.
