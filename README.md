# Multimodal A.I: A Revolution for Enterprise Digital Transformation in Vietnam

LaTeX source repository for the research paper **"Multimodal A.I: A Revolution for Enterprise Digital Transformation in Vietnam"**.

## Overview

This research investigates the deployment of **Multimodal AI** and **Cognitive Robotic Process Automation (RPA)** in enterprise workflows in Vietnam, combining an enterprise e-commerce case study with a modular two-stage architecture for multimodal information extraction and entity resolution.

### Key Highlights
- **Modular Two-Stage Architecture:** Separates signal perception (specialized OCR and ASR modules) from semantic reasoning (zero-shot structured entity extraction with an LLM).
- **Hybrid Entity Resolution:** Combines dense semantic retrieval (Sentence-BERT) and sparse lexical matching (BM25) via Reciprocal Rank Fusion (RRF) over a 50,000-SKU enterprise catalog.
- **Experimental Performance:**
  - Extraction F1-score: **0.91** (visual inputs) and **0.85** (acoustic inputs).
  - Retrieval performance: **0.93 Recall@5** across 50,000 SKUs.
  - Cost & efficiency: **$13.50 per 1,000 documents** (a **55% cost reduction** compared to end-to-end flagship LLM deployment) and an **87.5% reduction** in human-equivalent workload.
- **Enterprise Case Study:** Demonstrated a **95.61%** product search quality score, **99.76%** model code lookup accuracy, and absorption of up to **416 hours** of human-equivalent labor.

**Keywords:** Multimodal Information Extraction, Robotic Process Automation, Large Language Models, Hybrid Retrieval, Entity Resolution, Enterprise Automation.  
**JEL Classification:** O33, L86, M15

## Repository Structure

```text
.
├── main.tex                         # Main LaTeX entrypoint (document config, title, abstract, TOC)
├── main.pdf                         # Compiled PDF output
├── references.bib                   # BibLaTeX bibliography (APA style)
└── sections/
    ├── 1_introduction.tex           # Introduction, problem statement, RQs & contributions
    ├── 2_literature_review.tex      # Literature review & research gap
    ├── case_study.tex               # Enterprise Multimodal AI integration case study
    ├── 3_methodology.tex            # Two-stage extraction & hybrid entity resolution methodology
    ├── 4_experimental_setup.tex     # Datasets, synthetic pipeline, metrics & evaluation setup
    ├── 5_results.tex                # Results, cost/latency analysis, ablation & error analysis
    └── 6_conclusion.tex             # Conclusion
```

## Building the Paper

This document uses `fontspec` (`Times New Roman`) and `biblatex` (`backend=biber`, APA style), so it must be compiled with **XeLaTeX** (or **LuaLaTeX**) and **Biber**:

```bash
xelatex main.tex
biber main
xelatex main.tex
xelatex main.tex
```

Or using `latexmk`:

```bash
latexmk -xelatex -bibtex main.tex
```

## Confidentiality Notice

> ©2026 Alpha Data Academy Co., Ltd. All rights reserved. Confidential and Proprietary.  
> No part of this research may be reproduced, cited, or shared with third parties without the express written permission of Alpha Data Academy Co., Ltd.
