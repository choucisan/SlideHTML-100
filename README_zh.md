<p align="center">
  <img src="media/cover_zh.png" alt="SlideHTML-100" width="100%">
</p>

<p align="center">
  <a href="README.md">English</a> &nbsp;&middot;&nbsp; <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://choucisan.github.io/collections/slidehtml-100/"><img src="https://img.shields.io/badge/🌐%20Website-SlideHTML--100-0F9D6B?style=flat-square" alt="Website"></a>
  <a href="https://huggingface.co/datasets/choucsan/SlideHTML-100"><img src="https://img.shields.io/badge/🤗%20Hugging%20Face-SlideHTML--100-FFD21E?style=flat-square" alt="Hugging Face"></a>
  <a href="https://modelscope.cn/datasets/choucisan/SlideHTML-100"><img src="https://img.shields.io/badge/🤖%20ModelScope-SlideHTML--100-624AFF?style=flat-square" alt="ModelScope"></a>
  <a href="https://github.com/choucisan/SlideHTML-100"><img src="https://img.shields.io/badge/GitHub-SlideHTML--100-181717?style=flat-square&logo=github" alt="GitHub"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2F5BFF?style=flat-square" alt="MIT License"></a>
</p>

<p align="center">
  <strong>100 套独立离线 HTML 幻灯片模板</strong> &nbsp;&middot;&nbsp;
  <strong>934 张 1080p 渲染 PNG 图像</strong> &nbsp;&middot;&nbsp;
  <strong>6 大精选类别</strong>
</p>

<p align="center">
  <img src="media/preview.gif" alt="SlideHTML-100 宣传视频预览" width="88%">
</p>

<p align="center">
  <sub>完整 1080p 30fps 宣传短片：<a href="media/promo.mp4"><code>media/promo.mp4</code></a></sub>
</p>

---

## 为什么构建 SlideHTML-100？

当下的智能体与多模态 PPT 生成正在从难以维护的二进制 `.pptx` XML 转向**可执行的 HTML / CSS / SVG**——排版表达力更强、天然支持代码版本化，且可在浏览器中直接完成像素级渲染验证。

**SlideHTML-100** 精选整理了 **100 套独立、可离线运行的 HTML 幻灯片模板**，并配套 **934 张像素级精准渲染的高清 PNG 图像**（16:9 演示文稿为 `1920×1080`，小红书 3:4 竖版图文为 `810×1080`）。每套模板封装为独立自包含文件夹（`templates/<template_id>/`），内置统一入口 `index.html`、本地样式与脚本、开源等宽字体（SIL-OFL Carlito）、标准化 `template.json` 元数据以及逐页截图（`slides/slide_01.png`, ...）。

- **开箱即用、100% 离线可运行** — 所有资源均重写为本地相对路径，任意浏览器双击 `index.html` 或用 Headless Chrome 渲染均零缺失依赖。
- **代码 &harr; 视觉严格对齐** — 全部 934 页按原生设计画幅渲染，入场动画与数据图表均展开至终态，无空白、无文字遮挡。
- **风格与结构跨度丰富** — 覆盖单页图表/架构原语到 54 页完整学术讲义，涵盖杂志衬线、新粗野主义、暗黑终端、水墨中国风、古希腊学院风与现代路演风格。

---

## 精选模板展示

### [Kaiming He · NeurIPS 2024 学术报告](https://huggingface.co/datasets/choucsan/SlideHTML-100/tree/main/templates/academic__kaiming-neurips/)

<p>
  <img src="media/examples/kaiming-neurips-1.jpg" width="32.5%" alt="Kaiming He · NeurIPS 2024 学术报告 — slide 1" />
  <img src="media/examples/kaiming-neurips-5.jpg" width="32.5%" alt="Kaiming He · NeurIPS 2024 学术报告 — slide 5" />
  <img src="media/examples/kaiming-neurips-7.jpg" width="32.5%" alt="Kaiming He · NeurIPS 2024 学术报告 — slide 7" />
</p>

> Kaiming He NeurIPS 2024 学术报告逐页 HTML 复现——克制学术排版、ResNet 三维损失曲面与研究时间线图示。

### [Kaiming He · CVPR 2025 学术报告](https://huggingface.co/datasets/choucsan/SlideHTML-100/tree/main/templates/academic__kaiming-cvpr/)

