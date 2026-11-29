[English](CONTRIBUTING.md) | **简体中文**

# UniOHOS 贡献指南

感谢参与 **UniOHOS** 社区建设！提交至 `UniOHOS` 与 `UniOHOS-Devices` 的所有代码与文档均须遵守以下开源工程规范与自动化门禁。

---

## 1. DCO 1.1 原创承诺签名（强制 `Signed-off-by`）

本社区所有仓库强制要求每个 Git 提交附带符合 [DCO 1.1](https://developercertificate.org/) 的 `Signed-off-by:` 签名（使用 `git commit -s`）。为保护个人隐私，我们推荐配置 GitHub 官方隐私保护邮箱（CI 不会拦截贡献者常用的个人或企业邮箱）：

```bash
git config user.name "YourGitHubHandle"
git config user.email "YourGitHubHandle@users.noreply.github.com"
git commit -s -m "feat(vdi): add panel mode timing parser"
```

每个提交说明末尾须包含：
```text
Signed-off-by: YourGitHubHandle <YourGitHubHandle@users.noreply.github.com>
```

---

## 2. 提交前合规自检清单

发起 Pull Request 前，请在本地逐项确认以下 6 条规范：

1. **零专有二进制**：严禁提交任何 `.so`、`.ko`、`.img`、`.erofs`、`.hap`、`.apk`、`.ta`、`.bin`、`.fw`、`.dtb`、`.dtbo`、`.o`、`.a`、`.pyc`、`.ttf`、`.otf` 或 `.sdf` 文件。
2. **零设备隐私、私钥与宿主机路径**：严禁泄漏设备序列号、IMEI、真实 MAC 地址、私钥文件（`PRIVATE KEY`）或个人开发机 `/home/<username>` 绝对路径。
3. **第三方商标规范与零提权框架**：代码与文件名中避免混入未授权第三方商业品牌商标，不夹带任何内核提权或隐匿对抗框架。
4. **标准 SPDX 许可证头**：新增源码文件顶部须标注与目标仓库匹配的 `SPDX-License-Identifier`（`Apache-2.0`、`MIT` 或 `GPL-2.0-only`）。
5. **脚本安全规范**：严禁在脚本中使用危险的递归强制删除命令，请使用受控的 `mktemp -d` 与 Python `pathlib` / `tempfile`。
6. **双组织零重复归仓路由**：
   - 跨芯片通用 C/C++/ArkTS 核心运行态 -> [`UniOHOS/core`](https://github.com/UniOHOS/core)（`Apache-2.0`）
   - 纯 Python 内核 ELF/DTB/KMI/BTF 离线校验工具 -> [`UniOHOS/gki-sdk`](https://github.com/UniOHOS/gki-sdk)（`MIT`）
   - 本地合成 CLI、Schema、`fs-tools` 与热调夹具 -> [`UniOHOS/builder`](https://github.com/UniOHOS/builder)（`Apache-2.0`）
   - 机型登记档案（`devices/<厂商>/<代号>/device.yaml`）-> [`UniOHOS/devices`](https://github.com/UniOHOS/devices)（`Apache-2.0`）
   - 可选独立扩展插件（`plugins/<id>/`）-> [`UniOHOS/plugin`](https://github.com/UniOHOS/plugin)（按插件子目录独立协议单纯聚合）
   - 特定芯片硬件适配与板级配置 `profiles/<厂商>/<代号>/` -> `UniOHOS-Devices/<厂商>-<芯片>-bsp`（`Apache-2.0`）
   - 纯文本 `.dts`/`.dtsi`、内核补丁与自定义 `.ko` 内核模块 C 源码 -> `UniOHOS-Devices/<厂商>-<芯片>-kernel`（`GPL-2.0-only`）
