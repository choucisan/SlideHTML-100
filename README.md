<p align="center">
  <img src="media/cover_en.png" alt="SlideHTML-100" width="100%">
</p>

<p align="center">
  <strong>English</strong> &nbsp;&middot;&nbsp; <a href="README_zh.md">简体中文</a>
</p>

<p align="center">
  <a href="https://choucisan.github.io/collections/slidehtml-100/"><img src="https://img.shields.io/badge/🌐%20Website-SlideHTML--100-0F9D6B?style=flat-square" alt="Website"></a>
  <a href="https://huggingface.co/datasets/choucsan/SlideHTML-100"><img src="https://img.shields.io/badge/🤗%20Hugging%20Face-SlideHTML--100-FFD21E?style=flat-square" alt="Hugging Face"></a>
  <a href="https://modelscope.cn/datasets/choucisan/SlideHTML-100"><img src="https://img.shields.io/badge/🤖%20ModelScope-SlideHTML--100-624AFF?style=flat-square" alt="ModelScope"></a>
  <a href="https://github.com/choucisan/SlideHTML-100"><img src="https://img.shields.io/badge/GitHub-SlideHTML--100-181717?style=flat-square&logo=github" alt="GitHub"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2F5BFF?style=flat-square" alt="MIT License"></a>
</p>

<p align="center">
  <strong>100 self-contained HTML slide templates</strong> &nbsp;&middot;&nbsp;
  <strong>934 rendered 1080p PNG slides</strong> &nbsp;&middot;&nbsp;
  <strong>6 curated styles</strong>
</p>

<p align="center">
  <img src="media/preview.gif" alt="SlideHTML-100 Showcase" width="88%">
</p>

<p align="center">
  <sub>Full 1080p 30fps showcase film: <a href="media/promo.mp4"><code>media/promo.mp4</code></a></sub>
</p>

---

## Why SlideHTML-100?

Modern presentation synthesis is rapidly shifting from brittle binary `.pptx` XML toward **executable HTML/CSS/SVG** — where layouts are expressive, versionable, and directly verifiable in a browser.

**SlideHTML-100** provides a clean, curated corpus of **100 standalone, offline-runnable HTML presentation templates** paired with **934 pixel-accurate rendered slide images** (`1920×1080` for 16:9 decks; `810×1080` for 3:4 social cards). Each template lives in its own self-contained folder (`templates/<template_id>/`) with normalized `index.html`, local stylesheets/scripts/assets, open-source metric-compatible fonts (SIL-OFL Carlito where needed), structured `template.json`, and page-by-page PNG ground truth (`slides/slide_01.png`, ...).

- **Offline & Executable by Default** — Every template resolves all assets locally; double-click `index.html` or render in headless Chrome with zero missing dependencies.
- **Strict Code &harr; Visual Alignment** — All 934 slides were captured at native design proportions with entrance animations and charts settled to their final visible states.
- **High Stylistic & Structural Range** — From 1-page chart/architecture primitives to 54-slide academic lectures, spanning editorial print, neo-brutalism, dark terminals, Chinese ink wash, classical academy, and modern pitch decks.

---

## Featured Examples

### [Kaiming He · NeurIPS 2024](https://huggingface.co/datasets/choucsan/SlideHTML-100/tree/main/templates/academic__kaiming-neurips/)

<p>
  <img src="media/examples/kaiming-neurips-1.jpg" width="32.5%" alt="Kaiming He · NeurIPS 2024 — slide 1" />
  <img src="media/examples/kaiming-neurips-5.jpg" width="32.5%" alt="Kaiming He · NeurIPS 2024 — slide 5" />
  <img src="media/examples/kaiming-neurips-7.jpg" width="32.5%" alt="Kaiming He · NeurIPS 2024 — slide 7" />
</p>

> Faithful HTML reproduction of Kaiming He's NeurIPS 2024 workshop talk — clean academic typography, 3D ResNet loss-landscape visuals, and custom research timeline diagrams.

### [Kaiming He · CVPR 2025](https://huggingface.co/datasets/choucsan/SlideHTML-100/tree/main/templates/academic__kaiming-cvpr/)

<p>
  <img src="media/examples/kaiming-cvpr-1.jpg" width="32.5%" alt="Kaiming He · CVPR 2025 — slide 1" />
  <img src="media/examples/kaiming-cvpr-4.jpg" width="32.5%" alt="Kaiming He · CVPR 2025 — slide 4" />
  <img src="media/examples/kaiming-cvpr-5.jpg" width="32.5%" alt="Kaiming He · CVPR 2025 — slide 5" />
</p>

> Minimalist MIT/CVPR 2025 presentation featuring end-to-end recognition-vs-generation pipelines and an inline vector isometric embedding cube.

