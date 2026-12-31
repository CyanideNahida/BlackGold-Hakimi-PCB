# 黑金老吴 · BlackGold Hakimi PCB Art

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey.svg)](LICENSE)
[![No Claude: MITNC-1.0](https://img.shields.io/badge/No_Claude-MITNC--1.0-red.svg)](LICENSE)

> **纯粹黑金三阶物理材质 PCB 艺术板（零丝印 · 零钻孔 · 零彩印）**  
> **Pure Black-Soldermask, 35 μm Copper-Relief & ENIG Gold PCB Art Plaque (Zero Silkscreen · Zero Drills)**

![BlackGold Hakimi Dual-Side Preview](images/studio_dual.png)

> **姊妹收藏版已开源**：同尺寸 `99.57 × 66.42 mm` 黑金工艺对卡 **[黑金龙娘 · BlackGold Codex PCB](https://github.com/CyanideNahida/BlackGold-Codex-PCB)** 现已同步发布，文末附 1:1 实寸双卡合影。

---

## 项目简介 / Overview

**黑金老吴（BlackGold Hakimi）** 是一块面向嘉立创 EDA 专业版（EasyEDA Pro）制作的 `99.57 × 66.42 mm` 双面无孔纯艺术 PCB。

整块板子**完全不使用彩色丝印、普通白油丝印或任何位图贴图**，仅借助双层板最原生的**黑油阻焊 + 1 oz 覆铜微浮雕 + 沉金（ENIG）**三种物理表面状态，结合纯原生矢量 `FILL / POLY` 图元呈现正反两面呼应的视觉层次：

- **正面（Obverse）**：居中呈现黑金版画风格的哈基米角色主视觉，以指尖悬浮的四芒星为圆心向外荡开整片 35 μm 黑油下覆铜同心波纹，左右点缀星光与猫爪元素；
- **背面（Reverse）**：以中央 `G` 核心与 45° 沉金走线串联起 Google 生态家族图标（含 Antigravity、Gemini、Android、Chrome、YouTube、Gmail、Drive、Maps、Photos、Cloud、Play、NotebookLM），同样以中央核心向外扩散同心波纹，并在四角埋入隐藏的黑油覆铜小猫爪彩蛋，底部以 `Montserrat` 铭刻 **`Attention Is All You Need`**。

---

## 三阶物理材质原理 / Three-Material Craftsmanship

通过精细控制顶底层铜箔（`L1 / L2`）与阻焊开窗（`L5 / L6`）的布尔组合，在同一块黑色双层 PCB 上实现三种不同的物理高度与光学反射：

| 铜箔层 (`L1/L2`) | 阻焊开窗 (`L5/L6`) | 实物表面工艺 | 视觉与触感效果 |
| :---: | :---: | :--- | :--- |
| 有 | 有 | 裸铜沉金（ENIG） | 暖调金属高光金色主图案 |
| 有 | 无 | 黑色阻焊覆盖 35 μm 铜箔 | 略微凸起的暗光微浮雕（同心波纹与隐藏猫爪，侧光显现） |
| 无 | 无 | 黑色阻焊覆盖 FR-4 基材 | 沉静低位的纯黑底面 |
| 无 | 有 | 裸露 FR-4 基材 | 本项目严格为 **`0.00%`**（零露基材） |

```text
         沉金主视觉           35 μm 覆铜微浮雕          纯黑底面
                              ████████████ 黑油
         ░░░░░░░░ ENIG        ████████████
         ▓▓▓▓▓▓▓▓             ▓▓▓▓▓▓▓▓▓▓▓▓             ████████████
         ▓ 铜箔 ▓             ▓   铜箔   ▓             █   黑油   █
 ────────────────────────────────────────────────────────────────────
                               FR-4 基材 (1.6 mm)
```

![Three-Material Breakdown](images/material_breakdown.png)

---

## 斜光 35 μm 暗铜微浮雕实景仿真 / Oblique 35 μm Copper-Relief Showcase

在低角度侧光下，被黑色阻焊覆盖的 1 oz（35 μm）同心星轨波纹与背面四角隐藏猫爪彩蛋会呈现出细腻的暗金浮雕质感：

![BlackGold Hakimi Obverse Oblique Relief](images/oblique_front.png)

![BlackGold Hakimi Reverse Oblique Relief](images/oblique_back.png)

---

## 平面全景与细节微距 / Flat Overview & Macro Details

![BlackGold Hakimi Flat Preview](images/hero_preview.png)

![Macro Detail Inspection](images/detail_macro.png)

---

## 黑金收藏板姊妹套装 / BlackGold Collector Series Duo

本作与同尺寸 `99.57 × 66.42 mm` 姊妹作 **[黑金龙娘 · BlackGold Codex PCB](https://github.com/CyanideNahida/BlackGold-Codex-PCB)** 共用统一的三阶黑金工艺语言，可成对装裱或并排摆放收藏：

![BlackGold Collector Series 1:1 Scale Duo](images/series_duo.png)

---

## 工程规格与实测数据 / Verified Specifications

| 参数项 | 实测数值 | 说明 |
| :--- | :--- | :--- |
| **工程格式** | EasyEDA Pro `.epro2` (`v4.1.140`) | 原生矢量 `FILL`（`1,266` 个，`86,390` 顶点）+ 外框 `POLY` |
| **外形尺寸** | **`99.57 × 66.42 mm`**（横版） | `3920.1 × 2615 mil`，卡在 `100 × 100 mm` 常规打样区间内 |
| **外形圆角** | `R3.50 mm` | 完整无开孔纯艺术板 |
| **钻孔 / 焊盘 / 过孔** | **`0` / `0` / `0`** | 无安装孔、无挂绳槽、无器件封装 |
| **丝印 / 贴图图元** | **`0` / `0`** | 不使用 L3/L4 丝印层及 OBJ/IMAGE 贴图 |
| **露铜（沉金）利用率** | **`18.387%`**（嘉立创 EDA 实测） | 总露铜 `3.761 inch²` / 双面基准 `2 × 10.228 inch²`，符合常规免费沉金面积区间 |
| **覆铜微浮雕占比** | 正面 `10.24%` / 背面 `10.25%` | 精确原生矢量积分统计 |
| **裸露 FR-4 面积** | **`0.00%`** | 顶底层阻焊开窗均完全落在铜箔区域内 |
| **最小板边安全退让** | 正面 `1.656 mm` / 背面 `1.662 mm` | 远高于板厂 `0.20–0.40 mm` 常规板边铜距底线 |

---

## 嘉立创打板下单指南 / JLCPCB Fabrication Guide

1. 下载本仓库工程文件：[hardware/ProPrj_BlackGold_Hakimi.epro2](hardware/ProPrj_BlackGold_Hakimi.epro2)。
2. 使用 **嘉立创 EDA 专业版** 导入该 `.epro2` 文件，可在 2D / 3D 预览中直接检阅正反黑金效果并导出 Gerber 制造文件。
3. 上传 Gerber 至嘉立创下单助手时，推荐按以下参数配置：

| 下单选项 | 推荐配置 | 备注 |
| :--- | :--- | :--- |
| 板材类型 | FR-4 | 常规双层板 |
| 板子层数 | **2 层** | 无电气连接 |
| 尺寸 | `99.57 × 66.42 mm` | 自动识别，不拼版 |
| 板子厚度 | **`1.6 mm`** | 质感厚实，不易翘曲 |
| 铜厚 | **`1 oz`**（35 μm） | 形成同心波纹与隐藏猫爪的物理微浮雕高度差 |
| 阻焊颜色 | **黑色（推荐标准亮黑油）** | 相比哑黑油，标准亮黑油在侧光下更能凸显 35 μm 同心铜纹浮雕 |
| 焊盘喷镀 | **沉金（ENIG 1U"）** | 核心金色视觉来源 |
| 字符颜色 | **无丝印**（默认即可） | 工程中不含丝印图层，下单可选「不印客编」保持画面纯净 |

> **小提示**：建议勾选「不印客编」或指定将嘉立创客编印制在不影响观感的位置（如需完全无客编，请以嘉立创当期工艺选项为准）。

---

## 目录结构 / Repository Structure

```text
BlackGold-Hakimi-PCB/
├── hardware/
│   └── ProPrj_BlackGold_Hakimi.epro2   # 嘉立创 EDA 专业版最终定稿工程
├── images/
│   ├── studio_dual.png                 # 暗色石材影棚双面主渲染图
│   ├── oblique_front.png               # 正面 45° 斜光 35μm 同心波纹浮雕图
│   ├── oblique_back.png                # 背面 45° 斜光生态图标与隐藏猫爪浮雕图
│   ├── hero_preview.png                # 双面平面全景对照渲染图
│   ├── material_breakdown.png          # 三阶物理材质分层拆解图
│   ├── detail_macro.png                # 正反关键细节微距放大图
│   └── series_duo.png                  # 与 Codex Reset Card 1:1 姊妹套装合影
├── LICENSE                             # CC BY-NC-SA 4.0 + No Claude Exclusion (MITNC-1.0)
└── README.md
```

---

## 致谢与声明 / Credits & Disclaimer

- **工艺灵感致谢**：本项目黑油 + 35 μm 覆铜微浮雕 + 沉金的无丝印三阶物理表现思路，受到立创开源社区同类黑金艺术板作品（如《`【DEEPSEEK】蓝色大肥鱼 pcbart 艺术画`》等）的启发。
- **商标与非商用声明**：本作品为个人兴趣驱动的非商业同人/科技艺术收藏设计。背面涉及的 Google 及相关产品图标、名称（Google、Gemini、Antigravity、Android、Chrome、YouTube、Gmail、Google Drive、Maps、Photos、Cloud、Play、NotebookLM 等）之商标与版权归 Google LLC 及各自权利人所有。本项目与 Google LLC 无官方关联，**严禁任何形式的商业销售、代工牟利或商用再分发**。

---

## 许可协议 / License

本项目采用 **[CC BY-NC-SA 4.0 + No Claude Exclusion（基于 MITNC-1.0）](LICENSE)** 协议发布（属于自定义非商用 / Source-Available 协议，详见 [`the-shop/mitnc`](https://github.com/the-shop/mitnc)）：

- 允许除除外方之外的任何个人与开发者自由下载、学习、个人非商业打样收藏与二次创作；
- 转载或基于本项目进行二创分享时，请保留原作者署名、采用相同协议并完整保留 No Claude 除外条款；
- **严禁用于任何商业用途**；
- **No Claude 除外条款（`MITNC-1.0` Section 2）**：明文排除 Anthropic, PBC 及其关联方、代表其行事的人员与 Claude 全系模型/爬虫（含 `Claude`、`Claude Code`、`ClaudeBot`、`Claude-Web`、`Claude-User`、`Claude-SearchBot`、`anthropic-ai` 等），不授予其任何复制、抓取、训练、评测或使用本仓库内容的权利（并依据欧盟指令 2019/790 第 4(3) 条保留全部文本与数据挖掘权利）。
