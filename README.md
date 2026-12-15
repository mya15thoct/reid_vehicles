# Vehicle Re-Identification (early experiments)

Early vehicle re-identification experiments on a custom two-camera traffic dataset, using a ViT / ResNet backbone with ID, triplet, center and ArcFace losses.

> **This is an early prototype.** The final method and benchmark are in **[WICV-Net / VN2V-Weather](https://github.com/mya15thoct/vehicles_dataset_model)** (manuscript under review at IEEE Access).

## Acknowledgement

The training framework (`config/`, `datasets/`, `loss/`, `model/`, `processor/`, `solver/`) is adapted from **[TransReID](https://github.com/damo-cv/TransReID)** by Shuting He et al. (MIT License, see [`LICENSE`](LICENSE)). Changes in this repository add a loader and config for the custom vehicle dataset (`datasets/custom_vehicle_dataset.py`, `configs/custom_vehicle.yml`).

## Run

```bash
pip install -r requirements.txt
python train.py --config_file configs/custom_vehicle.yml
python test.py  --config_file configs/custom_vehicle.yml
```
