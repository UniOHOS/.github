**English** | [简体中文](README.zh-CN.md)

# UniOHOS/.github

Organization-wide governance, open-source compliance policy, device porting guidelines, issue/PR templates, brand guidelines, and reusable CI hygiene workflows shared across **`UniOHOS`** and **`UniOHOS-Devices`**.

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

## Contents

- [`profile/README.md`](profile/README.md) ([简体中文](profile/README.zh-CN.md)): Public GitHub Organization frontpage.
- [`LEGAL.md`](LEGAL.md) ([简体中文](LEGAL.zh-CN.md)): Open-Source Compliance & Intellectual Property Policy.
- [`DEVICE-GUIDELINES.md`](DEVICE-GUIDELINES.md) ([简体中文](DEVICE-GUIDELINES.zh-CN.md)): Device Porting Prerequisites, Engineering Support Stages, and Maintenance Policy.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) ([简体中文](CONTRIBUTING.zh-CN.md)): DCO 1.1 (`git commit -s`), SPDX headers, and Dual-Org repository routing.
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) ([简体中文](CODE_OF_CONDUCT.zh-CN.md)): Community conduct guidelines.
- [`SECURITY.md`](SECURITY.md) ([简体中文](SECURITY.zh-CN.md)): Security vulnerability disclosure policy.
- [`brand/BRAND.md`](brand/BRAND.md) ([简体中文](brand/BRAND.zh-CN.md)) & [`brand/logo.svg`](brand/logo.svg): Official pure-flat vector emblem and brand guidelines.
- [`.github/workflows/reusable-hygiene-gate.yml`](.github/workflows/reusable-hygiene-gate.yml): Reusable Zero-Blob, Zero-PII, Trademark & DCO CI gate for both `UniOHOS` and `UniOHOS-Devices`.
