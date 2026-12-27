<div align="center">

<h1>FGSC-RSCIR: Fine-Grained Semantic Composition for Remote Sensing Composed Image Retrieval</h1>

<p>
  <strong>Shuhuai Wang</strong><sup>*</sup>,
  <strong>Zhi Cao</strong><sup>*</sup>,
  <strong>Songwei Pei</strong><sup>†</sup>,
  <strong>Bingfeng Liu</strong>,
  <strong>Yuanzhou Huang</strong>,
  <strong>Duo Chai</strong>,
  <strong>Qian Li</strong>,
  <strong>Shangguang Wang</strong>
</p>

<p>
  <em>School of Computer Science (National Pilot Software Engineering School),<br>
  Beijing University of Posts and Telecommunications</em><br>
  <sub><sup>*</sup>Equal contribution &nbsp;·&nbsp; <sup>†</sup>Corresponding author</sub>
</p>

<p>
  <a href="https://arxiv.org/abs/2612.34560"><img src="https://img.shields.io/badge/arXiv-2612.34560-b31b1b.svg?style=flat-square&logo=arxiv&logoColor=white" height="20" alt="arXiv"></a>
  <a href="https://pan.baidu.com/s/1_RzaTgC6SFewDPzDZ-R5yA?pwd=i59t"><img src="https://img.shields.io/badge/Dataset-ARCIR-2932e1.svg?style=flat-square" height="20" alt="ARCIR Dataset"></a>
  <a href="https://github.com/achcyano/FGSC-RSCIR"><img src="https://img.shields.io/github/stars/achcyano/FGSC-RSCIR?style=flat-square&logo=github&color=24292f" height="20" alt="GitHub Stars"></a>
</p>

<p>
  <a href="#news">News</a> &nbsp;·&nbsp;
  <a href="#overview">Overview</a> &nbsp;·&nbsp;
  <a href="#method">Method</a> &nbsp;·&nbsp;
  <a href="#arcir">ARCIR Benchmark</a> &nbsp;·&nbsp;
  <a href="#results">Results</a> &nbsp;·&nbsp;
  <a href="#citation">Citation</a>
</p>

<img src="assets/motivation.png" width="92%" alt="FGSC-RSCIR Motivation: Global vs. Local Semantics in Remote Sensing Composed Image Retrieval">
<p><em>Remote sensing composed retrieval must preserve scene context while matching subtle local modifications. Existing methods often rely on coarse global semantics, whereas FGSC-RSCIR captures fine-grained object and attribute differences across PatternCIR, xView2-CIR, and ARCIR.</em></p>

</div>

---

<a id="news"></a>
## 📣 News & Release Plan

