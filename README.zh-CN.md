[English](README.md) | **简体中文**

# UniOHOS/.github

**UniOHOS** 组织级开源合规准则、设备移植指南、品牌视觉规范、Issue/PR 模板与跨组织（`UniOHOS` + `UniOHOS-Devices`）可复用 CI 合规门禁仓库。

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

## 目录索引

- [`profile/README.zh-CN.md`](profile/README.zh-CN.md)（[English](profile/README.md)）：GitHub 组织公开主页。
- [`LEGAL.zh-CN.md`](LEGAL.zh-CN.md)（[English](LEGAL.md)）：开源合规与知识产权准则。
- [`DEVICE-GUIDELINES.zh-CN.md`](DEVICE-GUIDELINES.zh-CN.md)（[English](DEVICE-GUIDELINES.md)）：设备移植前提、工程支持状态分级与维护归档规则。
- [`CONTRIBUTING.zh-CN.md`](CONTRIBUTING.zh-CN.md)（[English](CONTRIBUTING.md)）：DCO 1.1 原创签名、SPDX 许可证头与双组织归仓路由。
- [`CODE_OF_CONDUCT.zh-CN.md`](CODE_OF_CONDUCT.zh-CN.md)（[English](CODE_OF_CONDUCT.md)）：社区行为准则。
- [`SECURITY.zh-CN.md`](SECURITY.zh-CN.md)（[English](SECURITY.md)）：安全漏洞披露策略。
- [`brand/BRAND.zh-CN.md`](brand/BRAND.zh-CN.md)（[English](brand/BRAND.md)）与 [`brand/logo.svg`](brand/logo.svg)：官方纯扁平几何矢量徽章与品牌使用规范。
- [`.github/workflows/reusable-hygiene-gate.yml`](.github/workflows/reusable-hygiene-gate.yml)：跨组织可复用的零二进制、零隐私、合规与 DCO 1.1 CI 门禁。
