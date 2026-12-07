# csci6366-anomaly-detection
# Unsupervised Anomaly Detection Using Autoencoders

## Project Summary:
Our project will be focused on unsupervised anomaly detection using convolutional autoencoders. We will use the Fashion-MNIST dataset to train a model to reconstruct images from chosen clothing categories, and use the reconstruction loss error to identify unfamiliar or unseen categories, evaluating its performance by comparing a standard autoencoder to a denoising autoencoder.

## Team Members:
| Name | GitHub username |
|:--|:--|
| Raina Jacob | @rainajq |
| The Ming Sze Valerie | @theval0101 |

## Dataset
We will use the [Fashion-MNIST dataset](https://github.com/zalandoresearch/fashion-mnist), which contains 70,000 grayscale images across 10 clothing categories. Each image is 28 × 28 pixels.

We will use 8 categories as normal training data, and the other 2 categories as anomalies for testing. 
- **Normal categories (0–7):** T-shirt/top, Trouser, Pullover, Dress, Coat, Sandal, Shirt, and Sneaker.
- **Anomaly categories (8–9):** Bag and Ankle boot.
This will allow us to compare whether the autoencoders produce higher reconstruction errors for familiar or unfamiliar/unseen categories during training.

## Approach 1: Standard Convolutional Autoencoder
The standard convolutional autoencoder learns to reconstruct normal Fashion-MNIST images. It consists of an encoder and a decoder.

**Model Architecture**
- **Encoder:** Uses two convolutional layers to extract image features and reduce spatial dimensions.
- **Decoder:** Uses transposed convolutional layers to reconstruct the original image.
- **Output layer:** Produces a reconstructed grayscale image with the original 28 × 28 dimensions.

The model uses ReLU activation functions in its hidden layers and a sigmoid activation function in its output layer.

**Training**

The standard autoencoder is trained using only normal images (classes 0–7).
- Optimizer: Adam
- Loss function: Mean Squared Error (MSE)
- Epochs: 10
- Batch size: 128
- Validation split: 10%

**Anomaly Detection**

After training, the model reconstructs normal and anomalous test images. We calculate the mean squared reconstruction error between each original image and its reconstruction.

A threshold based on the 95th percentile of normal validation reconstruction errors is used to classify images:
- **Normal:** Reconstruction error at or below the threshold.
- **Anomaly:** Reconstruction error above the threshold.

## Approach 2: Denoising Convolutional Autoencoder

The denoising autoencoder extends the standard approach by introducing noise to the training images.

The model receives noisy images as inputs and learns to reconstruct their original, clean versions. This encourages the model to learn meaningful image features while removing noise.

The denoising autoencoder uses the same Fashion-MNIST categories and evaluation procedure as the standard autoencoder to support a consistent comparison.

## Evaluation Metrics

We evaluate the models using the following metrics:

- **Precision:** Measures how many images classified as anomalies are actually anomalies.
- **Recall:** Measures how many actual anomalies the model successfully detects.
- **F1-score:** Combines precision and recall into a single metric.
- **ROC-AUC:** Measures how well reconstruction errors distinguish normal images from anomalies across different classification thresholds.
- **Confusion Matrix:** Shows the number of correctly and incorrectly classified normal and anomalous images.
- **Normal Detection Rate:** Measures the proportion of normal images correctly identified.
- **Anomaly Detection Rate:** Measures the proportion of anomalous images successfully detected.

## References
1. [TensorFlow – Intro to Autoencoders](https://www.tensorflow.org/tutorials/generative/autoencoder)
2. [Zalando Research – Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist)
3. Vincent et al. (2010). [Stacked Denoising Autoencoders: Learning Useful Representations in a Deep Network with a Local Denoising Criterion](https://www.jmlr.org/papers/v11/vincent10a.html)
