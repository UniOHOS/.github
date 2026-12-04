[English](BRAND.md) | **简体中文**

# UniOHOS 品牌与视觉识别规范

## 1. 官方主徽章

官方矢量母版位于 [`logo.svg`](logo.svg)，由纯数学几何基元构成（`1024x1024` 视口，零位图、零滤镜）：

| 构成元素 | 精确几何参数 | 规范色值 |
| :--- | :--- | :--- |
| **底板圆角方框** | 超椭圆圆角矩形（`rx=224`） | 深邃曜石黑 `#090D16`（OLED 动效场景使用纯黑 `#000000`） |
| **上方纯白 O 环** | 同心正圆（`cx=512, cy=442, r=192, stroke=72`） | 纯白 `#FFFFFF` |
| **下方托举 U 弧** | 同心 108 度圆弧（`r=316, stroke=72, round cap`） | 钴蓝 `#0A59F7` |

## 2. 字体合规边界

- **严禁在 Git 仓库再分发闭源字体**：`UniOHOS` 与 `UniOHOS-Devices` 公开仓库不提交任何非 SIL OFL 商业字体文件（`.ttf`/`.otf`）或闭源字形轮廓路径。
- **字标渲染**：官方字标拼写为 `UniOHOS`。`UniOHOS/core/device-parts/bootanimation/` 内的原生 120Hz GPU 开机动画内置纯几何 SDF 兜底，并支持用户在本地构建机上基于本机字体生成 SDF 图集。

## 3. 使用边界

- 徽章四周保留不少于徽章宽度 15% 的留白，不随意拉伸变形。
- 展示 UniOHOS 徽章时不得与华为、海思、开放原子基金会、小米、高通、联发科或 Arm 官方标识混淆或暗示官方背书。

- **开源合规与贡献**：仅接收纯文本源码与配置（不含任何闭源固件或编译二进制），提交须附带 DCO 1.1 签名（`git commit -s`），详见 [`LEGAL.zh-CN.md`](https://github.com/UniOHOS/.github/blob/main/LEGAL.zh-CN.md) 与 [`CONTRIBUTING.zh-CN.md`](https://github.com/UniOHOS/.github/blob/main/CONTRIBUTING.zh-CN.md)。
- **非官方声明**：本项目为独立开源社区维护，与各芯片及终端厂商无隶属或背书关系，文中品牌名称仅用于硬件兼容说明。
