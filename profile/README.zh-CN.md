[English](https://github.com/UniOHOS/.github/blob/main/profile/README.md) | **简体中文**

<p align="center">
  <img src="https://raw.githubusercontent.com/UniOHOS/.github/main/brand/logo.svg" width="88" height="88" alt="UniOHOS 社区徽章" />
</p>

<h1 align="center">UniOHOS</h1>

<p align="center">
  <strong>面向鸿蒙生态的跨平台移植开发与多硬件适配开源社区</strong>
</p>

<p align="center">
  <a href="https://uniohos.github.io/docs/zh/">文档站点</a> |
  <a href="https://github.com/UniOHOS/devices">支持机型索引</a> |
  <a href="https://github.com/UniOHOS-Devices">设备移植分组织</a> |
  <a href="https://github.com/UniOHOS/.github/blob/main/LEGAL.zh-CN.md">开源合规准则</a> |
  <a href="https://github.com/UniOHOS/.github/blob/main/DEVICE-GUIDELINES.zh-CN.md">设备移植指南</a>
</p>

> **开发阶段、合规脱敏说明与共建邀请**
>
> 当前项目仍处于**早期积极完善阶段**，相关文档、接口与仓库结构后续可能会发生重大变更，暂不具备生产稳定性，使用前请充分知悉相关风险。
>
> 同时，出于开源许可证、第三方商标与合规性考虑，公开仓库中的部分代码、配置与路径已作**脱敏、参数化或裁剪处理**，不包含任何闭源固件或不适合公开托管的内容；开发者在自有设备上构建或适配时，需结合自身环境阅读相关代码并自行修订、配置或补充后方可正常使用。十分欢迎各位开发者通过 Issue、Discussions 与 Pull Request 积极加入 UniOHOS，一起完善各模块与更多机型支持。

> **法律与商标非官方免责声明**
>
> **UniOHOS** 是面向鸿蒙生态移植开发与多硬件平台适配的独立非营利开源技术社区。
> 1. **非官方声明**：本社区与华为技术有限公司（Huawei）、开放原子开源基金会（OpenAtom Foundation）、小米科技有限责任公司（Xiaomi）、高通（Qualcomm）、联发科（MediaTek）、Arm Limited 或任何终端制造商**均无隶属、合作、授权或官方背书关系**。文档中提及的 `OpenHarmony`、`HarmonyOS`、`鸿蒙`、`Xiaomi`、`HyperOS`、`XRING`、`玄戒`、`Snapdragon`、`Dimensity` 等名称均为各自权利人的商标，此处仅依据商标法「指示性合理使用（Nominative Fair Use）」原则客观描述兼容硬件与接口规格。
> 2. **零专有二进制托管原则**：`UniOHOS` 与 `UniOHOS-Devices` 旗下所有 Git 源码仓库仅存放原创开源代码、构建配方与文档；**绝不存储、托管或再分发任何提取自商业零售设备的专有系统镜像、闭源动态库、闭源内核模块、可信应用、闭源固件或商业应用包**。

> **项目定位**
>
> UniOHOS 是面向**鸿蒙生态的跨设备移植与硬件适配开发社区**。本社区不托管任何商业设备的预编译刷机包，真机适配与系统构建请使用自有设备通过 [`UniOHOS/builder`](https://github.com/UniOHOS/builder) 在本地完成。

---

## 1. 社区定位与双组织结构

**UniOHOS** 致力于以独立开源实现的方式，构建面向鸿蒙生态的跨硬件适配底座（显示/音频/影像驱动适配层 `VDI`/`HDI`、GKI 6.x ABI 兼容内核补丁栈、进程内零拷贝 GPU 跳板与低开销双栈容器）。对于小米玄戒 `XRING`、高通 `Snapdragon`、联发科 `Dimensity`、瑞芯微 `Rockchip` 等主流硬件平台，**既可在本地合规使用设备自带闭源固件释放完整硬件能力，亦可独立开发其纯开源固件与驱动方案**。

为保持核心平台仓库长期简洁清晰，同时便于各芯片与机型团队独立协作，社区采用 **双组织结构**：

1. **[`UniOHOS`](https://github.com/UniOHOS)（核心平台组织，8 个核心、恢复与插件仓库）**：存放跨芯片通用运行态、跨芯片恢复核心引擎、本地构建与合成工具、GKI 内核校验工具箱、机型总索引、可选多协议独立插件集合、双语文档站与社区规范。
2. **[`UniOHOS-Devices`](https://github.com/UniOHOS-Devices)（独立设备与芯片移植组织）**：专门存放具体芯片平台的用户态硬件适配仓（`<厂商>-<芯片>-bsp`，`Apache-2.0`）与纯源码内核/设备树仓（`<厂商>-<芯片>-kernel`，`GPL-2.0-only`），按芯片族独立授权维护团队。同款芯片下的多台设备（如手机与平板）共享同一份 `bsp`（靠 `profiles/<厂商>/<代号>/` 区分板级配置）与同一份 `kernel`（靠多份设备树区分硬件），无需切分分叉分支。

---

## 2. 两种系统构建方向

| 维度 | 方式 A：基于开源 OpenHarmony 的纯开源 UniOHOS 系统 | 方式 B：结合本地自有固件的 BYOF 合成方向 |
| :--- | :--- | :--- |
| **系统来源** | 目前初步本质上就是开源 `OpenHarmony`（`uniohos-open-base-arm64.erofs`），可作为开发基座或纯开源系统实现。构建配方随 [`UniOHOS/builder`](https://github.com/UniOHOS/builder) 提供，预编译测试构建计划通过后续 CI Release 发布。 | 由设备持有人在本人电脑上读取自有已解锁设备的只读固件分区，经 [`UniOHOS/builder`](https://github.com/UniOHOS/builder) 校验 SHA-256 并叠加开源适配层在本地完成合成。 |
| **法律分发属性** | **100% 纯开源（`Apache-2.0`）**，基于公开源码透明构建，零闭源组件。 | **社区服务器 0 字节闭源固件托管**，仅分发开源构建工具与声明式 `device.yaml` 配方。 |
| **核心方向** | 面向纯开源系统运行、新平台基础启动验证、DRM/KMS 图形与开源 Mesa（`PanVK` / `Turnip`）驱动，以及独立开源固件研发。 | 在本地合规复用设备自带闭源固件，打通完整 GPU 加速、VPU/NPU/ISP、通信基带与双运行态容器体验。 |

---

## 3. 仓库导览

| 仓库 | 许可证 | 核心职责 |
| :--- | :--- | :--- |
| [`UniOHOS/.github`](https://github.com/UniOHOS/.github) | `MIT` | 组织主页、开源合规准则、设备移植指南、品牌规范与跨组织 CI。 |
| [`UniOHOS/docs`](https://github.com/UniOHOS/docs) | `CC-BY-4.0` | 中英双语文档站点源码、移植指南与架构说明。 |
| [`UniOHOS/core`](https://github.com/UniOHOS/core) | `Apache-2.0` | 跨芯片通用核心运行态、图形桥接与系统基础组件。 |
| [`UniOHOS/builder`](https://github.com/UniOHOS/builder) | `Apache-2.0` | 系统镜像构建、本地固件合成与测试工具链。 |
| [`UniOHOS/gki-sdk`](https://github.com/UniOHOS/gki-sdk) | `MIT` | 零外部依赖纯 Python GKI 6.x 内核 ABI/KMI/KCFI/BTF/DTB 离线校验工具箱。 |
| [`UniOHOS/devices`](https://github.com/UniOHOS/devices) | `Apache-2.0` | 支持机型登记索引与设备配置文件清单。 |
| [`UniOHOS/plugin`](https://github.com/UniOHOS/plugin) | 多协议独立授权 | 按子目录独立编译授权的可选扩展插件集合。 |
| [`UniOHOS/recovery`](https://github.com/UniOHOS/recovery) | `Apache-2.0` | 跨芯片通用图形恢复核心引擎、`HDC Sideload`、`Fastbootd` 与双协议启动控制。 |

各具体芯片平台的硬件适配仓（`*-bsp`）与内核/设备树仓（`*-kernel`）独立托管于 **[`UniOHOS-Devices`](https://github.com/UniOHOS-Devices)**，各已适配机型的硬件详情与状态清单请查看 [`UniOHOS/devices`](https://github.com/UniOHOS/devices)。如需提交新芯片族或新机型移植，请阅读 [`DEVICE-GUIDELINES.zh-CN.md`](https://github.com/UniOHOS/.github/blob/main/DEVICE-GUIDELINES.zh-CN.md) 并在 [`UniOHOS/.github`](https://github.com/UniOHOS/.github/issues) 提交 **New Device Intake** Issue。

---

## 4. 社区交流渠道

- **GitHub Discussions**：[`UniOHOS/.github/discussions`](https://github.com/UniOHOS/.github/discussions)
- **QQ 群**：`913205784`
- **Telegram**：[`t.me/UniOHOS`](https://t.me/UniOHOS)
- **官方品牌资产**：[`brand/BRAND.zh-CN.md`](https://github.com/UniOHOS/.github/blob/main/brand/BRAND.zh-CN.md)

---

## 5. 致谢清单

UniOHOS 为独立开源实现，建立在广泛的开源生态基础之上，谨向以下上游项目与社区先驱致谢：

- **OpenHarmony 开源项目**（`Apache-2.0`）：提供核心操作系统架构、HDI/VDI 硬件抽象规范与系统服务接口契约。
- **Linux Kernel 与 AOSP**（`GPL-2.0` / `Apache-2.0`）：提供内核子系统、DRM/KMS、`DMA-BUF`、ConfigFS 与标准 UAPI 接口定义。
- **Mesa 3D（`PanVK` / `Turnip` / `Zink`）**（`MIT`）：提供开源 Vulkan / OpenGL 图形驱动栈支持。
- **`libhybris`**（`Apache-2.0`）：提供跨 C 库运行态桥接 Bionic 硬件驱动的重要架构思路。
- **`AnyHarmonyOS` 与 `AnyHarmonyOSNext`**：感谢早期社区移植探索者在非侵入式多级引导与兼容层方向上的开创性实践与启发。
