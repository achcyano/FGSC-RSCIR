# FGSC-RSCIR: Fine-Grained Semantic Composition for Remote Sensing Composed Image Retrieval

Official repository for **FGSC-RSCIR** and the **ARCIR** benchmark.

## Overview

Remote Sensing Composed Image Retrieval (RSCIR) retrieves target remote sensing images given a reference image and a textual modification instruction. **FGSC-RSCIR** combines a Visual Detail Aggregation Module (VDAM) for fine-grained reference and gallery representations with a Text-Guided Composition Module (TGCM) for text-guided multimodal composition. Alongside the framework, we introduce **ARCIR** (Attribute-guided Remote-sensing Composed Image Retrieval), a benchmark designed to evaluate fine-grained object and attribute modifications in remote sensing scenes.

## ARCIR Dataset

**ARCIR** contains **1,000 queries** and **1,200 images** (`256×256` PNG: 200 real reference images and 1,000 independently edited targets) across **10 remote sensing scenes** and **6 attribute modification types** (`color`, `context`, `density`, `existence`, `quantity`, `shape`). All queries and images belong to a single evaluation split (`test`).

- **Download (Baidu Netdisk)**: [https://pan.baidu.com/s/1_RzaTgC6SFewDPzDZ-R5yA?pwd=i59t](https://pan.baidu.com/s/1_RzaTgC6SFewDPzDZ-R5yA?pwd=i59t) (Extraction code: `i59t`)
  - `ARCIR.zip`: ARCIR benchmark images, annotations, and metadata.

After extracting with `unzip ARCIR.zip`, the directory layout is:

```text
ARCIR/
├── README.md
├── metadata.json
├── annotations/
│   ├── records_5way.json   # Retrieval queries with 5-target related groups (reference excluded)
│   ├── records.json        # Source-style retrieval queries with 6-image groups
│   ├── image_index.json    # Image IDs and relative image paths (1,200 images)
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

## Code

Code coming soon.
