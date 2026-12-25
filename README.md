# Cable Defect Detection and Localization

**PatchCore with CLAHE and Gaussian preprocessing**  
Digital Image Processing (ARTI 403) · Group 7 · Imam Abdulrahman Bin Faisal University

An academic computer vision project that detects defective cable cross-sectional images and highlights suspected defect regions. We compare four preprocessing configurations on the **MVTec AD cable** category using the same data split and detector settings.

[Notebook](notebooks/Cable_Defect_Detection.ipynb) · [Report](docs/report.pdf) · [Presentation](docs/presentation.pdf) · [Results](results/metrics.csv)

![Baseline and CLAHE localization on the same cable images](assets/localization_comparison.png)

## Research question

How do CLAHE and Gaussian filtering affect image-level defect detection and pixel-level localization within a PatchCore-based pipeline?

The comparison includes Baseline, CLAHE, Gaussian, and CLAHE + Gaussian. CLAHE enhances the LAB luminance channel; the Gaussian preprocessing uses a 3 × 3 kernel with σ = 0.8. Images are resized to 224 × 224 without cropping away image content.

## Method

1. Extract patch features from **layer2 and layer3 of a frozen, ImageNet-pretrained Wide-ResNet50-2**.
2. Build a memory bank from defect-free training images, retaining a **10% greedy coreset** of 1,024-dimensional patch embeddings.
3. Compare test patches with their nearest normal memory-bank patch (**k = 1**). The maximum patch distance provides the image anomaly score.
4. Upsample and smooth patch scores to create anomaly maps; threshold and apply morphological opening/closing to obtain defect masks.
5. Choose image and pixel thresholds independently on validation data, then evaluate the held-out test set.

The fixed anomaly-map smoothing (σ = 4) is separate from the Gaussian image preprocessing being compared. This is a project implementation based on PatchCore, rather than the authors' official implementation.

## Dataset and split

| Partition | Images | Purpose |
| --- | ---: | --- |
| Training | 224 defect-free | Build normal-feature memory banks |
| Validation | 30 | Select image and pixel thresholds |
| Held-out test | 120: 46 defect-free, 74 defective | Final evaluation |

The original 150-image MVTec cable test pool is divided into validation and held-out test partitions, stratified by defect type, with seed 42. The training partition is unchanged.

The raw dataset is **not included**. Obtain it from the [official MVTec AD dataset page](https://www.mvtec.com/research-teaching/datasets/mvtec-ad), follow the provider's terms, and use the directory layout in [data/README.md](data/README.md).

## Recorded results

| Configuration | Image AUROC | Precision | Recall | F1 | Pixel AUROC | Mean IoU |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Baseline | 0.9988 | 0.9487 | 1.0000 | 0.9737 | 0.9883 | **0.4340** |
| CLAHE | 0.9994 | 0.9865 | 0.9865 | 0.9865 | 0.9879 | 0.4278 |
| Gaussian | 0.9988 | 0.9610 | 1.0000 | 0.9801 | **0.9887** | 0.4255 |
| CLAHE + Gaussian | 0.9994 | 0.9737 | 1.0000 | **0.9867** | 0.9878 | 0.4097 |

Mean IoU is computed **after morphology, on defective held-out test images only**. Values above are the rounded results displayed in the saved notebook.

**Main finding:** all configurations achieved strong image-level detection. Although CLAHE + Gaussian gave the highest observed F1, paired bootstrap analysis with 2,000 resamples did not establish a clear detection improvement over Baseline. Its mean localization IoU was lower by 0.0243 (95% paired-bootstrap interval: −0.0403 to −0.0081). Strong detection does not guarantee precise defect boundaries.

![Image-level confusion matrices](assets/confusion_matrices.png)

Additional outputs include [bootstrap intervals](results/bootstrap_differences.csv), [20-split stability summaries](results/split_stability_summary.csv), and visual examples of [false alarms](assets/baseline_false_alarms.png) and a [missed cable-swap defect](assets/clahe_missed_defect.png).

## Run the notebook

The recorded experiment ran with CUDA on Kaggle. A GPU is recommended: feature extraction, coreset selection, and nearest-neighbor search are computationally expensive on CPU.

```bash
git clone https://github.com/Zainabalmousa212/cable-defect-detection-and-localization.git
cd cable-defect-detection-and-localization
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab notebooks/Cable_Defect_Detection.ipynb
```

In the Setup cell, set `DATA_ROOT` to the directory **containing** `cable`, then run the cells in order. On Kaggle, attach the cable dataset, enable GPU and Internet, and leave `DATA_ROOT = None` to discover a single valid cable directory automatically. Internet is needed for the pretrained backbone weights on first use. On Colab, upload/open the notebook and set `DATA_ROOT` to your mounted dataset location.

The notebook builds memory banks during execution; trained banks are not bundled. It generates metrics, plots, bootstrap results, stability analyses, and analyzer-demo outputs in `results` (`/kaggle/working/results` on Kaggle). The `analyze_image` function supports inspecting individual images after the preceding cells have run. For an unseen image path, it builds and calibrates a model once per configuration.

## Files

| Location | Contents |
| --- | --- |
| `notebooks/` | Experiment notebook with recorded outputs |
| `docs/` | Public copies of the report and presentation |
| `assets/` | PNG figures extracted from the saved notebook |
| `results/` | Displayed metrics, bootstrap intervals, stability summaries, and provenance |
| `data/README.md` | Dataset access and expected structure |
| `requirements.txt` | Direct notebook dependencies |

## Reproducibility and limitations

- The saved outputs come from the supplied project notebook. Packaging checks validated its structure and syntax and checked agreement with the report and presentation; the full GPU experiment has not been rerun for this repository upload.
- Dependency versions were not recorded in the source notebook. `requirements.txt` lists dependencies rather than a recovered environment lock; install compatible PyTorch/torchvision builds for your device.
- One cable category, one coreset seed, and a small validation set limit the conclusions. The 20 validation/test splits reuse the same images and fixed memory banks, so they measure internal stability rather than independent generalization.
- Resizing and the 28 × 28 feature grid limit boundary detail. Mean IoU excludes defect-free images and should be interpreted alongside pixel AUROC and false-alarm analysis.
- Public copies remove student IDs and identifier-based emails while retaining all author names. Experiment code cells and recorded outputs are preserved.

## Team

- Zainab Fuad Almousa
- Alreem Moeed Alsadiq
- Zainab Qusai Alsaeed
- Fatimah Falah Alalawi

## References

- Roth et al. (2022), *Towards Total Recall in Industrial Anomaly Detection*, CVPR. DOI: 10.1109/CVPR52688.2022.01392.
- Bergmann et al. (2019), *MVTec AD — A Comprehensive Real-World Dataset for Unsupervised Anomaly Detection*, CVPR. DOI: 10.1109/CVPR.2019.00982.
- Full related-work references appear in the [project report](docs/report.pdf).

Dataset images appearing in the figures are from MVTec AD and remain subject to the dataset provider's terms. Pretrained weights and dependencies retain their respective licenses.