<p>
  <img src="media/examples/kaiming-cvpr-1.jpg" width="32.5%" alt="Kaiming He · CVPR 2025 学术报告 — slide 1" />
  <img src="media/examples/kaiming-cvpr-4.jpg" width="32.5%" alt="Kaiming He · CVPR 2025 学术报告 — slide 4" />
  <img src="media/examples/kaiming-cvpr-5.jpg" width="32.5%" alt="Kaiming He · CVPR 2025 学术报告 — slide 5" />
</p>

> MIT / CVPR 2025 极简学术风格，包含端到端识别与生成双管线对比及矢量等轴测嵌入立方体。

### [Mean Flows · 一步生成建模论文汇报](https://huggingface.co/datasets/choucsan/SlideHTML-100/tree/main/templates/academic__kaiming-flow/)

<p>
  <img src="media/examples/kaiming-flow-1.jpg" width="32.5%" alt="Mean Flows · 一步生成建模论文汇报 — slide 1" />
  <img src="media/examples/kaiming-flow-2.jpg" width="32.5%" alt="Mean Flows · 一步生成建模论文汇报 — slide 2" />
  <img src="media/examples/kaiming-flow-3.jpg" width="32.5%" alt="Mean Flows · 一步生成建模论文汇报 — slide 3" />
</p>

> 五页精炼论文汇报复现，融合 CMU/MIT 学术封面、彩色标注速度场公式与 1-NFE 生成效果网格。

### [InternVideo3 · 论文汇报（25 页）](https://huggingface.co/datasets/choucsan/SlideHTML-100/tree/main/templates/academic__internvideo3/)

<p>
  <img src="media/examples/internvideo3-1.jpg" width="32.5%" alt="InternVideo3 · 论文汇报（25 页） — slide 1" />
  <img src="media/examples/internvideo3-9.jpg" width="32.5%" alt="InternVideo3 · 论文汇报（25 页） — slide 9" />
  <img src="media/examples/internvideo3-21.jpg" width="32.5%" alt="InternVideo3 · 论文汇报（25 页） — slide 21" />
</p>

> 25 页多模态视频智能体论文演示，直观拆解 KV-Cache 预测机制、M²LA 注意力改造与长上下文吞吐评测。

### [WebGym · 论文汇报（24 页）](https://huggingface.co/datasets/choucsan/SlideHTML-100/tree/main/templates/academic__webgym/)

<p>
  <img src="media/examples/webgym-1.jpg" width="32.5%" alt="WebGym · 论文汇报（24 页） — slide 1" />
  <img src="media/examples/webgym-10.jpg" width="32.5%" alt="WebGym · 论文汇报（24 页） — slide 10" />
  <img src="media/examples/webgym-20.jpg" width="32.5%" alt="WebGym · 论文汇报（24 页） — slide 20" />
</p>

> 24 页视觉网页智能体论文展示，结合网站覆盖旭日图、在线强化学习训练曲线与结构化消融表格。

### [OneThree · 长上下文智能体课程讲义（54 页）](https://huggingface.co/datasets/choucsan/SlideHTML-100/tree/main/templates/academic__onethree-lecture/)

<p>
  <img src="media/examples/onethree-lecture-1.jpg" width="32.5%" alt="OneThree · 长上下文智能体课程讲义（54 页） — slide 1" />
  <img src="media/examples/onethree-lecture-4.jpg" width="32.5%" alt="OneThree · 长上下文智能体课程讲义（54 页） — slide 4" />
  <img src="media/examples/onethree-lecture-38.jpg" width="32.5%" alt="OneThree · 长上下文智能体课程讲义（54 页） — slide 38" />
</p>

> 54 页完整大学课程讲义模板，采用 OneThree 蓝调章节视觉、可编辑矢量 Token 构成条与 KV 缓存机制图解。

---

## 研究与工程应用场景

### 1. 模型后训练（Model Post-Training：SFT、RLVR 与偏好对齐）
- **多模态代码 SFT**：为视觉语言模型（VLM）与多模态代码模型提供高质量「1080p 幻灯片视觉 &harr; 干净可执行 HTML/CSS/SVG 代码」配对监督数据。
- **可验证视觉强化学习（RLVR / GRPO）**：每套模板均可在无头浏览器中确定性渲染，天然支持构建自动化视觉与结构奖励信号（像素/感知相似度、DOM 溢出检测、文字重叠与截断检查、对比度审计等）。
- **美学奖励模型与偏好对齐（DPO）**：依托同主题多风格对照（如 `presentation/*` 下 5 套不同视觉风格的同题演说，以及 `bht/*` 下 34 套差异化设计体系），训练排版审美打分器与风格偏好模型。

