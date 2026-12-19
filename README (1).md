# Uncertainty-Aware Vertebral Landmark Detection and Spondylolisthesis Measurement on Lateral Lumbar Radiographs

Authors: Shaifuddin Islam Miraj, Rabeya Akter Rumi, Md. Zahid Hasan, Md. Jakaria Zobair
Health Informatics Research Lab, Department of CSE, Daffodil International University, Dhaka, Bangladesh

A four-stage research pipeline for lateral lumbar radiographs:
1. **Detection:** consensus of 3x YOLOv8s-pose (seeds 42, 43, 44) and a torchvision Keypoint R-CNN (Hungarian matching).
2. **Corner refinement:** HRNet-W32 + DARK sub-pixel decoding (4 corners per vertebra, L1 to S1).
3. **Measurements:** slip %, lordosis L1-S1, disc height index, wedge ratio.
4. **Uncertainty:** split conformal prediction (alpha = 0.10) with separate edge / middle radii, and a referral gate.

> Research prototype. Not clinically validated. The referral gate is specified but not yet evaluated on the test set.

## Repository layout
```
main.tex, body.tex, refs_items.tex   LaTeX manuscript (IEEEtran)
figures/                              the 9 manuscript figures
spondylolisthesis_pipeline.ipynb      : Kaggle notebook (data preparation, YOLOv8s-pose x3, Keypoint R-CNN, HRNet-W32 + DARK, conformal intervals, ablations, stress tests). Run cells top to bottom.
figures.txt                           Figure list with direct image links
```

## Data (not redistributed here)
- BUU-LSPINE (lateral view, 400 images): Klinwichit et al., Appl. Sci. 13(15):8646, 2023, doi:10.3390/app13158646
- Spondylolisthesis Vertebral Landmark, Mendeley Data V1, doi:10.17632/5jdfdgp762.1
Images were split by patient (about 70/15/15). 90 N#-Olisthesis images were used only as a held-out stress test.

## Reproducibility
- Fixed seeds: 42, 43, 44 (YOLOv8s-pose). Single training run; Kaggle NVIDIA T4.
- HRNet-W32 (timm): 256x256 crops, 64x64 heatmaps, sigma = 2 px, 40 epochs, batch 32, lr 5e-4, cosine schedule.
- All confidence intervals are bootstrap (2,000 resamples) over images.

## Build the paper
Upload this repository as a zip to Overleaf (template: IEEEtran, compiler: pdfLaTeX, main file: `main.tex`).

## How to cite
S. I. Miraj, R. A. Rumi, M. Z. Hasan, and M. J. Zobair, "Uncertainty-Aware Vertebral Landmark Detection and Spondylolisthesis Measurement on Lateral Lumbar Radiographs," manuscript, Daffodil International University, 2026. [Update with journal, volume, pages and DOI after publication.]

## Contact
[corresponding author e-mail]

Repository: https://github.com/Miraz1018/spondylolisthesis-uncertainty-pipeline
