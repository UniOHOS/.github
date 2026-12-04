**English** | [简体中文](LEGAL.zh-CN.md)

# UniOHOS Open-Source Compliance & IP Policy

> **Legal & Trademark Notice**
>
> **UniOHOS** is an independent, non-profit open-source community for OpenHarmony ecosystem porting and multi-platform hardware adaptation.
> 1. **Non-Affiliation**: UniOHOS is **not** affiliated with, endorsed by, sponsored by, or authorized by Huawei Technologies Co., Ltd., HiSilicon, the OpenAtom Foundation, Xiaomi Corporation, Qualcomm Incorporated, MediaTek Inc., Arm Limited, or any device manufacturer. Names such as `OpenHarmony`, `HarmonyOS`, `HiSilicon`, `Kirin`, `Qingyun`, `Xiaomi`, `HyperOS`, `XRING`, `Snapdragon`, `Dimensity`, and `Arm` are trademarks of their respective owners and are used solely for hardware compatibility identification.
> 2. **Zero Proprietary Binary Hosting**: UniOHOS and UniOHOS-Devices Git repositories contain only open-source code, build recipes, and documentation. No proprietary system images, closed-source libraries, firmware blobs, trusted applications, or commercial packages are stored or redistributed.

---

## Core Compliance Principles

### 1. Zero Proprietary Binary Hosting (Git Repositories vs GitHub Releases)
- **Git Source Repositories**: Tracked files across `UniOHOS` and `UniOHOS-Devices` must be UTF-8 source text, declarative configuration, pure-text documentation, vector `.svg` assets, documentation images under `docs/`/`brand/`/`assets/`, or valid relative symlinks. Compiled binaries, firmware blobs, and commercial packages (`.so`, `.ko`, `.img`, `.erofs`, `.hap`, `.apk`, `.ta`, `.bin`, `.fw`, `.dtb`, `.dtbo`, `.aml`, `.o`, `.a`, `.pyc`, `.ttf`, `.otf`, `.sdf`) must never be committed to Git history.
- **GitHub Releases**: **Zero proprietary vendor blobs** extracted from retail devices or commercial SDKs may be uploaded to GitHub Releases. Releases may carry only transparently built open-source artifacts released under the source repository's OSI-approved license (such as `Apache-2.0`, `MIT`, or `GPL-2.0` kernel/plugin builds) with matching source provenance and checksums.

### 2. Physical Separation of `Apache-2.0`, `GPL-2.0-only`, and Multi-License Plugins
- **Kernel vs Userland (`Linux-syscall-note`)**: Linux kernel patches, pure-text DeviceTree/ACPI sources (`.dts`/`.dtsi`/`.asl`), and custom out-of-tree kernel module C sources reside in `UniOHOS-Devices/<vendor>-<soc>-kernel` under **`GPL-2.0-only`** with upstream copyright attributions preserved. Userland `VDI`/`HDI`, `Bionic Sidecar`, and `Hybris` bridges communicate strictly over standard Linux UAPI system calls and reside in **`Apache-2.0`** repositories (`UniOHOS/core`, `UniOHOS/recovery`, and `UniOHOS-Devices/<vendor>-<soc>-bsp`).
- **Optional Multi-License Plugins (`UniOHOS/plugin`)**: Optional feature plugins with copyleft or mixed upstream licenses (such as `plugins/cb1-hdr` under `GPL-2.0-or-later`) live in [`UniOHOS/plugin`](https://github.com/UniOHOS/plugin). At the **repository and storage level**, top-level `Apache-2.0` scaffolding and per-plugin subdirectories are maintained under mere aggregation (`GPLv2 Section 2`), without static linking into `UniOHOS/core` or `*-bsp`. At **runtime**, loading a `GPL-2.0-or-later` shared library into an `Apache-2.0` host process operates under `GPL-3.0-or-later` compatibility (as `Apache-2.0` is compatible with `GPL-3.0`), whereas deployments requiring a strictly `Apache-2.0` host process must invoke the plugin out-of-process (via CLI or IPC).

### 3. Authorized Unlock & Security Integrity
UniOHOS targets devices legally owned and unlocked by the user. Bypassing cloud activation locks, spoofing commercial app store attestation, or extracting DRM private keys is prohibited. Biometrics and hardware keystores enforce **`Fail-Closed`** behavior.

### 4. Third-Party Trademark Hygiene
Source code, scripts, filenames, and documentation must not embed unauthorized third-party commercial trademarks. Device-local calibration assets remain on the user's own local read-only partitions and are never committed to open-source repositories.

### 5. Zero Root & Zero Stealth Anti-Detection Patches
Official `UniOHOS` and `UniOHOS-Devices` branches do not embed kernel root frameworks or mount-hiding / anti-detection patches.

### 6. Mandatory DCO 1.1 & Automated Hygiene Checks
Every commit across `UniOHOS` and `UniOHOS-Devices` must carry a valid `Signed-off-by:` trailer under **Developer Certificate of Origin (DCO 1.1)** (`git commit -s`), and every pull request must pass `reusable-hygiene-gate.yml` before merge.

---

## Intellectual Property & Trademark Inquiries

UniOHOS respects upstream intellectual property and trademark rights. If any rightsholder, upstream author, or organization believes a file, identifier, attribution, or statement in `UniOHOS` or `UniOHOS-Devices` requires clarification, attribution correction, or removal:
- Open a public issue in [`UniOHOS/.github/issues`](https://github.com/UniOHOS/.github/issues) or submit a **GitHub Private Report** via [`UniOHOS/.github/security/advisories/new`](https://github.com/UniOHOS/.github/security/advisories/new), noting the repository, exact file path, and requested action.
- Maintainers will review good-faith notices and address verified correction or removal requests promptly.
