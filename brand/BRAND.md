**English** | [简体中文](BRAND.zh-CN.md)

# UniOHOS Brand & Visual Identity Guidelines

## 1. Official Emblem

The official master mark is [`logo.svg`](logo.svg), constructed from pure vector primitives (`1024x1024` viewBox, zero raster pixels):

| Element | Geometry | Color |
| :--- | :--- | :--- |
| **Container** | Rounded squircle (`rx=224`) | Deep Obsidian `#090D16` (or `#000000` on OLED stages) |
| **Upper O-Ring** | Concentric circle (`cx=512, cy=442, r=192, stroke=72`) | Pure White `#FFFFFF` |
| **Lower U-Cradle Arc** | Concentric 108-deg arc (`r=316, stroke=72, round cap`) | Cobalt Blue `#0A59F7` |

## 2. Typography & Font Licensing

- **Zero Proprietary Font Redistribution**: UniOHOS and UniOHOS-Devices Git repositories never commit commercial or non-OFL font files (`.ttf`/`.otf`) or pre-extracted proprietary glyph outlines.
- **Wordmark**: Set as `UniOHOS` in geometric sans-serif (`Inter` / `DejaVu Sans` / `Noto Sans`). The native 120Hz GPU bootanimation in `UniOHOS/core/device-parts/bootanimation/` ships a procedural SDF fallback and supports generating a local SDF atlas from a locally installed font.

## 3. Usage Rules

- Keep clearspace around the mark equal to at least 15% of the emblem width.
- Do not imply official endorsement by Huawei, HiSilicon, OpenAtom Foundation, Xiaomi, Qualcomm, MediaTek, or Arm when displaying the UniOHOS mark.

- **Compliance & Contributing**: Source and configuration only (zero proprietary binaries); commits require DCO 1.1 sign-off (`git commit -s`). See [`LEGAL.md`](https://github.com/UniOHOS/.github/blob/main/LEGAL.md) and [`CONTRIBUTING.md`](https://github.com/UniOHOS/.github/blob/main/CONTRIBUTING.md).
- **Non-Affiliation**: Independent open-source community, not affiliated with any silicon or device vendor; brand names are used solely for hardware compatibility identification.
