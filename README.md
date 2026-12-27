# Massachusetts Buildings — Building Footprint Segmentation

A deep-learning project for detecting building footprints in aerial imagery. The main workflow is documented in [building_footprint_segmentation.ipynb](building_footprint_segmentation.ipynb).

![Building-footprint inference on a custom Yerevan aerial image](assets/yerevan_building_footprint_prediction.png)

## Project overview

This project trains a semantic-segmentation model to classify every pixel in an aerial RGB image as background or building. It uses the [Massachusetts Buildings Dataset](https://www.kaggle.com/datasets/balraj98/massachusetts-buildings-dataset).

The notebook documents the full workflow, from dataset checks and binary-mask preparation through patch generation, model training, test evaluation, error analysis, and inference on a custom image.

## Results

The following are saved results from the notebook. Patch-level metrics aggregate pixels across all test patches. Full-tile metrics aggregate pixels across the 10 complete test tiles.

| Evaluation | IoU | Dice | Precision | Recall | Pixel accuracy |
| --- | ---: | ---: | ---: | ---: | ---: |
| Test patches | 68.86% | 81.56% | 80.53% | 82.61% | 92.95% |
| Complete test tiles, global | 69.63% | 82.09% | 81.21% | 82.99% | 93.26% |

The mean IoU across individual test tiles is 68.53%. The lowest per-image IoU is 63.09%, and the highest is 74.85%. Global metrics and per-image averages weight the tiles differently.

## What the notebook does

1. **Inspects the dataset.** Checks image and mask readability, matching dimensions and filenames, invalid mask values, and duplicate images using SHA-256 hashes. The saved inspection covers 151 image-mask pairs, with 137 training, 4 validation, and 10 test tiles.
2. **Builds binary targets.** Converts black mask pixels to background class 0 and white pixels to building class 1.
3. **Creates training patches.** Divides 1500 × 1500 tiles into 256 × 256 patches with a stride of 224 pixels and 32 pixels of overlap. Edge positions are included, giving 49 patches per tile and 7,399 patches overall.
4. **Augments training data.** Uses horizontal and vertical flips, 90-degree rotations, brightness and contrast changes, and occasional Gaussian blur. Geometric transforms are applied consistently to images and masks.
5. **Trains a segmentation model.** Uses a U-Net with an ImageNet-initialized ResNet34 encoder. The loss is an equal-weighted combination of BCEWithLogitsLoss and Dice loss. AdamW, ReduceLROnPlateau, and early stopping are configured.
6. **Evaluates predictions.** Reports IoU, Dice, precision, recall, pixel accuracy, confusion matrices, per-image results, and spatial error maps.
7. **Runs custom-image inference.** Combines overlapping patch probability maps by averaging them over covered pixels, then applies a 0.5 threshold to produce the binary mask.

## Custom-image example

The image above shows a qualitative inference result for a Yerevan aerial image. The saved example is 1001 × 1572 pixels. The predicted building coverage is 24.04%, and inference took 3.58 seconds in that saved run.

There is no ground-truth mask for this custom image. Its building coverage is the proportion of pixels predicted as buildings, not an accuracy score. The example therefore does not measure model generalization to Yerevan.

## Reproduce the workflow

### 1. Download the data

Download and extract the [Massachusetts Buildings Dataset](https://www.kaggle.com/datasets/balraj98/massachusetts-buildings-dataset). Place the PNG folders next to the notebook:

```text
png/
├── train/
├── train_labels/
├── val/
├── val_labels/
├── test/
└── test_labels/
```

The raw dataset imagery is not stored in this repository.

### 2. Install dependencies

The commands below use PowerShell on Windows:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Open and run [building_footprint_segmentation.ipynb](building_footprint_segmentation.ipynb).

### 3. Train or load a model

The notebook defines the training function, but its fit_model(...) call is commented out. Enable that call to start a new training run. Training can take a long time, especially on a CPU.

The saved training history contains 14 epochs. The configuration allows up to 20 epochs, and the best saved validation IoU in that history is 63.32% at epoch 9. Model checkpoints such as outputs/best_model.pth are not included in the repository. Checkpoint-loading cells need a locally available checkpoint.

## Repository files

The following files support the notebook, describe the experiment, or preserve its saved results.

| File or folder | What it contains |
| --- | --- |
| README.md | Project overview, methodology, saved results, setup instructions, limitations, and this file guide. |
| building_footprint_segmentation.ipynb | The complete notebook with data checks, patch preparation, training code, evaluation, error maps, and custom-image inference. |
| requirements.txt | Notebook dependencies: NumPy, pandas, Matplotlib, Pillow, tqdm, OpenCV, scikit-learn, PyTorch, torchvision, Albumentations, segmentation-models-pytorch, seaborn, and JupyterLab. |
| metadata.csv | The 151 tile records, their train, validation, or test split, and image or mask paths and source URLs. |
| label_class_dict.csv | RGB color values for the two mask classes. Background is black and building is white. |
| config.json | Saved model and training settings, including the U-Net encoder, patch size, optimizer, learning rate, and threshold. |
| final_metrics_comparison.csv | A side-by-side summary of saved test-patch and complete-test-tile metrics. |
| full_image_results.csv | Evaluation results for each complete test tile, including inference timing and pixel confusion counts. |
| test_patch_metrics.csv | Aggregate evaluation metrics for the test patches. |
| training_history.csv | Per-epoch training and validation losses, metrics, and learning rate from the saved run. |
| .gitignore | Excludes the downloaded png/ and tiff/ dataset folders from version control. |
| assets/yerevan_building_footprint_prediction.png | The single screenshot displayed in this README. |

The raw PNG and TIFF dataset imagery is not included. Download it from Kaggle and place it in the folders expected by the notebook. The metadata and metric files are lightweight summaries that remain in the repository.

## Limitations

- The saved training history and notebook outputs are records of previous runs. A fresh clone does not automatically train a model, and notebook outputs may reflect different devices or runs.
- Yerevan has no ground-truth mask in this project, so the custom-image example cannot provide accuracy or a measured cross-city generalization result.
- The model outputs raster masks. GIS polygon export, cross-validation, threshold tuning, and production deployment are outside the current notebook.
- Checkpoints and the raw imagery must be supplied locally for the corresponding training or checkpoint-loading steps.

## Data source

- [Massachusetts Buildings Dataset on Kaggle](https://www.kaggle.com/datasets/balraj98/massachusetts-buildings-dataset)
- [University of Toronto aerial image datasets](https://www.cs.toronto.edu/~vmnih/data/)
- Volodymyr Mnih, *Machine Learning for Aerial Image Labeling*, PhD thesis, University of Toronto, 2013.

This repository is intended for educational and research use. Check the dataset license and terms before redistribution.
