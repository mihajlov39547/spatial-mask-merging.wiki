# Spatial Mask Merging (SMM)

Welcome to the **Spatial Mask Merging (SMM)** wiki!  
This space provides extended documentation, background, and usage examples for the SMM framework.

---

## 🧩 Overview

**Spatial Mask Merging (SMM)** implements a paper-faithful ILP-based correlation clustering algorithm for merging overlapping instance segmentation masks across image tiles.  
It was developed for research in large-scale aerial/remote-sensing imagery and general dense instance detection.

---

## 📚 Contents

1. [Overview](#-overview)
2. [Installation](#-installation)
3. [Running SMM](#-running-smm)
4. [Visualization](#-visualization)
5. [Evaluation](#-evaluation)
6. [Optimization](#-optimization)
7. [Known Limitations](#-known-limitations)
8. [Citation & License](#-citation--license)

---

## ⚙️ Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/mihajlov39547/spatial-mask-merging.git
cd spatial-mask-merging
pip install -r requirements.txt
# Optional extras
pip install torch pulp optuna rtree opencv-python-headless matplotlib
```

---

## 🚀 Running SMM

To merge overlapping instance masks:

```bash
python smm/smm.py --pred_dir /path/to/predictions --out_dir ./merged_jsons
```

**Notes:**
- `--iou_thresh` controls the box-level IoU threshold.
- `--mask_iou_thresh` controls mask-level overlap merging.
- Set `--method ilp` for exact correlation clustering (default).

---

## 🖼️ Visualization

Visualize merged predictions or ground truth annotations:

```bash
python tools/visualization.py --pred_dir /path/to/pred_jsons --image_dir /path/to/images
```
Each image will produce a `*_visualization.pdf` overlay for qualitative inspection.

---

## 📊 Evaluation

Evaluate merged results against ground truth:

```bash
python tools/evaluation.py --pred_dir ./merged_preds --gt_dir ./gt_json --img_dir ./images --out_csv ./results/eval.csv
```

Outputs include:
- **Precision, Recall, F1, Dice, PQ**
- **Average Fragments, Count Error, Mean Error**

---

## 🔧 Optimization

Use the built-in Optuna optimizer to tune merging thresholds:

```bash
python tools/optimize_smm.py --pred_dir ./preds --gt_dir ./gt_json --n_trials 50
```

The optimizer runs correlation clustering for multiple parameter sets and reports the best-performing configuration.

---

## ⚠️ Known Limitations

- Limited testing on large-scale datasets (iSAID, DIOR).  
- ILP backend (`pulp`) can be slow for high-resolution images.  
- Visualization scripts assume consistent annotation formats.

---

## 🧠 Citation & License

If you use this code in your research, please cite:

> Marko Mihajlović, *Spatial Mask Merging (SMM)*, 2025.  
> Copyright (c) 2025 Marko Mihajlović, with contributions from Marina Marjanović.  
> Licensed under the MIT License.

---

[⬅ Back to Repository](https://github.com/mihajlov39547/spatial-mask-merging)
