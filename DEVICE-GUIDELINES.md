**English** | [简体中文](DEVICE-GUIDELINES.zh-CN.md)

# UniOHOS Device Porting Prerequisites & Support Status

Devices indexed in [`UniOHOS/devices`](https://github.com/UniOHOS/devices) use standardized engineering stages (`Stage 0` -> `Stage 4`) to communicate objective bring-up maturity clearly to developers.

---

## Prerequisites & Engineering Recommendations

1. **Read-Only Calibration & Modem Partitions (Prerequisite)**: Verify that critical modem/NV/calibration/persist partitions mount `ro,norecovery` prior to userland start to prevent accidental corruption.
2. **Display Burn-In Protection (Recommendation)**: For OLED panels, it is recommended to ensure `BRI=0` and panel power-off during unattended screen-off tests.
3. **Thermal & Charge Protection (Recommendation)**: For long-running device tests, it is recommended to enable thermal current limiting or charge bypass (e.g., `80%` bypass where hardware supports it, with safe current fallback).

---

## Engineering Support Stages

| Stage | Engineering Milestone | Typical Verification Criteria | Community Tooling |
| :--- | :--- | :--- | :--- |
| **Stage 0: Early Bring-up** | First kernel + early PID1 log captured; reliable stock OS rollback verified. | `misc` persistent ring-buffer dump or early ConfigFS `USB ACM` console log + verified slot/backup restore. | `UniOHOS/core` (`early-bringup`) |
| **Stage 1: Minimal Boot** | GKI kernel boots OpenHarmony IPC, two-stage `switch_root` mounts open rootfs, stable `hdc shell`. | `gki-sdk` `abi-gate` reports `CRC drift == 0` on vendor `.ko` set; `ro,norecovery` partition check passes. | `UniOHOS/gki-sdk` + Approach A recipe |
| **Stage 2: Graphical Bring-up** | Native resolution display, responsive touch, Wi-Fi connectivity, and desktop rendering via open-source Mesa. | `composer_vdi` DRM/KMS atomic commit `0` errors + Mesa `Turnip` (Snapdragon) or `PanVK` (Arm Mali) active. | Generic `DRM/KMS VDI` + Mesa `Turnip`/`PanVK` |
| **Stage 3: Hardware Adaptation** | Hardware-accelerated GPU (`Hybris` or open-source driver), VPU decode/encode, camera, audio, RIL, and `AnCo` container; local Approach B synthesis passes. | Validated `devices/<vendor>/<codename>/device.yaml` (`uniohos-builder validate-device` PASS) and zero blobs in Git. | `UniOHOS/core` + `UniOHOS/builder` + `UniOHOS-Devices/*` |
| **Stage 4: Daily-Driver Ready** | Two-stage `BOOT_DONE -> SELinux Enforcing=1` with zero blocking denials, `< 1% CPU` screen-off standby, stability & benchmark regression green. | `getenforce == Enforcing`, `neverallow == 0`, screen-off daemon idle `< 1% CPU` over >= 30 min `s2idle`, repeated cold boots green. | `enforcing-boot-guard` + `perf_daemon` + `bench-suite` |

---

## Port Maintenance & Archival Policy

To keep the Device Registry accurate and trustworthy:
- A device port that receives **no maintainer updates for 6 consecutive months** while carrying unresolved boot or SELinux/stability regression reports will be reclassified in `UniOHOS/devices` and `UniOHOS/docs` as **`Archived / Seeking Maintainer`**.
- Any qualified contributor may revive an archived port by verifying the latest regression checklist and opening a maintenance takeover PR.
