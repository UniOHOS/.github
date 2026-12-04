[English](CONTRIBUTING.md) | **简体中文**

# UniOHOS 贡献指南

提交至 `UniOHOS` 与 `UniOHOS-Devices` 的代码与文档统一遵循以下签名与合规规范。

---

## 1. DCO 1.1 原创声明签名（强制 `Signed-off-by`）

每个 Git 提交须附带符合 [DCO 1.1](https://developercertificate.org/) 的 `Signed-off-by:` 签署行（`git commit -s`）。如需在公开提交历史中隐藏个人邮箱，可配置 GitHub 隐私保护邮箱（在 GitHub 账号 Email 设置中查看；CI 同样接受常规个人或企业邮箱）：

```bash
git config user.name "YourGitHubHandle"
git config user.email "<ID>+YourGitHubHandle@users.noreply.github.com"
git commit -s -m "feat(vdi): add panel mode timing parser"
```

提交说明末尾须包含：
```text
Signed-off-by: YourGitHubHandle <<ID>+YourGitHubHandle@users.noreply.github.com>
```

---

## 2. 提交前合规自检清单

发起 Pull Request 前，请在本地核对以下 6 项：

1. **零专有二进制**：不提交 `.so`、`.ko`、`.img`、`.erofs`、`.hap`、`.apk`、`.ta`、`.bin`、`.fw`、`.dtb`、`.dtbo`、`.aml`、`.o`、`.a`、`.pyc`、`.ttf`、`.otf` 或 `.sdf` 文件（文档配图可放在 `docs/`、`brand/` 或 `assets/` 下）。
2. **零设备隐私、私钥与个人开发机路径**：清理设备序列号、IMEI、真实 MAC 地址、私钥文件（`PRIVATE KEY`）与本机 `/home/<username>/` 绝对路径。
3. **第三方商标规范与零提权框架**：代码与文件名避免混入未授权商业品牌商标，不夹带内核提权或隐匿对抗框架。
4. **标准 SPDX 许可证头**：新增源码文件顶部标注与目标仓库匹配的 `SPDX-License-Identifier`（`Apache-2.0`、`MIT` 或 `GPL-2.0-only`）。
5. **脚本可移植性**：避免写死本机路径，妥善引用变量并使用受控临时目录（`mktemp -d` / Python `tempfile`）。
6. **双组织归仓路由（避免跨仓复制）**：
   - 跨芯片通用 C/C++/ArkTS 核心运行态 -> [`UniOHOS/core`](https://github.com/UniOHOS/core)（`Apache-2.0`）
   - 跨芯片通用图形恢复核心引擎 -> [`UniOHOS/recovery`](https://github.com/UniOHOS/recovery)（`Apache-2.0`）
   - 纯 Python 内核 ELF/DTB/KMI/BTF 离线校验工具 -> [`UniOHOS/gki-sdk`](https://github.com/UniOHOS/gki-sdk)（`MIT`）
   - 构建 CLI、Schema、`fs-tools` 与热调夹具 -> [`UniOHOS/builder`](https://github.com/UniOHOS/builder)（`Apache-2.0`）
   - 机型登记档案（`devices/<厂商>/<代号>/device.yaml`）-> [`UniOHOS/devices`](https://github.com/UniOHOS/devices)（`Apache-2.0`）
   - 可选独立扩展插件（`plugins/<id>/`）-> [`UniOHOS/plugin`](https://github.com/UniOHOS/plugin)（按各插件独立 `LICENSE`）
   - 特定芯片用户态硬件适配与板级配置 `profiles/<厂商>/<代号>/` -> `UniOHOS-Devices/<厂商>-<芯片>-bsp`（`Apache-2.0`）
   - 纯文本 `.dts`/`.dtsi`/`.asl`、内核补丁与树外内核模块 C 源码 -> `UniOHOS-Devices/<厂商>-<芯片>-kernel`（`GPL-2.0-only`）
