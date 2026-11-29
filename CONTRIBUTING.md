**English** | [简体中文](CONTRIBUTING.zh-CN.md)

# Contributing to UniOHOS

Thank you for contributing to **UniOHOS**! Every contribution across `UniOHOS` and `UniOHOS-Devices` must uphold our open-source engineering standards and automated compliance gates.

---

## 1. Developer Certificate of Origin (DCO 1.1)

We require every commit to be signed off under [DCO 1.1](https://developercertificate.org/) using `git commit -s`. To protect your personal email privacy in public Git history, we recommend configuring your GitHub no-reply email (any valid personal or organizational email is still accepted by CI):

```bash
git config user.name "YourGitHubHandle"
git config user.email "YourGitHubHandle@users.noreply.github.com"
git commit -s -m "feat(vdi): add panel mode timing parser"
```

Every commit message must end with a valid trailer:
```text
Signed-off-by: YourGitHubHandle <YourGitHubHandle@users.noreply.github.com>
```

---

## 2. Pre-PR Hygiene Checklist

Before opening a Pull Request, verify all six items locally:

1. **Zero Proprietary Binaries**: No `.so`, `.ko`, `.img`, `.erofs`, `.hap`, `.apk`, `.ta`, `.bin`, `.fw`, `.dtb`, `.dtbo`, `.o`, `.a`, `.pyc`, `.ttf`, `.otf`, or `.sdf` files.
2. **Zero Device PII, Private Keys & Workstation Paths**: No device serial numbers, IMEI, MAC addresses, private keys (`-----BEGIN ... PRIVATE KEY-----`), or personal `/home/<username>` workstation paths.
3. **Trademark Hygiene & Zero Root Frameworks**: Avoid unauthorized third-party brand trademarks in code or filenames, and do not submit kernel root or stealth anti-detection frameworks.
4. **SPDX License Headers**: Include `SPDX-License-Identifier: Apache-2.0` (or `MIT` / `GPL-2.0-only` matching the target repository) at the top of new source files.
5. **Safe Shell & Python Hygiene**: Avoid dangerous recursive force-delete shell commands; use controlled `mktemp -d` temporary directories and Python `pathlib` / `tempfile`.
6. **Dual-Org Repository Routing (Zero Duplication)**:
   - Cross-silicon generic C/C++/ArkTS runtime code -> [`UniOHOS/core`](https://github.com/UniOHOS/core) (`Apache-2.0`)
   - Pure-Python kernel ELF/DTB/KMI/BTF analysis tools -> [`UniOHOS/gki-sdk`](https://github.com/UniOHOS/gki-sdk) (`MIT`)
   - Build CLI, JSON Schema, `fs-tools`, and `hotbind` harness -> [`UniOHOS/builder`](https://github.com/UniOHOS/builder) (`Apache-2.0`)
   - Device manifest (`devices/<vendor>/<codename>/device.yaml`) -> [`UniOHOS/devices`](https://github.com/UniOHOS/devices) (`Apache-2.0`)
   - Optional standalone feature plugins (`plugins/<id>/`) -> [`UniOHOS/plugin`](https://github.com/UniOHOS/plugin) (per-plugin `LICENSE` under mere aggregation)
   - SoC-specific userland hardware adaptation & `profiles/<vendor>/<codename>/` -> `UniOHOS-Devices/<vendor>-<soc>-bsp` (`Apache-2.0`)
   - Pure-text `.dts`/`.dtsi`, kernel patches, and custom out-of-tree `.ko` C sources -> `UniOHOS-Devices/<vendor>-<soc>-kernel` (`GPL-2.0-only`)
