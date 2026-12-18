# Fruit Quality Detector

A simple machine learning project to detect the quality of fruits from images. This repository contains code for training and evaluating a classifier that predicts whether fruit is 'Fresh' or 'Rotten'.

## Features
- Image preprocessing and augmentation
- Model training and evaluation scripts
- Simple command-line usage for inference

## Requirements
- Python 3.8+
- TensorFlow or PyTorch (depending on the implementation in the repo)
- OpenCV, Pillow
- numpy, pandas

Install dependencies (example):

```bash
pip install -r requirements.txt
```

## Usage
1. Prepare your dataset in a folder structure like:

```
dataset/
  train/
    fresh/
    rotten/
  val/
    fresh/
    rotten/
```

2. Train the model (example):

```bash
python train.py --data_dir dataset --epochs 20 --batch_size 32
```

3. Run inference on an image:

```bash
python predict.py --model_path models/best_model.pth --image path/to/fruit.jpg
```

## Dataset
If you don't have a dataset, you can use publicly available fruit quality datasets or create your own by collecting images and labeling them as `fresh` or `rotten`.


