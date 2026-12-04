[English](DEVICE-GUIDELINES.md) | **简体中文**

# UniOHOS 设备移植前提与支持状态分级

登记在 [`UniOHOS/devices`](https://github.com/UniOHOS/devices) 中的设备（手机、平板、PC/笔记本与开发板）统一按客观工程阶段（`Stage 0` -> `Stage 4`）标注移植成熟度。

---

## 前提与工程建议

1. **关键基带与校准分区只读保护（前提，适用机型）**：如设备包含基带、NV、校准或持久化分区，启动用户态前应核验其处于 `ro,norecovery` 只读挂载状态，防止误写损坏。
2. **OLED 防烧屏保护（建议）**：在搭载 OLED 屏幕的设备上执行无人值守测试时，建议确认息屏态背光归零（`BRI=0`）并正常关闭面板供电。
3. **温控与旁路供电保护（建议）**：长时间稳定性测试建议开启温控限流与旁路供电以保护电池（硬件支持时可在 `>= 80%` 电量切入旁路直供，异常回退安全限流）。

---

## 工程支持状态分级

| 工程阶段 | 目标里程碑 | 常规验证判据 | 社区配套工具 |
| :--- | :--- | :--- | :--- |
| **Stage 0：早期调试（Early Bring-up）** | 捕获内核与 PID1 早期日志，并验证可稳定回退原厂系统。 | `misc` 环形日志、串口/网口日志或早期 ConfigFS `USB ACM` 日志 + 可验证的系统回退路径。 | `UniOHOS/core`（`early-bringup`） |
| **Stage 1：基础启动（Minimal Boot）** | 内核支持 OpenHarmony IPC，完成根文件系统挂载与 `switch_root`，稳定进入调试 shell / `hdc`。 | GKI 目标平台通过 `gki-sdk` ABI 检查，关键分区保持只读保护（如适用）。 | `UniOHOS/gki-sdk` + 方式 A 基座 |
| **Stage 2：图形与输入（Graphical Bring-up）** | 原分辨率送显、输入设备（触控或键鼠/触控板）响应正常、基础联网可用，并完成开源 Mesa 或 CPU 渲染输出。 | DRM/KMS 正常送显，配合开源 Mesa（`PanVK`/`Turnip`/`RADV`/`ANV`）或软件渲染兜底。 | 通用 `DRM/KMS VDI` + Mesa |
| **Stage 3：硬件适配（Hardware Adaptation）** | GPU 硬件加速（`Hybris` 或开源驱动）、视频编解码、音频、网络与设备核心外设适配就绪，声明式 `device.yaml` 校验通过。 | `uniohos-builder validate-device` 校验通过，Git 仓库零闭源二进制。 | `UniOHOS/core` + `UniOHOS/builder` + `UniOHOS-Devices/*` |
| **Stage 4：日常可用（Daily-Driver Ready）** | `SELinux Enforcing=1`（Day-0 直接强控或双段切换）且 `neverallow == 0`，低功耗深睡（`mem` 或 `s2idle`）守护占用 `< 1% CPU`，连续冷启与稳定性回归通过。 | `getenforce == Enforcing`、`neverallow == 0`，深睡与多子系统长期稳定性验证通过。 | `enforcing-boot-guard` + `perf_daemon` + `bench-suite` |

---

## 停更机型归档规则

为保证设备登记处信息真实有效：
- 若某已登记机型连续 **6 个月无维护者更新**，且存在未解决的启动或稳定性回归问题，将在 `UniOHOS/devices` 与文档矩阵中标示为 **`Archived / Seeking Maintainer（已归档 / 征集维护者）`**。
- 任何具备真机条件的贡献者在复核最新回归清单并提交接管 PR 后，均可恢复该机型状态。
