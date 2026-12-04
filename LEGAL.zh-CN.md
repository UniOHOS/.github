[English](LEGAL.md) | **简体中文**

# UniOHOS 开源合规与知识产权准则

> **法律与商标非官方免责声明**
>
> **UniOHOS** 是面向开源鸿蒙生态移植与多硬件适配的独立非营利开源技术社区。
> 1. **非官方声明**：本社区与华为技术有限公司（Huawei）、海思（HiSilicon）、开放原子开源基金会（OpenAtom Foundation）、小米科技有限责任公司（Xiaomi）、高通（Qualcomm）、联发科（MediaTek）、Arm Limited 或任何终端厂商**均无隶属、合作、授权或官方背书关系**。文中出现的 `OpenHarmony`、`HarmonyOS`、`鸿蒙`、`HiSilicon`、`Kirin`、`Qingyun`、`Xiaomi`、`HyperOS`、`XRING`、`玄戒`、`Snapdragon`、`Dimensity`、`Arm` 等名称均归各自权利人所有，仅用于客观说明硬件兼容范围。
> 2. **零专有二进制托管**：`UniOHOS` 与 `UniOHOS-Devices` 的 Git 仓库仅存放开源代码、构建配方与文档，**不存储、托管或再分发任何提取自商业设备的系统镜像、闭源动态库、闭源内核模块、可信应用、闭源固件或商业应用包**。

---

## 核心合规原则

### 1. 零专有二进制托管（区分 Git 源码仓与 GitHub Releases 边界）
- **Git 源码仓库**：`UniOHOS` 与 `UniOHOS-Devices` 旗下受控文件限于 UTF-8 源码、声明式配置、纯文本文档、矢量 `.svg`、文档目录（`docs/`、`brand/`、`assets/`）内的配图或有效相对软链接；严禁提交任何编译产物、闭源固件或商业包（`.so`、`.ko`、`.img`、`.erofs`、`.hap`、`.apk`、`.ta`、`.bin`、`.fw`、`.dtb`、`.dtbo`、`.aml`、`.o`、`.a`、`.pyc`、`.ttf`、`.otf`、`.sdf`）。
- **GitHub Releases 发布区**：严禁上传任何提取自商业设备或闭源 SDK 的专有二进制文件。Releases 仅允许托管由公开开源源码经透明构建、附带源码溯源与校验值的开源产物（按对应仓库的开源许可证发布，涵盖 `Apache-2.0`、`MIT` 以及 `GPL-2.0` 内核与插件构建产物）。

### 2. `Apache-2.0`、`GPL-2.0-only` 与多协议插件的边界隔离
- **内核与用户态物理分仓（`Linux-syscall-note`）**：Linux 内核补丁、纯文本设备树/ACPI 源码（`.dts`/`.dtsi`/`.asl`）与自定义树外内核模块 C 源码独立存放于 `UniOHOS-Devices/<厂商>-<芯片>-kernel`（`GPL-2.0-only`）并保留上游版权声明；用户态 `VDI`/`HDI`、`Sidecar` 与 `Hybris` 桥接严格经由标准 Linux 系统调用交互，独立存放于 `Apache-2.0` 仓库（`UniOHOS/core`、`UniOHOS/recovery` 与 `UniOHOS-Devices/<厂商>-<芯片>-bsp`）。
- **可选多协议插件（`UniOHOS/plugin`）**：采用强著佐权或混合上游协议的可选插件（如 `GPL-2.0-or-later` 的 `plugins/cb1-hdr`）独立归口于 [`UniOHOS/plugin`](https://github.com/UniOHOS/plugin)。在**仓库与分发介质层**，顶层 `Apache-2.0` 脚手架与各插件子目录遵循 `GPLv2 Section 2` 单纯聚合原则，不与 `UniOHOS/core` 或 `*-bsp` 静态链接；在**运行时层**，将 `GPL-2.0-or-later` 动态库载入 `Apache-2.0` 宿主进程时，组合整体按 `GPL-3.0-or-later` 兼容条款运行（`Apache-2.0` 与 `GPL-3.0` 兼容），若需宿主进程严格保持纯 `Apache-2.0`，须通过独立进程（CLI 或 IPC）调用。

### 3. 合法设备与安全完整性底线
社区工作面向用户本人合法持有并解锁的设备。禁止提交商业应用商店鉴权伪造、云端激活锁绕过或提取 DRM 私钥的代码；生物识别与硬件密钥库执行 **`Fail-Closed`（失败即拒绝）** 语义。

### 4. 第三方商业商标合规
代码、脚本、文件名及公开文档中不得混入未经授权的第三方商业品牌商标；设备私有校准资产留存于用户本机只读分区，不进入公开仓库。

### 5. 官方仓库零提权与零隐匿对抗补丁
官方分支不内置内核提权框架或挂载隐藏、风控对抗补丁。

### 6. DCO 1.1 签名与自动化门禁
两个组织下所有仓库的提交均须携带符合 **DCO 1.1** 的 `Signed-off-by:` 签署行（`git commit -s`），所有 PR 须通过 `reusable-hygiene-gate.yml` 校验后方可合入。

---

## 知识产权与商标反馈渠道

UniOHOS 尊重所有上游作者与权利人的知识产权及商标权益。如任何权利人、上游维护者或机构认为 `UniOHOS` 或 `UniOHOS-Devices` 旗下仓库中的任一文件、标识、署名或文档表述存在疑义、需要补充归属或申请移除：
- 可在 [`UniOHOS/.github/issues`](https://github.com/UniOHOS/.github/issues) 提交公开 Issue，或通过 [`UniOHOS/.github/security/advisories/new`](https://github.com/UniOHOS/.github/security/advisories/new) 提交 **GitHub 私密报告**，注明仓库名、精确文件路径及诉求。
- 社区维护者将及时核实并处理合理的修正或移除请求。
