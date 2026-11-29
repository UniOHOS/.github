[English](LEGAL.md) | **简体中文**

# UniOHOS 开源合规与知识产权准则

> **法律与商标非官方免责声明**
>
> **UniOHOS** 是面向鸿蒙生态移植开发与多硬件平台适配的独立非营利开源技术社区。
> 1. **非官方声明**：本社区与华为技术有限公司（Huawei）、开放原子开源基金会（OpenAtom Foundation）、小米科技有限责任公司（Xiaomi）、高通（Qualcomm）、联发科（MediaTek）、Arm Limited 或任何终端制造商**均无隶属、合作、授权或官方背书关系**。文档中提及的 `OpenHarmony`、`HarmonyOS`、`鸿蒙`、`Xiaomi`、`HyperOS`、`XRING`、`玄戒`、`Snapdragon`、`Dimensity` 等名称均为各自权利人的商标，此处仅依据商标法「指示性合理使用（Nominative Fair Use）」原则客观描述兼容硬件与接口规格。
> 2. **零专有二进制托管原则**：`UniOHOS` 与 `UniOHOS-Devices` 旗下所有 Git 源码仓库仅存放原创开源代码、构建配方与文档；**绝不存储、托管或再分发任何提取自商业零售设备的专有系统镜像、闭源动态库、闭源内核模块、可信应用、闭源固件或商业应用包**。

---

## 核心合规原则

### 1. 零专有二进制托管（区分 Git 源码仓与 GitHub Releases 边界）
- **Git 源码仓库**：**`UniOHOS`** 与 **`UniOHOS-Devices`** 旗下任何代码仓库、分支与标签的受控文件必须全部为人类可读的 UTF-8 纯文本源码、声明式配置、文档或合法相对软链接；**严禁任何类型的二进制产物**（`.so`、`.ko`、`.img`、`.erofs`、`.hap`、`.apk`、`.ta`、`.bin`、`.fw`、`.dtb`、`.dtbo`、`.o`、`.a`、`.pyc`、`.ttf`、`.otf`、`.sdf`）进入 Git 历史。
- **GitHub Releases 发布区**：严禁上传任何提取自商业设备或闭源 SDK 的专有二进制文件。Releases 仅允许托管**由公开纯开源源码经透明 CI 流水线编译、附带完整溯源清单与校验值**的 `Apache-2.0` / `MIT` 开源产物。

### 2. `Apache-2.0`、`GPL-2.0-only` 与独立插件的许可证物理隔离
Linux 内核补丁、纯文本设备树（`.dts`/`.dtsi`）、衍生自 GPLv2 的内核级加速代码与自定义树外 `.ko` 内核模块 C 源码一律独立存放于 `UniOHOS-Devices/<厂商>-<芯片>-kernel`（`GPL-2.0-only`）仓库并完整保留原作者版权声明；独立开源用户态 `VDI`/`HDI`、`Sidecar` 与 `Hybris` 严格通过标准系统调用（`Linux-syscall-note` 边界）与内核解耦，独立存放于 `Apache-2.0` 仓库（`UniOHOS/core` 与 `UniOHOS-Devices/<厂商>-<芯片>-bsp`）。带有强著佐权或混合上游协议的可选扩展插件（如 `GPL-2.0-or-later` 的 `plugins/cb1-hdr`）统一归口于 [`UniOHOS/plugin`](https://github.com/UniOHOS/plugin)，按子目录独立编译为各自独立的动态库产物（符合 GPLv2 第 2 条单纯聚合原则），不与 `Apache-2.0` 仓库静态链接。

### 3. 合法设备与安全完整性底线
本社区工程实践面向用户本人合法持有并解锁的设备。严禁提交商业应用商店鉴权伪造、云端激活锁绕过或提取 DRM 私钥的代码；生物识别与硬件密钥库一律执行硬件级 **`Fail-Closed`（失败即拒绝）**。

### 4. 第三方商业商标合规
代码、脚本、文件名及公开文档中不得混入未经授权的第三方商业品牌商标；设备私有校准资产一律留存于用户本机只读分区，不进入公开源码仓库。

### 5. 官方仓库零提权与零隐匿对抗补丁
官方全部分支不内置任何内核提权框架或挂载隐藏、风控对抗补丁。

### 6. DCO 1.1 原创签名与全自动合规门禁
两个组织下所有仓库的每个提交均须包含符合 **DCO 1.1** 的 `Signed-off-by:` 原创承诺签名（`git commit -s`），且所有 PR 必须 100% 通过 `reusable-hygiene-gate.yml` 自动化扫描后方可评审合入。

---

## 知识产权与商标反馈窗口

UniOHOS 充分尊重所有上游作者与权利人的知识产权及商标权益。如任何权利人、开源项目维护者或机构认为 `UniOHOS` 或 `UniOHOS-Devices` 旗下仓库中的任一文件、标识、署名或文档表述存在疑义、需要补充归属或申请移除：
- 可直接在 [`UniOHOS/.github`](https://github.com/UniOHOS/.github/security/advisories/new) 提交公开合规 Issue 或 **GitHub 私密安全/合规报告**，注明仓库名、精确文件路径及诉求。
- 社区维护者将及时核实并完成合理的修正或移除处理。
