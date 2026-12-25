# MVTec AD cable data

Obtain the cable category from the [official MVTec AD dataset page](https://www.mvtec.com/research-teaching/datasets/mvtec-ad). Follow the dataset provider's terms. The raw dataset is not redistributed here.

The notebook expects these relative paths below `DATA_ROOT`:

| Relative path | Contents |
| --- | --- |
| `cable/train/good/*.png` | Defect-free training images |
| `cable/test/good/*.png` | Defect-free evaluation images |
| `cable/test/<defect_type>/*.png` | Defective evaluation images |
| `cable/ground_truth/<defect_type>/*_mask.png` | Pixel annotations for defective images |

For example, if images are in `/datasets/mvtec/cable`, set `DATA_ROOT = "/datasets/mvtec"` in the Setup cell. If you place the category in this repository's `data/cable`, set `DATA_ROOT` to the absolute path of `data`.

The code expects 224 normal training images and the 150-image original evaluation pool. It makes a shared 30/120 validation/test split from that pool, stratified by defect type with seed 42.