- **[2026-12-21]** Paper preprint is now available on [arXiv (2612.34560)](https://arxiv.org/abs/2612.34560).
- **[2026-12-09]** The **ARCIR** benchmark is publicly released (see [Download](#download)).

**Upcoming**

- [ ] Release FGSC-RSCIR retrieval, evaluation, and two-stage adapter training code
- [ ] Release pretrained TGCM adapter checkpoint

---

<a id="overview"></a>
## ✨ Overview

> Remote Sensing Composed Image Retrieval (RSCIR) aims to retrieve target remote sensing images using a reference image paired with a textual modification instruction. Unlike natural images, satellite and aerial scenes contain cluttered backgrounds and numerous small objects, where same-category candidates may differ only in object appearance, count, density, or spatial layout. To address these challenges, we propose **FGSC-RSCIR** (Fine-Grained Semantic Composition Framework) together with **ARCIR** (Attribute-guided Remote-sensing Composed Image Retrieval), a benchmark designed specifically to evaluate fine-grained object and attribute modifications.

### Key Contributions

- **Framework (`FGSC-RSCIR`)**: Integrates fine-grained visual representations with text-guided semantic composition on top of a frozen CLIP ViT-L/14 backbone.
- **Complementary Modules (`VDAM` & `TGCM`)**: Introduces a **Visual Detail Aggregation Module (VDAM)** to preserve discriminative local details on both reference and gallery sides, and a **Text-Guided Composition Module (TGCM)** with a lightweight internal adapter trained on RSITMD image–caption pairs (without CIR triplet supervision) to compose modification-relevant evidence.
- **Fine-Grained Benchmark (`ARCIR`)**: Constructs a 1,000-query / 1,200-image benchmark covering 10 remote sensing scenes and 6 attribute modification types, with same-scene alternative edits acting as hard gallery distractors, and systematically benchmarks 8 CIR methods across ARCIR, PatternCIR, and xView2-CIR.

---

<a id="method"></a>
## 🔬 Method

<div align="center">
  <img src="assets/framework.png" width="100%" alt="Architecture of FGSC-RSCIR">
  <p><em>Overview of FGSC-RSCIR. VDAM enriches reference and gallery representations with salient local patch details, while TGCM composes instruction-relevant evidence from reference and edited images into a contextual pseudo-word.</em></p>
</div>

Built upon a frozen OpenAI CLIP ViT-L/14 backbone, **FGSC-RSCIR** consists of two modules:

1. **Visual Detail Aggregation Module (VDAM)**: Builds on the dual-criterion patch aggregation strategy of FGA-CLIP. Using intermediate-layer CLS-to-patch attention and cosine similarity (layer $\ell = 18$, top patch ratio $\eta = 0.10$), VDAM aggregates salient final-layer patch descriptors with the global feature ($\alpha = 0.5$) for both gallery and reference images.
2. **Text-Guided Composition Module (TGCM)**: Builds on a pretrained Context-I2W mapping network equipped with a lightweight internal adapter (general residual path + text-guided local path, placed after Cross-Attn and before Feed Forward in each latent block). Only the internal adapter is trained in two stages on RSITMD image–caption pairs while CLIP and pretrained mapping weights remain frozen. At inference, TGCM maps the midpoint of standard CLIP reference and edited image tokens (or reference tokens alone in the fast editing-free variant `w/o Editor`) into a contextual pseudo-word reinserted into the CLIP text encoder.

The composed query combines the enhanced reference representation $r_{\mathrm{vdam}}$, direct query text $t$, and contextual composition $c$:

```text
q = normalize(normalize(r_vdam + t) + c_midpoint)     # Full FGSC-RSCIR
q = normalize(normalize(r_vdam + t) + c_reference)    # Editing-free variant (w/o Editor)
score(q, g) = q · g_vdam
```

---

<a id="arcir"></a>
## 🛰️ ARCIR Benchmark

<div align="center">
  <img src="assets/arcir_showcase.png" width="100%" alt="ARCIR Benchmark Six Attribute Modification Categories">
  <p><em>Representative ARCIR queries across all six attribute modification categories and diverse remote sensing scenes. Each reference image is paired with five distinct edits of the same scene, forming challenging hard negatives in the full 1,200-image gallery.</em></p>
</div>

### Benchmark Statistics

**ARCIR** pairs **200 real remote sensing reference images** (20 per scene across 10 RSITMD categories) with **1,000 independently edited targets** (5 distinct attribute modifications per reference, `256×256` PNG), yielding **1,000 evaluation queries** over a **1,200-image full gallery** (1,199 valid candidates per query after excluding the query's own reference).

| Benchmark | Queries | Gallery Images | Scenes / Events | Modification Focus | Evaluation Split |
| :--- | :---: | :---: | :---: | :--- | :---: |
| **ARCIR (Ours)** | **1,000** | **1,200** | 10 scenes (100 queries each) | 6 fine-grained object & attribute types (`color`, `context`, `density`, `existence`, `quantity`, `shape`) | `test` (inference-only) |
| PatternCIR | 2,645 | 2,564 | 19 scenes | 6 attribute modification types | `test` |
| xView2-CIR | 291 | 582 | 10 disaster events | Location-preserving pre-/post-disaster state retrieval | `test` |

- **ARCIR Scenes (100 queries & 120 images each)**: `airport`, `baseballfield`, `bridge`, `denseresidential`, `industrial`, `parking`, `playground`, `port`, `stadium`, `storagetanks`.
- **ARCIR Attribute Distribution**: `color` (200), `context` (180), `existence` (180), `shape` (180), `quantity` (160), `density` (100).

<a id="download"></a>
### Download

- **ARCIR Benchmark** (`ARCIR.zip`, ~140 MB): [Baidu Netdisk](https://pan.baidu.com/s/1_RzaTgC6SFewDPzDZ-R5yA?pwd=i59t) (extraction code: `i59t`)

<details>
<summary><strong>Directory Structure & Annotation Format</strong></summary>

After extracting with `unzip ARCIR.zip`:

```text
ARCIR/
├── README.md
├── metadata.json
├── annotations/
│   ├── records_5way.json   # Primary 1,000 test queries (5-target related groups, reference excluded)
│   ├── records.json        # Same 1,000 queries with reference included in img_set.members
│   ├── image_index.json    # Mapping from image_id to relative path under images/ (1,200 images)
│   └── splits.json         # Evaluation split membership (test)
└── images/
    ├── reference/          # 200 real reference images across 10 scenes
    ├── color/              # 200 targets
    ├── context/            # 180 targets
    ├── density/            # 100 targets
    ├── existence/          # 180 targets
    ├── quantity/           # 160 targets
    └── shape/              # 180 targets
```

Example record in `annotations/records_5way.json`:

```json
{
  "pairid": 1,
  "reference": "rscirr_airport_001_reference",
  "target_hard": "rscirr_airport_001_existence_01",
  "target_soft": {
    "rscirr_airport_001_existence_01": 1.0
  },
  "caption": "add several parked airplanes beside the main runway",
  "edit_type": "existence",
  "scene": "airport",
  "img_set": {
    "id": "rscirr_airport_001_reference",
    "members": [
      "rscirr_airport_001_existence_01",
      "rscirr_airport_001_quantity_02",
      "rscirr_airport_001_context_03",
      "rscirr_airport_001_shape_04",
      "rscirr_airport_001_color_05"
    ],
    "target_rank": 1
  },
  "split": "test"
}
```

- `pairid`: Unique query index (`1`–`1000`).
- `reference` / `target_hard`: Reference and ground-truth target image IDs resolved via `annotations/image_index.json`.
- `caption`: Textual modification instruction.
- `edit_type` / `scene`: Attribute modification type and scene category used for fine-grained group analysis.
- `img_set.members`: Same-scene edited targets sharing the same reference image.

</details>

---

<a id="results"></a>
## 📊 Experimental Results

### Main Retrieval Comparison

Full-gallery evaluation (`%`) with reference exclusion across **ARCIR**, **PatternCIR**, and **xView2-CIR** (see Table 1 in the paper for additional `R@20` and `R@50` results). FGSC-RSCIR uses `FLUX.2-klein-9B` as the default editing backend; bold marks the highest score in each column.

We will also release the evaluation configurations for **FGSC-RSCIR** across all three benchmarks to facilitate reproducibility and further research.

<table>
  <thead>
    <tr>
      <th rowspan="2" align="left">Method</th>
      <th colspan="4" align="center">ARCIR</th>
      <th colspan="4" align="center">PatternCIR</th>
      <th colspan="4" align="center">xView2-CIR</th>
    </tr>
    <tr>
      <th align="center">R@1</th><th align="center">R@5</th><th align="center">R@10</th><th align="center">MRR</th>
      <th align="center">R@1</th><th align="center">R@5</th><th align="center">R@10</th><th align="center">MRR</th>
      <th align="center">R@1</th><th align="center">R@5</th><th align="center">R@10</th><th align="center">MRR</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Pic2Word (CVPR'23)</td>
      <td align="center">5.10</td><td align="center">18.40</td><td align="center">30.20</td><td align="center">13.54</td>
      <td align="center">7.30</td><td align="center">21.40</td><td align="center">30.43</td><td align="center">15.18</td>
      <td align="center">17.18</td><td align="center">37.11</td><td align="center">48.45</td><td align="center">27.47</td>
    </tr>
    <tr>
      <td>SEARLE-XL (ICCV'23)</td>
      <td align="center">5.90</td><td align="center">16.10</td><td align="center">29.70</td><td align="center">13.42</td>
      <td align="center">6.28</td><td align="center">18.41</td><td align="center">27.03</td><td align="center">13.56</td>
      <td align="center">15.12</td><td align="center">35.05</td><td align="center">45.70</td><td align="center">25.20</td>
    </tr>
    <tr>
      <td>Context-I2W (AAAI'24)</td>
      <td align="center">8.60</td><td align="center">26.00</td><td align="center">39.40</td><td align="center">18.48</td>
      <td align="center">8.51</td><td align="center">24.27</td><td align="center">34.18</td><td align="center">17.38</td>
      <td align="center">15.46</td><td align="center">32.30</td><td align="center">45.02</td><td align="center">24.82</td>
    </tr>
    <tr>
      <td>LinCIR (CVPR'24)</td>
      <td align="center">4.50</td><td align="center">16.10</td><td align="center">27.80</td><td align="center">12.40</td>
      <td align="center">6.54</td><td align="center">18.41</td><td align="center">26.92</td><td align="center">13.79</td>
      <td align="center">9.28</td><td align="center">24.05</td><td align="center">36.43</td><td align="center">18.62</td>
    </tr>
    <tr>
      <td>TisCIR (IJCAI'25)</td>
      <td align="center">1.90</td><td align="center">8.30</td><td align="center">17.00</td><td align="center">7.17</td>
      <td align="center">7.83</td><td align="center">21.10</td><td align="center">31.57</td><td align="center">15.83</td>
      <td align="center">1.37</td><td align="center">6.53</td><td align="center">14.09</td><td align="center">6.15</td>
    </tr>
    <tr>
      <td>OSrCIR (CVPR'25)</td>
      <td align="center">2.50</td><td align="center">9.50</td><td align="center">16.70</td><td align="center">7.97</td>
      <td align="center">4.08</td><td align="center">11.57</td><td align="center">18.87</td><td align="center">9.43</td>
      <td align="center">4.47</td><td align="center">13.40</td><td align="center">21.99</td><td align="center">11.07</td>
    </tr>
    <tr>
      <td>G-MIXER (CVPR'26)</td>
      <td align="center">16.40</td><td align="center">43.20</td><td align="center">58.50</td><td align="center">29.82</td>
      <td align="center">3.67</td><td align="center">13.23</td><td align="center">21.89</td><td align="center">10.17</td>
      <td align="center">7.56</td><td align="center">23.71</td><td align="center">34.36</td><td align="center">16.59</td>
    </tr>
    <tr>
      <td><strong>FGSC-RSCIR (Ours)</strong></td>
      <td align="center"><strong>22.80</strong></td><td align="center"><strong>56.20</strong></td><td align="center"><strong>70.20</strong></td><td align="center"><strong>37.71</strong></td>
      <td align="center"><strong>12.40</strong></td><td align="center"><strong>31.57</strong></td><td align="center"><strong>44.73</strong></td><td align="center"><strong>22.79</strong></td>
      <td align="center"><strong>26.46</strong></td><td align="center"><strong>48.45</strong></td><td align="center"><strong>54.98</strong></td><td align="center"><strong>37.45</strong></td>
    </tr>
  </tbody>
</table>

<details>
<summary><strong>Component Ablation & Accuracy–Efficiency Trade-off</strong></summary>

**Cumulative Component Ablation (R@1 / MRR, %)**

| Configuration | ARCIR R@1 / MRR | PatternCIR R@1 / MRR | xView2-CIR R@1 / MRR |
| :--- | :---: | :---: | :---: |
| CLIP text only | 1.20 / 5.41 | 4.99 / 11.25 | 1.03 / 5.18 |
| CLIP image only | 10.50 / 23.81 | 8.43 / 17.47 | 11.00 / 17.44 |
| + Gallery VDAM | 12.30 / 26.65 | 8.62 / 17.68 | 11.34 / 18.05 |
| + Ref.-only TGCM | 14.60 / 29.31 | 10.40 / 20.57 | 20.62 / 28.79 |
| + Direct text branch | 17.70 / 32.02 | 11.34 / 21.87 | 23.71 / 33.69 |
| + Image editor | 19.60 / 34.08 | 11.87 / 22.09 | 25.09 / 35.52 |
| **+ Ref. VDAM (Full)** | **22.80 / 37.71** | **12.40 / 22.79** | **26.46 / 37.45** |

**Whole-Test-Set Inference Time (seconds)**

| Method | ARCIR | PatternCIR | xView2-CIR |
| :--- | :---: | :---: | :---: |
| Pic2Word | 19.97 | 26.56 | 17.17 |
| SEARLE-XL | 22.40 | 42.61 | 13.28 |
| Context-I2W | 23.84 | 46.64 | 13.95 |
| LinCIR | 8.84 | 14.65 | 6.36 |
| TisCIR | 8.43 | 15.80 | 5.85 |
| OSrCIR | 11366.00 | 28316.00 | 4177.00 |
| G-MIXER | 1014.14 | 2985.09 | 416.73 |
| **FGSC-RSCIR (w/o Editor)** | **27.93** | **61.40** | **15.28** |
| **FGSC-RSCIR (FLUX.2-klein-9B)** | 2679.23 | 3751.05 | 2350.47 |

</details>

<details>
<summary><strong>Gallery Scalability (RS5M Distractors) & Scene/Attribute Analysis</strong></summary>

<div align="center">
  <img src="assets/exp_gallery.png" width="100%" alt="Gallery Expansion with RS5M Distractors">
  <p><em>MRR (%) as 1k, 5k, and 10k RS5M distractor images are appended to each gallery.</em></p>
  <br>
  <img src="assets/exp_radar.png" width="100%" alt="Scene and Attribute Group Analysis">
  <p><em>MRR (%) breakdown across scene, attribute, event, and disaster-type groups.</em></p>
</div>

</details>

### Qualitative Retrieval Comparison

<div align="center">
  <img src="assets/retrieval_qualitative.jpg" width="100%" alt="Qualitative Top-5 Retrieval Comparison">
  <p><em>Top-5 retrieval comparison across ARCIR, PatternCIR, and xView2-CIR. Green borders mark exact annotated targets; red borders mark other gallery candidates.</em></p>
</div>

---

## 💻 Code

The retrieval, evaluation, and two-stage adapter training code for **FGSC-RSCIR**, together with the pretrained TGCM adapter checkpoint, is currently being organized and will be released in this repository. Please stay tuned!

---

<a id="citation"></a>
## 📝 Citation

If you find **FGSC-RSCIR** or the **ARCIR** benchmark useful for your research, please consider citing our paper:

```bibtex
@article{wang2026fgscrscir,
  title={FGSC-RSCIR: Fine-Grained Semantic Composition for Remote Sensing Composed Image Retrieval},
  author={Wang, Shuhuai and Cao, Zhi and Pei, Songwei and Liu, Bingfeng and Huang, Yuanzhou and Chai, Duo and Li, Qian and Wang, Shangguang},
  journal={arXiv preprint arXiv:2612.34560},
  year={2026}
}
```

---

## 🙏 Acknowledgements

This work builds upon [OpenAI CLIP](https://github.com/openai/CLIP), [Context-I2W](https://github.com/Pter61/Context-I2W), [FGA-CLIP](https://doi.org/10.1016/j.asoc.2026.115128), [RSITMD](https://doi.org/10.1109/TGRS.2021.3078451), [PatternCIR / TisCIR](https://www.ijcai.org/proceedings/2025/171), [xView2-CIR](https://arxiv.org/abs/2605.24442), [RS5M](https://github.com/om-ai-lab/RS5M), and [FLUX.2-klein-9B](https://huggingface.co/black-forest-labs/FLUX.2-klein-9B). We sincerely thank the authors for making their code, models, and datasets publicly available.
