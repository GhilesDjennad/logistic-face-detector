# logistic-face-detector

> 🚧 **Work in progress.** This project is being built step by step as part of my machine learning learning path. The roadmap below shows what is done and what is next.

A face detector built from scratch: a logistic regression model, written in NumPy, that classifies small grayscale images (24×24 pixels) as **face** or **not face**. The model is then slid across full photos to find faces and blur them.

## Goal

Understand classification by building it myself, without relying on a library for the model:

- turn an image into a vector of pixels;
- learn a decision with the sigmoid function and the log-loss;
- train it with gradient descent;
- measure honestly how good (and how bad) it is.

This project follows [france-electricity-regression](https://github.com/GhilesDjennad/france-electricity-regression), where I built linear regression from scratch. It is also a first step towards **BlurGuard**, my project on automatic anonymization of images and videos.

## What I'm learning

- Classification vs. regression
- The sigmoid function and probabilities
- The log-loss (binary cross-entropy) and why the MSE is not used here
- Gradient descent for logistic regression
- Images as vectors: flattening, pixel normalization
- Evaluation: accuracy, confusion matrix, precision, recall, decision threshold
- Reading what the model learned by displaying its weights as an image
- Sliding-window detection and its limits

## Data

- **Faces:** public research datasets available through scikit-learn (Olivetti faces and/or LFW).
- **Non-faces:** random patches cut from photos that contain no faces.

All images are resized to 24×24 grayscale. Datasets are downloaded by the code and are **not** stored in this repository.

## Roadmap

- [ ] 1. Theory: sigmoid, log-loss and gradient, with small calculations by hand
- [ ] 2. Logistic regression from scratch on a toy dataset, with unit tests
- [ ] 3. Build the dataset: face and non-face patches, normalization, train/test split
- [ ] 4. Train the model and evaluate it (accuracy, confusion matrix, precision, recall)
- [ ] 5. Display the learned weights as a 24×24 image
- [ ] 6. Compare with scikit-learn's `LogisticRegression`
- [ ] 7. Demo: detect and blur faces in a photo with a sliding window
- [ ] 8. Analyze the limits (false positives, profile faces, lighting) and what comes next (convolutional neural networks)

## Tech stack

Python, NumPy, Matplotlib, scikit-learn (datasets and comparison only), pytest.

## Author

Ghiles Djennad - M1 Vision and Machine Intelligence, Université Paris Cité