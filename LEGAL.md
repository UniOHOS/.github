**English** | [简体中文](LEGAL.zh-CN.md)

# UniOHOS Open-Source Compliance & IP Policy

> **Legal & Trademark Notice**
>
> **UniOHOS** is an independent, non-profit open-source community dedicated to OpenHarmony ecosystem porting and multi-platform hardware adaptation.
> 1. **Non-Affiliation**: UniOHOS is **NOT** affiliated with, endorsed by, sponsored by, or authorized by Huawei Technologies Co., Ltd., the OpenAtom Foundation, Xiaomi Corporation, Qualcomm Incorporated, MediaTek Inc., Arm Limited, or any device manufacturer. Product and technology names such as `OpenHarmony`, `HarmonyOS`, `Xiaomi`, `HyperOS`, `XRING`, `Snapdragon`, `Dimensity`, and `Arm` are trademarks of their respective owners and are referenced strictly under **Nominative Fair Use** to describe hardware compatibility and interface specifications.
> 2. **Zero Proprietary Binary Hosting**: UniOHOS and UniOHOS-Devices Git repositories host **ONLY** original open-source source code, build recipes, and documentation. **Zero bytes** of proprietary system images, closed-source shared libraries, closed-source kernel modules, trusted applications, proprietary firmware, or commercial packages are stored, hosted, or redistributed.

---

## Core Compliance Principles

### 1. Zero Proprietary Binary Hosting (Git Repositories vs GitHub Releases)
- **Git Source Repositories**: Every tracked file across every repository, branch, and tag under **`UniOHOS`** and **`UniOHOS-Devices`** must be human-readable UTF-8 source text, declarative configuration, pure-text documentation, or a valid relative symlink. **Zero compiled or binary files of any kind** (`.so`, `.ko`, `.img`, `.erofs`, `.hap`, `.apk`, `.ta`, `.bin`, `.fw`, `.dtb`, `.dtbo`, `.o`, `.a`, `.pyc`, `.ttf`, `.otf`, `.sdf`) may enter Git history.
- **GitHub Releases**: **Zero proprietary vendor blobs** extracted from retail devices or commercial SDKs may be uploaded to GitHub Releases. Releases may carry **only** transparently CI-built `Apache-2.0` / `MIT` open-source artifacts with full build provenance and checksums.

### 2. Physical Separation of `Apache-2.0`, `GPL-2.0-only`, and Multi-License Plugins
Linux kernel patches, reconstructed pure-text device-tree sources (`.dts`/`.dtsi`), GPLv2-derived kernel assembly optimizations, and custom out-of-tree `.ko` kernel module C sources reside exclusively in `UniOHOS-Devices/<vendor>-<soc>-kernel` repositories under **`GPL-2.0-only`** with full upstream copyright attribution. Independent userland `VDI`/`HDI`, `Bionic Sidecar`, and `Hybris` bridges communicate strictly over standard Linux UAPI system calls (`Linux-syscall-note` boundary) and reside in **`Apache-2.0`** repositories (`UniOHOS/core` and `UniOHOS-Devices/<vendor>-<soc>-bsp`). Optional standalone feature plugins with copyleft or mixed upstream licenses (such as `plugins/cb1-hdr` under `GPL-2.0-or-later`) reside in [`UniOHOS/plugin`](https://github.com/UniOHOS/plugin) as independently compiled shared libraries under mere aggregation (`GPLv2 Section 2`), without static linking into `Apache-2.0` repositories.

### 3. Authorized Unlock & Security Integrity
UniOHOS workflows target devices legally owned and unlocked by the user. Bypassing cloud activation locks, spoofing commercial app store attestation, or extracting DRM private keys is strictly prohibited. Biometrics and hardware keystores strictly enforce **`Fail-Closed`** semantics.

### 4. Third-Party Trademark Hygiene
Source code, scripts, filenames, and documentation must not embed unauthorized third-party commercial brand trademarks. Device-local calibration assets remain strictly on the user's own local read-only partitions and are never committed to open-source repositories.

### 5. Zero Root & Zero Stealth Anti-Detection Patches
Official UniOHOS and UniOHOS-Devices branches do not embed kernel root frameworks or mount-hiding / anti-detection patches.

### 6. Mandatory DCO 1.1 & Automated Hygiene Checks
Every commit across every repository in `UniOHOS` and `UniOHOS-Devices` must carry a valid `Signed-off-by:` trailer under **Developer Certificate of Origin (DCO 1.1)** (`git commit -s`), and every pull request must pass `reusable-hygiene-gate.yml` before merge.

---

## Intellectual Property & Trademark Inquiries

UniOHOS respects intellectual property and trademark rights unconditionally. If any rightsholder, upstream author, or organization believes a file, identifier, attribution, or documentation statement in any `UniOHOS` or `UniOHOS-Devices` repository requires clarification, attribution correction, or removal:
- Open an issue or submit a **GitHub Private Report** on [`UniOHOS/.github`](https://github.com/UniOHOS/.github/security/advisories/new) identifying the repository, exact file path, and requested remedy.
- Maintainers will promptly review good-faith notices and address verified correction or removal requests.
