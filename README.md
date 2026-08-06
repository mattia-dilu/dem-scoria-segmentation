# Automated Scoria Cone Detection from DEMs with Mask R-CNN

**Academic project developed for the Computer Vision course — Project Grade: 30/30**  
*Author: Mattia Di Luca — University of Genoa*

## Overview & Academic Context
Scoria cones are relatively small volcanic landforms commonly identified through manual inspection of Digital Elevation Models (DEMs). This project automates this process by combining terrain-derived features, annotation refinement, and a **Mask R-CNN** instance segmentation model.

*Note on Data:* The DEMs and geological annotations (El Hierro, Mount Etna, Jeju Island) were provided by the Computer Vision and Geological research groups at the University of Genoa. As ongoing academic research, the raw data is not publicly distributed. This repository serves purely as a **portfolio showcase** of the code and methodology.

## 🛠️ Methodology
1. **Annotation Refinement**: Fragmented polylines were converted into learnable binary masks using geometric reconstruction, convex-hulls, and Otsu thresholding.
2. **Terrain Feature Extraction**: Instead of raw elevation, DEMs were transformed into 3 complementary channels: *Texture shading*, *Slope*, and *Roughness* (computed dynamically using a physical 55m sliding window).
3. **Instance Segmentation**: A pre-trained Mask R-CNN (via `torchvision`) was fine-tuned to predict bounding boxes and pixel-level masks for each scoria cone.

## 📊 Results
The pipeline demonstrates that combining terrain-derived representations, domain-guided annotation refinement, and instance segmentation effectively detects volcanic cones.

| Component | Precision | Recall | F1 | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Hough Transform (baseline)** | 0.82% | 2.15% | 1.19% | Classical geometry-driven detection fails on irregular volcanic terrain. |
| **Mask Refinement** | — | — | — | Convex Hull closes fragmented annotations; Otsu thresholding trims overestimated boundaries. |
| **Mask R-CNN — El Hierro** (held-out val) | 89.81% | 90.97% | 90.38% | IoU 0.3, evaluated only on the 51 held-out validation patches. |
| **Zero-Shot — Etna** | 36.66% | 70.28% | 48.19% | High recall shows real cross-volcano generalization; precision drops from domain shift. |
| **Qualitative — Jeju** | — | — | — | 114 detections after NMS, no ground truth available. Visually plausible, treated as a sanity check only. |

*   **El Hierro:** On familiar terrain, it reaches a strong **90.38% F1-score**, suggesting the model learns real spatial patterns rather than memorizing training examples.
*   **Mount Etna:** High recall (**70.28%**) demonstrates real cross-volcano generalization, while the precision drop reveals the impact of domain shift.
*   **Jeju Island:** A qualitative check yielded 114 visually plausible detections after NMS, confirming robustness even without available ground truth.

## 🚀 Future Work & Limitations
*   **Mixed-resolution training** (2m and 5m patches) and **domain adaptation** to reduce the performance gap across different geographic regions.
*   **Fine-tuning** on Mount Etna using a small labeled subset.
*   **Ground-truth acquisition** for Jeju Island to enable rigorous quantitative evaluation.

## 💻 Technologies Used
`Python` • `PyTorch` • `Torchvision` • `Rasterio` • `GeoPandas` • `NumPy` • `OpenCV`