### 2. AI 智能体（AI Agents）与浏览器闭环幻灯片生成
- **风格检索与技能库构建**：可将 100 套模板与结构化 `template.json` 元数据直接接入 PPT Agent，作为版式规划、主题检索与 Few-shot 参考库。
- **编辑-渲染-自检-修复闭环**：用于评测 Coding Agent 与 Computer-Use Agent 在真实浏览器闭环中的视觉调试能力——修改 HTML、截图审查、定位排版错位并自动修复 CSS。
- **长程多页一致性评测**：涵盖 10–54 页真实完整演示文稿（`onethree-lecture`、`internvideo3`、`webgym`、`sis-motion`），超越单页玩具样本，评测智能体在长程叙事与跨页视觉统一性上的表现。

### 3. 代码生成与 Design-to-Code（Code）
- **视觉反推代码（Slide-to-HTML）**：覆盖 CSS Grid/Flexbox 复杂网格、绝对定位学术图表、内联 SVG 数据可视化（柱状/折线/饼图/雷达/甘特/思维导图）及声明式幻灯片引擎（`<deck-stage>`）等真实前端代码合成挑战。
- **跨风格迁移与模板重构**：评测代码模型将结构化内容在不同设计体系间无损迁移、同时维持 16:9 画布与层级秩序的能力。
- **中英双语排版对齐**：包含英文（52 套）、中文（21 套）及双语（27 套）模板，系统覆盖中英混排换行、字体度量对齐（SIL-OFL Carlito）与多语种版式均衡。

---

## 数据集构成

| 目录标识 | 风格类别 | 模板数 | 渲染页数 | 代表风格与覆盖范围 |
|---|---|---:|---:|---|
| `bht` | 精选设计感 PPT | 34 | 351 | 杂志排版、新粗野主义、复古像素、极简与品牌设计风格 |
| `full-decks` | 多场景完整演示 | 15 | 119 | 融资路演、技术分享、产品发布、周报与小红书图文卡片 |
| `academic` | 学术汇报与论文讲义 | 13 | 231 | 顶会论文汇报、组会进展、基金开题、文献综述与 54 页课程讲义 |
| `gen` | 创意主题 PPT | 10 | 106 | 商务汇报、咖啡生活、街机游戏、派对夜晚、旅行手账与绘本 |
| `presentation` | 演讲风格模板 | 5 | 104 | 水墨中国风、古希腊学院风、国企汇报风、阳光卡片风与 TED 演讲风 |
| `single-page` | 单页经典版式 | 23 | 23 | 系统架构、柱状/折线/饼图/雷达图、代码、Diff、甘特图、KPI 与思维导图 |
| **合计** | **全部 6 大类别** | **100** | **934** | **52 英文 · 21 中文 · 27 中英双语** |

- **语言分布**：52 套英文 &middot; 21 套中文 &middot; 27 套中英双语
- **画幅比例**：99 套 `16:9`（`1920×1080`），1 套 `3:4` 竖版图文（`full-decks__xhs-post`，`810×1080`）
- **总体积**：约 260 MB（HTML 源码 + 本地资产 + 934 张高清 PNG）

---

## 目录结构

```text
SlideHTML-100/
├── README.md                        # 英文主文档
├── README_zh.md                     # 中文文档（当前页）
├── LICENSE                          # MIT 开源许可
├── metadata.jsonl                   # 幻灯片级索引（934 条，兼容 HF imagefolder）
├── templates.jsonl                  # 模板级总清单（100 条）
├── media/
│   ├── cover_en.png                 # 英文主视觉封面
│   ├── cover_zh.png                 # 中文主视觉封面
│   ├── preview.gif                  # 宣传短片动态预览
│   └── promo.mp4                    # 完整 1080p 30fps 宣传短片
└── templates/                       # 100 套独立离线可开模板目录
    ├── academic__kaiming-neurips/
    │   ├── index.html               # 离线可开 HTML 主入口
    │   ├── template.json            # 模板与逐页标准化元数据
    │   ├── assets/                  # 模板自带图片与样式
    │   ├── engine_assets/           # 打包的共享 CSS/JS 运行时（按需）
    │   └── slides/
    │       ├── slide_01.png
    │       └── ...
    ├── bht__biennale-yellow/
    ├── full-decks__pitch-deck/
    ├── gen__festival-night/
    ├── presentation__chinese-ink/
    └── single-page__arch-diagram/
```

