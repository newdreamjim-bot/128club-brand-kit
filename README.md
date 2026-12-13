# 128 俱乐部（128 CLUB）官方品牌视觉包 v2.1

在线展示页：<https://newdreamjim-bot.github.io/128club-brand-kit/>  
发布版本：`v2.1.0` · 统一内存晶格图腾（Unified Memory Silicon Lattice Emblem）& 3D 金属微距电影片尾 v3.1

本品牌包提供 **128 俱乐部（128 CLUB）** 官方视觉母标全套纯矢量 SVG、超清 PNG、3D 金属微距电影片尾 v3.1 母带与独立无损声标 WAV、一键压缩包及视觉使用规范，供嘉宾海报、活动物料、视频片尾、表单抬头与自动化工作流直取。

---

## 分发架构与目录说明

为保持线上静态仓库轻量且所有公开直链稳定可达，本品牌包采用分层托管结构：

- **GitHub Pages（`main:/`）**：托管展示页 `index.html`、`README.md` 与 `assets/` 目录下的 **9 份纯矢量 SVG**（`assets/128club-*.svg`）。
- **GitHub Release `v2.1.0`（最新片尾与声标母带）**：托管 **3D 金属微距片尾 v3.1 四件套**（`1080p60` / `4K60` / `静音版` / `独立无损声标 WAV`）。
- **GitHub Release `v2.0.0`（视觉母标与封面模板）**：托管 `128club-brand-kit-v2.0.zip`、**9 张无损超清 PNG**（`128club-*.png`）以及 `16:9` 嘉宾首帧封面模板示例（历史片尾版本完整归档保留）。
- **ZIP 压缩包目录结构（解压后共 19 个干净文件）**：
  - `svg/`：9 份纯矢量 SVG
  - `png/`：9 张超清 PNG
  - `README.md`：本品牌使用规范（与仓库根 `README.md` 逐字节一致）

---

## 一键下载（Release `v2.0.0`）

- 完整矢量与位图压缩包（19 文件）：  
  [`128club-brand-kit-v2.0.zip`](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-brand-kit-v2.0.zip)

---

## 设计语言与 4 模块几何结构

主标以统一内存硅晶格与精密 CNC 硬件徽章为灵感，在 `1:1` 正方形模块网格中以等宽负空间通道与严格 `45°` 倒角构筑出抽象的 `128` 拓扑结构：

| 语义 ID | 模块名称 | 几何与视觉角色 |
| :--- | :--- | :--- |
| `block-pillar` | 左竖柱（Pillar） | 贯通全高，左上与左下 `45°` 外轮廓倒角，确立垂直基准与「1」的秩序感 |
| `block-top-bar` | 上中横条（Top Bar） | 齐平顶边，位于左柱与折臂之间，构成顶部闭环节奏 |
| `block-bus-arm` | 中右折臂（Unified Bus Arm） | 右上 `45°` 切入、右下肘 `45°` 弯折、左上肩 `45°` 垂直贯通到底边，象征高速统一内存总线 |
| `block-titanium-core` | 右下核心块（Titanium Core） | 齐平右边与底边，左上与右下 `45°` 平行倒角，独立以钛金色高亮核心算力单元 |

> 全部 9 份 SVG 均严格保留上述 4 个语义 `<path id="...">`（包裹于 `<g id="emblem-128">`），且所有中英文文字均已 100% 转曲为纯数学 `<path>`（**0 `<text>` 标签、0 外部字体依赖、0 位图嵌图**），可直接用于印刷、前端内联与 60fps 动效工程。

---

## 品牌主标与图腾资产清单（9 SVG + 9 PNG）

> 纯矢量 SVG 由 GitHub Pages `assets/` 托管；超清无损 PNG 由 GitHub Release `v2.0.0` 托管（ZIP 内分别归档于 `svg/` 与 `png/`）。