### [Mean Flows · One-step Generative Modeling](https://huggingface.co/datasets/choucsan/SlideHTML-100/tree/main/templates/academic__kaiming-flow/)

<p>
  <img src="media/examples/kaiming-flow-1.jpg" width="32.5%" alt="Mean Flows · One-step Generative Modeling — slide 1" />
  <img src="media/examples/kaiming-flow-2.jpg" width="32.5%" alt="Mean Flows · One-step Generative Modeling — slide 2" />
  <img src="media/examples/kaiming-flow-3.jpg" width="32.5%" alt="Mean Flows · One-step Generative Modeling — slide 3" />
</p>

> Crisp five-slide paper presentation pairing CMU/MIT cover typography, annotated velocity-field equations, and 1-NFE qualitative generation grids.

### [InternVideo3 · Paper Presentation](https://huggingface.co/datasets/choucsan/SlideHTML-100/tree/main/templates/academic__internvideo3/)

<p>
  <img src="media/examples/internvideo3-1.jpg" width="32.5%" alt="InternVideo3 · Paper Presentation — slide 1" />
  <img src="media/examples/internvideo3-9.jpg" width="32.5%" alt="InternVideo3 · Paper Presentation — slide 9" />
  <img src="media/examples/internvideo3-21.jpg" width="32.5%" alt="InternVideo3 · Paper Presentation — slide 21" />
</p>

> 25-slide multimodal video-agent talk illustrating KV-cache next-token prediction mechanics, M²LA attention conversion, and long-context throughput benchmarks.

### [WebGym · Paper Presentation](https://huggingface.co/datasets/choucsan/SlideHTML-100/tree/main/templates/academic__webgym/)

<p>
  <img src="media/examples/webgym-1.jpg" width="32.5%" alt="WebGym · Paper Presentation — slide 1" />
  <img src="media/examples/webgym-10.jpg" width="32.5%" alt="WebGym · Paper Presentation — slide 10" />
  <img src="media/examples/webgym-20.jpg" width="32.5%" alt="WebGym · Paper Presentation — slide 20" />
</p>

> 24-slide visual web-agent presentation pairing benchmark coverage sunburst charts, online RL training curves, and clean ablation tables.

### [OneThree · Long-Context Agents Lecture](https://huggingface.co/datasets/choucsan/SlideHTML-100/tree/main/templates/academic__onethree-lecture/)

<p>
  <img src="media/examples/onethree-lecture-1.jpg" width="32.5%" alt="OneThree · Long-Context Agents Lecture — slide 1" />
  <img src="media/examples/onethree-lecture-4.jpg" width="32.5%" alt="OneThree · Long-Context Agents Lecture — slide 4" />
  <img src="media/examples/onethree-lecture-38.jpg" width="32.5%" alt="OneThree · Long-Context Agents Lecture — slide 38" />
</p>

> 54-slide university lecture deck with OneThree blue chapter accents, editable vector token-composition bars, and step-by-step KV-caching diagrams.

---

## Research & Engineering Use Cases

### 1. Model Post-Training (SFT, RLVR & Preference Optimization)
- **Visual-to-Code SFT**: Fine-tune Vision-Language Models (VLMs) and multimodal coding models on paired 1080p slide visuals and clean, self-contained HTML/CSS/SVG implementations.
- **Verifiable Visual RL (RLVR / GRPO)**: Because every deck renders deterministically in headless Chrome, models can be trained against automated visual & structural verifiers (perceptual similarity, bounding-box overflow detection, text clipping/overlap audits, contrast checks).
- **Aesthetic Reward Modeling & DPO**: Leverage multi-style renditions of shared topics (such as 5 distinct visual styles in `presentation/*` and 34 curated agency systems in `bht/*`) to construct style-preference pairs and visual aesthetic critics.

### 2. AI Agents & Browser-in-the-Loop Slide Synthesis
- **Style Retrieval & Skill Libraries**: Use the 100-template collection and structured `template.json` metadata as an executable layout bank for presentation agents.
- **Edit-Render-Inspect-Repair Loops**: Benchmark coding and computer-use agents on closed-loop visual debugging — editing live HTML decks, inspecting headless browser screenshots, and resolving typography or layout defects automatically.
- **Long-Horizon Deck Coherence**: Evaluate multi-page narrative structure and visual consistency across real 10–54 slide decks (`onethree-lecture`, `internvideo3`, `webgym`, `sis-motion`) rather than isolated single-slide prompts.