---

## 快速使用

### 使用 Hugging Face `datasets` 加载

```python
from datasets import load_dataset

# 加载幻灯片级数据（934 张渲染 PNG + 元数据 + html_path）
slides = load_dataset("choucsan/SlideHTML-100", name="slides", split="train")
print(slides[0]["template_id"], slides[0]["slide_index"], slides[0]["html_path"])
slides[0]["image"].show()

# 加载模板级清单（100 套模板）
templates = load_dataset("choucsan/SlideHTML-100", name="templates", split="train")
print(len(templates), templates[0]["name"])
```

### 下载完整数据集

```python
# 方式一：Hugging Face
from huggingface_hub import snapshot_download
local_dir = snapshot_download(repo_id="choucsan/SlideHTML-100", repo_type="dataset")

# 方式二：ModelScope（魔搭社区）
from modelscope.hub.snapshot_download import snapshot_download
local_dir = snapshot_download("choucisan/SlideHTML-100", repo_type="dataset")
```

---

## 100 套模板完整清单（共 934 页）

<details>
<summary>点击展开全部 100 套模板</summary>

| # | 模板 ID | 类别 | 名称 | 页数 | 画幅 | 语言 |
|---:|---|---|---|---:|---|---|
| 001 | `academic__fudan-report` | `academic` | 复旦学术汇报 | 6 | 16:9 | bilingual |
| 002 | `academic__grant-proposal` | `academic` | 基金开题 | 7 | 16:9 | bilingual |
| 003 | `academic__internvideo3` | `academic` | InternVideo3 · Paper Presentation | 25 | 16:9 | en |
| 004 | `academic__kaiming-cvpr` | `academic` | 学术报告 · CVPR | 5 | 16:9 | en |
| 005 | `academic__kaiming-flow` | `academic` | 学术报告 · Mean Flows | 5 | 16:9 | en |
| 006 | `academic__kaiming-neurips` | `academic` | 学术报告 · NeurIPS | 10 | 16:9 | en |
| 007 | `academic__lab-meeting` | `academic` | 组会进展 | 6 | 16:9 | zh |
| 008 | `academic__lit-review` | `academic` | 文献综述 | 7 | 16:9 | bilingual |
| 009 | `academic__long-context-lecture` | `academic` | CMU·课程讲义 | 54 | 16:9 | en |
| 010 | `academic__onethree-lecture` | `academic` | OneThree·课程讲义 | 54 | 16:9 | en |
| 011 | `academic__paper-report` | `academic` | 论文报告 | 7 | 16:9 | bilingual |
| 012 | `academic__sis-motion` | `academic` | Self in Space · Paper Presentation | 21 | 16:9 | en |
| 013 | `academic__webgym` | `academic` | WebGym · Paper Presentation | 24 | 16:9 | bilingual |
| 014 | `bht__8-bit-orbit` | `bht` | 8-Bit Orbit | 10 | 16:9 | en |
| 015 | `bht__biennale-yellow` | `bht` | Biennale Yellow | 8 | 16:9 | en |
| 016 | `bht__block-frame` | `bht` | BlockFrame | 10 | 16:9 | en |
| 017 | `bht__blue-professional` | `bht` | Blue Professional | 10 | 16:9 | en |
| 018 | `bht__bold-poster` | `bht` | Bold Poster | 10 | 16:9 | en |
| 019 | `bht__broadside` | `bht` | Broadside | 16 | 16:9 | en |
| 020 | `bht__capsule` | `bht` | Capsule | 10 | 16:9 | en |
| 021 | `bht__cartesian` | `bht` | Cartesian | 10 | 16:9 | en |
| 022 | `bht__cobalt-grid` | `bht` | Cobalt Grid | 8 | 16:9 | en |
| 023 | `bht__coral` | `bht` | Coral | 10 | 16:9 | en |
| 024 | `bht__creative-mode` | `bht` | Creative Mode | 8 | 16:9 | en |
| 025 | `bht__daisy-days` | `bht` | Daisy Days | 10 | 16:9 | en |
| 026 | `bht__editorial-forest` | `bht` | Editorial Forest | 8 | 16:9 | en |
| 027 | `bht__editorial-tri-tone` | `bht` | Editorial Tri-Tone | 8 | 16:9 | en |
| 028 | `bht__emerald-editorial` | `bht` | Emerald Editorial | 8 | 16:9 | en |
| 029 | `bht__grove` | `bht` | Grove | 12 | 16:9 | en |
| 030 | `bht__long-table` | `bht` | Long Table | 8 | 16:9 | en |
| 031 | `bht__mat` | `bht` | Mat | 9 | 16:9 | en |
| 032 | `bht__monochrome` | `bht` | Monochrome | 16 | 16:9 | en |
| 033 | `bht__neo-grid-bold` | `bht` | Neo-Grid Bold | 12 | 16:9 | en |
| 034 | `bht__peoples-platform` | `bht` | People's Platform (Block & Bold) | 10 | 16:9 | en |
| 035 | `bht__pin-and-paper` | `bht` | Pin & Paper | 11 | 16:9 | en |
| 036 | `bht__pink-script` | `bht` | Pink Script — After Hours | 9 | 16:9 | en |
| 037 | `bht__playful` | `bht` | Playful | 10 | 16:9 | en |
| 038 | `bht__raw-grid` | `bht` | Raw Grid | 10 | 16:9 | en |
| 039 | `bht__retro-windows` | `bht` | Retro Windows | 10 | 16:9 | en |
| 040 | `bht__retro-zine` | `bht` | Retro Zine | 10 | 16:9 | en |
| 041 | `bht__sakura-chroma` | `bht` | Sakura Chroma | 8 | 16:9 | en |
| 042 | `bht__scatterbrain` | `bht` | Scatterbrain | 10 | 16:9 | en |
| 043 | `bht__signal` | `bht` | Signal | 18 | 16:9 | en |
| 044 | `bht__soft-editorial` | `bht` | Soft Editorial | 12 | 16:9 | en |
| 045 | `bht__stencil-tablet` | `bht` | Stencil & Tablet | 11 | 16:9 | en |
| 046 | `bht__studio` | `bht` | Studio | 12 | 16:9 | en |
| 047 | `bht__vellum` | `bht` | Vellum | 9 | 16:9 | en |
| 048 | `full-decks__course-module` | `full-decks` | 课程模块 | 7 | 16:9 | en |
| 049 | `full-decks__dir-key-nav-minimal` | `full-decks` | 方向键 8 色极简 | 8 | 16:9 | bilingual |
| 050 | `full-decks__graphify-dark-graph` | `full-decks` | 暗底知识图谱 | 8 | 16:9 | bilingual |
| 051 | `full-decks__hermes-cyber-terminal` | `full-decks` | 暗终端 Review | 8 | 16:9 | bilingual |
| 052 | `full-decks__knowledge-arch-blueprint` | `full-decks` | 奶油蓝图架构 | 8 | 16:9 | bilingual |
| 053 | `full-decks__obsidian-claude-gradient` | `full-decks` | GitHub 暗紫渐变 | 8 | 16:9 | bilingual |
| 054 | `full-decks__pitch-deck` | `full-decks` | 融资 Pitch Deck | 10 | 16:9 | en |
| 055 | `full-decks__presenter-mode-reveal` | `full-decks` | 演讲者模式 | 6 | 16:9 | bilingual |
| 056 | `full-decks__product-launch` | `full-decks` | 产品发布 | 8 | 16:9 | en |
| 057 | `full-decks__tech-sharing` | `full-decks` | 技术分享 | 8 | 16:9 | bilingual |
| 058 | `full-decks__testing-safety-alert` | `full-decks` | 红琥珀警示 | 8 | 16:9 | bilingual |
| 059 | `full-decks__weekly-report` | `full-decks` | 周报 | 7 | 16:9 | bilingual |
| 060 | `full-decks__xhs-pastel-card` | `full-decks` | 柔和马卡龙慢生活 | 8 | 16:9 | bilingual |
| 061 | `full-decks__xhs-post` | `full-decks` | 小红书图文 3:4 | 9 | 3:4 | zh |
| 062 | `full-decks__xhs-white-editorial` | `full-decks` | 白底杂志风 | 8 | 16:9 | bilingual |
| 063 | `gen__business-blue` | `gen` | 商务蓝 | 12 | 16:9 | bilingual |
| 064 | `gen__cafe-lifestyle` | `gen` | 咖啡生活 | 10 | 16:9 | zh |
| 065 | `gen__cartoon-playful` | `gen` | 卡通玩乐 | 12 | 16:9 | bilingual |
| 066 | `gen__community-event` | `gen` | 社区活动 | 10 | 16:9 | bilingual |
| 067 | `gen__festival-night` | `gen` | 派对夜晚 | 10 | 16:9 | bilingual |
| 068 | `gen__game-arcade` | `gen` | 街机游戏 | 11 | 16:9 | bilingual |
| 069 | `gen__kids-story` | `gen` | 绘本故事 | 10 | 16:9 | zh |
| 070 | `gen__sports-energy` | `gen` | 运动活力 | 10 | 16:9 | bilingual |
| 071 | `gen__startup-lean` | `gen` | 精简创业 | 11 | 16:9 | zh |
| 072 | `gen__travel-diary` | `gen` | 旅行手账 | 10 | 16:9 | zh |
| 073 | `presentation__chinese-ink` | `presentation` | 水墨中国风 | 20 | 16:9 | zh |
| 074 | `presentation__greek-academy` | `presentation` | 古希腊学院风 | 21 | 16:9 | bilingual |
| 075 | `presentation__state-enterprise` | `presentation` | 国企汇报风 | 21 | 16:9 | bilingual |
| 076 | `presentation__sunny-cards` | `presentation` | 阳光卡片风 | 21 | 16:9 | zh |
| 077 | `presentation__ted-talk` | `presentation` | TED演讲风 | 21 | 16:9 | zh |
| 078 | `single-page__arch-diagram` | `single-page` | Architecture Diagram | 1 | 16:9 | bilingual |
| 079 | `single-page__big-quote` | `single-page` | Big Quote | 1 | 16:9 | zh |
| 080 | `single-page__chart-bar` | `single-page` | Bar Chart | 1 | 16:9 | en |
| 081 | `single-page__chart-line` | `single-page` | Line Chart | 1 | 16:9 | en |
| 082 | `single-page__chart-pie` | `single-page` | Pie Chart | 1 | 16:9 | zh |
| 083 | `single-page__chart-radar` | `single-page` | Radar Chart | 1 | 16:9 | en |
| 084 | `single-page__code` | `single-page` | Code Showcase | 1 | 16:9 | en |
| 085 | `single-page__comparison` | `single-page` | Comparison Matrix | 1 | 16:9 | zh |
| 086 | `single-page__cover` | `single-page` | Cover Slide | 1 | 16:9 | zh |
| 087 | `single-page__cta` | `single-page` | Call to Action | 1 | 16:9 | zh |
| 088 | `single-page__diff` | `single-page` | Code Diff | 1 | 16:9 | en |
| 089 | `single-page__flow-diagram` | `single-page` | Flow Diagram | 1 | 16:9 | zh |
| 090 | `single-page__gantt` | `single-page` | Gantt Schedule | 1 | 16:9 | zh |
| 091 | `single-page__kpi-grid` | `single-page` | KPI Grid | 1 | 16:9 | en |
| 092 | `single-page__mindmap` | `single-page` | Mindmap | 1 | 16:9 | en |
| 093 | `single-page__process-steps` | `single-page` | Process Steps | 1 | 16:9 | zh |
| 094 | `single-page__pros-cons` | `single-page` | Pros and Cons | 1 | 16:9 | zh |
| 095 | `single-page__roadmap` | `single-page` | Product Roadmap | 1 | 16:9 | zh |
| 096 | `single-page__stat-highlight` | `single-page` | Stat Highlight | 1 | 16:9 | zh |
| 097 | `single-page__table` | `single-page` | Data Table | 1 | 16:9 | zh |
| 098 | `single-page__terminal` | `single-page` | Terminal CLI | 1 | 16:9 | en |
| 099 | `single-page__timeline` | `single-page` | Timeline | 1 | 16:9 | bilingual |
| 100 | `single-page__todo-checklist` | `single-page` | Checklist | 1 | 16:9 | bilingual |

</details>

---

## 开源致谢与许可协议

本项目基于 **[MIT License](LICENSE)** 开源发布。

**SlideHTML-100** 中的大量模板设计、视觉体系与工程基础来源于开源社区及公开学术分享，包括 [beautiful-html-templates](https://github.com/zarazhangrui/beautiful-html-templates)、[html-ppt-skill](https://github.com/lewislulu/html-ppt-skill)、开源字体项目（如 Google SIL-OFL Carlito 字体）以及公开学术论文与课程讲义复现等。在此谨向所有开源项目作者、设计师、研究者与社区开发者致以诚挚感谢！其中引用的第三方公开学术插图与原始内容归原作者所有，仅用于学术研究与教学交流。

---

## Contact

For questions, corrections, or collaboration requests:
[choucisan@gmail.com](mailto:choucisan@gmail.com)
