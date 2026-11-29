[English](DEVICE-GUIDELINES.md) | **简体中文**

# UniOHOS 设备移植前提与支持状态分级

登记在 [`UniOHOS/devices`](https://github.com/UniOHOS/devices) 中的设备按客观工程阶段（`Stage 0` -> `Stage 4`）标注当前移植成熟度，方便开发者准确了解每台设备的实际可用范围。

---

## 前提与工程建议

1. **关键基带与校准分区只读保护（前提）**：启动用户态前应核验基带、NV、校准与持久化等敏感分区处于 `ro,norecovery` 只读挂载状态，防止误写损坏。
2. **OLED 显示防烧屏（建议）**：在搭载 OLED 屏幕的设备上进行无人值守测试时，建议确认息屏态背光归零（`BRI=0`）并正常关闭面板供电。
3. **温控与旁路供电护机（建议）**：长跑测试时建议启用温控限流与旁路供电护机（硬件支持时可在 `>= 80%` 电量自动切入旁路直供，异常自动回退安全限流）。

---

## 工程支持状态分级

| 工程阶段 | 目标里程碑 | 常规验证判据 | 社区配套工具 |
| :--- | :--- | :--- | :--- |
| **Stage 0：早期调试（Early Bring-up）** | 捕获内核与 PID1 极早期日志，并验证可稳定回退原厂系统。 | `misc` 持久化环形缓冲区回读或早期 ConfigFS `USB ACM` 串口日志 + 槽位/备份无损回退记录。 | `UniOHOS/core`（`early-bringup`） |
| **Stage 1：基础启动（Minimal Boot）** | GKI 内核支持鸿蒙 IPC，两级 `switch_root` 挂载开源根文件系统并稳定进入 `hdc shell`。 | `gki-sdk` 的 `abi-gate` 报告原厂 `.ko` 闭包 `CRC 漂移 == 0`，关键分区 `ro,norecovery` 核验通过。 | `UniOHOS/gki-sdk` + 方式 A 配方 |
| **Stage 2：图形与交互（Graphical Bring-up）** | 原分辨率送显、触控灵敏、Wi-Fi 联网，并通过开源 Mesa 驱动正常渲染桌面。 | `composer_vdi` DRM/KMS Atomic 提交 0 报错 + Mesa `Turnip`（骁龙）或 `PanVK`（Mali）接管渲染。 | 通用 `DRM/KMS VDI` + Mesa `Turnip`/`PanVK` |
| **Stage 3：硬件完整适配（Hardware Adaptation）** | GPU 硬件加速（`Hybris` 或开源驱动）、VPU 编解码、多摄、音频、基带通信与 `AnCo` 容器就绪，本地方式 B 合成跑通。 | `devices/<厂商>/<代号>/device.yaml` 通过 `uniohos-builder validate-device`，Git 仓 0 闭源二进制。 | `UniOHOS/core` + `UniOHOS/builder` + `UniOHOS-Devices/*` |
| **Stage 4：日常可用（Daily-Driver Ready）** | 双段式 `BOOT_DONE -> SELinux Enforcing=1` 无阻断性拒绝，熄屏深睡 `< 1% CPU`，稳定性与基准测试全绿。 | `getenforce == Enforcing`、`neverallow == 0`、熄屏 `s2idle` >= 30 分钟守护占用 `< 1% CPU`、连续多次冷启正常。 | `enforcing-boot-guard` + `perf_daemon` + `bench-suite` |

---

## 机型维护与归档规则

为保证设备登记处信息真实有效：
- 若某已登记机型连续 **6 个月无维护者更新**，且存在未解决的启动失败或 SELinux/稳定性回归问题，该机型将在 `UniOHOS/devices` 与文档矩阵中标示为 **`Archived / Seeking Maintainer（已归档 / 征集维护者）`**。
- 任何具备真机条件的贡献者在复核最新回归清单并提交维护接管 PR 后，均可重新激活该机型状态。
