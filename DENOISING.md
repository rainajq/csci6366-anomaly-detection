# Denoising Convolutional Autoencoder

The denoising model uses the same layers as the standard autoencoder. It receives noisy images as inputs and learns to reconstruct the clean originals.

## Training

- Normal categories: classes 0-7
- Anomaly categories: Bag (8) and Ankle boot (9)
- Gaussian noise standard deviation: 0.2
- Optimizer: Adam
- Loss function: MSE
- Epochs: 10
- Batch size: 128
- Validation split: 10%

## Anomaly Detection

We use clean test images and calculate the reconstruction error for each image. Images with errors above the 95th percentile of normal validation errors are classified as anomalies.

The notebook shows reconstruction examples, error distributions, and evaluation metrics. It also compares the results with the standard model's saved outputs.

## Run

Open `denoising_autoencoder.ipynb` in Google Colab and run all cells, or run locally:

```bash
python -m pip install -r requirements-denoising.txt
python -m notebook denoising_autoencoder.ipynb
```

## Results

| Metric | Standard | Denoising |
|---|---:|---:|
| Precision | 0.3598 | 0.2640 |
| Recall | 0.1180 | 0.0800 |
| F1-score | 0.1777 | 0.1228 |
| ROC-AUC | 0.6741 | 0.6730 |

The standard model detected 236 of 2,000 anomalies, compared with 160 for the denoising model. The denoising model detected 15.3% of bags but only 0.7% of ankle boots. Its normal detection rate was 94.42%, compared with 94.75% for the standard model.

Adding noise did not improve anomaly detection in this run. ROC-AUC was nearly the same, but the denoising model had lower precision and recall at its validation-based threshold. Learning to remove noise does not necessarily help distinguish unseen clothing categories.

These results compare one denoising run with the standard notebook's saved run. The standard model had no fixed seed; the denoising model used seed 42. More runs would be needed to check whether this pattern is consistent.
