# Recorded results

These files were extracted from the displayed outputs of the supplied, executed notebook. They were not produced by a new training run. Displayed tables are rounded to four decimal places; these CSVs do not recover unrounded runtime metrics or per-image predictions.

| File | Contents |
| --- | --- |
| `metrics.csv` | Image and pixel metrics, IoU before/after morphology, median timing |
| `bootstrap_metrics.csv` | Absolute metric estimates and 95% bootstrap intervals |
| `bootstrap_differences.csv` | Paired differences from Baseline with 95% intervals |
| `split_stability_summary.csv` | Aggregate statistics across 20 overlapping validation/test splits |
| `provenance.json` | Source checksum, packaging changes, and verification scope |

`IoU (+morphology)` averages per-image IoU on defective test images only. Image and pixel thresholds are selected independently on validation data. Timing medians cover three passes over the 150-image evaluation pool with warm-up and device synchronization; they are hardware-dependent, and are not a general speed benchmark.

The image-AUROC and F1 bootstrap difference intervals include zero. The combined CLAHE + Gaussian pipeline has lower IoU than Baseline, with a difference of −0.0243 and a 95% interval of [−0.0403, −0.0081]. Repeated splits reuse images and memory banks, so they are an internal stability check.
