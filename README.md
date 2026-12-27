# Massachusetts Building Footprint Segmentation

This project segments building footprints in aerial images using a U-Net with a ResNet34 encoder and the Massachusetts Buildings Dataset. The documented notebook covers data preparation, model setup, evaluation, and inference.

## Results

The included training history records a best validation IoU of 63.32% at epoch 9. The notebook also demonstrates qualitative inference on an image of Yerevan. That image has no ground-truth mask, so its prediction is not an accuracy measurement.

![Massachusetts test image, ground truth and prediction](assets/massachusetts_test_prediction.png)

![Yerevan building footprint inference](assets/yerevan_inference_demo.png)

## Repository contents

- `building_footprint_segmentation.ipynb` is the end-to-end notebook with detailed Armenian explanations.
- `assets/` contains the two example screenshots.
- `outputs/` contains CSV training and evaluation records plus the experiment config.
- `requirements.txt` lists Python dependencies.

## Run the notebook

Download the [Massachusetts Buildings Dataset](https://www.kaggle.com/datasets/balraj98/massachusetts-buildings-dataset) from Kaggle. The image and mask files are not included in this repository because of their size. Configure the notebook paths to your local dataset, install dependencies with `pip install -r requirements.txt`, then open the notebook in Jupyter. Training can be time-consuming and benefits from a CUDA GPU.

## Scope and limitations

The saved notebook includes the training function, preprocessing, metrics, plots, and inference examples. Its training call is commented out, so the visible outputs are from a previous run. Local model checkpoint weights are excluded. The history contains 14 recorded epochs while the configuration allows up to 20. Saved outputs reflect different runs and environments, including a CUDA/AMP training configuration and CPU inference. Cross-validation, systematic threshold tuning, GIS polygon export, and a deployed inference API are not included.

The dataset remains governed by its Kaggle terms. Check those terms before redistributing dataset imagery or masks.
