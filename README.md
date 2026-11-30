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
We will use the [Fashion-MNIST dataset](https://github.com/zalandoresearch/fashion-mnist), which contains 70,000 grayscale images across 10 clothing categories.

We will use 8 categories as normal training data, and the other 2 categories as anomalies for testing. This will allow us to compare whether the autoencoders produce higher reconstruction errors for familiar or unfamiliar/unseen categories during training.

## References
1. [TensorFlow – Intro to Autoencoders](https://www.tensorflow.org/tutorials/generative/autoencoder)
2. [Zalando Research – Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist)
3. Vincent et al. (2010). [Stacked Denoising Autoencoders: Learning Useful Representations in a Deep Network with a Local Denoising Criterion](https://www.jmlr.org/papers/v11/vincent10a.html)