| 资产名称 | PNG 尺寸 | 底色 | 适用场景 | 直链下载 |
| :--- | :--- | :--- | :--- | :--- |
| `128club-lockup-horizontal-dark` | `1600 × 420` | 透明底 | 暗色网页抬头、活动海报、深色 PPT 与视频片头 | [SVG](https://newdreamjim-bot.github.io/128club-brand-kit/assets/128club-lockup-horizontal-dark.svg) · [PNG](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-lockup-horizontal-dark.png) |
| `128club-lockup-horizontal-light` | `1600 × 420` | 透明底 | 腾讯问卷顶部 Logo、白底海报与浅色文档抬头 | [SVG](https://newdreamjim-bot.github.io/128club-brand-kit/assets/128club-lockup-horizontal-light.svg) · [PNG](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-lockup-horizontal-light.png) |
| `128club-lockup-stacked-dark` | `1024 × 1024` | 透明底 | 居中展示封面、主视觉海报与片尾定格锁位 | [SVG](https://newdreamjim-bot.github.io/128club-brand-kit/assets/128club-lockup-stacked-dark.svg) · [PNG](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-lockup-stacked-dark.png) |
| `128club-emblem-dark` | `1024 × 1024` | 透明底 | 暗底单图腾主用（画廊象牙白 + 香槟钛金） | [SVG](https://newdreamjim-bot.github.io/128club-brand-kit/assets/128club-emblem-dark.svg) · [PNG](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-emblem-dark.png) |
| `128club-emblem-light` | `1024 × 1024` | 透明底 | 浅底单图腾主用（黑曜炭 + 深钛金） | [SVG](https://newdreamjim-bot.github.io/128club-brand-kit/assets/128club-emblem-light.svg) · [PNG](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-emblem-light.png) |
| `128club-icon-dark` | `1024 × 1024` | `#0E0E11` 实底 | 官方主头像、App Icon、GitHub/社群圆方裁切安全版 | [SVG](https://newdreamjim-bot.github.io/128club-brand-kit/assets/128club-icon-dark.svg) · [PNG](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-icon-dark.png) |
| `128club-icon-light` | `1024 × 1024` | `#F5F2EB` 实底 | 浅色系头像、卡片角标、贴纸与印刷标徽 | [SVG](https://newdreamjim-bot.github.io/128club-brand-kit/assets/128club-icon-light.svg) · [PNG](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-icon-light.png) |
| `128club-icon-1bit-black` | `1024 × 1024` | 透明底纯黑 | 浅底单色印章、激光雕刻、黑白文档盖章 | [SVG](https://newdreamjim-bot.github.io/128club-brand-kit/assets/128club-icon-1bit-black.svg) · [PNG](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-icon-1bit-black.png) |
| `128club-icon-1bit-white` | `1024 × 1024` | 透明底纯白 | 视频透明角标、深色摄影底图叠加、单色丝印 | [SVG](https://newdreamjim-bot.github.io/128club-brand-kit/assets/128club-icon-1bit-white.svg) · [PNG](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-icon-1bit-white.png) |

---

## 3D 金属微距片尾 v3.1、独立无损声标与封面模板（Release `v2.1.0` + `v2.0.0`）

最新 v3.1 片尾四件套采用 **3D 金属微距片尾 · 60fps BT.709 · 1080p60 / 4K60 / 静音版 / 独立无损声标 WAV** 标准交付：全部三条视频均为 `3.000s`（180 帧、60fps CFR、H.264 High、BT.709 `1/1/1`、末帧全黑），有声版母带响度为 `-16.0 LUFS` / `-2.0 dBTP`（兼容单声道折合），静音伴生版音轨采样全零。

| 文件名 | 规格与体积 | 说明 | 直链下载 |
| :--- | :--- | :--- | :--- |
| `128club-outro-v31-1080p60.mp4` | 1080p 60fps BT.709 · 1.59 MB | **v3.1 主版**：3D 金属微距片尾含定制电影声标，适合常规分享与成片直接拼接 | [下载 MP4 (v2.1.0)](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.1.0/128club-outro-v31-1080p60.mp4) |
| `128club-outro-v31-4k60.mp4` | 4K 60fps BT.709 · 5.19 MB | **v3.1 4K 母带**：3840×2160 剪辑大师母带版，含定制电影声标 | [下载 MP4 (v2.1.0)](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.1.0/128club-outro-v31-4k60.mp4) |
| `128club-outro-v31-silent-1080p60.mp4` | 1080p 60fps BT.709 · 1.50 MB | **v3.1 静音版**：全零静音伴生版，适合已含配乐或需自定义收尾音频的成片 | [下载 MP4 (v2.1.0)](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.1.0/128club-outro-v31-silent-1080p60.mp4) |
| `outro_v31_audio_only.wav` | 3.000s PCM 24-bit 48kHz · 864 KB | **v3.1 独立无损声标 WAV**：立体声母带（`-16.0 LUFS` / `-2.0 dBTP`） | [下载 WAV (v2.1.0)](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.1.0/outro_v31_audio_only.wav) |
| `128club-intro-cover-v2-16x9.png` | 1920×1080 PNG · 160 KB | **模板示例（v2.0.0）**：16:9 嘉宾首帧封面排版参考示例，实际发布时请替换为当期期号、主题与主讲人信息 | [下载模板示例 PNG](https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-intro-cover-v2-16x9.png) |

---

## 官方色彩 Token

| 名称 | HEX | 用途说明 |
| :--- | :--- | :--- |
| 影院曜黑（Cinema Obsidian） | `#0E0E11` | 暗色方形图标实底与深邃影院级展示底色 |
| 黑曜炭（Obsidian Charcoal） | `#111317` | 浅底主图腾三块与全部浅底主文字前景 |
| 画廊象牙白（Gallery Ivory） | `#F5F2EB` | 暗底主图腾三块、暗底主文字与浅色图标实底 |
| 香槟钛金（Champagne Titanium） | `#C8A96E` | 暗底核心块（`block-titanium-core`）与品牌强调色 |
| 深钛金（Deep Titanium） | `#9E7D43` | 浅底核心块（`block-titanium-core`）专用高对比金 |
| 氧化铝灰（Anodized Aluminum） | `#8E95A2` | 暗底英文副标（`128 CLUB`）与次级说明文字 |

---

## 最小留白与禁用红线

- **最小安全留白 `0.25H`**：图腾或组合主标四周至少保留主体高度 `25%`（`0.25H`）的净空区域，避免贴边裁切或与相邻文案拥挤。
- **头像安全区**：方形实底图标（`128club-icon-dark` / `128club-icon-light`）已按 `65.6%` 光学占比内置圆形与圆角方形裁切安全边距，请直接使用原图，勿二次放大裁切。
- **严禁破坏结构**：严禁非等比拉伸、倾斜旋转、更改 4 模块相对位置与通道间隙、或私自替换核心块配色。
- **严禁廉价特效**：严禁添加霓虹外发光、重阴影、彩虹渐变、浮雕描边，或在主标上叠加二维码、广告贴片与导流文字。

---

## 命令行快速拉取（`curl`）

```bash
# 一键拉取完整品牌包 ZIP（Release v2.0.0）
curl -fsSLO https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-brand-kit-v2.0.zip

# 按需拉取纯矢量 SVG（GitHub Pages 静态直链）
curl -fsSLO https://newdreamjim-bot.github.io/128club-brand-kit/assets/128club-lockup-horizontal-dark.svg
curl -fsSLO https://newdreamjim-bot.github.io/128club-brand-kit/assets/128club-lockup-horizontal-light.svg
curl -fsSLO https://newdreamjim-bot.github.io/128club-brand-kit/assets/128club-emblem-dark.svg

# 按需拉取超清 PNG（Release v2.0.0）
curl -fsSLO https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-lockup-horizontal-dark.png
curl -fsSLO https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-lockup-horizontal-light.png
curl -fsSLO https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-icon-dark.png

# 按需拉取 3D 金属微距片尾 v3.1 与独立无损声标 WAV（Release v2.1.0）
curl -fsSLO https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.1.0/128club-outro-v31-1080p60.mp4
curl -fsSLO https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.1.0/128club-outro-v31-4k60.mp4
curl -fsSLO https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.1.0/128club-outro-v31-silent-1080p60.mp4
curl -fsSLO https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.1.0/outro_v31_audio_only.wav

# 按需拉取 16:9 嘉宾首帧封面模板示例（Release v2.0.0）
curl -fsSLO https://github.com/newdreamjim-bot/128club-brand-kit/releases/download/v2.0.0/128club-intro-cover-v2-16x9.png
```
