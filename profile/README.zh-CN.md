[English](https://github.com/UniOHOS/.github/blob/main/profile/README.md) | **简体中文**

<p align="center">
  <img src="https://raw.githubusercontent.com/UniOHOS/.github/main/brand/logo.svg" width="88" height="88" alt="UniOHOS 社区徽章" />
</p>

<h1 align="center">UniOHOS</h1>

<p align="center">
  <strong>面向开源鸿蒙生态的跨平台移植与多硬件适配社区</strong>
</p>

<p align="center">
  <a href="https://uniohos.github.io/docs/zh/">文档站点</a> |
  <a href="https://github.com/UniOHOS/devices">支持机型索引</a> |
  <a href="https://github.com/UniOHOS-Devices">设备移植分组织</a> |
  <a href="https://github.com/UniOHOS/.github/blob/main/LEGAL.zh-CN.md">开源合规准则</a> |
  <a href="https://github.com/UniOHOS/.github/blob/main/DEVICE-GUIDELINES.zh-CN.md">设备移植指南</a>
</p>

> **开发阶段与合规说明**：UniOHOS 处于早期迭代阶段，接口与目录结构仍可能调整。公开仓库仅存放开源代码、构建配方与文档，不托管任何闭源固件或商业预编译镜像；完整合规与非官方关联说明见 [`LEGAL.zh-CN.md`](https://github.com/UniOHOS/.github/blob/main/LEGAL.zh-CN.md)。

---

## 1. 社区定位与双组织结构

**UniOHOS** 提供面向开源鸿蒙（OpenHarmony）生态的独立开源跨硬件适配组件，覆盖显示/音频/影像 `VDI`/`HDI` 接口、Linux 6.x GKI 兼容内核补丁栈、进程内 GPU 桥接与低开销容器工具。在小米玄戒 `XRING`、海思 `Kirin`、高通 `Snapdragon`、联发科 `Dimensity`、瑞芯微 `Rockchip` 等平台上，开发者既可在本地复用自有设备的只读固件释放硬件能力，也可推进纯开源驱动与固件研发。

为将跨平台核心代码与具体机型维护分离，社区采用 **双组织结构**：

1. **[`UniOHOS`](https://github.com/UniOHOS)（核心平台组织，8 个仓库）**：承载跨芯片通用运行态、跨芯片图形恢复核心、构建与校验工具、GKI 内核校验工具箱、机型总索引、可选多协议插件集、双语文档站与社区规范。
2. **[`UniOHOS-Devices`](https://github.com/UniOHOS-Devices)（芯片与设备移植组织）**：承载具体芯片平台的用户态硬件适配仓（`<厂商>-<芯片>-bsp`，`Apache-2.0`）与纯源码内核/设备树仓（`<厂商>-<芯片>-kernel`，`GPL-2.0-only`），按芯片族独立授权维护团队。同款芯片下的多台设备共享同一份 `bsp`（通过 `profiles/<厂商>/<代号>/` 隔离板级配置）与同一份 `kernel` 仓库，在单一 `main` 分支演进。

---

## 2. 两种系统构建方向

| 维度 | 方式 A：基于开源 OpenHarmony 的纯开源基座 | 方式 B：结合本地自有固件的 BYOF 合成方向 |
| :--- | :--- | :--- |
| **系统来源** | 直接基于上游开源 `OpenHarmony`（`Apache-2.0`）构建，用作早期启动验证与纯开源驱动研发基座。当前在 [`UniOHOS/builder`](https://github.com/UniOHOS/builder) 提供规格说明与校验工具，完整构建流水线与测试镜像将随社区迭代补齐。 | 由设备持有人在本人电脑上读取自有已解锁设备的只读固件分区（**BYOF**，Bring Your Own Firmware，本地自有固件），经 [`UniOHOS/builder`](https://github.com/UniOHOS/builder) 校验并叠加开源适配层本地合成。 |
| **分发边界** | **100% 纯开源（`Apache-2.0`）**，仅基于公开源码构建，不含任何闭源组件。 | **社区零闭源固件托管**，仅分发开源工具链与声明式 `device.yaml` 机型清单。 |
| **适用方向** | 纯开源系统启动验证、DRM/KMS 显示、开源 Mesa 图形驱动（`PanVK` / `Turnip`）及独立开源固件研发。 | 面向 `OpenHarmony / HarmonyOS` 真机移植，本地复用原厂固件以打通完整 GPU、VPU/NPU/ISP、通信基带与 `AnCo`（Android 兼容容器）能力。 |

---

## 3. 仓库导览

| 仓库 | 许可证 | 核心职责 |
| :--- | :--- | :--- |
| [`UniOHOS/.github`](https://github.com/UniOHOS/.github) | `MIT` | 组织主页、开源合规准则、设备移植指南、品牌规范与跨组织 CI。 |
| [`UniOHOS/docs`](https://github.com/UniOHOS/docs) | `CC-BY-4.0` | 中英双语文档站点源码、移植指南与架构说明。 |
| [`UniOHOS/core`](https://github.com/UniOHOS/core) | `Apache-2.0` | 跨芯片通用核心运行态、图形桥接与系统基础组件。 |
| [`UniOHOS/builder`](https://github.com/UniOHOS/builder) | `Apache-2.0` | 声明式机型 Schema、校验器、本地 BYOF 规划器与 `fs-tools`。 |
| [`UniOHOS/gki-sdk`](https://github.com/UniOHOS/gki-sdk) | `MIT` | 纯 Python GKI 6.x 内核 ABI/KMI/KCFI/BTF/DTB 离线校验工具箱。 |
| [`UniOHOS/devices`](https://github.com/UniOHOS/devices) | `Apache-2.0` | 支持机型登记索引与声明式机型档案清单。 |
| [`UniOHOS/plugin`](https://github.com/UniOHOS/plugin) | 多协议独立授权 | 按子目录独立授权与编译的可选扩展插件集合。 |
| [`UniOHOS/recovery`](https://github.com/UniOHOS/recovery) | `Apache-2.0` | 跨芯片通用图形恢复核心引擎、`HDC Sideload`、`Fastbootd` 与启动控制核心。 |

各具体芯片平台的硬件适配仓（`*-bsp`）与内核/设备树仓（`*-kernel`）托管于 **[`UniOHOS-Devices`](https://github.com/UniOHOS-Devices)**，已登记机型的状态清单见 [`UniOHOS/devices`](https://github.com/UniOHOS/devices)。如需接入新芯片族或新机型，请阅读 [`DEVICE-GUIDELINES.zh-CN.md`](https://github.com/UniOHOS/.github/blob/main/DEVICE-GUIDELINES.zh-CN.md) 并在 [`UniOHOS/.github`](https://github.com/UniOHOS/.github/issues) 提交 **New Device Intake** Issue。

---

## 4. 社区交流渠道

- **GitHub Discussions**：[`UniOHOS/.github/discussions`](https://github.com/UniOHOS/.github/discussions)
- **QQ 群**：`913205784`
- **Telegram**：[`t.me/UniOHOS`](https://t.me/UniOHOS)
- **官方品牌资产**：[`brand/BRAND.zh-CN.md`](https://github.com/UniOHOS/.github/blob/main/brand/BRAND.zh-CN.md)

---

## 5. 致谢清单

UniOHOS 为独立开源实现，谨向以下上游开源项目与社区探索者致谢：

- **OpenHarmony 开源项目**（`Apache-2.0`）：提供核心操作系统架构、HDI/VDI 硬件抽象规范与系统服务接口契约。
- **Linux Kernel 与 AOSP**（`GPL-2.0` / `Apache-2.0`）：提供内核子系统、DRM/KMS、`DMA-BUF`、ConfigFS 与标准 UAPI 定义。
- **Mesa 3D（`PanVK` / `Turnip` / `Zink`）**（`MIT`）：提供开源 Vulkan / OpenGL 图形驱动栈支持。
- **`libhybris`**（`Apache-2.0`）：提供跨 C 库运行态桥接 Bionic 硬件驱动的架构参考。
- **`AnyHarmonyOS` 与 `AnyHarmonyOSNext`**：在非侵入式多级引导与兼容层方向上的早期社区实践与启发。