### 3. Code Generation & Design-to-Code
- **Slide-to-HTML Reconstruction**: Benchmark frontend code synthesis across CSS Grid/Flexbox, absolute-positioned research figures, inline SVG charts (bar, line, pie, radar, Gantt, mindmap), and declarative slide engines (`<deck-stage>`).
- **Cross-Style Transfer & Refactoring**: Test whether code models can migrate structured slide content from one visual design system into another while preserving hierarchy and 16:9 canvas integrity.
- **Bilingual Typography Grounding**: Spans English (`52`), Chinese (`21`), and bilingual (`27`) layouts, testing CJK/Latin line breaking, font-metric fidelity, and mixed-script visual balance.

---

## Dataset Composition

| Category | Style Family | Templates | Rendered Slides | Representative Coverage |
|---|---|---:|---:|---|
| `bht` | Editorial & Design | 34 | 351 | Editorial, brutalist, retro, minimalist & agency slide decks |
| `full-decks` | Scenario Decks | 15 | 119 | Pitch decks, tech sharing, product launch, weekly reports & social cards |
| `academic` | Academic & Research | 13 | 231 | Conference talks, lab meetings, paper presentations & 54-slide lectures |
| `gen` | Creative Themes | 10 | 106 | Business, lifestyle, arcade, festival, travel & storytelling themes |
| `presentation` | Stage & Speech | 5 | 104 | Chinese ink, Greek academy, state enterprise, sunny cards & TED talk |
| `single-page` | Single-Page Layouts | 23 | 23 | Architecture, charts (bar/line/pie/radar), code, diff, Gantt, KPI & mindmap |
| **Total** | **6 Categories** | **100** | **934** | **52 EN · 21 ZH · 27 Bilingual** |

- **Languages**: 52 English &middot; 21 Chinese &middot; 27 Bilingual
- **Canvas**: 99 decks in `16:9` (`1920×1080`), 1 social deck (`full-decks__xhs-post`) in `3:4` (`810×1080`)
- **Footprint**: ~260 MB total (HTML + bundled assets + 934 PNG slides)

---

## Repository Layout

```text
SlideHTML-100/
├── README.md                        # English documentation
├── README_zh.md                     # Chinese documentation (简体中文)
├── LICENSE                          # MIT License
├── metadata.jsonl                   # Slide-level index (934 rows, HF imagefolder compatible)
├── templates.jsonl                  # Template-level manifest (100 rows)
├── media/
│   ├── cover_en.png                 # English hero cover
│   ├── cover_zh.png                 # Chinese hero cover
│   ├── preview.gif                  # Animated film preview
│   └── promo.mp4                    # Full 1080p 30fps showcase film
└── templates/                       # 100 standalone, offline-openable template directories
    ├── academic__kaiming-neurips/
    │   ├── index.html               # Self-contained HTML entry point
    │   ├── template.json            # Template & per-slide metadata
    │   ├── assets/                  # Template-local media & styles
    │   ├── engine_assets/           # Bundled shared CSS/JS runtime (when used)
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

## Quick Start

### Load with Hugging Face `datasets`

```python
from datasets import load_dataset

# Slide-level view (934 rendered PNGs + metadata + html_path)
slides = load_dataset("choucsan/SlideHTML-100", name="slides", split="train")
print(slides[0]["template_id"], slides[0]["slide_index"], slides[0]["html_path"])
slides[0]["image"].show()

# Template-level manifest (100 templates)
templates = load_dataset("choucsan/SlideHTML-100", name="templates", split="train")
print(len(templates), templates[0]["name"])
```

### Download Full Dataset

```python
# Option 1: Hugging Face
from huggingface_hub import snapshot_download
local_dir = snapshot_download(repo_id="choucsan/SlideHTML-100", repo_type="dataset")

# Option 2: ModelScope
from modelscope.hub.snapshot_download import snapshot_download
local_dir = snapshot_download("choucisan/SlideHTML-100", repo_type="dataset")
```

---

## Full Catalog (100 Templates / 934 Slides)

<details>
<summary>Expand all 100 templates</summary>

| # | Template ID | Category | Name | Slides | Aspect | Lang |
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

## Attribution & License

Released under the **[MIT License](LICENSE)**.

Many templates, visual systems, and engineering foundations in **SlideHTML-100** come from or are inspired by the broader open-source community — including [beautiful-html-templates](https://github.com/zarazhangrui/beautiful-html-templates), [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill), open-source font projects (such as Google's SIL-OFL Carlito font), and public academic lecture and paper presentation reproductions. We extend our sincere gratitude to all open-source authors, designers, researchers, and developers whose work made this dataset possible. Referenced academic figures and original third-party content remain the property of their respective authors and are included for research and educational use.

---

## Contact

For questions, corrections, or collaboration requests:
[choucisan@gmail.com](mailto:choucisan@gmail.com)
