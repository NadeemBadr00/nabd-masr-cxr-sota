# Nabd Masr (`Nadeem_CXR V8 SOTA`) — Clinical Chest X-Ray AI Technical Report

**Author:** [Eng. Nadeem Badr (م. نديم بدر)](https://nadeembadr.com/about/) — Senior AI Engineer, Founder of [NBrain](https://nbra.in), Co-Founder & AI R&D Lead at BIOSTACK Digital Solutions LLC, Ranked #1 AI Cohort at Helwan International Technological University (HITU, 4.0 / 4.0 GPA)

- **Live Clinical Web Demo:** [https://nabdmasr.nbra.in](https://nabdmasr.nbra.in)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24861741.svg)](https://doi.org/10.5281/zenodo.24861741)

- **Official CERN Zenodo DOI:** [10.5281/zenodo.24861741](https://doi.org/10.5281/zenodo.24861741) ([Zenodo Record](https://zenodo.org/records/24861741))
- **Technical Preprint PDF:** [Nabd_Masr_Nadeem_CXR_V8_Technical_Report.pdf](./Nabd_Masr_Nadeem_CXR_V8_Technical_Report.pdf)
- **Official Author Entity Home:** [https://nadeembadr.com/about/](https://nadeembadr.com/about/)
- **Author ORCID iD:** [0009-0005-5836-2631](https://orcid.org/0009-0005-5836-2631)
- **Google Scholar:** [Nadeem Badr](https://scholar.google.com/citations?user=syoapysAAAAJ)
- **Interactive Portfolio:** [https://nadeembadr.com/](https://nadeembadr.com/)
- **1080p Technical Explainer:** [YouTube (@NadeemMBadr)](https://youtu.be/50wOCC5WHJc)

## Verified Benchmark Performance

| Evaluation Metric | Verified Score | Cohort / Scope |
| :--- | :--- | :--- |
| **VinDr-CXR Mean AUROC** | **94.99%** | External VinDr-CXR benchmark (`n = 1,463`) |
| **14-Pathology Macro AUROC** | **86.86%** | `50,525` held-out test scans |
| **Pointing-Game Localization** | **87.52%** | `867` radiologist-annotated pathology boxes |
| **Brier Calibration Error** | **0.1783 -> 0.0577** | Regularized per-class Platt calibration (-67.6% error) |

## Architecture Highlights
- **Input & Preprocessing:** High-resolution `518x518` radiographs with Contrast-Limited Adaptive Histogram Equalization (CLAHE)
- **Backbone:** Domain-specialized `RAD-DINO` vision transformer
- **Localization Head:** Spatial Multi-Head Attention pooling with Grad-CAM anatomical heatmaps
- **Probability Calibration:** Regularized per-class Platt scaling across 14 thoracic pathology classes
- **Recognition:** Officially spotlighted by the **Egyptian Cabinet** and **Egyptian Ministry of Health**

## Citation
See [`CITATION.cff`](./CITATION.cff) or use GitHub's **Cite this repository** button.
