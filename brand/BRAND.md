**English** | [简体中文](BRAND.zh-CN.md)

# UniOHOS Brand & Visual Identity Guidelines

> **Legal & Trademark Notice**
>
> **UniOHOS** is an independent, non-profit open-source community dedicated to OpenHarmony ecosystem porting and multi-platform hardware adaptation.
> 1. **Non-Affiliation**: UniOHOS is **NOT** affiliated with, endorsed by, sponsored by, or authorized by Huawei Technologies Co., Ltd., the OpenAtom Foundation, Xiaomi Corporation, Qualcomm Incorporated, MediaTek Inc., Arm Limited, or any device manufacturer. Product and technology names such as `OpenHarmony`, `HarmonyOS`, `Xiaomi`, `HyperOS`, `XRING`, `Snapdragon`, `Dimensity`, and `Arm` are trademarks of their respective owners and are referenced strictly under **Nominative Fair Use** to describe hardware compatibility and interface specifications.
> 2. **Zero Proprietary Binary Hosting**: UniOHOS and UniOHOS-Devices Git repositories host **ONLY** original open-source source code, build recipes, and documentation. **Zero bytes** of proprietary system images, closed-source shared libraries, closed-source kernel modules, trusted applications, proprietary firmware, or commercial packages are stored, hosted, or redistributed.

---

## 1. Official Emblem

The official master mark is [`logo.svg`](logo.svg), constructed strictly from pure mathematical vector primitives (`1024x1024` viewBox, zero raster pixels):

| Element | Geometry | Color |
| :--- | :--- | :--- |
| **Container** | Rounded squircle (`rx=224`) | Deep Obsidian `#090D16` (or pure `#000000` on OLED stages) |
| **Upper O-Ring** | Concentric circle (`cx=512, cy=442, r=192, stroke=72`) | Pure White `#FFFFFF` |
| **Lower U-Cradle Arc** | Concentric 108-deg arc (`r=316, stroke=72, round cap`) | Harmony Blue `#0A59F7` |

## 2. Typography & Font Licensing

- **Zero Proprietary Font Redistribution**: UniOHOS and UniOHOS-Devices Git repositories **never** commit commercial or non-OFL font files (`.ttf`/`.otf`) or pre-extracted proprietary glyph outlines.
- **Wordmark**: Set as `UniOHOS` in clean geometric sans-serif (`Inter` / `DejaVu Sans` / locally installed system sans-serif). The native 120Hz GPU bootanimation under `UniOHOS/core/device-parts/bootanimation/` ships a built-in procedural SDF fallback and supports generating a local SDF atlas from any font already installed on the builder's workstation.

## 3. Usage Rules

- Keep clearspace around the mark equal to at least 15% of the emblem width.
- Do not imply official endorsement by Huawei, OpenAtom Foundation, Xiaomi, Qualcomm, MediaTek, or Arm when displaying the UniOHOS mark.
