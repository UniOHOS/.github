**English** | [简体中文](DEVICE-GUIDELINES.zh-CN.md)

# UniOHOS Device Porting Prerequisites & Support Status

Devices indexed in [`UniOHOS/devices`](https://github.com/UniOHOS/devices) use standardized engineering stages (`Stage 0` -> `Stage 4`) across phones, tablets, laptops/PCs, and SBCs to communicate objective bring-up maturity.

---

## Prerequisites & Engineering Recommendations

1. **Read-Only Calibration & Modem Partitions (Prerequisite, where applicable)**: On cellular or embedded devices with modem/NV/calibration/persist partitions, verify they mount `ro,norecovery` prior to userland start to prevent accidental corruption.
2. **Display Burn-In Protection (Recommendation)**: For OLED panels, ensure `BRI=0` and panel power-off during unattended screen-off tests.
3. **Thermal & Charge Protection (Recommendation)**: During long-running stability tests, enable thermal current limiting or charge bypass (e.g., `80%` bypass where hardware supports it) to protect the battery.

---

## Engineering Support Stages

| Stage | Engineering Milestone | Typical Verification Criteria | Community Tooling |
| :--- | :--- | :--- | :--- |
| **Stage 0: Early Bring-up** | First kernel + early PID1 log captured; reliable rollback verified. | Persistent `misc` ring buffer, UART/Ethernet console, or early ConfigFS `USB ACM` log + verified rollback. | `UniOHOS/core` (`early-bringup`) |
| **Stage 1: Minimal Boot** | Kernel boots OpenHarmony IPC, mounts rootfs (`switch_root`), and exposes stable shell / `hdc`. | Kernel/module ABI check passes (on GKI targets) and critical partitions remain read-only where present. | `UniOHOS/gki-sdk` + Approach A base |
| **Stage 2: Graphical Bring-up** | Native display output, responsive input (touch or keyboard/touchpad), networking, and open-source Mesa / CPU rendering. | DRM/KMS atomic commit works with open-source Mesa (`PanVK`/`Turnip`/`RADV`/`ANV`) or software fallback. | Generic `DRM/KMS VDI` + Mesa |
| **Stage 3: Hardware Adaptation** | Hardware GPU (`Hybris` or open-source driver), media/video, audio, connectivity, and device-specific peripherals operational; declarative `device.yaml` validated. | `uniohos-builder validate-device` passes and Git history stays free of proprietary binaries. | `UniOHOS/core` + `UniOHOS/builder` + `UniOHOS-Devices/*` |
| **Stage 4: Daily-Driver Ready** | `SELinux Enforcing=1` (Day-0 or staged transition) with `neverallow == 0`, low-power deep sleep (`mem` or `s2idle`) `< 1% CPU` daemon idle, and repeated cold boots green. | `getenforce == Enforcing`, `neverallow == 0`, verified deep sleep and multi-subsystem stability regression. | `enforcing-boot-guard` + `perf_daemon` + `bench-suite` |

---

## Port Maintenance & Archival Policy

To keep the Device Registry accurate:
- A device port that receives **no maintainer updates for 6 consecutive months** while carrying unresolved boot or SELinux/stability regression reports will be marked in `UniOHOS/devices` and `UniOHOS/docs` as **`Archived / Seeking Maintainer`**.
- Any contributor with target hardware may revive an archived port by verifying the latest regression checklist and opening a takeover PR.
